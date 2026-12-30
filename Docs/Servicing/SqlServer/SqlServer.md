# Host SQL Server

SQL Server is a relational database management system developed by Microsoft. It is a powerful database that is widely used in the industry.

!!! note "Non-free software"

    SQL Server is not open source and may have licensing restrictions. Please make sure you have the right to use SQL Server before hosting it on AnduinOS.
    
    Installing SQL Server on AnduinOS does not provide you with a license to use SQL Server. You must obtain a license from Microsoft to use SQL Server.

    Please read the [Microsoft SQL Server End-User Licensing Agreement⁠](https://go.microsoft.com/fwlink/?linkid=857698) before using SQL Server.

To host SQL Server on AnduinOS, run the following commands.

First, make sure Docker is installed on your machine. If not, you can install Docker by running the following commands:

```bash title="Install Docker"
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

Create a new folder to save the service configuration files:

```bash title="Prepare a clean directory"
# Please install Docker first
mkdir -p ~/Source/ServiceConfigs/SQLServer
cd ~/Source/ServiceConfigs/SQLServer
```

Make sure no other process is taking 1433 port on your machine.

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

port_exist_check 1433
```

Then, create a `docker-compose.yml` file with the following content:

```bash title="Create a docker-compose.yml file"
cat << 'EOF' > ./docker-compose.yml
version: '3.3' 

services:
  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    ports:
      - target: 1433
        published: 1433
        protocol: tcp
        mode: host
    environment:
      MSSQL_SA_PASSWORD: "ChangeMe_StrongPass2026" # Replace with your own strong password before deploying
      ACCEPT_EULA: "Y"
    volumes:
      - sqlserver-data:/var/opt/mssql

volumes:
  sqlserver-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /swarm-vol/sqlserver/data
EOF
sudo mkdir -p /swarm-vol/sqlserver/data
sudo chown -R 10001:0 /swarm-vol/sqlserver/data
```

Then, deploy the service:

```bash title="Deploy the service"
sudo docker info --format '{{.Swarm.LocalNodeState}}' | grep -q active || sudo docker swarm init --advertise-addr $(hostname -I | awk '{print $1}')
sudo docker stack deploy -c docker-compose.yml sqlserver --detach
```

That's it! You have successfully hosted SQL Server on AnduinOS.

The default user is `sa` and the password is the value you set in `MSSQL_SA_PASSWORD` (make sure to replace the example placeholder before deploying).

To manage your SQL Server, it is suggested to install DBeaver. You can follow the instructions [here](../../Applications/Database-Tools/DBeaver/DBeaver.md).

## Uninstall

To uninstall SQL Server, run the following commands:

```bash title="Uninstall SQL Server"
sudo docker stack rm sqlserver
```

To also remove the data, log, and config files, run the following commands:

```bash title="Remove the data, log, and config files"
sudo rm /swarm-vol/sqlserver -rf
```

That's it! You have successfully uninstalled SQL Server from AnduinOS.
