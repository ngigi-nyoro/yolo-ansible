FROM node:18-alpine AS build

# Set working directory
WORKDIR /usr/src/app

# Copy dependency files
COPY package*.json ./

# Install only production dependencies
RUN npm ci --omit=dev

# Copy the rest of the application
COPY . .

FROM alpine:3.18

# Set working directory for runtime container
WORKDIR /app

# Install Node.js runtime
RUN apk add --no-cache nodejs npm

# Copy necessary files from build stage
COPY --from=build /usr/src/app /app

# Expose backend port
EXPOSE 5000

ENV NODE_ENV=production

# Start the server
CMD ["node", "server.js"]
