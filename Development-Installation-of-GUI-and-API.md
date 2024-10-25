# 1.2. Development Installation of GUI and API

This section provides a step-by-step guide to set up a production-ready installation of HASCO/Repo. Follow these instructions to have the full system running locally with both the Graphical User Interface (GUI) and the API.

## Prerequisites
Before starting, ensure that you have the following installed:

- Docker: Install Docker from the official website: https://docs.docker.com/get-docker/
- Docker Compose: This is required to manage multi-container Docker applications. Docker Compose usually comes with Docker Desktop, but if needed, you can check installation instructions here: https://docs.docker.com/compose/install/

## Steps
### Clone the HASCO/Repo Repository

Begin by cloning the repository from GitHub. Open a terminal and run the following commands:


```
git clone https://github.com/HADatAc/hascorepo.git

cd hascorepo
```
### Switch to the Development Branch

For development purposes, switch to the DEVELOPMENT_V0.8 branch to ensure that you're working with the latest development version:

```
git checkout DEVELOPMENT_V0.8
```

### Build and Start the Containers

Use Docker Compose to build and start the containers for both the Drupal interface and the database:

```
docker-compose up --build
```
This command will:

- Build the Docker images based on the Dockerfile provided.
- Set up the MariaDB database container (db service).
- Set up the Drupal container (drupal service) with all the necessary configurations.
- Set up the Fuseki service for SPARQL endpoints.
- Set up the hascoapi service for API access.

### Access the HASCO/Repo Interface

Once the containers are up, you can access:

- Drupal GUI for HASCO/Repo at: http://localhost:8081
- Fuseki Yasgui Front-End at: http://localhost:8888
- HASCO API at: http://localhost:9000

### Initial Setup (if needed)
In some cases, you may need to perform the following steps manually during the first run:

- Admin User for Drupal: The default admin username and password are set to admin. You can log in using these credentials.

- Verify API Endpoints: You can verify if the API is running by accessing the API endpoints at http://localhost:9000.

### Verify the Installation
#### GUI
Ensure the GUI is accessible and that all required modules and themes are enabled. The following modules should be enabled by default: rep, sir, std, sem, dpl, and the theme hasco_barrio.

#### API
You can verify if the API is running by accessing the API endpoints at http://localhost:9000.

## Troubleshooting

### Database Connection Issues
If you encounter errors related to database connections, ensure the db container is running, this may take a while.

### Port Conflicts
If another service is already running on ports 8081, 3030, 8888, or 9000, you may need to modify the docker-compose.yml file to use different ports.

## Next Steps
Once the system is up and running, you can start working with the GUI and API, or proceed to configure additional settings as necessary.

[Back](https://github.com/HADatAc/hascorepo/wiki/Installation)

[Back](https://github.com/HADatAc/hascorepo/wiki/Installation)