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