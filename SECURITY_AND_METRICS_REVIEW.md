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

## Part 2: Marketing Metric Alignment with Business Suite

### Data Source

Both this MCP server and Business Suite pull from the same Meta Marketing API endpoint: `graph.facebook.com/{object_id}/insights`. Numbers should match given identical date ranges and attribution settings.

### Metric Mapping

| MCP Server Field | Business Suite Equivalent |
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

### Potential Discrepancy Sources

1. **Attribution windows** — Business Suite defaults may differ from API defaults
2. **Date range boundaries** — "Last 7 days" definition may vary
3. **Summary recalculations** — Server computes CTR/CPC from raw totals rather than using pre-computed values
4. **Actions granularity** — API returns full `actions` array; Business Suite shows single "Results" number

### Key Capabilities for Alignment

- Multi-period trend analysis (7d/30d/90d simultaneous)
- Cross-campaign comparison with automatic ranking
- Demographic breakdowns (age, gender, placement, device, country)
- CSV/JSON export up to 1,000 records
- Attribution data tool for window-specific analysis

### Limitations

- Does not auto-reconcile API vs Business Suite discrepancies
- Covers paid advertising only (not organic content, inbox, or scheduling)
- Same 15-minute to few-hour data delay as Business Suite
- Does not handle "estimated" vs "actual" metric distinctions
