# AI Agents Hub

A centralized hub for AI agents used by development assistants such as GitHub Copilot and Antigravity AI across various platforms and projects.

This repository stores reusable agents that guide AI tools in performing development tasks, generating code, assisting with workflows, and supporting platform-specific implementations.

---

# Overview

The **AI Agents Hub** provides a shared location for managing agents designed to enhance AI-assisted development.

These agents help development assistants understand project structure, coding standards, and platform-specific workflows.

By centralizing these agents we ensure:

* Consistent AI behavior across projects
* Faster onboarding for new repositories
* Reusable AI instructions and workflows
* Standardized development practices

---

# Supported AI Tools

Agents in this repository are designed to work with:

* GitHub Copilot
* Antigravity AI

Additional AI development tools may be supported in the future.

---

# Repository Structure

```
ai-agents-hub
│
├── general
│
├── wordpress
│
├── docs
│
└── README.md
```

### Directory Details

**general/**
Contains general-purpose AI agents that are not tied to a specific platform.

Examples:
* Code reviewing
* Debugging

**wordpress/**
Contains WordPress-specific agents and workflows.

Examples:
* Custom block development (ACF)
* Project-specific implementation workflows (e.g. Smile Doctors API integrations)

**prompts/**
Reusable prompts used by AI assistants for specific tasks.

Examples:

* Code optimization prompts
* Documentation generation prompts
* Debugging prompts

**templates/**
Standard templates that AI tools can reference when generating code.

Examples:

* API integration templates
* Plugin templates
* Automation scripts

**docs/**
Documentation explaining agent usage and development guidelines.

Detailed documentation:
- [Available Agents](docs/agents.md)
- [Available Workflows](docs/workflows.md)

---

# Agent Types

### Platform Agents

Agents tailored for specific platforms.

Examples:

* WordPress development
* Webflow CMS management
* API integrations
* Deployment workflows

---

### Development Workflow Agents

Agents designed to assist with common development tasks:

* Code optimization
* Refactoring
* Debugging
* Documentation generation
* Security checks

---

### Integration Agents

Agents that help AI assistants generate or maintain integrations with external systems such as:

* CRM platforms
* Payment gateways
* Analytics tools
* Third-party APIs

---

# Getting Started

### Clone the Repository

```bash
git clone https://github.com/<organization>/ai-agents-hub.git
cd ai-agents-hub
```

### Use an Agent

Select the appropriate agent based on the platform or task and load it into your AI development environment.

Example:

```
wordpress/acf-blocks-developer-agent.md
```

Each agent includes documentation explaining:

* Purpose
* Supported tasks
* Usage examples

---

# Creating a New Agent

When adding a new agent, follow this structure:

```
<platform>/<agent-name>.md
```

Example:

```
wordpress/acf-blocks-developer-agent.md
general/code-review-agent.md
```

Each agent should include:

* agent description
* supported tasks
* prompt instructions
* usage examples

---

# Best Practices

To maintain high-quality AI agents:

* Write clear and structured instructions
* Keep prompts concise and deterministic
* Document expected outputs
* Avoid platform-specific assumptions unless required
* Update agents when workflows change

---

# Contributing

1. Create a new branch
2. Add or update agents following the repository structure
3. Include documentation for the agent
4. Submit a pull request for review

Example workflow:

```
git checkout -b feature/new-agent
git commit -m "Add WordPress debugging agent"
git push origin feature/new-agent
```

---

# Future Enhancements

Planned improvements for this repository include:

* AI workflow templates
* agent testing guidelines
* automated validation of prompts
* agent performance optimization
