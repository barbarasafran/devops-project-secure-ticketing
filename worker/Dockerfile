# ---- Stage 1: build/install dependencies ----
FROM node:20-alpine AS build
WORKDIR /app

COPY package.json ./
RUN npm install --omit=dev

COPY src ./src

# ---- Stage 2: minimalni runtime image ----
FROM node:20-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production

# Sigurnosno stripanje: ažuriramo OS pakete i uklanjamo npm/npx/yarn/corepack
# jer se aplikacija pokreće direktno s "node" - npm CLI se u produkciji ne koristi.
RUN apk upgrade --no-cache && \
    rm -rf /usr/local/lib/node_modules/npm \
           /usr/local/lib/node_modules/corepack \
           /usr/local/bin/npm \
           /usr/local/bin/npx \
           /usr/local/bin/corepack \
           /opt/yarn-v* \
           /usr/local/bin/yarn 2>/dev/null || true

COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/src ./src
COPY package.json ./

USER node

# Nema EXPOSE - worker ne sluša HTTP zahtjeve, samo čita s Redis queuea

CMD ["node", "src/worker.js"]