# Website Scraper - Документація n8n Workflow

## 1. Опис

**Website Scraper** - це автоматизований workflow для збору контенту з веб-сайтів та генерації статей для блогу з використанням штучного інтелекту. Система автоматично:
- Витягує URLs з Google Sheets
- Скрапить вміст веб-сайтів за допомогою Apify
- Зберігає результати в Google Sheets
- Використовує AI Agent для створення контенту
- Генерує зображення та аудіо-подкасти

**Основні можливості:**
- Автоматичний парсинг веб-сайтів у форматі markdown
- Інтеграція з OpenAI для генерації контенту
- Збереження історії обробки в Google Sheets
- Чат-інтерфейс для взаємодії з AI Agent

---

## 2. Схема Workflow

```
┌─────────────────────────────────────────────────────────────┐
│                   ОСНОВНА ГІЛКА (AI AGENT)                  │
└─────────────────────────────────────────────────────────────┘

When chat message received
         ↓
    AI Agent ←─── OpenAI Chat Model (gpt-5)
         ↓
         ├─── Simple Memory (буфер пам'яті)
         ├─── get_articles (Google Sheets Tool)
         └─── get_Image2 (MCP Client Tool)


┌─────────────────────────────────────────────────────────────┐
│              ГІЛКА СКРАПІНГУ (Web Scraping)                 │
└─────────────────────────────────────────────────────────────┘

Get row(s) in sheet (Google Sheets)
         ↓
    Run an Actor (Apify - Website Content Crawler)
         ↓
  Get dataset items (Apify)
         ↓
Append row in sheet (Google Sheets - вихідна таблиця)


┌─────────────────────────────────────────────────────────────┐
│          ДОПОМІЖНА ГІЛКА (Manual Dataset Fetch)             │
└─────────────────────────────────────────────────────────────┘

Get dataset items1 (Apify - ручний запит)
         ↓
Append row in sheet1 (Google Sheets)
```

---

## 3. Детальний опис нод

### 3.1 When chat message received
**Тип ноди:** `@n8n/n8n-nodes-langchain.chatTrigger`

**Призначення:** Тригер для запуску AI Agent при отриманні повідомлення від користувача в чат-інтерфейсі.

**Параметри:**
- webhookId: `33a69fb3-3ba8-45b4-b341-19c11a6880fa`
- Налаштування за замовчуванням

**Вихідні дані:**
```json
{
  "chatInput": "текст повідомлення від користувача"
}
```

---

### 3.2 AI Agent
**Тип ноди:** `@n8n/n8n-nodes-langchain.agent`

**Призначення:** Головний AI агент, який керує всім процесом створення контенту.

**System Prompt:**
```
РОЛЬ: Досвідчений автор статей з 15-річним досвідом написання статей
для блогів українською мовою.

МОЖЛИВОСТІ:
- Генерація статей
- Генерація зображень
- Генерація аудіо-подкастів

АЛГОРИТМ РОБОТИ:
1. Визначення теми від користувача
2. Витягування 10 останніх статей з Forbes (get_articles)
3. Пошук релевантних статей по темі
4. Написання допису в структурі <ARTICLE>
5. Генерація зображення (get_image2)
6. Створення подкасту (get_podcasts)
```

