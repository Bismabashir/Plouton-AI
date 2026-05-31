# Plouton AI

An AI-powered browser automation platform that converts natural language instructions 
into browser automation steps. Built with a NestJS microservices backend, FastAPI AI 
service, and Playwright for browser control.

> This repository documents the architecture and features of Plouton AI. 
> Source code is private (NDA).

## What It Does

Users type natural language commands and Plouton AI automatically executes them 
in a real browser — no manual scripting needed. The platform streams a live view 
of the browser session in real-time via WebRTC.

## Architecture

```
Client
  └── Gateway Service (NestJS)
        ├── Auth Service
        ├── Automation Orchestrator
        └── Browser Service
              └── AI Service (FastAPI)
```

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| Backend | NestJS, TypeScript, Microservices |
| AI Service | FastAPI, Python, OpenAI GPT-4, Anthropic Claude |
| Browser Automation | Playwright |
| Live Streaming | WebRTC |
| Database | PostgreSQL, Redis |
| Auth | JWT, Passport |
| Task Queue | Bull (Redis-based) |
| Package Manager | pnpm |

## Key Features

- Natural language to browser automation step conversion
- Real-time browser streaming via WebRTC
- Multi-LLM support (OpenAI GPT-4 and Anthropic Claude)
- JWT-based authentication and user management
- Browser pool management for concurrent sessions
- Screenshot and video capture
- WebSocket-based real-time communication

## Services Overview

**Gateway** — Unified entry point for all client requests. Handles routing, 
load balancing, and WebSocket connections on port 3000.

**Auth Service** — User registration, login, and JWT authentication on port 3001.

**Automation Orchestrator** — Receives chat messages, calls the AI service to 
convert them into automation steps, and manages browser sessions.

**Browser Service** — Controls Playwright browser instances, manages a browser 
pool for concurrent users, and streams live sessions via WebRTC.

**AI Service (FastAPI)** — Integrates with OpenAI and Anthropic APIs to convert 
natural language into structured automation steps and analyze web pages.
