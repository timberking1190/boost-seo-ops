# Access and capability matrix (tested 2026-12-10)

| System | Status | What works | Limits |
|---|---|---|---|
| GitHub (timberking1190) | Connected but limited | 35 repos, push on all, PRs, auto-merge via REST/CCR | Cannot create repos or list via /user; GraphQL blocked |
| Vercel (team_LspUbWfh92rsJ1BMqujxZlV5) | Connected and verified | 33 projects, domains, deployments, web_fetch of deployed URLs | Production env vars refused (403) per earlier work |
| OpenSEO | Connected and verified | Search Console for 8 projects (no credits), IndexNow, keyword/SERP data (credits) | IndexNow fails on Squarespace (no key file) |
| Google Search Console | Connected through OpenSEO | Clicks, impressions, queries, URL inspection | No sitemap submit tool seen |
| Google Analytics | Available through OpenSEO | Not yet bound per project (to check) | |
| Bing Webmaster Tools | Connected and verified (in browser) | All 7 sites under coachkenking@gmail.com: bluejaysway, boostinnovation.ca, boostmindset.org, grwproject.app, justkenking, plus clearedsport.com and boostsportapps.com added 2026-12-10 with sitemaps | No API tool; read through Chrome. Spare empty Bing account exists under ken@boostinnovation.ca |
| HubSpot / Boost CRM | Connected | Lead data for attribution | Read before writing |
| Scheduled tasks | Connected and verified | Create/update recurring tasks | 4 social tasks disabled: the linked computer was removed |
| Sandbox shell network | Connected but limited | npm, GitHub, boostinnovation.ca, parentmindset.app, coachmindset.app | Most of Ken's sites blocked (justkenking, bluejaysway, clearedsport, grwproject, boostsportapps, pickleballer, officialsmindset); use WebFetch or Vercel fetch instead |
| Claude in Chrome / computer | Unavailable now | | Linked computer removed from account |
| App Store Connect / Google Play | Unavailable | Public listings only | Needs Ken |
| WordPress admin (boostinnovation.ca) | Unavailable directly | Public site read | Needs browser session |
| Squarespace (bluejaysway.com) | Unavailable directly | Public site read | Needs browser session |
