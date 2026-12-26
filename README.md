<img src="assets/logo.svg" width="56" alt="Groundsocial logo">

# Groundsocial MCP server

[![Groundsocial MCP connector](https://glama.ai/mcp/connectors/io.github.shivanshmehendiratta/groundsocial/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.shivanshmehendiratta/groundsocial)

Public social and web data for your AI agent, over MCP. One key, one credit balance, 80+ platforms and 700+
tools: Reddit, X, TikTok, Instagram, YouTube, LinkedIn, Bluesky, Threads, Hacker News, GitHub, Google Search, Amazon,
App Store, Google Play, Spotify, Twitch, Trustpilot, Zillow and more. Every response keeps the platform's own JSON shape
(Reddit Things and Listings, X API v2 objects, YouTube Data API resources), so there is no new schema to learn.

- Remote MCP server: `https://api.groundsocial.dev/mcp` (Streamable HTTP, OAuth 2.1 or an API key as a Bearer token)
- REST API: `https://api.groundsocial.dev/v1/<platform>/...` ([OpenAPI](https://api.groundsocial.dev/openapi.json))
- Website and docs: [groundsocial.dev](https://groundsocial.dev) · [MCP docs](https://groundsocial.dev/docs/mcp) ·
  [llms.txt](https://groundsocial.dev/llms.txt)
- Free to try: 100 credits on sign-up, no card. Listing tools needs no sign-in at all.

This repo holds the client configs, examples and registry metadata for the hosted server. The server itself runs on
our infrastructure; there is nothing to install.

## Connect

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=groundsocial&config=eyJ1cmwiOiJodHRwczovL2FwaS5ncm91bmRzb2NpYWwuZGV2L21jcD9wbGF0Zm9ybXM9cmVkZGl0LHlvdXR1YmUsaGFja2VybmV3cyJ9)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Groundsocial-0098FF?logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=groundsocial&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.groundsocial.dev%2Fmcp%3Fplatforms%3Dreddit%2Cyoutube%2Chackernews%22%7D)

Both buttons connect Reddit, YouTube and Hacker News (67 tools) and sign in with OAuth; change `?platforms=` for others.

Get a key at [groundsocial.dev/app](https://groundsocial.dev/app/sign-in?new=1) (keys start with `gs_live_`), or use
OAuth in clients that support it and skip the key.

### Claude Code

```bash
# OAuth in the browser
claude mcp add --transport http groundsocial https://api.groundsocial.dev/mcp

# or with a key
claude mcp add --transport http groundsocial https://api.groundsocial.dev/mcp \
  --header "Authorization: Bearer $GROUNDSOCIAL_API_KEY"
```

### Claude Desktop and Claude.ai

Settings → Connectors → Add custom connector → `https://api.groundsocial.dev/mcp`, then sign in when asked.

For a Claude Desktop config file with a key, bridge the remote server with `mcp-remote`:

```json
{
  "mcpServers": {
    "groundsocial": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://api.groundsocial.dev/mcp",
        "--header",
        "Authorization: Bearer ${GROUNDSOCIAL_API_KEY}"
      ],
      "env": { "GROUNDSOCIAL_API_KEY": "gs_live_..." }
    }
  }
}
```

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "groundsocial": {
      "url": "https://api.groundsocial.dev/mcp",
      "headers": { "Authorization": "Bearer gs_live_..." }
    }
  }
}
```

Leave out `headers` to sign in with OAuth instead.

### VS Code (GitHub Copilot)

`.vscode/mcp.json`:

```json
{
  "inputs": [
    { "type": "promptString", "id": "groundsocial-key", "description": "Groundsocial API key", "password": true }
  ],
  "servers": {
    "groundsocial": {
      "type": "http",
      "url": "https://api.groundsocial.dev/mcp",
      "headers": { "Authorization": "Bearer ${input:groundsocial-key}" }
    }
  }
}
```

### Cline

`cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "groundsocial": {
      "type": "streamableHttp",
      "url": "https://api.groundsocial.dev/mcp",
      "headers": { "Authorization": "Bearer gs_live_..." }
    }
  }
}
```

### Gemini CLI

This repo is a Gemini CLI extension. It connects Reddit, X, TikTok, Instagram, YouTube, Google and Hacker News
(157 tools) and asks for your key once:

```bash
gemini extensions install https://github.com/groundsocial/groundsocial-mcp
```

To connect other platforms, edit `?platforms=` in `gemini-extension.json` (ids are in
[the platform list](https://api.groundsocial.dev/v1/platforms)).

### Grok Build

This repo is also a Grok Build plugin (`.grok-plugin/plugin.json` and `.mcp.json`). It connects the same seven
platforms as the Gemini extension, signs in with OAuth on first connect, and ships the agent skill in
[`skills/groundsocial`](skills/groundsocial/SKILL.md).

### Windsurf, Zed and other clients

Any client that speaks Streamable HTTP can use the URL above with an `Authorization: Bearer <key>` header. Clients
that only speak stdio can use `npx -y mcp-remote https://api.groundsocial.dev/mcp --header "Authorization: Bearer <key>"`.
More configs are in [`examples/`](examples).

### ChatGPT

Add a connector with the URL `https://api.groundsocial.dev/mcp` and sign in when asked.

## What you can ask

Once connected, ask in plain words and the agent picks the tools:

- "Find the most discussed Reddit threads about Cursor vs Windsurf this month and summarise the complaints."
- "Get the transcript of youtube.com/watch?v=dQw4w9WgXcQ and the top 50 comments."
- "Pull the last 20 posts from @vercel on X with view counts."
- "Search TikTok for 'easy dinner recipes' and list the creators with over 100k followers."
- "What do Trustpilot reviews say about linear.app?"
- "Google 'best crm for startups' in the US and scrape the top 3 results as Markdown."

Some of the 700+ tools:

| Tool | Credits | Returns |
| --- | --- | --- |
| `reddit_search_posts` | 2 | Search posts across Reddit or in one subreddit |
| `reddit_post_get` | 1 | One post with its full comment tree |
| `x_tweet_get` | 1 | A post with author, metrics incl. views, media and top replies |
| `x_user_tweets` | 1 | The latest posts of an X account |
| `tiktok_search_videos` | 1 | TikTok videos for a keyword |
| `instagram_user_get` | 1 | A public Instagram profile |
| `youtube_video_transcript` | 2 | A video's transcript with timestamps |
| `linkedin_company_get` | 5 | A public LinkedIn company page |
| `google_search_web` | 1 | Google web results with knowledge graph and People Also Ask |
| `web_scrape_get` | 1 | Any public page as Markdown, HTML, links and metadata |
| `amazon_product_search_get` | 1 | Amazon search in 13 marketplaces |
| `search_everywhere_get` | metered | One query across Reddit, X, Bluesky, TikTok, YouTube, HN and more, merged |
| `utility_plan_get` | 0 | A task in plain words turned into a chain of calls with a cost estimate |

The full list, with every endpoint and price, is in [PLATFORMS.md](PLATFORMS.md). You can also list the tools
yourself without a key:

```bash
curl -s https://api.groundsocial.dev/mcp \
  -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## One MCP server per platform

Add `?platforms=<id>` to the server URL and your agent sees only that platform's tools plus the free `utility_*` and
account tools. That keeps the tool list small, so the model picks the right tool faster and you spend fewer context
tokens. Every response below is a real call made on 2026-12-26 through `tools/call` on the hosted server, trimmed
with `…` for length. Prices are per call in credits (1 credit = $0.001 on the Starter pack).

### X (Twitter) MCP server

Read public X profiles, posts, threads, replies, lists, communities, Spaces and trends without an X developer account.
23 tools.

```bash
claude mcp add --transport http groundsocial-x "https://api.groundsocial.dev/mcp?platforms=x"
```

| Tool | Credits | Returns |
| --- | --- | --- |
| `x_user_get` | 1 | A public profile: bio, follower and post counts, verification, pinned post |
| `x_user_tweets` | 1 | The latest posts of an account, newest first (about 20) |
| `x_tweet_get` | 1 | One post with author, metrics incl. views, media and quoted post |
| `x_tweet_thread` | 1 | A whole thread in order, from any post in it |
| `x_tweet_transcript` | 2 | The transcript of the video in a post |
| `x_trends_topics` | 1 | Trending topics for a country or worldwide |
| `x_search_tweets` | 10 | Recent posts with X's search operators (beta, logged-in sessions we supply) |
| `x_tweet_replies` | 5 | Replies to a post, paginated (beta, logged-in sessions) |

Ask: "How many followers does @vercel have and what's in their bio?"

```json
{"method": "tools/call", "params": {"name": "x_user_get", "arguments": {"username": "vercel"}}}
```

```json
{
  "data": {
    "data": {
      "id": "4686835494",
      "name": "Vercel",
      "username": "vercel",
      "created_at": "2016-01-01T03:49:12.000Z",
      "description": "Agentic Infrastructure for apps and agents.",
      "location": "San Francisco & Global",
      "verified": true,
      "verified_type": "business",
      "public_metrics": {
        "followers_count": 485168,
        "following_count": 10,
        "tweet_count": 2008,
        "like_count": 1354,
        "media_count": 347
      },
      "pinned_tweet_id": "2135162131888611345",
      …
    },
    "includes": {}
  },
  "cost_credits": 1
}
```

The shape is X API v2 (`data`, `includes`, `public_metrics`), so code written for the official API reads it as is.

### Instagram MCP server

Public Instagram profiles, posts, reels, comments, highlights, hashtags, places and search, no Instagram login and no
Meta app review. 28 tools.

```bash
claude mcp add --transport http groundsocial-instagram "https://api.groundsocial.dev/mcp?platforms=instagram"
```

| Tool | Credits | Returns |
| --- | --- | --- |
| `instagram_user_get` | 1 | A public profile: bio, links, follower and post counts, highlights |
| `instagram_user_posts` | 1 | An account's posts, 12 a page, with like, comment and play counts |
| `instagram_user_reels` | 1 | An account's reels, 12 a page, with play counts |
| `instagram_post_get` | 1 | One post or reel: caption, counts incl. plays, media, tags |
| `instagram_post_comments` | 2 | Comments on a post or reel, about 20 a page |
| `instagram_search_hashtag` | 1 | Posts and reels carrying a hashtag |
| `instagram_user_engagement` | 2 | Engagement metrics over an account's latest posts |
| `instagram_user_batch` | 5 | Up to 25 profiles in one call |

Ask: "How many followers does National Geographic have on Instagram?"

```json
{"method": "tools/call", "params": {"name": "instagram_user_get", "arguments": {"username": "natgeo", "trim": "true"}}}
```

```json
{
  "data": {
    "user": {
      "pk": "787132",
      "username": "natgeo",
      "full_name": "National Geographic",
      "biography": "Step into wonder and find your inner explorer with National Geographic 🌎",
      "is_verified": true,
      "is_private": false,
      "follower_count": 266986500,
      "following_count": 195,
      "has_clips": true,
      "threads_username": "natgeo",
      "highlights": [{ "id": "18194432452421322", "title": "Gift Guide", … }, …],
      …
    },
    …
  },
  "cost_credits": 1
}
```

`trim: "true"` skips the recent posts; leave it out to get them in the same call for the same price.

### YouTube MCP server

Transcripts, comments, channels, Shorts, playlists, search and trending, without a YouTube Data API key or its
10,000-unit daily quota. 29 tools.

```bash
claude mcp add --transport http groundsocial-youtube "https://api.groundsocial.dev/mcp?platforms=youtube"
```

| Tool | Credits | Returns |
| --- | --- | --- |
| `youtube_video_transcript` | 2 | Timestamped segments and full text, in any available language |
| `youtube_video_get` | 1 | A video or Short: exact views, likes, comments, channel |
| `youtube_video_comments` | 1 | Comments, top or newest first, paginated |
| `youtube_channel_get` | 1 | A channel: about, subscriber, video and view counts |
| `youtube_channel_videos` | 1 | A channel's videos, latest, popular or oldest first |
| `youtube_search_videos` | 1 | Search videos, Shorts, channels or playlists |
| `youtube_video_transcript_batch` | 15 | Transcripts of up to 10 videos in one call |
| `youtube_shorts_trending` | 5 | About 45 popular Shorts with full details |

Ask: "Get the English transcript of youtube.com/watch?v=dQw4w9WgXcQ."

```json
{"method": "tools/call", "params": {"name": "youtube_video_transcript", "arguments": {"id": "dQw4w9WgXcQ", "language": "en"}}}
```

```json
{
  "data": {
    "kind": "youtube#transcript",
    "videoId": "dQw4w9WgXcQ",
    "languageCode": "en",
    "languageName": "English",
    "isAutoGenerated": false,
    "isTranslated": false,
    "text": "[♪♪♪] ♪ We're no strangers to love ♪ ♪ You know the rules and so do I ♪ …",
    "segments": [
      { "startMs": 1360, "durationMs": 1680, "text": "[♪♪♪]" },
      { "startMs": 18640, "durationMs": 3240, "text": "♪ We're no strangers to love ♪" },
      { "startMs": 22640, "durationMs": 4320, "text": "♪ You know the rules and so do I ♪" },
      …
    ],
    "availableLanguages": [
      { "languageCode": "en", "name": "English", "isAutoGenerated": false, "isTranslatable": true },
      …
    ]
  },
  "cost_credits": 2
}
```

That call returned 61 segments and 6 caption tracks.

### Reddit MCP server

Subreddits, posts with full comment trees, users, and search across posts and comments, without a Reddit app or
OAuth client. Reddit stopped approving new Data API apps on 31 October 2026, and this server needs none. 33 tools.

```bash
claude mcp add --transport http groundsocial-reddit "https://api.groundsocial.dev/mcp?platforms=reddit"
```

| Tool | Credits | Returns |
| --- | --- | --- |
| `reddit_search_posts` | 2 | Search posts across Reddit or in one subreddit |
| `reddit_search_comments` | 2 | Search the comments themselves |
| `reddit_post_get` | 1 | One post with its full comment tree |
| `reddit_post_thread` | 5 | A full comment tree with collapsed replies read in |
| `reddit_subreddit_posts` | 1 | Hot, new, top, rising or controversial posts in a subreddit |
| `reddit_subreddit_get` | 1 | Description, rules, member and weekly activity counts |
| `reddit_user_overview` | 1 | A user's posts and comments, newest first |
| `reddit_search_omni` | 5 | One keyword across posts and the top comments of leading threads |

Ask: "What were the top Reddit posts about MCP servers this month?"

```json
{"method": "tools/call", "params": {"name": "reddit_search_posts", "arguments": {"q": "mcp server", "sort": "top", "t": "month", "limit": 3}}}
```

```json
{
  "data": {
    "kind": "Listing",
    "data": {
      "after": "t3_1yn0r9y",
      "dist": 3,
      "children": [
        {
          "kind": "t3",
          "data": {
            "id": "1yb2j3z",
            "title": "Claude code can't read reddit, so i built an MCP that passes bot checks, without a browser (~200MB peak RAM)",
            "subreddit_name_prefixed": "r/ClaudeCode",
            "permalink": "/r/ClaudeCode/comments/1yb2j3z/claude_code_cant_read_reddit_so_i_built_an_mcp/",
            "created_utc": 1796227600,
            "score": 2700,
            "num_comments": 197,
            …
          }
        },
        {
          "kind": "t3",
          "data": {
            "id": "1ymkndh",
            "title": "If you're building a game with Claude, put a chat window inside the game",
            "subreddit_name_prefixed": "r/ClaudeAI",
            "score": 2535,
            "num_comments": 232,
            …
          }
        },
        …
      ]
    }
  },
  "cost_credits": 2,
  "next_page": { "after": "t3_1yn0r9y", "cost_credits": 2, "how": "Call this tool again with after set." }
}
```

Responses are Reddit's own `Listing` and `t3` Things, so PRAW-style code keeps working. Reddit's relevance ranking is
loose: the third hit for this query was a r/blender post, so filter on `title` or `subreddit` when it matters.

### LinkedIn MCP server

Public LinkedIn company pages, profiles, posts, articles, jobs and the LinkedIn Ad Library, read logged out. 31 tools.

```bash
claude mcp add --transport http groundsocial-linkedin "https://api.groundsocial.dev/mcp?platforms=linkedin"
```

| Tool | Credits | Returns |
| --- | --- | --- |
| `linkedin_company_get` | 5 | A company or showcase page: about, size, followers, similar pages, recent posts |
| `linkedin_company_by_domain` | 10 | The company page for a website's domain, verified against the site |
| `linkedin_profile_get` | 5 | A public profile: headline, about, experience, education |
| `linkedin_company_posts` | 5 | A company page's posts, newest first |
| `linkedin_post_get` | 5 | One public post with reaction and comment counts |
| `linkedin_jobs_search` | 5 | Job search by keywords, location, company and date posted |
| `linkedin_ads_search` | 5 | Ad Library search by company, keyword, country and dates |

Ask: "How big is Anthropic on LinkedIn?"

```json
{"method": "tools/call", "params": {"name": "linkedin_company_get", "arguments": {"company": "anthropicresearch"}}}
```

```json
{
  "data": {
    "universal_name": "anthropicresearch",
    "page_type": "company",
    "url": "https://www.linkedin.com/company/anthropicresearch",
    "organization_id": "74126343",
    "name": "Anthropic",
    "industry": "Research Services",
    "website": "https://www.anthropic.com/",
    "company_size": "501-1,000 employees",
    "employee_count": 6989,
    "organization_type": "Privately Held",
    "followers_count": 5989811,
    "similar_pages": [{ "name": "OpenAI", "url": "https://www.linkedin.com/company/openai", … }, …],
    "posts": […],
    …
  },
  "cost_credits": 5
}
```

The other 18 LinkedIn tools (`linkedin_account_*`, `linkedin_message_send`, `linkedin_post_create`,
`linkedin_salesnav_*` and so on) work only on a LinkedIn account you connect yourself, act as that account within
per-account limits. They include the only tools on this server that write anything: invitations, messages, InMail,
comments, reactions and posts.

## Same data over REST

```bash
export GROUNDSOCIAL_API_KEY="gs_live_..."

# Reddit search, in Reddit's own Listing JSON
curl "https://api.groundsocial.dev/v1/reddit/search/posts?q=mcp+server&sort=top&t=month" \
  -H "Authorization: Bearer $GROUNDSOCIAL_API_KEY"

# A YouTube transcript
curl "https://api.groundsocial.dev/v1/youtube/videos/dQw4w9WgXcQ/transcript?language=en" \
  -H "Authorization: Bearer $GROUNDSOCIAL_API_KEY"

# Any web page as Markdown
curl "https://api.groundsocial.dev/v1/web/scrape?url=https://example.com&formats=markdown" \
  -H "Authorization: Bearer $GROUNDSOCIAL_API_KEY"
```

Each response carries `x-credits-charged` and `x-credits-remaining` headers. Python and TypeScript versions are in
[`examples/`](examples). `GET https://api.groundsocial.dev/v1/platforms` lists every platform, endpoint and price, free
and without a key.

## Platforms

Social: Reddit, X, TikTok, Instagram, YouTube, LinkedIn, Facebook (incl. Meta Ad Library), Threads, Bluesky, Pinterest,
Snapchat, Telegram, Truth Social, Gab, Rumble, Twitch, Kick, Kwai, Weibo, Douyin, Xiaohongshu, Cosmos.
Communities and dev: Hacker News, Stack Overflow, GitHub, npm, PyPI.
Search and web: Google (web, images, news, shopping, Maps, Patents), Google News, Google Trends, Google Ads
Transparency Center, Bing, DuckDuckGo, Baidu, Naver, Wikipedia, any web page (scrape, map, crawl), on-page SEO audit.
Commerce and reviews: Amazon, Walmart, eBay, Etsy, Target, Best Buy, IKEA, Sephora, H&M, AliExpress, idealo, Gumtree,
Trustpilot, G2, Yelp, Tripadvisor, App Store, Google Play, Steam.
Music and media: Spotify, Apple Music, SoundCloud, Goodreads.
Travel and property: Airbnb, Booking.com, Zillow, Redfin, Realtor.com, Apple Maps.
Creator pages: Linktree, Komi, Pillar, Lnk.Bio, Linkme.
Finance and public data: market quotes and statements, Polymarket, US Congress trades, Eurostat and US federal
spending, job boards (Greenhouse, Lever, Ashby, Workday).

About 40 platforms are marked `live` and the rest `beta`; [PLATFORMS.md](PLATFORMS.md) shows which.

## Pricing

Pay as you go with credit packs. No subscription, credits never expire, and failed calls are refunded in the same
request.

| Pack | Credits | Price |
| --- | --- | --- |
| Free | 100 | $0, no card |
| Starter | 10,000 | $10 |
| Builder | 60,000 | $49 |
| Scale | 350,000 | $199 |
| Volume | 2,000,000 | $799 |

One credit is one standard read; some calls cost more (Reddit search is 2, X search is 10). Every tool's price is in
its description and in [PLATFORMS.md](PLATFORMS.md). Per-key daily and monthly spend caps are available in the
dashboard. Details: [groundsocial.dev/pricing](https://groundsocial.dev/pricing).

## For agents

- [llms.txt](https://groundsocial.dev/llms.txt) and [SKILL.md](https://groundsocial.dev/SKILL.md)
- With the user's explicit OK, an agent can create the account for them: `POST https://api.groundsocial.dev/v1/agent/signup`
  returns a key ([docs](https://groundsocial.dev/docs/authentication#agent-self-signup)). Otherwise send the user to the sign-in page.
- Errors say what to do next: every error has a `code`, a `hint` and a `retryable` flag.
- The `utility_*` tools are free: endpoint search, plain-words task planning and cost estimates.

## Agent skill

[`skills/groundsocial/SKILL.md`](skills/groundsocial/SKILL.md) is an Agent Skill for Claude Code, Codex and other
skill-aware agents that use the REST API instead of MCP. Copy the folder into your skills directory, for example
`~/.claude/skills/groundsocial/`.

## Notes

- Public data, read-only, on every platform except LinkedIn's account tools, which act only as a LinkedIn account you
  connect yourself. We never use your accounts or cookies for anything else.
- Platform names are trademarks of their owners. Groundsocial is not affiliated with or endorsed by them.
  See [compliance](https://groundsocial.dev/docs/compliance).
- The SDK, CLI and stdio server are not on npm yet. Don't install packages named `@groundsocial/...` from npm until
  this README links them; they are not ours.

## Support

support@groundsocial.dev, or open an issue in this repo.

## License

The configs and examples in this repo are MIT licensed. The hosted service has its own
[terms](https://groundsocial.dev/legal/terms).
