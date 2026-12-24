FROM node:22-slim AS builder

# 安裝 git（Quartz 安裝外掛時會用到）
RUN apt-get update && apt-get install -y --no-install-recommends git && rm -rf /var/lib/apt/lists/*

WORKDIR /usr/src/app
COPY package.json package-lock.json* .npmrc* ./
COPY quartz/ ./quartz/
COPY quartz.lock.json* ./
RUN npm ci && npx quartz plugin install

COPY . .
RUN npx quartz build

FROM nginx:1.24-alpine
COPY web/default.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /usr/src/app/public /usr/share/nginx/html
