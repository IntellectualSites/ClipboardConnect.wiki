# Comprehensive Setup Guide for Clipboard Connect with Redis on Docker

## Introduction
This guide provides detailed steps for setting up the Clipboard Connect plugin for Minecraft with Redis. You can set up Redis using Docker, Docker Compose (manually or via setup script), or by installing Redis as a system package. Choose the option that best suits your needs.

## Prerequisites
- Docker and Docker Compose installed on your server (for Docker options). [Docker Installation Guide](https://docs.docker.com/get-docker/) | [Docker Compose Installation Guide](https://docs.docker.com/compose/install/)
- Access to a terminal and appropriate permissions to install system packages (for the system package option).
- Paper server version 1.20 or higher.
- WorldEdit plugin installed on your Minecraft server.

## Redis Setup Options

### Option A: Manual Docker Compose Setup
Manually create and configure a Redis instance using Docker Compose.

#### A.1 Creating a Redis Docker Container
Create a `docker-compose.yml` file with the following content:

```yaml
version: '3'
services:
  redis:
    image: redis:latest
    restart: always
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data

volumes:
  redis-data:
```

#### A.2 Starting Redis
Run `docker-compose up -d` in the directory with your `docker-compose.yml` file.

### Option B: Automated Docker Compose Setup via Clipboard Connect
Use the Clipboard Connect setup command to automatically generate the `docker-compose.yml` file and configure Redis.

#### B.1 Running Setup Command
In-game, use the `/clipboardconnect setup` command and follow the instructions to automatically generate the Docker Compose file and start Redis.

### Option C: Setting Up Redis as a System Package
Install and configure Redis directly on your system using package management tools.

#### C.1 Installing Redis
Use your system's package manager to install Redis. For example, on Ubuntu:

```bash
sudo apt-get update
sudo apt-get install redis-server
```

#### C.2 Configuring Redis
Configure Redis as needed for your environment, ensuring it is set to start on boot.

## Configuring Clipboard Connect
With Redis running (regardless of the chosen option), configure Clipboard Connect to use this Redis instance. Use the `/clipboardconnect setup` command in-game and set the Redis server details as prompted.

## Verifying the Setup
Test saving and loading clipboards to ensure successful connectivity and functionality with Redis.

## Maintenance and Monitoring
Regularly monitor your Redis instance and Minecraft server. Back up your Redis data periodically for Option C.

## Conclusion
Your Clipboard Connect is now running with Redis. This setup enhances your Minecraft server's functionality, allowing efficient clipboard synchronization across multiple servers. Keep Docker images, system packages, and the Clipboard Connect plugin updated for optimal performance.
