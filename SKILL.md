---
name: ifttt-social-poster
description: Use this skill whenever the user wants to publish, schedule, or automate content to LinkedIn, Reddit, or other social platforms via IFTTT, OR wants to dispatch posting/research tasks to a Win11 worker via Claude Dispatch. Triggers on phrases like "запостити в LinkedIn", "опублікувати пост", "налаштувати applet", "post to LinkedIn via IFTTT", "schedule social media", "автопостинг", "dispatch task", "research роботодавця", or any mention of IFTTT applets, social media automation, AI LinkedIn Assistant, Hopscotch, Dispatch sessions, or content workflows. Also use when auditing IFTTT account state, listing connected services, creating/editing/removing applets, building Claude-driven posting pipelines, or setting up async jobs from mobile to a Win11 host. Do NOT undertrigger — even casual asks like "як мені постити в LinkedIn з Claude" or "пошли задачу на ноут" should engage this skill.
---

# IFTTT Social Poster Skill

Скилл для роботи з IFTTT через MCP-конектор. Покриває: аудит акаунту,
discovery сервісів/тригерів/дій, побудову applet'ів, виконання AI-генерації,
безпечну публікацію контенту з HITL-approval gate'ом.

## Коли використовувати

- Користувач просить запостити/опублікувати щось через IFTTT
- Питає про connected services, applets, або acccount state
- Хоче побудувати pipeline (RSS→LinkedIn, scheduler→post, webhook→action)
- Просить згенерувати LinkedIn headline / hashtags
- Скаржиться що applet не працює — діагностика
- Питає про обмеження або альтернативи (FB не постить → Hopscotch)

## Execution contexts

Цей скилл може використовуватися у трьох контекстах:

| Context | Where | Limit |
|---|---|---|
| **Direct chat** | claude.ai web / Desktop / mobile | manual approval, низький throughput |
| **Dispatch task** | mobile → Claude Code на Win11 | повний computer use + browser + IFTTT MCP, якщо ноут awake |
| **Scheduled** | Win11 Task Scheduler → Claude Code | async, без HITL за замовчуванням — додавай Dispatch notification step для approval |

Скилл сам по собі stateless — обирай context за задачею. Для постингу в
LinkedIn під час job search пріоритет: Direct chat для критичних, Dispatch
для batch, Scheduled тільки коли є trusted topic queue + voice card.

## Workflow (5 кроків)

### Крок 1. Audit стану

```
get_user_info()                    → tier (Pro+ unlocks AI assistants)
my_applets(limit=100)              → що вже працює
get_services(limit=100)            → що підключено
```

Не питай користувача про tier/services — спершу подивися сам.

### Крок 2. Discovery

Якщо треба новий сервіс:
```
search_services(query)             → знайти потрібний
connect_service(service_slug)      → отримати account_id
get_steps(services=[{slug, step_types: ["triggers","actions","queries"]}])
```

`get_steps` із `include_fields=true` дає `step_template` готовий до використання — копіюй як основу.

### Крок 3. Побудова applet'у

**Email-trigger pattern** (рекомендований default — працює з будь-якого
пристрою, не треба webhook/curl):

```python
trigger = {
    "service_slug": "email",
    "slug": "send_ifttt_an_email_tagged",
    "account_id": <email_account_id>,
    "fields": {"tag": "#li"}   # унікальний хештег для цього applet'у
}

actions = [{
    "service_slug": "linkedin",
    "slug": "share_text",
    "account_id": <linkedin_account_id>,
    "fields": {"message": "{{Subject}}\n\n{{Body}}"}
}]

create_applet(name="Email #li → LinkedIn post",
              description="...",
              trigger=trigger,
              actions=actions)
```

Ingredients (`{{Subject}}`, `{{Body}}`, `{{From}}`, `{{ReceivedAt}}`,
`{{AttachmentUrl}}`) інтерполюються IFTTT в момент тригеру.

### Крок 4. AI generation (опційно)

Pro+ AI assistants працюють як standalone queries — на відміну від звичайних
queries, не потребують `ifttt_source.url`:

```python
run_query(
    service_slug="ai_linkedin_assistant",
    slug="linkedin_headline",     # або linkedin_hashtag_generator
    account_id=<id>,
    fields={"topic": "...", "language": "English"}
)
```

⚠️ **Quality caveat:** AI Assistant `linkedin_post` і `linkedin_article`
дають bloat-tier контент (8 секцій, generic structure, литеральні
`[your email]` placeholders). Використовуй тільки для:
- ✅ headline (220 char ліміт профілю)
- ✅ hashtag suggestions (5 за темою)
- 🟡 tailor (rewrite існуючого тексту в LinkedIn-стилі)
- ❌ post / article — пиши Claude'ом сам, у голосі користувача

### Крок 5. Публікація

**Manual mode (default):**
1. Згенерував контент → показав користувачу
2. Користувач сам шле email на `trigger@applet.ifttt.com` з відповідним тегом
3. Через ~30 сек публікується

**Semi-auto mode:** див. AGENT.md — Telegram approval gate.

## Критичні quirks

1. **`run_query` для звичайних сервісів** (не AI) повертає
   `"ifttt_source.url: field is required"`. Це не баг — IFTTT очікує запит
   у контексті запущеного applet'у. Workaround: зроби applet, тригер його
   через email/webhook.

2. **`get_services` показує тільки connected**, не весь каталог. Для
   повного — `search_services`.

3. **`create_applet` одразу enable'ить** — нема draft state.
   Якщо треба draft → `create_applet` потім `disable_applet(slug)`.

4. **`edit_applet` = full replacement**, не PATCH. Спершу `get_applet(slug)`
   → бери `configuration_template` → міняй → пасуй назад все.

5. **Email trigger авторизований по From-адресі**. Тільки той mail що в
   IFTTT settings (для Dmytro = techsd@gmail.com) тригерить. Іншого
   відправника IFTTT мовчки ігнорує.

6. **Editing community applet форкає** його у твій draft з новим slug —
   старий лишається у автора.

7. **`remove_applet`** — для maker'а архівує, для non-maker безповоротно.
   Завжди confirm у користувача перед викликом.

## Обмеження за платформами (audit станом 2026-05)

| Платформа | Read | Post | Workaround для post |
|---|---|---|---|
| LinkedIn | ❌ | ✅ (text/link/image/video) | — |
| Facebook personal | ✅ | ❌ (Meta closed 2018) | Hopscotch або browser-agent (Claude in Chrome) |
| Instagram | ✅ business only | ❌ для personal | Hopscotch для business |
| Twitter/X | depends на applet | depends | API закритий, ризиковано |
| Reddit | ✅ | ✅ | прямо через IFTTT |
| Telegram | bot-based | bot-based | окремий bot, з'єднаний як service |

## Anti-patterns

- ❌ Викликати `run_query` на звичайний сервіс (не AI) очікуючи що
  спрацює — не спрацює, ⇒ роби applet
- ❌ Використовувати IFTTT AI Assistant `linkedin_post` для реальних
  постів — якість мід, генерує AI-bloat
- ❌ Пушити пости в LinkedIn автоматично під час job search без HITL
- ❌ Робити `create_applet` без попереднього `get_steps` — поля
  можуть мати specific options/defaults

## Files в скиллі

- `SKILL.md` (цей файл) — опис + workflow
- `references/CLAUDE.md` — повний account audit + tool inventory
- `references/AGENT.md` — operating policy для агентів
- `references/PROMPTS.md` — reusable prompts library
- `references/GAPS.md` — known limitations + workarounds
