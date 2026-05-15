# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Apex AI is an AI-powered lead generation and marketing chatbot. The stack is **Node.js + Express + Anthropic Claude SDK** — note that the README.md references Python/Flask, but `package.json` defines the actual runtime.

## Commands

```bash
# Install dependencies
npm install

# Start production server
npm start           # runs: node server.js

# Start development server (auto-restarts on file changes)
npm run dev         # runs: nodemon server.js
```

## Architecture

The intended entry point is `server.js` (does not yet exist — needs to be created). The application is a Node.js HTTP server built on Express.

**Core dependencies:**
- `express` — HTTP server and routing
- `@anthropic-ai/sdk` — Claude API client for AI chat/lead-gen features
- `cors` — Cross-origin resource sharing middleware
- `dotenv` — Environment variable loading from `.env`

## Environment Setup

Create a `.env` file in the project root. At minimum it will need:
```
ANTHROPIC_API_KEY=your_key_here
```

## Key Conventions

- Entry point must be `server.js` at the repo root (required by `package.json` `"main"` field and `start` script)
- Load environment variables at the top of `server.js` via `require('dotenv').config()`
- The Anthropic SDK client should be initialized once and reused, not instantiated per-request
