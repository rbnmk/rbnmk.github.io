---
title: "Service Bus Premium CMK, infrastructure encryption, and Geo-DR"
description: "Prepare both namespaces for encryption before you create the Geo-Disaster Recovery pairing."
date: "2027-01-01T09:00:00+01:00"
publishDate: "2027-01-01T09:00:00+01:00"
draft: true
slug: "azure-cmk-service-bus"
categories:
  - Azure
tags:
  - CMK
  - ServiceBus
  - KeyVault
  - Bicep
author: rbnmk
---

In our Service Bus Premium configuration, the primary and secondary namespaces both used the CMK identity and key we prepared for the primary. That detail was easy to miss in a multi-resource deployment. It affects both the deployment order and what you need to verify before pairing the namespaces.

<!-- more -->

## Set up encryption before pairing

The Bicep attached a user-assigned managed identity to each namespace and selected the identity and key in each namespace’s encryption configuration. I’d review those two declarations together. An identity attached to a namespace must also be selected for key access in the encryption configuration, and it needs permission to use the intended key.

With user-assigned identities, Microsoft documents configuring encryption on both namespaces before pairing them. A secondary that will pair with a primary already using CMK must already have encryption configured with a user-assigned identity. Enabling encryption on an already paired primary has additional constraints, so check the existing pairing before treating CMK as a routine update. [Service Bus CMK and Geo-Disaster Recovery documentation](https://learn.microsoft.com/en-us/azure/service-bus-messaging/configure-customer-managed-key#considerations-when-using-geo-disaster-recovery)

## Review the second layer of encryption

Infrastructure encryption adds another layer to Service Bus encryption at rest. In the ARM configuration, it’s represented by `requireInfrastructureEncryption`. I review that decision with the CMK transition because the supported timing depends on how CMK is enabled. For an existing namespace, check the documented update path and confirm the resulting setting on the resource after deployment. [Service Bus infrastructure encryption documentation](https://learn.microsoft.com/en-us/azure/service-bus-messaging/configure-customer-managed-key#infrastructure-encryption)

## Verify the pair and the key

Read back the encryption settings on each namespace, confirm both can use the intended key, and then check the pairing state. Include the key version in that review. A namespace pointing at a particular version keeps using it until its configuration changes. If you expect it to follow key rotation, check how the service uses an unversioned reference.

Our configuration compiled. I don’t have a completed live deployment for this pair, so the template shows how we wired it and the Azure checks are the work I’d do before relying on it.

Next Friday, I’ll cover MySQL Flexible Server and the key placement decisions that come with deploying in more than one region.

[Series announcement and release calendar](/posts/azure-customer-managed-keys/) · [The shared CMK foundation](/posts/azure-cmk-key-vault-foundation/)
