# Docker Hands-On Labs

This repository is my personal Docker learning journey. I use it to practice Docker concepts, document what I implement, and keep evidence of my hands-on work.

I am currently learning Docker as a beginner and will add new topics as I practice them. The goal is to learn step by step rather than presenting myself as an experienced Docker engineer.

## Learning roadmap

| Topic | Status |
| --- | --- |
| [Docker fundamentals](01-docker-fundamentals/README.md) | Planned |
| [Docker images](02-docker-images/README.md) | Planned |
| [Containers and Nginx](03-docker-containers/README.md) | Ready to practice |
| [Volumes](04-docker-volumes/README.md) | Planned |
| [Container networking](05-docker-networking/README.md) | Planned |
| [Docker Compose](06-docker-compose/README.md) | Planned |

The status table describes my learning plan, not completed experience. A topic moves from planned to practiced only after I run and document the work.

## Getting started

Install Docker Engine or Docker Desktop, then clone the repository:

```bash
git clone https://github.com/Rakib404H/docker-hands-on-labs.git
cd docker-hands-on-labs
```

Confirm Docker is available:

```bash
docker --version
docker run hello-world
```

## Documentation approach

For each practical topic, I aim to include:

- Objective and prerequisites
- Commands and configuration used
- Verification steps and expected results
- Real troubleshooting notes
- Screenshots of the actual setup or result
- Key takeaways

Screenshots are stored in the relevant topic's `screenshots/` directory and linked with relative Markdown paths. I will add screenshots only after completing the corresponding work.

## Repository structure

```text
docker-hands-on-labs/
├── 01-docker-fundamentals/
├── 02-docker-images/
├── 03-docker-containers/
│   └── nginx-lab/
├── 04-docker-volumes/
├── 05-docker-networking/
└── 06-docker-compose/
```
