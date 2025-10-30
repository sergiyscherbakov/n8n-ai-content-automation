# n8n AI Content Automation

Automated content creation system using n8n workflows with OpenAI integration for web scraping, article generation, image creation, and podcast production.

## Features

- 🌐 **Web Scraping** - Apify-powered content extraction with markdown conversion
- 📝 **AI Article Generation** - GPT-5 powered content creation with context awareness
- 🖼️ **Image Generation** - DALL-E 3 integration with automatic prompt optimization
- 🎙️ **Podcast Creation** - Text-to-Speech audio generation in 50+ languages
- 📊 **Google Sheets Integration** - Automated data storage and retrieval
- 🔗 **MCP Protocol Support** - Inter-workflow communication via Model Context Protocol

## Workflows

### 1. Website Scraper
Main workflow orchestrating content creation pipeline.

**Components:**
- AI Agent with GPT-5
- Google Sheets data management
- Apify web crawler integration
- MCP client for image/audio generation

**File:** `Website scraper-2.json`

### 2. get_Image
Image generation service using DALL-E 3.

**Features:**
- MCP server endpoint
- AI-powered prompt optimization
- Horizontal/vertical format support
- 2K quality output

**File:** `get_Image-2.json`

### 3. get_podcast
Text-to-audio conversion service.

**Features:**
- 6 voice options (alloy, echo, fable, onyx, nova, shimmer)
- Multilingual support (Ukrainian, English, etc.)
- MP3 output (24kHz, 128kbps)
- Speed adjustment (0.25-4.0x)

**File:** `get_podcast.json`

## Quick Start

### Prerequisites

- n8n instance (cloud or self-hosted)
- OpenAI API key
- Google Cloud Project (for Sheets API)
- Apify account

### Installation

1. Import workflows in order:
```bash
get_podcast.json → get_Image-2.json → Website scraper-2.json
```

2. Configure credentials:
   - OpenAI API (`sk-proj-...`)
   - Google Sheets OAuth2
   - Apify OAuth2

3. Update Google Sheets IDs in nodes

4. Activate workflows (except `get_podcast`)

## Configuration

### OpenAI API
```
Platform: https://platform.openai.com/api-keys
Required for: All workflows
Models: gpt-5, dall-e-3, tts-1
```

### Google Sheets
```
Input Sheet ID: [Your cc_input sheet]
Output Sheet ID: [Your cc_output sheet]
Scopes: spreadsheets.read, spreadsheets.write
```

### Apify
```
Actor: Website Content Crawler (aYG0l9s7dbB7j3gbS)
Memory: 4096 MB
Output: Markdown format
```

## API Costs

| Service | Model | Price | Example |
|---------|-------|-------|---------|
| Chat | gpt-5 | ~$0.10/1K tokens | 800 word article ≈ $0.15 |
| Image | DALL-E 3 | $0.040/image | Standard quality |
| Image | DALL-E 3 HD | $0.080/image | High quality |
| Audio | TTS-1 | $0.015/1K chars | 5 min podcast ≈ $0.17 |
| Scraping | Apify | $0.25/1K pages | Varies by site |

**Full workflow cost:** ~$0.37 per article with image and podcast

## Usage Examples

### Generate Article with Media
```
Input: "Create article about quantum computing"

AI Agent:
1. Searches Google Sheets for relevant data
2. Generates 800-word article
3. Creates illustration via get_Image
4. Produces audio version via get_podcast

Output:
- Markdown article
- DALL-E image (URL valid 2 hours)
- MP3 podcast file
```

### Scrape Website Data
```
Input: URLs in Google Sheets cc_input

Process:
1. Read URLs from sheet
2. Launch Apify crawler
3. Extract content as markdown
4. Save to cc_output sheet

Output: Structured data in Google Sheets
```

## Workflow Architecture

```
Website Scraper (Main)
├── Chat Trigger
├── AI Agent (GPT-5)
│   ├── Google Sheets Tool (get_articles)
│   ├── MCP Client (get_Image2)
│   └── Tool Workflow (get_podcast)
├── Apify Scraper
└── Google Sheets Output

get_Image (Service)
├── MCP Server Trigger
├── Execute Workflow Trigger
└── OpenAI DALL-E Node

get_podcast (Service)
├── Execute Workflow Trigger
└── OpenAI TTS Node
```

## Documentation

Detailed Ukrainian documentation available:
- `Website_Scraper_Документація.md` - Main workflow guide
- `get_Image_Документація.md` - Image generation guide
- `get_podcast_Документація.md` - Podcast generation guide

Each includes:
- Step-by-step setup instructions
- Node configuration details
- Data flow examples
- Troubleshooting guide

## Common Issues

### "Invalid API key"
```
Solution: Regenerate key at https://platform.openai.com/api-keys
```

### "Dataset is empty" (Apify)
```
Solution: Wait for crawler completion or set waitForFinish: true
```

### "MCP endpoint unreachable"
```
Solution: Ensure get_Image workflow is active
```

### "Text too long" (Podcast)
```
Solution: Split text into 4096 character chunks
```

## Development

### Adding Custom Voices
Edit `get_podcast` → Generate audio node:
```json
{
  "voice": "nova",
  "model": "tts-1-hd",
  "speed": 1.25
}
```

### Changing Image Quality
Edit `get_Image` → Generate an image node:
```json
{
  "quality": "hd",
  "size": "1792x1024",
  "style": "vivid"
}
```

### Custom System Prompts
Edit `Website Scraper` → AI Agent → System Message

## Best Practices

- ✅ Cache scraped data in Google Sheets to avoid redundant API calls
- ✅ Save generated images immediately (2-hour URL expiration)
- ✅ Use `tts-1` for drafts, `tts-1-hd` for final versions
- ✅ Monitor execution logs regularly
- ✅ Set appropriate timeouts for long operations
- ✅ Implement error workflows for critical failures

## Tech Stack

- **n8n** - Workflow automation platform
- **OpenAI** - GPT-5, DALL-E 3, TTS-1
- **Apify** - Web scraping infrastructure
- **Google Sheets** - Data storage and caching
- **MCP Protocol** - Inter-workflow communication

## License

Free to use and modify for personal and commercial projects.

Note: API usage subject to provider terms and pricing.

## Author

Сергій Щербаков

## Links

- [n8n Documentation](https://docs.n8n.io/)
- [OpenAI API Docs](https://platform.openai.com/docs)
- [Apify Documentation](https://docs.apify.com/)
