To install hroot, we will provide you a fork (a github copy) of our main repository. For help see [Fork a Repo](https://help.github.com/articles/fork-a-repo).

This way, you can commit your configuration changes to your own repository and add to or change the code without interfering with the code of the main repository. To get updates added to the main repository after your fork, see the above help page "Step 3" and "Pull in upstream changes".

### Prerequisites

To run hroot, there are some prerequisites. First of all, we assume you will be running a server with linux, this documentation was written and checked using Ubuntu Server 12.04.3 LTS (http://www.ubuntu.com). Most of the documentation should apply to other Unix/Linux derivatives, and we are currently running hroot on Ubuntu 22 LTS with no issues. We have no experience of installing hroot in a windows environment, please share your experience if you try. Most steps except the steps involving production setup can also be performed on MacOS, in fact most of the development work is done on Mac.

[[Ruby and the RVM]]

[[MySQL]]

[[Git]]

### Installation and Configuration

[[Getting the source, Gem installation and database setup]]

[[Starting a local server and running automated tests]]

[[Basic configuration]]

[[Language configuration and timezone]]

[[Production server with Phusion Passenger]]

[[Cronjob for background task]]

---

## 🛠️ Docker Deployment (Recommended for v4.0+)

Starting with version 4.0, `hroot` supports simplified deployment and management using **Docker** and **Docker Compose**. This isolates dependencies and avoids the manual configuration of Ruby/passenger on the host server.

### 1. Requirements
- **Hardware**: At least 2GB RAM.
- **Docker**: Docker and Docker Compose v2 installed.

### 2. Configure Environment
1. Copy the environment template: `cp .env.example .env`
2. Generate a secure secret base key by running `bundle exec rails secret` (or generating a random 64-character hex string) and paste it under `SECRET_KEY_BASE` in `.env`.
3. Set your `APP_DOMAIN`, `CONTACT_EMAIL`, `SENDER_EMAIL`, and database credentials in `.env`.

### 3. Start Containers
Choose the compose configuration that fits your infrastructure:
- **Standard Setup (Single Instance)**:
  ```bash
  docker compose up -d
  ```
- **Shared Proxy Setup (Multiple Labs on One Server)**:
  ```bash
  docker compose -f docker-compose.yml -f docker/overrides/shared-proxy.yml up -d
  ```
- **App & DB only (with external Host-Nginx)**:
  ```bash
  docker compose -f docker-compose.yml -f docker/overrides/app-only.yml up -d
  ```

### 4. Automatic Setup
After launching the containers, run the setup script to execute database migrations and initialize the administrator account:
```bash
docker compose exec web bin/docker-setup
```