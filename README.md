# Areal - Personal AI Trading Assistant

Areal is a personal AI-powered trading assistant built with LangChain and LangGraph. It leverages large language models to help analyze market data, generate trading insights, and automate trading workflows.

## Features

- AI-powered market analysis using LangChain
- Agent-based trading workflows with LangGraph
- Support for multiple LLM providers
- Environment-based configuration

## Requirements

- Python 3.14+
- [uv](https://github.com/astral-sh/uv) (package manager)

## Installation

1. Install uv (if not already installed):

   ```bash
   # macOS / Linux
   curl -LsSf https://astral.sh/uv/install.sh | sh

   # Windows (PowerShell)
   powershell -ExecutionPolicy Bypass -Command "irm https://astral.sh/uv/install.ps1 | iex"
   ```

2. Clone the repository and install dependencies:

   ```bash
   cd areal-trading-assistant
   uv sync
   ```

## Configuration

1. Copy the example environment file:

   ```bash
   cp .env.example .env
   ```

2. Edit `.env` and add your API keys and configuration settings.

## Running the Project

Activate the virtual environment and run:

```bash
uv run python src/main.py
```

Or use uv to execute any script:

```bash
uv run python your_script.py
```

## Development

To add new dependencies:

```bash
uv add <package>
```

To update dependencies:

```bash
uv sync --upgrade
```