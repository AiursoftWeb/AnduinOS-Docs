# Host Verdaccio

Verdaccio is a lightweight and free private npm proxy registry. It allows you to host your own private npm packages and cache public npm packages locally. Verdaccio is a self-hosted alternative to services like npm Enterprise, Artifactory, and GitHub Packages, giving your team a fast and private package registry.

To host Verdaccio on AnduinOS, run the following commands.

First, make sure Docker is installed on your machine. If not, you can install Docker by running the following commands:

```bash title="Install Docker"
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

Create a new folder to save the service configuration files:

```bash title="Prepare a clean directory"
# Please install Docker first
mkdir -p ~/Source/ServiceConfigs/Verdaccio
cd ~/Source/ServiceConfigs/Verdaccio
```

Make sure no other process is taking 4873 port on your machine.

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

port_exist_check 4873
```

Then, create a `docker-compose.yml` file with the following content:

```bash title="Create a docker-compose.yml file"
cat << EOF > ./docker-compose.yml
version: '3.9'

services:
  verdaccio:
    image: verdaccio/verdaccio
    volumes:
      - verdaccio-storage:/verdaccio/storage
    ports:
      - target: 4873
        published: 4873
        protocol: tcp
        mode: host
    deploy:
      resources:
        limits:
          memory: 2G

volumes:
  verdaccio-storage:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/verdaccio/storage
EOF
sudo mkdir -p /swarm-vol/verdaccio/storage
sudo chown -R 10001:65533 /swarm-vol/verdaccio/storage
```

Then, deploy the service:

```bash title="Deploy the service"
sudo docker info --format '{{.Swarm.LocalNodeState}}' | grep -q active || sudo docker swarm init --advertise-addr $(hostname -I | awk '{print $1}')
sudo docker stack deploy -c docker-compose.yml verdaccio --detach
```

That's it! You have successfully hosted Verdaccio on AnduinOS.

You can access Verdaccio by visiting `http://localhost:4873` in your browser.

To configure your npm client to use this registry, run:

```bash title="Configure npm to use Verdaccio"
npm set registry http://localhost:4873
```

## Uninstall

To uninstall Verdaccio, run the following commands:

```bash title="Uninstall Verdaccio"
sudo docker stack rm verdaccio
```

To also remove the storage and config files, run the following commands:

```bash title="Remove the storage and config files"
sudo rm /swarm-vol/verdaccio -rf
```

That's it! You have successfully uninstalled Verdaccio from AnduinOS.
