# Hello Flow

A multi agent AI workflow built with crewAI. The project uses a flow structure to coordinate agents and tasks.

## Technology Stack
- Python 3.10 to 3.12
- crewAI
- UV for dependency management

## Setup
Install UV if it is not already available:

```bash
pip install uv
```

Install the project dependencies from the repository directory:

```bash
uv sync
```

Add any required API credentials to a local `.env` file. Keep keys and other secrets out of version control.

## Run
Start the crew using the project command:

```bash
crewai run
```

The agent roles, tasks, and flow logic are defined in the project source and configuration files.
