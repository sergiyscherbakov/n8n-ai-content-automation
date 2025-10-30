# get_Image - Документація n8n Workflow

## 1. Опис

**get_Image** - це простий, але потужний workflow для генерації зображень за допомогою штучного інтелекту OpenAI (DALL-E). Він призначений для:
- Генерації зображень на основі текстових промптів
- Інтеграції з іншими workflow через MCP протокол
- Використання як інструмент для AI Agent

**Основні можливості:**
- Підтримка промптів українською та англійською мовами
- Генерація високоякісних зображень (DALL-E 3)
- Можливість виклику з інших workflow
- Швидка обробка запитів

**Типові use cases:**
- Генерація ілюстрацій для блог-постів
- Створення візуального контенту для соціальних мереж
- Автоматична генерація зображень в AI-потоках

---

## 2. Схема Workflow

```
┌──────────────────────────────────────────────────────────┐
│              ОСНОВНИЙ ПОТІК (MCP Trigger)                │
└──────────────────────────────────────────────────────────┘

MCP Server Trigger
         ↑
         │ (ai_tool connection)
         │
    ┌────┴─────┐
    │          │
get_podcast   get_Image
  (tool)      (tool)


┌──────────────────────────────────────────────────────────┐
│           АЛЬТЕРНАТИВНИЙ ПОТІК (Sub-Workflow)            │
└──────────────────────────────────────────────────────────┘

When Executed by Another Workflow
         ↓
         │ (отримує параметр: prompt)
         ↓
   Generate an image (OpenAI DALL-E)
         ↓
    (повертає URL зображення)
```

### Схема зв'язків

```
Parent Workflow (Website scraper)
         ↓
    get_Image2 (MCP Client Tool)
         ↓ HTTP Request
    [MCP Endpoint]
         ↓
MCP Server Trigger (get_Image workflow)
         ↓
When Executed by Another Workflow
         ↓
    Generate an image
```

---

## 3. Детальний опис нод

### 3.1 MCP Server Trigger
**Тип ноди:** `@n8n/n8n-nodes-langchain.mcpTrigger`

**Призначення:** Тригер, який дозволяє викликати цей workflow через MCP (Model Context Protocol) з інших workflow або AI Agent.

**Параметри:**
- Path: `d32fb0e6-8cb8-4de4-9f8a-342586f34aae`
- Type Version: 2
- Webhook ID: `d32fb0e6-8cb8-4de4-9f8a-342586f34aae`
- On Error: continueRegularOutput

**Як працює:**
1. Створює MCP endpoint: `https://[YOUR_INSTANCE]/mcp/d32fb0e6-8cb8-4de4-9f8a-342586f34aae`
2. Приймає запити від AI інструментів (get_Image, get_podcast)
3. Активує відповідний інструмент на основі запиту

**Вхідні дані (приклад):**
```json
{
  "tool": "get_Image",
  "parameters": {
    "prompt": "A futuristic AI robot in a modern office"
  }
}
```

**Підключені інструменти:**
- **get_Image tool** - для генерації зображень
- **get_podcast tool** - для генерації подкастів (посилання на інший workflow)

---

### 3.2 When Executed by Another Workflow
**Тип ноди:** `n8n-nodes-base.executeWorkflowTrigger`

**Призначення:** Альтернативний тригер для прямого виклику workflow з іншого workflow без використання MCP.

**Параметри:**
- Workflow Inputs:
  - **prompt** (string) - текстовий опис зображення для генерації

**Приклад виклику:**
```javascript
// З іншого workflow через Execute Workflow node
{
  "prompt": "Modern technology illustration with neural networks"
}
```

**Вихідні дані:**
```json
{
  "prompt": "Modern technology illustration with neural networks"
}
```

**Коли використовувати:**
- Для прямих викликів між workflow
- Коли не потрібна інтеграція через MCP
- Для тестування та дебагінгу

---

### 3.3 Generate an image (OpenAI)
**Тип ноди:** `@n8n/n8n-nodes-langchain.openAi`

**Призначення:** Головна нода для генерації зображень через OpenAI DALL-E API.

**Параметри:**
- **Resource:** image
- **Model:** gpt-image-1 (DALL-E 3)
- **Prompt:** `={{ $json.prompt }}`
- **Options:** Порожній об'єкт (використовуються стандартні налаштування)

**Credentials:**
- **Type:** openAiApi
- **ID:** HgwRpvo1QV2mDmEq
- **Name:** OpenAi account

**Детальніше про Prompt:**
```javascript
// Використовує вираз n8n для отримання промпту з попередньої ноди
={{ $json.prompt }}

// Якщо prompt = "A beautiful sunset over mountains"
// То ця нода отримає саме цей текст для генерації
```

