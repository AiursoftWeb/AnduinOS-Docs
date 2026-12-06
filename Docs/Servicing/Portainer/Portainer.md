# Host Portainer

Portainer CE is a lightweight, web-based management UI for Docker and Docker Swarm. Once you host several services on AnduinOS, Portainer makes it easy to inspect running stacks, view container logs, monitor resource usage, and restart or update services from your browser.

To host Portainer on AnduinOS, run the following commands.

First, make sure Docker is installed on your machine. If not, you can install Docker by running the following commands:

```bash title="Install Docker"
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

Create a new folder to save the service configuration files:

```bash title="Prepare a clean directory"
# Please install Docker first
mkdir -p ~/Source/ServiceConfigs/Portainer
cd ~/Source/ServiceConfigs/Portainer
```

Make sure no other process is taking 9000 port on your machine.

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

port_exist_check 9000
```

Then, create a `docker-compose.yml` file with the following content:

```bash title="Create a docker-compose.yml file"
cat << EOF > ./docker-compose.yml
version: '3.9'

services:
  portainer:
    image: portainer/portainer-ce:lts
    ports:
      - target: 9000
        published: 9000
        protocol: tcp
        mode: host
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer-data:/data
    deploy:
      resources:
        limits:
          memory: 1G

volumes:
  portainer-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/portainer/data
EOF
sudo mkdir -p /swarm-vol/portainer/data
```

Then, deploy the service:

```bash title="Deploy the service"
sudo docker info --format '{{.Swarm.LocalNodeState}}' | grep -q active || sudo docker swarm init --advertise-addr $(hostname -I | awk '{print $1}')
sudo docker stack deploy -c docker-compose.yml portainer --detach
```

That's it! You have successfully hosted Portainer on AnduinOS.

You can access Portainer by visiting `http://localhost:9000` in your browser and creating the initial administrator account.

!!! note "Initial setup timeout"

    For security, Portainer locks the initial setup page if no administrator account is created within 5 minutes of startup. If that happens, restart the service with `sudo docker service update --force portainer_portainer` and refresh the page.

## Uninstall

To uninstall Portainer, run the following commands:

```bash title="Uninstall Portainer"
sudo docker stack rm portainer
sleep 20 # Wait for the stack to be removed
sudo docker system prune -a --volumes -f # Clean up used volumes and images
```

To also remove the data and configuration files, run the following commands:

```bash title="Remove the data, log, and config files"
sudo rm /swarm-vol/portainer -rf
```

That's it! You have successfully uninstalled Portainer from AnduinOS.
