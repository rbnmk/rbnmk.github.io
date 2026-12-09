---
title: 'Adding ACR ABAC and network rules without quietly breaking image pulls'
date: '2026-12-09T09:00:00+01:00'
draft: false
categories:
  - Azure
tags:
  - AzureContainerRegistry
  - ABAC
  - Networking
author: rbnmk
---

I needed to update how we configure access to Azure Container Registry (ACR). We wanted to assign roles to groups, users, and service principals, and make it explicit whether the registry should be reachable over the public endpoint. The part I wanted to get right was keeping the existing image pulls working when both settings changed.

<!-- more -->

## Why move to ABAC?

For new repository access, I'd start with Azure's **RBAC Registry + ABAC Repository Permissions** mode. With the older `AcrPull` and `AcrPush` roles, you grant access across the registry. With attribute-based access control (ABAC), you can give someone a repository role and add a condition that limits it to the repositories they actually need. For example, the identity that deploys an app can pull from its app repository, while the pipeline identity can publish images to that same repository.

That's why I see ABAC as the direction to build toward for ACR. If you're adding a new workload, you can give it access to the repositories it needs from the start. [Microsoft Learn explains how repository roles and conditions work.](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-rbac-abac-repository-permissions)

## Migrate the existing role assignments before switching

The gotcha is that the registry stops honoring `AcrPull` and `AcrPush` for repository access once you switch to ABAC mode. Start by listing who uses those roles today. Check the identities that actually pull images, such as a cluster's kubelet identity or a deployment service principal, as well as the people and pipelines that push them.

Prepare the replacement assignments before changing the registry mode. Use **Container Registry Repository Reader** for pull access and **Container Registry Repository Writer** for push and pull. Review the repository conditions for each identity. If a tool also needs to list repositories across the registry, check that separately. **Container Registry Repository Catalog Lister** grants registry-wide listing, so only add it where it's needed. [Microsoft Learn lists the permissions for each role.](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-rbac-built-in-roles-directory-reference)

## Assign access to all repositories or just one in Bicep

In our Bicep wrapper, both assignments are made at the registry scope. The optional `repositories` field tells the wrapper whether to add an ABAC condition. I left it out for the group that needs to pull from every repository and set it to `['helm']` for the managed identity that publishes to a single repository.

Here are the access-related settings from the `.bicepparam` file. Use the Microsoft Entra object ID for each principal. For a managed identity, use its principal ID and set `principalType` to `ServicePrincipal`.

```bicep
param acr = {
  roleAssignments: [
    {
      principalId: '<group-object-id>'
      roleDefinitionIdOrName: 'Container Registry Repository Reader'
      principalType: 'Group'
    }
    {
      principalId: '<managed-identity-principal-id>'
      roleDefinitionIdOrName: 'Container Registry Repository Writer'
      principalType: 'ServicePrincipal'
      repositories: ['helm']
    }
  ]
}
```

With `roleAssignmentMode` set to `AbacRepositoryPermissions`, the first assignment grants pull access across the registry. The second grants push and pull access to the exact repository name `helm`. You can create the assignment before the first push because the condition matches the repository name when the request is made. For a nested repository such as `charts/helm`, use the full name.

### How the wrapper builds the condition

`repositories` is an input to our wrapper. It gets translated to `condition` and `conditionVersion` on the assignment passed to the registry module. Here is the condition the wrapper builds for the Writer example:

```bicep
var helmWriterCondition = '''
(
  (
    !(ActionMatches{'Microsoft.ContainerRegistry/registries/repositories/content/read'})
    AND !(ActionMatches{'Microsoft.ContainerRegistry/registries/repositories/metadata/read'})
    AND !(ActionMatches{'Microsoft.ContainerRegistry/registries/repositories/content/write'})
    AND !(ActionMatches{'Microsoft.ContainerRegistry/registries/repositories/metadata/write'})
  )
  OR
  (
    @Resource[Microsoft.ContainerRegistry/registries/repositories:name]
    StringEqualsIgnoreCase 'helm'
  )
)
'''
```

The wrapper passes this string as `condition` with `conditionVersion: '2.0'`. For the all-repositories assignment it leaves both fields unset. For a scoped Reader assignment, the wrapper uses the two read actions. Our wrapper also treats an empty `repositories` list as unrestricted, so double-check that the list contains the intended name when you want to limit access. Check the principal's other role assignments too. A separate unrestricted assignment can still grant broader access. [Microsoft Learn describes the repository condition format.](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-rbac-abac-repository-permissions)

## Make the network mode explicit

A role assignment tells ACR what an identity can do once it reaches the registry. The network configuration decides whether it can get there in the first place. I used three values in the configuration so you can see which behavior you're asking for:

| Setting | What it means for the public endpoint |
| --- | --- |
| `Disabled` | Public network access is off. Check that clients using Private Link can resolve and reach the registry privately. |
| `SelectedNetworks` | Public access is restricted by network rules. Check that the pull and push clients use an allowed path. |
| `AllNetworks` | The public endpoint is reachable from any network. Clients still need permission to pull or push. |

IP rules only make sense with `SelectedNetworks`. If someone supplies IP rules with either of the other settings, the configuration should fail with an error that tells them to select `SelectedNetworks` or remove the rules. Quietly ignoring those rules makes it look like the IP restriction is in place when it isn't. [Microsoft Learn documents public IP network rules for Premium registries.](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-access-selected-networks)

## What I checked

I tested the configuration changes, confirmed they compiled, and deployed them. The updated registry configuration worked in my environment. If you're making the same change, try a fresh pull from the workload's actual network using its usual identity. If your publishing pipeline uses the registry, check a push from there too. A pull from my laptop would only tell me that my own identity and network path work.

If you're planning the same move, I hope this helps you catch the existing pull and push paths before you change the registry settings.
