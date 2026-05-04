# GAPS.md — Known limitations, traps, workarounds

> Все що **не працює** так як здається, або працює з підступом.
> Чек-лист для дебагу коли щось іде не так.

## API-level gaps

### 1. `run_query` для не-AI сервісів = useless standalone

**Симптом:** виклик `run_query(facebook, history_of_status_messages_by_you)`
повертає `"ifttt_source.url: field is required"`. Чомусь поле не приймається
ні як `ifttt_source.url`, ні як інший варіант.

**Причина:** IFTTT очікує що queries виконуються в контексті running applet
(там source URL = trigger event). Standalone виклик не має цього context'у.

**Workaround:** зроби applet який містить цю query як step. Тригер його
через email/webhook, результат запиши в action (Google Sheet, email).

**Виняток:** AI Assistant queries (всі `ai_*` сервіси) працюють standalone —
вони generative, source URL не потрібен.

### 2. `get_services` ≠ повний каталог

**Симптом:** не бачиш сервіс який точно існує в IFTTT.

**Причина:** `get_services` повертає тільки те що користувач **вже підключив**.

**Workaround:** `search_services(query)` — повний каталог. Або зайди на
ifttt.com напряму, підключи там, потім у Claude `connect_service`.

### 3. Applet створюється одразу enabled, нема draft

**Симптом:** хочеш зібрати applet поетапно, протестувати, потім увімкнути —
а воно вже live.

**Workaround:**
```python
slug = create_applet(...)
disable_applet(slug)        # тепер draft
# … тестуй edit_applet …
enable_applet(slug)         # коли готово
```

### 4. `edit_applet` = full replacement

**Симптом:** хочеш поміняти один field — а треба передавати все.

**Workaround:** завжди починай з `get_applet(slug)`, бери з відповіді
`configuration_template`, міняй що треба, передавай назад повністю.
Не намагайся передати тільки diff — буде втрата inших полів.

### 5. Edit community applet = форк

**Симптом:** edit'нув популярний community applet — у тебе новий slug,
оригінал не змінився.

**Очікувана поведінка**, але fix цього нема. Памятай: edit на спільному
applet створює твою копію, попередня лишається у автора.

## Service-level gaps

### 6. Facebook personal profile posting = недоступно

**Причина:** Meta закрила Graph API permission для personal posts у 2018
після Cambridge Analytica.

**Workarounds (за пріоритетом):**
1. **Hopscotch** (підключений) — proxy-сервіс що постить через свій engine.
   Action: `publish_post`. Підключай Facebook у Hopscotch settings, не в IFTTT.
2. **Browser-агент** (Claude in Chrome / manus.im / Playwright) — діє як
   залогінений користувач, тисне кнопки. Найгнучкіше, але крихке.
3. **Facebook Page** (не personal) — IFTTT має action `create_page_post`
   якщо ти admin сторінки.

### 7. Instagram personal posting = недоступно

Те саме що FB. Лише Instagram Business + Hopscotch.

### 8. LinkedIn — тільки post, нема read

**Симптом:** хочеш моніторити свою стрічку / DMs / повідомлення.

**Причина:** LinkedIn API закритий для consumer apps.

**Workarounds:**
- `linkedin-api` Python (unofficial scraper) — банять акаунт, **не раджу
  під час job search**
- Browser-агент — те саме що для FB
- Email digest від LinkedIn → IFTTT email trigger → Sheet/Slack — pull
  notification замість API

### 9. AI Assistant `linkedin_post` / `linkedin_article` = generic bloat

**Симптом:** генерує 8-секційні пости зі структурою "Highlights / Value I bring
/ How to reach me / Hashtags / Notes". Літеральні placeholders типу
`[your email]` лишаються в тексті.

**Workaround:** не використовуй для повних постів. Тільки:
- ✅ `linkedin_headline` (профіль до 220 char)
- ✅ `linkedin_hashtag_generator` (швидкий список)
- 🟡 `linkedin_tailor` (rewrite готового тексту в LinkedIn-стилі)

Повноцінні пости пиши Claude'ом (Opus / Sonnet) у голосі користувача.

### 10. Twitter/X — нестабільно

Через закриття безкоштовного API (2023) частина IFTTT applets для X
працюють через workaround'и які ламаються кожні 6 місяців. Перевіряй
актуальність перед налаштуванням.

## Auth & runtime gaps

### 11. `Account not found, account ID 0 is invalid`

**Симптом:** перший виклик `run_query` з account_id=0.

**Причина:** треба явно отримати real account_id через `connect_service`.

**Fix:**
```python
result = connect_service("linkedin")
account_id = result["accounts"][0]["id"]  # реальний int
```

### 12. Email trigger не спрацьовує

**Чек-лист:**
- [ ] Шлеш з тієї ж адреси що в IFTTT settings? (для Dmytro: techsd@gmail.com)
- [ ] Tag у Subject, не в body?
- [ ] Tag правильний (case-sensitive у IFTTT engine, перевір applet config)?
- [ ] Applet enabled? (`my_applets` → `enabled: true`)
- [ ] Service не offline? (`get_services` → `offline: false`)
- [ ] Не >750 emails/day (IFTTT email service ліміт)?

**Latency:** очікуй 30 сек — 2 хв затримки. Не миттєво.

