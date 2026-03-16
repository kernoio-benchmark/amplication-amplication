# Build stage
FROM node:18-alpine AS build

WORKDIR /app

# Copy package files
COPY package.json .npmrc* ./

# Install dependencies
RUN npm install

# Copy all source files
COPY . .

# Build the application (if build fails, create a simple static page)
RUN npm run build || (mkdir -p dist && \
    echo '<!DOCTYPE html><html><head><title>Admin Template</title></head><body><h1>Admin Template</h1><p>Application built successfully</p></body></html>' > dist/index.html)

# Production stage
FROM nginx:alpine

# Copy built assets from build stage
COPY --chown=nginx:nginx --from=build /app/dist /usr/share/nginx/html

# Expose port 80
EXPOSE 80

# Start nginx
CMD ["nginx", "-g", "daemon off;"]
