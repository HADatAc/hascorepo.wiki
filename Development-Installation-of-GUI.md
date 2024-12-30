# 1.3. Development Installation of GUI

This section explains how to set up a development environment for the Graphical User Interface (GUI) of HASCO/Repo. This installation process is intended for developers who wish to contribute to or modify the GUI without running the full API.

## Prerequisites
Before starting, ensure that you have the following installed:

- Docker: Install Docker from the official website: https://docs.docker.com/get-docker/
- Docker Compose: This is required to manage multi-container Docker applications. Docker Compose usually comes with Docker Desktop, but if needed, you can check installation instructions here: https://docs.docker.com/compose/install/
- Git: To clone the repository and manage version control. Install it here: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

## Steps
### Step 1: Clone the HASCO/Repo Repository

First, clone the repository to your local machine:

```
git clone https://github.com/HADatAc/hascorepo.git

cd hascorepo
```

### Step 2: Stop Existing HASCO/Repo-Development GUI Containers and Clear Volumes

If you have previously run the HASCO/Repo-Development GUI, it’s recommended to stop any existing GUI containers and remove their associated volumes. This helps ensure that no previous configurations, data, or active containers interfere with the new setup.

To stop the existing GUI containers and clear any saved volumes, run:

```
docker-compose -f docker-compose-hascogui-development.yml down -v
```

This command will:

- Stop all running HASCO/Repo-Development containers, ensuring no residual processes remain.
- Remove any associated volumes to clear any stored data or configurations from previous installations, ensuring a clean slate for the current setup.

Running this command helps avoid any potential issues related to:

- **Stale volumes**: Previously saved data in volumes could interfere with the fresh installation.
- **Container conflicts**: If containers are already running, Docker Compose may encounter conflicts trying to start new ones on the same ports or networks.

### Step 3: Start the GUI Development Environment
Before starting the GUI environment, you must specify the branch you want to use. This ensures that the Drupal container uses the correct version of themes, modules, and configurations.

Since the entrypoint.sh script already handles the automatic installation of modules, themes, and other Drupal configurations, you can directly start the environment using Docker Compose. To run only the GUI environment (Drupal), execute the following command, replacing YOUR_BRANCH_NAME with the desired branch (e.g., DEVELOPMENT_V0.9 or RELEASE_V0.8):

```
BRANCH=YOUR_BRANCH_NAME docker-compose -f docker-compose-hascogui-development.yml up --build -d
```
This will build and start the drupal container, along with the necessary services such as the database.

#### Important Notes
- The BRANCH environment variable is mandatory. If it is not specified, the build process will fail with an error.
- Ensure the branch exists in all required repositories for themes and custom modules.

#### Example Usage: To start the GUI environment using the branch DEVELOPMENT_V0.9:
```
BRANCH=DEVELOPMENT_V0.9 docker-compose -f docker-compose-hascogui-development.yml up --build -d
```

### Step 4: Access the HASCO/Repo-Development GUI

Once the container is up and running, you can access the GUI in your web browser at:

```
http://localhost:8081
```

Use the following credentials to log into the admin interface and manage content or further customize the GUI:

Username: admin
Password: admin
You can log in through the following URL:

```
http://localhost:8081/user/login
```

## Debugging
If you encounter issues while developing, you can check the logs for the GUI container:
```
docker logs hascogui
```
This will help you troubleshoot any problems you may face during development.

## Next Steps

After setting up the GUI development environment, you can proceed with your front-end changes or theme customizations. The system is now ready for development, and further integration with the GUI can be done in future steps.


[Back](https://github.com/HADatAc/hascorepo/wiki/Installation)