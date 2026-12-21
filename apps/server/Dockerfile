# https://fintlabs.medium.com/optimized-multi-stage-docker-builds-with-turborepo-and-pnpm-for-nodejs-microservices-in-a-monorepo-c686fdcf051f

# Base Alpine image
FROM node:26.14.0-alpine@sha256:454d0b047f8c94058fee4e5c4c05c6ff84eb61989321c334cbb6f343f295a9eb AS alpine
RUN apk add --no-cache libc6-compat

# Setup yarn (pinned by .yarnrc.yml yarnPath) and turbo (keep in step with the
# root package.json). Node 25+ no longer bundles corepack, so install it first
FROM alpine AS base
RUN npm install -g corepack@0.36.0 \
    && corepack enable \
    && npm install -g turbo@2.11.13

# Prune projects to isolate subworkspace
FROM base AS pruner
WORKDIR /app
COPY . .
RUN turbo prune @club-league/server --docker

# Build stage
FROM base AS builder

WORKDIR /app

# Copy only lockfile, yarn release and pruned workspace manifests first
COPY --from=pruner /app/out/json/ .

# Install dependencies (layer cached by Docker if lockfile unchanged)
RUN yarn install --immutable

# Copy full source for the isolated workspace
COPY --from=pruner /app/out/full/ .

# Turbo codegen and build
RUN turbo run build --filter=@club-league/server

# Runner stage
FROM alpine AS runner
RUN addgroup --system --gid 1001 nodejs \
    && adduser --system --uid 1001 nodejs
USER nodejs

WORKDIR /app
COPY --from=builder --chown=nodejs:nodejs /app .

# The server reads database/ and src/generated/schema.graphql relative to here
WORKDIR /app/apps/server

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

# Port comes from @club-league/config
EXPOSE 8080

CMD ["node", "dist/index.mjs"]
