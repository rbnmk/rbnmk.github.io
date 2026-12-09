---
title: "Planning regional keys for Azure Database for MySQL Flexible Server"
description: "Keep each MySQL server\u2019s key, identity, and backup requirements visible in the regional deployment."
date: "2027-01-08T09:00:00+01:00"
publishDate: "2027-01-08T09:00:00+01:00"
draft: true
slug: "azure-cmk-mysql-flexible-server"
categories:
  - Azure
tags:
  - CMK
  - MySQL
  - KeyVault
  - Bicep
author: rbnmk
---

When we added customer-managed keys to MySQL Flexible Server, I wanted to be able to open the regional deployment and immediately see which key the server would use. A single shared key parameter would have hidden one of the most important parts of the design.

<!-- more -->

## Make region part of the inputs

Our Bicep used a regional vault and key, with a matching regional user-assigned identity for the server deployment. The prerequisite stack prepares the identity and grants its key access. The server module receives the identity and the Key Vault key URI and selects them in its data encryption settings.

When I review this configuration, I look for one row per deployment region. Each row has a server region, vault, key URI, identity, and role assignment scope. That layout makes it easier to spot a copied identity ID or key URI pointing to another environment. If the server uses geo-redundant backup, check the separate geo-backup key and identity requirements for the chosen regions and include those inputs in the same review.

## Follow the path through restore and rotation

A server deployment is one part of the lifecycle. Before relying on the setup, inspect the server’s reported encryption configuration and verify the identity and key it uses. For backup and restore, record which keys and versions need to remain available and test a restore in the target environment. A backup copy in another region introduces its own key access requirements.

I also decide who creates new key versions and how the server will move to them. That gives whoever operates the database a way to confirm rotation before retiring an older version.

## What we verified

The CMK declarations compiled. The notes I have don’t include a successful live deployment or restore for this configuration. I’d treat the Azure-reported encryption settings and a representative restore as separate checks.

Next Friday, I’ll look at the same regional design question for Azure Managed Redis.

[Series announcement and release calendar](/posts/azure-customer-managed-keys/) · [The shared CMK foundation](/posts/azure-cmk-key-vault-foundation/)
