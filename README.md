# Terry Calls MCP server

[![M8ven Score](https://m8ven.ai/badge/mcp/mfk0402-terrycalls-mcp-vq4zc6?v=2f093ffd272aa981ed23f783f4c3b235)](https://m8ven.ai/mcp/mfk0402-terrycalls-mcp-vq4zc6?s=readme)

Live and settled **Up or Down markets on Polymarket US**, as a remote [Model Context Protocol](https://modelcontextprotocol.io) server:
Bitcoin with Terry's live calls and their record, plus Ethereum, Solana, XRP, Dogecoin, BNB, Hyperliquid, Zcash, gold, silver, crude oil and
natural gas. Terry calls Bitcoin only; on the other markets the server gives a signal from a price rule on trial, which is not one of Terry's calls.
Ask your assistant things like:

- "What's Terry calling on the 15-minute right now?"
- "Show me every market open now, with the price to beat and the time left."
- "How did the last 20 Ethereum 15-minute windows settle?"
- "How did his 5-minute calls do yesterday?"
- "What did he call at 2 pm, and how did it settle?"
- "When has Terry been worth following, by hour of day?"

| | |
|---|---|
| Server URL | `https://terrycalls.com/api/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth with a TerryCalls account (free), or an API key in the `X-API-Key` header |
| Registry name | `com.terrycalls/terry-calls` ([official MCP Registry](https://registry.modelcontextprotocol.io)) |
| Docs | <https://terrycalls.com/developers> |

This repository holds documentation and connection examples only. The server runs at terrycalls.com; there is no code to install.

## Connect

**Claude (claude.ai or the desktop app):** Settings → Connectors → *Add custom connector*. Name it Terry Calls, paste
`https://terrycalls.com/api/mcp`, add it, then press *Connect* and sign in.

**Claude Code:**

```sh
claude mcp add --transport http terry-calls https://terrycalls.com/api/mcp
# then run /mcp inside Claude Code to sign in
```

**ChatGPT:** Settings → Apps & Connectors → Advanced settings → turn on *Developer mode*, then *Create*. Paste
`https://terrycalls.com/api/mcp` and choose *OAuth*.

**Cursor:** add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project). See [examples/cursor-mcp.json](examples/cursor-mcp.json).

**VS Code:** see [examples/vscode-mcp.json](examples/vscode-mcp.json).

**Any client that takes a header instead of OAuth:** get a free key at <https://terrycalls.com/developers/keys> and send it as
`X-API-Key`. See [examples/header-auth.json](examples/header-auth.json).

## Tools

All tools are read-only. They can't trade or change anything.

| Tool | What it answers |
|---|---|
| `get_live_calls` | The markets open now: Terry's call, how sure he is, the price, the price to beat, time left |
| `get_markets` | All 12 markets open now: the price to beat, the live price, the time left, both sides' prices |
| `get_market_windows` | Settled windows of any market other than Bitcoin, with the official result |
| `get_call_history` | Past windows with the call, the late lock and the official result (filter by side, chance, hours) |
| `get_window` | One window in detail, by market name or by time |
| `get_track_record` | How often each rule was right over N days, each rule on its own |
| `get_recent_form` | The last N settled calls of the current rule |
| `get_overview` | Each market at a glance |
| `get_stats` | The current rule cut one way: by chance, price, hour, weekday, side, day by day |
| `get_calibration` | How well Terry's stated chances matched what happened (Brier score, log loss) |
| `get_best_times` | When the current rules have been worth following, by hour, weekday and conditions |
| `get_follow_value` | How calls taken at their entry price compare with their outcomes, after the standard taker fee, in cents per contract |
| `get_streaks`, `get_daily`, `get_trend`, `get_flips`, `get_locks` | Runs, day-by-day lines, trend in blocks, changes of mind, late locks |
| `get_rules` | How Terry decides, in plain words |
| `get_kalshi_gap` | The same Bitcoin windows on Kalshi beside Polymarket |
| `get_my_usage` | Your MCP credits left this month (free) |

## Credits

Every account gets free MCP credits each month; each tool answer uses one. More credits and a monthly plan are on
<https://terrycalls.com/developers>.

## Notes

- TerryCalls is an independent research site, not affiliated with Polymarket or Kalshi.
- Terry's calls are information, not financial advice.
- Questions: support@terrycalls.com.
