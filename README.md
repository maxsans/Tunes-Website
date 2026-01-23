# 🎵 Tunes Website

React TypeScript application with CI/CD pipeline.
👉 [Tunes-app](https://tunes-app.com/)

## 🚀 Quick Start

### Local Development

```bash
npm install
npm start
```

### Local Docker Deployment

```bash
npm run deploy:local
```

## Project Structure

```
├── src/                    # Source code
├── public/                 # Public assets
├── docker/                 # Docker configuration & deployment docs
│   ├── Dockerfile         # Production container
│   ├── docker-compose.yml # Container orchestration
│   ├── nginx.conf         # Web server configuration
│   ├── CI-CD-SETUP.md    # Pipeline setup guide
│   └── DEPLOYMENT.md     # Deployment documentation
├── scripts/               # Deployment scripts
├── .github/workflows/     # CI/CD pipelines
└── package.json          # Project dependencies
```

## Available Scripts

| Command                | Description                     |
| ---------------------- | ------------------------------- |
| `npm start`            | Start development server        |
| `npm run build`        | Build for production            |
| `npm test`             | Run tests                       |
| `npm run docker:build` | Build Docker image              |
| `npm run docker:run`   | Run Docker container            |
| `npm run docker:stop`  | Stop Docker container           |
| `npm run deploy:local` | Deploy locally (cross-platform) |

## Deployment

The application automatically deploys to production when pushing to the `main` branch.
