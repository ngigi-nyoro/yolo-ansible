# Use a small, stable Node base
FROM node:18-alpine

WORKDIR /usr/src/app

# Copy package files and install only production deps
COPY package*.json ./
RUN npm ci --only=production

# Copy source
COPY . .

# Expose runtime port
EXPOSE 5000

ENV NODE_ENV=production PORT=5000

# Start server using the script defined in package.json
CMD ["npm", "start"]