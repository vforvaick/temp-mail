# System Architecture

## Overview
Cloudflare Temp Email is a serverless temporary email service built entirely on the Cloudflare stack.

## Components

### Frontend
- **Framework**: Vue 3 + Vite
- **Hosting**: Cloudflare Pages
- **Key Files**: `frontend/src/`
- **Deployment**: `ahmari-temp-mail.pages.dev`

### Backend
- **Runtime**: Cloudflare Workers
- **Language**: TypeScript
- **Key Files**: `worker/src/worker.ts`
- **Deployment**: `ahmari-mail.workers.dev`

### Database
- **Service**: Cloudflare D1 (SQLite)
- **Database Name**: `temp-mail-db`
- **Schema**: `db/schema.sql`

### Email Handling
- **Service**: Cloudflare Email Routing
- **Mechanism**: Catch-all rule (`*@mail.ahmari.my.id`) forwards to Worker
- **Parsing**: Rust WASM (`mail-parser-wasm`) for high performance

## Integration Flow
1. **Email Received**: Cloudflare Email Routing -> Worker (`email` trigger)
2. **Data Storage**: Worker parses email -> Stores in D1
3. **User Access**: Frontend -> Worker API (`/api/messages`) -> D1
4. **Auth**: JWT-based authentication
