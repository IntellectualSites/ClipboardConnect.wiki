# Clipboard Connect Setup Guide

## Introduction
This guide will walk you through setting up the Clipboard Connect plugin for Minecraft with Redis using Docker and Docker Compose. This setup is ideal for a stable and efficient environment for clipboard synchronization.

## Prerequisites
- Docker and Docker Compose installed on your server.
- Paper server version 1.20 or higher.
- WorldEdit plugin installed on your Minecraft server.

## Step 1: Setting Up Redis with Docker
First, we need to set up a Redis instance using Docker. This instance will be used by Clipboard Connect for clipboard data storage.

### 1.1 Creating a Redis Docker Container
Create a file named `docker-compose.yml` in your preferred directory and add the following content:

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

### 1.2 Starting Redis
Run the following command in the directory where your `docker-compose.yml` file is located:

```bash
docker-compose up -d
```

This command will download the Redis image and start a Redis container.

## Step 2: Configuring Clipboard Connect
With Redis running, you can now configure Clipboard Connect to use this Redis instance.

### 2.1 Accessing Clipboard Connect Configuration
Use the `/clipboardconnect setup` command in-game to start the configuration process.

### 2.2 Setting Redis Details
Set the Redis server details as prompted by the setup wizard. Typically, this will include the host (your Docker host IP), port (default is 6379), and any authentication details if you've set them.

## Step 3: Verifying the Setup
Once configured, test the functionality by saving and loading clipboards. Make sure that the operations are successful and that there are no connectivity issues with Redis.

## Step 4: Maintenance and Monitoring
Regularly monitor the Docker container and your Minecraft server to ensure everything is running smoothly. Back up your Redis data periodically.

## Conclusion
You now have Clipboard Connect running with Redis in a Dockerized environment. This setup provides a robust and scalable solution for managing WorldEdit clipboards across multiple Minecraft servers.

Remember to keep your Docker images and Clipboard Connect plugin updated for the best performance and security.
