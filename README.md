# Ridesharing Infra

This repo contains the local infrastructure for the Ridesharing microservices:
- **Postgres** (database)
- **Redis Stack** (cache + geo search + RedisInsight UI)
- **Apache Kafka (KRaft)** (message broker)

## Prerequisites
- Docker & Docker Compose installed
- At least 4GB free RAM for containers

## Running
```bash
docker compose up -d

