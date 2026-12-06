# Host Paperless-ngx

Paperless-ngx is a community-supported, open-source document management system that transforms your physical and digital documents (PDFs, scans, invoices, receipts) into a searchable online archive. It automatically runs OCR, tags and classifies documents, and makes everything full-text searchable.

To host Paperless-ngx on AnduinOS, run the following commands.

First, make sure Docker is installed on your machine. If not, you can install Docker by running the following commands:

```bash title="Install Docker"
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

Create a new folder to save the service configuration files:

```bash title="Prepare a clean directory"
# Please install Docker first
mkdir -p ~/Source/ServiceConfigs/PaperlessNgx
cd ~/Source/ServiceConfigs/PaperlessNgx
```

Make sure no other process is taking 8000 port on your machine.

```bash title="Check if the port is occupied"
function port_exist_check() {
  local pids
  pids=$(sudo ss -H -lntup "sport = :$1" | grep -oP 'pid=\K[0-9]+' | sort -u)
  if [[ -z "$pids" ]]; then
    echo "$1 is not in use"
    sleep 1
  else
    echo "Warning: $1 is occupied"
    sudo ss -H -lntup "sport = :$1"
    echo "Will kill the occupied process in 5s"
    sleep 5
    echo "$pids" | sudo xargs -r kill -9
    echo "Killed the occupied process"
    sleep 1
  fi
}

port_exist_check 8000
```

Then, create a `docker-compose.yml` file with the following content:

```bash title="Create a docker-compose.yml file"
cat << EOF > ./docker-compose.yml
version: '3.9'

services:
  webserver:
    depends_on:
      - db
      - broker
    image: ghcr.io/paperless-ngx/paperless-ngx:latest
    ports:
      - target: 8000
        published: 8000
        protocol: tcp
        mode: host
    volumes:
      - paperless-data:/usr/src/paperless/data
      - paperless-media:/usr/src/paperless/media
      - paperless-export:/usr/src/paperless/export
      - paperless-consume:/usr/src/paperless/consume
    environment:
      - PAPERLESS_REDIS=redis://broker:6379
      - PAPERLESS_DBHOST=db
      - PAPERLESS_DBNAME=paperless
      - PAPERLESS_DBUSER=paperless
      - PAPERLESS_DBPASS=changeme_paperless_password
      - PAPERLESS_SECRET_KEY=changeme_paperless_secret_key
      - PAPERLESS_URL=http://localhost:8000
      - PAPERLESS_TIME_ZONE=UTC
      - PAPERLESS_OCR_LANGUAGE=eng
      - PAPERLESS_ADMIN_USER=admin
      - PAPERLESS_ADMIN_PASSWORD=changeme_admin_password
      - PAPERLESS_ADMIN_MAIL=admin@localhost
    networks:
      - internal
    deploy:
      resources:
        limits:
          memory: 4G

  db:
    image: postgres:17-alpine
    volumes:
      - paperless-db:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: paperless
      POSTGRES_USER: paperless
      POSTGRES_PASSWORD: changeme_paperless_password
    networks:
      - internal
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -d paperless -U paperless"]
      start_period: 20s
      interval: 30s
      retries: 5
      timeout: 5s
    deploy:
      resources:
        limits:
          memory: 2G

  broker:
    image: redis:8-alpine
    volumes:
      - paperless-redis:/data
    networks:
      - internal
    deploy:
      resources:
        limits:
          memory: 1G

networks:
  internal:
    driver: overlay

volumes:
  paperless-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/paperless/data
  paperless-media:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/paperless/media
  paperless-export:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/paperless/export
  paperless-consume:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/paperless/consume
  paperless-db:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/paperless/db
  paperless-redis:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/paperless/redis
EOF
sudo mkdir -p /swarm-vol/paperless/data
sudo mkdir -p /swarm-vol/paperless/media
sudo mkdir -p /swarm-vol/paperless/export
sudo mkdir -p /swarm-vol/paperless/consume
sudo mkdir -p /swarm-vol/paperless/db
sudo mkdir -p /swarm-vol/paperless/redis
```

Make sure to replace the placeholder passwords and secret key before deploying. For multi-language OCR (for example Simplified Chinese and English), set `PAPERLESS_OCR_LANGUAGE=chi_sim+eng` and `PAPERLESS_OCR_LANGUAGES=chi-sim`.

Then, deploy the service:

```bash title="Deploy the service"
sudo docker info --format '{{.Swarm.LocalNodeState}}' | grep -q active || sudo docker swarm init --advertise-addr $(hostname -I | awk '{print $1}')
sudo docker stack deploy -c docker-compose.yml paperless --detach
```

That's it! You have successfully hosted Paperless-ngx on AnduinOS.

You can access Paperless-ngx by visiting `http://localhost:8000` in your browser and signing in with username `admin` and password `changeme_admin_password` (or the password you configured). You can also drop PDFs or scanned images directly into `/swarm-vol/paperless/consume` for automatic import.

## Uninstall

To uninstall Paperless-ngx, run the following commands:

```bash title="Uninstall Paperless-ngx"
sudo docker stack rm paperless
sleep 20 # Wait for the stack to be removed
sudo docker system prune -a --volumes -f # Clean up used volumes and images
```

To also remove the documents, database, and configuration files, run the following commands:

```bash title="Remove the data, log, and config files"
sudo rm /swarm-vol/paperless -rf
```

That's it! You have successfully uninstalled Paperless-ngx from AnduinOS.
