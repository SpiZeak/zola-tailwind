FROM oven/bun:1.4.5-alpine

WORKDIR /app
RUN bun add @tailwindcss/cli@4.3.5

ENV NODE_PATH=/app/node_modules

ENTRYPOINT ["/app/node_modules/.bin/tailwindcss"]
