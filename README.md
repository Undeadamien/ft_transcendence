# ft_transcendence

**ft_transcendence** is a full-stack web application from the **42 curriculum**.  
It is a multiplayer **Pong platform** with real-time gameplay, user accounts, friends, tournaments, and statistics. Built using **microservices** and deployed with **Docker**.

## Features

- Real-time Pong (local & multiplayer)
- Matchmaking, lobbies & tournaments
- User authentication (JWT, 2FA)
- Friends system & online status
- Match history & player statistics

## Architecture

**Services:**

- **front** – Frontend SPA (TypeScript, Vite, Tailwind, Nginx)
- **user** – Authentication & user management
- **game** – Match & tournament management
- **logic** – Real-time game engine

Services communicate via HTTP and WebSockets.

## Tech Stack

- **Frontend:** TypeScript, Vite, Tailwind CSS
- **Backend:** Node.js, TypeScript, Prisma ORM, PostgreSQL
- **Infrastructure:** Docker, Docker Compose, Nginx

## Installation

### Requirements

- Docker & Docker Compose
- Make

### Run

```bash
make
```
