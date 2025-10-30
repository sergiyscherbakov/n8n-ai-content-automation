# n8n Workflows - Повна документація

## Огляд проєкту

Цей проєкт містить три взаємопов'язані n8n workflow для автоматизації створення контенту з використанням штучного інтелекту:

1. **Website Scraper** - основний workflow для збору даних та генерації статей
2. **get_Image** - генерація зображень через OpenAI DALL-E
3. **get_podcast** - створення аудіо-подкастів через OpenAI TTS

---

## Швидкий старт

### Крок 1: Імпорт workflows

1. Відкрийте n8n
2. Імпортуйте файли в наступному порядку:
   - `get_podcast.json`
   - `get_Image-2.json`
   - `Website scraper-2.json`

### Крок 2: Налаштування Credentials

Вам знадобляться:

| Credential | Де отримати | Використовується в |
|------------|-------------|-------------------|
| **OpenAI API** | https://platform.openai.com/api-keys | Всі три workflow |
| **Google Sheets OAuth2** | Google Cloud Console | Website Scraper |
| **Apify OAuth2** | https://console.apify.com/account/integrations | Website Scraper |

### Крок 3: Активація

- ✅ **Активуйте:** Website Scraper, get_Image
- ❌ **НЕ активуйте:** get_podcast (викликається автоматично)

---

## Структура проєкту

```
📁 n8n Workflows
│
├── 📄 get_podcast.json                      # Workflow для аудіо
├── 📄 get_Image-2.json                      # Workflow для зображень
├── 📄 Website scraper-2.json                # Основний workflow
│
├── 📘 get_podcast_Документація.md           # Детальна документація
├── 📘 get_Image_Документація.md             # Детальна документація
├── 📘 Website_Scraper_Документація.md       # Детальна документація
│
└── 📖 README_n8n_Workflows.md               # Цей файл
```

---

## Детальна документація

### 1. Website Scraper

**Файл:** `Website_Scraper_Документація.md`

**Опис:** Комплексний workflow для автоматизації створення контенту. Включає:
- Скрапінг веб-сайтів через Apify
- Збереження даних в Google Sheets
- AI Agent для генерації статей
- Інтеграція з get_Image та get_podcast

**Основні компоненти:**
- 11 нод
- 3 типи credentials
- 2 режими роботи (скрапінг + AI чат)

**Детальна інформація:**
- [Читати повну документацію →](Website_Scraper_Документація.md)

