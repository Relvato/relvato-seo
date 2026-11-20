---
name: seo-setup
description: Set up SEO monitoring for a website with Relvato — add the site, add the SEO and AI-search monitors (SEO integrity, sitemaps, redirects, hreflang, AI answer engines, Google Search Console and Bing Webmaster Tools), run the public ones right away and show the results, then prove the site is yours (Google Search Console or Bing can vouch for it) and connect Google and Bing. Use when the user wants to monitor their site's SEO, search traffic or rankings with Relvato.
argument-hint: "[site URL]"
---

# Set up SEO monitoring

Use the Relvato MCP tools (`list_sites`, `add_site`, `start_monitoring_for_goals`, `list_checks`, `add_checks`, `trigger_scan`, `list_runs`, `verify_site`). Call Relvato's checks **monitors** when talking to the user.

Show the user real results before asking them to do anything: run the public monitors first, then make the case for proving ownership, once.

## 1. The site's address

Use `$ARGUMENTS` if given. In Claude Code, look for the production URL in the project (`homepage` in `package.json`, a `CNAME` file, the framework config or the README; don't open `.env` files). Otherwise, or if you find several, ask the user. It must be the live public site.

## 2. Add the site (or reuse it)

Call `list_sites`; if the site is there, use it. If the account has no site yet, `list_sites` says so: ask for the address if you don't have it. Then call `add_site` with the URL and `platform` (`wordpress` or `other`). If the call fails because the user isn't signed in, tell them to sign in to Relvato (there's a free plan): in Claude Code, run `/mcp` and choose the `relvato-seo` server; in the Claude apps, open Settings → Connectors → Relvato. Then try again.

## 3. Add the SEO monitors

Call `start_monitoring_for_goals` with the goal `search`. It adds what the account includes:

- `seo-guard`, `sitemap-health`, `redirect-health`, `i18n-health`, `aeo-ready`: on-site SEO and AI answer engines
- `google-search`, `bing-search`: the engines' own numbers

Tell the user what was added and anything their plan doesn't include. Until the site is proven, the monitors are added but don't run on their schedule yet (`scheduleStarts`): never say the site is being monitored before that.

## 4. Run the public monitors now

The answers from `add_site` and `start_monitoring_for_goals` carry a `nextAction`: follow it. Offer to run the site's public monitors now (they count toward the monthly quota, so ask first), then call `trigger_scan` with the site and `group: "seo"`. These are real runs on the live site, not a test or a preview.

- Its `firstResults` are already in: show them straight away.
- Tell the user what its `tellUser` says about how long the rest take. You can't message them when the runs finish, so say so: in that many minutes they can just say "show my results".
- When they ask, or if you check `list_runs` yourself (every couple of minutes, not continuously), report each result and summarise once all are in.

## 5. Why prove it's yours, and how

After showing the results, tell the user once what proving ownership adds for this site: `whyProve`, naming two or three of `unlocks` (monitoring on a schedule, alerts when something breaks, …), and saying when one needs a higher plan.

Then list every way to prove it from `proofOptions`, not just one. For SEO users the quickest is often the search engines themselves, or Cloudflare when the domain is on it, and they change nothing on the site:

- **Already in Google Search Console as an owner, or verified in Bing Webmaster Tools:** once the user connects that account in the Relvato dashboard (the site's Settings → Search engines), call `verify_site` with `method: "gsc"` or `method: "bing"`. Google counts only an owner of a property that covers the site.
- **The domain is on Cloudflare** (an active zone in the user's Cloudflare account): nothing changes on the site either. The user connects that Cloudflare account from the site's Relvato page (Settings → Cloudflare; the access is read-only), then call `verify_site` with `method: "cloudflare"`. A zone that's still pending doesn't count. Connecting Cloudflare also adds the **Visitor errors (Cloudflare)** monitor, which watches the server errors real visitors get, from the site's Cloudflare traffic.
- **Otherwise:** the meta tag (offer to add it to the homepage's `<head>` when the code is in this project, and make the edit only when the user agrees), a DNS TXT record, or the WordPress plugin. Then call `verify_site`.

If `verify_site` isn't ready yet, show its `hint` and wait for the user. Never say ownership is proven before `verify_site` does.

## 6. Connect Google and Bing

The `google-search` and `bing-search` monitors read the site's Google Search Console and Bing Webmaster Tools numbers. The owner connects each one once in the Relvato dashboard (the site's Settings → Search engines); the access is read-only, and the same connection can prove ownership (step 5). You can't connect them from here, so give the user the site's Relvato link.

Finish with a one-line summary of what runs now and what starts once the site is proven, and offer the `seo-health` skill for the on-site findings and the `search-traffic` skill once Google or Bing is connected.
