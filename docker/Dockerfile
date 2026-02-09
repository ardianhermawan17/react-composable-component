ARG NODE_VERSION=22.14.0-alpine
ARG NGINX_VERSION=1.24.0-alpine

FROM node:${NODE_VERSION} AS builder

LABEL author = "Imanuddin Ardian Hermawan"

WORKDIR /app

COPY ../package.json package-lock.json* ./

RUN --mount=type=cache,target=/root/.npm npm ci

COPY .. .

RUN npm run build


FROM nginx:${NGINX_VERSION} AS runner

COPY ../nginx.conf /etc/nginx/nginx.conf

COPY --from=builder /app/dist /usr/share/nginx/html

RUN mkdir -p /var/cache/nginx/client_temp \
    && chown -R nginx:nginx /var/cache/nginx /var/run /var/log/nginx

USER nginx

EXPOSE 8080

ENTRYPOINT ["nginx", "-c", "/etc/nginx/nginx.conf"]
CMD ["-g", "daemon off;"]