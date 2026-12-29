# Docker Hands-On Labs

This repository is my personal Docker learning journey. I use it to practice Docker concepts, document what I implement, and keep evidence of my hands-on work.

## Learning roadmap

| Topic | Status |
| --- | --- |
| Docker fundamentals | Planned |
| Docker images | Planned |
| Containers and Nginx | Practiced |
| Volumes | Planned |
| Container networking | Planned |
| Docker Compose | Planned |

The status table describes my learning plan, not completed experience. A topic moves from planned to practiced only after I run and document the work.

## Docker fundamentals

### Planned practice

- Understand Docker and containers
- Check Docker installation and daemon availability
- Run and inspect the `hello-world` image
- Use basic commands such as `docker images`, `docker ps`, and `docker ps -a`

The commands and evidence for this topic will be added after completing the actual practice.

## Docker images

### Planned practice

- Understand image layers and tags
- Build an image from a Dockerfile
- Inspect image metadata
- Run a locally built image

The Dockerfile and sample application will be added only after the implementation is tested locally.

## Containers and Nginx

### Status

Practiced. I pulled NGINX, ran it in a container, served a custom HTML page with a bind mount, mapped port `8000`, and tested the container lifecycle.

### Objective

Run an NGINX web server inside a Docker container, serve a custom HTML page from the host, and verify the running service.

### What I learned

- Docker packages an application and its dependencies into containers.
- A container is a runnable instance of an image.
- NGINX is a web server that can serve static pages and also perform reverse-proxy and load-balancing roles.
- A bind mount lets host files be used inside a container without rebuilding an image.
- Port mapping connects a host port to the port used by NGINX inside the container.

### Step 1: Pull the NGINX image

```bash
docker pull nginx
```

Confirm the image is available locally:

```bash
docker images
```

### Step 2: Create the web content directory

```bash
mkdir -p ~/code/nginx-lab/html
```

This directory is used as the web root mounted into the container.

### Step 3: Create the web page

```bash
echo '<h1>Hello from NGINX running in Docker by Rakib!</h1>' > ~/code/nginx-lab/html/index.html
```

Keeping the content outside the container means it can be edited without rebuilding the image.

### Step 4: Run the NGINX container

```bash
docker run --name my-nginx \
  --volume ~/code/nginx-lab/html:/usr/share/nginx/html:ro \
  --publish 8000:80 \
  --detach nginx
```

Flags used in this command:

- `--name my-nginx` assigns the container name `my-nginx`.
- `--volume ...:ro` bind-mounts the host HTML directory as read-only.
- `--publish 8000:80` maps host port `8000` to container port `80`.
- `--detach` runs the container in the background.

Open <http://localhost:8000> and confirm the page displays:

> Hello from NGINX running in Docker by Rakib!

### Step 5: Verify the setup

Check the running container:

```bash
docker ps
```

Fetch the page from the terminal:

```bash
curl http://localhost:8000
```

### Manage the container

Stop and start it:

```bash
docker stop my-nginx
docker start my-nginx
```

View container logs:

```bash
docker logs my-nginx
```

Remove it after stopping:

```bash
docker stop my-nginx
docker rm my-nginx
```

### Troubleshooting

Useful checks for this lab:

```bash
docker ps -a
docker logs my-nginx
docker inspect my-nginx
```

If host port `8000` is already in use, choose another free host port, such as `8001:80`, and update the URL accordingly.

### Screenshots

Terminal workflow showing image download, image inspection, bind mount setup, container startup, verification, and container logs:

![NGINX terminal workflow](nginx-terminal-workflow.png)

Browser result showing the custom NGINX page:

![NGINX browser result](nginx-browser-page.png)

## Docker volumes

### Planned practice

- Understand bind mounts and named volumes
- Create and inspect a named volume
- Test whether data remains after a container is removed
- Remove volumes carefully when they are no longer needed

The real commands, output, cleanup, and evidence will be added after completing this practice.

## Container networking

### Planned practice

- Understand default and user-defined bridge networks
- Inspect container network settings
- Allow containers to communicate on a user-defined network
- Use container names for service discovery

The real containers, verification commands, output, and evidence will be added after completing this practice.

## Docker Compose

### Planned practice

- Define and run a small multi-container application
- Understand Compose services, ports, volumes, and networks
- Inspect and stop a Compose application

The Compose file and application will be added only after they are available and tested locally.

## Documentation approach

For each practical topic, I will include:

- Objective and prerequisites
- Commands and configuration used
- Verification steps and expected results
- Real troubleshooting notes
- Screenshots of the actual setup or result
- Key takeaways

Screenshots are kept at the repository root and linked directly from this page. They will only be added after completing the corresponding work.
