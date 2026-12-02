FROM node:22-alpine AS build
WORKDIR /app

COPY ["frontend/package.json", "frontend/package-lock.json", "./"]
RUN npm ci

COPY ["frontend/", "./"]
RUN npm run build

FROM nginx:alpine AS runtime
ENV API_UPSTREAM=http://api:8080 \
    PORT=80 \
    NGINX_ENVSUBST_FILTER=^(API_UPSTREAM|PORT)$

COPY frontend/nginx.conf /etc/nginx/templates/default.conf.template
COPY --from=build /app/dist/enterprise-retail-order-management-ui/browser /usr/share/nginx/html

EXPOSE 80
