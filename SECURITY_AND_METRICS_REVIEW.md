# Meta-MCP Repository: Security & Metrics Alignment Review

## Part 1: Usage, Safety, and Token Security

### What This Repo Is

A Model Context Protocol (MCP) server (`meta-ads-mcp` v1.7.0) that bridges AI assistants (Claude, Cursor) with Meta Marketing API v23.0 for managing Facebook/Instagram ad campaigns, analytics, audiences, and creatives.

### Deployment Modes

1. **Local/Desktop** — `npx meta-ads-mcp` with `META_ACCESS_TOKEN` env var
2. **Docker** — Multi-stage build, non-root user, health checks
3. **Vercel Serverless** — HTTP endpoint with OAuth, JWT sessions, KV/Redis storage

### Security Assessment

#### Strengths

- Token loaded exclusively from environment variables (`src/utils/auth.ts:73-88`)
- HMAC-SHA256 `appsecret_proof` support (`src/utils/auth.ts:44-52`)
- OAuth CSRF protection via `state` parameter in HttpOnly cookies (`api/auth/callback.ts:55`)
- JWT-signed sessions using `jose` library (`src/utils/user-auth.ts:171-181`)
- No persistent local data storage; stateless for stdio mode
- Per-account rate limiting prevents API abuse (`src/utils/rate-limiter.ts`)
- Error messages don't leak tokens (`src/utils/error-handler.ts`)
- Clean, small dependency list with no suspicious packages

#### Concerns

1. **Hardcoded JWT secret fallback** (`src/utils/user-auth.ts:152`): Default `'your-secret-key-change-in-production'` used if `JWT_SECRET` env var is not set. Risk for web deployments only.
2. **Partial token logged at startup** (`src/index.ts:43`): First 20 characters of access token printed to stderr.
3. **Debug mode logs sensitive data**: Full request bodies and URLs logged when `META_MCP_DEBUG=1`.
4. **Session token in redirect URL** (`api/auth/callback.ts:122`): JWT passed as query parameter during OAuth callback.
5. **Token in query strings**: Token validation sends access token as URL parameter (`src/utils/auth.ts:56-58`).
6. **No server-side permission boundary**: All write operations available if token has `ads_management` scope.

#### Verdict

- **Local/stdio usage**: Reasonably safe. Token stays in local env vars, sent only to `graph.facebook.com`. Not malware.
- **Web deployment**: Set strong `JWT_SECRET`, disable debug mode, be aware of token in redirect URLs.
- **Recommendation**: Use `ads_read`-only tokens for analytics; only grant `ads_management` when write access is needed.

---

## Part 2: MCP vs Business Suite — Marketing Metric Alignment

### What the MCP Covers

The MCP uses the **Marketing API Insights** endpoint: `/{object_id}/insights` with `level=campaign|adset|ad|account`. This is the same data source as **Ads Manager**, not Business Suite post insights.

| MCP Server Field | Ads Manager Equivalent |
|---|---|
| `impressions` | Impressions |
| `clicks` | Link clicks / All clicks |
| `spend` | Amount spent |
| `reach` | Reach |
| `frequency` | Frequency |
| `ctr` | CTR |
| `cpc` | Cost per click |
| `cpm` | CPM |
| `actions` | Results |
| `cost_per_action_type` | Cost per result |

### What the MCP Does NOT Cover

- **Post-level organic insights** (views, reactions, comments, shares per post)
- **Instagram media insights** (`/{ig_media_id}/insights`)
- **Combined organic + paid metrics** (what Business Suite shows per post)
- **Cross-platform crossposted metrics** (`crossposted_views`, `facebook_views`)
- **Content-type-specific endpoints** (`/{video_id}/video_insights`, `/{post_id}/insights`)

### Verdict

The MCP is designed for **ad campaign management and paid advertising analytics**. It is not suitable for matching Business Suite post-level insights. For that purpose, a direct script using the Page Content Insights API and IG Media Insights API is needed.

---

## Part 3: Python Script Analysis — Facebook Post Insights (Working)

### What the Script Does for Facebook

The script (`facebook_insights.py`) calls the **Page Content Insights API** — the same data source Business Suite uses for post-level metrics.

