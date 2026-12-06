# Host Zot

Zot is a modern, lightweight, OCI-native container image registry written in Go. It comes with a built-in web UI, image search, deduplication, and automatic garbage collection in a single container, making it a clean alternative to running the traditional Docker Registry with separate UI and cleanup containers.

To host Zot on AnduinOS, run the following commands.

First, make sure Docker is installed on your machine. If not, you can install Docker by running the following commands:

```bash title="Install Docker"
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

Create a new folder to save the service configuration files:

```bash title="Prepare a clean directory"
# Please install Docker first
mkdir -p ~/Source/ServiceConfigs/Zot
cd ~/Source/ServiceConfigs/Zot
```

Make sure no other process is taking 5000 port on your machine.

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

port_exist_check 5000
```

Then, create the Zot configuration file and `docker-compose.yml`:

```bash title="Create Zot configuration and docker-compose.yml"
sudo mkdir -p /swarm-vol/zot/data
sudo mkdir -p /swarm-vol/zot/config

cat << EOF | sudo tee /swarm-vol/zot/config/config.json > /dev/null
{
  "distSpecVersion": "1.1.0",
  "storage": {
    "rootDirectory": "/var/lib/registry",
    "dedupe": true,
    "gc": true,
    "gcInterval": "24h"
  },
  "http": {
    "address": "0.0.0.0",
    "port": "5000",
    "compat": [
      "docker2s2"
    ]
  },
  "log": {
    "level": "info"
  },
  "extensions": {
    "search": {
      "enable": true
    },
    "ui": {
      "enable": true
    },
    "mgmt": {
      "enable": true
    }
  }
}
EOF

cat << EOF > ./docker-compose.yml
version: '3.9'

services:
  zot:
    image: ghcr.io/project-zot/zot:latest
    ports:
      - target: 5000
        published: 5000
        protocol: tcp
        mode: host
    volumes:
      - zot-data:/var/lib/registry
      - zot-config:/etc/zot
    deploy:
      resources:
        limits:
          memory: 2G

volumes:
  zot-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/zot/data
  zot-config:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/zot/config
EOF
```

Then, deploy the service:

```bash title="Deploy the service"
sudo docker info --format '{{.Swarm.LocalNodeState}}' | grep -q active || sudo docker swarm init --advertise-addr $(hostname -I | awk '{print $1}')
sudo docker stack deploy -c docker-compose.yml zot --detach
```

That's it! You have successfully hosted Zot on AnduinOS.

You can browse your images in the Zot web UI by visiting `http://localhost:5000` in your browser.

To test pushing an image to your local Zot registry, run:

```bash title="Push a test image"
sudo docker pull alpine:latest
sudo docker tag alpine:latest localhost:5000/alpine:latest
sudo docker push localhost:5000/alpine:latest
```

## Uninstall

To uninstall Zot, run the following commands:

```bash title="Uninstall Zot"
sudo docker stack rm zot
sleep 20 # Wait for the stack to be removed
sudo docker system prune -a --volumes -f # Clean up used volumes and images
```

To also remove the stored images and configuration files, run the following commands:

```bash title="Remove the data, log, and config files"
sudo rm /swarm-vol/zot -rf
```

That's it! You have successfully uninstalled Zot from AnduinOS.
