# Host MoongladeV2

MoongladeV2 is an open-source blogging platform built with ASP.NET Core that is easy to use and customize. It is self-hosted, giving you full control over your posts, media files, and data.

To host MoongladeV2 on AnduinOS, run the following commands.

First, make sure Docker is installed on your machine. If not, you can install Docker by running the following commands:

```bash title="Install Docker"
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

Create a new folder to save the service configuration files:

```bash title="Prepare a clean directory"
# Please install Docker first
mkdir -p ~/Source/ServiceConfigs/MoongladeV2
cd ~/Source/ServiceConfigs/MoongladeV2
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

Then, create a `docker-compose.yml` file with the following content:

```bash title="Create a docker-compose.yml file"
cat << EOF > ./docker-compose.yml
version: '3.9'

services:
  app:
    depends_on:
      - db
    image: aiursoft/moongladev2:latest
    ports:
      - target: 5000
        published: 5000
        protocol: tcp
        mode: host
    volumes:
      - moongladev2-files:/data/files
      - moongladev2-aspnet:/data/.aspnet/
    environment:
      - ConnectionStrings__DefaultConnection=Server=db;Database=moongladev2;Uid=moongladev2;Pwd=changeme_moongladev2_password;
      - ConnectionStrings__DbType=MySql
      - Storage__Path=/data/files
      - AppSettings__AuthProvider=Local
    networks:
      - internal
    deploy:
      resources:
        limits:
          memory: 2G

  db:
    image: mysql:8
    command: --skip-log-bin
    volumes:
      - moongladev2-db:/var/lib/mysql
    environment:
      - MYSQL_RANDOM_ROOT_PASSWORD=true
      - MYSQL_DATABASE=moongladev2
      - MYSQL_USER=moongladev2
      - MYSQL_PASSWORD=changeme_moongladev2_password
    networks:
      - internal
    deploy:
      resources:
        limits:
          memory: 4G

networks:
  internal:
    driver: overlay

volumes:
  moongladev2-files:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/moongladev2/files
  moongladev2-aspnet:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/moongladev2/aspnet
  moongladev2-db:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/moongladev2/db
EOF
sudo mkdir -p /swarm-vol/moongladev2/files
sudo mkdir -p /swarm-vol/moongladev2/aspnet
sudo mkdir -p /swarm-vol/moongladev2/db
```

Make sure to replace `changeme_moongladev2_password` with a strong password before deploying.

Then, deploy the service:

```bash title="Deploy the service"
sudo docker info --format '{{.Swarm.LocalNodeState}}' | grep -q active || sudo docker swarm init --advertise-addr $(hostname -I | awk '{print $1}')
sudo docker stack deploy -c docker-compose.yml moongladev2 --detach
```

That's it! You have successfully hosted MoongladeV2 on AnduinOS.

You can access MoongladeV2 by visiting `http://localhost:5000` in your browser.

The default administrator account is `admin@default.com` and the default password is `Admin@123456!`. Please change the password immediately after logging in.

## Uninstall

To uninstall MoongladeV2, run the following commands:

```bash title="Uninstall MoongladeV2"
sudo docker stack rm moongladev2
sleep 20 # Wait for the stack to be removed
sudo docker system prune -a --volumes -f # Clean up used volumes and images
```

To also remove the data, log, and config files, run the following commands:

```bash title="Remove the data, log, and config files"
sudo rm /swarm-vol/moongladev2 -rf
```

That's it! You have successfully uninstalled MoongladeV2 from AnduinOS.
