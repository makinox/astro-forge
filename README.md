# Forge

**Build your projects. Compose your architecture. Ship faster.**

Forge is a modular project scaffolding CLI designed to help developers create customized applications by combining reusable technologies, integrations, and architectural building blocks.

Instead of starting from scratch or maintaining dozens of independent boilerplates, Forge allows you to compose your own project architecture through a simple and flexible command-line interface.

Choose your framework, frontend, styling system, backend, database, authentication provider, and additional integrations. Forge takes care of assembling the project structure and configuring the selected modules.

## ✨ Philosophy

Modern projects often share the same foundations, but setting them up repeatedly takes time.

Forge aims to solve this problem through a modular architecture where every building block has a specific responsibility and can be combined with others.

- **Composable:** Build projects by combining independent modules.
- **Reusable:** Reuse configurations, components, and architectural patterns across projects.
- **Customizable:** Choose only the technologies and features your project needs.
- **Consistent:** Maintain standardized project structures and development practices.
- **Extensible:** Create and share your own modules and project presets.

## 🚀 Getting Started

*Coming soon.*

The goal is to provide a simple CLI experience:

### Interactive mode

```bash
forge create
```

Select your preferred technologies and integrations through an interactive terminal interface.

### Declarative mode

```bash
forge create my-app \
  --framework astro \
  --ui react \
  --css tailwind \
  --backend fastify \
  --database neon \
  --auth jwt
```

### Preset mode

```bash
forge create my-app --preset saas
```

Start with a predefined architecture and customize it as needed.

## 🧩 Modular Architecture

Forge is built around independent modules that can be composed into complete project architectures.

Each module defines its own dependencies, configuration requirements, files, and installation procedures.

### Core Modules

| Module | Description |
|---|---|
| Astro | Application framework |
| React | Interactive UI components |
| TypeScript | Static typing |
| Tailwind CSS | Utility-first styling |
| DaisyUI | UI component library |
| MDX | Markdown with JSX support |

### Backend Modules

| Module | Description |
|---|---|
| Fastify | Backend API framework |
| Neon | Serverless PostgreSQL |
| Authentication | Authentication infrastructure |
| GitHub OAuth | GitHub authentication |
| Wompi | Payment integration |

### Infrastructure Modules

| Module | Description |
|---|---|
| Docker | Containerization |
| GitHub Actions | CI/CD workflows |
| AWS | Cloud infrastructure |
| Environment | Environment configuration |

*The module catalog will evolve as Forge develops.*

## 🏗️ Project Presets

Presets are predefined combinations of modules designed for common development scenarios.

Initial planned presets:

- **Astro Starter:** Lightweight websites, landing pages, and portfolios.
- **SaaS Starter:** Full-stack applications with authentication and database integration.
- **Content Engine:** Blogs, editorial platforms, and content-driven websites.
- **Commerce Starter:** E-commerce applications and payment-enabled platforms.

Presets are starting points, not rigid templates. Every preset can be customized.

## ⚙️ Configuration

Forge will support configuration files to make project architectures reproducible.

Example:

```typescript
export default {
  name: "my-app",

  framework: "astro",

  modules: [
    "react",
    "tailwind",
    "daisyui",
    "fastify",
    "neon",
    "authentication"
  ],

  options: {
    typescript: true,
    packageManager: "pnpm",
    docker: true,
    git: true
  }
};
```

## 🧠 Architecture

Forge follows a modular architecture built around four main concepts:

- **CLI Engine:** Handles commands, prompts, and user input.
- **Module Registry:** Stores available modules, metadata, and templates.
- **Dependency Resolver:** Analyzes module requirements and resolves dependencies and conflicts.
- **Project Composer:** Generates files, merges configurations, and assembles the final project.

The goal is to keep each component independent and make the system extensible.

## 🛠️ Tech Stack

Planned technologies:

- Bun
- TypeScript
- Commander.js
- @clack/prompts
- Zod
- Execa
- Handlebars

## 🗺️ Roadmap

- [ ] Initialize CLI project.
- [ ] Implement `forge create` command.
- [ ] Add interactive project configuration.
- [ ] Implement the module registry.
- [ ] Build the dependency resolution engine.
- [ ] Implement file generation and configuration merging.
- [ ] Add Astro, React, TypeScript, and Tailwind modules.
- [ ] Create initial project presets.
- [ ] Support custom configuration files.
- [ ] Add module versioning.
- [ ] Support community-created modules.
- [ ] Publish the CLI to npm.

## 🌱 Vision

Forge is an attempt to rethink how developers bootstrap software projects.

Rather than treating every application as an isolated template, Forge treats software architecture as a collection of reusable building blocks.

**Define your stack. Compose your modules. Build your architecture.**

---

*Forge — A modular foundation for modern software development.*
