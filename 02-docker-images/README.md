# Docker Images

## Status

Planned. Dockerfile practice will be added after I complete it locally.

## Learning objectives

- Understand Docker image layers and tags
- Build a small image from a Dockerfile
- Inspect image metadata
- Push an image only when I am ready to share it

## Practice plan

The planned workflow is:

```bash
docker build -t docker-hands-on-lab .
docker images
docker image inspect docker-hands-on-lab
docker run --rm docker-hands-on-lab
```

The Dockerfile and application files should be added when the implementation is complete. Commands and outputs in this topic must reflect the actual local run.
