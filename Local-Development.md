# Local Development

This guide covers setting up a local development environment for Eagle applications.

## Prerequisites

- **Node.js 24.x** (LTS) - [Download](https://nodejs.org/)
- **Yarn** (via Corepack) - Comes with Node.js
- **Git** - [Download](https://git-scm.com/)
- **Docker** (optional) - For container testing
- **OpenShift CLI** (optional) - For cluster access

### Verify Installation

```bash
node --version    # Should show v24.x.x
corepack enable   # Enable Yarn via Corepack
yarn --version    # Should show 4.x.x
git --version     # Any recent version
```

## Quick Start

### eagle-public

```bash
# Clone repository
git clone https://github.com/bcgov/eagle-public.git
cd eagle-public

# Install dependencies
corepack enable
yarn install

# Start development server
yarn start
```

Application available at: http://localhost:4200

### eagle-admin

```bash
# Clone repository  
git clone https://github.com/bcgov/eagle-admin.git
cd eagle-admin

# Install dependencies
corepack enable
yarn install

# Start development server
yarn start
```

Application available at: http://localhost:4200

> **Note**: You can only run one Angular dev server on port 4200 at a time. To run both, configure different ports.
>
> **Node Version**: eagle-admin uses Node.js 22.x (same as eagle-api), not Node 24.x.

### eagle-api

```bash
# Clone repository
git clone https://github.com/bcgov/eagle-api.git
cd eagle-api

# Install dependencies
corepack enable
yarn install

# Configure environment variables
cp .env.example .env
# Edit .env with your MongoDB connection string and secrets

# Start development server
yarn start
```

Application available at: http://localhost:3000/api

**Prerequisites for eagle-api**:
- **Node.js 22.x** (LTS)
- **Yarn** (via Corepack) - Package manager
- **MongoDB** - Local instance or connection to dev database
- **Minio/S3** - For document storage (optional for basic dev)

**Environment Variables** (see `.env.example`):
- `MONGODB_DATABASE` - Database name
- `DATABASE_SERVICE_NAME` - MongoDB host
- `MONGODB_USERNAME` - DB username
- `MONGODB_PASSWORD` - DB password  
- `MINIO_HOST` - S3-compatible storage endpoint
- `KEYCLOAK_ENABLED` - Set to `false` for local dev without auth

## Development Commands

| Command | Description |
|---------|-------------|
| `yarn start` | Start dev server with hot reload |
| `yarn build` | Build production bundle |
| `yarn test` | Run unit tests (watch mode) |
| `yarn test-ci` | Run unit tests (CI mode, no watch) |
| `yarn lint` | Run ESLint |

## Connecting to API

By default, the local dev server needs an API backend. Options:

### Option 1: Use Dev Environment API (Recommended)

Configure proxy to forward API requests to the dev environment:

**proxy.conf.json**:
```json
{
  "/api": {
    "target": "https://eagle-dev.apps.silver.devops.gov.bc.ca",
    "secure": true,
    "changeOrigin": true
  }
}
```

Then start with proxy:
```bash
yarn start
# or
ng serve --proxy-config proxy.conf.json
```

### Option 2: Run Local API

If you need to test API changes locally, see the [[#eagle-api]] section above for setup instructions.

Update your frontend `proxy.conf.json` to point to localhost:3000.

### Option 3: Mock Data

For UI-only development, configure `configEndpoint = false` in `src/env.js` and provide mock configuration.

## Environment Configuration

### env.js

The `src/env.js` file controls runtime configuration:

```javascript
(function (window) {
  window.__env = window.__env || {};
  
  // Set to true to fetch config from API (production behavior)
  // Set to false for local development with hardcoded values
  window.__env.configEndpoint = false;
  
  // Local development API location
  window.__env.API_LOCATION = 'http://localhost:3000/api';
  
  // Other configuration...
}(this));
```

**For local development**, typically set:
- `configEndpoint = false`
- `API_LOCATION = 'http://localhost:3000/api'` or use proxy

**For testing production behavior**, set:
- `configEndpoint = true`
- `API_LOCATION = null` (will use relative paths)

## Running Tests

### Unit Tests

```bash
# Watch mode (re-runs on file changes)
yarn test

# CI mode (single run, exits)
yarn test-ci

# With coverage
yarn test --coverage
```

### Linting

```bash
# Run ESLint
yarn lint

# Fix auto-fixable issues
yarn lint --fix
```

## Building Docker Image Locally

Test the Docker build process:

```bash
# Build image
docker build -t eagle-public:local .

# Run container
docker run -p 8080:8080 eagle-public:local

# Access at http://localhost:8080
```

## Project Structure

### eagle-public / eagle-admin

```
├── src/
│   ├── app/                 # Angular application
│   │   ├── components/      # Reusable components
│   │   ├── services/        # API services
│   │   ├── models/          # TypeScript interfaces
│   │   └── ...
│   ├── assets/              # Static assets
│   ├── env.js               # Runtime configuration
│   ├── index.html           # Entry HTML
│   └── main.ts              # Angular bootstrap
├── helm/                    # Helm charts
├── .github/workflows/       # CI/CD pipelines
├── Dockerfile               # Container build
├── angular.json             # Angular CLI config
├── package.json             # Dependencies
├── tsconfig.json            # TypeScript config
└── vitest.config.ts         # Test configuration
```

## IDE Setup

### VS Code (Recommended)

Recommended extensions:
- Angular Language Service
- ESLint
- Prettier
- GitLens

**settings.json**:
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "eslint.validate": ["typescript", "html"]
}
```

### WebStorm / IntelliJ

- Enable Angular plugin
- Configure ESLint integration
- Set Node interpreter to v24.x

## Common Development Tasks

### Create a New Component

```bash
ng generate component components/my-component
```

### Create a New Service

```bash
ng generate service services/my-service
```

### Update Dependencies

```bash
# Update all dependencies
yarn up

# Update specific package
yarn up @angular/core

# Interactive upgrade
yarn upgrade-interactive
```

## Debugging

### Browser DevTools

1. Open Chrome DevTools (F12)
2. Go to **Sources** tab
3. Find your TypeScript files under `webpack://`
4. Set breakpoints

### VS Code Debugging

**launch.json**:
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "chrome",
      "request": "launch",
      "name": "Debug Eagle",
      "url": "http://localhost:4200",
      "webRoot": "${workspaceFolder}"
    }
  ]
}
```

## Getting Access

### GitHub Repository

Contact a code owner (@tom0827, @Ckoelewyn, @tolkamps1, @danieltruong) to be added as a collaborator.

### OpenShift Cluster

1. Request access via [Platform Services](https://digital.gov.bc.ca/cloud/private/team/)
2. Get added to the `6cdc9e` project set
3. Login: `oc login --token=<token> --server=https://api.silver.devops.gov.bc.ca:6443`

## Related Documentation

- [[Architecture Overview|Architecture-Overview]] - How the system works
- [[Deployment Pipeline|Deployment-Pipeline]] - How to deploy changes
- [[Troubleshooting]] - Common issues
