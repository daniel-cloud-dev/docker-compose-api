# API + PostgreSQL + Nginx with Docker Compose

A fully containerized stack with a reverse proxy, persistent database, and a Python API.

## Architecture

User → Nginx (port 80) → Flask API (port 5000) → PostgreSQL

Nginx: Reverse proxy — the only service exposed publicly

API: Flask application connecting to the database via environment variables

PostgreSQL: Data persisted using a Docker volume

## How to run locally

# 1. Clone the repository

git clone https://github.com/daniel-cloud-dev/docker-compose-api

cd your-repo

# 2. Create the environment variables file

cp .env.example .env

# Edit the .env file with your credentials.

# 3. Start the environment

docker compose up --build

Access the application at:
http://localhost

## Environment Variables

Create a .env file based on .env.example.

Variable — Description

POSTGRES_DB — Database name
POSTGRES_USER — Database user
POSTGRES_PASSWORD — Database password

## Technical Decisions

Nginx in front: The API is not exposed directly. Any new ports or services must go through the proxy.

Named volume: PostgreSQL data survives container lifecycle changes.

env_file: Credentials are kept outside the source code.

## Step 3 — Create the .env.example

This file goes to GitHub — it is the template without real values.

POSTGRES_DB=
POSTGRES_USER=
POSTGRES_PASSWORD=
DB_HOST=db
DB_NAME=
DB_USER=
DB_PASSWORD=
