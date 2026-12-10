# Level 2: real view counts with Apify

Optional. Without it, Idea Scout estimates from what public pages show. With it, the agent pulls real view counts so it can spot standouts (2x an account's usual) and outliers (5x) properly.

Runs **only in the agent on this computer**, when the owner asks ("scout with numbers"). It does not run in the weekly cloud scan, because the key must never go into a cloud prompt.

## One-time setup (walk the owner through it, one step at a time)

1. Create a free account at **apify.com** (sign in with Google is fine). The free plan includes US$5 of usage a month; this skill spends well under US$1 a week.
2. In Apify: **Settings → API & Integrations → Personal API tokens → copy** the token.
3. You (the agent) create the file `.env` in this folder containing one line, `APIFY_TOKEN=`, then open it for the owner in a plain text editor (Mac: `open -e .env` opens TextEdit; Windows: `notepad .env`). The owner pastes the token after the `=`, saves and closes. **Never ask the owner to paste the token into the chat.**
4. Test: call the limits endpoint below. Say "Apify connected ✅, you have used US$X of US$5 this month." Never show the token.

## Safety

- Read the token only from `.env` (for example `set -a; . ./.env; set +a` in the same command as the call). Never print it, log it, or write it anywhere else.
- Send it as a header: `Authorization: Bearer $APIFY_TOKEN`. Never put it in a URL you show.
- The agent may ask permission to reach the internet: that is expected, the owner clicks Allow.
- Read-only: these tools only read public posts.
- Keep the folder private: do not share it, zip it for someone or put it in a shared drive while `.env` is inside. If the key may have leaked, delete it in Apify (Settings → API & Integrations) and make a new one.
- On the free plan Apify stops at US$5 a month, so a leaked key cannot run up a bill. If the owner ever adds a paid plan, set a monthly usage limit in Apify first.

## Cost guard

- Before the first call and after the last, check usage: `GET https://api.apify.com/v2/users/me/limits`. Report both numbers.
- Every call carries `maxTotalChargeUsd=0.15`.
- If a call could take the month past US$5, do not run it: tell the owner the price and stop.

## Calls

Endpoint pattern (runs the tool and returns its results in one go):

```
POST https://api.apify.com/v2/acts/<actor>/run-sync-get-dataset-items?maxTotalChargeUsd=0.15
Header: Authorization: Bearer $APIFY_TOKEN
Header: Content-Type: application/json
Body: <input below>
```

| Job | Actor | Input |
|---|---|---|
| Competitors' last 10 Reels | `apify~instagram-reel-scraper` | `{"username": ["handle1", "handle2"], "resultsLimit": 10}` |
| Outlier hunt by hashtag | `apify~instagram-hashtag-scraper` | `{"hashtags": ["teamwear"], "resultsType": "reels", "resultsLimit": 8}` |
| Outlier hunt by keyword | `apify~instagram-hashtag-scraper` | `{"hashtags": ["custom team uniforms"], "keywordSearch": true, "resultsType": "reels", "resultsLimit": 8}` |
| TikTok search | `clockworks~free-tiktok-scraper` | `{"searchQueries": ["custom team uniforms"], "searchSection": "/video", "resultsPerPage": 7}` |

Useful fields in the results: Instagram `videoPlayCount` (or `videoViewCount`), `likesCount`, `commentsCount`, `timestamp`, `url`, `ownerUsername`, `latestComments`; TikTok `playCount`, `diggCount`, `createTimeISO`, `webVideoUrl`.

Save raw results to `ideas/raw/<YYYY-MM-DD>-<job>.json` so numbers can be checked later.

## Working out standouts and outliers

1. Per account: median views of its last 10 Reels.
2. **Standout:** at least 2x that median **and** at least 5,000 views.
3. **Outlier** (accounts not on the competitor list): from the last 30 days only; fetch that account's last ~12 Reels and keep posts with **at least 5x its median**.
4. Pair each with the account's **typical** Reel (closest to the median), then continue with step 3 of the Scout run (the breakdown).
5. Each month, suggest up to 3 outlier accounts to add to `my-business/competitors.md` as style references. Add them only when the owner says yes.
