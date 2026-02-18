# LogistHaul - Product Requirements Document

## Original Problem Statement
MoltBot installation via automated install script with LLM key integration. User requested the app be branded as "LogistHaul".

## Architecture
- **Backend**: FastAPI (Python) on port 8001
- **Frontend**: React (CRA with CRACO) on port 3000
- **Database**: MongoDB
- **Auth**: Emergent-managed Google Auth
- **LLM Key**: Emergent Universal Key (sk-emergent-709A...)
- **Gateway**: Clawdbot gateway for LLM provider proxying

## User Personas
- App owner/admin who configures LLM provider and manages the instance
- Single-user private instance with Google sign-in

## Core Requirements
- Google authentication with instance locking (first user becomes owner)
- LLM provider selection (Emergent/Anthropic/OpenAI)
- Gateway start/stop management
- Control UI access with WebSocket proxying

## What's Been Implemented (Jan 31, 2026)
- MoltBot install script executed successfully with Emergent LLM key
- Full app branding updated from "OpenClaw" to "LogistHaul" across frontend
- Backend API root message updated to "LogistHaul Hosting API"
- All services running: backend, frontend, MongoDB
- Testing passed at 98% overall (backend 95%, frontend 100%)

## Prioritized Backlog
- P2: Internal class/route naming cleanup (OpenClaw -> LogistHaul in backend code)
- P2: Add dedicated /api/health endpoint
- P2: Custom LogistHaul icon/logo to replace OpenClaw icon

## Next Tasks
- User can sign in with Google and test full flow
- Configure LLM provider and start the Control UI
- Reference tutorial: https://emergent.sh/tutorial/moltbot-on-emergent
