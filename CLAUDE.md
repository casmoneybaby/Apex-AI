# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Apex AI is an AI-powered lead generation and marketing chatbot built with Node.js, Express, and the Anthropic Claude SDK (`@anthropic-ai/sdk`). The project is in early-stage development — `server.js` (the main entry point) does not yet exist and needs to be created.

## Development Commands

```bash
# Install dependencies
npm install

# Run in development mode (auto-restarts on file changes via nodemon)
npm run dev

# Run in production mode
npm start
```

There are no test or lint scripts configured. Both commands invoke `server.js` as the entry point.

## Architecture

The intended stack is:
- **Runtime**: Node.js
- **HTTP framework**: Express (`express`, `cors`)
- **AI integration**: Anthropic Claude SDK (`@anthropic-ai/sdk`)
- **Config**: `dotenv` for environment variables

The application is structured as a single Express server (`server.js`) that exposes API routes, calls the Anthropic API, and serves the chatbot interface. All configuration (API keys, ports, model selection) is expected via a `.env` file.

## Environment Setup

Create a `.env` file in the project root. At minimum it will need:
- `ANTHROPIC_API_KEY` — your Anthropic API key
- Any port or model configuration used in `server.js`

## Key Constraints

- The `README.md` references Python/Flask, but the actual project is Node.js/Express — ignore those README instructions.
- `server.js` is the sole entry point; do not introduce a `src/` structure or build step unless the project explicitly requires one.
