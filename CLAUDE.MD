# Open Custom GPT - Project Documentation

## Project Overview

Open Custom GPT is a no-code platform for building Custom GPT using OpenAI's Assistant API. It provides a user-friendly solution to quickly setup a custom GPT and embed it on your site.

**Key Features:**
- Fast and efficient GPT setup
- Self-hosted and secure
- Open source
- Share/Embed functionality
- Monetization capabilities

## Tech Stack

- **Framework**: Next.js 14.0.3 (App Router)
- **Runtime**: Node.js v18+
- **AI**: OpenAI API (Assistant API v4.20.0)
- **Styling**: Tailwind CSS
- **State Management**: React Context API
- **Data Storage**: JSON file-based (db.json)

## Project Structure

```
Open-Custom-GPT/
├── app/
│   ├── api/                    # API routes
│   │   ├── assistant/         # Assistant management endpoints
│   │   ├── storeID/           # ID storage endpoints
│   │   └── route.js           # Main API route
│   ├── create/[assistantId]/  # Assistant creation pages
│   ├── embed/[assistantId]/   # Embedding pages
│   ├── layout.js              # Root layout
│   ├── page.js                # Home page
│   └── globals.css            # Global styles
├── components/
│   └── MainComponent.js       # Context provider for API key
├── public/                    # Static assets
├── db.json                    # Data storage
└── package.json               # Dependencies
```

## Architecture

### Data Flow
1. User provides OpenAI API key (stored in React Context)
2. Assistant configurations are stored in `db.json`
3. API routes handle CRUD operations for assistants
4. Dynamic routes enable creation and embedding of assistants

### Key Components

**MainComponent.js** (`/components/MainComponent.js`)
- Provides KeyContext for sharing OpenAI API key across the app
- Wraps the entire application

**API Routes** (`/app/api/`)
- `assistant/route.js`: Stores assistant configurations in db.json
- `storeID/route.js`: Manages assistant IDs
- File-based storage using Node.js fs/promises

### State Management
- Uses React Context API (KeyContext) for API key management
- Simple, lightweight approach suitable for the app's scope

## Environment Setup

### Required Environment Variables
- OpenAI API Key (provided by user at runtime, not stored in .env)

### Local Development

```bash
# Install dependencies
npm install

# Build the project
npm run build

# Run development server
npm run dev

# Visit http://localhost:3000
```

### Minimum Requirements
- Node.js v18 or higher
- OpenAI API Key

## Converting Existing Custom GPT

To migrate an existing Custom GPT:
1. Copy instructions from Configure Tab
2. Paste into Open Custom GPT instructions section
3. Enable Code Interpreter, DALL·E, or File retrieval as needed
4. Upload any files from original Custom GPT
5. Setup custom functions

## Hosted Version

Available at: https://customgpt.thesamur.ai/

## Development Notes

### Adding New Features
- API routes follow Next.js App Router conventions
- Use Server Components by default, mark Client Components with 'use client'
- State management via Context API in MainComponent

### Data Persistence
- Currently uses `db.json` for simple file-based storage
- Located at project root
- Structure: `{ "assistants": { "id": {...} } }`

### Styling
- Tailwind CSS configuration in `tailwind.config.js`
- Global styles in `app/globals.css`
- PostCSS configured for autoprefixer

## Contributing

- [Open Issues](https://github.com/SamurAIGPT/Open-Custom-GPT/issues)
- [Open Pull Requests](https://github.com/SamurAIGPT/Open-Custom-GPT/pulls)
- Discord Community: https://discord.gg/3sbpBxVZyH

## License

MIT License - See LICENSE file for details
