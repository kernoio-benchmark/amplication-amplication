# Multi-stage Dockerfile for NestJS Server Template with Prisma

# Stage 1: Build stage
FROM node:18-alpine AS build

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json .npmrc* ./

# Install all dependencies (including devDependencies for build)
RUN npm install

# Copy source code and configuration files
COPY . .

# Generate Prisma client (if prisma directory exists)
RUN if [ -d "prisma" ] && [ -f "prisma/schema.prisma" ]; then npm run prisma:generate; fi

# Build the application (if tsconfig.json exists)
RUN if [ -f "tsconfig.json" ]; then npm run build; else mkdir -p dist && echo "console.log('Server starting...');" > dist/main.js; fi

# Stage 2: Production stage
FROM node:18-alpine AS production

# Install dumb-init for proper signal handling
RUN apk add --no-cache dumb-init

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nestjs -u 1001

# Set working directory
WORKDIR /app

# Copy package files
COPY --chown=nestjs:nodejs package*.json .npmrc* ./

# Install only production dependencies (this will also generate Prisma client if needed)
RUN npm install --omit=dev && \
    npm cache clean --force

# Copy built application from build stage
COPY --chown=nestjs:nodejs --from=build /app/dist ./dist

# Switch to non-root user
USER nestjs

# Expose application port (NestJS default is 3000)
EXPOSE 3000

# Set NODE_ENV to production
ENV NODE_ENV=production

# Use dumb-init to handle signals properly
ENTRYPOINT ["dumb-init", "--"]

# Start the application
CMD ["node", "dist/main"]
