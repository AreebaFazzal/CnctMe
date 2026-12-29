# Technical SEO Report (auto-generated)

## What this run changed

- `sitemap.xml`: sitemap with 9 URLs
- `robots.txt`: allowed 13 AI crawlers
- Skipped https://cnctme.vercel.app/people: no matching .html file in the repo (built or server-rendered sites need a framework-specific fixer)
- Skipped https://cnctme.vercel.app/signup: no matching .html file in the repo (built or server-rendered sites need a framework-specific fixer)
- Skipped https://cnctme.vercel.app/privacy: no matching .html file in the repo (built or server-rendered sites need a framework-specific fixer)
- Skipped https://cnctme.vercel.app/terms: no matching .html file in the repo (built or server-rendered sites need a framework-specific fixer)
- Skipped https://cnctme.vercel.app/about: no matching .html file in the repo (built or server-rendered sites need a framework-specific fixer)
- Skipped https://cnctme.vercel.app/: no matching .html file in the repo (built or server-rendered sites need a framework-specific fixer)
- Skipped https://cnctme.vercel.app/companies: no matching .html file in the repo (built or server-rendered sites need a framework-specific fixer)
- Skipped https://cnctme.vercel.app/login: no matching .html file in the repo (built or server-rendered sites need a framework-specific fixer)
- Skipped https://cnctme.vercel.app/jobs: no matching .html file in the repo (built or server-rendered sites need a framework-specific fixer)

## AI Rendering & Content Accessibility (AEO Parameter 8)

Most AI crawlers (GPTBot, ClaudeBot, PerplexityBot) do not run JavaScript. Each page was
fetched without JavaScript and its visible text counted (scripts, styles and hidden
elements excluded):

| URL | HTTP | Words without JS | Words rendered | Verdict |
|---|---|---|---|---|
| https://cnctme.vercel.app/people | 200 | 0 | 249 | js_dependent |
| https://cnctme.vercel.app/signup | 200 | 0 | 55 | js_dependent |
| https://cnctme.vercel.app/privacy | 200 | 0 | 316 | js_dependent |
| https://cnctme.vercel.app/terms | 200 | 0 | 339 | js_dependent |
| https://cnctme.vercel.app/about | 200 | 0 | 295 | js_dependent |
| https://cnctme.vercel.app/ | 200 | 0 | 386 | js_dependent |
| https://cnctme.vercel.app/companies | 200 | 0 | 82 | js_dependent |
| https://cnctme.vercel.app/login | 200 | 0 | 46 | js_dependent |
| https://cnctme.vercel.app/jobs | 200 | 0 | 175 | js_dependent |

Pages marked js_dependent / partly_js build their content in the browser. AI crawlers
see little or none of it. Render that content on the server (Next.js server components,
static generation, or pre-rendering) — no robots.txt or sitemap change can fix this.

## AI Discoverability (AEO Parameter 10)

- No orphan pages among the audited URLs (based on the CSV's `internal_links` column).

## HTTPS / mobile viewport / canonical (from the audit CSV)

| URL | HTTPS | Notes |
|---|---|---|
| https://cnctme.vercel.app/people | ✅ | had no canonical tag |
| https://cnctme.vercel.app/signup | ✅ | had no canonical tag |
| https://cnctme.vercel.app/privacy | ✅ | had no canonical tag |
| https://cnctme.vercel.app/terms | ✅ | had no canonical tag |
| https://cnctme.vercel.app/about | ✅ | had no canonical tag |
| https://cnctme.vercel.app/ | ✅ | had no canonical tag |
| https://cnctme.vercel.app/companies | ✅ | had no canonical tag |
| https://cnctme.vercel.app/login | ✅ | had no canonical tag |
| https://cnctme.vercel.app/jobs | ✅ | had no canonical tag |

## What to expect in the next audit

robots.txt, sitemap, llms.txt and canonical tags feed the crawlability and discoverability
parameters, which are about 5–10% of the AI readiness score each. Most of the score comes
from the page content (answers, entities, trust signals), so expect a small change from
these files alone. AI engines also need days to weeks to re-crawl.

## Still to check with a live tool
- Core Web Vitals (LCP, CLS, INP) — PageSpeed Insights
- 404 / 5xx status codes across the whole site — a crawler such as Screaming Frog
- CDN/WAF bot blocking (e.g. Cloudflare bot-fight mode) — robots.txt can't override it
