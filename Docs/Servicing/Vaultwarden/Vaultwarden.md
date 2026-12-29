# Host Vaultwarden

Vaultwarden is an unofficial Bitwarden compatible server written in Rust. It is a lightweight alternative to the official Bitwarden server that allows you to self-host your password manager. It is compatible with all Bitwarden clients, including mobile apps, browser extensions, and desktop apps.

To host Vaultwarden on AnduinOS, run the following commands.

First, make sure Docker is installed on your machine. If not, you can install Docker by running the following commands:

```bash title="Install Docker"
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

Create a new folder to save the service configuration files:

```bash title="Prepare a clean directory"
# Please install Docker first
mkdir -p ~/Source/ServiceConfigs/Vaultwarden
cd ~/Source/ServiceConfigs/Vaultwarden
```

Make sure no other process is taking 80 port on your machine.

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

port_exist_check 80
```

Then, create a `docker-compose.yml` file with the following content:

```bash title="Create a docker-compose.yml file"
cat << EOF > ./docker-compose.yml
version: '3.9'

services:
  app:
    image: vaultwarden/server:latest
    volumes:
      - vaultwarden-data:/data/
    ports:
      - target: 80
        published: 80
        protocol: tcp
        mode: host
    environment:
      - DOMAIN=http://localhost
    deploy:
      resources:
        limits:
          memory: 4G

volumes:
  vaultwarden-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/vaultwarden/data
EOF
sudo mkdir -p /swarm-vol/vaultwarden/data
```

Then, deploy the service:

```bash title="Deploy the service"
sudo docker info --format '{{.Swarm.LocalNodeState}}' | grep -q active || sudo docker swarm init --advertise-addr $(hostname -I | awk '{print $1}')
sudo docker stack deploy -c docker-compose.yml vaultwarden --detach
```

That's it! You have successfully hosted Vaultwarden on AnduinOS.

You can access Vaultwarden by visiting `http://localhost` in your browser.

Open the web interface to register your account. The `/admin` panel is disabled by default; to enable it, set an `ADMIN_TOKEN` environment variable (recommended as an Argon2id hash) in `docker-compose.yml` and redeploy.

## Uninstall

To uninstall Vaultwarden, run the following commands:

```bash title="Uninstall Vaultwarden"
sudo docker stack rm vaultwarden
```

To also remove the data files, run the following commands:

```bash title="Remove the data files"
sudo rm /swarm-vol/vaultwarden -rf
```

That's it! You have successfully uninstalled Vaultwarden from AnduinOS.
