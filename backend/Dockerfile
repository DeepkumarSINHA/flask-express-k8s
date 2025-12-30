# 1. Base image (Node.js runtime)
FROM node:18-alpine

# 2. Set working directory
WORKDIR /app

# 3. Copy package files
COPY app/package*.json ./

# 4. Install dependencies
RUN npm install

# 5. Copy application code
COPY app/ .

# 6. Expose Express port
EXPOSE 3000

# 7. Start Express server
CMD ["node", "index.js"]
