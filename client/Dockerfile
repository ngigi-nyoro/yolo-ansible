FROM node:18-alpine AS build

# Set working directory
WORKDIR /usr/src/app

# Copy only package files first (for layer caching)
COPY package*.json ./

# Install dependencies - use clean install for reproducibility
RUN npm ci --silent

# Copy the rest of the app
COPY . .

# Build the app for production
RUN npm run build


# ---------- Stage 2: Run the built app ----------
FROM node:18-alpine

# Set working directory for runtime container
WORKDIR /app

# Copy build output from the previous stage
COPY --from=build /usr/src/app/build ./build

# Install a lightweight static file server
RUN npm install -g serve

# Expose the port React serves on
EXPOSE 3000

# Serve the production build
CMD ["serve", "-s", "build", "-l", "3000"]