---
title: "Building the AKS disk encryption prerequisites"
description: "Prepare a Disk Encryption Set and its key access before the cluster, and keep etcd encryption in its own design."
date: "2027-01-29T09:00:00+01:00"
publishDate: "2027-01-29T09:00:00+01:00"
draft: true
slug: "azure-cmk-aks-disk-encryption"
categories:
  - Azure
tags:
  - CMK
  - AKS
  - DiskEncryption
  - Bicep
author: rbnmk
---

An AKS deployment retry surfaced an error before we got as far as the cluster. A key was already in the vault, and the incoming expiration timestamp differed by about 370 seconds. We were retrying a prerequisite deployment, but our key declaration was asking Azure to apply a slightly different value.

<!-- more -->

## Start with the Disk Encryption Set

For Azure managed disks used by AKS, the Disk Encryption Set (DES) provides the connection to the customer-managed key. The DES uses its configured identity to access the key. Prepare the vault and key, arrange the DES identity’s access according to the identity mode you’re using, and pass the DES resource ID into the applicable AKS configuration. With a system-assigned DES identity, you first need the DES to exist so you can grant its principal access.

I keep that setup outside the cluster deployment so the cluster can be retried without rebuilding the key foundation. Before deploying a node pool, check which disk settings it inherits and confirm that the scenario you’re configuring supports the DES. After deployment, inspect the managed disks themselves for the expected DES association. Include a separate check for any persistent volumes that are meant to use it.

AKS etcd encryption has its own configuration. It deals with Kubernetes data such as Secrets stored in etcd. Applying a DES to managed disks does not configure the AKS Key Management Service integration for etcd.

## Fix the retry at the key declaration

Bicep’s `@onlyIfNotExists()` resolved the key-creation retry problem. ARM could skip the existing named key instead of trying to apply a new expiry value. I’d also use a stable expiration input so the initial create is predictable and keep key updates and rotation under their own workflow. [Bicep resource declaration documentation](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/resource-declaration#onlyifnotexists)

## What Azure confirmed

The prerequisite stack and CMK key assignments succeeded. Later cluster attempts were blocked by route-table association and node-pool naming. We had working prerequisites by the end of the recorded work, and I don’t have a completed cluster deployment or an AKS-managed disk confirming the DES association.

Next Friday, I’ll finish with two storage accounts whose keys were created in the same prerequisite deployment.

[Series announcement and release calendar](/posts/azure-customer-managed-keys/) · [The shared CMK foundation](/posts/azure-cmk-key-vault-foundation/)