**Вихідні дані (приклад):**
```json
{
  "url": "https://oaidalleapiprodscus.blob.core.windows.net/private/org-XXX/user-YYY/img-ZZZ.png?st=2024-10-29T10%3A00%3A00Z&se=2024-10-29T12%3A00%3A00Z&sp=r&sv=2021-08-06&sr=b&rscd=inline&sig=...",
  "revised_prompt": "A beautiful mountain landscape during sunset, with warm orange and pink hues painting the sky...",
  "created": 1698577200
}
```

**Ключові поля:**
- **url** - пряме посилання на згенероване зображення (дійсне 2 години)
- **revised_prompt** - покращена версія промпту, яку використала модель
- **created** - timestamp створення (Unix epoch)

---

### 3.4 get_podcast (Tool Workflow)
**Тип ноди:** `@n8n/n8n-nodes-langchain.toolWorkflow`

**Призначення:** Інструмент для виклику workflow генерації подкастів. Підключений до MCP Server Trigger.

**Параметри:**
- **Description:** "викликай цей інструмент коли треба створити подкаст. get_podcast"
- **Workflow ID:** utiPpZz6aWbnKbyf (get_podcast workflow)
- **Workflow Inputs:**
  - **podcast_text** (string) - текст для конвертації в аудіо

**Mapping:**
```json
{
  "mappingMode": "defineBelow",
  "value": {
    "podcast_text": "надай весь текст на основі якого треба створити подкаст"
  },
  "matchingColumns": ["podcast_text"]
}
```

**Коли AI викликає цей інструмент:**
```
User: "Створи подкаст про штучний інтелект"
AI: [викликає get_podcast tool]
     → передає: {"podcast_text": "Штучний інтелект - це..."}
     → отримує: аудіофайл
```

**Підключення:** Через ai_tool connection до MCP Server Trigger

---

### 3.5 get_Image (Tool Workflow)
**Тип ноди:** `@n8n/n8n-nodes-langchain.toolWorkflow`

**Призначення:** Інструмент для рекурсивного виклику цього ж workflow через AI Agent. Використовується для динамічної генерації промптів за допомогою AI.

**Параметри:**
- **Description:** "Використовуй цей інструмент коли необхідно згенерувати зображення. get_Image"
- **Workflow ID:** v77Kcz5J6kwyROFm (посилання на сам себе)
- **Workflow Inputs:**
  - **prompt** (string) - промпт для генерації зображення

**Унікальна особливість - AI-генерація промптів:**
```javascript
{{ /*n8n-auto-generated-fromAI-override*/
   $fromAI('prompt',
   `Надай тільки промпт для генерації зображення анг мовою`,
   'string')
}}
```

**Як це працює:**
1. AI Agent отримує запит: "Створи зображення для статті про космос"
2. get_Image tool викликає `$fromAI` функцію:
   - Аналізує контекст
   - Генерує оптимізований промпт англійською
   - Наприклад: "Stunning view of outer space with planets and stars, cosmic nebula, 2K quality, horizontal orientation"
3. Передає промпт у Generate an image node

**Переваги:**
- Автоматична оптимізація промптів
- Підтримка українських запитів з автоматичним перекладом
- Контекстуальна генерація на основі попередніх повідомлень

**Підключення:** Через ai_tool connection до MCP Server Trigger

---

## 4. Інструкція з налаштування (покроково)

### Крок 1: Імпорт Workflow

1. Відкрийте n8n (хмарну версію або локальну)
2. Клік на **Menu** (ліва панель) → **Import from File**
3. Виберіть файл `get_Image-2.json`
4. Натисніть **Import**
5. Workflow з'явиться у списку workflows

### Крок 2: Налаштування OpenAI Credentials

**Важливо:** Це єдиний credentials, який потрібен для цього workflow!

#### Варіант A: Якщо credentials вже існує

1. Відкрийте ноду **Generate an image**
2. Перевірте секцію **Credentials**
3. Якщо вибрано "OpenAi account" і немає помилок - готово!

#### Варіант B: Створення нового credentials

1. Клік на ноду **Generate an image**
2. У секції **Credentials** натисніть **Select Credential** → **Create New**
3. Введіть параметри:
   - **Credential Name:** OpenAi account (або інше)
   - **API Key:** Ваш ключ з https://platform.openai.com/api-keys
     ```
     Формат: sk-proj-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
     ```
4. Натисніть **Save**

#### Як отримати OpenAI API ключ:

1. Перейдіть на https://platform.openai.com/
2. Увійдіть або зареєструйтеся
3. Клік на профіль (праворуч вгорі) → **API keys**
4. Натисніть **+ Create new secret key**
5. Введіть назву (наприклад, "n8n-workflow")
6. Натисніть **Create secret key**
7. **ВАЖЛИВО:** Скопіюйте ключ зараз - він більше не відобразиться!
8. Вставте ключ у n8n credentials

**Ціни OpenAI (орієнтовно):**
- DALL-E 3: $0.040 за стандартне зображення (1024x1024)
- DALL-E 3 HD: $0.080 за HD зображення (1024x1024)

**Перевірка балансу:**
- https://platform.openai.com/account/billing/overview

