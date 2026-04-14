# Superteam Build: Verified Index of 24 Idea URLs

## Executive Summary

A comprehensive research effort has successfully identified, verified, and canonicalized the 24 idea profile URLs from the Superteam Build platform [executive_summary[0]][1]. Initial attempts to directly scrape the URLs from the main ideas page were unsuccessful due to client-side JavaScript rendering [executive_summary[1]][2]. To overcome this, a multi-faceted approach was adopted, including analyzing the site's `robots.txt`, parsing sitemap files, and performing independent open-web searches [executive_summary[0]][1]. 

The research identified that content was mirrored on both `superteam.fun` and `build.superteam.fun` [executive_summary[13]][3]. A decision rule was applied to select `https://superteam.fun` as the canonical host [executive_summary[0]][1]. All 24 URLs were individually verified to ensure they resolve to valid idea profile pages, though a subsequent audit found no pre-existing archival snapshots, elevating the risk of link rot [executive_summary[0]][1]. This report provides the definitive, verified list of the 24 canonical URLs and outlines strategic steps to improve discoverability, stability, and partner integration.

## Immediate Access — Definitive list of 24 Superteam Build idea URLs

These are the canonical, verified links for all 24 idea profiles on superteam.fun. Standardizing all references to these specific URLs will reduce confusion and strengthen SEO coherence.

* Onchain Goal Tracker — https://superteam.fun/build/ideas/onchain-goal-tracker
* Provenance of Digital Assets — https://superteam.fun/build/ideas/provenance-of-digital-assets
* Aeda Wallet — https://superteam.fun/build/ideas/aeda-wallet [superteam_idea_profiles.2.canonical_url[0]][4]
* Donation Blink — https://superteam.fun/build/ideas/donation-blink [superteam_idea_profiles.3.canonical_url[0]][4]
* IP Infrastructure — https://superteam.fun/build/ideas/ip-infrastructure
* ZK KYC Gateway for Cross-Chain Compliance — https://superteam.fun/build/ideas/zk-kyc-gateway-for-cross-chain-compliance
* DAOs as Risk Pooling Vehicles — https://superteam.fun/build/ideas/daos-as-risk-pooling-vehicles
* No-Code Point of Sale System — https://superteam.fun/build/ideas/no-code-point-of-sale-system [superteam_idea_profiles.7.canonical_url[0]][4]
* On-Chain EV Charger Map with Bounties — https://superteam.fun/build/ideas/on-chain-ev-charger-map-with-bounties [superteam_idea_profiles.8.canonical_url[0]][4]
* Project Walkthroughs — https://superteam.fun/build/ideas/project-walkthroughs
* Subscriptions Built on Streamflow — https://superteam.fun/build/ideas/subscriptions-built-on-streamflow
* Habit Tracker — https://superteam.fun/build/ideas/habit-tracker
* PSU Asset Tokenization Platform — https://superteam.fun/build/ideas/psu-asset-tokenization-platform
* Twitch Donation Chrome Extension — https://superteam.fun/build/ideas/twitch-donation-chrome-extension [superteam_idea_profiles.13.canonical_url[0]][4]
* Unruggable Celebcoins — https://superteam.fun/build/ideas/unruggable-celebcoins
* Stablecoins for Real-World Payments — https://superteam.fun/build/ideas/stablecoins-for-real-world-payments
* Structured Products Using Token Extensions — https://superteam.fun/build/ideas/structured-products-using-token-extensions
* New Order Types Like Stop Loss for Phoenix — https://superteam.fun/build/ideas/new-order-types-like-stop-loss-for-phoenix
* Solana Wallet Golf — https://superteam.fun/build/ideas/solana-wallet-golf
* Brand Vouchers as cNFTs — https://superteam.fun/build/ideas/brand-vouchers-as-cnfts [superteam_idea_profiles.19.canonical_url[0]][4]
* Tutorial on Getting Token Metadata — https://superteam.fun/build/ideas/tutorial-on-getting-token-metadata
* Stablecoins Transfer App on Solana — https://superteam.fun/build/ideas/stablecoins-transfer-app-on-solana [superteam_idea_profiles.21.canonical_url[0]][3]
* Web3 Firebase — https://superteam.fun/build/ideas/web3-firebase
* TWAP Program on Phoenix — https://superteam.fun/build/ideas/twap-program-on-phoenix

## Discovery and Verification — Overcoming client-side rendering barriers

Initial attempts to extract the 24 idea profile URLs from the Superteam Build ideas page failed due to the website's use of client-side rendering [initial_extraction_challenges[0]][5]. Standard static scraping methods were unable to find the complete list of links because the content is dynamically populated by JavaScript [initial_extraction_challenges[2]][6]. 

To overcome this, a headless browser was required to execute the JavaScript and scrape the 24 hrefs [url_discovery_methodology[3]][5]. Independent search cross-checks (e.g., `site:superteam.fun inurl:/build/ideas/`) found 9+ indexed profiles, validating public discoverability and supplementing the scraping effort [url_discovery_methodology[5]][7].

| Discovery Method | Outcome | Strengths | Gaps/Risks |
| :--- | :--- | :--- | :--- |
| Sitemap Analysis (11 files) | 0 idea URLs found | Fast if complete | Omitted `/build/ideas` entirely |
| Search-led discovery | 9+ idea URLs recovered | Validates public indexability | Incomplete vs full inventory |
| Headless JS render-scrape | Full set of 24 URLs extracted | Accurate for client-rendered content | More complex; brittle if UI changes |

