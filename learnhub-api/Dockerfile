# ─── Stage 1: Build ─────────────────────────────────────────────────────────
FROM node:20-alpine AS builder

WORKDIR /app

# Copy package files first (layer cache for npm install)
COPY package*.json ./

# Install ALL dependencies (including devDependencies for TypeScript build)
RUN npm ci

# Copy source code
COPY . .

# Compile TypeScript → dist/
RUN npm run build

# ─── Stage 2: Production image ───────────────────────────────────────────────
FROM node:20-alpine AS runner

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install ONLY production dependencies (no TypeScript, ts-node, nodemon, etc.)
RUN npm ci --omit=dev

# Copy the compiled output from builder stage
COPY --from=builder /app/dist ./dist

# Expose API port
EXPOSE 5000

# Start the compiled Node.js app
CMD ["node", "dist/app.js"]
