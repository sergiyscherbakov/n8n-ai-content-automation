# n8n AI Content Automation

Automated content creation system using n8n workflows with OpenAI integration for web scraping, article generation, image creation, and podcast production.

---

## 👨‍💻 Автор

**Розробник:** Сергій Щербаков
**Email:** sergiyscherbakov@ukr.net
**Telegram:** [@s_help_2010](https://t.me/s_help_2010)

### ☕ Задонатити на каву

> **USDT (BINANCE SMART CHAIN)**
> ```
> 0xDFD0A23d2FEd7c1ab8A0F9A4a1F8386832B6f95A
> ```
>
> Якщо цей проєкт допоміг вам автоматизувати створення контенту - підтримайте розробку! 🙏

---

## 📋 Зміст

1. [Огляд проєкту](#огляд-проєкту)
2. [Швидкий старт](#швидкий-старт)
3. [Workflow 1: Website Scraper (покрокова інструкція)](#workflow-1-website-scraper)
4. [Workflow 2: get_Image (покрокова інструкція)](#workflow-2-get_image)
5. [Workflow 3: get_podcast (покрокова інструкція)](#workflow-3-get_podcast)
6. [Умови спрацювання get_Image та get_podcast](#умови-спрацювання)
7. [Вартість використання](#вартість-використання)
8. [Troubleshooting](#troubleshooting)

---

## Огляд проєкту

### Що робить система?

Система складається з 3 взаємопов'язаних n8n workflows:

1. **Website Scraper** - головний workflow з AI Agent для генерації статей
2. **get_Image** - сервіс генерації зображень через DALL-E 3
3. **get_podcast** - сервіс конвертації тексту в аудіо через TTS

### Можливості

- 🌐 **Скрапінг веб-сайтів** через Apify з конвертацією в markdown
- 📝 **Генерація статей** через GPT-5 з контекстом з Google Sheets
- 🖼️ **Створення зображень** через DALL-E 3 з автоматичною оптимізацією промптів
- 🎙️ **Генерація подкастів** через OpenAI TTS на 50+ мовах
- 📊 **Збереження даних** в Google Sheets
- 🔗 **MCP протокол** для зв'язку між workflows

---

## Швидкий старт

### Необхідні облікові записи

1. **OpenAI** - https://platform.openai.com/api-keys
2. **Google Cloud** - для Google Sheets API
3. **Apify** - https://console.apify.com/
4. **n8n** - хмарна версія або self-hosted

### Встановлення

```bash
# 1. Імпортуйте workflows в n8n в такому порядку:
get_podcast.json → get_Image-2.json → Website scraper-2.json

# 2. Налаштуйте credentials (детально нижче)

# 3. Активуйте workflows:
Website Scraper: ✅ ON
get_Image: ✅ ON
get_podcast: ❌ OFF (викликається автоматично)
```

---

## Workflow 1: Website Scraper

**Файл:** `Website scraper-2.json`

### Загальна схема

```
When chat message received (тригер)
         ↓
    AI Agent (GPT-5)
    ├── OpenAI Chat Model
    ├── Simple Memory
    ├── get_articles (Google Sheets Tool)
    ├── get_Image2 (MCP Client Tool)
    └── інші інструменти

Паралельна гілка (скрапінг):
Get row(s) in sheet → Run an Actor → Get dataset items → Append row in sheet
```

---

### Покрокова інструкція по нодах

---

#### Нода 1: When chat message received

**Тип:** `@n8n/n8n-nodes-langchain.chatTrigger`

**Що робить:** Приймає повідомлення від користувача в чат-інтерфейсі n8n.

**Вхідні дані від користувача:**
```
Текст у чаті: "Створи статтю про штучний інтелект з ілюстрацією та подкастом"
```

**Вихідні дані (передаються в AI Agent):**
```json
{
  "chatInput": "Створи статтю про штучний інтелект з ілюстрацією та подкастом"
}
```

**Налаштування:**
- Webhook ID: `33a69fb3-3ba8-45b4-b341-19c11a6880fa`
- Автоматично створюється при імпорті

**Як користувач взаємодіє:**
1. Відкрийте workflow в n8n
2. Натисніть **Chat** у правому верхньому куті
3. Введіть повідомлення
4. Натисніть Enter

---

#### Нода 2: AI Agent

**Тип:** `@n8n/n8n-nodes-langchain.agent`

**Що робить:** Головний AI агент, який керує всім процесом створення контенту.

**Вхідні дані:**
```json
{
  "chatInput": "Створи статтю про штучний інтелект з ілюстрацією та подкастом"
}
```

**Процес обробки:**

1. **Аналіз запиту:**
   - Розпізнає тему: "штучний інтелект"
   - Виявляє потреби: стаття + ілюстрація + подкаст

2. **Виклик інструменту get_articles:**
   ```json
   {
     "tool": "get_articles",
     "parameters": {
       "lookupValue": "штучний інтелект"
     }
   }
   ```

   **Відповідь від get_articles:**
   ```json
   [
     {
       "loadedTime": "2024-10-29T09:00:00Z",
       "loadedUrl": "https://forbes.com/ai-trends-2024",
       "text": "# AI Trends 2024\n\nArtificial intelligence continues..."
     }
   ]
   ```

3. **Генерація статті:**
   - Використовує OpenAI GPT-5
   - Створює текст на основі знайдених статей
   - Формат: заголовок, текст, кульмінація, фінал, хештеги

4. **Створення промпту для зображення:**
   - AI аналізує тему статті
   - Генерує промпт англійською: "Advanced AI neural network visualization with glowing nodes and connections, futuristic technology concept, 2K quality, horizontal"

5. **Виклик get_Image2:**
   ```json
   {
     "tool": "get_Image2",
     "parameters": {
       "prompt": "Advanced AI neural network visualization..."
     }
   }
   ```

   **Відповідь від get_Image2:**
   ```json
   {
     "url": "https://oaidalleapiprodscus.blob.core.windows.net/.../img-ai456.png",
     "revised_prompt": "A detailed visualization of an advanced..."
   }
   ```

6. **Перефразування для подкасту:**
   - AI перетворює статтю в дружній монолог
   - Спрощує термінологію
   - Додає звернення до аудиторії

7. **Виклик get_podcast:**
   ```json
   {
     "tool": "get_podcast",
     "parameters": {
       "podcast_text": "Вітаю, шановні слухачі! Сьогодні ми поговоримо про штучний інтелект..."
     }
   }
   ```

   **Відповідь від get_podcast:**
   ```json
   {
     "binary": {
       "data": "[MP3 аудіофайл]",
       "mimeType": "audio/mpeg"
     }
   }
   ```

**Вихідні дані (користувачу в чаті):**
```
# Штучний інтелект: Революція технологій

[Текст статті 800-1000 слів]

![AI Visualization](https://oaidalleapiprodscus.blob.core.windows.net/.../img-ai456.png)

🎙️ Аудіо-версія: [audio.mp3]

#штучнийінтелект #AI #технології #інновації
```

**System Prompt (критично важливий):**
```
РОЛЬ: Досвідчений автор статей з 15-річним досвідом

МОЖЛИВОСТІ:
- Генерувати статті
- Генерувати зображення (інструмент: get_Image2)
- Генерувати подкасти (інструмент: get_podcast)

АЛГОРИТМ:
1. Визначити тему від користувача
2. Використати get_articles для пошуку 10 останніх статей з Forbes
3. Якщо статті не відповідають темі - шукати наступні 10
4. Написати допис у структурі <ARTICLE>
5. Створити промпт для зображення англійською
6. Використати get_Image2 для генерації зображення
7. Перефразувати допис у формат дружнього монологу
8. Використати get_podcast для створення аудіо
```

**Налаштування credentials:**
- Credentials: Не потрібні (використовує підключені інструменти)

---

#### Нода 3: OpenAI Chat Model

**Тип:** `@n8n/n8n-nodes-langchain.lmChatOpenAi`

**Що робить:** Мовна модель GPT-5 для обробки запитів AI Agent.

**Підключення:** ai_languageModel → AI Agent

**Вхідні дані:**
```json
{
  "messages": [
    {
      "role": "system",
      "content": "[System Prompt з AI Agent]"
    },
    {
      "role": "user",
      "content": "Створи статтю про штучний інтелект..."
    }
  ]
}
```

**Процес обробки:**
- Надсилає запит до OpenAI API endpoint: `https://api.openai.com/v1/chat/completions`
- Модель: `gpt-5`
- Температура: за замовчуванням (0.7)

**Вихідні дані:**
```json
{
  "choices": [
    {
      "message": {
        "role": "assistant",
        "content": "# Штучний інтелект: Революція технологій\n\n[Згенерований текст статті]...",
        "tool_calls": [
          {
            "function": {
              "name": "get_articles",
              "arguments": "{\"lookupValue\":\"штучний інтелект\"}"
            }
          }
        ]
      }
    }
  ]
}
```

**Налаштування credentials:**
```
1. n8n → Credentials → OpenAI API
2. Назва: OpenAi account
3. API Key: sk-proj-XXXXXXXXXX (з https://platform.openai.com/api-keys)
```

---

#### Нода 4: Simple Memory

**Тип:** `@n8n/n8n-nodes-langchain.memoryBufferWindow`

**Що робить:** Зберігає історію розмови для контекстуальних відповідей.

**Підключення:** ai_memory → AI Agent

**Вхідні дані:**
```json
[
  {
    "role": "user",
    "content": "Привіт!"
  },
  {
    "role": "assistant",
    "content": "Вітаю! Чим можу допомогти?"
  },
  {
    "role": "user",
    "content": "Створи статтю про AI"
  }
]
```

**Процес обробки:**
- Зберігає останні N повідомлень (за замовчуванням: 10)
- При кожному новому запиті додає в контекст
- Автоматично видаляє старі повідомлення

**Вихідні дані (контекст для GPT-5):**
```json
{
  "memory": [
    "User: Привіт!",
    "Assistant: Вітаю! Чим можу допомогти?",
    "User: Створи статтю про AI"
  ]
}
```

**Налаштування:** Не потрібні, працює автоматично

---

#### Нода 5: get_articles

**Тип:** `n8n-nodes-base.googleSheetsTool`

**Що робить:** Інструмент для AI Agent - шукає статті в Google таблиці cc_output.

**Підключення:** ai_tool → AI Agent

**Коли спрацьовує:** AI Agent викликає цей інструмент коли потрібно знайти інформацію з раніше зіскрапених сайтів.

**Вхідні дані від AI Agent:**
```json
{
  "lookupValue": "штучний інтелект"
}
```

**Процес обробки:**
1. Підключається до Google Sheets через OAuth2
2. Відкриває таблицю: `1tlNjUavcyCaNoehcOOdZUqt4ZHjcNjvdF-IYm_VJ0Xk`
3. Шукає в колонці `loadedUrl` значення, що містить "штучний інтелект"
4. Повертає відповідні рядки

**Вихідні дані (повертаються AI Agent):**
```json
[
  {
    "loadedTime": "2024-10-29T09:00:00Z",
    "loadedUrl": "https://forbes.com/ai-trends-2024",
    "text": "# AI Trends 2024\n\nArtificial intelligence continues to evolve at a rapid pace. Major tech companies are investing billions in AI research. Machine learning models are becoming more sophisticated...\n\n[Повний текст статті в markdown, ~5000 символів]"
  },
  {
    "loadedTime": "2024-10-28T15:30:00Z",
    "loadedUrl": "https://forbes.com/neural-networks-breakthrough",
    "text": "# Neural Networks Breakthrough\n\nResearchers at MIT have developed a new neural network architecture..."
  }
]
```

**Налаштування credentials:**
```
1. n8n → Credentials → Google Sheets OAuth2 API
2. Назва: Google Sheets account
3. Client ID: [з Google Cloud Console]
4. Client Secret: [з Google Cloud Console]
5. Connect my account → Авторізація
```

**Налаштування параметрів:**
```
Document ID: 1tlNjUavcyCaNoehcOOdZUqt4ZHjcNjvdF-IYm_VJ0Xk
Sheet Name: Лист1 (gid=0)
Filter Column: loadedUrl
Lookup Value: ={{ $fromAI('values0_Value', '', 'string') }}
```

---

#### Нода 6: get_Image2

**Тип:** `@n8n/n8n-nodes-langchain.mcpClientTool`

**Що робить:** MCP клієнт для виклику workflow get_Image для генерації зображень.

**Підключення:** ai_tool → AI Agent

**Коли спрацьовує:** AI Agent викликає цей інструмент коли в запиті користувача є слова: "зображення", "ілюстрація", "картинка", "фото", або коли AI визначає що потрібна візуалізація для статті.

**Вхідні дані від AI Agent:**
```json
{
  "prompt": "Advanced AI neural network visualization with glowing nodes and connections, futuristic technology concept, 2K quality, horizontal"
}
```

**Процес обробки:**
1. Надсилає HTTP POST запит до MCP endpoint
2. URL: `https://vlad2025.app.n8n.cloud/mcp/d32fb0e6-8cb8-4de4-9f8a-342586f34aae`
3. Payload:
   ```json
   {
     "tool": "get_Image",
     "parameters": {
       "prompt": "Advanced AI neural network visualization..."
     }
   }
   ```
4. Чекає відповіді від workflow get_Image (5-15 секунд)

**Вихідні дані (повертаються AI Agent):**
```json
{
  "url": "https://oaidalleapiprodscus.blob.core.windows.net/private/org-XXX/user-YYY/img-abc123.png?st=2024-10-29T10%3A00%3A00Z&se=2024-10-29T12%3A00%3A00Z&sp=r&sv=2021-08-06&sr=b&rscd=inline&sig=...",
  "revised_prompt": "A detailed visualization of an advanced artificial intelligence neural network featuring luminous interconnected nodes with data flowing through glowing pathways, set against a dark futuristic background with holographic elements, rendered in stunning 2K quality with horizontal orientation"
}
```

**Налаштування параметрів:**
```
Endpoint URL: https://[YOUR_INSTANCE]/mcp/d32fb0e6-8cb8-4de4-9f8a-342586f34aae
Description: "Використовуй цей інструмент коли необхідно згенерувати зображення. get_Image"
```

**ВАЖЛИВО:** URL endpoint повинен містити правильний webhook ID з workflow get_Image.

---

#### Нода 7: Get row(s) in sheet

**Тип:** `n8n-nodes-base.googleSheets`

**Що робить:** Зчитує URLs веб-сайтів для скрапінгу з таблиці cc_input.

**Коли спрацьовує:** При ручному запуску цієї гілки workflow (не через чат).

**Вхідні дані:** Немає (це trigger для гілки скрапінгу)

**Процес обробки:**
1. Підключається до Google Sheets
2. Document ID: `18elhWrPQ_v9XgutP4nU23zNrTrOvhRNhgAlgFwkrwiU`
3. Читає всі рядки з аркуша "Лист1"
4. Очікує колонку з назвою `Website`

**Вихідні дані:**
```json
[
  {
    "Website": "https://www.forbes.com/sites/forbestechcouncil/"
  },
  {
    "Website": "https://techcrunch.com/category/artificial-intelligence/"
  }
]
```

**Налаштування credentials:** Google Sheets account (той самий що для get_articles)

**Підготовка таблиці cc_input:**
1. Створіть Google таблицю
2. Перший рядок: заголовок `Website`
3. Наступні рядки: URLs для скрапінгу
   ```
   | Website                                           |
   |---------------------------------------------------|
   | https://www.forbes.com/sites/forbestechcouncil/   |
   | https://techcrunch.com/category/ai/               |
   ```
4. Скопіюйте ID таблиці з URL
5. Вставте в параметр Document ID ноди

---

#### Нода 8: Run an Actor

**Тип:** `@apify/n8n-nodes-apify.apify`

**Що робить:** Запускає Apify актор "Website Content Crawler" для скрапінгу сайту.

**Вхідні дані:**
```json
{
  "Website": "https://www.forbes.com/sites/forbestechcouncil/"
}
```

**Процес обробки:**

1. **Формує конфігурацію актора:**
   ```json
   {
     "aggressivePrune": false,
     "blockMedia": true,
     "clickElementsCssSelector": "[aria-expanded=\"false\"]",
     "crawlerType": "playwright:adaptive",
     "expandIframes": true,
     "removeElementsCssSelector": "nav, footer, script, style, noscript, svg, img[src^='data:']",
     "saveMarkdown": true,
     "saveHtml": false,
     "startUrls": [
       {
         "url": "https://www.forbes.com/sites/forbestechcouncil/",
         "method": "GET"
       }
     ],
     "proxyConfiguration": {
       "useApifyProxy": true
     }
   }
   ```

2. **Запускає актор на Apify:**
   - Actor ID: `aYG0l9s7dbB7j3gbS`
   - Memory: 4096 MB
   - Wait for finish: false (асинхронно)

3. **Актор виконує:**
   - Завантажує сторінку через Playwright (headless browser)
   - Видаляє nav, footer, scripts
   - Конвертує HTML → Markdown
   - Зберігає в Dataset

**Вихідні дані:**
```json
{
  "id": "run123abc",
  "actId": "aYG0l9s7dbB7j3gbS",
  "status": "RUNNING",
  "startedAt": "2024-10-29T10:00:00.000Z",
  "defaultDatasetId": "CauuiPzhZfhEKj4FJ"
}
```

**Ключове поле для наступної ноди:** `defaultDatasetId`

**Налаштування credentials:**
```
1. n8n → Credentials → Apify OAuth2 API
2. Назва: Apify account
3. Access Token: [з https://console.apify.com/account/integrations]
```

---

#### Нода 9: Get dataset items

**Тип:** `@apify/n8n-nodes-apify.apify`

**Що робить:** Витягує результати скрапінгу з Apify датасету.

**Вхідні дані:**
```json
{
  "defaultDatasetId": "CauuiPzhZfhEKj4FJ"
}
```

**Процес обробки:**
1. Використовує `={{ $json.defaultDatasetId }}` для отримання ID
2. Надсилає запит до Apify API: `GET /v2/datasets/{datasetId}/items`
3. Параметри:
   - Limit: 500 (максимум елементів)
   - Format: JSON

4. Чекає поки актор завершить роботу (якщо ще працює)

**Вихідні дані (масив об'єктів):**
```json
[
  {
    "url": "https://www.forbes.com/sites/forbestechcouncil/2024/10/25/ai-trends/",
    "crawl": {
      "loadedUrl": "https://www.forbes.com/sites/forbestechcouncil/2024/10/25/ai-trends/",
      "loadedTime": "2024-10-29T10:05:32.145Z",
      "referrerUrl": "",
      "depth": 0,
      "httpStatusCode": 200
    },
    "metadata": {
      "title": "15 AI Trends Shaping The Future Of Technology",
      "description": "Experts share insights on emerging AI trends...",
      "author": "Forbes Tech Council",
      "languageCode": "en"
    },
    "markdown": "# 15 AI Trends Shaping The Future Of Technology\n\n*Oct 25, 2024*\n\nArtificial intelligence continues to evolve at a rapid pace. From generative AI to autonomous systems, these trends are reshaping industries...\n\n## 1. Generative AI Expansion\n\nGenerative AI tools like ChatGPT and DALL-E are becoming more sophisticated...\n\n[Повний текст ~10,000 символів]",
    "text": "15 AI Trends Shaping The Future Of Technology\n\nOct 25, 2024\n\nArtificial intelligence continues to evolve at a rapid pace..."
  },
  {
    "url": "https://www.forbes.com/sites/forbestechcouncil/2024/10/24/machine-learning/",
    "crawl": {...},
    "text": "..."
  }
]
```

**Що передається далі:**
- Кожен елемент масиву окремо обробляється наступною нодою
- Ключові поля: `crawl.loadedTime`, `crawl.loadedUrl`, `text`

---

#### Нода 10: Append row in sheet

**Тип:** `n8n-nodes-base.googleSheets`

**Що робить:** Додає результати скрапінгу в таблицю cc_output.

**Вхідні дані (для кожного елемента з масиву):**
```json
{
  "crawl": {
    "loadedUrl": "https://www.forbes.com/sites/forbestechcouncil/2024/10/25/ai-trends/",
    "loadedTime": "2024-10-29T10:05:32.145Z"
  },
  "text": "15 AI Trends Shaping The Future Of Technology\n\nOct 25, 2024\n\nArtificial intelligence continues..."
}
```

**Процес обробки:**

1. **Mapping колонок:**
   ```javascript
   loadedTime: ={{ $json.crawl.loadedTime }}
   // Витягує: "2024-10-29T10:05:32.145Z"

   loadedUrl: ={{ $json.crawl.loadedUrl }}
   // Витягує: "https://www.forbes.com/..."

   text: ={{ $json.text }}
   // Витягує: "15 AI Trends Shaping..."
   ```

2. **Додає рядок в Google Sheets:**
   - Document ID: `1tlNjUavcyCaNoehcOOdZUqt4ZHjcNjvdF-IYm_VJ0Xk`
   - Sheet: Лист1
   - Operation: Append (додати в кінець)

**Вихідні дані:**
```json
{
  "spreadsheetId": "1tlNjUavcyCaNoehcOOdZUqt4ZHjcNjvdF-IYm_VJ0Xk",
  "updatedRange": "Лист1!A15:C15",
  "updatedRows": 1
}
```

**Результат у таблиці cc_output:**
```
| loadedTime              | loadedUrl                                    | text                              |
|-------------------------|----------------------------------------------|-----------------------------------|
| 2024-10-29T10:05:32.145Z| https://www.forbes.com/sites/.../ai-trends/ | 15 AI Trends Shaping The Future...|
```

**Підготовка таблиці cc_output:**
1. Створіть Google таблицю
2. Перший рядок: заголовки `loadedTime`, `loadedUrl`, `text`
3. Скопіюйте ID таблиці
4. Вставте в параметр Document ID ноди

---

## Workflow 2: get_Image

**Файл:** `get_Image-2.json`

### Загальна схема

```
MCP Server Trigger (для викликів через MCP)
    ↑
    │ (підключені інструменти)
    ├── get_Image (Tool Workflow)
    └── get_podcast (Tool Workflow)

When Executed by Another Workflow (для прямих викликів)
    ↓
Generate an image (OpenAI DALL-E)
```

---

### Покрокова інструкція по нодах

---

#### Нода 1: MCP Server Trigger

**Тип:** `@n8n/n8n-nodes-langchain.mcpTrigger`

**Що робить:** Створює MCP endpoint для викликів з інших workflow.

**Вхідні дані (HTTP POST від get_Image2):**
```json
{
  "tool": "get_Image",
  "parameters": {
    "prompt": "Advanced AI neural network visualization..."
  }
}
```

**Процес обробки:**
1. Приймає HTTP POST запит на URL: `/mcp/d32fb0e6-8cb8-4de4-9f8a-342586f34aae`
2. Розпізнає який інструмент викликається: `get_Image`
3. Активує відповідну Tool Workflow ноду
4. Передає параметри в неї

**Вихідні дані:** Активує tool node `get_Image`

**Налаштування:**
- Path: `d32fb0e6-8cb8-4de4-9f8a-342586f34aae`
- On Error: continueRegularOutput

**ВАЖЛИВО:** Цей UUID використовується в URL endpoint. НЕ змінюйте його якщо він вже використовується в інших workflows!

---

#### Нода 2: get_Image (Tool Workflow)

**Тип:** `@n8n/n8n-nodes-langchain.toolWorkflow`

**Що робить:** Інструмент для MCP, який викликає сам цей workflow для генерації зображення.

**Підключення:** ai_tool → MCP Server Trigger

**Вхідні дані (від MCP Server Trigger):**
```json
{
  "prompt": "Advanced AI neural network visualization..."
}
```

**Процес обробки - УНІКАЛЬНА ОСОБЛИВІСТЬ:**

1. **$fromAI функція (автоматична оптимізація промптів):**
   ```javascript
   ={{ $fromAI(
     'prompt',
     'Надай тільки промпт для генерації зображення анг мовою',
     'string'
   ) }}
   ```

2. **Що робить $fromAI:**
   - Аналізує контекст з попередніх повідомлень AI Agent
   - Генерує оптимізований промпт англійською
   - Додає технічні деталі: якість, орієнтація, стиль

   **Приклад трансформації:**
   ```
   Вхід: "створи картинку космосу"

   $fromAI обробляє →

   Вихід: "Stunning view of outer space with Earth in the background,
   NASA space station, satellites orbiting, stars and cosmic nebula,
   photorealistic, 2K quality, horizontal orientation"
   ```

3. **Передає оптимізований промпт далі:**
   Активує "When Executed by Another Workflow" trigger

**Вихідні дані:** Передає в workflow execution

**Налаштування:**
```
Description: "Використовуй цей інструмент коли необхідно згенерувати зображення. get_Image"
Workflow ID: v77Kcz5J6kwyROFm (посилання на сам себе)
Workflow Inputs:
  - prompt: ={{ $fromAI(...) }}
```

---

#### Нода 3: When Executed by Another Workflow

**Тип:** `n8n-nodes-base.executeWorkflowTrigger`

**Що робить:** Приймає пряме виконання workflow з іншого workflow (без MCP).

**Вхідні дані:**
```json
{
  "prompt": "Advanced AI neural network visualization with glowing nodes and connections, futuristic technology concept, 2K quality, horizontal"
}
```

**Процес обробки:**
- Просто передає параметр `prompt` далі в ноду Generate an image
- Доступний через `={{ $json.prompt }}`

**Вихідні дані:**
```json
{
  "prompt": "Advanced AI neural network visualization..."
}
```

**Коли використовується:**
- Пряме виконання через Execute Workflow node
- Тестування workflow
- Альтернатива MCP виклику

---

#### Нода 4: Generate an image (OpenAI DALL-E)

**Тип:** `@n8n/n8n-nodes-langchain.openAi`

**Що робить:** Генерує зображення через OpenAI DALL-E 3 API.

**Вхідні дані:**
```json
{
  "prompt": "Advanced AI neural network visualization with glowing nodes and connections, futuristic technology concept, 2K quality, horizontal"
}
```

**Процес обробки:**

1. **Витягує промпт:**
   ```javascript
   ={{ $json.prompt }}
   // Результат: "Advanced AI neural network visualization..."
   ```

2. **Формує API запит до OpenAI:**
   ```http
   POST https://api.openai.com/v1/images/generations
   Content-Type: application/json
   Authorization: Bearer sk-proj-XXX...

   {
     "model": "dall-e-3",
     "prompt": "Advanced AI neural network visualization with glowing nodes and connections, futuristic technology concept, 2K quality, horizontal",
     "size": "1024x1024",
     "quality": "standard",
     "n": 1
   }
   ```

3. **OpenAI обробляє запит:**
   - Аналізує промпт
   - Генерує зображення (5-15 секунд)
   - Часто покращує промпт (revised_prompt)

4. **Отримує відповідь від OpenAI:**

**Вихідні дані:**
```json
{
  "created": 1698577200,
  "data": [
    {
      "url": "https://oaidalleapiprodscus.blob.core.windows.net/private/org-XXX/user-YYY/img-abc123.png?st=2024-10-29T10%3A00%3A00Z&se=2024-10-29T12%3A00%3A00Z&sp=r&sv=2021-08-06&sr=b&rscd=inline&sig=abc123def456...",
      "revised_prompt": "A detailed and intricate visualization showcasing an advanced artificial intelligence neural network, featuring luminous interconnected nodes with streams of data flowing through brilliantly glowing pathways, set against a sleek dark futuristic background with subtle holographic UI elements, masterfully rendered in stunning 2K quality with a professional horizontal composition"
    }
  ]
}
```

**Що повертається назад:**
```json
{
  "url": "https://oaidalleapiprodscus.blob.core.windows.net/.../img-abc123.png?...",
  "revised_prompt": "A detailed and intricate visualization showcasing...",
  "created": 1698577200
}
```

**ВАЖЛИВО:**
- URL дійсний лише 2 години!
- Після цього зображення стає недоступним
- Зберігайте зображення відразу

**Налаштування:**
```
Resource: image
Model: gpt-image-1 (DALL-E 3)
Prompt: ={{ $json.prompt }}
Options: {} (стандартні)
```

**Credentials:** OpenAi account (той самий що для Chat Model)

**Доступні розміри зображень:**
- `1024x1024` - квадрат (за замовчуванням)
- `1792x1024` - горизонтальний
- `1024x1792` - вертикальний

---

#### Нода 5: get_podcast (Tool Workflow)

**Тип:** `@n8n/n8n-nodes-langchain.toolWorkflow`

**Що робить:** Інструмент для MCP, який посилається на workflow get_podcast.

**Підключення:** ai_tool → MCP Server Trigger

**Призначення:** Дозволяє викликати get_podcast workflow через той самий MCP endpoint.

**Параметри:**
```
Description: "викликай цей інструмент коли треба створити подкаст. get_podcast"
Workflow ID: utiPpZz6aWbnKbyf (ID workflow get_podcast)
Workflow Inputs:
  - podcast_text: "надай весь текст на основі якого треба створити подкаст"
```

**Використання:** Детально описано в секції Workflow 3

---

## Workflow 3: get_podcast

**Файл:** `get_podcast.json`

### Загальна схема

```
When Executed by Another Workflow (єдиний тригер)
         ↓
Generate audio (OpenAI TTS)
```

Найпростіший workflow - лише 2 ноди!

---

### Покрокова інструкція по нодах

---

#### Нода 1: When Executed by Another Workflow

**Тип:** `n8n-nodes-base.executeWorkflowTrigger`

**Що робить:** Приймає виклик з іншого workflow для конвертації тексту в аудіо.

**Коли спрацьовує:**
- AI Agent у Website Scraper викликає інструмент get_podcast
- Execute Workflow node з іншого workflow

**Вхідні дані від батьківського workflow:**
```json
{
  "podcast_text": "Вітаю, шановні слухачі! Сьогодні ми поговоримо про штучний інтелект та його вплив на майбутнє людства. Технології AI розвиваються з неймовірною швидкістю. Від розумних помічників до автономних автомобілів - штучний інтелект присутній у нашому житті. Експерти прогнозують, що найближчі 10 років стануть переломними для розвитку AI технологій. Давайте розглянемо основні тренди..."
}
```

**Характеристики тексту:**
- Кількість символів: 337
- Очікувана тривалість аудіо: ~20-25 секунд
- Мова: Українська (автоматично розпізнається)

**Процес обробки:**
- Зберігає параметр `podcast_text` в `$json`
- Робить його доступним для наступної ноди

**Вихідні дані:**
```json
{
  "podcast_text": "Вітаю, шановні слухачі! Сьогодні ми поговоримо про штучний інтелект..."
}
```

**Налаштування:**
```
Workflow Inputs:
  - name: podcast_text
    type: string
    required: true
```

**ВАЖЛИВО:** Назва параметра `podcast_text` повинна співпадати у всіх місцях виклику!

---

#### Нода 2: Generate audio (OpenAI TTS)

**Тип:** `@n8n/n8n-nodes-langchain.openAi`

**Що робить:** Конвертує текст в аудіо через OpenAI Text-to-Speech API.

**Вхідні дані:**
```json
{
  "podcast_text": "Вітаю, шановні слухачі! Сьогодні ми поговоримо про штучний інтелект..."
}
```

**Процес обробки:**

1. **Витягує текст:**
   ```javascript
   ={{ $json.podcast_text }}
   // Результат: "Вітаю, шановні слухачі!..."
   ```

2. **Формує API запит до OpenAI:**
   ```http
   POST https://api.openai.com/v1/audio/speech
   Content-Type: application/json
   Authorization: Bearer sk-proj-XXX...

   {
     "model": "tts-1",
     "voice": "alloy",
     "input": "Вітаю, шановні слухачі! Сьогодні ми поговоримо про штучний інтелект та його вплив на майбутнє людства. Технології AI розвиваються з неймовірною швидкістю. Від розумних помічників до автономних автомобілів - штучний інтелект присутній у нашому житті. Експерти прогнозують, що найближчі 10 років стануть переломними для розвитку AI технологій. Давайте розглянемо основні тренди...",
     "response_format": "mp3",
     "speed": 1.0
   }
   ```

3. **OpenAI обробляє запит:**
   - Розпізнає мову: Українська
   - Аналізує текст і розставляє наголоси
   - Генерує фонеми
   - Синтезує голос (модель: alloy)
   - Кодує в MP3 (24kHz, 128kbps, mono)
   - Час обробки: 3-8 секунд

4. **Отримує аудіофайл:**

**Вихідні дані (binary):**
```json
{
  "binary": {
    "data": {
      "data": "SUQzBAAAAAAAI1RTU0UAAAAPAAADTGF2ZjU4Ljc2LjEwMAAAAAAAAAAAAAAA//tQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAWGluZwAAAA8AAAACAAADhAC7u7u7u7u7u7u7u7u7u7u7u7u7u7u7u7u7u7u7u7u7u7u7u7u7u7u7u7u7u7v/////////////////////////////////...",
      "mimeType": "audio/mpeg",
      "fileSize": 52341,
      "fileName": "audio.mp3",
      "fileExtension": "mp3"
    }
  }
}
```

**Метадані аудіофайлу:**
- **Формат:** MP3 (MPEG Audio Layer 3)
- **Розмір:** 52,341 bytes (51.1 KB)
- **Тривалість:** ~23 секунди
- **Бітрейт:** 128 kbps
- **Sample rate:** 24000 Hz
- **Каналів:** 1 (Mono)
- **Кодек:** LAME 3.100

**Що повертається в батьківський workflow:**
```json
{
  "binary": {
    "data": {
      "mimeType": "audio/mpeg",
      "fileSize": 52341,
      "fileName": "audio.mp3"
    }
  }
}
```

**Налаштування:**
```
Resource: audio
Input: ={{ $json.podcast_text }}
Options: {} (стандартні)

Стандартні параметри (не змінюються):
- Model: tts-1
- Voice: alloy (нейтральний голос)
- Speed: 1.0 (нормальна швидкість)
- Format: mp3
```

**Доступні голоси:**
- **alloy** - нейтральний (за замовчуванням) ✅
- **echo** - чоловічий, чіткий
- **fable** - британський акцент
- **onyx** - глибокий чоловічий
- **nova** - жіночий, дружній
- **shimmer** - енергійний жіночий

**Credentials:** OpenAi account (той самий що всюди)

**Обмеження:**
- Максимум: 4096 символів на запит
- Якщо більше - потрібно розділити на частини

---

## Умови спрацювання

### Коли спрацьовує get_Image?

AI Agent викликає інструмент **get_Image2** (який активує workflow get_Image) в таких випадках:

#### 1. Явний запит користувача:
```
✅ "Створи зображення космічного корабля"
✅ "Згенеруй ілюстрацію для статті"
✅ "Додай картинку про AI"
✅ "Потрібне фото нейронної мережі"
```

#### 2. Запит на статтю з візуалізацією:
```
✅ "Напиши статтю про квантові комп'ютери з ілюстрацією"
✅ "Створи пост з картинкою"
✅ "Зроби допис для блогу з зображенням"
```

#### 3. Коли System Prompt вказує:
У System Prompt AI Agent є інструкція:
```
"4. Напиши промпт англійською мовою для генерації зображення...
5.1 Використай інструмент get_image2 для генерації зображення..."
```

Тобто **для кожної статті AI автоматично генерує зображення**.

#### 4. НЕ спрацьовує коли:
```
❌ "Привіт" (немає потреби в зображенні)
❌ "Що таке AI?" (просто питання)
❌ "Створи подкаст" (без зображення)
```

---

### Коли спрацьовує get_podcast?

AI Agent викликає інструмент **get_podcast** (Tool Workflow) в таких випадках:

#### 1. Явний запит користувача:
```
✅ "Створи подкаст про блокчейн"
✅ "Згенеруй аудіо-версію статті"
✅ "Озвуч цей текст"
✅ "Зроби аудіо для блогу"
```

#### 2. Запит на статтю з аудіо:
```
✅ "Напиши статтю про космос з подкастом"
✅ "Створи пост з аудіо-версією"
✅ "Зроби допис та озвуч його"
```

#### 3. Коли System Prompt вказує:
У System Prompt AI Agent є інструкція:
```
"6. Перепиши допис у форматі дружнього монологу...
7. Використай інструмент get_podcasts для генерації подкасту..."
```

Тобто **для кожної статті AI автоматично генерує подкаст**.

#### 4. НЕ спрацьовує коли:
```
❌ "Привіт" (немає тексту для озвучення)
❌ "Що таке AI?" (просто питання)
❌ "Створи зображення" (без аудіо)
```

---

### Типовий сценарій (всі інструменти):

**Запит користувача:**
```
"Створи статтю про квантові комп'ютери"
```

**Послідовність спрацювань:**

1. **AI Agent аналізує запит** → Визначає: потрібна стаття

2. **Виклик get_articles** → Шукає інформацію в Google Sheets
   ```json
   {
     "tool": "get_articles",
     "parameters": {"lookupValue": "квантові комп'ютери"}
   }
   ```

3. **AI генерує статтю** → Використовує GPT-5 (OpenAI Chat Model)

4. **AI створює промпт для зображення** → Англійською мовою
   ```
   "Quantum computer with qubits visualization, futuristic lab..."
   ```

5. **Виклик get_Image2** → Генерує ілюстрацію
   ```json
   {
     "tool": "get_Image2",
     "parameters": {"prompt": "Quantum computer with qubits..."}
   }
   ```
   **Результат:** URL зображення

6. **AI перефразовує статтю** → У формат дружнього монологу

7. **Виклик get_podcast** → Генерує аудіо
   ```json
   {
     "tool": "get_podcast",
     "parameters": {"podcast_text": "Вітаю! Сьогодні про квантові..."}
   }
   ```
   **Результат:** MP3 файл

8. **AI формує фінальну відповідь** → Повертає користувачу:
   - Текст статті
   - Зображення
   - Аудіофайл

---

### Як змінити умови спрацювання?

**Щоб вимкнути автоматичну генерацію зображень:**

1. Відкрийте **Website Scraper** → AI Agent
2. Відредагуйте System Prompt
3. Видаліть пункти 5 та 5.1:
   ```
   ❌ 5. Напиши промпт англійською мовою для генерації зображення...
   ❌ 5.1 Використай інструмент get_image2...
   ```

**Щоб вимкнути автоматичну генерацію подкастів:**

1. Відкрийте **Website Scraper** → AI Agent
2. Відредагуйте System Prompt
3. Видаліть пункти 6 та 7:
   ```
   ❌ 6. Перепиши допис у форматі дружнього монологу...
   ❌ 7. Використай інструмент get_podcasts...
   ```

**Щоб використовувати лише за явним запитом:**

Залиште лише пункт 1 у System Prompt:
```
1. Визнач тему, по якій необхідно написати допис у блог; Користувач її надасть.
```

Тоді AI викликатиме інструменти лише коли користувач явно просить.

---

## Вартість використання

### OpenAI API

| Сервіс | Модель | Ціна | Розрахунок |
|--------|--------|------|-----------|
| **Chat** | gpt-5 | ~$0.10/1K токенів input | Стаття 800 слів ≈ 1000 токенів output ≈ $0.15 |
| **Зображення** | DALL-E 3 standard | $0.040/зображення | 1024x1024, standard quality |
| **Зображення** | DALL-E 3 HD | $0.080/зображення | 1024x1024, HD quality |
| **Аудіо** | TTS-1 | $0.015/1K символів | 5 хв подкаст (~11,000 символів) ≈ $0.165 |
| **Аудіо** | TTS-1-HD | $0.030/1K символів | Вища якість, подвійна ціна |

### Apify

| Сервіс | Ціна | Примітка |
|--------|------|----------|
| **Website Content Crawler** | ~$0.25/1000 сторінок | Залежить від складності сайту |
| **Compute Units** | Входять у план | Free tier: $5 кредитів щомісяця |
| **Proxy** | Включено | UseApifyProxy: true |

### Google Sheets API

- **Безкоштовно** - читання/запис в межах квот (достатньо для більшості)

### Приклад повної вартості

**Типовий запит:** "Створи статтю про AI з зображенням та подкастом"

```
1. Скрапінг 1 сайту (Apify):                    $0.01
2. Пошук статей (Google Sheets API):            $0.00 (безкоштовно)
3. AI генерація статті 800 слів (GPT-5):        $0.15
4. Генерація зображення (DALL-E 3 standard):    $0.04
5. Генерація подкасту 5 хв (TTS-1, 11K chars):  $0.165
──────────────────────────────────────────────────────
ЗАГАЛОМ:                                         $0.365
```

**При 100 статтях на місяць:**
```
100 × $0.365 = $36.50/місяць
```

**Оптимізація витрат:**
- Використовуйте кешовані дані з Google Sheets (не скрапити повторно)
- Для чернеток: gpt-4o-mini замість gpt-5 (дешевше в 10 разів)
- Для тестів: tts-1 замість tts-1-hd
- Генеруйте зображення тільки для фінальних версій

---

## Troubleshooting

### Помилка: "Invalid API key" (OpenAI)

**Причина:** API ключ неправильний або видалений.

**Рішення:**
```bash
1. Перейдіть: https://platform.openai.com/api-keys
2. Створіть новий ключ: + Create new secret key
3. Скопіюйте ключ
4. n8n → Credentials → OpenAi account → Edit
5. Вставте новий ключ → Save
```

---

### Помилка: "Insufficient quota" (OpenAI)

**Причина:** Закінчилися кошти на рахунку OpenAI.

**Рішення:**
```bash
1. Перевірте баланс: https://platform.openai.com/account/billing
2. Поповніть рахунок: Add payment method
3. Мінімум: $5
```

---

### Помилка: "Document not found" (Google Sheets)

**Причина:** Неправильний ID таблиці або немає доступу.

**Рішення:**
```bash
1. Відкрийте таблицю в браузері
2. Скопіюйте ID з URL:
   https://docs.google.com/spreadsheets/d/[ЦЕЙ_ID_КОПІЮВАТИ]/edit
3. Вставте в параметр Document ID ноди
4. Переконайтеся що Google акаунт має доступ до таблиці
```

---

### Помилка: "Actor not found" (Apify)

**Причина:** Неправильний Actor ID або проблеми з credentials.

**Рішення:**
```bash
1. Перевірте Apify credentials: n8n → Credentials → Apify account
2. Reconnect account
3. Або створіть новий Access Token:
   https://console.apify.com/account/integrations
```

---

### Помилка: "Dataset is empty" (Apify)

**Причина:** Актор ще не завершив роботу або сайт заблокував скрапінг.

**Рішення:**
```bash
1. Відкрийте Apify Console: https://console.apify.com/
2. Actors → Runs → Перегляньте останній запуск
3. Якщо статус RUNNING - зачекайте
4. Якщо FAILED - перегляньте логи актора
5. Спробуйте інший URL або встановіть waitForFinish: true
```

---

### Помилка: "MCP endpoint unreachable"

**Причина:** Workflow get_Image не активний або неправильний URL.

**Рішення:**
```bash
1. Відкрийте workflow get_Image
2. Переключіть Active → ON
3. Перевірте MCP Server Trigger → webhookId
4. Оновіть URL в get_Image2:
   https://[YOUR_INSTANCE]/mcp/d32fb0e6-8cb8-4de4-9f8a-342586f34aae
```

---

### Помилка: "Input text too long" (Podcast)

**Причина:** Текст більше 4096 символів (ліміт OpenAI TTS).

**Рішення:**
```bash
Варіант 1: Скоротіть текст до 4000 символів

Варіант 2: Розділіть на частини
1. Додайте ноду Code перед get_podcast
2. Код:
   const text = $json.podcast_text;
   if (text.length > 4000) {
     return { podcast_text: text.substring(0, 4000) };
   }
   return { podcast_text: text };
```

---

### Помилка: "Memory context too long" (AI Agent)

**Причина:** Забагато повідомлень в історії чату.

**Рішення:**
```bash
1. Почніть нову сесію чату (натисніть "New chat")
2. Або налаштуйте Simple Memory:
   - Відкрийте ноду Simple Memory
   - Context Window Size: 5-10 повідомлень
```

---

### Помилка: "Workflow execution timeout"

**Причина:** Операція виконується занадто довго (>2 хвилин за замовчуванням).

**Рішення:**
```bash
1. Відкрийте Settings workflow
2. Execution Timeout → 600 секунд (10 хвилин)
3. Save
```

---

## Найкращі практики

### 1. Безпека

- ✅ НЕ діліться API ключами
- ✅ Регулярно оновлюйте credentials (кожні 3-6 місяців)
- ✅ Використовуйте окремі API ключі для dev/prod
- ✅ Обмежте доступ до workflow (Team settings)

### 2. Оптимізація витрат

- ✅ Кешуйте зіскраплені дані в Google Sheets
- ✅ Не скрапте один сайт багато разів
- ✅ Використовуйте gpt-4o-mini для чернеток
- ✅ Генеруйте HD зображення тільки для фінальних версій

### 3. Зберігання даних

- ✅ **КРИТИЧНО:** Зберігайте згенеровані зображення відразу (URL дійсний 2 години!)
- ✅ Додайте автоматичне збереження в Google Drive/Dropbox
- ✅ Зберігайте аудіофайли локально або в хмарі
- ✅ Робіть backup Google Sheets щомісяця

### 4. Моніторинг

- ✅ Перевіряйте Executions регулярно
- ✅ Налаштуйте Error Workflow для критичних помилок
- ✅ Додайте логування в Google Sheets
- ✅ Моніторте витрати OpenAI щотижня

---

## Корисні посилання

- **n8n Documentation:** https://docs.n8n.io/
- **OpenAI API Docs:** https://platform.openai.com/docs
- **OpenAI Status:** https://status.openai.com/
- **Apify Docs:** https://docs.apify.com/
- **Google Sheets API:** https://developers.google.com/sheets/api
- **n8n Community:** https://community.n8n.io/

---

## License

Free to use and modify for personal and commercial projects.

Note: API usage subject to provider terms and pricing.

---

## 👨‍💻 Contact

**Розробник:** Сергій Щербаков
**Email:** sergiyscherbakov@ukr.net
**Telegram:** [@s_help_2010](https://t.me/s_help_2010)

### ☕ Support Development

Якщо цей проєкт допоміг вам заощадити час та автоматизувати створення контенту - підтримайте розробку!

**USDT (BINANCE SMART CHAIN):**
```
0xDFD0A23d2FEd7c1ab8A0F9A4a1F8386832B6f95A
```

Дякую за підтримку! 🙏

---

**Version:** 1.0.0
**Last Updated:** October 29, 2024
