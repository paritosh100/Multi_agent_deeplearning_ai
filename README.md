# Multi-Agents AI - CrewAI Project

A Coursera course project demonstrating multi-agent AI systems using CrewAI framework. This repository contains three lessons covering different aspects of agent orchestration and external integrations.

## Project Structure

This repository contains three Jupyter notebook lessons:

- **L1: Automated Project Planning, Estimation, and Allocation** - Basic multi-agent setup with project planning capabilities
- **L2: External Integration: Project Progress Report** - Integration with Trello API to generate automated project progress reports
- **L3: Agentic Sales Pipeline** - Advanced agent orchestration for sales pipeline management

## Features

- Multi-agent AI orchestration using CrewAI
- External API integrations (Trello)
- Custom tools for data fetching and analysis
- Automated report generation
- Cost tracking and usage metrics

## Setup Instructions

### Prerequisites

- Python 3.9+
- Jupyter Notebook or JupyterLab
- Access to OpenAI API
- (Optional) Trello API credentials for L2 lesson

### Installation

1. Clone this repository:
```bash
git clone <repository-url>
cd multi_agents_ai
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Create a `.env` file in the project root with your API keys:
```env
# OpenAI API Configuration
OPENAI_API_KEY=your_openai_api_key_here
OPENAI_MODEL_NAME=gpt-4o-mini

# Trello API Configuration (for L2)
TRELLO_API_KEY=your_trello_api_key_here
TRELLO_API_TOKEN=your_trello_api_token_here
TRELLO_BOARD_ID=your_trello_board_id_here
DLAI_TRELLO_BASE_URL=https://api.trello.com
```

4. Start Jupyter Notebook:
```bash
jupyter notebook
```

## Configuration Files

The project uses YAML configuration files in the `config/` directory:

- `agents.yaml` / `agents_l1.yaml` - Agent definitions (roles, goals, backstories)
- `tasks.yaml` / `tasks_l1.yaml` - Task definitions and expected outputs
- Additional configuration files for specialized agents in L3

## Usage

Each lesson (L1, L2, L3) is a self-contained Jupyter notebook. Follow the cells in order to:

1. Set up the environment
2. Load configuration files
3. Create custom tools (where applicable)
4. Define agents and tasks
5. Create and run the crew
6. View results and metrics

## Environment Variables

| Variable | Description | Required For |
|----------|-------------|--------------|
| `OPENAI_API_KEY` | Your OpenAI API key | All lessons |
| `OPENAI_MODEL_NAME` | OpenAI model to use (default: gpt-4o-mini) | All lessons |
| `TRELLO_API_KEY` | Trello API key | L2 only |
| `TRELLO_API_TOKEN` | Trello API token | L2 only |
| `TRELLO_BOARD_ID` | Trello board ID | L2 only |

## Dependencies

- `crewai` - Multi-agent AI framework
- `crewai_tools` - Additional tools for CrewAI
- `python-dotenv` - Environment variable management
- `pyyaml` - YAML configuration parsing

## Notes

- The `.env` file is not tracked in git for security reasons. Create your own `.env` file using the format above.
- Jupyter notebook checkpoints (`.ipynb_checkpoints/`) are automatically ignored.
- Python cache files (`__pycache__/`) are automatically ignored.

## License

This is an educational project for a Coursera course.