### Крок 3: Налаштування MCP Server Trigger

**Зазвичай не потрібно змінювати!** MCP Server Trigger вже налаштований.

**Але якщо потрібно перевірити:**

1. Клік на ноду **MCP Server Trigger**
2. Перевірте параметр **Path:**
   ```
   d32fb0e6-8cb8-4de4-9f8a-342586f34aae
   ```
3. Це унікальний ID для MCP endpoint
4. **НЕ ЗМІНЮЙТЕ** цей UUID, якщо він вже використовується в інших workflow!

**Якщо змінили UUID:**
- Оновіть його в усіх workflow, які викликають get_Image
- Наприклад, в `Website scraper` → нода `get_Image2` → Endpoint URL

### Крок 4: Перевірка зв'язків між нодами

1. Відкрийте workflow у редакторі
2. Перевірте з'єднання:

```
When Executed by Another Workflow → Generate an image
   (main output → main input)

get_podcast → MCP Server Trigger
   (ai_tool → ai_tool input)

get_Image → MCP Server Trigger
   (ai_tool → ai_tool input)
```

3. Усі лінії повинні бути зеленими або синіми

### Крок 5: Активація Workflow

1. У правому верхньому куті знайдіть перемикач **Active**
2. Переключіть на **ON**
3. Статус зміниться на **Active** (зелена галочка)

**ВАЖЛИВО:** Workflow **ПОВИНЕН** бути активний для роботи MCP endpoint!

### Крок 6: Отримання MCP Endpoint URL

1. Клік на ноду **MCP Server Trigger**
2. Знайдіть секцію **Webhook URLs** (може бути в нижній частині)
3. Скопіюйте Production URL:
   ```
   https://[ВАШ_INSTANCE].app.n8n.cloud/mcp/d32fb0e6-8cb8-4de4-9f8a-342586f34aae
   ```

**Для локального n8n:**
```
http://localhost:5678/mcp/d32fb0e6-8cb8-4de4-9f8a-342586f34aae
```

**Для хмарного n8n:**
```
https://[username].app.n8n.cloud/mcp/d32fb0e6-8cb8-4de4-9f8a-342586f34aae
```

### Крок 7: Підключення до інших Workflow

Якщо ви хочете використовувати get_Image з іншого workflow:

#### Варіант A: Через MCP Client Tool

1. Відкрийте ваш основний workflow (наприклад, Website scraper)
2. Додайте ноду **MCP Client Tool**
3. Налаштуйте:
   - **Endpoint URL:** URL з Кроку 6
   - **Options:** За замовчуванням

#### Варіант B: Через Execute Workflow

1. Додайте ноду **Execute Workflow**
2. Налаштуйте:
   - **Workflow:** Виберіть "get_Image" зі списку
   - **Workflow Inputs:**
     ```json
     {
       "prompt": "Ваш промпт тут"
     }
     ```

---

## 5. Як перевірити Workflow

### Метод 1: Тестування через Execute Workflow Trigger

#### Крок за кроком:

1. Відкрийте workflow **get_Image**
2. Клік на ноду **When Executed by Another Workflow**
3. У правій панелі знайдіть **Test** або **Execute Node**
4. У полі **Input Data** введіть:
   ```json
   {
     "prompt": "A beautiful mountain landscape at sunset"
   }
   ```
5. Натисніть **Execute Node**

#### Очікуваний результат:

**Успіх:**
```json
{
  "url": "https://oaidalleapiprodscus.blob.core.windows.net/private/...",
  "revised_prompt": "A stunning mountain landscape during golden hour...",
  "created": 1698577200
}
```
- Статус: ✅ Зелена галочка на ноді
- Час виконання: 5-15 секунд
- URL зображення дійсний 2 години

**Помилка:**
```json
{
  "error": "Authentication failed. Please check your API key."
}
```
- Статус: ❌ Червона позначка
- Перевірте OpenAI credentials

### Метод 2: Тестування через MCP Endpoint

#### Використовуючи curl:

```bash
curl -X POST https://vlad2025.app.n8n.cloud/mcp/d32fb0e6-8cb8-4de4-9f8a-342586f34aae \
  -H "Content-Type: application/json" \
  -d '{
    "tool": "get_Image",
    "parameters": {
      "prompt": "Futuristic robot illustration"
    }
  }'
```

#### Використовуючи Postman:

1. **Method:** POST
2. **URL:** `https://[YOUR_INSTANCE]/mcp/d32fb0e6-8cb8-4de4-9f8a-342586f34aae`
3. **Headers:**
   ```
   Content-Type: application/json
   ```
4. **Body (raw JSON):**
   ```json
   {
     "tool": "get_Image",
     "parameters": {
       "prompt": "Modern AI technology concept art"
     }
   }
   ```
5. **Send**

#### Очікувана відповідь:

```json
{
  "status": "success",
  "data": {
    "url": "https://oaidalleapiprodscus.blob.core.windows.net/private/...",
    "revised_prompt": "...",
    "created": 1698577200
  }
}
```

