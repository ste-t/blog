+++
date = '2026-11-05T12:00:00+01:00'
draft = false
title = 'Running a dockerized Openworld server on an ARM64 CPU'

translationKey = 'openworld-server-arm64-dockerized'
+++

An experimental guide to running the Openworld Linux dedicated server on an ARM64 compute instance, using Docker and Box64.

## Introduction

[Openworld](https://play-openworld.com) is still a relatively young game, and its Linux server executable is currently only distributed for x86-64. I wanted to host my own dedicated server on an Ampere-based ARM64 VPS rather than rent an x86-64 machine.

Fortunately, it is possible to run it on ARM64 using [Box64](https://github.com/ptitSeb/box64), an x86-64 userspace compatibility layer with dynamic recompilation.

This guide documents my working setup, including an important configuration issue I encountered during testing.

## Tested environment

| Component           | Configuration          |
|---------------------|------------------------|
| CPU                 | Ampere Neoverse-N1     |
| Container runtime   | Docker Compose         |
| Compatibility layer | Box64 v0.4.5 (e86a766) |
| Game server         | Openworld a1.1.3       |

## Understanding the architecture

The Openworld Linux dedicated server executable is an x86-64 ELF binary. It cannot run natively on an ARM64 system.

Box64 solves this by translating x86-64 userspace instructions into instructions that can execute on the ARM64 processor. Its dynamic recompiler (dynarec) helps improve performance.

Docker makes the server easy to deploy, isolate, update, and manage without cluttering the host system.

## Laying out the directories

The Docker Compose project lives under `/opt/openworld`.

```bash
sudo mkdir /opt/openworld
sudo chown "$USER:$USER" /opt/openworld
chmod 750 /opt/openworld
cd /opt/openworld
```

The dedicated server is distributed through the game launcher. A directory named `openworld-server-<version>` will be generated. You can then move it to your server and into your Compose project as you wish (using tar and SFTP, for instance). My Compose configuration binds the `server` directory, which on my machine is a symlink to the aforementioned directory, allowing for greater flexibility in testing.

```bash
ln -s openworld-server-a1.1.3 server
sudo chown -R 10001:10001 openworld-server-a1.1.3
sudo chmod 750 openworld-server-a1.1.3
```

The final directory structure is:

```bash-session
/opt/openworld
├── compose.yaml
├── Dockerfile
├── openworld-server-a1.1.3
└── server -> openworld-server-a1.1.3/
```

## Building the Docker image

I built a Docker image based on Ubuntu 26.04 LTS.

```bash
vim Dockerfile
```

```dockerfile
FROM ubuntu:26.04

ENV DEBIAN_FRONTEND=noninteractive

# Build deps
RUN apt-get update && apt-get install -y \
    git \
    cmake \
    build-essential \
    python3 \
    curl \
    zlib1g-dev \
    libcurl4 \
    libstdc++6 \
    && rm -rf /var/lib/apt/lists/*

# Build Box64
RUN git clone --revision e86a766cbe1e147fd90ff8248e2bf9beb007ff8e \
       --depth 1 https://github.com/ptitSeb/box64.git /tmp/box64 \
    && cmake -S /tmp/box64 -B /tmp/box64/build \
       -D ARM_DYNAREC=ON \
       -D CMAKE_BUILD_TYPE=RelWithDebInfo \
    && cmake --build /tmp/box64/build -j2 \
    && cmake --install /tmp/box64/build \
    && rm -rf /tmp/box64

RUN useradd --uid 10001 --create-home openworld

WORKDIR /opt/openworld
USER 10001:10001

STOPSIGNAL SIGINT

CMD ["box64", "./openworld-server"]
```

Note that `STOPSIGNAL SIGINT` allows the server to shut down gracefully before stopping the container.

## Docker Compose

```bash
vim compose.yaml
```

```yaml
services:
  openworld:
    container_name: openworld
    platform: linux/arm64

    build: .

    restart: unless-stopped
    init: true

    stop_signal: SIGINT
    stop_grace_period: 90s

    volumes:
      - ./server:/opt/openworld:Z

    ports:
      - "24710:24710/udp"
      # - "127.0.0.1:24711:24711/tcp"

    security_opt:
      - no-new-privileges:true

    cap_drop:
      - ALL
```

A few details worth explaining:

- `:Z` applies a private SELinux label to the mounted directory.
- `USER 10001:10001` avoids running the game server as root.
- `stop_signal: SIGINT` is important because Openworld saves its world when it receives Ctrl+C.
- `stop_grace_period: 90s` gives it time to shut down cleanly.
- `ports:` does not expose the dashboard port; you could use a Docker bridge network and Caddy to handle the web dashboard.

## Server configuration

The most important configuration detail I discovered for my machine is in `server/server.json`. My working performance configuration is:

```json
"performance": {
  "workerThreads": 2,
  "streamingBudgetBps": 20000000,
  "autosaveSeconds": 300
}
```

The default config included `"workerThreads": 0`. With this setting, the server started, advertised itself, authenticated players and exchanged network packets. However, clients remained stuck at "Arriving on the planet...". The client log contained this error:

```bash-session
prechargement du voisinage physique du joueur impossible (pool bloque ?)
```

In English: "Preloading the player's physical neighborhood failed (pool blocked?)".

The server was running on a VPS with two available vCPUs. The process had 77 threads, but only one was consistently consuming an entire CPU core. Changing that setting fixed the player initialization problem.

I cannot yet say whether this is a general Box64 compatibility issue, a limitation of automatic worker allocation, or an Openworld alpha bug. But explicitly setting the worker count to match the available vCPUs worked on my system.

## Networking and firewall

The Openworld game server uses UDP port 24710 by default.

Make sure it is allowed through:
- The VPS provider's network firewall or security rules.
- The operating system firewall.
- Docker's published ports.

The web dashboard uses TCP port 24711. I deliberately did not bind it.

## Starting and managing the server

Build and start the container:

```bash
sudo docker compose up -d --build
```

Follow the logs:

```bash
sudo docker compose logs -f openworld
```

Check resource usage:

```bash
sudo docker stats openworld
```

Stop the server cleanly:

```bash
sudo docker compose stop
```

## World generation and CPU usage

Initial world generation can be very CPU-intensive.

On my ARM64 instance, the server initially saturated the available CPU resources. I also observed high CPU usage during initial world creation on my desktop computer.

To investigate, I generated a world separately on my desktop and uploaded the resulting `owserver_data` directory to the server, replacing its existing world data. This reduced the server's CPU consumption from approximately 100% host CPU usage to around 50%.

## Current limitations and observations

This setup works, but there are some caveats:

- Box64 introduces CPU overhead compared with running the x86-64 executable natively.
- Openworld is still in alpha, so server behavior and configuration options may change.
- The configuration described here has only been tested on the specific environment listed above.
- The worker-thread setting may need further investigation by the Openworld developers.

## Conclusions

Running an Openworld dedicated server on an ARM64 machine is possible using Docker and Box64, even though the available Linux server binary targets x86-64.

The most important lesson from my testing was that setting workerThreads explicitly to 2 resolved a player initialization failure on my two-vCPU server.

Hopefully this guide saves someone else a few hours of debugging, and perhaps helps the Openworld developers investigate the behavior of automatic worker allocation.

If you try this setup on different ARM hardware, I'd be interested in hearing about your results.
