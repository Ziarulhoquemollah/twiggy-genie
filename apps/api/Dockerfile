FROM node:22-alpine AS base
WORKDIR /app
COPY package.json tsconfig.base.json ./
COPY packages/shared/package.json ./packages/shared/
COPY apps/genie-agent/package.json ./apps/genie-agent/
COPY apps/api/package.json ./apps/api/
COPY prisma ./prisma/
RUN npm install --workspaces --include-workspace-root=false --omit=dev=false

COPY packages/shared ./packages/shared
COPY apps/genie-agent ./apps/genie-agent
COPY apps/api ./apps/api
COPY data ./data
COPY scripts ./scripts

RUN npx prisma generate
RUN npm run build --workspace=@twiggy/shared && npm run build --workspace=@twiggy/genie-agent && npm run build --workspace=@twiggy/api

EXPOSE 4000
CMD ["sh", "-c", "npx prisma db push && npm run db:seed && node apps/api/dist/index.js"]
