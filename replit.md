# Yonder's App Suite

## Overview
A Replit Agent clone with voice communication. Agent "Alex" (orange 'A' avatar) is powered by OpenAI (via Replit AI Integrations) with persistent memory across conversations. Features real voice communication (STT + TTS), auto-saves built apps, full publishing management, secrets, logs, analytics, and includes data export/import and project cloning.

## Architecture
- **Frontend**: React + Vite + TailwindCSS + shadcn/ui, served on port 5000
- **Backend**: Express.js (TypeScript), serves API routes and the frontend
- **Database**: PostgreSQL with Drizzle ORM
- **AI**: OpenAI via Replit AI Integrations (gpt-4.1-mini for chat, gpt-4o-mini-transcribe for STT, gpt-audio for TTS)

## UI Layout (Replit Agent Clone)
- **Bottom navigation bar**: 3 tabs — Apps, Create (center), Account
- **Create screen** (home): "Hi YonderGonzalez, what do you want to make?" greeting, App tab, textarea, "Start" button. Typing prompt + Start opens Alex agent chat
- **Apps screen**: List of built apps as cards with globe icon, name, description, Preview/Edit/Publish buttons, delete. Green dot = published. Tap card body to preview, Edit opens agent chat with that conversation, Publish opens publishing panel
- **Account screen**: User profile (YG avatar, name, username), Tools section (Export Data, Import Data, Clone Project)
- **Agent chat**: Full-screen chat with back button, history, new-chat. Matches Replit Agent layout: user messages right-aligned bubbles, assistant messages left-aligned plain text, collapsible tool steps, inline app preview cards with Preview/Publish buttons, "Make, test, iterate..." input bar with mic/voice/send
- **App preview**: Full-screen iframe with back button, title bar, Edit/Publish buttons, external link button. Edit opens agent with app's conversation for iterating
- **Publishing panel**: Full-screen panel with 6 tabs (Overview, Logs, Analytics, Resources, Domains, Manage). Publish to Web (instant live URL), Send to Replit (download zip), secrets CRUD, security scan, domain management, visibility toggle, danger zone (delete app)
- **Navigation**: Stack-based back navigation — every screen push remembers the previous screen, back always returns to exactly where you came from

## Key Features
- **Voice Communication**: Real OpenAI-powered STT (mic button records → transcribes via server) and TTS (Alex speaks responses). Toggle voice on/off with speaker icon
- **Persistent Memory**: Alex remembers all past conversations and apps via system prompt injection
- **Auto App Detection**: When Alex generates code with write actions, the app is auto-saved
- **Publishing**: Full Replit-style publishing with publish/republish/unpublish, domain management, visibility (public/private), security scanning
- **Secrets Management**: Add/delete environment secrets per app (stored masked in UI)
- **Logs**: Activity logging for all app events (publish, unpublish, preview access, settings changes, security scans)
- **Analytics**: View counts, publish counts, 7-day view chart, last published time
- **Conversation History**: History button shows past conversations, load/delete support
- **Import/Export**: Export all data (conversations, messages, apps, secrets) as zip; import from zip with DB transaction
- **Clone Project**: Download entire project source as zip (excludes node_modules, .git, .env*)

## Key Files
- `client/src/pages/Home.tsx` — Main layout: bottom nav, Create/Apps/Account screens, app preview, publishing screen routing
- `client/src/components/AlexAgent.tsx` — Alex chat with streaming, voice recording/playback, tool steps, history
- `client/src/components/AppPublishing.tsx` — Full publishing panel: 6 tabs, publish/unpublish, secrets, logs, analytics, resources, domains, manage
- `server/routes.ts` — All API endpoints: apps CRUD, publishing, secrets, logs, analytics, security scan, voice, import/export, clone
- `server/db.ts` — Drizzle database connection
- `server/replit_integrations/chat/routes.ts` — Streaming chat API with memory injection, app detection
- `server/replit_integrations/chat/storage.ts` — Chat persistence (conversations + messages)
- `server/replit_integrations/audio/client.ts` — OpenAI audio client (STT, TTS, format conversion)
- `shared/schema.ts` — Drizzle schema (users, conversations, messages, apps, app_secrets, app_logs)

## Database Schema
- `users` — id (varchar/uuid), username, password
- `conversations` — id (serial), title, created_at
- `messages` — id (serial), conversation_id (FK), role, content, created_at
- `apps` — id (serial), name, description, conversation_id (FK nullable), status, published (bool), published_at (timestamp), visibility (text), domain (text), html_content (text), created_at
- `app_secrets` — id (serial), app_id (FK), key, value, created_at
- `app_logs` — id (serial), app_id (FK), level, message, created_at

## API Endpoints
- `GET /api/conversations` — List all conversations
- `POST /api/conversations` — Create new conversation
- `GET /api/conversations/:id` — Get conversation with messages
- `DELETE /api/conversations/:id` — Delete conversation
- `POST /api/conversations/:id/messages` — Send message, get streaming AI response (SSE)
- `GET /api/apps` — List all apps
- `GET /api/apps/:id` — Get single app
- `POST /api/apps` — Create new app
- `PATCH /api/apps/:id` — Update app settings (name, description, visibility, domain)
- `DELETE /api/apps/:id` — Delete app
- `GET /api/apps/:id/preview` — Serve app HTML preview
- `POST /api/apps/:id/publish` — Publish app (validates HTML exists)
- `POST /api/apps/:id/republish` — Republish with latest content
- `POST /api/apps/:id/unpublish` — Unpublish app
- `GET /api/published/:domain` — Serve published app by domain (enforces visibility)
- `GET /api/apps/:id/secrets` — List secrets (masked values)
- `POST /api/apps/:id/secrets` — Add secret
- `DELETE /api/apps/:id/secrets/:secretId` — Delete secret
- `GET /api/apps/:id/logs` — Get app activity logs
- `GET /api/apps/:id/analytics` — Get analytics (views, publishes, 7-day chart)
- `POST /api/apps/:id/security-scan` — Run security scan
- `POST /api/voice/transcribe` — STT: audio blob → text
- `POST /api/voice/speak` — TTS: text → PCM16 audio stream
- `GET /api/export` — Download all data as zip
- `POST /api/import` — Upload zip to import data
- `GET /api/clone` — Download project source as zip

## Environment Variables
- `DATABASE_URL` — PostgreSQL connection string (auto-set)
- `AI_INTEGRATIONS_OPENAI_API_KEY` — OpenAI API key (auto-injected)
- `AI_INTEGRATIONS_OPENAI_BASE_URL` — OpenAI base URL (auto-injected)

## Design
- Dark theme: bg `#0d1117`, borders `#21262d`, text `#e6edf3`, muted `#484f58`, accent `#f26207`
- Alex avatar: orange `#f26207` rounded square with "A"
- User avatar: green `#238636` circle with "YG"
- Published indicator: green dot `#3fb950`
- Sandboxed iframe for app previews (allow-scripts allow-forms allow-popups)

## Commands
- `npm run dev` — Start development server
- `npm run db:push` — Push schema to database
- `npm run build` — Build for production
