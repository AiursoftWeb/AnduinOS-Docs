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
  if sudo ss -H -lntup "sport = :$1" | grep -q .; then
    echo "Error: port $1 is already in use:"
    sudo ss -H -lntup "sport = :$1"
    echo "Stop the conflicting service or change the port before continuing."
    return 1
  fi
  echo "Port $1 is available."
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
```

To also remove the configuration and database files, run the following commands:

```bash title="Remove the data, log, and config files"
sudo rm /swarm-vol/homeassistant -rf
```

That's it! You have successfully uninstalled Home Assistant from AnduinOS.
