---
title: "Customer-managed keys for Cloud Shell and backup storage"
description: "Prepare the storage account keys in the shared foundation and verify CMK on each account."
date: "2027-02-05T09:00:00+01:00"
publishDate: "2027-02-05T09:00:00+01:00"
draft: true
slug: "azure-cmk-storage-accounts"
categories:
  - Azure
tags:
  - CMK
  - Storage
  - CloudShell
  - KeyVault
  - Bicep
author: rbnmk
---

Our CMK prerequisite deployment created keys for two storage accounts, one for Cloud Shell and one for backups. The keys were there. To confirm the rollout, I’d still need to look at the encryption settings on each storage account.

<!-- more -->

## Connect the account to its key

When you configure a new storage account with CMK in the same tenant, Azure Storage uses a user-assigned managed identity. Attach the identity, select it for encryption, and configure the Key Vault key. For an existing account, Azure Storage also supports a system-assigned identity. Confirm which path you’re deploying before reusing a module for both cases. [Azure Storage customer-managed keys documentation](https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-overview)

I’d keep the two accounts’ key references explicit in the deployment. A Cloud Shell storage account has a different workload and recovery process from a backup destination, even when both share the same vault. Named keys make it easier to follow a key grant or rotation back to the intended account.

## Read the account’s encryption settings

Open the account’s Encryption settings in the Azure portal, or read the resource with `az storage account show`. Check the key source, Key Vault URI, key name, version behavior, and identity. Repeat that check for the other account. Once those settings look right, exercise the actual consumer. For Cloud Shell, that means opening a session and checking its persistent storage if configured. For backup storage, check a representative backup and restore through the workload that uses it.

Azure Storage can follow new key versions when it’s configured without a pinned version. If you pin a version, plan the corresponding account update when you rotate. In either case, check which version the account is using before retiring an older one. [Azure Storage key version updates](https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-overview#update-the-key-version)

## What we verified

The prerequisite deployment succeeded and created both keys. The available deployment notes don’t establish that both storage accounts were using those keys. I’d close out the work with the settings reported by each account and a workload check for each.

That brings the series back to the decision that started it. Deploying a key foundation early makes it possible to give each service what it needs. Each rollout still needs its own evidence that the resource can reach its key, use it, and keep using it through rotation and recovery.

[Series announcement and release calendar](/posts/azure-customer-managed-keys/) · [The shared CMK foundation](/posts/azure-cmk-key-vault-foundation/)
