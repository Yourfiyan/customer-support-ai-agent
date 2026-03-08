# Contributing to Customer Support AI Agent

Thanks for your interest in contributing!

## How to Contribute

1. **Fork** this repository
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/<your-username>/customer-support-ai-agent.git
   cd customer-support-ai-agent
   ```
3. **Set up the environment:**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # or .\.venv\Scripts\Activate.ps1 on Windows
   pip install -r requirements.txt
   cp .env.example .env
   # Add your Google API key to .env
   ```
4. **Create a branch** for your changes:
   ```bash
   git checkout -b feature/your-feature-name
   ```
5. **Make your changes** and test them
6. **Commit** with a clear message:
   ```bash
   git commit -m "Add: brief description of change"
   ```
7. **Push** to your fork and **open a Pull Request**

## Development Guidelines

- Follow existing code patterns and naming conventions
- Test agent interactions before submitting changes
- Do not commit `.env` files or API keys
- Update documentation if your change affects usage

## Areas for Contribution

- Additional agent types (e.g., sentiment analysis agent)
- More FAQ categories and entries
- Improved validation logic
- Test coverage
- Documentation improvements

## Bug Reports

Open an issue with:
- What you expected to happen
- What actually happened
- Steps to reproduce
- Python version and OS
