---
name: seo-setup
description: Set up SEO monitoring for a website with Relvato — add the site, prove it's yours (Google Search Console or Bing can vouch for it), add the SEO and AI-search monitors (SEO integrity, sitemaps, redirects, hreflang, AI answer engines, Google Search Console and Bing Webmaster Tools), connect Google and Bing, and start the first runs. Use when the user wants to monitor their site's SEO, search traffic or rankings with Relvato.
argument-hint: "[site URL]"
---

# Set up SEO monitoring

Use the Relvato MCP tools (`list_sites`, `add_site`, `verify_site`, `start_monitoring_for_goals`, `list_checks`, `add_checks`, `trigger_scan`, `list_runs`). Call Relvato's checks **monitors** when talking to the user.

## 1. The site's address

Use `$ARGUMENTS` if given. In Claude Code, look for the production URL in the project (`homepage` in `package.json`, a `CNAME` file, the framework config or the README; don't open `.env` files). Otherwise, or if you find several, ask the user. It must be the live public site.

## 2. Add the site (or reuse it)

Call `list_sites`; if the site is there, use it. Otherwise call `add_site` with the URL and `platform` (`wordpress` or `other`). If the call fails because the user isn't signed in, tell them to sign in to Relvato (there's a free plan): in Claude Code, run `/mcp` and choose the `relvato-seo` server; in the Claude apps, open Settings → Connectors → Relvato. Then try again.

## 3. Prove it's yours

A new site runs only its public monitors, started by hand, until ownership is proven; the SEO monitors' schedules start after proof. For SEO users the quickest proof is often the search engines themselves:

- **Already in Google Search Console as an owner, or verified in Bing Webmaster Tools:** once the user connects that account in the Relvato dashboard (the site's Settings → Search engines), call `verify_site` with `method: "gsc"` or `method: "bing"`. Google counts only an owner of a property that covers the site.
- **Otherwise:** the options in `setup.nextStep` from `add_site`: the verification meta tag (offer to add it to the homepage's `<head>` when the code is in this project, and make the edit only when the user agrees), a DNS TXT record, or the WordPress plugin. Then call `verify_site`.

If `verify_site` isn't ready yet, show its `hint` and wait for the user.

## 4. Add the SEO monitors

Call `start_monitoring_for_goals` with the goal `search`. It adds what the account includes:

- `seo-guard`, `sitemap-health`, `redirect-health`, `i18n-health`, `aeo-ready`: on-site SEO and AI answer engines
- `google-search`, `bing-search`: the engines' own numbers

Tell the user what was added and anything their plan doesn't include.

## 5. Connect Google and Bing

The `google-search` and `bing-search` monitors read the site's Google Search Console and Bing Webmaster Tools numbers. The owner connects each one once in the Relvato dashboard (the site's Settings → Search engines); the access is read-only. You can't connect them from here, so give the user the site's Relvato link.

## 6. First runs

Ask before starting runs, because they count toward the monthly quota. Then call `trigger_scan` with the site and `group: "seo"`, and tell the user what its `tellUser` says about how long they take. Check `list_runs` every couple of minutes, not continuously, and report each result as it finishes.

Finish with a one-line summary of what is now watched, and offer the `seo-health` skill for the on-site findings and the `search-traffic` skill once Google or Bing is connected.