### Метод 3: Перевірка з іншого Workflow

1. Відкрийте **Website scraper** workflow (або створіть тестовий)
2. Налаштуйте ноду **get_Image2** (MCP Client Tool)
3. Запустіть AI Agent з запитом:
   ```
   Створи зображення космічного корабля
   ```
4. Перевірте виконання:
   - AI Agent повинен викликати get_Image2
   - get_Image2 надсилає запит до MCP endpoint
   - get_Image workflow генерує зображення
   - Результат повертається в AI Agent

### Метод 4: Перевірка через Executions

1. У лівому меню n8n клік на **Executions**
2. Знайдіть останнє виконання **get_Image**
3. Клік на виконання для перегляду деталей
4. Перевірте:
   - **Status:** Completed / Success
   - **Duration:** 5-20 секунд
   - **Output:** URL зображення

**Приклад детального перегляду:**
```
When Executed by Another Workflow
  → INPUT: {"prompt": "Mountain sunset"}
  → OUTPUT: {"prompt": "Mountain sunset"}

Generate an image
  → INPUT: {"prompt": "Mountain sunset"}
  → OUTPUT: {
      "url": "https://...",
      "revised_prompt": "A stunning mountain...",
      "created": 1698577200
    }
```

---

## 6. Передача даних між нодами (конкретний приклад)

### Приклад 1: Базова генерація зображення

#### Сценарій: Користувач викликає workflow з промптом "Red sports car"

---

**Крок 1: When Executed by Another Workflow**

**Вхідні дані (від батьківського workflow):**
```json
{
  "prompt": "Red sports car"
}
```

**Процес:**
- Приймає параметр `prompt` через workflow input
- Зберігає в `$json` об'єкт поточної ноди

**Вихідні дані:**
```json
{
  "prompt": "Red sports car"
}
```

**Що передається далі:**
- Весь `$json` об'єкт передається в ноду **Generate an image**
- Доступний через expression: `={{ $json.prompt }}`

---

**Крок 2: Generate an image (OpenAI)**

**Вхідні дані:**
```json
{
  "prompt": "Red sports car"
}
```

**Процес:**
1. Витягує промпт через expression: `={{ $json.prompt }}`
   - Результат: "Red sports car"
2. Формує запит до OpenAI API:
   ```http
   POST https://api.openai.com/v1/images/generations
   Content-Type: application/json
   Authorization: Bearer sk-proj-XXX...

   {
     "model": "dall-e-3",
     "prompt": "Red sports car",
     "size": "1024x1024",
     "quality": "standard",
     "n": 1
   }
   ```
3. Очікує відповідь від OpenAI (5-15 секунд)

**Вихідні дані (успіх):**
```json
{
  "created": 1698577200,
  "data": [
    {
      "url": "https://oaidalleapiprodscus.blob.core.windows.net/private/org-XXX/user-YYY/img-abc123.png?st=2024-10-29T10%3A00%3A00Z&se=2024-10-29T12%3A00%3A00Z&sp=r&sv=2021-08-06&sr=b&rscd=inline&sig=...",
      "revised_prompt": "A sleek red sports car with aerodynamic design, featuring a powerful engine and shiny metallic finish, parked on a scenic mountain road during golden hour"
    }
  ]
}
```

**Ключові поля:**
- `data[0].url` - пряме посилання на зображення (дійсне 2 год)
- `data[0].revised_prompt` - покращена версія промпту
- `created` - Unix timestamp

**Повертається в батьківський workflow:**
```json
{
  "url": "https://oaidalleapiprodscus.blob.core.windows.net/private/.../img-abc123.png?...",
  "revised_prompt": "A sleek red sports car with aerodynamic design...",
  "created": 1698577200
}
```

---

### Приклад 2: Генерація через AI Agent з автоматичним промптом

#### Сценарій: AI Agent в Website scraper викликає get_Image для статті про космос

---

**Крок 0: Виклик з AI Agent**

**Контекст AI:**
```
User: "Створи статтю про дослідження космосу з ілюстрацією"
AI Agent: "Мені потрібно згенерувати зображення для цієї статті"
```

**AI викликає інструмент:**
```json
{
  "tool": "get_Image",
  "parameters": {
    "context": "Стаття про дослідження космосу, нові місії NASA, супутники"
  }
}
```

---

**Крок 1: get_Image Tool Node (в workflow get_Image)**

**Вхідні дані (від AI Agent):**
```json
{
  "context": "Стаття про дослідження космосу, нові місії NASA, супутники"
}
```

**Процес: $fromAI функція**
```javascript
$fromAI(
  'prompt',  // назва параметра
  `Надай тільки промпт для генерації зображення анг мовою`,  // інструкція
  'string'   // тип даних
)
```

**Як працює $fromAI:**
1. AI аналізує контекст:
   - Попередні повідомлення в чаті
   - Параметр `context` від AI Agent
   - Інструкцію: "Надай тільки промпт..."
