FROM node:20-alpine

WORKDIR /app

# Copy package files
COPY package.json* ./

# Install dependencies
RUN npm install

# Copy application code
COPY . .

# Expose port
EXPOSE 5173

# Health check
HEALTHCHECK --interval=10s --timeout=5s --retries=5 \
    CMD wget -q -O- http://localhost:5173 || exit 1

# Run development server
CMD ["npm", "run", "dev"]
