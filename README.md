# abac-azure-container-apps

Attribute-based access control on Azure, deployed through a GitHub Actions pipeline with no stored credentials.

A Python script runs as a Container Apps job under a user-assigned managed identity. A condition on its role assignment lets it read blobs tagged `department=engineering` and nothing else. The storage account, the container registry and the Terraform state all use Entra ID, with no keys, passwords or connection strings.

It's a rebuild of [abac-ecs-fargate](https://github.com/alexjwills/abac-ecs-fargate), which runs the same test on AWS with a tag-matching IAM policy. I kept the goal and the test the same and built it the Azure way. Every pull request is formatted, linted, security scanned and planned for dev and prod; dev deploys on merge and prod waits for my approval. The pipeline signs in to Azure, and to AWS, with OIDC workload identity federation.

Built in November 2026.

## Result

The job lists every blob, then tries to read four of them. Six runs gave the same result each time:

| Blob | Container | `department` tag | Result |
| --- | --- | --- | --- |
| engineering-report.txt | engineering | engineering | Granted |
| finance-report.txt | finance | finance | Denied, 403 `AuthorizationPermissionMismatch` |
| marketing-report.txt | marketing | marketing | Denied, 403 |
| untagged.txt | engineering | none | Denied, 403 |

The untagged file sits in the engineering container and is still refused. Access comes from the tag, not the container, and a file nobody tagged gets no access.

![KQL query counting each result across six runs](docs/images/abac-results-kql.png)

## Architecture

![Build and run: the image is built and pushed from my PC, then pulled and run in Azure by the managed identity](docs/images/build-and-run.png)

![Pipeline: plan on every pull request, apply to dev after merge, apply to prod after approval](docs/images/pipeline.png)

## What's deployed

- `modules/abac-app/`, called once per environment from `envs/dev/` and `envs/prod/`:
  - a user-assigned managed identity
  - a storage account with shared keys off and three containers (`engineering`, `finance`, `marketing`)
  - Storage Blob Data Reader for the identity, with the tag condition
  - a Container Registry with the admin user off, and AcrPull for the identity
  - a Log Analytics workspace, a Container Apps environment and the Container Apps job
- `bootstrap/`: the Terraform state storage (Entra ID only, blob lease locking), and the plan and apply identities for GitHub Actions with their federated credentials and roles
- `bootstrap-aws/`: an IAM OIDC provider for GitHub and a role with no permissions, to prove the same trust on AWS
- `.github/workflows/`: plan on pull requests, apply after merge, and two sign-in tests
- `bicep/`: the identity and resource group rebuilt in Bicep, for comparison

## Usage

### Prerequisites

- Terraform 1.17.2 (in `.terraform-version`), the Azure CLI, Docker and Python 3
- For the AWS part: the AWS CLI, signed in to an account where you can create IAM resources
- Storage account and registry names are global. Change `sttfstateajwtf` in `bootstrap/`, the `stabac...ajwtf` and `acrabac...ajwtf` names in the module, and the backend blocks in `envs/*/versions.tf`.
- The federated credential subjects in `bootstrap/` and the trust policy in `bootstrap-aws/` name this repository and its IDs. Change them to yours.

### One-time setup

```bash
for ns in Microsoft.Storage Microsoft.ManagedIdentity Microsoft.ContainerRegistry Microsoft.App Microsoft.OperationalInsights; do
  az provider register --namespace "$ns"
done

export TF_VAR_subscription_id=$(az account show --query id -o tsv)
export TF_VAR_admin_object_id=$(az ad signed-in-user show --query id -o tsv)

cd bootstrap && terraform init && terraform apply && cd ..
cd bootstrap-aws && terraform init && terraform apply && cd ..
```

In the repository settings on GitHub:

