<a href="https://github.com/amit92u/ortix">
  <img alt="Ortix" src="app/(chat)/opengraph-image.png">
  <h1 align="center">Ortix</h1>
</a>

<p align="center">
  Ortix is an AI-powered conversational assistant and interactive workspace built with Next.js and the AI SDK.
</p>

<p align="center">
  <a href="#features"><strong>Features</strong></a> ·
  <a href="#model-providers"><strong>Model Providers</strong></a> ·
  <a href="#interactive-artifacts"><strong>Interactive Artifacts</strong></a> ·
  <a href="#running-locally"><strong>Running Locally</strong></a>
</p>
<br/>

## Features

- **[Next.js](https://nextjs.org) App Router**
  - React Server Components (RSCs) and Server Actions for fast navigation and rendering
  - Streaming responses and resumable chat streams
- **[AI SDK](https://ai-sdk.dev/docs/introduction)**
  - Unified API for generating text, structured outputs, and tool calls with LLMs
  - Dynamic chat hooks and generative UI components
  - Multi-provider model selection (OpenAI, Anthropic, Google, DeepSeek, Mistral, Moonshot, xAI)
- **Interactive Artifacts**
  - Side-by-side canvas for creating, editing, and diffing documents, executable Python/code scripts, spreadsheets, and images
- **[shadcn/ui](https://ui.shadcn.com) & Tailwind CSS**
  - Accessible Radix UI primitives with light and dark theme support
- **Data Persistence & Auth**
  - PostgreSQL via Drizzle ORM for saving chat history, documents, and votes
  - Blob storage for file attachments
  - [Auth.js](https://authjs.dev) authentication with guest and registered user sessions

## Model Providers

Ortix uses the [Vercel AI Gateway](https://vercel.com/docs/ai-gateway) by default to access multiple AI models through a unified interface. Models are configured in [`lib/ai/models.ts`](lib/ai/models.ts).

### AI Gateway Authentication

- **Vercel deployments**: Authentication is handled automatically via OIDC tokens.
- **Self-hosted / local deployments**: Set `AI_GATEWAY_API_KEY` in your `.env.local` file.

You can also switch directly to individual providers (OpenAI, Anthropic, Google, etc.) using the [AI SDK provider ecosystem](https://ai-sdk.dev/providers/ai-sdk-providers).

## Interactive Artifacts

Ortix supports live artifacts alongside the chat conversation:

- **Code** — Syntax-highlighted editor with in-browser Python execution
- **Documents** — Rich-text editing with AI-assisted suggestions and version diffing
- **Spreadsheets** — Interactive CSV/table editing

## Running Locally

Configure the environment variables listed in [`.env.example`](.env.example) in a `.env.local` file (or `.env`):

> **Note**: Never commit your `.env` or `.env.local` file, as it contains sensitive secrets and API keys.

```bash
pnpm install
pnpm db:migrate # Setup database or apply latest migrations
pnpm dev
```

Ortix will now be running at [http://localhost:3000](http://localhost:3000).
