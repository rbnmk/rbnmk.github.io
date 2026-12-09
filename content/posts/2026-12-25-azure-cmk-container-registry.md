---
title: "Azure Container Registry CMK and image-pull access"
description: "Give the registry access to its encryption key and configure image pulls through their own permissions."
date: "2026-12-25T09:00:00+01:00"
publishDate: "2026-12-25T09:00:00+01:00"
draft: true
slug: "azure-cmk-container-registry"
categories:
  - Azure
tags:
  - CMK
  - ContainerRegistry
  - KeyVault
  - Bicep
author: rbnmk
---

When I look at an Azure Container Registry deployment, I ask two questions. Can the registry use its encryption key? Can the client pull the image it needs? You can answer either question without knowing the answer to the other.

<!-- more -->

## Follow the key access

The registry we configured used the Premium SKU and a user-assigned managed identity for CMK. The prerequisite deployment prepares the named key and grants that identity the required Key Vault permissions. The registry deployment attaches the identity and selects it for encryption alongside the key reference. Check the registry’s network path to the vault as well, especially when the vault firewall is enabled.

I keep the encryption identity and key reference together in the registry module inputs. That makes it possible to review the Key Vault grant against the identity the registry will actually use. It also makes the dependency visible to whoever runs the deployments in separate stages.

## Follow the image pull

An AKS kubelet or another image client authenticates to the registry in its own capacity. Its access depends on the registry’s permissions mode. For example, an AKS kubelet identity may receive `AcrPull` in the registry-wide RBAC mode, while a registry using ABAC repository permissions needs a role appropriate to that mode and may scope access by repository.

If Azure rejects a CMK configuration, I check the registry identity, selected key, key permissions, and vault access. If a node can’t pull an image, I check which identity the node is using, the registry’s permissions mode, the repository and image reference, and the registry’s network path. An image pull is a good check for the second question. For the first, read the deployed registry’s encryption configuration and confirm it names the intended key and identity.

## What we verified

The ACR changes compiled in the multi-resource Bicep work. A separate AKS prerequisite deployment successfully managed the ACR key and its role assignment. That gave us deployment evidence for the key side of the dependency. The evidence I have stops short of an end-to-end check of the registry CMK configuration and an image pull from a live consumer.

Next Friday, I’ll look at Service Bus Premium, where pairing two namespaces adds another identity and key-access decision.

[Series announcement and release calendar](/posts/azure-customer-managed-keys/) · [The shared CMK foundation](/posts/azure-cmk-key-vault-foundation/)
