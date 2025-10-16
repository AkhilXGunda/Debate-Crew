# Debate Crew

An AI-powered debate system that uses multiple agents to present arguments for and against a given motion, then judges the winner based on the quality of arguments presented.

## Overview

This project demonstrates a multi-agent AI system built with [crewAI](https://crewai.com) that simulates a structured debate. The system consists of three specialized agents:

- **Debater Agent**: Presents compelling arguments both for and against a given motion
- **Judge Agent**: Evaluates the arguments and determines which side is more convincing
- **Sequential Process**: The debate follows a structured flow where arguments are presented first, then evaluated

## Features

- 🤖 **Multi-Agent Architecture**: Uses specialized AI agents for different debate roles
- 📝 **Structured Output**: Generates markdown files for each argument and the final decision
- ⚙️ **Configurable**: Easy to modify agents, tasks, and debate topics through YAML configuration
- 🔄 **Sequential Processing**: Ensures proper debate flow with dependent tasks

## Project Structure

```
debate/
├── src/debate/
│   ├── config/
│   │   ├── agents.yaml      # Agent definitions and configurations
│   │   └── tasks.yaml       # Task definitions and workflows
│   ├── crew.py              # Main crew orchestration logic
│   └── main.py              # Entry point with sample motion
├── output/                  # Generated debate results
│   ├── propose.md          # Arguments in favor of the motion
│   ├── oppose.md           # Arguments against the motion
│   └── decide.md           # Judge's decision and reasoning
└── knowledge/              # Additional context files
```

## Installation

### Prerequisites

- Python >=3.10 <3.13
- OpenAI API key

### Setup

1. **Install UV** (recommended package manager):
   ```bash
   pip install uv
   ```

2. **Install dependencies**:
   ```bash
   crewai install
   ```

3. **Set up environment variables**:
   Create a `.env` file in the project root and add your OpenAI API key:
   ```
   OPENAI_API_KEY=your_api_key_here
   ```

## Usage

### Running a Debate

Execute the debate crew with the default motion:

```bash
crewai run
```

The default motion is: *"There needs to be strict laws to regulate LLMs"*

### Customizing the Debate

#### Changing the Motion

Edit `src/debate/main.py` to modify the debate topic:

```python
inputs = {
    'motion': 'Your custom debate motion here',
}
```

#### Modifying Agents

Edit `src/debate/config/agents.yaml` to customize agent behavior, roles, or backstories.

#### Adjusting Tasks

Edit `src/debate/config/tasks.yaml` to modify task descriptions, expected outputs, or file locations.

## Output

The system generates three markdown files in the `output/` directory:

1. **`propose.md`** - Arguments supporting the motion
2. **`oppose.md`** - Arguments opposing the motion  
3. **`decide.md`** - Judge's decision with reasoning

## Example Output

The system has already run with the default motion about LLM regulation. You can view the generated arguments and decision in the `output/` directory to see the quality of debate the system produces.

## Customization

### Adding New Agents

1. Define the agent in `config/agents.yaml`
2. Add the agent method in `crew.py`
3. Create corresponding tasks in `config/tasks.yaml`

### Modifying the Debate Flow

The current flow is sequential: propose → oppose → decide. You can modify this in `crew.py` by changing the `process` parameter or task dependencies.

### Adding Tools

Enhance agent capabilities by adding custom tools in the `tools/` directory and referencing them in agent configurations.

## Contributing

This project serves as a template for building multi-agent debate systems. Feel free to extend it with additional features like:

- Multiple rounds of debate
- Audience feedback integration
- Real-time debate streaming
- Different debate formats (parliamentary, policy, etc.)


