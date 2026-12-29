# Containers and Nginx

## Status

Ready to practice. The files in `nginx-lab/` support a simple Nginx container using a bind mount.

## Objective

Run the official Nginx image, serve a local HTML file from the host, and verify the container through the browser and Docker commands.

## Prerequisites

- Docker Engine or Docker Desktop running
- A terminal
- A browser

## Run the Nginx lab

From the repository root:

```bash
cd 03-docker-containers/nginx-lab
docker run --name docker-nginx \
  --publish 8080:80 \
  --mount type=bind,source="$(pwd)/html",target=/usr/share/nginx/html,readonly \
  --detach nginx:alpine
```

Open <http://localhost:8080> and confirm the page titled **Docker Nginx Practice** appears.

## Verify the container

```bash
docker ps
docker logs docker-nginx
curl http://localhost:8080
docker inspect docker-nginx
```

## Stop and remove the container

```bash
docker stop docker-nginx
docker rm docker-nginx
```

## Restart policy practice

To test a restart policy, use:

```bash
docker run --name docker-nginx \
  --publish 8080:80 \
  --mount type=bind,source="$(pwd)/html",target=/usr/share/nginx/html,readonly \
  --restart unless-stopped \
  --detach nginx:alpine
```

This policy means Docker will try to restart the container unless it was explicitly stopped. It does not replace a complete service-management setup.

## Bind mount behavior

The host directory `html/` is mounted into Nginx's default web root. Editing `html/index.html` updates the served content without rebuilding an image. The mount is read-only inside the container.

## Troubleshooting

Record only problems encountered during the actual practice. Useful checks include:

```bash
docker ps -a
docker logs docker-nginx
docker inspect docker-nginx
```

If port `8080` is in use, inspect the listening process and choose another free host port, for example `8081:80`.

## Screenshots

After running the lab, add relevant screenshots to `screenshots/`:

- `docker-nginx-running.png`
- `nginx-browser-page.png`
- `docker-nginx-inspect.png`

Use descriptive filenames and add relative links here only after the screenshots exist.
