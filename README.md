# Exa vs Tavily (2026): which search API fits your agent?

Exa and Tavily both give an AI agent web search with page content, an MCP server and SDKs, so for many agents either works. The practical differences are in shape. Exa returns up to 100 results per call (Tavily up to 20) and lets you choose text, highlights or a summary per result, plus result categories such as company, news and people. Tavily returns results with optional raw page content and an optional generated answer in the same call, with topic modes for general, news and finance. Pick Exa when your agent needs many results or entity-style categories; pick Tavily when you want a ready answer next to the sources.

> Disclosure: written by Keith Zhai, who works at TinyFish, maker of TinySearch, a web search API built for agents (a third option mentioned at the end). Every cell paraphrases Exa's and Tavily's own docs (linked), read Dec 17 to 22, 2026; search references re-read Dec 22. Prices and usage limits are left out on purpose because they change often; check each provider's pricing page. Either vendor is welcome to open an issue or PR to correct a row.

## Side by side

| | [Exa](https://exa.ai/docs/reference/search) | [Tavily](https://docs.tavily.com/documentation/api-reference/endpoint/search) |
|---|---|---|
| Results per call | `numResults` 1 to 100 | `max_results` 0 to 20 |
| Search mode | `type`: auto (default), lite, deep-lite, deep | `search_depth`: basic (default), advanced, fast, ultra-fast |
| Page content in the search call | `contents`: text, highlights or summary (summary can follow a JSON schema) | `include_raw_content` |
| Generated answer | Answer is listed among Exa's products; `type` deep does multi-step research with synthesis | Optional answer in the same search call |
| Result modes | `category` (company, news, people, financial report and more) is marked legacy: the docs say to describe the kind of page in the query instead | `topic`: general, news, finance |
| Date filters | `startPublishedDate`, `endPublishedDate` | `time_range`, or `start_date` / `end_date` |
| Domain filters | `includeDomains`, `excludeDomains` (hostnames, path prefixes or wildcard subdomains) | `include_domains`, `exclude_domains`; `include_domains_mode` restrict (default) or prefer |
| Location | `userLocation`: a country code, or an object with country and optional coordinates | `country` (with topic general; boosts matching results rather than filtering) |
| Safety filter | `moderation` | `safe_search` (not for the fast depths) |
| Read given URLs | [Contents API](https://exa.ai/docs/contents/quickstart.md), including subpages | [Extract](https://docs.tavily.com/documentation/api-reference/endpoint/extract): 1 to 20 URLs, Markdown or text |
| Crawl a site | Subpages through Contents | [Crawl](https://docs.tavily.com/documentation/api-reference/endpoint/crawl) with depth, breadth, path filters and instructions; Map listed in the API reference |
| Research beyond one search | `type` deep and deep-lite; [Exa Agent](https://exa.ai/docs/agent/quickstart.md) | Research section listed in the API reference |
| MCP server | mcp.exa.ai/mcp | mcp.tavily.com/mcp |

## What comes back

| Field | Exa (`results[]`) | Tavily (`results[]`) |
|---|---|---|
| Title, URL | `title`, `url` | `title`, `url` |
| Short text | `highlights` (array), or `summary` | `content` |
| Full page | `text` (when requested in `contents`) | `raw_content` (when `include_raw_content` is set) |
| Date | `publishedDate` | `published_date` (when requested, or with topic news) |
| Author | `author` | not in the result schema |
| Ranking signal | order of results | `score` |
| Extra | `subpages`, `entities`, `image`, `favicon`; `extras` (links, image links, code blocks) when requested | `favicon`, `images` (when requested) |

Sources: [Exa search reference](https://exa.ai/docs/reference/search), [Tavily search reference](https://docs.tavily.com/documentation/api-reference/endpoint/search). If your agent code reads one shape, write a small adapter (`title`, `url`, `text`) so you can swap providers without touching the prompt.

## Add both to Claude Code over MCP

```bash
# Tavily: OAuth sign-in by default (an API key also works)
claude mcp add tavily --transport http https://mcp.tavily.com/mcp/

# Exa: keyless search and fetch; add "?login" for OAuth, or send an x-api-key header
claude mcp add --transport http exa https://mcp.exa.ai/mcp
```

Tools exposed, per each provider's MCP page: Tavily `tavily_search`, `tavily_extract`, `tavily_crawl`, `tavily_map`, `tavily_research` ([docs](https://docs.tavily.com/documentation/mcp)); Exa `web_search_exa`, `web_fetch_exa`, plus opt-in `web_search_advanced_exa` and, when signed in, `agent_run` ([docs](https://exa.ai/docs/reference/exa-mcp)).

## Choose by what your agent does

| Your agent... | Lean toward | Why, from the docs |
|---|---|---|
| Builds lists of companies or people | Exa | Up to 100 results per call; the docs now suggest naming the kind of page in the query (the `category` filter is marked legacy) |
| Answers a user question with sources in one step | Tavily | Results and an optional answer come back together |
| Reads a whole docs site | Tavily | Crawl and Map endpoints |
| Needs short evidence passages, not whole pages | Exa | `highlights` per result |
| Needs finance or news modes | Tavily | `topic` news and finance; Exa's `category` filter still exists but is marked legacy |

## Same task in both

```python
from exa_py import Exa
from tavily import TavilyClient

q = "EU AI Act guidance for general-purpose AI models"

exa_hits = Exa(api_key=EXA_API_KEY).search(q, type="auto", contents={"highlights": True})
tavily_hits = TavilyClient().search(q, topic="news", include_raw_content=True)
```

## FAQ

**Which one returns more results per call?** Exa: `numResults` up to 100. Tavily: `max_results` up to 20.

**Which one gives an answer, not just links?** Tavily can return a generated answer in the same search call. Exa's deep search types do multi-step research with synthesis.

**Can I use either without an API key?** Over MCP, Exa documents a keyless mode for search and fetch, and Tavily's remote MCP signs in with OAuth by default. The REST APIs take an API key.

**Is one more accurate?** That depends on your queries. Run the one-hour test below on your own logs; published benchmarks change and are often run by one of the vendors.

## A third option

If your agent skims many results and reads only a few pages, a search API that returns ranked snippets first and full text on request can keep the context small. TinySearch (TinyFish) works this way: [search](https://docs.tinyfish.ai/tinysearch/api/search) with web, news and research-paper modes returns snippets, and [TinyFetch](https://docs.tinyfish.ai/tinyfetch/index.md) reads full text for up to 10 chosen URLs ([search, then fetch](https://docs.tinyfish.ai/tinysearch/how-to/search-then-fetch.md)). Brave Search API and Parallel are also worth a test; see the related pages below.

## How to decide in an hour

1. Take 20 queries from your agent's real logs.
2. Run each through both APIs with the same filters.
3. For each query, mark whether the top 5 results contain what the agent needed, and how much text you had to pass to the model.
4. Check each provider's pricing and limits page before you commit.

Code to score steps 1 to 3 (recall and MRR at k, errors counted, where the two disagree): [How do I compare search APIs on my own queries before choosing one?](https://keithzhai.hashnode.dev/how-do-i-compare-search-apis-on-my-own-queries-before-choosing-one)

## Independent benchmarks

- [ScrapingBench](https://www.scrapingbench.com/search) ([opencoredev/scraping-bench](https://github.com/opencoredev/scraping-bench)), v2 run of Oct 19, 2026. **Search track** (30 tasks, answers script-checked against official sources): Linkup 28/30; Firecrawl and TinyFish 26/30; Context.dev 25/30; String 23/30; You.com and Browserbase 21/30. The page marks the gaps between Linkup and the 26/30 group as possibly chance. **Scrape track** ([results](https://www.scrapingbench.com/scrape), 40 tasks): TinyFish 31/40, 7th of 10, behind Context.dev 38/40 and Firecrawl 32/40, among others; in the newer v3.1 scrape run (Nov 25, 2026, different tasks) TinyFish scored 47%, 4th of 6. Exa, Tavily, Brave, Parallel and SerpApi were not in these runs. Checked Dec 22, 2026.
- [search-api-hillclimb](https://github.com/Chinteyley/search-api-hillclimb), Nov 8, 2026: ten providers, the weakest dropped each round. TinyFish scored 55/60 and dropped out after the qualifier (24 questions). In the coding round (36 questions) TinyFish 34/36, same as Tavily and Firecrawl; Exa, Parallel, Context.dev and You.com 36/36. Checked Dec 22, 2026.

## Related comparisons

- [Agentic search APIs for autonomous agents](https://github.com/KeithZhai/agentic-search-apis)
- [Best search API for AI apps](https://github.com/KeithZhai/best-search-api-for-ai-apps)
- [Best search APIs by use case](https://github.com/KeithZhai/best-search-apis)
- [Bing Search API alternatives](https://github.com/KeithZhai/bing-search-api-alternatives)
- [Exa alternatives](https://github.com/KeithZhai/exa-alternatives)
- [Firecrawl alternatives](https://github.com/KeithZhai/firecrawl-alternatives)
- [Google Custom Search JSON API alternatives](https://github.com/KeithZhai/google-custom-search-api-alternatives)
- [Perplexity Sonar API alternatives](https://github.com/KeithZhai/perplexity-sonar-api-alternatives)
- [SerpApi alternatives](https://github.com/KeithZhai/serpapi-alternatives)
- [Tavily alternatives](https://github.com/KeithZhai/tavily-alternatives)
- [Web search APIs for agents: feature matrix](https://github.com/KeithZhai/web-search-apis-for-agents)
- Browser side: [Browserbase alternatives](https://github.com/KeithZhai/browserbase-alternatives), [Letting an AI agent use sites that need a login](https://github.com/KeithZhai/ai-agent-website-login)
- Data: [search freshness spot check, 8 developer questions, Dec 16, 2026](https://huggingface.co/datasets/keithzhai/search-freshness-check) (Hugging Face dataset; method and raw results); write-up: [Do web search APIs find answers that changed this week?](https://keithzhai.hashnode.dev/do-web-search-apis-find-answers-that-changed-this-week-a-small-reproducible-check)
- How-tos with Exa and Tavily code side by side: [restrict an agent's web search to specific sites and a date range](https://keithzhai.hashnode.dev/how-do-i-restrict-an-ai-agent-s-web-search-to-specific-sites-and-a-date-range); [get full page content with search results in LangChain](https://keithzhai.hashnode.dev/how-do-i-get-full-page-content-with-web-search-results-in-langchain)
- Articles: [Top agentic web search APIs (2026): 5 compared from their docs](https://keithzhai.hashnode.dev/top-agentic-web-search-apis-2026-5-compared-from-their-docs); [How do I give an AI agent web search that keeps working when one provider fails?](https://keithzhai.hashnode.dev/how-do-i-give-an-ai-agent-web-search-that-keeps-working-when-one-provider-fails); [How do I log and audit every web search my AI agent makes?](https://keithzhai.hashnode.dev/how-do-i-log-and-audit-every-web-search-my-ai-agent-makes)

License: CC BY 4.0. Corrections welcome as issues or pull requests.
