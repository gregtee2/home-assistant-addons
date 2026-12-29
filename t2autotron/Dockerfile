# Build stage for frontend
FROM node:20-alpine AS builder

# Install git for cloning
RUN apk add --no-cache git

WORKDIR /build

# Clone the main T2AutoTron repository
# ARG before RUN forces cache invalidation when version changes
ARG T2AUTOTRON_VERSION=stable
ARG BUILD_VERSION=2.1.271
RUN echo "Building version ${BUILD_VERSION}" && \
    git clone --depth 1 --branch ${T2AUTOTRON_VERSION} https://github.com/gregtee2/T2AutoTron.git .

# Build frontend
WORKDIR /build/v3_migration/frontend
RUN npm install
RUN npm run build

# Install backend dependencies (skip postinstall which needs electron-builder)
WORKDIR /build/v3_migration/backend
RUN npm install --production --ignore-scripts

# Production stage
FROM node:20-alpine

# Install bash and jq for run.sh
RUN apk add --no-cache bash jq curl

WORKDIR /app

# Copy backend with dependencies
COPY --from=builder /build/v3_migration/backend ./backend/

# Shared calculation logic is required by backend engine and device managers.
# These modules live under v3_migration in the source repository.
COPY --from=builder /build/v3_migration/shared ./shared/

# Node catalog for server-side clip validation
COPY --from=builder /build/v3_migration/tools/node-catalog.json ./tools/node-catalog.json

# Copy built frontend to backend's static folder
COPY --from=builder /build/v3_migration/frontend/dist ./backend/frontend/

# Copy run script from add-on repo
COPY run.sh /run.sh
RUN chmod a+x /run.sh

# Expose the web interface port
EXPOSE 3000

# Labels for Home Assistant
LABEL \
    io.hass.name="T2AutoTron" \
    io.hass.description="Visual node-based smart home automation editor" \
    io.hass.type="addon" \
    io.hass.version="2.1.270"

CMD ["/run.sh"]