#### Endpoints used (Facebook pipeline)

| Endpoint | Metrics Retrieved |
|---|---|
| `/{video_id}` | `views` (reels_play), `post_views` (3-second) |
| `/{video_id}/video_insights` | `post_impressions_unique` (Reach), reactions, comments, shares |
| `/{post_id}/insights?metric=post_clicks_by_type` | Link clicks breakdown |
| `/{post_id}/insights?metric=post_clicks` | Total clicks |
| `/{post_id}/insights?metric=post_video_views_organic` | Organic view count |
| `/{post_id}/insights?metric=post_video_views_paid` | Paid view count |
| `/{post_id}/insights?metric=post_media_view` | Views (new v24.0 replacement for deprecated `post_impressions`) |
| `/{post_id}/insights?metric=post_reactions_by_type_total` | Reactions breakdown (photos/text) |
| `/{post_id}/insights?metric=post_activity_by_action_type` | Comments, shares (photos/text) |

#### Why Facebook matching works

Facebook's API provides **explicit organic/paid separation**:
- `post_video_views_organic` → organic views only
- `post_video_views_paid` → paid views only
- `post_impressions_unique` → combined deduplicated reach
- `post_media_view` with `breakdown=is_from_ads` → organic/paid split

This means the script can safely retrieve organic metrics and add ad metrics without double-counting, because each component is cleanly separated.

#### Ad matching for Facebook

The script scans `/{ad_account_id}/ads` and matches by:
- `video_id` (for video/reel content)
- `effective_object_story_id` (for all post types)
- `object_story_id` (fallback)

This correctly finds all ads promoting a given post, regardless of how they were created.

---

## Part 4: Python Script Analysis — Instagram Post Insights (Mismatching)

### The core problem: Instagram API does not separate organic vs paid at media level

Unlike Facebook, the Instagram Media Insights API returns **combined totals** with no breakdown:
- `/{ig_media_id}/insights?metric=views` → combined organic + paid (no split available)
- `/{ig_media_id}/insights?metric=reach` → combined deduplicated reach (no split available)
- No equivalent to Facebook's `post_video_views_organic` / `post_video_views_paid`

### Identified mismatch causes

#### Issue 1: Organic/Paid double-counting (numbers too HIGH)

When an IG post is boosted, `/{ig_media_id}/insights?metric=views` already includes paid views. The script then ALSO adds ad metrics on top:

```python
# In process_single_url() — Instagram combination logic
organic_views = post_metrics.get("Views", 0)       # ALREADY includes paid
total_ad_impressions = sum(ad.get("impressions", 0) for ad in ig_ad_metrics)
combined_views = organic_views + total_ad_impressions  # DOUBLE-COUNTS paid
```

**Example**: Business Suite shows 10,000 views (combined). The script calculates:
- IG insights `views` = 10,000 (already includes 3,000 paid)
- Ad Manager `impressions` = 3,000 (paid portion again)
- Script total = 13,000 (overcounted by 3,000)

Same double-counting applies to `reach`, `likes`, `shares`, and `comments`.

#### Issue 2: Missing crossposted Facebook views (numbers too LOW)

**Source**: Meta API Changelog, December 2025.

When a Reel is crossposted to Facebook, Business Suite shows aggregated views across both platforms. The script's `views` metric only returns Instagram-native views.

New metrics introduced Dec 2025:
- `crossposted_views` → total views across IG + FB (matches Business Suite)
- `facebook_views` → views specifically from Facebook

The math:
```
Business Suite "Views"  =  crossposted_views  =  views + facebook_views
Script "Views"          =  views              =  Instagram-native only
Gap                     =  facebook_views
```

The script does not fetch `crossposted_views` or `facebook_views`, causing systematic under-reporting for any crossposted Reel.

#### Issue 3: Missing `reposts` metric (interactions too LOW)

**Source**: Meta API Changelog, December 2025.

New metric `reposts` introduced. The script calculates:
```python
metrics["Interactions"] = Reactions_Total + Comments + Shares
```

Business Suite may calculate:
```
Interactions = Likes + Comments + Shares + Saves + Reposts
```

The script fetches `saved` but does not include it in `Interactions`. It also does not fetch `reposts` at all.

