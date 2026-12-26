*This project has been created as part of the 42 curriculum by aylamiri.*

# Inception

A containerized WordPress infrastructure built from scratch using Docker and Docker Compose, isolating **Nginx**, **WordPress (PHP-FPM)**, and **MariaDB** on a custom Debian Bookworm stack.

---

## Description

The goal of **Inception** is to broaden system administration and infrastructure knowledge by virtualizing a complete, secure web stack using Docker. Every service runs inside its own dedicated container built from custom `Dockerfile`s using a bare `debian:bookworm` base image—no pre-built application images are used.

The stack enforces:
* **HTTPS-only traffic** via Nginx using TLSv1.2 and self-signed OpenSSL certificates (port 80 is closed).
* **Service isolation** over a custom internal Docker bridge network (`inception_network`).
* **Persistent storage** via host-mapped bind mounts so database records and web files survive container destruction.

### Architecture Overview

```text
Internet / Browser (HTTPS :443)
            │
            ▼
    ┌───────────────┐
    │     nginx     │  (TLSv1.2 termination, reverse proxy)
    └───────┬───────┘
            │ FastCGI (:9000)
            ▼
    ┌───────────────┐
    │   wordpress   │  (PHP 8.2-FPM + WP-CLI)
    └───────┬───────┘
            │ MySQL (:3306)
            ▼
    ┌───────────────┐
    │    mariadb    │  (Relational Database)
    └───────────────┘
```

### Main Design Choices & Comparisons

**Use of Docker and Project Sources:**
The infrastructure is orchestrated by `srcs/docker-compose.yml` and automated via a root `Makefile`. The source tree contains three custom service directories (`nginx`, `wordpress`, and `mariadb`), each with its own `Dockerfile`, configuration files, and entrypoint bootstrap scripts that launch the primary daemon as `PID 1` in the foreground.

* **Virtual Machines vs. Docker:**
  Virtual Machines hypervise hardware and run a full guest operating system per instance, offering strong isolation at a high memory and CPU cost. Docker containers share the host Linux kernel and rely on kernel features (**Namespaces**, **Cgroups**, **Seccomp**, and **AppArmor/MAC**) to isolate processes. This makes containers lightweight, fast to start, and easy to reproduce.
* **Secrets vs. Environment Variables:**
  Environment variables are key-value pairs injected at runtime (via a `.env` file). While simple to configure, they can appear in process inspections or logs. Docker Secrets mount credentials in memory as read-only files (`/run/secrets/`) so they are never exposed as environment variables. **Design Choice:** This project uses environment variables defined in `srcs/.env` rather than Docker Secrets.
* **Docker Network vs. Host Network:**
  The Host Network removes network isolation by sharing the host's IP and port space directly, increasing collision and security risks. A custom Docker bridge network creates an isolated virtual LAN where containers resolve each other by service name (`wordpress:9000`, `mariadb:3306`) via internal DNS, exposing only port `443` to the host.
* **Docker Volumes vs. Bind Mounts:**
  Docker Volumes are managed entirely by the Docker daemon under `/var/lib/docker/volumes/`. Bind Mounts link a specific absolute path on the host filesystem directly into the container. This project uses **Bind Mounts** pointing to `/home/aylamiri/data/mariadb_data` and `/home/aylamiri/data/wordpress_data` to guarantee persistence across container rebuilds.

---

## Instructions

### Prerequisites
* Linux host (Debian Bookworm recommended)
* Docker Engine & Docker Compose
* `make`
* Host resolution configured in `/etc/hosts`:
  ```text
  127.0.0.1 aylamiri.42.fr
  ```

### Environment Setup
Create a `.env` file inside the `srcs/` directory with the following variables:

```env
DOMAIN_NAME=aylamiri.42.fr

MYSQL_DATABASE=wordpress
DATABASE_USER=wp_user
DATABASE_USER_PASSWORD=your_secure_user_pass
DATABASE_ROOT_PASSWORD=your_secure_root_pass

WP_ADMIN_USER=aylamiri
WP_ADMIN_PASSWORD=your_secure_admin_pass
WP_ADMIN_EMAIL=aylamiri@student.1337.ma

WP_USER=author_user
WP_USER_PASSWORD=your_secure_author_pass
WP_USER_EMAIL=author@student.1337.ma
```

### Usage

| Command | Description |
| :--- | :--- |
| `make` / `make up` | Creates host data directories, builds images (`--build`), and starts containers in detached mode |
| `make down` | Stops and removes running containers and the bridge network (keeps data intact) |
| `make logs` | Streams live logs from all services |
| `make clean` | Stops containers and removes networks and Docker volumes |
| `make fclean` | Full cleanup: removes containers, images, networks, and host data directories |
| `make re` | Rebuilds and restarts the entire stack |

### Accessing the Services
* **Website:** `https://aylamiri.42.fr` *(accept the self-signed certificate warning in your browser)*
* **Admin Panel:** `https://aylamiri.42.fr/wp-admin`
* **Verify port 80 is closed:** `curl -I http://127.0.0.1:80` should return `Connection refused`.

---

## Additional Documentation
* [`USER_DOC.md`](./USER_DOC.md) — Guide for end users and administrators (starting/stopping, credentials, status checks).
* [`DEV_DOC.md`](./DEV_DOC.md) — Guide for developers (setup from scratch, volume management, data persistence).

---

## Resources
* [Docker Official Documentation](https://docs.docker.com/)
* [Docker Compose Reference](https://docs.docker.com/compose/)
* [Nginx Documentation](https://nginx.org/en/docs/)
* [MariaDB Knowledge Base](https://mariadb.com/kb/en/)
* [WP-CLI Handbook](https://make.wordpress.org/cli/handbook/)

**AI Usage:** AI was used to clarify Linux kernel concepts (PID 1 foreground execution, Namespaces, Cgroups, Seccomp, AppArmor, and `overlay2`), debug Dockerfile and shell initialization behavior (including Debian's default port 80 Nginx config), and help structure the Markdown documentation files.
