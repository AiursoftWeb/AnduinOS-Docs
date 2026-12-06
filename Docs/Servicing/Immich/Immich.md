# Host Immich

Immich is a high-performance, self-hosted photo and video management solution. It is an open-source alternative to Google Photos with mobile backup, smart search, facial recognition, and hardware-accelerated transcoding.

To host Immich on AnduinOS, run the following commands.

First, make sure Docker is installed on your machine. If not, you can install Docker by running the following commands:

```bash title="Install Docker"
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

Create a new folder to save the service configuration files:

```bash title="Prepare a clean directory"
# Please install Docker first
mkdir -p ~/Source/ServiceConfigs/Immich
cd ~/Source/ServiceConfigs/Immich
```

Make sure no other process is taking 2283 port on your machine.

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

port_exist_check 2283
```

Then, create a `docker-compose.yml` file with the following content:

```bash title="Create a docker-compose.yml file"
cat << EOF > ./docker-compose.yml
version: '3.9'

services:
  immich-server:
    depends_on:
      - redis
      - database
    image: ghcr.io/immich-app/immich-server:release
    ports:
      - target: 2283
        published: 2283
        protocol: tcp
        mode: host
    volumes:
      - immich-upload:/data
      - /etc/localtime:/etc/localtime:ro
    environment:
      - TZ=UTC
      - DB_HOSTNAME=database
      - REDIS_HOSTNAME=redis
      - DB_DATABASE_NAME=immich
      - DB_USERNAME=postgres
      - DB_PASSWORD=ChangeMeImmichPassword123
    networks:
      - internal
    deploy:
      resources:
        limits:
          memory: 4G

  immich-machine-learning:
    image: ghcr.io/immich-app/immich-machine-learning:release
    volumes:
      - immich-model-cache:/cache
    environment:
      - TZ=UTC
      - MACHINE_LEARNING_MODEL_REVISION=v2
    networks:
      - internal
    deploy:
      resources:
        limits:
          memory: 4G

  redis:
    image: valkey/valkey:8-alpine
    volumes:
      - immich-redis:/data
    networks:
      - internal
    healthcheck:
      test: ["CMD-SHELL", "redis-cli ping | grep -q PONG || exit 1"]
    deploy:
      resources:
        limits:
          memory: 1G

  database:
    image: ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0
    volumes:
      - immich-db:/var/lib/postgresql/data
    environment:
      POSTGRES_PASSWORD: ChangeMeImmichPassword123
      POSTGRES_USER: postgres
      POSTGRES_DB: immich
      POSTGRES_INITDB_ARGS: '--data-checksums'
    networks:
      - internal
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -d immich -U postgres"]
      start_period: 20s
      interval: 30s
      retries: 5
      timeout: 5s
    deploy:
      resources:
        limits:
          memory: 4G

networks:
  internal:
    driver: overlay

volumes:
  immich-upload:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/immich/upload
  immich-model-cache:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/immich/model-cache
  immich-db:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/immich/db
  immich-redis:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/immich/redis
EOF
sudo mkdir -p /swarm-vol/immich/upload
sudo mkdir -p /swarm-vol/immich/model-cache
sudo mkdir -p /swarm-vol/immich/db
sudo mkdir -p /swarm-vol/immich/redis
```

Make sure to replace `ChangeMeImmichPassword123` with a strong password before deploying (use only alphanumeric characters `A-Za-z0-9` without special characters or spaces).

Then, deploy the service:

```bash title="Deploy the service"
sudo docker info --format '{{.Swarm.LocalNodeState}}' | grep -q active || sudo docker swarm init --advertise-addr $(hostname -I | awk '{print $1}')
sudo docker stack deploy -c docker-compose.yml immich --detach
```

That's it! You have successfully hosted Immich on AnduinOS.

You can access Immich by visiting `http://localhost:2283` in your browser and creating the initial administrator account.

## Uninstall

To uninstall Immich, run the following commands:

```bash title="Uninstall Immich"
sudo docker stack rm immich
sleep 20 # Wait for the stack to be removed
sudo docker system prune -a --volumes -f # Clean up used volumes and images
```

To also remove the uploaded photos, model cache, and database files, run the following commands:

```bash title="Remove the data, log, and config files"
sudo rm /swarm-vol/immich -rf
```

That's it! You have successfully uninstalled Immich from AnduinOS.
