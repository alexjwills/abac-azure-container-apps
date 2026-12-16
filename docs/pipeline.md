# The pipeline

![Pipeline: plan on every pull request, apply to dev after merge, apply to prod after approval](images/pipeline.png)

## Branch protection

A ruleset protects `main`. Changes arrive only through a pull request whose `plan` check passed against an up-to-date `main`. Force pushes and deletion are blocked, and the bypass list is empty.

The ruleset requires 0 approvals. GitHub doesn't let the author of a pull request approve it, and I'm the only person on this repo. The human approval is on the prod deployment instead. On a team I'd require at least one reviewer as well.

## Checks on every pull request

The `plan` job runs the cheapest checks first. A failure stops it before it signs in to anything.

| Step | Catches |
| --- | --- |
| `terraform fmt -check -recursive` | formatting, across every folder |
| tflint with the azurerm ruleset | unused declarations, missing version constraints, Azure-specific mistakes |
| Checkov on the module | security misconfigurations; blocks on any new finding |
| init, validate and plan for dev, then prod | what would change in each environment |

## After a merge

The apply workflow runs when `modules/` or `envs/` changed. `apply-dev` runs in the `dev` GitHub environment and starts straight away. `apply-prod` has `needs: apply-dev` and runs in the `production` environment, which waits for my approval. Each job makes a fresh plan with `-out` and applies that file.

## Identities

None of the three has a stored secret. Each trusts GitHub's OIDC tokens only when the subject matches this repository and the way the workflow was started.

| Identity | Trusted from | Can do |
| --- | --- | --- |
| `id-github-actions-tf` (plan) | `main`, or a pull request | Reader on the subscription; Storage Blob Data Contributor on the state account, to read and lock state |
| `id-github-apply-tf` (apply) | the `production` or `dev` environment | Contributor on the subscription; Storage Blob Data Contributor on the state account; Role Based Access Control Administrator, limited to four roles |
| `GitHub-Actions-Role-tf` (AWS) | `main` | nothing; it has no policies |

The apply identity creates AcrPull, AcrPush, the ABAC reader role and my Blob Data Owner role. Its Role Based Access Control Administrator assignment carries a condition that allows assigning and removing those four roles only, by built-in role ID:

```
(
 (
  !(ActionMatches{'Microsoft.Authorization/roleAssignments/write'})
 )
 OR
 (
  @Request[Microsoft.Authorization/roleAssignments:RoleDefinitionId] ForAnyOfAnyValues:GuidEquals {...four role IDs...}
 )
)
AND
(
 (
  !(ActionMatches{'Microsoft.Authorization/roleAssignments/delete'})
 )
 OR
 (
  @Resource[Microsoft.Authorization/roleAssignments:RoleDefinitionId] ForAnyOfAnyValues:GuidEquals {...four role IDs...}
 )
)
```

It's the same condition language as the ABAC rule, applied to role assignments.

The apply identity only trusts tokens whose subject names the `production` or `dev` environment. Removing the environment from the workflow file changes the subject GitHub sends, and Entra ID refuses the token. The approval is enforced by Entra ID as well as GitHub.

## Secrets

Client, tenant and subscription IDs and the AWS role ARN aren't credentials. They're stored as GitHub secrets to keep them masked in the public Actions logs. The apply identity's client ID is an environment secret, readable only by jobs in `dev` or `production`.

## Dev and prod

```
modules/abac-app/   everything the project builds
envs/dev/           calls the module with environment = "dev"
envs/prod/          calls the module with environment = "prod" and ZRS storage
```

Each environment has its own state file (`abac-dev.tfstate`, `abac-prod.tfstate`), its own plan and its own gate. The module validates `environment`, so a typo fails at plan time. Storage replication is the only setting that differs: LRS in dev, ZRS in prod.

## Checkov triage

The first scan raised 17 failed checks. I decided on each one, then made the scan blocking.

| Decision | Checks | Reason |
| --- | --- | --- |
| Fixed | soft delete | deleted blobs and containers kept for 7 days |
| Not applicable | queue logging | no queues in the account |
| Accepted | seven registry checks (geo-replication, zone redundancy, quarantine, signing and others) | Premium tier features, mostly meaningful only with a private network |
| Accepted | LRS replication, Microsoft-managed keys | short-lived lab data |
| Deferred | public network access, private endpoints | built in my networking project |
| Deferred | image vulnerability scanning, blob read logging | planned with the monitoring work |

Each skip is a `#checkov:skip=ID:reason` line inside the resource. tflint's `prevent_destroy` rule is off in `.tflint.hcl`, as the lab is destroyed after every session.

## Pinned actions

Every action is pinned to a full commit SHA with the version in a comment (`actions/checkout@11d5960a... # v4`). A tag can be moved to different code by whoever controls the action's repository, as in the `tj-actions/changed-files` compromise in March 2025. A SHA can't.