2. Генерує оптимізований промпт:
   ```
   "Stunning view of outer space with Earth in the background, NASA space station,
   satellites orbiting, stars and cosmic nebula, photorealistic, 2K quality,
   horizontal orientation"
   ```
3. Повертає промпт як string

**Вихідні дані після $fromAI:**
```json
{
  "prompt": "Stunning view of outer space with Earth in the background, NASA space station, satellites orbiting, stars and cosmic nebula, photorealistic, 2K quality, horizontal orientation"
}
```

---

**Крок 2: Передача до Generate an image**

**Вхідні дані:**
```json
{
  "prompt": "Stunning view of outer space with Earth in the background..."
}
```

**Процес:**
- Витягує: `={{ $json.prompt }}`
- Надсилає до OpenAI DALL-E 3

**Запит до OpenAI:**
```json
{
  "model": "dall-e-3",
  "prompt": "Stunning view of outer space with Earth in the background, NASA space station, satellites orbiting, stars and cosmic nebula, photorealistic, 2K quality, horizontal orientation",
  "size": "1024x1024"
}
```

**Відповідь від OpenAI:**
```json
{
  "created": 1698577300,
  "data": [
    {
      "url": "https://oaidalleapiprodscus.blob.core.windows.net/private/.../img-space789.png?...",
      "revised_prompt": "A breathtaking photorealistic view of outer space showcasing planet Earth from orbit, with the International Space Station prominently featured, multiple satellites in various orbits, distant stars twinkling against the cosmic darkness, and a vibrant purple nebula adding color to the scene, rendered in stunning 2K quality with a cinematic horizontal composition"
    }
  ]
}
```

**Вихідні дані:**
```json
{
  "url": "https://oaidalleapiprodscus.blob.core.windows.net/private/.../img-space789.png?...",
  "revised_prompt": "A breathtaking photorealistic view of outer space...",
  "created": 1698577300
}
```

---

**Крок 3: Повернення в AI Agent**

**Через MCP:**
```json
{
  "status": "success",
  "result": {
    "url": "https://oaidalleapiprodscus.blob.core.windows.net/private/.../img-space789.png?...",
    "revised_prompt": "A breathtaking photorealistic view..."
  }
}
```

**AI Agent отримує та використовує:**
```
AI Agent: "Ось ваша стаття про космос з ілюстрацією:

# Дослідження космосу: Нова ера NASA

[Текст статті...]

![Космічна станція](https://oaidalleapiprodscus.blob.core.windows.net/.../img-space789.png)

*Ілюстрація: Вид Землі з космічної станції*
"
```

---

### Приклад 3: Ланцюг викликів через MCP

#### Повний потік: Website scraper → get_Image2 → get_Image workflow

```
┌─────────────────────────────────────────────────────────────┐
│                    Website scraper workflow                 │
└─────────────────────────────────────────────────────────────┘

User: "Створи статтю про AI з ілюстрацією"
         ↓
When chat message received
         ↓ передає: {"chatInput": "Створи статтю..."}
         ↓
    AI Agent
         │
         ├─ Аналіз запиту
         ├─ Виклик get_articles (пошук даних)
         │  └─ Отримує статті з Google Sheets
         │
         ├─ Генерація тексту статті
         │  └─ Використовує OpenAI Chat Model (gpt-5)
         │
         └─ Виклик get_Image2 (MCP Client Tool)
              ↓ передає через HTTPS POST
              ↓
┌─────────────────────────────────────────────────────────────┐
│                      MCP Endpoint (HTTP)                    │
└─────────────────────────────────────────────────────────────┘
              ↓
        URL: https://vlad2025.app.n8n.cloud/mcp/d32fb0e6...
        Body: {
          "tool": "get_Image",
          "parameters": {
            "prompt": "AI neural network visualization"
          }
        }
              ↓
┌─────────────────────────────────────────────────────────────┐
│                    get_Image workflow                       │
└─────────────────────────────────────────────────────────────┘
              ↓
    MCP Server Trigger
         ↓ активує
         ↓
    get_Image (Tool Node)
         │
         └─ $fromAI оптимізує промпт:
            "AI neural network visualization"
            →
            "Advanced artificial intelligence neural network with glowing nodes..."
              ↓
When Executed by Another Workflow
         ↓ отримує оптимізований prompt
         ↓
    Generate an image (OpenAI)
         │
         ├─ Надсилає до DALL-E 3
         ├─ Генерує зображення (10 сек)
         └─ Отримує URL
              ↓
        Повертає: {
          "url": "https://.../img-ai456.png",
          "revised_prompt": "..."
        }
              ↓
┌─────────────────────────────────────────────────────────────┐
│                    Назад в Website scraper                  │
└─────────────────────────────────────────────────────────────┘
              ↓
    get_Image2 отримує результат
         ↓ передає в
         ↓
    AI Agent
         ↓ формує фінальну відповідь
         ↓
User отримує: "Ось ваша стаття з ілюстрацією: [текст + зображення]"
```

