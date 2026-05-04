# IFTTT × Claude — doc-pack

Робочий комплект інструкцій для використання IFTTT MCP-конектора з Claude
(LLM + AI Agents) у двошаровій архітектурі: **IFTTT** як account-level
dispatch fabric для соцмереж/connectors + **Dispatch** як remote control
твого Win11 worker'а з мобільного. Аудит проведений 2026-05-04 на акаунті
techsd2 (Pro+).

## Що в пакеті

| Файл | Для чого | Куди класти |
|---|---|---|
| `CLAUDE.md` | Project-level context: account state, 18 MCP tools, conventions, account IDs | Корінь репо або `~/.claude/CLAUDE.md` (Claude Code) |
| `AGENT.md` | Operating policy для posting-агента: HITL gates, OPSEC, voice rules | Поряд з CLAUDE.md, або в agent definition |
| `SKILL.md` | Anthropic skill format: триггериться на IFTTT/social media запити | `~/.claude/skills/ifttt-social-poster/SKILL.md` |
| `PROMPTS.md` | 10 готових промптів: audit, applet build, post generation, calibration | Особиста бібліотека (Notion / Obsidian / репо) |
| `GAPS.md` | 16 known gaps + workarounds + diagnostic flow | Reference при дебагу |

## Як використати

### Сценарій 1. Швидкий старт у новій Claude сесії

Скопіюй вміст `CLAUDE.md` у перше повідомлення. Claude матиме:
- Знання про тулзи без re-discovery
- Cached account IDs (linkedin/facebook/email/etc)
- Список активних applets

### Сценарій 2. Claude Code проект для постингу

```
my-posting-project/
├── CLAUDE.md           ← cюди скопіюй CLAUDE.md
├── AGENT.md            ← cюди скопіюй AGENT.md
├── topics.md           ← твоя черга тем
└── posts/
    └── archive/        ← опубліковані пости (для voice calibration)
```

Запускай `claude` в цій теці — обидва markdown'и автоматично завантажаться
у context.

### Сценарій 3. Reusable skill (Claude Desktop / Code)

```
~/.claude/skills/ifttt-social-poster/
├── SKILL.md
└── references/
    ├── CLAUDE.md
    ├── AGENT.md
    ├── PROMPTS.md
    └── GAPS.md
```

Тепер скилл триггериться автоматично коли ти просиш постити, налаштувати
applet, або згадуєш IFTTT. Працює в усіх сесіях.

### Сценарій 4. Mobile / швидкий доступ

Збережи `PROMPTS.md` як note в Obsidian / Apple Notes. Копіюй промпт #N
у мобільний Claude — отримуєш консистентну якість без щоразу
пояснювати контекст.

## Update strategy

Doc-pack — snapshot станом на 2026-05-04. Що може застаріти:

- 🔴 Кількість connected services (45 зараз) — змінюється коли додаєш нові
- 🔴 Список active applets (зараз 2) — змінюється з кожним create_applet
- 🟡 IFTTT MCP tool inventory — стабільний, але Anthropic може додавати
- 🟢 LinkedIn/FB capabilities — рідко міняються (вже довго так як є)
- 🟢 Email trigger pattern — універсальний, не міняється

**Рекомендація:** раз на 1-2 місяці прогнати "audit" промпт #1 з
PROMPTS.md, оновити account IDs та applet list у CLAUDE.md.

## Залежності

- IFTTT акаунт Pro+ (~$3.50/міс) — для AI assistants та >2 applets
- IFTTT MCP підключений у Claude (claude.ai → Settings → Connectors)
- Claude Desktop на Win11 з активною Dispatch панеллю — для remote execution з мобільного
- Android Claude app з дозволеними notifications — для async approval flow
- Будь-який email клієнт для тригеру (Gmail найпростіше)
- Опційно: Win11 Task Scheduler для повністю scheduled режиму (без manual trigger)
