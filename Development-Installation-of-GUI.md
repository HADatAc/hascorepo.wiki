# 1.3. Development Installation of GUI

This section explains how to set up a development environment for the Graphical User Interface (GUI) of HASCO/Repo. This installation process is intended for developers who wish to contribute to or modify the GUI without running the full API.

## Prerequisites
Before starting, ensure that you have the following installed:

- Docker: Install Docker from the official website: https://docs.docker.com/get-docker/
- Docker Compose: This is required to manage multi-container Docker applications. Docker Compose usually comes with Docker Desktop, but if needed, you can check installation instructions here: https://docs.docker.com/compose/install/
- Git: To clone the repository and manage version control. Install it here: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

## Steps
### Clone the HASCO/Repo Repository

First, clone the repository to your local machine:

```
git clone https://github.com/YOUR-USERNAME/hascorepo.git

cd hascorepo
```
### Switch to the Development Branch

For development purposes, switch to the DEVELOPMENT_V0.8 branch to ensure that you're working with the latest development version:

```
git checkout DEVELOPMENT_V0.8
```

### Start the GUI Development Environment

Since the entrypoint.sh script already handles the automatic installation of modules, themes, and other Drupal configurations, you can directly start the environment using Docker Compose.

To run only the GUI environment (Drupal), execute:

```
docker-compose up --build drupal
```
This will build and start the drupal container, along with the necessary services such as the database.

### Access the HASCO/Repo GUI

Once the container is up and running, you can access the GUI in your web browser at:

```
http://localhost:8081
```

### Login to Drupal Admin

Use the following credentials to log into the admin interface and manage content or further customize the GUI:

Username: admin
Password: admin
You can log in through the following URL:

```
http://localhost:8081/user/login
```

## Debugging
If you encounter issues while developing, you can check the logs for the API container:
```
docker logs hascoapi
```
This will help you troubleshoot any problems you may face during development.

## Troubleshooting

### Port Conflicts

If you are running other services on port 8081, adjust the port mapping in the docker-compose.yml file accordingly.

### Database Connection Issues

Since the GUI requires a database, ensure that the db container is running properly, this may take some time.

## Next Steps

After setting up the GUI development environment, you can proceed with your front-end changes or theme customizations. The system is now ready for development, and further integration with the API can be done in future steps.


[Back](https://github.com/HADatAc/hascorepo/wiki/Installation)