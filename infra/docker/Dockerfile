ARG NODE_VERSION=26.13.1-alpine
FROM node:${NODE_VERSION} AS dev
WORKDIR /app
COPY apps/web/nacos-web-app/package*.json ./
RUN npm ci
COPY apps/web/nacos-web-app/ ./
RUN npm run build
RUN npm install
COPY . .
RUN chown -R node:node /app
USER node
EXPOSE 5173
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]