**Таймлайн виконання:**
```
0 сек   - User відправляє запит
0.5 сек - AI Agent активується
2 сек   - get_articles повертає дані
5 сек   - AI генерує текст статті
5.5 сек - Виклик get_Image2 → MCP endpoint
6 сек   - get_Image workflow активується
6.5 сек - $fromAI оптимізує промпт
7 сек   - Generate an image надсилає до OpenAI
17 сек  - OpenAI повертає зображення (10 сек генерація)
17.5 сек - Результат повертається в AI Agent
18 сек  - Фінальна відповідь користувачу
```

**Передача даних:**
```
Запит → AI Agent → get_Image2 → HTTP → MCP → get_Image Tool →
→ $fromAI → Generate → OpenAI API → URL → get_Image Tool →
→ MCP response → get_Image2 → AI Agent → User
```

---

## 7. Перегляд результатів

### 7.1 Перегляд зображень безпосередньо в n8n

1. Відкрийте **Executions** в лівому меню
2. Клік на останнє виконання **get_Image**
3. Клік на ноду **Generate an image**
4. У панелі **OUTPUT** побачите:
   - JSON з URL зображення
   - **Preview зображення** (якщо підтримується вашою версією n8n)

**Приклад OUTPUT:**
```json
{
  "url": "https://oaidalleapiprodscus.blob.core.windows.net/private/org-XXX/img-abc123.png?...",
  "revised_prompt": "A sleek red sports car..."
}
```

**Копіювання URL:**
- Клік на поле `url`
- Натисніть іконку **Copy** (📋)
- Вставте в браузер для перегляду

### 7.2 Перегляд через браузер

1. Скопіюйте URL з output ноди
2. Вставте в адресний рядок браузера
3. Натисніть Enter
4. Зображення відкриється в повному розмірі

**ВАЖЛИВО:** URL дійсний лише 2 години! Після цього зображення стане недоступним.

### 7.3 Збереження зображень

#### Метод A: Ручне завантаження

1. Відкрийте URL в браузері
2. Правий клік на зображенні → **Save Image As...**
3. Виберіть папку та назву файлу
4. Збережіть

#### Метод B: Автоматичне збереження в n8n

Додайте до workflow наступні ноди після **Generate an image**:

```
Generate an image
       ↓
  HTTP Request (GET)
    - Method: GET
    - URL: {{ $json.url }}
    - Response Format: File
       ↓
  Google Drive / Dropbox / Local File
    - Operation: Upload
    - File: {{ $binary.data }}
```

**Приклад налаштування HTTP Request:**
```json
{
  "method": "GET",
  "url": "={{ $json.url }}",
  "responseFormat": "file",
  "options": {}
}
```

### 7.4 Використання в інших додатках

#### Вставка в документ Google Docs:

```
=IMAGE("https://oaidalleapiprodscus.blob.core.windows.net/.../img-abc123.png")
```

#### Використання в Notion:

1. В Notion натисніть `/image`
2. Виберіть **Link to image**
3. Вставте URL
4. **УВАГА:** Зображення зникне через 2 години!

**Рекомендація:** Спочатку збережіть зображення, потім завантажте в Notion.

#### Використання в WordPress:

1. Спочатку завантажте зображення на комп'ютер
2. У WordPress: **Media** → **Add New**
3. Завантажте файл
4. Використовуйте в постах

### 7.5 Перегляд метаданих

**Що можна дізнатися з OUTPUT:**

```json
{
  "url": "https://.../img-abc123.png?st=2024-10-29T10:00:00Z&se=2024-10-29T12:00:00Z...",
  "revised_prompt": "...",
  "created": 1698577200
}
```

**Аналіз URL параметрів:**
- `st=2024-10-29T10:00:00Z` - Start Time (час створення)
- `se=2024-10-29T12:00:00Z` - Expiry Time (термін дії: +2 год)
- `sp=r` - Permissions (read-only)
- `sig=...` - Підпис для автентифікації

**Revised Prompt:**
- OpenAI часто покращує ваш промпт
- Порівняйте оригінальний і revised для навчання
- Використовуйте revised для майбутніх промптів

**Created Timestamp:**
```javascript
// Конвертація Unix timestamp в дату
const date = new Date(1698577200 * 1000);
console.log(date); // 2024-10-29T10:00:00Z
```

---

## 8. Типові помилки та рішення

### Помилка 1: "Invalid API key"

**Симптоми:**
```json
{
  "error": {
    "message": "Incorrect API key provided",
    "type": "invalid_request_error"
  }
}
```

**Причини:**
- Неправильний або застарілий API ключ
- Ключ видалено в OpenAI console

**Рішення:**
1. Перейдіть на https://platform.openai.com/api-keys
2. Перевірте, чи існує ваш ключ
3. Якщо ні - створіть новий:
   - **+ Create new secret key**
   - Назва: "n8n-get-image"
   - Скопіюйте ключ
