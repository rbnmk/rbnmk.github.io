---
title: "Building a customer-managed key foundation on Azure"
description: "A weekly series on deploying and operating customer-managed keys across Azure services."
date: "2026-12-11T09:00:00+01:00"
publishDate: "2026-12-11T09:00:00+01:00"
draft: true
slug: "azure-customer-managed-keys"
categories:
  - Azure
tags:
  - CMK
  - KeyVault
  - Bicep
author: rbnmk
---

Our first problem with customer-managed keys on Azure was deployment order. We already had a Key Vault for application secrets, but the application deployment created it after some of the services that needed a key. Asking those services to use that vault meant asking them to use a key that didn't exist yet.

We gave customer-managed keys (CMK) their own deployment. The vault, keys, and managed identity could be ready before the services that depended on them. That let us handle key access and rotation separately from application secrets. It also exposed a question we had to answer for each Azure service. Which identity needs which key, in which region, and at what point in the deployment?

<!-- more -->

Some of the lessons came from small surprises. A retry exposed an expiration timestamp that had drifted by about six minutes. Azure Container Registry needed different permissions for accessing the encryption key and pulling images. And SQL Managed Instance brought the subnet, routes, and Key Vault firewall into the picture before we could confirm it was using our key.

I’ll share what we confirmed in Azure, where our checks stopped at compiling the Bicep, and where the prerequisites succeeded while the service deployment was still unresolved.

## What’s coming each Friday

| Date | Post |
| --- | --- |
| December 18, 2026 | A CMK foundation separate from your application Key Vault |
| December 25, 2026 | Azure Container Registry CMK and image-pull access |
| January 1, 2027 | Service Bus Premium CMK, infrastructure encryption, and Geo-DR |
| January 8, 2027 | Regional keys for MySQL Flexible Server |
| January 15, 2027 | Keeping the Azure Managed Redis key path regional |
| January 22, 2027 | Deploying SQL Managed Instance with CMK |
| January 29, 2027 | Building the AKS disk encryption prerequisites |
| February 5, 2027 | CMK for Cloud Shell and backup storage |

Next Friday, I’ll start with the dedicated vault and the prerequisites I’d check before connecting the first service. I’ll also show what Bicep’s `@onlyIfNotExists()` did for our retries and what still needed a separate key lifecycle.
