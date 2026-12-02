# bellepalace-cms

NestJS CMS starter for Belle Palace, using TypeScript, ESM and npm.

## Requirements

Node.js 24.15+ (24.x LTS) and npm. Initialized with Nest CLI 12.0.15.

## Run locally

```sh
npm ci
npm run start:dev
```

The server binds to `127.0.0.1`. `PORT` defaults to `3000`. Choose an unused port if another app already uses it. In PowerShell:

```powershell
$env:PORT = '3211'
npm run start:dev
```

`GET /` returns `Hello World!` from the starter controller and service.

## Checks

```sh
npm run build
npm run lint
npm test
npm run test:e2e
npm run format
```

## Built application

```sh
npm run build
npm run start:prod
```

The built application uses the same `PORT` environment variable and loopback binding.
