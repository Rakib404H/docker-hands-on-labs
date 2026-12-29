# Containers and Nginx

## Status

Practiced. I completed this lab by pulling NGINX, serving a custom HTML page with a bind mount, and managing the container lifecycle.

## Objective

Run an NGINX web server inside a Docker container, serve a custom HTML page from the host, map a host port, and verify the running service.

## Lab overview

This lab demonstrates:

- Pulling the official NGINX image
- Creating and serving a custom HTML page
- Using a bind mount to keep web content outside the container
- Mapping host port `8000` to container port `80`
- Starting, checking, stopping, restarting, inspecting, and removing a container

## Concepts

**Docker** packages an application and its dependencies into containers. Containers are lightweight, portable runtime environments.

**NGINX** is a high-performance web server. It can also act as a reverse proxy, load balancer, and HTTP cache.

**Image**: a read-only template used to create containers, such as `nginx`.

**Container**: a runnable instance of an image with its own processes and isolated filesystem.

## Prerequisites

- Docker Engine or Docker Desktop
- A terminal
- A browser

## Step 1: Pull the NGINX image

```bash
docker pull nginx
```

Confirm the image is available locally:

```bash
docker images
```

## Step 2: Create the web content directory

```bash
mkdir -p ~/code/nginx-lab/html
```

The directory is used as the web root mounted into the container. Keeping content outside the container makes it possible to edit the page without entering or rebuilding the container.

## Step 3: Create the web page

From a terminal:

```bash
echo '<h1>Hello from NGINX running in Docker by Rakib!</h1>' > ~/code/nginx-lab/html/index.html
```

The repository copy of the same page is at `nginx-lab/html/index.html`.

## Step 4: Run the NGINX container

From the repository's `03-docker-containers/nginx-lab` directory:

```bash
docker run --name my-nginx \
  --volume ~/code/nginx-lab/html:/usr/share/nginx/html:ro \
  --publish 8000:80 \
  --detach nginx
```

The flags used here mean:

- `--name my-nginx`: assigns the container name `my-nginx`
- `--volume ...:ro`: bind-mounts the host HTML directory as read-only at NGINX's web root
- `--publish 8000:80`: maps host port `8000` to port `80` inside the container
- `--detach`: runs the container in the background

Open <http://localhost:8000> in a browser and confirm the page displays:

> Hello from NGINX running in Docker by Rakib!

## Step 5: Verify the setup

Check the running container:

```bash
docker ps
```

Fetch the page from the terminal:

```bash
curl http://localhost:8000
```

## Manage the container

```bash
docker stop my-nginx
docker start my-nginx
docker logs my-nginx
```

Stop and remove the container:

```bash
docker stop my-nginx
docker rm my-nginx
```

## Troubleshooting

Useful checks for this lab are:

```bash
docker ps -a
docker logs my-nginx
docker inspect my-nginx
```

If host port `8000` is already in use, choose another free port, such as `8001:80`, and update the URL accordingly.

## Screenshots

Terminal workflow showing image download, image inspection, bind mount setup, container startup, verification, and container logs:

![NGINX terminal workflow](screenshots/nginx-terminal-workflow.png)

Browser result showing the custom NGINX page:

![NGINX browser result](screenshots/nginx-browser-page.png)

## What I learned

- An official NGINX image can be pulled and run as a container.
- A bind mount lets host files be served by NGINX without rebuilding an image.
- Port mapping connects a host port to the port used by NGINX inside the container.
- `docker ps`, `curl`, and `docker logs` help verify container state and behavior.
- Containers can be stopped, started, inspected, and removed through Docker commands.
