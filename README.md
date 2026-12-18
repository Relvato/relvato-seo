# Relvato SEO Monitoring

SEO monitoring your AI assistant can run: your Google Search Console and Bing Webmaster Tools numbers against their usual, and the on-site SEO behind them.

[SEO monitoring](https://www.relvato.com/monitoring/search) · [Developer docs](https://www.relvato.com/developers) · [relvato.com](https://www.relvato.com) · [Privacy](https://www.relvato.com/privacy)

---

A search drop is usually found weeks late, in a monthly report. [Relvato](https://www.relvato.com) watches it every day and
tells you the day it happens, with what changed on the site just before: a plugin or theme update, a deploy, a noindex
that slipped in.

This plugin brings Relvato's SEO monitoring into Claude:

- **Google Search Console and Bing Webmaster Tools:** clicks, impressions, click-through rate and average position, each
  against the site's own usual for that weekday; pages in Google's results and in Bing's index; the pages and queries
  losing the most ground; crawl errors and sitemaps; Google's URL Inspection and Bing's last crawl of your key pages.
- **On-site SEO:** noindex, robots.txt rules, canonical tags, titles and descriptions on key pages; sitemaps that list
  the right pages; redirects and the canonical host; hreflang on multilingual sites, and pages that redirect visitors
  by their browser language.
- **AI search:** whether ChatGPT, Perplexity and Google's AI Overviews can find and cite the site: llms.txt, AI-crawler
  access, structured data and server-rendered content.

It works on any website and goes deepest on WordPress and WooCommerce.

## Skills

| Skill | What it does |
| --- | --- |
| `search-traffic` | Explains the site's Google Search Console and Bing Webmaster Tools numbers against its usual: clicks, impressions, position, pages in the index, the pages and queries losing ground, crawl errors and sitemaps, and what changed on the site before a drop. |
| `seo-health` | Reviews on-site SEO: noindex, robots.txt, canonicals and titles on key pages, sitemaps, redirects, hreflang, and readiness for AI answer engines, with the fix for each finding. |
| `seo-setup` | Adds the site and the SEO monitors, runs the public ones right away and shows the results, then explains what proving the site is yours adds and every way to do it (Google Search Console or Bing can vouch for it), and how to connect Google and Bing. |

You can also just ask, for example "Why did my Google traffic drop last week?" or "Is my sitemap listing the right pages?".

## How it connects

This plugin connects Claude to Relvato's **hosted** [Model Context Protocol](https://modelcontextprotocol.io) server.
Nothing runs on your computer: the server runs at Relvato, and the first time you **sign in to Relvato** on Relvato's
own sign-in page. There's a free plan.

| | |
| --- | --- |
| **Endpoint** | `https://app.relvato.com/api/mcp/seo` |
| **Transport** | Streamable HTTP |
| **Sign-in** | OAuth with your Relvato account (you can create a free one while signing in) |

The plugin has no code of its own: it adds that server and three skills, which are written instructions for Claude.
Claude sends your requests to that server only, after you sign in. Connecting Google Search Console or Bing Webmaster
Tools happens once, in the Relvato dashboard, with read-only access. How Relvato handles your data, including what it
reads from Google and Bing, is in the [privacy policy](https://www.relvato.com/privacy).

It's the same server as Relvato's main plugin and connector, with the same account, sites and tools; they cover every
monitoring group (uptime, checkout, security, speed, visual changes, domain and compliance as well as SEO). This plugin
has its own address only so Relvato can tell which plugin a connection came from. If you add both, Claude lists them as
two servers and you sign in to each once.

## What the tools can start, send or change

Most tools only read your Relvato account. These ones do more, and Claude uses them only when you ask:

- **Start runs:** `trigger_scan` runs monitors against your website. Runs count toward your plan's monthly runs, so the
  skills ask before they start any.
- **Change your Relvato account:** adding a site or monitors, monitor schedules and options, alert timing, and which
  findings count (ignoring a finding stops it from alerting until you undo it).
- **Send:** `send_test_alert` sends one test message to the alert destinations you already set up, and
  `report_false_positive` emails a run's details and your note to Relvato's support team.
- **Change a WordPress site:** `apply_fix` (the one fix a run proposes) and `start_safe_update` (update or deactivate a
  vulnerable plugin) act on the live site through the Relvato WordPress plugin, only with your confirmation.

The tools never pay, change who receives alerts, or delete a site or your account.

## License

MIT
