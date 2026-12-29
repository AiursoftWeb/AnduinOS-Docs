# Host OpenGist

Opengist is a self-hosted pastebin powered by Git. All snippets are stored in a Git repository and can be read and/or modified using standard Git commands, or with the web interface. It is similar to GitHub Gist, but open-source and could be self-hosted.

To host OpenGist on AnduinOS, run the following commands.

First, make sure Docker is installed on your machine. If not, you can install Docker by running the following commands:

```bash title="Install Docker"
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

Create a new folder to save the service configuration files:

```bash title="Prepare a clean directory"
# Please install Docker first
mkdir -p ~/Source/ServiceConfigs/opengist
cd ~/Source/ServiceConfigs/opengist
```

Make sure no other process is taking 6157 port on your machine.

```bash title="Check if the ports are occupied"
function port_exist_check() {
  if sudo ss -H -lntup "sport = :$1" | grep -q .; then
    echo "Error: port $1 is already in use:"
    sudo ss -H -lntup "sport = :$1"
    echo "Stop the conflicting service or change the port before continuing."
    return 1
  fi
  echo "Port $1 is available."
}

port_exist_check 6157
```

Then, create a `docker-compose.yml` file with the following content:

```bash title="Create a docker-compose.yml file"
cat << EOF > ./docker-compose.yml
version: '3.3' 

services:
  web:
    image: ghcr.io/thomiceli/opengist:latest
    volumes:
      - gist-data:/opengist
    ports:
      - target: 6157
        published: 6157
        protocol: tcp
        mode: host
    deploy:
      resources:
        limits:
          memory: 4G

volumes:
  gist-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/gist-data
EOF
sudo mkdir -p /swarm-vol/gist-data
```

Then, deploy the service:

```bash title="Deploy the service"
sudo docker info --format '{{.Swarm.LocalNodeState}}' | grep -q active || sudo docker swarm init --advertise-addr $(hostname -I | awk '{print $1}')
sudo docker stack deploy -c docker-compose.yml opengist --detach
```

That's it! You have successfully hosted OpenGist on AnduinOS.

You can access OpenGist by visiting `http://localhost:6157` in your browser.

## Uninstall

To uninstall OpenGist, run the following commands:

```bash title="Uninstall OpenGist"
sudo docker stack rm opengist
```

To also remove the data, log, and config files, run the following commands:

```bash title="Remove the data, log, and config files"
sudo rm /swarm-vol/gist-data -rf
```

That's it! You have successfully uninstalled OpenGist from AnduinOS.
