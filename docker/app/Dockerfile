# syntax=docker/dockerfile:1

# Build context: repository root
# docker build -f docker/Dockerfile .
FROM node:22-alpine AS builder

WORKDIR /app/apps/fleetops-api

# Install dependencies first to leverage Docker layer caching.
COPY apps/fleetops-api/package.json apps/fleetops-api/package-lock.json ./
RUN npm ci

# Copy the API source and build configuration.
COPY apps/fleetops-api/nest-cli.json apps/fleetops-api/tsconfig.json apps/fleetops-api/tsconfig.build.json ./
COPY apps/fleetops-api/src ./src
COPY apps/fleetops-api/prisma ./prisma
COPY apps/fleetops-api/prisma7.config.ts ./

RUN npm run build

# Keep runtime dependencies and remove build-only packages.
RUN npm prune --omit=dev

FROM node:22-alpine AS production

ENV NODE_ENV=production
WORKDIR /app

COPY --from=builder /app/apps/fleetops-api/package.json ./
COPY --from=builder /app/apps/fleetops-api/package-lock.json ./
COPY --from=builder /app/apps/fleetops-api/node_modules ./node_modules
COPY --from=builder /app/apps/fleetops-api/dist ./dist
COPY --from=builder /app/apps/fleetops-api/prisma ./prisma

USER node

EXPOSE 3000

CMD ["node", "dist/main"]
