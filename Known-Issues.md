### Installation error
At the end of the installation, if you see a message like below,

```
Creating axiome3-gui_backend_1          ... error
Creating axiome3-gui_rabbit_1  ... 
Creating axiome3-gui_extension_worker_1 ... 
Creating axiome3-gui_pipeline_worker_1  ... 

Creating axiome3-gui_rabbit_1           ... done
Creating axiome3-gui_extension_worker_1 ... done
Creating axiome3-gui_pipeline_worker_1  ... done

ERROR: for backend  Cannot create container for service backend: failed to mkdir /var/lib/docker/volumes/axiome3-gui_pipeline_volume/_data/.git/branches: mkdir /var/lib/docker/volumes/axiome3-gui_pipeline_volume/_data/.git/branches: file exists
ERROR: Encountered errors while bringing up the project.
```

You may close the app by running the command, `docker-compose -f docker-compose_production.yml down`, and restart it with the command, `docker-compose -f docker-compose_production.yml up -d`.


### Queuing system stops working
Sometimes, AXIOME3's queuing system stops working for no obvious reasons... In this case you would have to restart AXIOME3.

You may run the following commands in order to restart AXIOME3,

```
1. docker-compose -f docker-compose_production.yml down (this command shuts down the app)
2. docker volume prune (this command removes any attached volumes)
3. docker-compose -f docker-compose_production.yml up -d (this starts the app again)
```

### Maximum possible number of colours to render in the Extension module
Currently, maximum 12 groups can be visualized with different colours in the Extension module.