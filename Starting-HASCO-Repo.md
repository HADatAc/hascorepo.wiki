# 1.5. Starting HASCO/Repo
This section provides instructions on how to start the HASCO/Repo system, which includes both the Graphical User Interface (GUI) and the API.

## Ensure Docker is Running
Before starting the HASCO/Repo system, ensure that Docker and Docker Compose are running on your machine. You can verify this by running the following commands in your terminal:

```
docker --version
docker-compose --version
```

## Navigate to the Project Directory
Open a terminal and navigate to the directory where you cloned the HASCO/Repo repository.

## Start the Containers

### Production Environment
To start the HASCO/Repo system, run the following command:
```
docker-compose -f docker-compose-hascorepo.yml up --build -d
```
This command will:

- Build and start all containers defined in docker-compose-hascorepo.yml.
- Launch all required services, including the database, API, and GUI in production mode.

### Development Environment
For development, you can use the development-specific configuration to start both the GUI and API:

```
docker-compose -f docker-compose-hascorepo-development.yml up --build -d
```
This will start all services in development mode, enabling easier testing and debugging for the GUI and API.

## Access the Services
Once the containers are running, you can access the following services:

### Graphical User Interface (GUI)

- Open your web browser and go to http://localhost:8081 to access the HASCO/Repo GUI.
- Log in with the admin credentials (default username: admin, password: admin) and navigate through the interface to ensure all functionalities are available.

### API

The API will be accessible at http://localhost:9000.

## Troubleshooting

### Containers Not Starting
If any container fails to start, check the logs for that specific container:

```
docker logs <container_name>
```

### Port Conflicts
If you encounter issues with ports being occupied, you can modify the docker-compose.yml file to change the exposed ports for any conflicting services.

### Performance Issues
If you experience performance issues while running the system, consider adjusting the resource limits (memory and CPU) in your Docker settings or optimize the configuration in the docker-compose.yml.

## Next Steps
With HASCO/Repo started, you can begin to utilize its features, explore the GUI, and interact with the API for data manipulation and analysis. Once you are done, remember to stop the system to free up resources.

[Back](https://github.com/HADatAc/hascorepo/wiki/Installation)