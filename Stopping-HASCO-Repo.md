# 1.6. Stopping HASCO/Repo
When you are finished working with HASCO/Repo, you can stop all running services by following these steps:

## Stop the Services

If you started the containers in the foreground, you can stop them by pressing Ctrl + C in the terminal where the command is running. This will gracefully stop all services.

Alternatively, you can run the following command in any terminal window:

- For Production:
```
docker-compose -f docker-compose-hascorepo.yml down
```
- For Development:
```
docker-compose -f docker-compose-hascorepo-development.yml down
```

This commands will stop and remove all containers defined in the docker-compose.yml file, ensuring a clean shutdown of the system.

If you want to stop, remove all containers, volumes and stored data you can run the following command:

- For Production:
```
docker-compose -f docker-compose-hascorepo.yml down -v
```

- For Development:
```
docker-compose -f docker-compose-hascorepo.yml down -v
```
## Verify the Stopping Process
To ensure all containers have stopped, you can run:
```
docker ps
```
This command will list all running containers. If everything is stopped correctly, you should see an empty list.

## Clean Up Resources
If you wish to remove any stopped containers and networks, you can run:
```
docker system prune -a
```
This command will remove all unused containers, networks, images, and optionally, volumes. Use this with caution, as it can remove data that is not in use.

[Back](https://github.com/HADatAc/hascorepo/wiki/Installation)