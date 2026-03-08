# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in this project, please report it responsibly.

**Do not open a public issue.** Instead, contact the maintainer directly:

- **Email:** yourfiyan@proton.me

### What to include

- A description of the vulnerability
- Steps to reproduce
- Potential impact

### Response time

You can expect an initial response within **48 hours**. Fixes for confirmed vulnerabilities will be prioritized.

## Security Considerations

This project handles:

- **API keys** — Google Gemini API keys are loaded from `.env` files and should never be committed to version control.
- **User input** — Customer queries are passed to the AI model. Input validation is applied to prevent injection.
- **REST API** — The FastAPI server is intended for local development/demo use. For production deployments, add authentication and rate limiting.

### Best Practices

- Never commit `.env` files containing real API keys
- Use `.env.example` as a template (already provided)
- Run the API server behind a reverse proxy in production
- Keep dependencies updated (`pip install --upgrade -r requirements.txt`)
