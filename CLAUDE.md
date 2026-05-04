# CLAUDE.md — IFTTT MCP integration context

> Reusable project context for any Claude Code / Claude Desktop / Claude.ai
> session that touches IFTTT. Drop this in repo root or `~/.claude/CLAUDE.md`.

## Account state (audited 2026-05-04)

- IFTTT user: `techsd2` (techsd@gmail.com), tier **Pro+** (paid)
- MCP server: `https://ifttt.com/mcp` (connected via claude.ai Settings → Connectors)
- Same connector visible across: claude.ai web, Claude Desktop (Win11), Claude Code, mobile app
- 45+ services connected, 2 active applets at audit time

## Two layers, not one

| Layer | What | Where it lives |
|---|---|---|
| **IFTTT MCP** | account-level dispatch fabric (postings, scheduled triggers, social media bridges) | claude.ai connector — shared across all clients |
| **Dispatch** | remote control of Claude Code on a specific machine (files, Chrome, computer use, full Code session) | tied to one Win11 host that must stay awake |

Use IFTTT for **what** (publish, schedule, account-level glue).
Use Dispatch for **where** (execute on Win11 with local files, browser sessions, MCPs not available on mobile).
They compose: Dispatch task on Win11 can call IFTTT MCP and vice-versa.

## What IFTTT MCP gives you (18 tools, 5 groups)

### Auth & inventory
| Tool | Use |
|---|---|
| `get_user_info` | tier check, account id |
| `get_services` | only what user has connected (NOT full catalog) |
| `connect_service(service_slug)` | first call before any run_query/run_action |

### Discovery
| Tool | Use |
|---|---|
| `search_services(query)` | full catalog search by name/description |
| `search_applets(query)` | community applets, 100s available |
| `get_steps(services=[{slug, step_types}])` | batched fetch of triggers/actions/queries |
| `get_triggers / get_actions / get_queries` | granular per service |

### Applet CRUD
| Tool | Use |
|---|---|
| `my_applets` | list user's enabled+disabled |
| `get_applet(slug)` | single applet with `configuration_template` |
| `create_applet(name, trigger, actions, queries?)` | builds + enables in one call |
| `edit_applet(slug, ...)` | full replacement, not patch |
| `enable_applet(slug)` / `disable_applet(slug)` | pause/resume without losing config |
| `remove_applet(slug)` | maker → archive, non-maker → permanent |

### Execution
| Tool | Use | Quirk |
|---|---|---|
| `run_query(service, slug, account_id, fields)` | immediate read | normal services need `ifttt_source.url` field — fails standalone. **AI Assistant queries work standalone** |
| `run_action(service, slug, account_id, fields)` | immediate write | same quirk likely; prefer applet-based execution for non-AI |

### Utility
| Tool | Use |
|---|---|
| `geocode(address)` | address → lat/lng for location-based applets |

## Calling conventions (audited)

1. **Always `connect_service` before run_*** — needed even if "connected" in get_services. Returns `accounts[].id` you'll need.
2. **`get_steps` over `get_triggers/get_actions`** — one call, multiple services, includes `step_template` ready to fill.
3. **Use `step_template` verbatim** — copy from get_steps response, fill `account_id` and `fields`, hand straight to create_applet.
4. **Email trigger = universal entry point** — service `email`, slug `send_ifttt_an_email_tagged`, field `tag`. Works from any device with mail. Account id 117401792 (Dmytro's).
5. **Ingredients in action fields** — `{{Subject}}`, `{{Body}}`, `{{From}}`, `{{ReceivedAt}}` etc. interpolated at runtime by IFTTT, not by Claude.
6. **Lists trigger `service_slug` filter** — `get_services(limit=100)` returns up to 45 user-connected; full catalog via `search_services`.

## Active applets (Dmytro's)

| Slug | Name | Pipeline |
|---|---|---|
| `KfHXBh9a` | Email #li → LinkedIn post | email tagged `#li` → linkedin.share_text with `{{Subject}}\n\n{{Body}}` |
| `tmL7Yr8Z` | FB event AI generator | (disabled) email → AI Facebook Assistant → email back |

## Key account IDs (cache to avoid re-fetching)

```
linkedin (Dmytro Skybin)        : 456600456
facebook (Dmytro Skybin)        : 297855452
email    (techsd@gmail.com)     : 117401792
ai_facebook_assistant           : 446671939
ai_linkedin_assistant           : 456609310
```

## Known service capabilities (audit-confirmed)

| Service | Triggers | Actions | Queries | Verdict |
|---|---|---|---|---|
| `linkedin` | 0 | 4 (share_text, share_link, share_image_post, share_video_post) | 0 | post-only, no read |
| `facebook` | 10 | **0** | 13 | read-only (Meta closed posting in 2018) |
| `ai_linkedin_assistant` | 0 | 0 | 5 (post, tailor, article, hashtag, headline) | gen-only, mid quality |
| `ai_facebook_assistant` | 0 | 0 | 5 (post, ad, hashtag, event, tailor) | gen-only, mid quality |
| `email` | 2 (any, tagged) | 1 (send_me_email) | 0 | universal trigger |
| `reddit` | many | many | many | full read+write (alt for FB) |
| `hopscotch` | — | publish_post, schedule_post, queue_post | — | LinkedIn/FB scheduler bridge |

## Dispatch settings (Win11 host, must match)

Sidebar → Dispatch → Settings panel. Recommended state for Dmytro's setup:

| Setting | State | Why |
|---|---|---|
| Keep awake | ON | блокує sleep, інакше mobile-dispatched задача вмирає |
| Mobile notifications | ON + permission granted in Android Claude app | без цього warning'а, async-сесії мовчазні |
| Allow all browser actions | ON | щоб Claude in Chrome не запитував на кожен клік |
| Computer use | ON | повний computer-use mode (миша/клавіатура/screen) |
| Code permissions | `Bypass permissions` | Claude Code не питає на кожну bash; тримай ON ТІЛЬКИ якщо OPSEC checklist у AGENT.md дотримано |

Outputs panel = файли що Claude генерує під час сесії, доступні з мобільного.

## See also

- `AGENT.md` — operating policy: HITL gates, Dispatch as approval channel, OPSEC
- `SKILL.md` — packaged skill for cross-project reuse
- `PROMPTS.md` — reusable prompt library (audit, applet build, Dispatch tasks)
- `GAPS.md` — what doesn't work + workarounds (включно з Dispatch limits)