4. В n8n:
   - **Credentials** → OpenAi account → **Edit**
   - Вставте новий ключ
   - **Save**
5. Спробуйте знову

---

### Помилка 2: "Insufficient quota"

**Симптоми:**
```json
{
  "error": {
    "message": "You exceeded your current quota, please check your plan and billing details",
    "type": "insufficient_quota"
  }
}
```

**Причини:**
- Закінчилися кошти на OpenAI рахунку
- Перевищено місячний ліміт безкоштовного плану

**Рішення:**
1. Перевірте баланс:
   - https://platform.openai.com/account/billing/overview
2. Поповніть рахунок:
   - **Settings** → **Billing** → **Add payment method**
   - Мінімальна сума: $5
3. Або оновіть план:
   - Безкоштовний план: обмежений
   - Pay-as-you-go: $0.040 за зображення

**Тимчасове рішення:**
- Зачекайте до наступного місяця (якщо безкоштовний план)
- Використовуйте інший OpenAI акаунт

---

### Помилка 3: "Content policy violation"

**Симптоми:**
```json
{
  "error": {
    "message": "Your request was rejected as a result of our safety system",
    "type": "content_policy_violation"
  }
}
```

**Причини:**
- Промпт містить заборонений контент:
  - Насильство
  - NSFW контент
  - Політичні діячі
  - Захищені бренди

**Рішення:**
1. Перефразуйте промпт:
   - ❌ "Famous politician portrait"
   - ✅ "Generic business person portrait"
2. Уникайте конкретних імен та брендів
3. Використовуйте загальні описи

---

### Помилка 4: "Workflow not found" (MCP)

**Симптоми:**
```
Could not trigger workflow: Workflow with ID "v77Kcz5J6kwyROFm" not found
```

**Причини:**
- Workflow get_Image не імпортовано
- Workflow видалено або перейменовано
- Неправильний Workflow ID в Tool Node

**Рішення:**
1. Перевірте наявність workflow:
   - **Workflows** → Пошук "get_Image"
2. Якщо відсутній:
   - Імпортуйте файл `get_Image-2.json`
3. Перевірте ID:
   - Відкрийте get_Image workflow
   - URL містить ID: `https://.../workflow/v77Kcz5J6kwyROFm`
4. Оновіть Tool Node:
   - Відкрийте ноду **get_Image** (tool)
   - Параметр **Workflow ID** → **Refresh list**
   - Виберіть "get_Image" знову

---

### Помилка 5: "Webhook timeout"

**Симптоми:**
```
Workflow execution timed out after 120 seconds
```

**Причини:**
- Генерація зображення займає більше 2 хвилин
- OpenAI API повільно відповідає
- Мережеві проблеми

**Рішення:**
1. Збільште timeout:
   - **Workflow Settings** → **Execution Timeout**
   - Встановіть 300 секунд (5 хвилин)
2. Перевірте статус OpenAI:
   - https://status.openai.com/
3. Спробуйте знову через кілька хвилин

---

### Помилка 6: "Rate limit exceeded"

**Симптоми:**
```json
{
  "error": {
    "message": "Rate limit reached for requests",
    "type": "rate_limit_error"
  }
}
```

**Причини:**
- Занадто багато запитів за короткий час
- Ліміти OpenAI:
  - Free tier: 5 зображень/хвилину
  - Tier 1: 5 зображень/хвилину
  - Tier 2+: 7+ зображень/хвилину

**Рішення:**
1. Короткострокове:
   - Зачекайте 60 секунд
   - Спробуйте знову
2. Довгострокове:
   - Додайте затримку між запитами:
     ```
     Generate an image
            ↓
       Wait (30 seconds)
            ↓
       [Наступна дія]
     ```
3. Оновіть Tier на OpenAI:
   - https://platform.openai.com/docs/guides/rate-limits
   - Витратьте більше коштів для підвищення рівня

---

### Помилка 7: "Empty prompt"

**Симптоми:**
```
Generate an image: Parameter 'prompt' is required
```

**Причини:**
- Промпт не передано з попередньої ноди
- Expression `={{ $json.prompt }}` повертає undefined
- Workflow input не містить параметр `prompt`

**Рішення:**
1. Перевірте вхідні дані:
   - Клік на **When Executed by Another Workflow**
   - Перевірте INPUT
   - Має містити: `{"prompt": "..."}`
2. Перевірте expression:
   - Клік на **Generate an image**
   - Параметр Prompt: `={{ $json.prompt }}`
   - Натисніть на expression для тестування
3. Виправте батьківський workflow:
   - Переконайтеся, що передаєте `prompt` параметр

---

### Помилка 8: "MCP endpoint unreachable"

**Симптоми:**
```
Failed to connect to MCP endpoint: Connection refused
```

**Причини:**
- Workflow get_Image не активний
- Неправильний URL endpoint
- n8n instance недоступний

