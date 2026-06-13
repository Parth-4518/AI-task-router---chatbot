# AI Task Router - Chatbot

AI-powered chatbot for intelligent task routing and project management. Built with the Paperclip AI framework to automate software development workflows.

## Overview

This project provides an intelligent chatbot interface that routes tasks to the appropriate AI agents based on natural language input. It leverages the Paperclip AI control plane to orchestrate multi-agent workflows for automated software development.

## Features

- **Intelligent Task Routing**: Automatically routes user requests to specialized AI agents
- **Multi-Agent Orchestration**: Coordinates multiple AI agents for complex workflows
- **Natural Language Interface**: Chat-based interaction for task creation and management
- **Paperclip Integration**: Built on the Paperclip AI framework for agent management

## Tech Stack

- **Framework**: Paperclip AI
- **Language**: TypeScript / JavaScript
- **Architecture**: Control plane for AI-agent companies

## Getting Started

### Prerequisites

- Node.js (v18+)
- pnpm package manager
- Paperclip AI framework

### Installation

```bash
# Clone the repository
git clone https://github.com/Parth-4518/AI-task-router---chatbot.git
cd AI-task-router---chatbot

# Install dependencies
pnpm install

# Start development server
pnpm dev
```

### Environment Setup

Create a `.env` file in the root directory:

```env
# Server Configuration
PORT=3000
NODE_ENV=development

# Paperclip AI Configuration
PAPERCLIP_API_KEY=your_paperclip_api_key
PAPERCLIP_COMPANY_ID=your_company_id

# AI Provider API Keys
OPENAI_API_KEY=your_openai_key
ANTHROPIC_API_KEY=your_anthropic_key

# Optional: Database
DATABASE_URL=your_database_url

# Optional: Logging
LOG_LEVEL=info
```

## Usage

1. Interact with the chatbot via the web interface
2. Describe your task in natural language
3. The AI router will assign the task to the appropriate agent
4. Track progress and receive updates as the agent works

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/chat` | Send a message to the chatbot |
| GET | `/api/tasks` | List all routed tasks |
| GET | `/api/tasks/:id` | Get task details |
| POST | `/api/tasks` | Create a new task manually |
| GET | `/api/agents` | List available agents |
| GET | `/api/health` | Health check |

## Project Structure

```
AI-task-router---chatbot/
├── src/
│   ├── components/    # React components
│   ├── services/      # API services
│   ├── utils/         # Utility functions
│   └── types/         # TypeScript types
├── docs/              # Documentation
├── tests/             # Test suites
├── .env.example       # Environment template
└── README.md          # This file
```

## Testing

```bash
# Run unit tests
pnpm test

# Run with coverage
pnpm run test:coverage

# Run E2E tests
pnpm run test:e2e
```

## Docker Setup (Optional)

```bash
# Build image
docker build -t ai-task-router-chatbot .

# Run container
docker run -p 3000:3000 --env-file .env ai-task-router-chatbot
```

## Contributing

Contributions are welcome! Please feel free to submit issues and pull requests.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.

## Author

- **Parth Brid** - [GitHub](https://github.com/Parth-4518)

## Acknowledgments

- Built with [Paperclip AI](https://github.com/paperclipai/paperclip) framework
- Inspired by autonomous AI agent orchestration patterns
