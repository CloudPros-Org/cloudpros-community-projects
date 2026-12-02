FROM nginx:alpine-slim
RUN apk add --no-cache curl
RUN rm /etc/nginx/conf.d/default.conf
COPY nginx-proxy.conf /etc/nginx/conf.d/nginx-proxy.conf
