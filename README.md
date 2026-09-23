# OpenAI Codex Training

Hands-on materials for a five-hour workshop on using OpenAI Codex in real software-development workflows.

The course combines a Slidev presentation with guided labs in Java, Python, TypeScript, Docker, Agent Skills, and the Model Context Protocol (MCP). It is designed for developers who are comfortable at a command line and want practical experience working with Codex safely and effectively.

## What You Will Learn

By the end of the workshop, you will be able to:

- install and authenticate the Codex CLI;
- guide Codex with effective prompts and `AGENTS.md` files;
- choose appropriate sandbox and approval settings;
- plan, steer, review, and resume agentic coding sessions;
- use Codex to generate, refactor, test, and review code;
- create reusable Agent Skills;
- connect current documentation and external tools through MCP; and
- use Codex in local, cloud, and CI/CD workflows.

## Prerequisites

For the presentation and introductory exercises, you need:

- Git;
- Node.js 20 or later with npm;
- the latest Codex CLI; and
- a ChatGPT account or OpenAI API key for authentication.

Individual labs may also require Java 17, Python 3.11+, Go 1.21+, Maven, Docker, and Docker Compose. See the [exercise setup guide](./exercises/SETUP.md) for details.

## Quick Start

### 1. Install Codex

Choose one installation method:

```bash
# Homebrew
brew install --cask codex

# npm
npm install -g @openai/codex

# Official installer for macOS and Linux
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

Then verify the installation and sign in:

```bash
codex --version
codex login
```

### 2. Run the Presentation

```bash
git clone https://github.com/kousen/codex-training.git
cd codex-training
npm ci
npm run dev
```

Slidev opens the presentation at `http://localhost:3030`.

### 3. Start the Labs

```bash
cd exercises/plan-mode-warmup
codex
```

Follow the instructions in that lab's `README.md`. Each exercise provides a progression of prompts and, where appropriate, starter code and project-specific `AGENTS.md` guidance.

## Workshop Labs

| Lab | Topic | What You Build or Practice |
| --- | --- | --- |
| [0](./exercises/plan-mode-warmup/) | Planning and steering | Plan a change, steer the session, inspect permissions, and verify a fix |
| [1](./exercises/java-spring-boot/) | Java and Spring Boot | A validated task-management REST API with tests and OpenAPI docs |
| [2](./exercises/python-refactoring/) | Python refactoring | A typed, tested, and maintainable version of a legacy application |
| [3](./exercises/react-forms/) | React and TypeScript | An accessible multi-step registration form using React Hook Form and Zod |
| [4](./exercises/microservices/) | Distributed systems | An event-driven, multi-language system backed by RabbitMQ and databases |
| [5](./exercises/skills-creation/) | Agent Skills | A reusable conventional-commit skill with supporting references |
| [6](./exercises/mcp-context7/) | MCP | A Context7 integration for working with current library documentation |

Labs 1–4 are intentionally larger than a single workshop session. The instructor may assign selected steps or use portions as follow-up practice.

## Repository Layout

```text
.
├── slides.md                 # Main Slidev presentation
├── exercises/                # Lab instructions and starter projects
├── config-examples/          # Example Codex TOML configurations
├── prompts/                  # Reusable custom prompt examples
├── scripts/                  # Supporting workshop scripts
├── docs/
│   ├── MODEL-SELECTION.md    # Model selection guidance
│   └── TROUBLESHOOTING.md    # Common setup and runtime issues
└── exports/                  # Generated slide exports
```

## Presentation Commands

```bash
npm run dev          # Start Slidev in development mode
npm run build        # Build the static presentation
npm run export       # Export with Slidev defaults
npm run export-pdf   # Export the presentation as PDF
npm run format       # Format repository files with Prettier
```

## A Practical Codex Workflow

1. Open the relevant project directory and read its `AGENTS.md` file.
2. Start Codex with `codex` and describe the outcome you want.
3. Ask for a plan before broad or high-risk changes.
4. Use `workspace-write` with `on-request` for normal development, or `read-only` for analysis and review.
5. Inspect the diff, run the project's tests, and review generated code before committing it.
6. Add durable project conventions to `AGENTS.md`; turn repeatable workflows into skills.

Useful commands include:

```bash
codex                         # Start an interactive session
codex exec "prompt"           # Run a non-interactive task
codex resume --last           # Resume the latest session
codex review --uncommitted    # Review local uncommitted changes
codex mcp list                # List configured MCP servers
codex doctor                  # Diagnose the local Codex setup
```

Run `codex --help` and use `/help` inside an interactive session for the commands supported by your installed release.

## Configuration and Examples

The [`config-examples`](./config-examples/) directory contains configurations ranging from a minimal starting point to profiles for quick, thorough, local-model, and advanced workflows. Treat them as examples: review the settings before copying them into your environment, and check the current configuration reference because Codex releases frequently.

The [`prompts`](./prompts/) directory includes reusable examples for refactoring, test generation, security audits, performance work, pull-request review, and API upgrades.

## Intentional Vulnerabilities

Some starter projects contain outdated or vulnerable dependencies on purpose. They support exercises in dependency analysis, review, and remediation. Dependabot alerts for those files are therefore expected; do not bulk-update them without considering the associated lab.

## Troubleshooting

Start with:

```bash
codex doctor
```

Then consult the [troubleshooting guide](./docs/TROUBLESHOOTING.md) for installation, authentication, sandbox, MCP, model, and exercise-specific issues.

## Resources

- [Course slides](./slides.md)
- [Exercise index](./exercises/)
- [Model selection guide](./docs/MODEL-SELECTION.md)
- [Official Codex CLI documentation](https://learn.chatgpt.com/docs/codex/cli)
- [Official `AGENTS.md` documentation](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [Official Codex repository](https://github.com/openai/codex)

## Instructor

**Kenneth Kousen**  
President, Kousen IT, Inc.  
[kousenit.com](https://www.kousenit.com) · [ken.kousen@kousenit.com](mailto:ken.kousen@kousenit.com)

## Contributing

Issues and pull requests are welcome. When changing course content, keep examples aligned across the slides, exercise instructions, starter projects, and configuration samples. After changing slides, verify the deck locally and regenerate the PDF export.

## License

This project is available under the [MIT License](./LICENSE).
