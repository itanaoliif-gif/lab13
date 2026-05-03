# Docker Lab: Containerizing a Three-Tier Application

## Project Overview
A simple IT ticket dashboard with three containers: Apache (reverse proxy), Flask (API), and MariaDB (database).

## Prerequisites
- Ubuntu Server 24.04
- Docker CE v29+
- Docker Compose v5.1.3+
- Git

## Getting Started
git clone https://github.com/Programming-Mellow/inet4031-testlab12.git
cd inet4031-testlab12
cp .env.example .env
nano .env
docker compose up -d

## Configuration
Copy .env.example to .env and fill in DB_ROOT_PASSWORD, DB_NAME, DB_USER, and DB_PASSWORD. This file is not in the repo for security reasons.

## Verification
Run sudo ./check-lab.sh. All 9 checks should pass.

## Feedback
Good lab for learning how multi-container apps work with Docker Compose.

## Lab 13 — Kubernetes Deployment

This application has been migrated from Docker Compose to Kubernetes using k3s.

### What Changed
Instead of Docker Compose, the app now runs inside a Kubernetes cluster. Kubernetes automatically restarts any crashed containers with no manual intervention required.

### Deploy
kubectl apply -f k8s/

### Access the Dashboard
http://<VM-IP>:30080