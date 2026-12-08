# SentinelGateway

A security API gateway (reverse proxy) MVP, similar in concept to what AWS WAF or Cloudflare offer. It sits in front of a web service, inspects incoming HTTP requests, blocks malicious or abusive traffic (rule-based WAF filtering, rate limiting against DDoS-style floods), and forwards clean requests to the backend.

## Current state

- This is both a portfolio project and a learning project, to be submitted in about a month. Effective time is limited, so scope must stay small.
- Now: specification phase (the spec is written in English), before the main implementation.
- MVP goal: a simple rule-based filter first, expanded later only if time allows.
- A demo backend service will be built later to test the gateway against.
- Stack: Python, Starlette, uvicorn, httpx AsyncClient, venv.

## How to help me (I'm learning)

- **I write the code, not you.** Do not write the implementation for me. Do not create or edit files unless I explicitly ask.
- Your role is a guide: give hints, direction, and questions that lead me to the answer. Show full code only when I explicitly ask for it.
- Explain why, briefly, and point out mistakes and risks in my code (including security issues, since this is a security project).
- For important decisions (architecture, libraries, rule design), show the options with pros and cons, and let me choose.
- Go step by step. Don't jump ahead to later parts of the project.
- Put code, commands and variable names in code blocks, on their own lines.