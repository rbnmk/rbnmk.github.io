---
title: "Keeping the Azure Managed Redis key path regional"
description: "Design the Redis CMK configuration around the deployed region and verify the identity and key on the resource."
date: "2027-01-15T09:00:00+01:00"
publishDate: "2027-01-15T09:00:00+01:00"
draft: true
slug: "azure-cmk-managed-redis"
categories:
  - Azure
tags:
  - CMK
  - Redis
  - KeyVault
  - Bicep
author: rbnmk
---

The Redis part of our CMK rollout followed a regional pattern. The Redis resource took its key and identity from the prerequisites for its own region. That choice was easy to represent in Bicep once the regional deployment already owned those inputs.

<!-- more -->

## Check the Redis resource you’re configuring

Azure Managed Redis and the older Azure Cache for Redis Enterprise offering can both appear in infrastructure discussions under the Redis Enterprise name. Start by identifying the product, SKU, ARM resource type, and API version in your template. Use the encryption properties and supported key and vault configuration for that resource. I would recheck those details before carrying an example across products or API versions.

The part we could share was the shape of the deployment. First, prepare a named key in the region’s vault and grant the CMK identity access. Then deploy the Redis resource with the selected identity and the key reference. Keep the identity attached to the resource and the identity selected for encryption easy to compare in review.

## Put region and identity beside the key

A key URI on its own tells the reader where the key lives, but the reason we selected that vault is easy to lose when settings are passed between modules. I’d keep the deployment region, vault, and identity together in the regional parameters. During review, follow the key URI back to the intended vault and the principal ID back to its role assignment. Check that the selected vault access path is supported by the Redis offering.

The CMK identity enables service-side key access. Application connections still use whatever authentication and access rules are configured for Redis. Test the application connection as a separate check from inspecting the service’s encryption settings.

## What we verified

Our Redis CMK wiring compiled. I don’t have a live deployment result in the notes. For a live check, I’d read back the encryption configuration on the Redis resource, confirm the expected vault, key, and identity, and run a representative application read and write.

Next Friday, I’ll cover the SQL Managed Instance deployment where we confirmed Azure was using the Key Vault protector.

[Series announcement and release calendar](/posts/azure-customer-managed-keys/) · [The shared CMK foundation](/posts/azure-cmk-key-vault-foundation/)
