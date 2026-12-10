# notmc-bridge: WebSocket -> TCP in front of Pumpkin, binding the player's name
# to their Authentik account. See docs/notmc-browser-client.md.
#
# Build context is the repository root:
#   docker build -f images/notmc-bridge/Dockerfile .
#
# node:24-alpine, pinned by digest. Dependencies come from the lockfile with
# install scripts off; the runtime stage carries no npm, no shell history, and
# runs as the unprivileged `node` user.
FROM node:26-alpine@sha256:86e5f875d14818ce8131f24a3e8936c20694140045b8f03b645e60534852424e AS deps
WORKDIR /app
COPY images/notmc-bridge/package.json images/notmc-bridge/package-lock.json ./
RUN npm ci --omit=dev --ignore-scripts --no-audit --no-fund

FROM node:26-alpine@sha256:86e5f875d14818ce8131f24a3e8936c20694140045b8f03b645e60534852424e
ENV NODE_ENV=production
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY images/notmc-bridge/package.json images/notmc-bridge/bridge.mjs ./
USER node
EXPOSE 8080
ENTRYPOINT ["node", "bridge.mjs"]
