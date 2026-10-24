---
name: seo-health
description: Review a website's on-site SEO from Relvato's monitors — the SEO integrity of key pages (noindex, robots.txt rules, canonical tags, titles and descriptions), sitemaps that list the right pages, redirects and the canonical host, hreflang for multilingual sites, and readiness for AI answer engines (llms.txt, AI-crawler access, structured data) — and what to fix first. Use when the user asks whether their SEO setup is right, about noindex, robots.txt, sitemaps, redirects or hreflang, or about appearing in ChatGPT, Perplexity or Google's AI Overviews.
argument-hint: "[site URL or name]"
---

# On-site SEO health

Use the Relvato MCP tools (`list_sites`, `site_overview`, `list_checks`, `list_runs`, `get_run`, `get_fix_prompt`, `trigger_scan`, `start_monitoring_for_goals`). Call Relvato's checks **monitors** when talking to the user.

## 1. Which site

Use `$ARGUMENTS` if it names a site; otherwise call `list_sites` and ask if there are several. If the tools aren't available or the user isn't signed in, tell them to connect Relvato and sign in (in Claude: Settings → Connectors; in Claude Code: run `/mcp`).

## 2. Read the SEO monitors

Call `list_checks`, then `list_runs` and `get_run` for the latest run of each. The on-site part of Relvato's SEO / AEO group:

- `seo-guard`: SEO integrity of the key pages, such as a noindex, a robots.txt rule that blocks them, a wrong canonical tag, or a missing title or description, and what changed since the last run
- `sitemap-health`: the sitemaps load and list the pages that should be found
- `redirect-health`: redirects and the canonical host (http to https, www or not) behave
- `i18n-health`: hreflang on multilingual sites
- `aeo-ready`: whether AI answer engines can find and cite the site (llms.txt, AI-crawler access, structured data, server-rendered content)

The search engines' own numbers (Google Search Console and Bing Webmaster Tools traffic, indexing, crawl errors) are the `search-traffic` skill's job.

## 3. Report

Lead with the finding that costs the most search traffic: a noindex or robots.txt block on an important page comes before a missing description. For each finding: the page, what Relvato saw, since when, and the run link. When a finding appeared right after a change on the site (a theme or SEO-plugin update, a deploy), call `get_fix_prompt` and say what changed, as timing, not proven cause.

If the site has none of these monitors, offer to add them with `start_monitoring_for_goals` and the goal `search`, and only with the user's OK.

## 4. Next steps

Give the exact fix: the robots.txt line, the canonical tag, the SEO-plugin setting. For a fix in the site's code, call `get_fix_prompt` for Relvato's brief and help make the change. After it's live, offer to re-run the SEO monitors with `trigger_scan` and `group: "seo"`. Ask first, because runs count toward the monthly quota.
