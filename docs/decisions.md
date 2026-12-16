# Design decisions

## A fixed tag value in the condition

The AWS version compares the role's `department` tag with the object's tag, and one policy serves every department. Here `engineering` is fixed in this identity's role assignment. Azure can compare an attribute of the identity too, using Entra custom security attributes, but that needs a paid Entra licence.

## Listing left outside the condition

A list request can't be checked against one blob's tag. Including it would block listing altogether. The AWS version has the same gap with `s3:ListBucket`.

## One identity to pull and to run

AWS splits this into an execution role and a task role. Here the same managed identity pulls the image with AcrPull and reads the data, and `AZURE_CLIENT_ID` selects it.

## Non-root container

`app/Dockerfile` installs pinned dependencies before copying the script, which keeps the dependency layer cached, and runs as `appuser`.

## References, not copied IDs

The environments are destroyed after every session, and the identity comes back with new IDs each time. Every role assignment and setting refers to it through a Terraform reference.

## Separate plan and apply identities

Plan runs on pull requests nobody has reviewed yet, and a plan can run code. Its identity can read everything and change nothing in Azure. The apply identity is trusted only from the approved GitHub environments.

## Restricted RBAC Administrator for the apply identity

The module has to create role assignments. Owner or User Access Administrator would let the pipeline grant any role, including Owner to itself. A condition limits it to the four roles the module needs.

## A folder per environment

I chose folders calling one module over Terraform workspaces. Each environment has its own state, plan and gate, with no "which workspace am I in?" step to get wrong.

## Bootstrap applied from my laptop

The pipeline can't create the identity it runs as. `bootstrap/` and `bootstrap-aws/` hold that layer with local state and outlive each rebuild.

## Checkov findings decided one by one

Every failed check is fixed, accepted or deferred, with the reason next to the code, and the scan then blocks. I didn't move the registry to Premium to pass seven checks; most of those features assume a private network.

## IDs kept as secrets

They aren't credentials, but masking them in public logs makes reconnaissance harder.