#### Issue 4: `boost_ads_list` only returns Business Suite boosts

The script uses `/{ig_media_id}/boost_ads_list` to find associated ads. This endpoint only returns ads created via the **Boost button** in Business Suite or the Instagram app. It does NOT return:
- Ads created through Ads Manager referencing the same post
- Dark posts created in Ads Manager

This means the script may miss ad data for posts promoted through Ads Manager.

#### Issue 5: `likes` overwritten inconsistently

The script fetches `like_count` from the media object, then overwrites it with `likes` from insights:
```python
# Step 3: media object field
metrics["Reactions_Total"] = field_data.get("like_count", 0)
# Step 4: insights metric — OVERWRITES above
if metric_name == "likes":
    metrics["Reactions_Total"] = val
```

These can return different numbers. `like_count` is real-time; `likes` from insights may have processing delay.

### How the two main errors interact

| Scenario | Double-count effect | Crosspost effect | Net result |
|---|---|---|---|
| Boosted, not crossposted | Over-reports | N/A | Script > Business Suite |
| Not boosted, crossposted | N/A | Under-reports | Script < Business Suite |
| Boosted AND crossposted | Over-reports | Under-reports | Unpredictable — errors partially cancel |
| Neither boosted nor crossposted | N/A | N/A | Should match (if API returns correctly) |

---

## Part 5: Recommended Fixes for Instagram Pipeline

### Fix 1: Stop adding ad metrics when ads match organic media

When `ads_match_organic` is True, the IG insights already include paid. Use them directly:

```
IF ads_match_organic:
    Views = /{ig_media_id}/insights?metric=views          (already combined)
    Reach = /{ig_media_id}/insights?metric=reach           (already deduplicated)
    DO NOT add ad impressions/reach on top
```

### Fix 2: Use `crossposted_views` for crossposted Reels

For Reels, request `crossposted_views` alongside `views`:

```
crossposted_views    → use as primary "Views" for crossposted Reels
facebook_views       → useful for breakdown reporting
views                → fallback if not crossposted (crossposted_views returns no data)
```

### Fix 3: Add `reposts` to interaction calculation

```
Updated metrics request:  views,reach,likes,comments,saved,shares,reposts,total_interactions,...
Updated calculation:      Interactions = Likes + Comments + Shares + Saves + Reposts
```

### Fix 4: Also scan Ads Manager for IG ad matching

Supplement `boost_ads_list` with a scan of `/{ad_account_id}/ads` matching by `effective_instagram_media_id` to catch Ads Manager-created promotions.

### Fix 5: Consistent likes source

Pick one source for likes consistently:
- Prefer `total_interactions` from insights as the authoritative interaction count
- Use `likes` from insights (not `like_count` from media object) for the reaction count

---

## Part 6: Investigation Checklist

To confirm which issues affect your specific data:

- [ ] Check if mismatched posts are crossposted Reels → confirms crosspost view gap
- [ ] Check if script numbers are consistently higher or lower → identifies dominant error
- [ ] Fetch `crossposted_views` for one mismatched Reel → compare directly to Business Suite
- [ ] Check a boosted-but-not-crossposted post → isolates organic/paid double-counting
- [ ] Fetch `reposts` for posts with interaction mismatch → confirms engagement gap
- [ ] Check if any promotions were created via Ads Manager (not Boost) → confirms `boost_ads_list` gap

---

## Summary: MCP vs Script for Business Suite Alignment

| Capability | MCP Server | Python Script |
|---|---|---|
| Facebook post insights | Not supported | Working correctly |
| Facebook ad insights | Supported (campaign level) | Working correctly |
| Instagram post insights | Not supported | Has mismatch issues (5 identified causes) |
| Instagram ad insights | Not supported (IG-specific) | Working correctly |
| Campaign management | Full CRUD | Not supported |
| Cross-platform views | Not supported | Missing (needs `crossposted_views`) |
| Organic/paid separation | N/A (paid only) | FB: correct; IG: double-counts |

**For matching Business Suite post-level insights, the script is the right tool. The MCP serves a different purpose (ad campaign management). The script needs targeted fixes for its Instagram pipeline to address the 5 identified issues.**
