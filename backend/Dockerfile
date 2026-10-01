FROM node:20-slim AS builder

WORKDIR /app

# Install openssl for Prisma
RUN apt-get update -y && apt-get install -y openssl

COPY package*.json ./
COPY prisma ./prisma/

# Install all dependencies including devDependencies to build TypeScript
RUN npm ci

# Generate Prisma Client
RUN npx prisma generate

COPY . .

# Build NestJS
RUN npm run build

# Production Runner Stage
FROM node:20-slim AS runner

WORKDIR /app

RUN apt-get update -y && apt-get install -y openssl

COPY package*.json ./
COPY prisma ./prisma/

# Install production dependencies
RUN npm ci --omit=dev

# Generate Prisma Client for runner
RUN npx prisma generate

# Copy built code from builder
COPY --from=builder /app/dist ./dist

# Copy any sample data / excel files if needed by backend
COPY SkillSync_Demo_Users_and_Credentials.xlsx ./SkillSync_Demo_Users_and_Credentials.xlsx

ENV PORT=3000
ENV NODE_ENV=production

EXPOSE 3000

CMD ["node", "dist/main"]
