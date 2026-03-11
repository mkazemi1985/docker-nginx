# Docker Nginx

This project demonstrates how to build and run a simple **Dockerized Nginx web server** with a custom HTML page.

---

## Project Structure

```text
docker-nginx
├── Dockerfile
├── README.md
└── html
    └── index.html
```

## Files:

Dockerfile: Uses the official nginx image and copies a custom HTML page into the default nginx web root.

html/index.html: Custom web page served by nginx inside the container.

## Build the Docker Image

docker build -t nginx-docker .

## Run the Container

docker run -d -p 8080:80 --name nginx-container nginx-docker
