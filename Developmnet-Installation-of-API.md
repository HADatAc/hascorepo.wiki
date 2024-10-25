# 1.4. Development Installation of API

This section provides a step-by-step guide for setting up a development environment specifically for the HASCO API. This setup allows developers to modify, test, and enhance the API functionalities in a local environment.

## Prerequisites

Before proceeding, ensure that you have the following installed:

- Docker: Install Docker from the official website: https://docs.docker.com/get-docker/
- Docker Compose: If you don’t have it installed, refer to the installation instructions: https://docs.docker.com/compose/install/
- Git: For managing code changes. Download it from: https://git-scm.com/

## Steps
### Clone the HASCO/Repo Repository

Start by cloning the HASCO/Repo repository, which includes the API code:
```
git clone https://github.com/HADatAc/hascorepo.git

cd hascorepo
```
### Switch to the Development Branch

For development purposes, switch to the DEVELOPMENT_V0.8 branch to ensure that you're working with the latest development version:

```
git checkout DEVELOPMENT_V0.8
```
### Start the API Development Environment

Use Docker Compose to build and start the container for the API service. In the hascorepo directory, run:

```
docker-compose up --build hascoapi
```
This will build and start the drupal container, along with the necessary services such as the database.

### Access the HASCO/Repo API

Once the container is up and running, you can access the API in your web browser at:

```
http://localhost:9000
```
### API Testing
For testing the API endpoints, you can use tools like Postman or cURL. Ensure your API endpoints are functioning correctly.

### Running Tests

To run unit tests for the API, access the API container:
```
docker exec -it hascoapi bash
```

```
sbt test
```

## Debugging
If you encounter issues while developing, you can check the logs for the API container:
```
docker logs hascoapi
```
This will help you troubleshoot any problems you may face during development.

## Troubleshooting
### Port Conflicts
If port 9000 is already in use by another service, modify the docker-compose.yml file to use a different port for the API service.

### API Not Responding
If the API is not responding:

Ensure the API container is running properly by checking the container status with:

```
docker ps
```

## Next Steps
With the API development environment set up, you can now modify the API code, add new features, or debug existing functionality. Utilize the provided endpoints for testing and ensure to run unit tests frequently to maintain code integrity.

[Back](https://github.com/HADatAc/hascorepo/wiki/Installation)
