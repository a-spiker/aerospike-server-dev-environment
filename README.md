# 🛠 Aerospike Server Dev Environment (Devcontainers + macOS ARM)

This repo contains a ready-to-use **devcontainer-based development environment** for building and testing the [Aerospike Database Server](https://github.com/citrusleaf/aerospike-server) on **macOS with Apple Silicon (M1/M2/M3)** using **Docker and VSCode/Cursor**.
The repository root is mounted into the container at `/workspace` via the `workspaceMount` property, so changes made on the host are immediately reflected inside the container and vice versa.

---

## 🚀 Prerequisites

- macOS (Sonoma or later)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Cursor](https://www.cursor.so/) or [VSCode](https://code.visualstudio.com/)
- `aerospike-server` source checked out:

  ```bash
  git clone https://github.com/citrusleaf/aerospike-server.git
  ```

## Folder Structure

```
your-project-root/           # Mounted at /workspace inside the container
├── .devcontainer/
│   ├── Dockerfile           # Defines Ubuntu-based dev image
│   └── devcontainer.json    # Workspace mount, ports, and extensions config
├── aerospike-server/        # Your local source clone (clone manually)
```

## ⚙️ What This Devcontainer Provides

- Ubuntu 24.04 with:
    - All build tools pre-installed (gcc, cmake, libssl-dev, etc.)
    - SSH server (optional)
    - File descriptor limits configured
- Support for:
    - Git operations via mounted .gitconfig and .ssh keys
    - Running on ARM Mac
- Forwarded ports: 3000–3003, 8081, 22
- No automatic post-create build — you control when to build/run
- Easily customizable

## First-Time Setup

1. Open Cursor/VScode.
2. Open the root project folder (the one containing `.devcontainer/`).
3. When prompted, choose "Reopen in Container".
4. Once inside the container terminal, run:
   ```bash
   cd /workspace/aerospike-server
   ./bin/install-dependencies.sh
   git submodule update --init --recursive
   make -j$(nproc)
   ```
5. You're ready to develop, test, and run the Aerospike Server.

## Workspace & Host Config Mounting

The workspace is mounted via the top-level `workspaceMount` property:

```json
"workspaceMount": "source=${localWorkspaceFolder},target=/workspace,type=bind",
"workspaceFolder": "/workspace"
```

Git and SSH settings from the host are mounted separately:

```json
"mounts": [
  { "source": "${env:HOME}/.gitconfig", "target": "/root/.gitconfig", "type": "bind" },
  { "source": "${env:HOME}/.ssh", "target": "/root/.ssh", "type": "bind" }
]
```

## SSH Key Permissions

To avoid SSH permission errors inside the container:

```bash
chmod 600 ~/.ssh/id_*
chmod 700 ~/.ssh
```

Also ensure GitHub is added to known hosts:

```bash
ssh-keyscan github.com >> ~/.ssh/known_hosts
```

## Verifying Access

Inside the container terminal:

```bash
git config --global user.name
git config --global user.email
ssh -T git@github.com
```

## Helpful Docker Commands (optional)

To rebuild the image manually:

```bash
devcontainer build --no-cache
```

Or with Docker directly:

```bash
docker build -t aerospike-dev -f .devcontainer/Dockerfile .
```
