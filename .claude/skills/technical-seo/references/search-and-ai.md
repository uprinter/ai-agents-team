# Search and AI discovery reference

Last verified: **2026-09-06**; provider matrix, AI reporting, abuse rules and
independent research partly re-verified **2026-12-06**. Refresh the official pages relevant to each engagement;
record access dates and changed guidance in the audit, and label unavailable sources
as unverified rather than presenting cached advice as current.

## Provider and purpose matrix

This is a starting inventory, not a robots.txt template; evaluate existing groups,
public/private paths, publishing preferences, and edge policy before proposing changes.

| Surface | Search/retrieval | Training or other control | Official reference |
|---|---|---|---|
| Google Search, AI Overviews, AI Mode | Googlebot, indexing/snippet eligibility, plus the Search Console Search generative AI inclusion control | Google-Extended does not control inclusion/ranking in Google Search | [AI features](https://developers.google.com/search/docs/appearance/ai-features) |
| Gemini Apps / applicable Vertex AI uses | Grounding with Google Search in the Gemini API skips pages that disallow Google-Extended; for the consumer Gemini app this is likely but unverified | Google-Extended covers specified Gemini training AND grounding uses; not a standalone HTTP user-agent. Google intends to support the shared `user-agent: __usage_ai-training` signal in early 2027 | [Google crawler documentation](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers#google-extended), [Firebase grounding](https://firebase.google.com/docs/ai-logic/grounding-google-search) |
| Bing / Copilot | Bingbot and Bing indexing; check current preview directives for each use | Do not assume Google's controls apply to Microsoft | [Bing guidelines](https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a) |
| ChatGPT search | OAI-SearchBot; ChatGPT-User serves user-triggered fetches, not automated search indexing. ChatGPT also uses other search providers; Bing rank is not a ChatGPT proxy (see Independent research) | GPTBot is a separate training preference | [OpenAI bots](https://developers.openai.com/api/docs/bots) |
| Claude search | Claude-SearchBot; Claude-User retrieves for user requests. Web search runs on Brave; Brave does not crawl what Googlebot may not crawl, so blocking Googlebot or a WAF challenge also removes the site from Claude. A second search subprocessor (turbopuffer, since 2026-05) is reported by practitioners, role unknown, unverified | ClaudeBot concerns model development/training | [Anthropic bots](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler), [Brave crawler](https://search.brave.com/help/brave-search-crawler) |
| Perplexity | PerplexityBot supports search; Perplexity-User supports requested retrieval | These are not foundation-model training crawlers | [Perplexity crawlers](https://docs.perplexity.ai/docs/resources/perplexity-crawlers) |

OpenAI documents independent search/training settings; blocking OAI-SearchBot can
exclude content from search answers while navigational links may still appear.
User-requested fetchers do not necessarily follow automated-crawl rules: OpenAI
says robots rules may not apply to ChatGPT-User, Perplexity says its user fetcher
generally ignores them, while Anthropic documents robots controls for Claude-User.
Verify provider-specific behavior; robots.txt is never a confidentiality barrier.

Record one row per provider/purpose with desired policy, effective robots rule,
edge result, evidence date, and verified/unknown state; preserve training opt-outs.
A robots allow rule does not override a WAF challenge, prove indexing, or establish
that a future answer will cite the site; never infer training inclusion from access.

## Practices and corrections

| Topic | Practical rule | Source |
|---|---|---|
| Google AI eligibility | Ordinary search foundations apply; Google says no new machine-readable files, AI text files, markup or Markdown are needed, and there is no ideal length or chunking | [AI features](https://developers.google.com/search/docs/appearance/ai-features), [AI optimization guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) |
| Robots | Crawl control differs from indexing/removal and authentication | [Robots introduction](https://developers.google.com/search/docs/crawling-indexing/robots/intro), [parsing/status rules](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec) |
| Sitemaps | Discover actual location; valid canonical URLs, truthful update dates; submission is a hint | [Sitemap guidance](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap) |
| Canonicals | Align signals; engines may choose a different canonical | [Canonicalization](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls) |
| Rendering | Similar-content dynamic rendering is not automatically cloaking, but is discouraged; this team prefers rendering for everyone | [Dynamic rendering](https://developers.google.com/search/docs/crawling-indexing/javascript/dynamic-rendering) |
| Mobile and hidden content | Preserve substantive content; accordions/tabs are compatible with Google mobile-first indexing, but Microsoft says AI systems may not render hidden content, so keep key answers visible | [Mobile-first guidance](https://developers.google.com/search/docs/crawling-indexing/mobile/mobile-sites-mobile-first-indexing), [Microsoft, 2025-10-08](https://about.ads.microsoft.com/en/blog/post/october-2025/optimizing-your-content-for-inclusion-in-ai-search-answers) |
| Search copy | No hard title/description character limits; truncation and rewriting vary | [Titles](https://developers.google.com/search/docs/appearance/title-link), [snippets](https://developers.google.com/search/docs/appearance/snippet) |
| Structured data | Visible truthful claims, valid syntax and supported feature eligibility are separate checks | [Structured data policies](https://developers.google.com/search/docs/appearance/structured-data/sd-policies) |
| Field performance | Assess LCP/INP/CLS at p75 with device and reporting scope; lab results diagnose | [Web Vitals](https://web.dev/articles/vitals) |
| Useful content | Original evidence, demonstrated experience, clear sourcing and ownership; no word-count or E-E-A-T score target | [People-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) |
| Abuse | No scaled low-value pages, link schemes, doorway content, fabricated evidence, or instructions intended to manipulate AI answers. Google's spam policies now name attempts to manipulate generative AI responses; pages for query fan-out variants made primarily to manipulate rankings or AI responses are scaled content abuse | [Google spam policies](https://developers.google.com/search/docs/essentials/spam-policies), [Bing guidelines](https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a) |
| Freshness notification | Consider IndexNow for additions/updates/deletions on participating engines; accepted submission is not indexed status | [IndexNow protocol](https://www.indexnow.org/documentation) |

## Recent changes that supersede older summaries

Google's [Search generative AI control](https://support.google.com/webmasters/answer/16908024?hl=en)
adds property-level inclusion/exclusion, including inherited parent settings;
inspect the effective setting read-only, alongside robots/snippet controls.
It is separate from ordinary Search ranking/inclusion and training permissions;
a change is a live visibility action needing exact-content approval, not a default
audit step, and an unknown setting must not be assumed enabled.

Google's [Generative AI performance report](https://support.google.com/webmasters/answer/16984139?hl=en)
reports AI Overviews/AI Mode clicks, impressions and CTR by page, country, device
and date, with no query dimension (re-verified 2026-12-06); the documentation
announces global rollout on August 31, 2026, but the report appears only above a
sufficient AI-impression volume, so a new property usually has none. Gemini app and
Search Labs are excluded. Query groups and an AI impression share were reported added
on 2026-12-01 (practitioner report, confirm in the UI). Inspect actual availability
and preserve scope, aggregation, Pacific Time reporting and preliminary-data status;
do not invent queries, position or feature breakdowns the report does not supply.
Exports can turn unavailable values into zeros, so retain missingness from the UI;
do not assume the existing GSC helper/API exposes this report.

Check [Search Console data anomalies](https://support.google.com/webmasters/answer/6211453?hl=en)
before attributing trend changes; this page also records that Google FAQ rich
results stopped appearing from May 7, 2026, so do not propose FAQ markup for that
benefit (useful visible FAQs can still serve readers).
These newer help pages qualify the older AI-features guide; preserve the newer
specific behavior rather than treating one overview as complete forever.

## Independent research

Observational evidence, not provider guidance; cite it as `[documented]` research
with its scope, never as a guaranteed effect. Read 2026-11-04.

[Chen and Koudas, arXiv:2610.15033](https://arxiv.org/html/2610.15033v1) studied
ChatGPT, Gemini and Perplexity citations over 90 days (English, US market),
comparing pages within the same site:
- Each URL ChatGPT cited was in its own search results; about 97% of those
  retrieved pages were absent from Google's top 50 and 99% from Bing's top 30.
  OAI-SearchBot access and the engine's own retrieval matter more than Google/Bing rank.
- Pages whose main text needs JavaScript got about 10.6% fewer Gemini citations
  (significant); ChatGPT and Perplexity effects were not significant.
- Query match in the title and best paragraph was the only robust page-level effect;
  FAQ blocks, schema, length, headings, lists and tables showed none within sites.
- Two same-day ChatGPT runs shared about 15% of cited pages; citations drift over weeks.

Read 2026-12-06:
- [arXiv:2610.15382](https://www.searchenginejournal.com/openais-api-only-partly-matched-chatgpts-citations-paper-finds/593304/)
  (80 questions × 20 runs, two ChatGPT models): Google results alone accounted for
  6.4–9.4% of cited pages; 40.8–44.5% of pages appeared in only one of 20 runs.
  Measure at domain level, repeat runs, and re-baseline after a model change.
- [Sistrix](https://www.sistrix.com/blog/ai-citation-drift/): about 74% of domains in
  ChatGPT answers are new every week; AI Overviews are fully stable for just over half
  of queries.
- [Ahrefs](https://ahrefs.com/blog/llmstxt-study/): of ~38,000 domains with a valid
  `llms.txt`, 97% saw no request for it in May 2026.

## Measurement limits

- Google AI data remains part of overall Web reporting as well as its dedicated
  report; do not add the two together or invent an unsupported dimension.
- Bing's AI Performance report exposes citations on its supported experiences;
  capture availability, date range and metric definitions, not universal LLM rank.
  See [report documentation](https://www.bing.com/webmasters/help/ai-performance-9f8e7d6c)
  and [launch explanation](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview).
  Since 2026-06 it adds Intents, Topics, Citation Share and Compare (preview) for
  Copilot, Bing and select partners; ChatGPT is not covered
  ([Bing, 2026-06-16](https://blogs.bing.com/search/June-2026/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare)).
- Observed AI referrals/conversions, visible citations, unlinked mentions, bot visits,
  and manual prompt samples measure different things; keep them separate.
  Missing referrers, sampling, personalization and model changes limit attribution.
- `llms.txt` can serve particular documentation consumers, but is not a universal
  discovery standard or proven citation/ranking boost; special formats, answer-first
  sections and tables need user value, not claims of a guaranteed AI ranking factor.

## Maintenance rule

Before each audit, recheck platform controls, bots, spam policies, schema eligibility,
and reporting features used in recommendations; update this reference when material
facts change, with the official URL and verification date.
Retain useful stable principles, and document uncertainty instead of chasing every
new SEO/GEO label; no practice guarantees placement in search or LLM responses.
