# The access rule

## The condition

The managed identity has Storage Blob Data Reader on the data storage account, with this condition on the role assignment:

```
(
 (
  !(ActionMatches{'Microsoft.Storage/storageAccounts/blobServices/containers/blobs/read'} AND NOT SubOperationMatches{'Blob.List'})
 )
 OR
 (
  @Resource[Microsoft.Storage/storageAccounts/blobServices/containers/blobs/tags:department<$key_case_sensitive$>] StringEquals 'engineering'
 )
)
```

In other words: either the request isn't a blob read, or the blob's `department` index tag is `engineering`.

Listing is outside the condition. A list request covers many blobs at once and can't be checked against one blob's tag. The identity can see every file name and read only engineering's contents.

The same rule in the portal's visual editor:

![The condition in the Azure portal](images/abac-condition-portal.png)

## Index tags, not metadata

The test files carry blob index tags. The storage service indexes them, and they can be searched and used in conditions. Blob metadata can't be used in either way.

## Role assignments the module creates

Each is scoped to a single resource.

| Who | Role | Scope | Why |
| --- | --- | --- | --- |
| Managed identity | Storage Blob Data Reader, with the condition | data storage account | the access being tested |
| Managed identity | AcrPull | registry | pull its own image |
| Me | Storage Blob Data Owner | data storage account | upload test files and set index tags; Contributor can't set index tags |
| Me | AcrPush | registry | push the image |

My object ID comes in as the `admin_object_id` variable: from `TF_VAR_admin_object_id` locally and a GitHub secret in the pipeline. [findings.md](findings.md) explains why it isn't read from the signed-in identity.

## Test data

`scripts/upload-test-blobs.sh` uploads one tagged file to each container, plus `untagged.txt` in the engineering container. The script uses `set -euo pipefail` and can be run again safely. Test data is loaded by script, not Terraform.

## How the job signs in

The script uses `DefaultAzureCredential`. The job sets `AZURE_CLIENT_ID` to the identity's client ID, which picks the user-assigned identity to sign in as; it grants nothing by itself. On my own machine the same code signs in as me with no changes. The same identity pulls the image from the registry.
