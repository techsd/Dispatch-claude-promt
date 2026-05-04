# PROMPTS.md — Reusable prompt library для IFTTT workflow

> Готові промпти для частих задач. Копіюй у Claude Desktop / Code / mob,
> підставляй змінні в `<кутових>` дужках.

## 1. Швидкий audit стану

```
Зроби audit мого IFTTT через MCP:
1. get_user_info — tier
2. my_applets — що працює зараз
3. get_services — підключені сервіси (виведи тільки relevant: linkedin, 
   facebook, reddit, telegram, instagram, hopscotch + всі ai_* services)
4. Підсумуй: що готово до використання, що треба підключити, які applets є.
```

## 2. Створення Email→Platform applet'у

```
Створи applet через IFTTT MCP:
- trigger: email tagged "<#тег>"
- action: запостити в <linkedin|reddit|...> текст з {{Subject}} як 
  заголовок + {{Body}} як тіло
- name: "Email <#тег> → <Platform>"
- description українською

Спершу: connect_service для платформи + email, отримай account_ids.
Потім get_steps для action service. Потім create_applet.
Підтверди що applet enabled.
```

## 3. LinkedIn post у голосі Dmytro

```
Напиши LinkedIn пост англійською у моєму голосі.

Тема: <тема>
Контекст з мого досвіду: <конкретний кейс/цифри/інструменти>
Ціль поста: <recruiter visibility | technical credibility | networking>

Стиль:
- Engineer-to-engineer, без HR fluff
- Перший рядок = технічний hook, не "Excited to share"
- Конкретні числа > superlatives ("23k LOC, 80+ sites" не "extensive")
- Без emoji, без "🚀", без exclamation marks
- 150-250 слів
- 3-4 хештеги в кінці, релевантні (не #motivation)
- Закінчення = технічне питання або open challenge, не "Thoughts? 👇"

Не використовуй IFTTT AI Assistant для генерації — пиши сам.
Покажи 2 варіанти різного angle. Я виберу і запощу через email #li.
```

## 4. Headline профілю (через AI Assistant)

```
Згенеруй LinkedIn headline через ai_linkedin_assistant.linkedin_headline.

Topic: <стислий опис ролі + ключові скіли + унікальний angle, до 200 слів>

Language: English

Після генерації — скороти до 220 символів максимум (LinkedIn ліміт), 
пайплайнами " | ", найважливіше першим.
```

## 5. Hashtag research

```
Згенеруй 5 hashtag через ai_linkedin_assistant.linkedin_hashtag_generator
для теми: <тема>

Потім окремо: glance твоїми очима, які з них realistic для technical 
audience (рекрутери дроновики, defense tech HM), а які — generic spray 
(#motivation #success). Запропонуй фінальні 3-4.
```

## 6. Tailor існуючого тексту

```
Прогнали існуючий текст через IFTTT tailor:
service: ai_linkedin_assistant
slug: linkedin_tailor
fields:
  social_media_copy: "<твій оригінал>"
  use_emojis: do not use
  tags: include 3
  language: English
```

## 7. Audit applet'у на проблеми

```
Applet <slug> не спрацьовує (або спрацьовує дивно).

Зроби get_applet(<slug>), покажи configuration. Перевір:
- enabled?
- account для trigger service і action service — offline?
- Чи є очевидні помилки в fields (напр. {{ingredient}} який не існує 
  у trigger)?
- Якщо trigger = email — чи правильний tag і чи я шлю з правильної From?

Запропонуй що поправити. Не змінюй автоматично — покажи diff і чекай 
підтвердження.
```

## 8. Migration: applet → applet (з оновленим action)

```
Я хочу перебудувати applet <slug>:
- Залишити trigger як є
- Замінити action: <опис нового action>

Кроки:
1. get_applet(<slug>) — забери configuration_template
2. Покажи мені поточний vs новий план (diff)
3. Чекай мого "ok"
4. edit_applet з новою конфігурацією (full replacement)
5. Підтверди enabled
```

## 9. Контент-календар на тиждень (semi-auto setup)

```
У мене є topic queue: <вкажи джерело — Sheet URL / список тут>

На цей тиждень (пн-пт):
1. Підбери 5 тем з queue, по одній на день
2. Для кожної — згенеруй draft за промптом #3 вище
3. Покажи всі 5 одним батчем (мені простіше approve чергою)
4. Після approve — згенеруй для кожного draft email body 
   (кому: trigger@applet.ifttt.com, тема: #li <hook>, тіло: post)
5. Я скопіюю в Gmail і відправлю

Не створюй scheduler автоматично — semi-auto з моїм approval.
```

## 10. Витягти Dmytro voice з останніх постів (calibration)

```
Я даю тобі 3-5 моїх останніх LinkedIn постів. Проаналізуй:
- Average word count
- Sentence rhythm (короткі/довгі, варіативність)
- Що я ніколи не пишу (анти-патерни)
- Які hooks працюють (які пости отримали engagement)
- Тон: де професійний, де humor, де push-back

Підсумуй у "voice card" (10-15 рядків) — використовуй як reference 
у наступних промптах #3.
```

## 11. Dispatch task: research роботодавця

> Шлеш з телефону у Dispatch чат. Виконується на Win11 з твоїм залогіненим
> Chrome — повноцінний LinkedIn доступ без скрейпінга.

```
Через computer use на моєму Chrome:
1. Відкрий linkedin.com/company/<company-slug>/jobs/ 
2. Перепиши топ-10 vacancies які матчать "RF / embedded / drone detection"
   у форматі: title | location | seniority | посилання
3. Зайди в "About" компанії — витягни розмір команди, headquarters, 
   recent funding/news (якщо є на сторінці)
4. Збережи все як `research-<company>.md` у Outputs

Після завершення — push notification, я подивлюсь з телефону.
```

## 12. Dispatch task: weekly post batch (scheduled mode)

> Запускається через Win Task Scheduler 03:00 щонеділі. Працює на Win11
> з доступом до topics.md в репо і IFTTT MCP для tailor через AI Assistant.

```
Раз на тиждень:
1. Прочитай ~/projects/job-search/topics.md (status=queued)
2. Вибери 5 тем найрелевантніших для LinkedIn job search audience
3. Для кожної — згенеруй draft 150-250 слів у моєму голосі
   (style reference: ~/projects/job-search/posts/archive/*.md)
4. Збережи кожен draft як `draft-<id>-<date>.md` в Outputs
5. У Dispatch чат відправ 5 повідомлень з preview і кнопками:
   "Draft #N: <hook>\n\n<preview>\n\nReply: /yes /edit <hint> /skip"
6. Чекай моїх reply 4 години (timeout → skip)
7. Для кожного /yes — викликай IFTTT run_action: linkedin.share_text 
   з фінальним текстом
8. Онови topics.md: status=published або skipped

Не публікуй нічого без явного /yes.
```

## Шаблон email для копіпасту в Gmail

```
To:      trigger@applet.ifttt.com
From:    techsd@gmail.com   ← обов'язково цей! інакше IFTTT ігнорує
Subject: #li <hook line>

<body — буде опубліковано з {{Subject}}\n\n{{Body}} в LinkedIn>
```

⚠️ Tag (`#li`) має бути у Subject, не в body.
