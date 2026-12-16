# Comparisons

## AWS and Azure

The same test on [abac-ecs-fargate](https://github.com/alexjwills/abac-ecs-fargate) and here.

| | AWS (ECS Fargate) | Azure (Container Apps) |
| --- | --- | --- |
| Registry | ECR | Container Registry, admin user off |
| Pulling the image | execution role | the same managed identity, with AcrPull |
| Running the code | task role | managed identity, chosen with `AZURE_CLIENT_ID` |
| Access rule | one policy comparing the role's tag with the object's tag | a condition on the role assignment, with a fixed tag value |
| Where the rule lives | attached to the role | attached to the assignment (who, role and scope together) |
| Denied | `AccessDenied` | 403 `AuthorizationPermissionMismatch` |
| Logs | CloudWatch Logs | Log Analytics and KQL |
| Image architecture | arm64, built on a Mac | amd64, built on Windows |
| Container user | root | non-root |
| Deleting the compute | instant | 15 to 30 minutes |
| Trusting GitHub Actions | an IAM OIDC provider per account, plus `aud` and `sub` conditions in each role's trust policy | a federated credential per subject, holding issuer, audience and subject |

## Terraform and Bicep

`bicep/` rebuilds the resource group and managed identity. `main.bicep` deploys at subscription scope, creates the resource group and calls `identity.bicep` as a module scoped to it.

| | Terraform | Bicep |
| --- | --- | --- |
| Clouds | Azure, AWS and many others | Azure only |
| Record of what exists | a state file, which needed its own storage | none; Azure is the record, plus deployment history |
| Preview | `terraform plan` against state | `az deployment sub what-if` against live Azure |
| API versions | chosen by the provider | set in each resource line; I used stable versions |
| Clean-up | `terraform destroy` | delete the resource group, or use a Deployment Stack |

I'd use Terraform for anything across clouds or needing a strong record of what it manages, and Bicep for an Azure-only team that wants new Azure features as soon as they ship.

To try it:

```bash
az deployment sub what-if --location uksouth --template-file bicep/main.bicep
az deployment sub create --location uksouth --template-file bicep/main.bicep
az group delete --name rg-abac-bicep
```
