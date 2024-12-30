# 1.4. Development Installation of API

This section provides a step-by-step guide for setting up a development environment specifically for the HASCO API. This setup allows developers to modify, test, and enhance the API functionalities in a local environment.

## Prerequisites

Before proceeding, ensure that you have the following installed:

- Docker: Install Docker from the official website: https://docs.docker.com/get-docker/
- Docker Compose: If you don’t have it installed, refer to the installation instructions: https://docs.docker.com/compose/install/
- Git: For managing code changes. Download it from: https://git-scm.com/

## Steps

### Step 1: Clone the HASCO/Repo Repository

Start by cloning the HASCO/Repo repository, which includes the API code:
```
git clone https://github.com/HADatAc/hascorepo.git

cd hascorepo
```

### Step 2: Stop Existing HASCO/Repo API Containers and Clear Volumes

If you have previously run the HASCO/Repo-Development API, it’s recommended to stop any existing API containers and remove their associated volumes. This helps ensure that no previous configurations, data, or active containers interfere with the new setup.

To stop the existing API containers and clear any saved volumes, run:

```
docker-compose -f docker-compose-hascoapi-development.yml down -v
```

This command will:

- Stop all running HASCO/Repo-API-Development containers, ensuring no residual processes remain.
- Remove any associated volumes to clear any stored data or configurations from previous installations, ensuring a clean slate for the current setup.

Running this command helps avoid any potential issues related to:

- **Stale volumes**: Previously saved data in volumes could interfere with the fresh installation.
- **Container conflicts**: If containers are already running, Docker Compose may encounter conflicts trying to start new ones on the same ports or networks.

### Step 3: Start the API Development Environment

Before starting the API environment, you must specify the branch you want to use. This ensures that the API service uses the correct version of the codebase. To build and start the API container, execute the following command, replacing YOUR_BRANCH_NAME with the desired branch (e.g., DEVELOPMENT_V0.9 or RELEASE_V0.8):

```
BRANCH=YOUR_BRANCH_NAME docker-compose -f docker-compose-hascoapi-development.yml up --build -d
```
This will build and start the api container, along with the necessary services such as the database.

#### Important Notes

- The BRANCH environment variable is mandatory. If it is not specified, the build process will fail with an error.
- Ensure the branch exists in the hascoapi repository to avoid build errors.

#### Example Usage: To start the API environment using the branch DEVELOPMENT_V0.9:

```
BRANCH=DEVELOPMENT_V0.9 docker-compose -f docker-compose-hascoapi-development.yml up --build -d
```

### Step 4: Access the HASCO/Repo-Development API

Once the container is up and running, you can access the API in your web browser at:

```
http://localhost:9000
```
## Access sbt Terminal (If Needed)

It is possible to access the sbt terminal directly using tmux, without restarting the container, enabling real-time code execution, adjustments, and debugging.

Open a terminal and execute the following commands:

```
cd hascorepo

docker exec -it hascorepo-hascoapi-1 bash 
tmux attach -t hascoapi

```

With this setup, you have full control over the API development workflow by accessing and managing the sbt runtime directly within Docker, facilitating iterative API development and debugging.

## Debugging
If you encounter issues while developing, you can check the logs for the API container:
```
docker logs hascoapi
```
This will help you troubleshoot any problems you may face during development.

## Next Steps
With the API development environment set up, you can now modify the API code, add new features, or debug existing functionality. Utilize the provided endpoints for testing and ensure to run unit tests frequently to maintain code integrity.

[Back](https://github.com/HADatAc/hascorepo/wiki/Installation)