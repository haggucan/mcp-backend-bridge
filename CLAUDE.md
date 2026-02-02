# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

MCP Backend Bridge is a Model Context Protocol (MCP) server that acts as a secure bridge between AI assistants (like Claude) and PostgreSQL databases. It exposes database functionality as tools that LLMs can safely call via JSON-RPC over stdio.

## Build & Run Commands

```bash
npm run build    # Compile TypeScript (src/ → dist/)
npm start        # Run compiled MCP server (node dist/index.js)
```

No test suite exists yet — `npm test` is a placeholder.

## Architecture

Single-file MCP server (`src/index.ts`) with these layers:

1. **MCP Server** — Uses `@modelcontextprotocol/sdk` Server class with StdioServerTransport for communication with Claude Desktop
2. **Tool Definitions** — Two tools exposed to AI clients:
   - `query_database` — Execute validated SELECT queries, returns JSON results
   - `get_schema` — Returns all tables/columns from `information_schema.columns`
3. **SQL Guardrails** — `validateQuery()` blocks dangerous operations (DROP, DELETE, TRUNCATE, ALTER, UPDATE, INSERT, comment injection, query stacking) before any query reaches PostgreSQL
4. **Database Layer** — `pg` Pool connecting to PostgreSQL, configured via environment variables

Communication flow: Claude → stdio (JSON-RPC 2.0) → MCP Server → SQL Validator → PostgreSQL Pool → Database

## Key Conventions

- Server logs to **stderr** (not stdout) so logs don't interfere with the JSON-RPC protocol on stdout
- Database connection uses env vars: `DB_USER`, `DB_HOST`, `DB_NAME`, `DB_PASSWORD`, `DB_PORT`
- TypeScript strict mode is enabled — no implicit `any` types
- Input validation uses Zod schemas
- Target is ES2022 with Node16 module resolution
