# Dockerized Nginx Static Website

This project demonstrates how to build a custom Docker image based on **Debian Stable Slim**, install **Nginx**, and serve a static HTML website inside a Docker container.

## Project Structure

```text
.
├── Dockerfile
├── index.html
├── image1.png
└── README.md
```

## Dockerfile Overview

The Dockerfile:

- Uses `debian:stable-slim` as the base image.
- Installs the Nginx web server.
- Copies website files into Nginx's document root (`/var/www/html`).
- Exposes port **80**.
- Runs Nginx in the foreground.

## Build the Docker Image

Run the following command from the project directory:

```bash
docker build -t mynginx .
```

## Run the Container

Start the Nginx container:

```bash
docker run -d -p 8080:80 --name my-nginx-container mynginx
```

Explanation:

- `-d` runs the container in detached mode.
- `-p 8080:80` maps port `8080` on the host to port `80` inside the container.
- `--name my-nginx-container` gives the container a custom name.
- `mynginx` is the Docker image name.

## Verify the Container

List running containers:

```bash
docker ps
```

View container logs:

```bash
docker logs my-nginx-container
```

## Access the Website

Open your browser and visit:

```text
http://localhost:8080
```

You should see the custom `index.html` page served by Nginx.

## Stop and Remove the Container

Stop the container:

```bash
docker stop my-nginx-container
```

Remove the container:

```bash
docker rm my-nginx-container
```

## Technologies Used

- Docker
- Debian Stable Slim
- Nginx
- HTML

## What I Learned

Through this project, I practiced:

- Building a custom Docker image from a Debian base image.
- Installing software using `apt`.
- Copying application files into a Docker image.
- Exposing container ports.
- Running a web server inside a Docker container.
- Serving a static website using Nginx.

## Docker Image

The Docker image is available on Docker Hub:

[https://hub.docker.com/r/bacharidocker/mynginx](https://hub.docker.com/r/bacharidocker/mynginx)

## Author

Hossein Bachari