**Швидкі посилання:**
- [Опис workflow](Website_Scraper_Документація.md#1-опис)
- [Схема workflow](Website_Scraper_Документація.md#2-схема-workflow)
- [Інструкція з налаштування](Website_Scraper_Документація.md#4-інструкція-з-налаштування-покроково)
- [Типові помилки](Website_Scraper_Документація.md#8-типові-помилки-та-рішення)

---

### 2. get_Image

**Файл:** `get_Image_Документація.md`

**Опис:** Workflow для генерації зображень за допомогою OpenAI DALL-E 3.

**Основні можливості:**
- Генерація зображень з текстових промптів
- Підтримка MCP протоколу
- Автоматична оптимізація промптів через AI
- Інтеграція з іншими workflow

**Основні компоненти:**
- 5 нод
- 1 credential (OpenAI)
- Підтримка 2 режимів виклику (MCP + Execute Workflow)

**Детальна інформація:**
- [Читати повну документацію →](get_Image_Документація.md)

**Швидкі посилання:**
- [Опис workflow](get_Image_Документація.md#1-опис)
- [Схема workflow](get_Image_Документація.md#2-схема-workflow)
- [Інструкція з налаштування](get_Image_Документація.md#4-інструкція-з-налаштування-покроково)
- [FAQ](get_Image_Документація.md#10-faq-часті-питання)

---

### 3. get_podcast

**Файл:** `get_podcast_Документація.md`

**Опис:** Простий workflow для перетворення тексту в аудіо через OpenAI TTS.

**Основні можливості:**
- Генерація аудіо українською та іншими мовами
- 6 різних голосів на вибір
- Підтримка текстів до 4096 символів
- Швидка обробка (3-15 секунд)

**Основні компоненти:**
- 2 ноди
- 1 credential (OpenAI)
- Вихід: MP3 файл

**Детальна інформація:**
- [Читати повну документацію →](get_podcast_Документація.md)

**Швидкі посилання:**
- [Опис workflow](get_podcast_Документація.md#1-опис)
- [Схема workflow](get_podcast_Документація.md#2-схема-workflow)
- [Інструкція з налаштування](get_podcast_Документація.md#4-інструкція-з-налаштування-покроково)
- [Розширені налаштування](get_podcast_Документація.md#9-розширені-налаштування)

---

## Схема взаємодії workflows

```
┌─────────────────────────────────────────────────────────────┐
│                    Website Scraper                          │
│                   (Головний workflow)                       │
└─────────────────────────────────────────────────────────────┘
                            │
                            ├─── When chat message received
                            │
                            ├─── AI Agent (gpt-5)
                            │      ├─── Simple Memory
                            │      ├─── get_articles (Google Sheets)
                            │      │
                            │      ├─── get_Image2 (MCP Client)
                            │      │       │
                            │      │       └──> викликає
                            │      │            ↓
                            │      │    ┌──────────────────┐
                            │      │    │   get_Image      │
                            │      │    │   workflow       │
                            │      │    └──────────────────┘
                            │      │            ↓
                            │      │    Генерує зображення
                            │      │    (OpenAI DALL-E)
                            │      │            ↓
                            │      │    Повертає URL
                            │      │
                            │      └─── get_podcast (Tool)
                            │              │
                            │              └──> викликає
                            │                   ↓
                            │           ┌──────────────────┐
                            │           │   get_podcast    │
                            │           │   workflow       │
                            │           └──────────────────┘
                            │                   ↓
                            │           Генерує аудіо
                            │           (OpenAI TTS)
                            │                   ↓
                            │           Повертає MP3
                            │
                            ├─── Get row(s) in sheet
                            │       ↓
                            ├─── Run an Actor (Apify)
                            │       ↓
                            ├─── Get dataset items
                            │       ↓
                            └─── Append row in sheet
```

---

## Вартість використання

### OpenAI API

| Сервіс | Модель | Ціна | Приклад |
|--------|--------|------|---------|
| **Chat** | gpt-5 | ~$0.10 за 1K токенів | Стаття 800 слів ≈ $0.15 |
| **Зображення** | DALL-E 3 (standard) | $0.040 за зображення | 1 зображення = $0.04 |
| **Зображення** | DALL-E 3 (HD) | $0.080 за зображення | 1 HD зображення = $0.08 |
| **Аудіо** | TTS-1 | $0.015 за 1K символів | 5 хв подкаст ≈ $0.17 |
| **Аудіо** | TTS-1-HD | $0.030 за 1K символів | 5 хв HD подкаст ≈ $0.34 |

### Apify

| Сервіс | Ціна | Примітка |
|--------|------|----------|
| **Website Content Crawler** | $0.25 за 1000 сторінок | Залежить від розміру сайту |
| **Compute Units** | Входять у план | Безкоштовний план: 5$ кредитів |

### Google Sheets

- **Безкоштовно** - API викликів достатньо для більшості випадків

### Приклад повної вартості

**Сценарій:** Користувач просить створити статтю з зображенням та подкастом

```
1. Скрапінг 1 сайту (Apify):        $0.01
2. AI генерація статті (gpt-5):    $0.15
3. Генерація зображення (DALL-E):  $0.04
4. Генерація подкасту (TTS):       $0.17
──────────────────────────────────────────
ЗАГАЛОМ:                            $0.37
```

---

## Системні вимоги

### n8n

- **Хмарна версія:** Будь-який план (Starter, Pro, Enterprise)
- **Self-hosted:** n8n v1.0.0 або новіша

### Node versions

- Website Scraper: Використовує ноди версій 1.x - 4.x
- get_Image: Використовує ноди версій 1.x - 2.x
- get_podcast: Використовує ноди версій 1.x

### API Requirements

- OpenAI API key (обов'язково)
- Google Cloud Project (для Google Sheets)
- Apify account (для скрапінгу)

---

## Налаштування credentials

### 1. OpenAI API

**Крок 1:** Отримання ключа
```
1. Перейдіть: https://platform.openai.com/api-keys
2. Натисніть: + Create new secret key
3. Назва: "n8n-workflows"
4. Скопіюйте ключ (показується один раз!)
```

**Крок 2:** Додавання в n8n
```
1. n8n → Credentials → Add Credential
2. Тип: OpenAI API
3. Назва: OpenAi account
4. API Key: [вставте ваш ключ]
5. Save
```

**Використовується в:**
- Website Scraper (AI Agent, OpenAI Chat Model)
- get_Image (Generate an image)
- get_podcast (Generate audio)

---

### 2. Google Sheets OAuth2

**Крок 1:** Створення Google Cloud Project

```
1. Перейдіть: https://console.cloud.google.com/
2. Створіть новий проєкт або виберіть існуючий
3. Увімкніть Google Sheets API:
   - APIs & Services → Enable APIs and Services
   - Шукайте: "Google Sheets API"
   - Enable
```

**Крок 2:** Створення OAuth2 Credentials

```
1. APIs & Services → Credentials
2. Create Credentials → OAuth client ID
3. Application type: Web application
4. Authorized redirect URIs:
   - https://[ваш-instance].app.n8n.cloud/rest/oauth2-credential/callback
5. Скопіюйте Client ID та Client Secret
```

**Крок 3:** Додавання в n8n

```
1. n8n → Credentials → Add Credential
2. Тип: Google Sheets OAuth2 API
3. Назва: Google Sheets account
4. Client ID: [вставте]
5. Client Secret: [вставте]
6. Connect my account → Авторизація
7. Save
```

**Використовується в:**
- Website Scraper (Get row(s) in sheet, Append row in sheet, get_articles)

---

### 3. Apify OAuth2

**Крок 1:** Отримання токена

```
1. Перейдіть: https://console.apify.com/account/integrations
2. Знайдіть секцію "Personal API tokens"
3. Створіть новий токен або використайте існуючий
4. Скопіюйте токен
```

**Крок 2:** Додавання в n8n

```
1. n8n → Credentials → Add Credential
2. Тип: Apify OAuth2 API
3. Назва: Apify account
4. Access Token: [вставте токен]
   або
   Connect my account → OAuth авторизація
5. Save
```

**Використовується в:**
- Website Scraper (Run an Actor, Get dataset items)

---

## Типові сценарії використання

### Сценарій 1: Автоматична генерація статей

```
Input: "Створи статтю про квантові комп'ютери"

Процес:
1. AI Agent аналізує запит
2. get_articles шукає релевантні дані в Google Sheets
3. AI генерує текст статті (800-1000 слів)
4. Створює промпт для зображення
5. get_Image2 → get_Image workflow генерує ілюстрацію
6. AI перефразовує статтю для подкасту
7. get_podcast генерує аудіо-версію

Output:
- Текст статті (markdown)
- Зображення (URL, дійсний 2 години)
- Аудіофайл (MP3, binary data)
```

**Час виконання:** 15-25 секунд
**Вартість:** ~$0.35

---

### Сценарій 2: Збір даних з веб-сайтів

```
Input: URLs у Google таблиці cc_input

Процес:
1. Get row(s) in sheet читає URLs
2. Run an Actor запускає Apify scraper
3. Website Content Crawler збирає контент
4. Конвертує HTML → Markdown
5. Get dataset items витягує результати
6. Append row in sheet зберігає в cc_output

Output:
- Таблиця з даними: loadedTime, loadedUrl, text
```

**Час виконання:** 30-60 секунд на сайт
**Вартість:** ~$0.01 на сайт

---

### Сценарій 3: Генерація подкасту з існуючого тексту

```
Input: Текст статті (до 4096 символів)

Процес:
1. Виклик get_podcast workflow
2. When Executed by Another Workflow приймає текст
3. Generate audio (OpenAI TTS) створює MP3
4. Повертає binary data

Output:
- Аудіофайл MP3 (24 kHz, 128 kbps, mono)
```

**Час виконання:** 3-10 секунд
**Вартість:** $0.015 за 1000 символів

---

## Troubleshooting (Швидке вирішення проблем)

### Проблема: "Workflow не запускається"

**Перевірте:**
1. ✅ Workflow активний (Active: ON)
2. ✅ Credentials налаштовані правильно
3. ✅ Немає помилок у нодах (червоні позначки)

**Рішення:**
- Відкрийте Executions → перегляньте останню помилку
- Перевірте кожну ноду на наявність помилок

---

### Проблема: "OpenAI API не працює"

**Симптоми:**
- "Invalid API key"
- "Insufficient quota"
- "Rate limit exceeded"

**Рішення:**
1. Перевірте API ключ: https://platform.openai.com/api-keys
2. Перевірте баланс: https://platform.openai.com/account/billing
3. Поповніть рахунок або зачекайте (rate limit)

---

### Проблема: "Google Sheets не підключається"

**Симптоми:**
- "Authentication failed"
- "Document not found"

**Рішення:**
1. Reconnect account у credentials
2. Перевірте доступ до таблиці (share з вашим Google акаунтом)
3. Оновіте Document ID у нодах

---

### Проблема: "Apify scraper не працює"

**Симптоми:**
- "Actor not found"
- "Dataset is empty"

**Рішення:**
1. Перевірте Apify credentials
2. Перевірте, чи існує актор: https://console.apify.com/actors
3. Подивіться логи актора для діагностики

---

### Проблема: "MCP endpoint не відповідає"

**Симптоми:**
- "Webhook not found"
- "Connection refused"

**Рішення:**
1. Переконайтеся, що get_Image workflow активний
2. Перевірте URL endpoint у get_Image2
3. Перевірте webhook ID співпадає

---

## Найкращі практики

### 1. Безпека

- ❌ Ніколи не діліться credentials з іншими
- ✅ Регулярно оновлюйте API ключі
- ✅ Використовуйте environment variables для чутливих даних
- ✅ Обмежте доступ до workflow (Team plans)

### 2. Оптимізація витрат

- ✅ Використовуйте кешування (Google Sheets) для уникнення повторних запитів
- ✅ Обмежте довжину промптів для AI
- ✅ Використовуйте tts-1 замість tts-1-hd для чернеток
- ✅ Batch processing для кількох елементів

### 3. Продуктивність

- ✅ Збільште timeout для довгих операцій
- ✅ Використовуйте Split In Batches для великих даних
- ✅ Додайте Error Workflow для обробки помилок
- ✅ Моніторте виконання через Executions

### 4. Зберігання даних

- ✅ Завжди зберігайте згенеровані зображення (URL дійсний 2 год)
- ✅ Використовуйте Google Drive або Dropbox для довгострокового зберігання
- ✅ Додайте логування в Google Sheets
- ✅ Backup workflow файлів регулярно

---

## Розширення функціоналу

### Ідеї для покращення

1. **Автоматична публікація:**
   - Додайте WordPress API node
   - Публікуйте статті автоматично

2. **Scheduled запуск:**
   - Використайте Cron trigger
   - Автоматично генеруйте контент щодня

3. **Telegram notifications:**
   - Додайте Telegram node
   - Отримуйте сповіщення про нові статті

4. **Переклад:**
   - Додайте DeepL або Google Translate API
   - Автоматично перекладайте статті

5. **SEO оптимізація:**
   - Додайте Code node для генерації meta-tags
   - Автоматично створюйте SEO-friendly URLs

---

## Підтримка та ресурси

### Офіційна документація

- **n8n:** https://docs.n8n.io/
- **OpenAI:** https://platform.openai.com/docs
- **Apify:** https://docs.apify.com/
- **Google Sheets API:** https://developers.google.com/sheets/api

### Спільнота

- **n8n Community Forum:** https://community.n8n.io/
- **n8n Discord:** https://discord.gg/n8n
- **Stack Overflow:** [n8n tag](https://stackoverflow.com/questions/tagged/n8n)

### Корисні посилання

- **n8n Templates:** https://n8n.io/workflows
- **OpenAI Status:** https://status.openai.com/
- **Apify Actors:** https://apify.com/store

---

## Changelog (Історія змін)

### v1.0.0 (29 жовтня 2024)

- ✅ Створено Website Scraper workflow
- ✅ Створено get_Image workflow
- ✅ Створено get_podcast workflow
- ✅ Додано повну документацію для всіх workflows
- ✅ Додано інструкції з налаштування credentials
- ✅ Додано приклади використання
- ✅ Додано troubleshooting guide

---

## Ліцензія та використання

Ці workflows створені для освітніх та комерційних цілей. Ви можете:
- ✅ Використовувати у власних проєктах
- ✅ Модифікувати під свої потреби
- ✅ Поширювати (з посиланням на автора)

**Примітка:** Використання API (OpenAI, Apify) підлягає їх власним умовам використання та ціновим політикам.

---

## Контакти

**Автор документації:** Claude Code AI Assistant
**Дата створення:** 29 жовтня 2024
**Версія:** 1.0.0

**Для питань та пропозицій:**
- Відкрийте Issue в репозиторії
- Або зв'яжіться через n8n Community Forum

---

## Швидкі посилання

| Документація | Файл | Опис |
|--------------|------|------|
| 📘 Website Scraper | [Website_Scraper_Документація.md](Website_Scraper_Документація.md) | Повна документація основного workflow |
| 📘 get_Image | [get_Image_Документація.md](get_Image_Документація.md) | Документація генерації зображень |
| 📘 get_podcast | [get_podcast_Документація.md](get_podcast_Документація.md) | Документація генерації аудіо |

---

**Дякуємо за використання наших workflows! 🚀**
