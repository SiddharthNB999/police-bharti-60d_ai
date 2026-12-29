# Security Policy

## Client-Side API Key Safety

Because **SHADOW** is hosted as a static site on GitHub Pages, no secret API keys are stored in the repository source code.

- **Never** hardcode a Gemini API key into `index.html`, `sw.js`, or any committed file.
- **Recommended Production Setup:** Route online AI requests through a serverless proxy (e.g., Cloudflare Worker, Vercel Serverless Function, or Render backend) with rate limiting and input validation.
- **Offline Fallback:** If no backend proxy is configured or the device is offline, SHADOW automatically runs its deterministic local coach engine with zero external requests.
- **Exports:** JSON backups exclude any API keys or endpoint credentials.

## Reporting a Vulnerability

If you discover a bug or security issue, please open a GitHub Issue with steps to reproduce it.