### 13. LinkedIn rate limits

LinkedIn API офіційно дозволяє ~25 пости/день, на практиці після 3-5 за
короткий час може почати ловити soft-limits. Для job search більше 1
посту на день не треба.

## Безпекові gaps (для Dmytro персонально)

### 14. IFTTT логує всі applet runs

Запити, відповіді, body emailів — все в історії на ifttt.com/activity.
Не клади в email body нічого OPSEC-чутливого. Якщо треба захищене —
шифруй на боці клієнта.

### 15. Connected services мають OAuth tokens у IFTTT

Compromise IFTTT акаунту = compromise LinkedIn/FB/Reddit/Sheets/Drive
доступу одночасно. Включи 2FA на ifttt.com (Settings → Security).

### 16. AI Assistant prompts → IFTTT сервери (не Anthropic)

Все що передаєш у `run_query` AI Assistant'у йде на IFTTT-side LLM.
Не передавай чутливі дані в `topic` / `social_media_copy` поля.

## Що **не входить** у IFTTT MCP взагалі

Не пробуй це через IFTTT, шукай інший інструмент:

- ❌ Запис в Google Drive файлів великих за ~3MB
- ❌ Real-time monitoring (IFTTT poll-based, latency 1-15 хв)
- ❌ Складні умовні гілки (нема if/else у applet — тільки лінійний flow)
- ❌ Парсинг JSON відповідей з webhook (тільки string ingredients)
- ❌ Збереження state між run'ами applet (stateless)
- ❌ Більше 1 trigger на applet
- ❌ Loop / batch processing

Для цього → Claude Code script + Anthropic API напряму.

## Dispatch-specific gaps

### 17. Sleep mode = смерть задачі

**Симптом:** запустив довгу Dispatch задачу з телефону, повернувся через
годину — не виконано, статус "stalled" або тред мовчить.

**Причина:** Win11 заснув. Dispatch вимагає `your computer stays awake`.

**Workaround:**
- `Keep awake` toggle у Dispatch settings → ON (це вбудований wake-lock)
- Альтернатива: Windows Power Settings → "Sleep when on AC" = Never
- Перевір що lid-close action не = sleep (Power → Choose what closing the lid does)

### 18. Mobile notifications за замовчуванням не працюють

**Симптом:** у Dispatch settings warning "Notifications won't reach your
phone yet. Open Claude on your phone and allow notifications."

**Fix:** Android → Claude app → Settings → Notifications → Allow.
Без цього async-сесії мовчазні, не дізнаєшся що Claude закінчив або
питає clarification.

### 19. Bypass permissions = root-tier повноваження

При увімкненому "Code permissions: Bypass" + "Computer use" + "Allow all
browser actions" агент може:
- Виконати будь-яку bash команду без dialog'а
- Видалити файли
- Запостити з твого залогіненого Chrome
- Робити screenshots екрану (включно з чутливими вікнами)

**Це не баг, а design.** Просто пам'ятай: Dispatch session = remote root
shell з мобільного. Скомпрометований телефон = повний доступ до ноута.

**Mitigations:**
- 2FA на claude.ai обов'язкова
- Не залишати OPSEC-чутливі файли/чати відкритими під час Dispatch
- Periodic review активних сесій: claude.ai → Settings → Active sessions

### 20. Dispatch tied до одного host'у

Не можна перемикатися між Win11 і UserLAnd Ubuntu автоматично. Dispatch
прив'язаний до тієї машини на якій крутиться Claude Desktop / Claude Code
з активною Dispatch панеллю. Якщо ноут вимкнений — задачі не виконуються,
fallback на UserLAnd ручний (через Claude Code напряму, не Dispatch).

### 21. Battery drain на ноуті

`Keep awake` блокує енергозбереження. На ноуті від батареї — швидке
розрядження + нагрів. Dispatch практичний на стаціонарному режимі або
plugged-in. На батареї — короткі сесії.

### 22. Output'и Dispatch'а виходять за межі локалки

Файли що Claude генерує під час Dispatch сесії і зберігає в Outputs panel
проходять через сервери Anthropic (щоб бути видимими з мобільного).
Чутливе — або не клади у Outputs (тримай тільки локально на диску), або
шифруй до зберігання.

### 23. Browser actions = твоя digital identity

Коли Claude через Dispatch робить browser actions — він діє з твого
залогіненого профілю в Chrome. LinkedIn page views, FB activity, всі
cookies — як твої. Не давай агенту масово навігувати по сторінках
рекрутерів/компаній — патерн активності виглядає як automated scraping
для платформи.

## Quick diagnostic flow

Коли щось не працює:

```
1. get_user_info       → tier OK? not suspended?
2. my_applets          → applet enabled? archived?
3. get_applet(slug)    → config sane? accounts not offline?
4. connect_service(s)  → re-auth якщо offline:true
5. Test із простішим payload (короткий subject, без unicode)
6. Чекай 2-3 хв (eventual consistency)
7. ifttt.com/activity  → бачиш run? success/error?
```

Якщо все вище OK і досі не працює — швидше за все **це quirk специфічного
сервісу** (LinkedIn API глюк, Meta deprecation), а не IFTTT MCP. Перевіряй
status.ifttt.com.
