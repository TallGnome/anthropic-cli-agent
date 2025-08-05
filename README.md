# Python CLI Anthropic Agent

## Overview
A POC cli application that gives access to the Claude model of Anthropic. The python application uses the official anthropic SDK instead of the HTTP integration.

## Technology Stack

- **Python3**
- **anthropic SDK**

## Installation & Setup

### Clone the Repository

```bash
git clone https://github.com/TallGnome/anthropic-cli-agent.git
cd anthropic-cli-agent
```

### Building the Application

```bash
docker build -t cli_agent --rm .
```

### Running Locally

Before running the application, set necessary environment variables:

.env
```bash
export ANTHROPIC_API_KEY=<your api key>
```

Run the application
```bash
docker run -it --name cli_agent_app --rm --env-file .env cli_agent 
```

Once the application is running, you can talk to the agent.


### Dockerized Deployment

Ensure Docker is installed.


