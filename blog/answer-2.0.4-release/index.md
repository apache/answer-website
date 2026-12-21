---
date: 2026-12-21
title: "Apache Answer 2.0.4: Making Community Knowledge Easier to Find and Share"
authors: [Robin]
category: Release
featured: true
image: 2026-12-21-cover@4x.png
description: "Apache Answer 2.0.4 helps AI assistants find relevant discussions, lets you translate drafts in the editor, and gives you control over what scripts and agents can access."
---

For years, when we got stuck, many of us would head to a Q&A site, type in a few keywords, and start reading. These days, we might ask an AI assistant first.

When the search starts somewhere else, how do people find the answers your community has spent years putting together?

With **Apache Answer 2.0.4**, we’ve made it easier for AI assistants to find those discussions. We’ve also added personal access tokens and introduced AI translation in the editor so more people can share what they know.

## Help AI assistants find the right discussion

You might ask, “Why did the pictures in old posts disappear when we changed domains?” The thread you need might be titled “Updating asset URLs after a migration.”

On sites with a VectorSearch plugin enabled, an AI assistant connected to Answer through the Model Context Protocol (MCP) can now search by meaning. It can then pull up the original question to check whether the details match your situation.

Think of the work that goes into a good thread. Someone takes the time to reproduce a problem, someone else suggests a fix, and the person who asked comes back to confirm what worked. That discussion deserves to turn up again, even when the next person uses entirely different words.

## Write in the language you know best

Have you ever read a question in another language, known exactly how to help, and closed the tab because you couldn’t quite find the words?

If your community has enabled AI translation, you can now write your answer in the language you’re most comfortable with and translate the draft right in the editor. You can check the wording, make sure a crucial warning still comes across, and publish when you’re ready. It works for questions, too.

## Manage access and keep old answers useful

Say you run a script that rounds up popular questions for a weekly newsletter. You can now give it a personal access token with just the permissions it needs, set an expiration date, and revoke the token when you retire the script.

And those missing pictures? If the images still point to the old domain, site administrators can use the new `answer fix` command to update the links in bulk. Sometimes a single screenshot does most of the explaining. Keeping it in place can make an old answer useful for years to come.

