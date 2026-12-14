# syntax=docker/dockerfile:1

# ---------- Stage 1: build the Vite SPA ----------
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
# Reproducible install from the lockfile
RUN npm ci --no-audit --no-fund
COPY . .
RUN npm run build

# ---------- Stage 2: runtime (nginx, non-root) ----------
# The unprivileged image runs as uid 101 and listens on port 8080.
FROM nginxinc/nginx-unprivileged:stable-alpine

COPY --from=build /app/dist /usr/share/nginx/html
# SPA routing + /api reverse proxy to the backend service
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
  CMD wget -qO- http://127.0.0.1:8080/ >/dev/null || exit 1

CMD ["nginx", "-g", "daemon off;"]