**Рішення:**
1. Активуйте workflow:
   - Відкрийте get_Image
   - **Active** → ON
2. Перевірте URL:
   - У MCP Server Trigger перевірте path
   - Має бути: `d32fb0e6-8cb8-4de4-9f8a-342586f34aae`
3. Перевірте доступність:
   ```bash
   curl https://vlad2025.app.n8n.cloud/mcp/d32fb0e6-8cb8-4de4-9f8a-342586f34aae
   ```
4. Перевірте firewall та CORS налаштування

---

### Помилка 9: "Image URL expired"

**Симптоми:**
- Зображення більше не відкривається
- Помилка 403 або 404 в браузері

**Причини:**
- URL дійсний лише 2 години
- Після закінчення терміну зображення видаляється

**Рішення:**
1. **Превентивно:** Завжди зберігайте зображення відразу після генерації
2. **Якщо сталося:** Згенеруйте зображення знову
3. **Автоматизація:** Додайте ноду збереження в workflow:

```
Generate an image
       ↓
  HTTP Request (GET - завантажити файл)
       ↓
  Google Drive Upload (зберегти назавжди)
       ↓
  Return URL from Google Drive
```

---

### Помилка 10: "Model not available"

**Симптоми:**
```json
{
  "error": {
    "message": "Model gpt-image-1 is not available",
    "type": "invalid_request_error"
  }
}
```

**Причини:**
- Неправильна назва моделі
- Модель застаріла або видалена
- Регіональні обмеження

**Рішення:**
1. Оновіть модель:
   - Відкрийте **Generate an image**
   - Параметр **Model** → Виберіть:
     - `dall-e-3` (рекомендовано)
     - `dall-e-2` (старіша версія)
2. Перевірте доступні моделі:
   - https://platform.openai.com/docs/models
3. Регіональні обмеження:
   - Деякі моделі недоступні в певних країнах
   - Використовуйте VPN якщо потрібно

---

## 9. Розширені налаштування

### 9.1 Покращення якості зображень

**Додайте параметри в Generate an image node:**

```json
{
  "model": "dall-e-3",
  "prompt": "={{ $json.prompt }}",
  "quality": "hd",           // Висока якість (дорожче)
  "size": "1792x1024",       // Горизонтальний формат
  "style": "vivid"           // Яскраві кольори
}
```

**Доступні опції:**

**Quality:**
- `standard` - стандартна якість ($0.040)
- `hd` - висока якість ($0.080)

**Size:**
- `1024x1024` - квадрат
- `1792x1024` - горизонтальний
- `1024x1792` - вертикальний

**Style:**
- `vivid` - яскраві, драматичні кольори
- `natural` - природні, приглушені тони

### 9.2 Додавання автоматичного збереження

**Додайте після Generate an image:**

```
Generate an image
       ↓
  HTTP Request
    - Method: GET
    - URL: {{ $json.url }}
    - Response Format: File
       ↓
  Google Drive
    - Operation: Upload
    - File: {{ $binary.data }}
    - Folder: /n8n-images/
    - Name: img-{{ $now.format('YYYY-MM-DD-HHmmss') }}.png
       ↓
  Set
    - permanent_url: {{ $json.webViewLink }}
```

### 9.3 Логування генерацій

**Додайте Google Sheets logging:**

```
Generate an image
       ↓
  Google Sheets (Append)
    - Sheet: image_log
    - Columns:
      - timestamp: {{ $now }}
      - prompt: {{ $json.prompt }}
      - url: {{ $json.url }}
      - revised_prompt: {{ $json.revised_prompt }}
```

---

## 10. FAQ (Часті питання)

**Q1: Скільки коштує генерація одного зображення?**
A: DALL-E 3: $0.040 (standard) або $0.080 (HD)

**Q2: Як довго дійсний URL зображення?**
A: 2 години. Після цього потрібно зберігати локально.

**Q3: Чи можна генерувати зображення українською мовою?**
A: Так! DALL-E 3 підтримує українські промпти. Або використовуйте $fromAI для автоматичного перекладу.

**Q4: Чи можу я використовувати згенеровані зображення комерційно?**
A: Так, згідно з політикою OpenAI ви володієте згенерованими зображеннями.

**Q5: Як збільшити швидкість генерації?**
A: Швидкість залежить від OpenAI (5-15 сек). Неможливо прискорити.

**Q6: Чи можна генерувати кілька зображень одночасно?**
A: Так, використовуйте Loop Over Items або Split In Batches.

**Q7: Що робити, якщо зображення не відповідає промпту?**
A: Покращте промпт: додайте деталі, стиль, освітлення, композицію.

**Q8: Чи безпечно зберігати API ключ в n8n?**
A: Так, credentials зашифровані. Але не діліться workflow файлами з іншими.

---

**Версія документації:** 1.0
**Дата оновлення:** 29 жовтня 2024
**Автор:** Claude Code AI Assistant
