<p align="center">
  <img src="https://www.relvato.com/logo-512.png" alt="Relvato" width="96" height="96">
</p>

<h1 align="center">Relvato SEO Monitoring</h1>

<p align="center">
  SEO monitoring your AI assistant can run: your Google Search Console and Bing Webmaster Tools numbers against their usual, and the on-site SEO behind them.<br>
  <a href="https://www.relvato.com/monitoring/search">SEO monitoring</a> ·
  <a href="https://www.relvato.com/developers">Developer docs</a> ·
  <a href="https://www.relvato.com">relvato.com</a>
</p>

---

A search drop is usually found weeks late, in a monthly report. [Relvato](https://www.relvato.com) watches it every day and
tells you the day it happens, with what changed on the site just before: a plugin or theme update, a deploy, a noindex
that slipped in.

This plugin brings Relvato's SEO monitoring into Claude:

- **Google Search Console and Bing Webmaster Tools:** clicks, impressions, click-through rate and average position, each
  against the site's own usual for that weekday; pages in Google's results and in Bing's index; the pages and queries
  losing the most ground; crawl errors and sitemaps; Google's URL Inspection and Bing's last crawl of your key pages.
- **On-site SEO:** noindex, robots.txt rules, canonical tags, titles and descriptions on key pages; sitemaps that list
  the right pages; redirects and the canonical host; hreflang on multilingual sites.
- **AI search:** whether ChatGPT, Perplexity and Google's AI Overviews can find and cite the site: llms.txt, AI-crawler
  access, structured data and server-rendered content.

It works on any website and goes deepest on WordPress and WooCommerce.

## Skills

| Skill | What it does |
| --- | --- |
| `/relvato-seo:search-traffic [site] [google\|bing]` | Explains the site's Google Search Console and Bing Webmaster Tools numbers against its usual: clicks, impressions, position, pages in the index, the pages and queries losing ground, crawl errors and sitemaps, and what changed on the site before a drop. |
| `/relvato-seo:seo-health [site]` | Reviews on-site SEO: noindex, robots.txt, canonicals and titles on key pages, sitemaps, redirects, hreflang, and readiness for AI answer engines, with the fix for each finding. |
| `/relvato-seo:seo-setup [url]` | Adds the site and the SEO monitors, runs the public ones right away and shows the results, then explains what proving the site is yours adds and every way to do it (Google Search Console or Bing can vouch for it), and how to connect Google and Bing. |

You can also just ask, for example "Why did my Google traffic drop last week?" or "Is my sitemap listing the right pages?".

## Install

**Claude (web, desktop, mobile) and Cowork:** add Relvato SEO Monitoring from Claude's directory, then sign in to Relvato
when Claude asks. There's a free plan.

**Claude Code:**

```bash
claude plugin marketplace add Relvato/relvato-seo
claude plugin install relvato-seo@relvato-seo
```

Then run `/mcp`, choose the `relvato-seo` server and sign in.

Connecting Google Search Console or Bing Webmaster Tools happens once, in the Relvato dashboard (the site's
Settings → Search engines), with read-only access.

## What the plugin connects to

The plugin has no code of its own: it adds Relvato's hosted MCP server, at this plugin's own address
(`https://app.relvato.com/api/mcp/seo`), and three skills, which are written instructions for Claude. Claude sends your requests to that server only, after you sign in to
Relvato. Starting runs counts toward your plan's monthly runs, so the skills ask before they start any. How Relvato handles
your data, including what it reads from Google and Bing, is in the [privacy policy](https://www.relvato.com/privacy).

It's the same server as Relvato's main plugin and connector, with the same account, sites and tools; they cover every
monitoring group (uptime, checkout, security, speed, visual changes, domain and compliance as well as SEO). This plugin
has its own address only so Relvato can tell which plugin a connection came from. If you add both, Claude lists them as
two servers and you sign in to each once.

## License

MIT
