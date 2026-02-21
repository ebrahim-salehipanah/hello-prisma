# Hello Prisma – Learning Prisma ORM

This is my first project using Prisma ORM.  
The goal of this project is to explore how Prisma works with a Node.js backend and a relational database.

In this project, I experiment with:
- Defining Prisma schema models
- Running migrations
- Performing CRUD operations
- Connecting Prisma to a database


## Features

- Prisma ORM with custom output directory (`generated/prisma`)
- PostgreSQL database (via Docker)
- TypeScript with ES modules
- Sample User/Post models with relations

## Prerequisites

- Node.js 18+
- Docker and Docker Compose
- pnpm (recommended) or npm

## Setup

1. **Install dependencies:**
   ```bash
   pnpm install
   ```

2. **Start the PostgreSQL database:**
   ```bash
   docker-compose up -d
   ```

3. **Run database migrations:**
   ```bash
   pnpm prisma:migrate
   ```

4. **Generate Prisma Client:**
   ```bash
   pnpm prisma:generate
   ```

## Usage

Run the sample script that creates a user with a post:

```bash
pnpm start
```

This will:
- Create a user "Alice" with a published post
- Fetch and display all users with their posts

## Available Scripts

| Command | Description |
|---------|-------------|
| `pnpm start` | Run the sample script |
| `pnpm prisma:generate` | Generate Prisma Client |
| `pnpm prisma:migrate` | Run database migrations |

## Project Structure

```
test-prisma/
├── lib/
│   └── prisma.ts      # Prisma client instance
├── prisma/
│   ├── schema.prisma  # Prisma schema
│   └── migrations/    # Database migrations
├── generated/
│   └── prisma/        # Generated Prisma Client
├── docker-compose.yml # PostgreSQL container config
├── script.ts          # Sample script
└── prisma.config.ts   # Prisma configuration
```

## Database Schema

The schema defines two related models:

- **User**: `id`, `email`, `name`, `posts`
- **Post**: `id`, `title`, `content`, `published`, `authorId`

## Stopping the Database

```bash
docker-compose down
```

To also remove all data:
```bash
docker-compose down -v
```
