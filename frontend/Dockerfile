# ---------- build: compile the Vite production bundle ----------
FROM node:26.15.0-alpine@sha256:86e5f875d14818ce8131f24a3e8936c20694140045b8f03b645e60534852424e AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

# ---------- runtime: nginx serves the static bundle (final/default stage) ----------
FROM nginx:1.30.6-alpine@sha256:47928bf67eb62a1863cb08d9ecb52d3e704304ba614eaee17884204677702951 AS runtime
RUN apk add --no-cache apache2-utils
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY 95-basic-auth.sh /docker-entrypoint.d/95-basic-auth.sh
RUN chmod 0755 /docker-entrypoint.d/95-basic-auth.sh
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
