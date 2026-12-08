---
name: monid-free-social
description: Pull public Reddit, TikTok and YouTube data (posts, comments, profiles, transcripts) through Monid's free endpoints at $0 per call. Use when the user wants social research, trend or competitor checks, audience language, video transcripts or comment mining, and no paid scraper is set up. Free endpoints only, with hard rate limits and an API key that never goes in a repo.
---

# Monid free social data

Monid sells data endpoints pay per call. Its free tier (provider `sft`, endpoints under `/free/`) covers Reddit, TikTok and YouTube. Every call to these costs $0. This skill uses those endpoints and nothing else.

## Hard rules

1. Call only endpoints whose path starts with `/free/`. If `inspect` shows a price above 0, stop. Never add balance, never pick a paid endpoint, never use a `discover` result that is not under `/free/`.
2. The API key stays out of the repo, the chat and the logs. Read it from an environment variable or the agent's secret store, use it in the command that needs it, then delete any temp file. Never echo it or paste it into a file you commit.
3. Respect the limits below. Count your calls.
4. Public data only. A private, deleted or unavailable target comes back as 404.

## Limits

- 50 calls per hour and 200 per day, shared across the Reddit, TikTok and YouTube free tools, per workspace.
- 300 calls per day across every free endpoint.
- Counters reset at 00:00 UTC.
- Calls are slow. Expect 10 to 20 seconds each, sometimes over a minute. Set a client timeout of about 100 seconds.

Plan the call count before you start. A research pass of 10 to 15 calls is normal. If a task needs more than about 30, tell the user and batch it across hours.

## Setup

1. The user creates a free account at https://app.monid.ai and an API key at https://app.monid.ai/access/api-keys. The key is shown once. No payment details are needed for free endpoints.
2. Store the key as a secret. In a plain shell that is `MONID_API_KEY`. In an agent with a vault, save it as a login and copy it to a private file only for the call.
3. Leave the wallet at $0. That makes a paid call impossible.

## How to call

One endpoint, one shape:

```bash
curl -s -m 100 -X POST https://api.monid.ai/v1/run \
  -H "Authorization: Bearer $MONID_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"provider":"sft","endpoint":"/free/reddit/search","input":{"body":{"query":"twilio voice api","limit":5}}}'
```

The request fields go inside `input.body`. Putting them directly under `input` returns a 404 "nothing found" that looks like an empty result. Check this first when a call returns nothing.

Check the response before using it:

- `status` is `COMPLETED` and `providerResponse.httpStatus` is 200 means data is in `output`.
- `price.amount.value` must be 0. If not, stop and tell the user.
- `resultCount` 0 with a 404 means no match, not a failure. Rephrase the query once, then move on.

To see an endpoint's exact inputs and limits before using it:

```bash
curl -s -X POST https://api.monid.ai/v1/inspect \
  -H "Authorization: Bearer $MONID_API_KEY" -H "Content-Type: application/json" \
  -d '{"provider":"sft","endpoint":"/free/reddit/search"}'
```

`discover` and `inspect` do not bill. Monid does not say whether they count toward the limits, so keep them few.

## Free endpoints

Reddit: `/free/reddit/search`, `/free/reddit/subreddit-posts`, `/free/reddit/post`, `/free/reddit/comments`, `/free/reddit/user`

TikTok: `/free/tiktok/search`, `/free/tiktok/profile`, `/free/tiktok/videos`, `/free/tiktok/video`, `/free/tiktok/comments`, `/free/tiktok/transcript`

YouTube: `/free/youtube/search`, `/free/youtube/video`, `/free/youtube/transcript`, `/free/youtube/comments`, `/free/youtube/channel`, `/free/youtube/channel-videos`

The list can change. Run `inspect` for the real input schema. Known example: `/free/reddit/search` takes `query` (required, up to 300 characters) and `limit` (1 to 10, default 10), and returns posts from the last month with id, url, title, subreddit, author, text, score, comment count and posted time.

## Workflow

1. Write down the question and the calls it needs. Pick the fewest endpoints that answer it.
2. Run one call, read the response, then decide the next one. Do not fan out blind.
3. Keep results short. Quote the post or video URL for every claim so the user can check it.
4. Report what you pulled, how many calls you used, and what is left in the hourly and daily budget.

## Troubleshooting

- 404 with "Nothing was found": wrong input shape (see above), a too-narrow query, or a private target.
- 429 or a limit message: stop. Wait for the hour or the 00:00 UTC reset. Do not retry in a loop.
- Timeout: retry once with a longer timeout. Each retry costs a call from the budget.
- 401: the key is missing or wrong. Ask the user to re-save it.

## Caveats

Monid is an early-stage product. A third-party review found some wrong extractions and no clear privacy terms on the homepage, and calls pass through outside providers. Treat output as a lead to verify, and do not send private or sensitive text as a query.

Sources: https://monid.ai/SKILL.md, https://monid.ai/docs, https://monid.ai/lp/free-social-api
