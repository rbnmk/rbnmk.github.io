---
title: "What it took to deploy SQL Managed Instance with CMK"
description: "A deployment case study covering the TDE protector, Key Vault access, and the managed instance subnet."
date: "2027-01-22T09:00:00+01:00"
publishDate: "2027-01-22T09:00:00+01:00"
draft: true
slug: "azure-cmk-sql-managed-instance"
categories:
  - Azure
tags:
  - CMK
  - SQLManagedInstance
  - KeyVault
  - Bicep
author: rbnmk
---

The SQL Managed Instance deployment ended with Azure reporting an Azure Key Vault key as its transparent data encryption protector. Getting there took work on the subnet and Key Vault firewall as well as the encryption configuration itself.

<!-- more -->

## Give the instance access to its named protector

We provisioned a named key and a user-assigned managed identity in the CMK foundation, then granted the identity access at key scope. The managed instance used that identity to access the Key Vault key configured as its TDE protector. A TDE protector protects the database encryption keys used by the instance’s encrypted databases. [Azure SQL customer-managed TDE documentation](https://learn.microsoft.com/en-us/azure/azure-sql/database/transparent-data-encryption-byok-overview)

Key naming mattered during deployment. I’d use one explicit key name as an input and derive the protector reference from it, then check the name Azure reports after deployment. A name that differs between the vault declaration and the instance configuration can send you looking in the wrong place for a permissions problem.

## Review both network paths

The instance needed its delegated subnet and routes to meet the SQL Managed Instance network requirements. In our deployment, that meant preserving the existing network-intent resources while making the surrounding infrastructure changes. When the subnet already hosts a managed instance, inspect what Azure owns and what your template owns before replacing routes or associations.

There was a separate network decision at the vault. We restored the Key Vault firewall to deny by default and kept the trusted Microsoft services bypass required by our setup. Key permissions still matter with the bypass in place. If you use a private endpoint, confirm the path your SQL configuration supports. [Azure SQL TDE Key Vault requirements](https://learn.microsoft.com/en-us/azure/azure-sql/database/transparent-data-encryption-byok-overview#requirements-for-configuring-tde-with-customer-managed-key)

## Check the protector and plan rotation

The finished deployment reported an Azure Key Vault protector. We configured automatic protector rotation so the instance could adopt a newer version of the same key. Creating those new versions is a Key Vault lifecycle decision. Keep the older versions needed for restores, since an older backup can depend on the protector version used when it was made. [Azure SQL TDE protector rotation](https://learn.microsoft.com/en-us/azure/azure-sql/database/transparent-data-encryption-byok-overview#rotation-of-tde-protector)

For this deployment, I could confirm that the managed instance was using the Key Vault protector. I would verify a full rotation or backup restore separately.

Next Friday, I’ll cover the AKS prerequisite deployment, including the retry that exposed a difference of about 370 seconds in key expiry.

[Series announcement and release calendar](/posts/azure-customer-managed-keys/) · [The shared CMK foundation](/posts/azure-cmk-key-vault-foundation/)
