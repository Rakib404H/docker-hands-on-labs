# Docker Volumes

## Status

Planned. This topic will be documented after I complete and verify volume persistence locally.

## Learning objectives

- Understand the difference between bind mounts and named volumes
- Create and inspect a named volume
- Test whether data remains after a container is removed
- Remove volumes carefully when they are no longer needed

## Practice plan

The planned workflow is:

```bash
docker volume create docker-practice-data
docker volume ls
docker volume inspect docker-practice-data
```

Use a real test container and record the commands, output, cleanup steps, and screenshots from the session.
