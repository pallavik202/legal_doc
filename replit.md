# Workspace

## Overview

Vani-Kanoon — The Legal Bridge. An AI-powered legal assistant for rural India built as a pnpm workspace monorepo using TypeScript.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **AI**: Replit AI Integrations (OpenAI) — no user API key required
- **Frontend**: React + Vite + TailwindCSS + shadcn/ui

## Features

1. **Voice Assistant** — Speak a legal question, get an AI answer read back in your language
   - Speech-to-text via OpenAI transcription
   - Text-to-speech via OpenAI TTS
   - Streaming AI responses via SSE
2. **Voice Recorder** — Integrated in Voice Assistant page (hold-to-speak)
3. **Legal Document Translator** — Paste or upload text, get plain-language explanation in chosen language
4. **Government Scheme Recommender** — Describe yourself or paste document text, AI recommends eligible government schemes with "You are eligible!" badges
5. Multi-language support: Hindi, Marathi, English, Bengali, Tamil, Telugu, Gujarati, Punjabi
6. Low-bandwidth friendly — text-first design, minimal assets

## Structure

```text
artifacts-monorepo/
├── artifacts/              # Deployable applications
│   ├── api-server/         # Express API server
│   └── vani-kanoon/        # React + Vite frontend (served at /)
├── lib/                    # Shared libraries
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   ├── db/                 # Drizzle ORM schema + DB connection
│   ├── integrations-openai-ai-server/   # Server-side OpenAI helpers (audio, image, batch)
│   └── integrations-openai-ai-react/   # Client-side React hooks for voice
├── scripts/                # Utility scripts
├── pnpm-workspace.yaml
├── tsconfig.base.json
├── tsconfig.json
└── package.json
```

## API Routes

### Legal
- `POST /api/legal/analyze-document` — Analyze legal doc text, return simplified summary + key points
- `POST /api/legal/scheme-recommendations` — Recommend government schemes based on user profile/documents
- `POST /api/legal/transcribe` — Speech-to-text (base64 audio → text)
- `POST /api/legal/text-to-speech` — Text-to-speech (text → base64 MP3)

### OpenAI Conversations
- `GET /api/openai/conversations` — List all conversations
- `POST /api/openai/conversations` — Create conversation
- `GET /api/openai/conversations/:id` — Get conversation with messages
- `DELETE /api/openai/conversations/:id` — Delete conversation
- `GET /api/openai/conversations/:id/messages` — List messages
- `POST /api/openai/conversations/:id/messages` — Send message (SSE stream)
- `POST /api/openai/conversations/:id/voice-messages` — Send voice message (SSE stream)

## DB Schema

- `conversations` table — id, title, createdAt
- `messages` table — id, conversationId, role, content, createdAt

## TypeScript & Composite Projects

Every package extends `tsconfig.base.json` which sets `composite: true`. The root `tsconfig.json` lists all packages as project references.

## Key Commands

- `pnpm --filter @workspace/api-server run dev` — run the API server
- `pnpm --filter @workspace/vani-kanoon run dev` — run the frontend
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API client from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes
