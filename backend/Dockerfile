FROM node:20-alpine

WORKDIR /app/backend

COPY backend/package*.json ./
RUN npm ci --omit=dev

# Copy shared proto so @grpc/proto-loader can resolve ../../shared/proto/intelligence.proto
COPY shared/proto /app/shared/proto
COPY backend /app/backend

EXPOSE 5000

CMD ["node", "src/server.js"]

