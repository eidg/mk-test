# Simple Docker Demo App

A simple HTML page containerized with Docker for demonstration purposes.

## Files

- `index.html` - Simple HTML page that displays "Hi, Marissa!"
- `Dockerfile` - Docker configuration to serve the HTML with nginx
- `docker-compose.yml` - Docker Compose configuration for easy container management

## How to Run

### Option 1: Using Docker Compose (Recommended)

1. **Build and run with docker-compose:**
   ```bash
   docker-compose build && docker-compose up
   ```

2. **Open your browser and visit:**
   ```
   http://localhost:3000
   ```

### Option 2: Using Docker directly

1. **Build the Docker image:**
   ```bash
   docker build -t simple-app .
   ```

2. **Run the container:**
   ```bash
   docker run -p 3000:80 simple-app
   ```

3. **Open your browser and visit:**
   ```
   http://localhost:3000
   ```

You should see "Hi, Marissa!" displayed on the page.

## How it Works

- The Dockerfile uses nginx (Alpine Linux) as the base image
- It copies the HTML file to nginx's default web directory
- nginx serves the HTML file on port 80 inside the container
- We map port 3000 on the host to port 80 in the container

## Stopping the Container

### If using Docker Compose:
```bash
docker-compose down
```

### If using Docker directly:
Press `Ctrl+C` in the terminal where the container is running, or run:
```bash
docker stop <container_id>
```