- Repository secrets: `AZURE_CLIENT_ID` (the plan identity), `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, `AZURE_ADMIN_OBJECT_ID`, `AWS_ROLE_ARN`, `AWS_ACCOUNT_ID`
- Environments: `dev` with no reviewers, and `production` with a required reviewer and admin bypass off. Both limited to `main`, and both with an `AZURE_APPLY_CLIENT_ID` secret.
- A ruleset on the default branch: pull request required, `plan` status check required with branches up to date, force pushes and deletion blocked

`terraform -chdir=bootstrap output -raw github_apply_client_id` prints the apply identity's client ID on its own.

### Deploying

Open a pull request that changes `modules/` or `envs/`, check both plans and merge. Dev deploys straight away; prod waits under Actions for approval.

On a first build each environment's apply stops at the job, because its registry is empty. Push the image and re-run the job:

```bash
docker build --platform linux/amd64 -t abac-azure-demo:v1 app/
az acr login --name acrabacdevajwtf
docker tag abac-azure-demo:v1 acrabacdevajwtf.azurecr.io/abac-azure-demo:v1
docker push acrabacdevajwtf.azurecr.io/abac-azure-demo:v1
```

Load the test data and run the job once:

```bash
./scripts/upload-test-blobs.sh stabacdevajwtf
az containerapp job start --name caj-abac-test-dev-tf --resource-group rg-abac-dev-tf
```

Results reach Log Analytics after two to five minutes. In the `log-abac-dev-tf` workspace:

```kusto
ContainerAppConsoleLogs_CL
| where ContainerJobName_s == "caj-abac-test-dev-tf"
| where Log_s has "GRANTED" or Log_s has "DENIED"
| summarize runs = count() by Log_s
```

### Tearing down

Run `terraform destroy` in `envs/dev` and `envs/prod`. They have separate state and can run side by side. Each can take up to 30 minutes while the Container Apps environment is removed; don't interrupt it, or the state lock may be left held. `bootstrap/` and `bootstrap-aws/` stay for next time.

## Repository layout

```
app/                 app.py, requirements.txt, Dockerfile
bootstrap/           state storage and the Azure pipeline identities (local state)
bootstrap-aws/       GitHub OIDC provider and role in AWS (local state)
modules/abac-app/    the project as a reusable module
envs/dev/            dev environment, deployed on merge
envs/prod/           prod environment, deployed after approval
.github/workflows/   plan, apply, and Azure and AWS sign-in tests
scripts/             upload-test-blobs.sh
bicep/               the Bicep comparison
docs/
  access-rule.md     the condition, role assignments and index tags
  pipeline.md        checks, identities, environments and scanner triage
  findings.md        problems I ran into and how I traced them
  decisions.md       design choices and trade-offs
  comparisons.md     AWS and Azure, Terraform and Bicep
  images/            screenshots and diagrams
  diagrams/          Mermaid sources for the diagrams
```

## Known limitations

- Listing isn't covered by the condition, so the identity can see every blob name.
- The storage account and registry accept connections from the internet, with Entra sign-in required. My [secure-networking-azure-aws](https://github.com/alexjwills/secure-networking-azure-aws) repo builds the private endpoint version.
- The Log Analytics workspace has shared keys on, and the Container Apps environment uses one to send logs.
- The image is built and pushed by hand, so each environment's first apply fails at the job.
- Dev and prod share one apply identity.
- The prod approval happens before the prod job runs its own plan.
- tflint and Checkov don't scan `bootstrap/` or `bootstrap-aws/`.
- The two apply jobs are near duplicates, and pinned actions aren't updated automatically.

## Further reading

- [docs/access-rule.md](docs/access-rule.md)
- [docs/pipeline.md](docs/pipeline.md)
- [docs/findings.md](docs/findings.md)
- [docs/decisions.md](docs/decisions.md)
- [docs/comparisons.md](docs/comparisons.md)

## Related repos

- [secure-tls-container-app-azure](https://github.com/alexjwills/secure-tls-container-app-azure): the same plan, approve and apply pattern in Azure Pipelines, with a custom domain behind Cloudflare and private PostgreSQL.
- [secure-networking-azure-aws](https://github.com/alexjwills/secure-networking-azure-aws): hub and spoke networking with private endpoints, on Azure and AWS.
- [abac-ecs-fargate](https://github.com/alexjwills/abac-ecs-fargate): the original AWS version of this test.
- [kubernetes-portfolio](https://github.com/alexjwills/kubernetes-portfolio): the same ABAC container on kind, then EKS with IRSA.
