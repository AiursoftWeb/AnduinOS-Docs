# Host n8n

n8n is a self-hosted workflow automation and AI agent orchestration platform. It lets you visually connect APIs, webhooks, databases, and local AI models (such as Ollama) with hundreds of built-in integrations, offering a flexible self-hosted alternative to Zapier and Make.

To host n8n on AnduinOS, run the following commands.

First, make sure Docker is installed on your machine. If not, you can install Docker by running the following commands:

```bash title="Install Docker"
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

Create a new folder to save the service configuration files:

```bash title="Prepare a clean directory"
# Please install Docker first
mkdir -p ~/Source/ServiceConfigs/n8n
cd ~/Source/ServiceConfigs/n8n
```

Make sure no other process is taking 5678 port on your machine.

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

port_exist_check 5678
```

Then, create a `docker-compose.yml` file with the following content:

```bash title="Create a docker-compose.yml file"
cat << EOF > ./docker-compose.yml
version: '3.9'

services:
  n8n:
    image: n8nio/n8n:latest
    ports:
      - target: 5678
        published: 5678
        protocol: tcp
        mode: host
    volumes:
      - n8n-data:/home/node/.n8n
    environment:
      - TZ=UTC
      - GENERIC_TIMEZONE=UTC
      - N8N_SECURE_COOKIE=false
    deploy:
      resources:
        limits:
          memory: 2G

volumes:
  n8n-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/n8n/data
EOF
sudo mkdir -p /swarm-vol/n8n/data
sudo chown -R 1000:1000 /swarm-vol/n8n/data
```

Then, deploy the service:

```bash title="Deploy the service"
sudo docker info --format '{{.Swarm.LocalNodeState}}' | grep -q active || sudo docker swarm init --advertise-addr $(hostname -I | awk '{print $1}')
sudo docker stack deploy -c docker-compose.yml n8n --detach
```

That's it! You have successfully hosted n8n on AnduinOS.

You can access n8n by visiting `http://localhost:5678` in your browser and creating the initial owner account.

## Uninstall

To uninstall n8n, run the following commands:

```bash title="Uninstall n8n"
sudo docker stack rm n8n
sleep 20 # Wait for the stack to be removed
sudo docker system prune -a --volumes -f # Clean up used volumes and images
```

To also remove the workflow data and credentials, run the following commands:

```bash title="Remove the data, log, and config files"
sudo rm /swarm-vol/n8n -rf
```

That's it! You have successfully uninstalled n8n from AnduinOS.
