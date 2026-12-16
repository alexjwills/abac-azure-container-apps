# Findings

Things that didn't behave the way I expected, and how I traced them. The first four came up while building the project, the rest while building the pipeline.

## Storage refused by a new subscription

**Symptom:** the first apply created the resource group, then failed on the storage account with `MissingSubscriptionRegistration: The subscription is not registered to use namespace 'Microsoft.Storage'`.

**Checks:** the error named the missing namespace. The project also needed ManagedIdentity, ContainerRegistry, App and OperationalInsights, which a new subscription doesn't have either.

**Cause:** a new subscription has only a few resource providers registered, and recent `azurerm` versions no longer register the full list.

**Fix:** registered Storage, ManagedIdentity, ContainerRegistry, App and OperationalInsights with `az provider register`. The next apply carried on from state and created only what was missing.

## Container Apps environment rejecting its log settings

**Symptom:** apply failed with "`log_analytics_workspace_id` can only be set when `logs_destination` is set to `log-analytics`".

**Checks:** the error message itself, which named the setting it needed.

**Cause:** this provider version needs the destination set explicitly.

**Fix:** added `logs_destination = "log-analytics"`. The error named the fix.

## Destroy timing out after 30 minutes

**Symptom:** everything else was gone within minutes, but Terraform stopped on the Container Apps environment with `polling after Delete: context deadline exceeded`. The workspace and resource group were waiting behind it.

**Checks:** `az containerapp env show` reported `ScheduledForDelete`. The Activity Log showed Terraform's repeated reads while it polled.

**Cause:** Azure had accepted the delete and was working through it in the background. A Container Apps environment has real infrastructure behind it (a managed Kubernetes platform, networking and a static public IP). Deleting it is closer to deleting an EKS cluster than an ECS cluster on Fargate, which is a logical grouping and goes instantly.

**Fix:** Azure finished on its own, and a second `terraform destroy` removed the last two resources in under a minute. Added `timeouts { delete = "60m" }` to the environment.

## Two Docker engines on one machine

**Symptom:** an image built with Docker Desktop closed, and the build warned that the legacy builder was deprecated.

**Checks:** `which -a docker` and `dpkg -S` showed `/usr/bin/docker` came from the `docker.io` apt package. `systemctl is-active docker` showed its own engine running inside WSL.

**Cause:** Docker Desktop's WSL integration was on but couldn't take over a command another package owned.

**Fix:** stopped and purged `docker.io`, cleared the shell's command cache, reset the integration, and checked `docker version` reported Docker Desktop before rebuilding with BuildKit.

## GitHub's token subject not matching

**Symptom:** the first sign-in from GitHub Actions failed with `AADSTS700213: No matching federated identity record found`.

**Checks:** compared the subject in the error, `repo:alexjwills@<owner-id>/abac-azure-container-apps@<repo-id>:ref:refs/heads/main`, with the one in the federated credential, `repo:alexjwills/abac-azure-container-apps:ref:refs/heads/main`.

**Cause:** repositories created after 15th July 2026 use GitHub's immutable subject format. It adds the owner and repository IDs, and a trust can't be picked up by someone who later registers the same names.

**Fix:** copied the exact subject from the error into every credential. Terraform updated each one in place, and the client IDs didn't change.

## My roles about to go to the pipeline

**Symptom:** the first plan from GitHub Actions showed the Storage Blob Data Owner assignment meant for me with a `principal_id` I didn't recognise.

**Checks:** `az identity show` matched it to the plan identity.

**Cause:** the assignment took its principal from `data.azurerm_client_config.current.object_id`, which is whoever runs Terraform: me on my laptop, the pipeline identity in GitHub. The plan was valid and nothing would have errored. After the pipeline applied, I'd have lost access, and the pipeline would have held Blob Data Owner on the data account, which bypasses the ABAC condition.

**Fix:** an `admin_object_id` variable. The next plan showed the value masked and `principal_type = "User"`.

## A required check that never ran

**Symptom:** a pull request that only changed `bootstrap/` sat at "Waiting for status to be reported" with merging disabled.

**Checks:** the plan workflow's trigger had a path filter for infrastructure folders. The ruleset requires the `plan` check on every pull request.

**Cause:** GitHub was waiting for a check that the path filter stopped from ever starting.

**Fix:** removed the path filter. A plan with no changes costs nothing. For the same reason, both environments are planned in one job called `plan`: a matrix would have renamed the check.

## An empty registry

**Symptom:** the first pipeline apply built everything except the Container Apps job, which failed with `MANIFEST_UNKNOWN: manifest tagged by "v1" is not found`.

**Checks:** the registry had been created minutes earlier in the same apply.

**Cause:** Azure checks the image exists when the job is created.

**Fix:** pushed the image and re-ran the job. Terraform had recorded everything else and released the lock, and the re-run added only the job. It happens once per environment. When dev failed this way, `needs: apply-dev` stopped prod from starting.

## The AWS account ID in a public log

**Symptom:** the AWS sign-in test printed the account ID in plain text, although the role ARN was a secret.

**Checks:** GitHub masks exact secret values. AWS printed an assumed-role ARN and the bare account ID, and neither matched the secret.

**Cause:** adding the account ID as its own secret wasn't enough. The runner only receives, and only masks, secrets the workflow refers to.

**Fix:** referenced the account ID secret in the job's `env`. The next run showed `***`, and I deleted the earlier run.