[Download Apache Answer 2.0.4](https://answer.apache.org/download) · [View the release on GitHub](https://github.com/apache/answer/releases/tag/v2.0.4)

---

## ✨ New Features

- **Personal access tokens.** Scripts and AI agents can call existing REST endpoints on your behalf using Bearer authentication. Tokens support scopes, expiration, and revocation. [#1686](https://github.com/apache/answer/pull/1686) by [@hgaol](https://github.com/hgaol)
- **AI draft translation.** Administrators can enable translation in both the question and answer editors. [#1611](https://github.com/apache/answer/pull/1611) by [@hgaol](https://github.com/hgaol)
- **Streamable HTTP for MCP.** Clients can connect at `POST /answer/api/v1/mcp`. SSE remains available. [#1684](https://github.com/apache/answer/pull/1684) by [@shaktimaan00](https://github.com/shaktimaan00)
- **New MCP tools.** Use `get_question_detail` to read the full question. Sites with a VectorSearch plugin enabled also offer `semantic_search` to external MCP clients. [#1683](https://github.com/apache/answer/pull/1683) and [#1681](https://github.com/apache/answer/pull/1681) by [@shaktimaan00](https://github.com/shaktimaan00)
- **URL repair.** The `answer fix` command rewrites stored URL prefixes in site branding, avatars, and post content. It supports previews, batch limits, and safe reruns. [#1600](https://github.com/apache/answer/pull/1600) by [@Octobug](https://github.com/Octobug)

## 🛠 Improvements

### Editing and reading posts

- List buttons now work in an empty editor. [#1629](https://github.com/apache/answer/pull/1629)
- Formulas render on the first page load because content plugins now initialize once the content is in place. [#1664](https://github.com/apache/answer/pull/1664)
- Uploaded files use their registered MIME type, so browsers display SVG logos and badge icons correctly. [#1618](https://github.com/apache/answer/pull/1618)
- Attachments with uppercase file extensions such as `.PDF` now download correctly. [#1637](https://github.com/apache/answer/pull/1637)

### Search and notifications

- Searching with `user:me` no longer picks up other users whose names start with “me.” [#1666](https://github.com/apache/answer/pull/1666)
- Advanced search tips preserve the exact spelling of search operators in every language. [#1671](https://github.com/apache/answer/pull/1671)
- Mention notifications now reach users with hyphens or periods in their usernames. [#1655](https://github.com/apache/answer/pull/1655)
- Marking a notification as read reduces the unread count only once. [#1644](https://github.com/apache/answer/pull/1644)

### Language and time zones

- Answer now matches regional locales such as `pt_BR` and `es-MX` to the closest configured language for validation and translated messages. Capitalizing validation messages also preserves multibyte characters. [#1651](https://github.com/apache/answer/pull/1651)
- We revised English error messages, moderation reasons, badge descriptions, and interface text, and filled in three missing backend error messages. [#1607](https://github.com/apache/answer/pull/1607) and [#1672](https://github.com/apache/answer/pull/1672)
- Displayed timestamps, server-rendered `<time datetime>` attributes, and JSON-LD dates use the requested or site time zone with valid ISO 8601 offsets. [#1659](https://github.com/apache/answer/pull/1659) and [#1670](https://github.com/apache/answer/pull/1670)

## 🔒 Security and Reliability

### Accounts and permissions

- Private sites require an active account to read content. Suspending, deactivating, or deleting an account revokes its personal access tokens (thanks to [@robinv8](https://github.com/robinv8)).
- Answer now checks visibility and permissions more closely for collections, profiles, follows, question lists, restricted and parent questions, search and semantic search results, nonpublic revisions, reputation history, and voting history (thanks to [@LinkinStars](https://github.com/LinkinStars)).
- External sign-in redirects now carry a short-lived, single-use code in the URL fragment, keeping login tokens out of URLs (thanks to [@LinkinStars](https://github.com/LinkinStars)).
- Connector plugins that collect credentials in a login form can now use POST for the redirect. [#1612](https://github.com/apache/answer/pull/1612)
- Each invitation can notify up to five users. [#1636](https://github.com/apache/answer/pull/1636)

### MCP and plugins

- MCP search tools now honor `page` and `page_size`. [#1685](https://github.com/apache/answer/pull/1685)
- MCP tools accept the documented tag separators and numeric arguments passed as strings. The maximum `top_k` is 50. [#1690](https://github.com/apache/answer/pull/1690)
- We corrected the SSE endpoint path and registered the server as `Apache Answer MCP Server` (thanks to [@bfs2021](https://github.com/bfs2021)).
- Streamable HTTP is stateless, so the server retains no client sessions (thanks to [@LinkinStars](https://github.com/LinkinStars)).
- Enabling or disabling an editor plugin refreshes the active editor. If two plugins register the same singleton type, other plugins still load. [#1693](https://github.com/apache/answer/pull/1693)

### Files and error handling

- Favicon requests now time out and reject oversized responses. [#1656](https://github.com/apache/answer/pull/1656)
- Cleanup no longer skips file records when removing orphaned uploads. [#1635](https://github.com/apache/answer/pull/1635)
- Overwriting a file with shorter content now removes any leftover bytes. [#1640](https://github.com/apache/answer/pull/1640)
- Question, revision, and CAPTCHA operations now report failures to the caller. [#1647](https://github.com/apache/answer/pull/1647)
- Calculating the size of a missing directory returns an error instead of triggering a panic. [#1660](https://github.com/apache/answer/pull/1660)

### Licensing

- We corrected the `classnames` license link in the binary release and added missing third-party entries to the release `LICENSE` file (thanks to [@robinv8](https://github.com/robinv8) and [@sy-records](https://github.com/sy-records), [#1700](https://github.com/apache/answer/pull/1700)).

## 📦 Upgrade Notes

We recommend upgrading sites running Answer 2.0.x to **2.0.4** for the access control and sign-in fixes.

| If you use… | What to check |
| --- | --- |
| MCP over SSE | Update `/answer/api/v1/mcp/see` to `/answer/api/v1/mcp/sse`. |
| Personal access tokens | They’re off by default. Enable them under **Admin → Security**. Users can then manage tokens under **Settings → Personal access tokens**. |
| AI translation | Enable draft translation in your site settings to make it available in both editors. |
| URL repair after a move | Stop Answer and back up your database first. Preview changes with `answer fix` and `--dry-run`. Use `--limit` to process a batch at a time. |

## 🙌 Thanks to Our Contributors

Thank you to everyone who contributed to Apache Answer 2.0.4.

[@bfs2021](https://github.com/bfs2021), [@breken-ai](https://github.com/breken-ai), [@DanielAuerX](https://github.com/DanielAuerX), [@farisbasha](https://github.com/farisbasha), [@haosb](https://github.com/haosb), [@hgaol](https://github.com/hgaol), [@lhk0504](https://github.com/lhk0504), [@LinkinStars](https://github.com/LinkinStars), [@luhuadong](https://github.com/luhuadong), [@MaxFreedomPollard](https://github.com/MaxFreedomPollard), [@NUAAwqy](https://github.com/NUAAwqy), [@Octobug](https://github.com/Octobug), [@PDGGK](https://github.com/PDGGK), [@renich](https://github.com/renich), [@robinv8](https://github.com/robinv8), [@rstrzelecki-inne-projekty](https://github.com/rstrzelecki-inne-projekty), [@seiyab](https://github.com/seiyab), [@shaktimaan00](https://github.com/shaktimaan00), [@SiriusTL666](https://github.com/SiriusTL666), [@sy-records](https://github.com/sy-records), and [@TastyHeadphones](https://github.com/TastyHeadphones).

Many of the fixes in this release started with someone taking the time to write down exactly what went wrong. A special thank you to everyone who reported an issue, reproduced a bug, reviewed a pull request, tested a release candidate, or came back to a thread to tell us a fix worked.

[Download Apache Answer 2.0.4](https://answer.apache.org/download) · [Read the release notes](https://github.com/apache/answer/releases/tag/v2.0.4) · [Compare 2.0.3 and 2.0.4](https://github.com/apache/answer/compare/v2.0.3...v2.0.4)
