# Host Open WebUI and Ollama

Open WebUI is a feature-rich, self-hosted web interface for interacting with local Large Language Models (LLMs). Paired with Ollama, it lets you download and chat with open-source AI models completely locally and privately on your own machine.

To host Open WebUI and Ollama on AnduinOS, run the following commands.

First, make sure Docker is installed on your machine. If not, you can install Docker by running the following commands:

```bash title="Install Docker"
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

Create a new folder to save the service configuration files:

```bash title="Prepare a clean directory"
# Please install Docker first
mkdir -p ~/Source/ServiceConfigs/OpenWebUI
cd ~/Source/ServiceConfigs/OpenWebUI
```

Make sure no other process is taking 3000 port on your machine.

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

port_exist_check 3000
```

Then, create a `docker-compose.yml` file with the following content:

```bash title="Create a docker-compose.yml file"
cat << EOF > ./docker-compose.yml
version: '3.9'

services:
  open-webui:
    depends_on:
      - ollama
    image: ghcr.io/open-webui/open-webui:main
    ports:
      - target: 8080
        published: 3000
        protocol: tcp
        mode: host
    volumes:
      - open-webui-data:/app/backend/data
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
      - WEBUI_SECRET_KEY=changeme_secret_key_here
    networks:
      - internal
    deploy:
      resources:
        limits:
          memory: 4G

  ollama:
    image: ollama/ollama:latest
    volumes:
      - ollama-data:/root/.ollama
    environment:
      - OLLAMA_HOST=0.0.0.0
    networks:
      - internal
    deploy:
      resources:
        limits:
          memory: 8G

networks:
  internal:
    driver: overlay

volumes:
  open-webui-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/openwebui/data
  ollama-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/openwebui/ollama
EOF
sudo mkdir -p /swarm-vol/openwebui/data
sudo mkdir -p /swarm-vol/openwebui/ollama
```

Make sure to replace `changeme_secret_key_here` with a strong random secret key before deploying.

Then, deploy the service:

```bash title="Deploy the service"
sudo docker info --format '{{.Swarm.LocalNodeState}}' | grep -q active || sudo docker swarm init --advertise-addr $(hostname -I | awk '{print $1}')
sudo docker stack deploy -c docker-compose.yml openwebui --detach
```

That's it! You have successfully hosted Open WebUI and Ollama on AnduinOS.

You can access Open WebUI by visiting `http://localhost:3000` in your browser and creating the initial administrator account.

To download your first local model, open **Admin Panel → Settings → Models** in Open WebUI, or pull a model directly via Ollama:

```bash title="Pull a model in Ollama"
sudo docker exec -it $(sudo docker ps -q -f name=openwebui_ollama) ollama pull llama3.2
```

By default, Ollama runs on CPU. If you have an NVIDIA GPU, install the NVIDIA Container Toolkit, configure `nvidia` as your default Docker runtime, and add `NVIDIA_VISIBLE_DEVICES=all` and `NVIDIA_DRIVER_CAPABILITIES=compute,utility` to the `ollama` service environment.

## Uninstall

To uninstall Open WebUI and Ollama, run the following commands:

```bash title="Uninstall Open WebUI and Ollama"
sudo docker stack rm openwebui
sleep 20 # Wait for the stack to be removed
sudo docker system prune -a --volumes -f # Clean up used volumes and images
```

To also remove the chat history and downloaded model files, run the following commands:

```bash title="Remove the data, log, and config files"
sudo rm /swarm-vol/openwebui -rf
```

That's it! You have successfully uninstalled Open WebUI and Ollama from AnduinOS.
