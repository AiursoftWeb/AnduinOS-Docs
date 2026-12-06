# Host Stirling-PDF

Stirling-PDF is a powerful, locally hosted web application for performing all kinds of PDF operations — merging, splitting, compressing, converting to and from Office/image formats, adding watermarks, signing, and running OCR — completely offline without uploading sensitive files to third-party websites.

To host Stirling-PDF on AnduinOS, run the following commands.

First, make sure Docker is installed on your machine. If not, you can install Docker by running the following commands:

```bash title="Install Docker"
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

Create a new folder to save the service configuration files:

```bash title="Prepare a clean directory"
# Please install Docker first
mkdir -p ~/Source/ServiceConfigs/StirlingPDF
cd ~/Source/ServiceConfigs/StirlingPDF
```

Make sure no other process is taking 8080 port on your machine.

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

port_exist_check 8080
```

Then, create a `docker-compose.yml` file with the following content:

```bash title="Create a docker-compose.yml file"
cat << EOF > ./docker-compose.yml
version: '3.9'

services:
  stirling-pdf:
    image: stirlingtools/stirling-pdf:latest
    ports:
      - target: 8080
        published: 8080
        protocol: tcp
        mode: host
    volumes:
      - stirling-configs:/configs
      - stirling-storage:/storage
      - stirling-logs:/logs
      - stirling-tessdata:/usr/share/tessdata
    environment:
      - PUID=1000
      - PGID=1000
      - UMASK=022
    deploy:
      resources:
        limits:
          memory: 4G

volumes:
  stirling-configs:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/stirling-pdf/configs
  stirling-storage:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/stirling-pdf/storage
  stirling-logs:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/stirling-pdf/logs
  stirling-tessdata:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/stirling-pdf/tessdata
EOF
sudo mkdir -p /swarm-vol/stirling-pdf/configs
sudo mkdir -p /swarm-vol/stirling-pdf/storage
sudo mkdir -p /swarm-vol/stirling-pdf/logs
sudo mkdir -p /swarm-vol/stirling-pdf/tessdata
sudo chown -R 1000:1000 /swarm-vol/stirling-pdf
```

Then, deploy the service:

```bash title="Deploy the service"
sudo docker info --format '{{.Swarm.LocalNodeState}}' | grep -q active || sudo docker swarm init --advertise-addr $(hostname -I | awk '{print $1}')
sudo docker stack deploy -c docker-compose.yml stirling-pdf --detach
```

That's it! You have successfully hosted Stirling-PDF on AnduinOS.

You can access Stirling-PDF by visiting `http://localhost:8080` in your browser.

## Uninstall

To uninstall Stirling-PDF, run the following commands:

```bash title="Uninstall Stirling-PDF"
sudo docker stack rm stirling-pdf
sleep 20 # Wait for the stack to be removed
sudo docker system prune -a --volumes -f # Clean up used volumes and images
```

To also remove the data, log, and config files, run the following commands:

```bash title="Remove the data, log, and config files"
sudo rm /swarm-vol/stirling-pdf -rf
```

That's it! You have successfully uninstalled Stirling-PDF from AnduinOS.
