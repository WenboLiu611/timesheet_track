# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a timesheet tracking application built on the Atlassian Forge platform as a Jira global page app. The app uses a hybrid architecture with a backend Node.js resolver and a React frontend served as static content.

## Development Setup

### Prerequisites
- Forge CLI installed and authenticated (`forge login`)
- Node.js 22.x (matches runtime in manifest.yml)

### Installation
```bash
# Install top-level dependencies
cd timesheet-tracker
npm install

# Install frontend dependencies
cd static/hello-world
npm install
```

## Common Commands

All Forge commands must be run from the `timesheet-tracker` directory (the Forge app root).

### Development
```bash
# Build the React frontend (run from static/hello-world)
cd static/hello-world
npm run build

# Lint the app before deploying
forge lint

# Deploy to development environment
forge deploy --non-interactive -e development

# Install app to a Jira site
forge install --non-interactive --site <site-url> --product jira --environment development

# Upgrade an installed app (required after scope/permission changes)
forge install --non-interactive --upgrade --site <site-url> --product jira --environment development

# Tunnel for local development (hot reload code without redeploying)
forge tunnel

# View application logs (past 15 minutes)
forge logs -e development -n 100
```

### Testing
```bash
# Run frontend development server (from static/hello-world)
npm start

# No test suite is currently configured
```

## Architecture

### App Structure
- **Backend Resolver** (`src/index.js`): Node.js function using `@forge/resolver` that handles backend logic. Currently exports a single `getText` resolver function.
- **Frontend** (`static/hello-world/`): React 16 application that communicates with backend via `@forge/bridge`.
- **Manifest** (`manifest.yml`): Defines a `jira:globalPage` module that renders the React app via the resolver.

### Key Patterns
1. **Backend-Frontend Communication**: Frontend invokes backend resolvers using `invoke()` from `@forge/bridge`. Backend defines resolver functions using `@forge/resolver`.
2. **Static Content**: React app is built to `static/hello-world/build/` and served as a Forge resource.
3. **Runtime**: App runs on Node.js 22.x ARM64 architecture with 256MB memory.

### Important Constraints
- Only use UI components from `@forge/react` (not standard React components or third-party component libraries)
- The deprecated `@forge/ui` package must not be used
- Must rebuild frontend (`npm run build` in `static/hello-world`) and redeploy after frontend changes
- Must redeploy AND reinstall if manifest scopes/permissions change
- When tunneling, must redeploy if manifest changes, but code changes hot reload automatically

## Forge-Specific Guidance

This project follows the patterns defined in `AGENTS.md`. Key points:

### Security
- Prefer `.asUser()` when calling product REST APIs from resolvers (includes authorization)
- Use `.asApp()` only when necessary and implement authorization checks
- Minimize scopes in manifest.yml

### API Calls
- Simple API calls: Use `requestJira` from `@forge/bridge` directly in frontend
- Complex logic: Use backend resolvers

### Data Storage
- Options: Entity properties (via REST API), Forge Storage, Forge Custom Entities
- Storage APIs must be called from backend resolvers using `.asApp()`

### Development Workflow
1. Make code changes
2. Build frontend if changed: `cd static/hello-world && npm run build`
3. Lint: `forge lint` (from app root)
4. Deploy: `forge deploy --non-interactive -e development`
5. Check logs: `forge logs -e development` if issues occur
