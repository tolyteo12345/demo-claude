---
name: deploy
description: Deploy NestJS app to production. Runs tests, builds, and deploys via PM2.
disable-model-invocation: true
argument-hint: [environment]
allowed-tools: Bash(npm *) Bash(git *) Bash(pm2 *)
---

# Deploy NestJS Application

Deploy to **$ARGUMENTS** (mặc định: production)

## Context tự động
- Branch: !`git branch --show-current`
- Uncommitted: !`git status --short`
- Node version: !`node --version`
## Các bước deploy

1. **Pre-flight**: Kiểm tra branch = `main`, không có uncommitted
2. **Install**: `npm ci` (clean install)
3. **Lint**: `npm run lint` — fail thì ABORT
4. **Test**: `npm run test` và `npm run test:e2e` — fail thì ABORT
5. **Build**: `npm run build` → verify thư mục `dist/`
6. **Migration**: `npm run migration:run` (nếu có TypeORM/Prisma)
7. **Tag**: Tạo git tag với version + timestamp
8. **Deploy**: `pm2 deploy ecosystem.config.js $ARGUMENTS`
9. **Health check**: `curl -f https://api.example.com/health`
10. **Report**: Tóm tắt kết quả cho user

## Rollback
Nếu lỗi: `pm2 deploy ecosystem.config.js production revert 1`