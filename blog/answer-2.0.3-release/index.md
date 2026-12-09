---
date: 2026-10-09
title: "Apache Answer 2.0.3: Safer Access, Smarter AI Search, and a Faster Frontend Toolchain"
authors: [Robin]
category: Release
featured: true
image: 2026-10-09-cover@4x.png
description: "Apache Answer 2.0.3 makes AI semantic search capability-aware, strengthens content access controls, improves everyday profile and search experiences, and updates the frontend build workflow."
---

We're pleased to announce **Apache Answer 2.0.3**, a maintenance release that makes AI chat more accurate about the tools it can use and makes the platform safer and smoother in day-to-day operation.

This release also moves the frontend build from Create React App to Vite. The migration keeps existing deployment contracts intact while giving contributors a more modern build workflow. Alongside it, 2.0.3 includes broad authorization and visibility hardening across questions, answers, comments, reactions, and MCP access.

You can download the release from the [Apache Answer download page](https://answer.apache.org/download), or see the complete technical changelog on the [GitHub release page](https://github.com/apache/answer/releases/tag/v2.0.3).

---

## ✨ Highlights

### AI Chat Advertises Only Available Search Capabilities

Semantic search is now offered to AI chat only when a VectorSearch plugin is enabled. On installations without vector search, Answer no longer encourages the model to call an unavailable tool—avoiding failed tool calls and unnecessary log noise while preserving the rest of the AI chat experience.

- **Make semantic-search availability depend on the enabled VectorSearch plugin** ([#1597](https://github.com/apache/answer/pull/1597)) by [@lb1038678031](https://github.com/lb1038678031) and [@hgaol](https://github.com/hgaol)

### Frontend Build Migrates to Vite

The frontend has moved from Create React App to Vite, giving contributors a more modern and reliable build workflow.

For most self-hosted sites, no action is required. If you serve Vite module assets from a different CDN origin, make sure that origin returns the required CORS headers.

- **Replace Create React App with Vite** ([#1616](https://github.com/apache/answer/pull/1616)) by [@xantorres](https://github.com/xantorres)

---

## 🔒 Safer Content Access and Authentication

2.0.3 strengthens the checks that protect private, hidden, or otherwise restricted content across Answer and MCP-powered workflows.

Authentication handling has also been tightened: User Center session identity is preserved correctly, stale visit tokens are revoked, sensitive authentication data is no longer logged, and email values are normalized where needed.

Together, these changes make **2.0.3 a recommended upgrade** for every Answer 2.0 deployment.

---

## 🛠 Everyday Improvements

This release also includes a few refinements that make Answer more pleasant to use:

- **Gravatar URLs** work correctly for email addresses containing uppercase characters.
- **Profile settings** now allow usernames with uppercase letters, matching registration and server-side validation ([#1572](https://github.com/apache/answer/pull/1572)).
- **Russian translations** are complete, and German translations have been refreshed.

---

## 📦 Deployment Improvement

For teams deploying Answer with Helm, 2.0.3 can now use an existing PersistentVolumeClaim through `persistence.existingClaim`. This offers more flexibility when your cluster already manages persistent storage.

- **Support an existing PVC through `persistence.existingClaim`** by [@stevenkoo](https://github.com/stevenkoo)

---

## 🙌 Thanks to Our Contributors

Thank you to everyone who contributed code, reviews, translations, and testing for this release:

[@ahmedqasid](https://github.com/ahmedqasid), [@Andy-Sverdlov-LucaNet](https://github.com/Andy-Sverdlov-LucaNet), [@AsyncAssassin](https://github.com/AsyncAssassin), [@culfin](https://github.com/culfin), [@Duansg](https://github.com/Duansg), [@ferhatelmas](https://github.com/ferhatelmas), [@hgaol](https://github.com/hgaol), [@hhc7](https://github.com/hhc7), [@lb1038678031](https://github.com/lb1038678031), [@LinkinStars](https://github.com/LinkinStars), [@m8522s](https://github.com/m8522s), [@MaxFreedomPollard](https://github.com/MaxFreedomPollard), [@neermilov](https://github.com/neermilov), [@ngineer420](https://github.com/ngineer420), [@stevenkoo](https://github.com/stevenkoo), [@sy-records](https://github.com/sy-records), and [@xantorres](https://github.com/xantorres).

We appreciate your help in making Apache Answer more dependable, secure, and pleasant to run.
