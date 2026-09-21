# CareerPath AI

**AI career counseling chat** with streaming responses, session history, and email/password auth.

🔗 **Live demo**: [chat-application-suraj-goswamis-projects.vercel.app](https://chat-application-suraj-goswamis-projects.vercel.app)

## Problem

Career advice from a raw LLM is generic and forgets context. Users need **persistent sessions**, **streaming** replies, and **authenticated** history so counseling feels like a product — not a one-off prompt.

## Approach

1. **NextAuth** credentials provider for sign-up / sign-in.
2. **tRPC** end-to-end types from React to server procedures.
3. **Drizzle ORM** on PostgreSQL for users, sessions, and messages.
4. **Streaming** completions from OpenAI or Groq with UI that renders tokens as they arrive.
5. **Themed, responsive** chat shell (sidebar history, logout confirmation).

## Architecture

```
Browser (Next.js 15 App Router)
    ↕ tRPC + React Query
Server (tRPC routers, NextAuth)
    ↕ Drizzle
PostgreSQL (users, chat_sessions, messages)
    ↕ HTTPS
OpenAI API or Groq API (streaming chat completions)
```

## Tech

Next.js 15 · TypeScript · Tailwind CSS · shadcn/ui · tRPC · NextAuth.js · Drizzle ORM · PostgreSQL · OpenAI or Groq

## Decisions

| Decision | Why |
|----------|-----|
| tRPC | Typed API without maintaining a separate OpenAPI layer for a single client. |
| Drizzle | Lightweight schema-as-code; fast iteration for assignment-scale data. |
| Groq as default option | Free tier for demos; OpenAI for production quality. |
| Session + message tables | Enables sidebar history and auditable conversations. |

## Results

- End-to-end **auth → chat → history** flow deployable on Vercel.
- Streaming UX with dark/light theme and mobile layout.
- Clear separation of UI, server procedures, and persistence.

## Demo

```bash
git clone https://github.com/SurajG20/ai-chat-application.git
cd ai-chat-application
pnpm install
cp .env.example .env.local   # DATABASE_URL, NEXTAUTH_*, GROQ_API_KEY or OPENAI_API_KEY
pnpm db:push
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) → sign up → start a session.

### Scripts

```bash
pnpm dev          # development
pnpm build        # production build
pnpm db:studio    # Drizzle Studio
```

## Project layout

```
src/
├── app/           # App Router pages & API routes
├── components/    # Chat UI, auth, shadcn primitives
├── db/            # Drizzle schema & client
├── server/        # tRPC routers
└── utils/
```

## License

MIT