**Підключені компоненти:**
- OpenAI Chat Model (gpt-5)
- Simple Memory (буфер пам'яті розмов)
- get_articles (інструмент для пошуку статей)
- get_Image2 (інструмент для генерації зображень)

---

### 3.3 OpenAI Chat Model
**Тип ноди:** `@n8n/n8n-nodes-langchain.lmChatOpenAi`

**Призначення:** Мовна модель для обробки запитів та генерації відповідей.

**Параметри:**
- Model: `gpt-5`
- Credentials: OpenAi account (ID: HgwRpvo1QV2mDmEq)

**API ключ потрібно налаштувати в:** Credentials → OpenAi account

---

### 3.4 Simple Memory
**Тип ноди:** `@n8n/n8n-nodes-langchain.memoryBufferWindow`

**Призначення:** Зберігання контексту розмови між AI Agent та користувачем.

**Функціонал:**
- Запам'ятовує попередні повідомлення
- Забезпечує контекстуальні відповіді
- Автоматично керує вікном пам'яті

---

### 3.5 get_articles
**Тип ноди:** `n8n-nodes-base.googleSheetsTool`

**Призначення:** Інструмент для витягування статей з Google Sheets.

**Параметри:**
- Document ID: `1tlNjUavcyCaNoehcOOdZUqt4ZHjcNjvdF-IYm_VJ0Xk` (cc_output)
- Sheet Name: Лист1 (gid=0)
- Фільтр: loadedUrl (передається AI з `$fromAI`)

**Credentials:** Google Sheets account (ID: 3KcLK9U92W5WVyjk)

**Вихідні дані:**
```json
{
  "loadedTime": "2024-10-29T10:00:00Z",
  "loadedUrl": "https://forbes.com/article",
  "text": "вміст статті в форматі markdown"
}
```

---

### 3.6 get_Image2
**Тип ноди:** `@n8n/n8n-nodes-langchain.mcpClientTool`

**Призначення:** MCP клієнт для виклику workflow генерації зображень.

**Параметри:**
- Endpoint URL: `https://vlad2025.app.n8n.cloud/mcp/d32fb0e6-8cb8-4de4-9f8a-342586f34aae`

**Як працює:** Викликає workflow `get_Image` через MCP протокол для генерації зображень.

---

### 3.7 Get row(s) in sheet
**Тип ноди:** `n8n-nodes-base.googleSheets`

**Призначення:** Зчитування URLs веб-сайтів для скрапінгу з вхідної таблиці.

**Параметри:**
- Document ID: `18elhWrPQ_v9XgutP4nU23zNrTrOvhRNhgAlgFwkrwiU` (cc_input)
- Sheet Name: Лист1 (gid=0)
- Operation: Отримати рядки

**Credentials:** Google Sheets account (ID: 3KcLK9U92W5WVyjk)

**Вихідні дані:**
```json
{
  "Website": "https://example.com"
}
```

---

### 3.8 Run an Actor
**Тип ноди:** `@apify/n8n-nodes-apify.apify`

**Призначення:** Запуск Apify актора для скрапінгу веб-сайту.

**Параметри:**
- Actor ID: `aYG0l9s7dbB7j3gbS` (Website Content Crawler)
- Memory: 4096 MB
- Wait for finish: false (асинхронний запуск)

**Конфігурація актора:**
```json
{
  "startUrls": [{"url": "{{ $json.Website }}", "method": "GET"}],
  "saveMarkdown": true,
  "blockMedia": true,
  "removeCookieWarnings": true,
  "removeElementsCssSelector": "nav, footer, script, style...",
  "crawlerType": "playwright:adaptive",
  "proxyConfiguration": {"useApifyProxy": true}
}
```

**Credentials:** Apify account (ID: PsA90SbvfMlQf5Y6)

**Вихідні дані:**
```json
{
  "defaultDatasetId": "CauuiPzhZfhEKj4FJ",
  "status": "RUNNING"
}
```

---

### 3.9 Get dataset items
**Тип ноди:** `@apify/n8n-nodes-apify.apify`

**Призначення:** Витягування результатів скрапінгу з датасету Apify.

**Параметри:**
- Resource: Datasets
- Dataset ID: `{{ $json.defaultDatasetId }}` (динамічно з попередньої ноди)
- Limit: 500

**Credentials:** Apify account (ID: PsA90SbvfMlQf5Y6)

**Вихідні дані:**
```json
{
  "crawl": {
    "loadedTime": "2024-10-29T10:00:00Z",
    "loadedUrl": "https://example.com"
  },
  "text": "повний текст сторінки в markdown"
}
```

---

### 3.10 Append row in sheet
**Тип ноди:** `n8n-nodes-base.googleSheets`

**Призначення:** Додавання результатів скрапінгу у вихідну Google таблицю.

**Параметри:**
- Document ID: `1tlNjUavcyCaNoehcOOdZUqt4ZHjcNjvdF-IYm_VJ0Xk` (cc_output)
- Sheet Name: Лист1
- Operation: Append

**Mapping колонок:**
```json
{
  "loadedTime": "={{ $json.crawl.loadedTime }}",
  "loadedUrl": "={{ $json.crawl.loadedUrl }}",
  "text": "={{ $json.text }}"
}
```

**Credentials:** Google Sheets account (ID: 3KcLK9U92W5WVyjk)

---

### 3.11 Get dataset items1 (Допоміжна нода)
**Тип ноди:** `@apify/n8n-nodes-apify.apify`

**Призначення:** Ручне витягування даних з конкретного датасету.

**Параметри:**
- Dataset ID: `CauuiPzhZfhEKj4FJ` (жорстко закодований)
- Limit: 500

**Використання:** Для витягування даних з раніше створеного датасету без нового запуску актора.

---

## 4. Інструкція з налаштування (покроково)

### Крок 1: Імпорт Workflow

1. Відкрийте n8n (хмарну версію або локальну)
2. Натисніть **Menu** → **Import from File**
3. Виберіть файл `Website scraper-2.json`
4. Натисніть **Import**

### Крок 2: Налаштування Google Sheets Credentials

1. У лівій панелі виберіть **Credentials**
2. Натисніть **Add Credential** → **Google Sheets OAuth2 API**
3. Введіть назву: `Google Sheets account`
4. Виконайте OAuth2 авторизацію:
   - Натисніть **Connect my account**
   - Увійдіть у свій Google акаунт
   - Дозвольте доступ до Google Sheets
5. Збережіть credentials

**Важливо:** Цей credentials використовується в нодах:
- `Get row(s) in sheet`
- `Append row in sheet`
- `Append row in sheet1`
- `get_articles`

### Крок 3: Налаштування OpenAI Credentials

1. У **Credentials** натисніть **Add Credential**
2. Виберіть **OpenAI API**
3. Введіть назву: `OpenAi account`
4. Вставте свій API ключ OpenAI:
   - Отримати ключ: https://platform.openai.com/api-keys
   - Формат: `sk-proj-...` (ваш унікальний ключ)
5. Збережіть credentials

**Важливо:** Цей credentials використовується в нодах:
- `OpenAI Chat Model` (gpt-5)
- Також в пов'язаних workflow: `get_Image`, `get_podcast`

### Крок 4: Налаштування Apify Credentials

1. У **Credentials** натисніть **Add Credential**
2. Виберіть **Apify OAuth2 API**
3. Введіть назву: `Apify account`
4. Виконайте OAuth2 авторизацію:
   - Натисніть **Connect my account**
   - Увійдіть у свій Apify акаунт
   - Або вставте API токен з https://console.apify.com/account/integrations
5. Збережіть credentials

**Важливо:** Цей credentials використовується в нодах:
- `Run an Actor`
- `Get dataset items`
- `Get dataset items1`

### Крок 5: Підготовка Google Sheets таблиць

#### 5.1 Вхідна таблиця (cc_input)

1. Створіть Google таблицю з назвою `cc_input`
2. Додайте колонку **Website** у перший рядок
3. Заповніть URLs веб-сайтів для скрапінгу:
   ```
   Website
   https://forbes.com
   https://example.com
   ```
4. Скопіюйте ID таблиці з URL (між `/d/` та `/edit`)
5. У ноді `Get row(s) in sheet` оновіть Document ID

#### 5.2 Вихідна таблиця (cc_output)

1. Створіть Google таблицю з назвою `cc_output`
2. Додайте колонки:
   ```
   loadedTime | loadedUrl | text
   ```
3. Скопіюйте ID таблиці
4. Оновіть Document ID у нодах:
   - `Append row in sheet`
   - `Append row in sheet1`
   - `get_articles`

### Крок 6: Налаштування MCP Endpoint

1. Відкрийте ноду `get_Image2`
2. Перевірте Endpoint URL:
   ```
   https://vlad2025.app.n8n.cloud/mcp/d32fb0e6-8cb8-4de4-9f8a-342586f34aae
   ```
3. Якщо у вас інший n8n instance, замініть:
   - `vlad2025.app.n8n.cloud` на вашу адресу
   - UUID залиште з workflow `get_Image`

### Крок 7: Налаштування пов'язаних Workflow

#### 7.1 Імпорт get_Image workflow

1. Імпортуйте файл `get_Image-2.json`
2. Перевірте, що OpenAI credentials налаштовані
3. Активуйте workflow

#### 7.2 Імпорт get_podcast workflow

1. Імпортуйте файл `get_podcast.json`
2. Перевірте OpenAI credentials
3. Активуйте workflow

### Крок 8: Тестування налаштувань

1. Відкрийте кожну ноду з credentials
2. Натисніть **Test connection** (якщо доступно)
3. Перевірте, що всі credentials активні (зелена галочка)

### Крок 9: Активація Workflow

1. У правому верхньому кутку переключіть **Active** на ON
2. Перевірте, що статус змінився на "Active"

---

## 5. Як перевірити Workflow

### Метод 1: Тестування AI Agent через чат

1. Відкрийте workflow `Website scraper`
2. Натисніть на ноду `When chat message received`
3. Натисніть **Test Node** або **Listen for messages**
4. У чат-інтерфейсі введіть:
   ```
   Напиши статтю про штучний інтелект
   ```
5. Очікуйте відповідь від AI Agent

**Очікуваний результат:**
- AI запитає get_articles для пошуку статей
- Згенерує текст статті
- Викличе get_Image2 для зображення
- Поверне готову статтю з зображенням

### Метод 2: Тестування гілки скрапінгу

1. Переконайтеся, що у таблиці `cc_input` є URL
2. Натисніть **Execute Workflow** на ноді `Get row(s) in sheet`
3. Слідкуйте за виконанням:
   - Get row(s) in sheet → успішно зчитано URL
   - Run an Actor → запущено актор Apify
   - Get dataset items → витягнуто дані
   - Append row in sheet → збережено в таблицю

**Час виконання:** 30-60 секунд (залежить від розміру сайту)

### Метод 3: Перевірка окремих нод

#### Тестування Google Sheets

1. Клік на ноду `Get row(s) in sheet`
2. Натисніть **Execute Node**
3. Перевірте вихідні дані:
   ```json
   {
     "Website": "https://example.com"
   }
   ```

#### Тестування Apify

1. Клік на ноду `Run an Actor`
2. Переконайтеся, що попередня нода виконана
3. **Execute Node**
4. Перевірте отриманий `defaultDatasetId`

#### Тестування OpenAI

1. Відкрийте чат з AI Agent
2. Введіть простий запит: `Привіт`
3. Перевірте, що AI відповідає українською

---

## 6. Передача даних між нодами (конкретний приклад)

### Приклад: Повний цикл скрапінгу Forbes

#### Крок 1: Get row(s) in sheet

**Вхідні дані:** немає (trigger node)

**Процес:** Зчитує перший рядок з таблиці cc_input

**Вихідні дані:**
```json
{
  "Website": "https://www.forbes.com/sites/forbestechcouncil/2024/10/25/ai-trends/"
}
```

**Що передається далі:** Значення `Website` передається в наступну ноду

---

#### Крок 2: Run an Actor

**Вхідні дані:**
```json
{
  "Website": "https://www.forbes.com/sites/forbestechcouncil/2024/10/25/ai-trends/"
}
```

**Процес:**
- Використовує `{{ $json.Website }}` для підстановки URL
- Створює конфігурацію для Apify актора:
  ```json
  {
    "startUrls": [
      {"url": "https://www.forbes.com/sites/forbestechcouncil/2024/10/25/ai-trends/", "method": "GET"}
    ],
    "saveMarkdown": true,
    "blockMedia": true,
    "crawlerType": "playwright:adaptive"
  }
  ```
- Запускає актор на Apify

**Вихідні дані:**
```json
{
  "id": "abc123def456",
  "actId": "aYG0l9s7dbB7j3gbS",
  "status": "RUNNING",
  "startedAt": "2024-10-29T10:00:00.000Z",
  "defaultDatasetId": "CauuiPzhZfhEKj4FJ"
}
```

**Ключові дані для наступної ноди:**
- `defaultDatasetId`: "CauuiPzhZfhEKj4FJ" - ID датасету з результатами

---

#### Крок 3: Get dataset items

**Вхідні дані:**
```json
{
  "defaultDatasetId": "CauuiPzhZfhEKj4FJ"
}
```

**Процес:**
- Використовує `{{ $json.defaultDatasetId }}` для запиту до Apify API
- Чекає завершення скрапінгу
- Витягує всі елементи з датасету (limit: 500)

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
      "description": "Experts share insights on emerging AI trends..."
    },
    "markdown": "# 15 AI Trends Shaping The Future Of Technology\n\nArtificial intelligence continues to evolve...",
    "text": "15 AI Trends Shaping The Future Of Technology\n\nArtificial intelligence continues to evolve at a rapid pace..."
  }
]
```

**Ключові дані для наступної ноди:**
- `crawl.loadedTime`: час завантаження сторінки
- `crawl.loadedUrl`: фінальний URL (після редиректів)
- `text`: повний текст у markdown форматі

---

#### Крок 4: Append row in sheet

**Вхідні дані (для кожного елемента масиву):**
```json
{
  "crawl": {
    "loadedUrl": "https://www.forbes.com/sites/forbestechcouncil/2024/10/25/ai-trends/",
    "loadedTime": "2024-10-29T10:05:32.145Z"
  },
  "text": "15 AI Trends Shaping The Future Of Technology\n\nArtificial intelligence continues..."
}
```

**Процес:**
- Витягує дані з виразів:
  - `={{ $json.crawl.loadedTime }}` → "2024-10-29T10:05:32.145Z"
  - `={{ $json.crawl.loadedUrl }}` → "https://www.forbes.com/..."
  - `={{ $json.text }}` → "15 AI Trends Shaping..."
- Додає новий рядок у Google Sheets

**Результат у таблиці cc_output:**
```
| loadedTime              | loadedUrl                          | text                              |
|-------------------------|-------------------------------------|-----------------------------------|
| 2024-10-29T10:05:32.145Z| https://www.forbes.com/sites/...   | 15 AI Trends Shaping The Future...|
```

**Вихідні дані:** Підтвердження успішного запису

---

### Приклад використання даних AI Agent

#### Сценарій: Користувач запитує статтю про блокчейн

**Крок 1: When chat message received**

**Вхідні дані:**
```json
{
  "chatInput": "Напиши статтю про блокчейн технології"
}
```

**Передається AI Agent:** Текст запиту користувача

---

**Крок 2: AI Agent обробка**

**Процес:**
1. AI аналізує запит: тема = "блокчейн технології"
2. Викликає інструмент `get_articles` з параметром:
   ```json
   {
     "lookupValue": "blockchain"
   }
   ```

**Виклик get_articles (Google Sheets Tool):**

**Запит до Google Sheets:**
- Таблиця: cc_output
- Фільтр: loadedUrl містить "blockchain"

**Результат від get_articles:**
```json
[
  {
    "loadedTime": "2024-10-29T09:00:00Z",
    "loadedUrl": "https://forbes.com/blockchain-trends",
    "text": "# Blockchain Revolution\n\nBlockchain technology is transforming..."
  },
  {
    "loadedTime": "2024-10-28T15:00:00Z",
    "loadedUrl": "https://forbes.com/crypto-future",
    "text": "# The Future of Cryptocurrency\n\nAs blockchain evolves..."
  }
]
```

**AI аналізує статті та генерує новий допис:**

**Крок 3: Генерація зображення**

AI створює промпт англійською:
```
"Modern blockchain network visualization with digital nodes and connections,
futuristic technology concept, 2K quality, horizontal orientation"
```

**Виклик get_Image2 (MCP Client):**

**Запит до MCP endpoint:**
```json
{
  "prompt": "Modern blockchain network visualization with digital nodes..."
}
```

**Workflow get_Image виконується:**
- Ноди: When Executed by Another Workflow → Generate an image (OpenAI)
- Повертає URL зображення

**Результат від get_Image2:**
```json
{
  "imageUrl": "https://oaidalleapiprodscus.blob.core.windows.net/private/..."
}
```

---

**Крок 4: Фінальна відповідь користувачу**

**AI Agent повертає:**
```
# Блокчейн технології: Революція у цифровому світі

Блокчейн - це децентралізована система зберігання даних...

[Текст статті на 800-1000 слів]

## Хештеги
#блокчейн #технології #криптовалюта #інновації

[Згенероване зображення]
```

---

## 7. Перегляд результатів

### 7.1 Результати скрапінгу

**Де дивитися:**
1. Відкрийте Google таблицю `cc_output`
2. URL: https://docs.google.com/spreadsheets/d/1tlNjUavcyCaNoehcOOdZUqt4ZHjcNjvdF-IYm_VJ0Xk

**Структура даних:**
```
| loadedTime (час)        | loadedUrl (URL)          | text (вміст markdown)      |
|------------------------|--------------------------|----------------------------|
| 2024-10-29T10:05:32Z   | https://forbes.com/...   | # Article Title\n\n...    |
| 2024-10-29T10:12:15Z   | https://example.com/...  | # Another Article\n\n...  |
```

**Як використовувати:**
- Копіюйте текст для подальшої обробки
- Сортуйте по loadedTime для пошуку останніх
- Фільтруйте по loadedUrl для конкретних сайтів

### 7.2 Результати в n8n виконаннях

**Крок 1:** Відкрийте **Executions** у лівому меню

**Крок 2:** Виберіть останнє виконання workflow

**Крок 3:** Переглядайте дані по нодах:
- Клік на ноду
- Вкладка **OUTPUT** показує результат
- Вкладка **INPUT** показує вхідні дані

**Приклад перегляду:**
```
Run an Actor → OUTPUT:
{
  "defaultDatasetId": "CauuiPzhZfhEKj4FJ",
  "status": "SUCCEEDED"
}

