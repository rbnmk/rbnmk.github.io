---
title: "A CMK foundation separate from your application Key Vault"
description: "Deploy the vault, keys, identities, and permissions before the Azure services that need them."
date: "2026-12-18T09:00:00+01:00"
publishDate: "2026-12-18T09:00:00+01:00"
draft: true
slug: "azure-cmk-key-vault-foundation"
categories:
  - Azure
tags:
  - CMK
  - KeyVault
  - Bicep
  - InfrastructureAsCode
author: rbnmk
---

The application vault already had a clear job. It held the secrets our applications used at runtime. We needed a key earlier, while Azure was provisioning the services that would use it to protect their data. In our deployment, that timing was enough reason to give customer-managed keys their own vault and deployment.

<!-- more -->

## Give the consumer something it can use

We put the vault, named keys, user-assigned managed identity, and key permissions in the prerequisite deployment. A service module then received the identity resource ID and the key reference it expected. In Bicep, the identity’s resource ID identifies the identity to attach to the service, while its principal ID identifies the principal in a role assignment. I keep both visible at the module boundary because they are easy to swap during a refactor.

I start with a key per consumer where it helps isolate access and rotation. I grant the identity the cryptographic operations the service documents, at key scope where the integration supports it. An identity that needs to wrap and unwrap a data encryption key has a different job from an application identity that reads secrets. The deployment principal may also need permission to provision resources and assign roles. I account for that separately.

## Check the region and the vault’s network path

Map the region of each consumer, its key vault, and its identity before writing the service modules. Our foundation used regional keys for MySQL and Redis. SQL Managed Instance has its own supported region combinations. I check the requirements for each service, including its backup or recovery configuration, before reusing a regional pattern.

Configure the vault’s soft-delete retention and enable purge protection. Soft delete gives you a recovery window for a deleted vault or key, and purge protection blocks permanent deletion during that window. Both matter once Azure resources depend on those keys.

A role assignment and a working network path are separate prerequisites. A vault firewall can still block a service whose identity has key permissions. Check whether the integration supports a private endpoint, requires a trusted-services bypass under the chosen configuration, or uses another documented path. Leave time to check that a newly assigned role has taken effect before retrying a consumer deployment.

## Make the prerequisite deployment safe to retry

Bicep normally asks Azure Resource Manager to create or update a declared resource. Referencing a key with `existing` assumes the key is already there. For named keys we wanted ARM to create once, Bicep’s `@onlyIfNotExists()` decorator gave the declaration the behavior we needed. ARM skips the declaration when that resource ID already exists. The decorator requires Bicep 0.38.3 or later. [Bicep resource declaration documentation](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/resource-declaration#onlyifnotexists)

This mattered when a retry generated an expiration timestamp about six minutes later than the value on the existing key. We used create-once behavior for the key declaration. I’d also make the initial expiry an explicit, stable input. Changing an expiration setting in that declaration won’t update an existing key. Plan changes to key properties and rotation as operations of their own, and check the consumer’s active key after a change.

## Before deploying the first consumer

Record the key name or URI, the identity resource and principal IDs, the supported network path, and who owns rotation. Those are the inputs and operational responsibilities that cross from the foundation into the service deployment.

I also check what a service costs once CMK is enabled. In our assessment, the Azure Monitor Logs dedicated-cluster requirement put Log Analytics and the associated Application Insights data outside this design. That was a decision about this rollout and its cost.

Next Friday, I’ll use Azure Container Registry to show why the identity that can use the key tells you very little about who can pull an image.

[Series announcement and release calendar](/posts/azure-customer-managed-keys/)
