# AI Task Router Chatbot

An AI-powered task routing system that intelligently assigns tasks to the most suitable agents based on keyword analysis and scoring.

## Features

- **Smart Task Routing**: Automatically assigns tasks to the best agent based on keyword matching
- **Agent Scoring**: Calculates agent suitability using weighted keyword scores
- **Real-time Processing**: Frontend-based task analysis for instant agent selection
- **Extensible Agent System**: Easy to add new agents with custom skill sets

## How It Works

1. User enters a task description (e.g., "Create a PR for issue #1")
2. The system extracts keywords from the task
3. Each agent gets scored based on matching skills
4. The highest-scoring agent is selected for the task

## Example

| Task | Agent | Score |
|------|-------|-------|
| "Create a PR for issue #1" | Founding Engineer | 7 |
| "Test the login page" | QA Engineer | 5 |
| "Write a blog post" | Content Writer | 6 |

## Tech Stack

- React + Vite
- Tailwind CSS
- GitHub API Integration

## Getting Started

```bash
# Clone the repo
git clone https://github.com/Parth-4518/AI-task-router---chatbot.git

# Install dependencies
npm install

# Start dev server
npm run dev
```

## License

MIT