Get dataset items → OUTPUT:
[
  { "text": "Article content...", "crawl": {...} }
]
```

### 7.3 Результати AI Agent в чаті

**Доступ до чату:**
1. Відкрийте workflow
2. Натисніть **Chat** у правому верхньому куті
3. Або використовуйте Production webhook URL

**Формат відповіді:**
- Текст статті
- Зображення (якщо запитано)
- Посилання на аудіо (якщо запитано)

### 7.4 Перегляд в Apify Console

**Крок 1:** Відкрийте https://console.apify.com/

**Крок 2:** Перейдіть у **Storage** → **Datasets**

**Крок 3:** Знайдіть датасет по ID (наприклад, CauuiPzhZfhEKj4FJ)

**Що можна побачити:**
- Вихідний HTML
- Markdown вміст
- Metadata (заголовки, опис)
- Screenshots (якщо ввімкнено)

---

## 8. Типові помилки та рішення

### Помилка 1: "Authentication failed" (Google Sheets)

**Симптоми:**
```
ERROR: The credential is not valid or was not obtained with the correct authentication method
```

**Причини:**
- Термін дії OAuth токена закінчився
- Відсутні права доступу до таблиці

**Рішення:**
1. Відкрийте **Credentials** → Google Sheets account
2. Натисніть **Reconnect account**
3. Пройдіть авторизацію знову
4. Переконайтеся, що надали доступ до Google Sheets

**Альтернатива:**
- Видаліть старий credential
- Створіть новий з нуля

---

### Помилка 2: "Document not found" (Google Sheets)

**Симптоми:**
```
The specified spreadsheet could not be found
```

**Причини:**
- Неправильний Document ID
- Таблиця видалена або перейменована
- Немає доступу до таблиці

**Рішення:**
1. Відкрийте Google таблицю у браузері
2. Скопіюйте ID з URL:
   ```
   https://docs.google.com/spreadsheets/d/[ЦЕЙ_ID_КОПІЮВАТИ]/edit
   ```
3. Вставте новий ID у ноду
4. Переконайтеся, що Google акаунт має доступ до таблиці

---

### Помилка 3: "Actor not found" (Apify)

**Симптоми:**
```
Actor with ID "aYG0l9s7dbB7j3gbS" was not found
```

**Причини:**
- Неправильний Actor ID
- Актор видалено або не доступний
- Проблеми з Apify credentials

**Рішення:**
1. Перевірте Apify credentials:
   - Відкрийте **Credentials** → Apify account
   - Перевірте підключення
2. Перевірте Actor ID:
   - Відкрийте https://console.apify.com/actors
   - Знайдіть "Website Content Crawler"
   - Скопіюйте правильний ID з URL
3. Оновіть параметр `actorId` у ноді

---

### Помилка 4: "OpenAI API rate limit exceeded"

**Симптоми:**
```
Rate limit reached for requests. Please slow down.
```

**Причини:**
- Перевищено ліміт запитів OpenAI API
- Занадто багато одночасних запитів

**Рішення:**
1. Короткострокове:
   - Зачекайте 1-2 хвилини
   - Спробуйте знову
2. Довгострокове:
   - Перевірте план OpenAI: https://platform.openai.com/account/limits
   - Оновіть план за потреби
   - Додайте затримку між запитами (Wait node)

---

### Помилка 5: "Dataset is empty" (Apify)

**Симптоми:**
```
The dataset has no items or is still being populated
```

**Причини:**
- Актор ще не завершив роботу
- Веб-сайт заблокував скрапінг
- Помилка в конфігурації актора

**Рішення:**
1. Перевірте статус актора:
   - Відкрийте Apify Console
   - Перейдіть у **Actors** → **Runs**
   - Перевірте статус останнього запуску
2. Якщо статус "RUNNING":
   - Зачекайте завершення
   - Або встановіть `waitForFinish: true` у ноді Run an Actor
3. Якщо статус "FAILED":
   - Перегляньте логи актора
   - Перевірте, чи доступний цільовий сайт
   - Спробуйте інший URL

---

### Помилка 6: "Webhook not found" (MCP)

**Симптоми:**
```
Could not connect to MCP endpoint
```

**Причини:**
- Неправильний MCP endpoint URL
- Workflow get_Image не активовано
- Webhook ID змінився

**Рішення:**
1. Перевірте, що workflow `get_Image` активний:
   - Відкрийте workflow get_Image
   - Переключіть **Active** на ON
2. Перевірте MCP webhook ID:
   - У workflow get_Image відкрийте ноду "MCP Server Trigger"
   - Скопіюйте webhookId: `d32fb0e6-8cb8-4de4-9f8a-342586f34aae`
3. Оновіть endpoint URL у get_Image2:
   ```
   https://[ВАШ_N8N_INSTANCE]/mcp/[WEBHOOK_ID]
   ```

---

### Помилка 7: "Memory context too long"

**Симптоми:**
```
This model's maximum context length is exceeded
```

**Причини:**
- Занадто довга історія чату в Simple Memory
- Дуже великі тексти статей

**Рішення:**
1. Очистіть пам'ять чату:
   - Почніть нову сесію чату
   - Або перезапустіть workflow
2. Налаштуйте Window Memory:
   - Відкрийте ноду Simple Memory
   - Встановіть Context Window Size = 5-10 повідомлень
3. Скоротіть текст статей:
   - У ноді get_articles додайте обмеження
   - Або використовуйте truncate function

---

### Помилка 8: "Sheet 'Лист1' not found"

**Симптоми:**
```
The specified sheet was not found in the document
```

**Причини:**
- Назва аркуша змінилася
- Неправильний gid

**Рішення:**
1. Відкрийте Google таблицю
2. Перевірте назву аркуша (знизу)
3. У ноді оновіть параметр Sheet Name:
   - Натисніть на поле Sheet Name
   - Виберіть **Refresh list**
   - Виберіть правильний аркуш зі списку

---

### Помилка 9: "Insufficient credits" (Apify)

**Симптоми:**
```
You don't have enough credits to run this actor
```

**Причини:**
- Закінчилися кредити на Apify акаунті

**Рішення:**
1. Перевірте баланс:
   - Відкрийте https://console.apify.com/billing
2. Поповніть кредити або оновіть план
3. Альтернатива:
   - Зменшіть Memory актора з 4096 до 2048 MB
   - Обмежте кількість сторінок для скрапінгу

---

### Помилка 10: "AI Agent timeout"

**Симптоми:**
```
Execution timed out
```

**Причини:**
- AI Agent занадто довго обробляє запит
- Зависання на виклику інструментів

**Рішення:**
1. Збільште timeout:
   - Відкрийте **Settings** workflow
   - Execution Timeout → збільште до 600 секунд (10 хвилин)
2. Оптимізуйте System Prompt:
   - Скоротіть інструкції
   - Зменште кількість інструментів
3. Перевірте виклики інструментів:
   - Переконайтеся, що get_articles швидко повертає дані
   - Перевірте, що MCP endpoint відповідає

---

## 9. Додаткові поради

### Оптимізація продуктивності

1. **Кешування результатів скрапінгу:**
   - Використовуйте таблицю cc_output як кеш
   - Перевіряйте наявність URL перед новим скрапінгом

2. **Паралельна обробка:**
   - Налаштуйте Split In Batches для обробки кількох URLs одночасно
   - Обмежте до 3-5 паралельних запитів

3. **Зменшення витрат OpenAI:**
   - Використовуйте gpt-4o-mini замість gpt-5 для простих задач
   - Обмежте Context Window у Simple Memory

### Моніторинг та логування

1. **Включіть Error Workflow:**
   - Створіть окремий workflow для обробки помилок
   - Налаштуйте відправку сповіщень (Email, Telegram)

2. **Логування виконань:**
   - Додайте ноду HTTP Request для відправки логів
   - Або використовуйте Google Sheets для збереження логів

### Безпека

1. **Захист Credentials:**
   - Ніколи не діліться credentials з іншими
   - Регулярно оновлюйте API ключі

2. **Обмеження доступу:**
   - Налаштуйте firewall для MCP endpoints
   - Використовуйте HTTPS для всіх підключень

---

## 10. Контакти та підтримка

**Офіційна документація n8n:**
- https://docs.n8n.io/

**Спільнота:**
- Forum: https://community.n8n.io/
- Discord: https://discord.gg/n8n

**API документація:**
- OpenAI: https://platform.openai.com/docs
- Apify: https://docs.apify.com/
- Google Sheets: https://developers.google.com/sheets/api

---

**Версія документації:** 1.0
**Дата оновлення:** 29 жовтня 2024
**Автор:** Claude Code AI Assistant
