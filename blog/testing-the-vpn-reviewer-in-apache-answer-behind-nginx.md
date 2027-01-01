---
date: 2027-01-01
title: Testing the VPN reviewer in Apache Answer behind nginx
authors: [UmanShahzad]
category: Tutorials
featured: false
image: cover@4x.png
description: See why a new author's first question waits for a moderator and the second one goes straight through on the same VPN.
---

If you installed the VPNDetection reviewer and your first test question went
straight through, which account did you use?

The account you installed the plugin with is an admin account. The
reviewer skips admins and moderators.

Here's a test you can run on a copy of your site. You'll need an ordinary
account that hasn't posted yet and a VPN. I run VPNDetection. The reviewer
sends us the IP address it checks and your API key. The question stays on
your server.

## Check which copy of Answer you're running

Run `./answer plugin` on the same binary your server uses. If you see
`vpndetection_reviewer[1.0.0] made by vpndetection`, you can skip the build.

This build uses Answer 2.0.4 with Go, Node.js and pnpm installed. If you use
other plugins, add a `--with` for each one you want to keep. Only the ones
you name go into the new binary.

```bash
./answer build --output ./new_answer \
  --with github.com/apache/answer-plugins/reviewer-vpndetection
./new_answer plugin
```

Restart Answer with the new binary and the same data directory. If you use
Docker, the [setup guide](https://docs.vpndetection.io/integrations/apache-answer)
links to the Dockerfile and shows where to get a key.

In **Plugins → Installed Plugins**, choose **Activate** beside
**VPNDetection**. Open its settings, enter your **API Key** and save.
Leave **Authors to check** at **Only authors with no approved question or
answer yet** and **Tor only** off.

## Check the address nginx passes along

If Answer sees every visitor as `127.0.0.1`, the reviewer skips every lookup.
There's no error in the log.

On a site where visitors connect directly to nginx and only nginx can reach
Answer, set this header in the `location` that proxies requests to Answer.
Replace any existing line for the same header.

```nginx
proxy_set_header X-Forwarded-For $remote_addr;
```

That gives Answer the address nginx saw when the visitor connected. Appending
it would leave any address the visitor supplied at the front of the list.
Check the configuration with `nginx -t` before reloading nginx.

If you use a CDN, `$remote_addr` is usually the CDN's address. Configure [nginx's real IP module](https://nginx.org/en/docs/http/ngx_http_realip_module.html)
to trust only your CDN's proxies before using that line.

## Ask two questions on the same VPN

Connect to the VPN. In a separate browser profile, check that VPNDetection
recognizes [your IP address](https://vpndetection.io/myip) as a VPN. Sign in
to Answer with the new account and ask a question. Pick a tag that already
exists.

As a moderator, open **Moderation → Review**. Look for a **Queued post**
with the reason “Sent through a VPN.” Open the question's URL in a signed-out
window. In a local test with a simulated VPN result, Answer returned a 404.
Click **Approve** as the moderator and reload that same URL. Now you can
read the question.

Leave the VPN on. Ask a second question from the same account. This one
should appear right away. The author has an approved question, so the
reviewer skips the lookup. An approved answer counts too. A comment doesn't.

If the first question went straight through, look for
`VPNDetection lookup failed` in Answer's log. Check your key for a `401`
and your quota for a `429`. The reviewer also lets the post through if the
lookup takes longer than three seconds.

Once you've fixed it, try again with a fresh account. Your first test may
have just given the old one its first approved question.
