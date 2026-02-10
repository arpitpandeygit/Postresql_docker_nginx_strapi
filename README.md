PROJECT NAME
PostgreSQL + Docker + Nginx + Strapi Setup

OVERVIEW
This project demonstrates how to run a Strapi CMS application using Docker with:

PostgreSQL as the database

Nginx as a reverse proxy

A single user-defined Docker network

Access to Strapi Admin via http://localhost/admin

The setup is suitable for local development and understanding production-style containerized architecture.

TECH STACK

Strapi v5

PostgreSQL 15

Nginx (Alpine)

Docker & Docker Compose

Node.js 20


ARCHITECTURE

All services run inside a single Docker network: strapi-net

Nginx listens on port 80 and forwards requests to Strapi

Strapi runs internally on port 1337

PostgreSQL is only accessible inside the Docker network

Flow:
Browser → Nginx (port 80) → Strapi (1337) → PostgreSQL (5432)

PREREQUISITES

Docker installed

Docker Compose installed

Git installed

SETUP INSTRUCTIONS

Clone the repository

git clone https://github.com/arpitpandeygit/Postresql_docker_nginx_strapi.git

cd nginx-docker-strapi

Build and start containers

docker compose up -d --build

Verify running containers

docker ps

You should see three containers running:

postgres

strapi

nginx

ACCESSING STRAPI

Open your browser and visit:

http://localhost/admin

Create the admin user on first launch and start using Strapi.

ENVIRONMENT DETAILS

PostgreSQL Configuration:

Database: strapi

Username: strapi

Password: strapi123

These values are defined in docker-compose.yml and passed to Strapi via environment variables.

NGINX ROLE

Acts as a reverse proxy

Maps host port 80 to Strapi internal service

Allows clean access without exposing port 1337

STOPPING THE SETUP

To stop containers:

docker compose down

To remove volumes and reset database:

docker compose down -v

KNOWN NOTES

node_modules are installed inside the container

sharp and pg dependencies are included for Strapi compatibility

PostgreSQL is used instead of SQLite for production-like behavior

DEMO & COLLABORATION

A Loom video demonstrates the working setup

Pull Request raised using feature branch workflow

Follows industry best practices for Docker-based deployments

AUTHOR

Arpit Pandey
