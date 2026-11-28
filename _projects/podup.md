---
title: Podup
description: >-
  Check and update your Podman container images from the terminal.
status: active
repo: https://github.com/BxtGeek/podup
featured: true
tags:
  - podman
  - python
  - homelab
  - vibe-coded
---

podup compares the image each container is running against what the registry currently has for the same tag. If something is outdated, it pulls the new image and recreates the container. It is a single Python file with no third-party Python dependencies, built for homelabs that run Podman (with or without compose).

- Compares the running image with the registry without pulling it
- Works with Docker Hub, GHCR, Quay and any registry skopeo can reach
- Handles locally built images (`localhost/...`) instead of failing on them
- Recreates containers managed by podman-compose or systemd/Quadlet units
- Detects containers still running an old image after a new one was pulled
- Parallel checks, colored output, spinners, and a summary
- Confirmation prompt by default; `--yes` for unattended use
- Optional cleanup of dangling images with `--prune`

*Vibe coded: built mostly with AI assistance.*
