# CLAUDE.md

## Project Overview

This is a Python project repository. It is currently in its initial setup phase.

## Development Setup

### Prerequisites

- Python 3.10+
- pip (or uv/poetry if adopted later)

### Getting Started

```bash
# Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate

# Install dependencies (once pyproject.toml is configured)
pip install -e ".[dev]"
```

## Project Structure

```
python/
├── CLAUDE.md          # This file — AI assistant guidance
├── src/               # Source code (use src layout)
│   └── <package>/     # Main package directory
├── tests/             # Test files
├── pyproject.toml     # Project metadata and dependencies
└── README.md          # Project documentation
```

## Commands

```bash
# Run tests
pytest

# Run tests with coverage
pytest --cov

# Lint
ruff check .

# Format
ruff format .

# Type check
mypy src/
```

## Code Conventions

- **Style**: Follow PEP 8. Use `ruff` for linting and formatting.
- **Type hints**: Use type annotations on all public functions and methods.
- **Imports**: Use absolute imports. Group into stdlib, third-party, and local sections.
- **Naming**: snake_case for functions/variables, PascalCase for classes, UPPER_SNAKE_CASE for constants.
- **Docstrings**: Use Google-style docstrings for public APIs.
- **Testing**: Use `pytest`. Place tests in `tests/` mirroring the `src/` structure. Prefix test files with `test_`.

## Git Workflow

- Create feature branches from `main`
- Write clear, descriptive commit messages
- Keep commits focused and atomic

## AI Assistant Guidelines

- Read existing code before making changes
- Run tests after making modifications
- Follow existing patterns and conventions in the codebase
- Do not add unnecessary dependencies
- Keep changes minimal and focused on the task at hand
