# 🏠 HomeServer Docker Infrastructure

This repository contains the Docker-based infrastructure for my personal home server. It aims to run various services and applications in containers, ensuring easy deployment, updates, and maintenance.

---

## 📂 Project Structure

The project includes the following stacks:

- **`homeassistant/`**: Home Assistant with a Mosquitto MQTT broker and Zigbee2MQTT.
- **`media/`**: Media-related containers: Emby, Sonarr, Radarr, Bazarr, Jackett, and qBittorrent.
- **`traefik/`**: Reverse proxy and HTTPS certificate management using Traefik (Let's Encrypt, Cloudflare DNS-01), with the following monitoring tools: Prometheus, Grafana, cAdvisor, and Node Exporter.
- **`.gitignore`**: Files ignored by Git.
- **`LICENSE`**: License information (MIT).

---

## 🚀 Installation and Usage

1. **Install Docker and Docker Compose**:

   Make sure Docker and Docker Compose are installed on your system. If not, follow the official [Docker installation guide](https://docs.docker.com/get-docker/) and [Docker Compose installation guide](https://docs.docker.com/compose/install/).

2. **Clone the repository**:
   ```bash
   git clone https://github.com/szuszinho/docker.git
   cd docker
   ```

3. **Set environment variables**:

   Each stack has its own `.env` file. Start from the `.env.empty` template where available:
   ```bash
   cp homeassistant/.env.empty homeassistant/.env
   cp media/.env.empty media/.env
   cp traefik/.env.empty traefik/.env
   ```
   The Traefik stack also needs `CF_DNS_API_TOKEN` in `traefik/.env`.

4. **Create the shared network** (use the value of `NETWORK_NAME`):
   ```bash
   docker network create proxy
   ```

5. **Configure Mosquitto**:

   Create `homeassistant/mqtt/mosquitto.conf` and a password file before the first start.

6. **Start the services**:
   ```bash
   docker compose -f traefik/docker-compose.yml up -d
   docker compose -f homeassistant/docker-compose.yml up -d
   docker compose -f media/docker-compose.yml up -d
   ```

## 🧩 Additional Information

- **License**: This project is licensed under the MIT License.

- **Contributing**: Feel free to contribute by opening pull requests or issues.

- **Contact**: For questions or suggestions, visit the GitHub Discussions page.