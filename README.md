# create-turbo

type:
    - pnpm create-turbo@latest projeto-exemplo -m pnpm
    - cd projeto-exemplo
    - /bin/rm -rf apps/*
    - cd apps
    - pnpm create-next-app@latest frontend --yes --src-dir
    - pnpm i -g @nestjs/cli
    - nest n backend -g -p pnpm
    - cd backend
    - pnpm install @nestjs/config

custumize file:
    - apps/backend/src/app.module.ts