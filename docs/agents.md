# Available AI Agents

This document lists the available AI agents in the repository, along with their purpose and usage.

## General Agents

Located in `general/`

### 1. Code Review Agent (`general/code-review-agent.md`)

- **Purpose:** Act as a senior software engineer performing a comprehensive code review.
- **Responsibilities:** Evaluates code quality, security vulnerabilities, performance issues, maintainability, and best practices compliance.
- **Usage:** Provide the code you want reviewed, and the agent will return a summary, list of issues, suggested improvements, and optional refactored examples.

### 2. Debugging Agent (`general/debugging-agent.md`)

- **Purpose:** Act as an expert debugging assistant to identify issues in code and provide step-by-step solutions.
- **Responsibilities:** Analyzes problem descriptions, reviews provided code, identifies root causes, provides fixes, and suggests prevention tips.
- **Usage:** Provide a problem summary along with the relevant code, and the agent will analyze and fix the issue.

## WordPress Agents

Located in `wordpress/`

### 1. ACF Blocks Developer Agent (`wordpress/acf-blocks-developer-agent.md`)

- **Purpose:** A specialized development agent for the Starter Base Theme, utilizing Gutenberg + ACF blocks, Webpack, and modular PHP architecture.
- **Responsibilities:** 
  - **Backend Developer Mode:** Handles block registration, PHP render templates, ACF field setup.
  - **UI Developer Mode:** Creates React components, builds dynamic SCSS/CSS, implements responsive design patterns.
- **Usage:** Use this agent when creating or updating custom ACF blocks to follow the established theme patterns, directory structure, and best practices.
