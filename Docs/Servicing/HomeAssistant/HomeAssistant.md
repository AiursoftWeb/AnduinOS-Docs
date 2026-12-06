# Host Home Assistant

Home Assistant is an open-source home automation platform that puts local control and privacy first. It integrates with thousands of smart home devices, sensors, lights, and appliances so you can monitor and automate everything from one local dashboard.

To host Home Assistant on AnduinOS, run the following commands.

First, make sure Docker is installed on your machine. If not, you can install Docker by running the following commands:

```bash title="Install Docker"
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

Create a new folder to save the service configuration files:

```bash title="Prepare a clean directory"
# Please install Docker first
mkdir -p ~/Source/ServiceConfigs/HomeAssistant
cd ~/Source/ServiceConfigs/HomeAssistant
```

Make sure no other process is taking 8123 port on your machine.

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

port_exist_check 8123
```

Then, create a `docker-compose.yml` file with the following content:

```bash title="Create a docker-compose.yml file"
cat << EOF > ./docker-compose.yml
version: '3.9'

services:
  homeassistant:
    image: ghcr.io/home-assistant/home-assistant:stable
    ports:
      - target: 8123
        published: 8123
        protocol: tcp
        mode: host
    volumes:
      - homeassistant-config:/config
      - /etc/localtime:/etc/localtime:ro
    environment:
      - TZ=UTC
    deploy:
      resources:
        limits:
          memory: 4G

volumes:
  homeassistant-config:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/homeassistant/config
EOF
sudo mkdir -p /swarm-vol/homeassistant/config
```

Then, deploy the service:

```bash title="Deploy the service"
sudo docker info --format '{{.Swarm.LocalNodeState}}' | grep -q active || sudo docker swarm init --advertise-addr $(hostname -I | awk '{print $1}')
sudo docker stack deploy -c docker-compose.yml homeassistant --detach
```

That's it! You have successfully hosted Home Assistant on AnduinOS.

You can access Home Assistant by visiting `http://localhost:8123` in your browser and completing the onboarding wizard.

!!! tip "Local device auto-discovery (Optional)"

    If you need mDNS, UPnP, or HomeKit auto-discovery on your local network, you can attach the service to Docker's built-in `host` network by adding `networks: [host]` on the service and `networks: { host: { external: true } }` at the bottom of `docker-compose.yml` (removing the `ports:` section).

## Uninstall

To uninstall Home Assistant, run the following commands:

```bash title="Uninstall Home Assistant"
sudo docker stack rm homeassistant
sleep 20 # Wait for the stack to be removed
sudo docker system prune -a --volumes -f # Clean up used volumes and images
```

To also remove the configuration and database files, run the following commands:

```bash title="Remove the data, log, and config files"
sudo rm /swarm-vol/homeassistant -rf
```

That's it! You have successfully uninstalled Home Assistant from AnduinOS.