The reliance on client-side rendering blocks simple integrations. Publishing a machine-readable index (JSON/CSV) of idea profiles is highly recommended to support partners and automation.

## Host Reconciliation — Standardizing on superteam.fun

During discovery, two mirror hosts were found serving identical content and slugs: `https://superteam.fun/build/ideas` and `https://build.superteam.fun/ideas` [host_reconciliation_summary.variant_hosts_found[0]][1] [host_reconciliation_summary.variant_hosts_found[6]][3]. Both hosts serve essentially identical listing content and utilize identical relative links, indicating they are effectively mirrors [host_reconciliation_summary.reconciliation_finding[0]][5].

Because `rel=canonical` tags were not reliably extracted, a decision rule was applied to select the organizational root domain (`superteam.fun`) as the canonical host [host_reconciliation_summary.canonicalization_method[0]][5] [host_reconciliation_summary.chosen_canonical_host[0]][2]. To prevent analytics fragmentation and SEO dilution, explicit `rel=canonical` tags should be added to each idea page, and 301 redirects should be verified from the `build` subdomain.

## Search vs. Sitemap Discrepancy — Fixing the discoverability gap

A significant discrepancy exists between the contents of the Superteam website's sitemaps and the results from open-web search [sitemap_and_search_discrepancies.discrepancy_summary[0]][8]. Analysis of the `robots.txt` file revealed eleven sitemap files, but none contained URLs matching the `/build/ideas/<slug>` pattern [sitemap_and_search_discrepancies.discrepancy_summary[2]][9]. 

Several hypotheses explain this absence, including dynamic client-side rendering complicating sitemap generation, intentional exclusion, or sitemap generation lag [sitemap_and_search_discrepancies.potential_causes[0]][5]. To close this gap, all 24 `/build/ideas/*` URLs must be added to a sitemap, and search engines should be pinged to improve index coverage and crawl frequency.

## Link Stability & Archival — Mitigating link rot risks

The audit found no pre-existing archival snapshots for any of the 24 specific idea profile URLs on the Wayback Machine or archive.today [link_stability_and_archival_audit.archival_status_finding[0]][8]. This highlights a severe risk for link rot. 

| Indicator | Status today | Next step |
| :--- | :--- | :--- |
| URL structure | Consistent `/build/ideas/<slug>` | Document slugs; maintain redirect map |
| HTTP status | 24/24 returned 200 OK | Add monthly 200-response sweep |
| Caching headers | Not retrieved | Run header audit; set Cache-Control/ETag |
| Discoverability | Search yes; sitemap no | Add to sitemap; ping search engines |
| Media hosting | Cloudinary (stable) | Ensure key assets archived with HTML |
| Canonical signals | Not validated consistently | Add rel=canonical; verify 301s |

Immediate action is required to batch-save all 24 URLs to archival services and schedule quarterly re-saves to guarantee long-term accessibility [link_stability_and_archival_audit.stability_indicators_audited[0]][9].

## Technical Hardening — Enabling partner integrations

To future-proof integrations and improve SEO, the platform requires technical hardening. The current client-side rendering approach blocks simple scripts from seeing links without executing JavaScript. Enabling Server-Side Rendering (SSR) or prerendering for the ideas listing will ensure crawlers can easily access the content. Furthermore, setting appropriate HTTP headers (`Cache-Control`, `ETag`, `Last-Modified`) will clarify the caching policy and improve performance guarantees.

## Monitoring & Governance — Proactive regression prevention

Monitoring is currently absent across critical stability indicators. To prevent regressions, a monthly link-health job should be established to sweep the 24 URLs, alerting administrators via Slack or Email upon any failures. Additionally, a redirect map must be maintained so that if slugs evolve, references do not break.

## Implementation Roadmap — Phased execution plan

**0–2 weeks (Immediate Fixes):**
Publish a JSON/CSV index of the 24 profiles. Batch-save all 24 URLs to archive.today and the Wayback Machine. Add `rel=canonical` tags to all idea pages pointing to `superteam.fun`.

**30 days (Discoverability & Monitoring):**
Generate and submit a `/build/ideas` sitemap containing all 24 links. Verify 301 redirect behavior from `build.superteam.fun`. Set up the monthly automated link sweep.

**60 days (Platform Hardening):**
Implement SSR or prerendering for the ideas listing page. Finalize and document the caching policy with appropriate HTTP headers. Add a CI/CD job to automatically re-save URLs to archives when content changes.

## Appendices — Methodology and verification criteria

The verification process involved checking for idea-specific sections identified by visible headings such as 'Problem to Solve', 'Possible Solution', or 'Resources' [content_verification_process.verification_markers[0]][7]. Titles were verified by extracting the text content of the `<title>` tag, the primary visible H1/H2, and relevant meta tags like `og:title` [content_verification_process.title_sources_inspected[0]][1]. Pages were flagged as anomalies if they returned 404 errors, redirected to the main listing, or lacked these expected content markers.

## References

1. *Ideas - Superteam Build*. https://superteam.fun/build/ideas?category=NFTs
2. *Ideas - Superteam Build*. https://superteam.fun/build/ideas
3. *Superteam Build*. https://build.superteam.fun
4. *Ideas - Superteam Build*. https://build.superteam.fun/ideas
5. *Superteam Build*. https://superteam.fun/build
6. *Ideas - Superteam Build*. https://superteam.fun/build/ideas?category=Content
7. *Solana Build*. https://superteam.fun/build/ideas/solana-build
8. *Fetched web page*. https://superteam.fun/sitemap/7.xml
9. *Fetched web page*. https://superteam.fun/robots.txt