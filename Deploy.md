## Docker Swarm

```
$ docker swarm init
$ docker-machine create worker-node
$ docker swarm join-token worker
$ env MBT_VERSION=v1.0.0-beta.3 docker stack deploy --compose-file docker-compose.yml mbt
$ docker service scale mbt_worker=4
```

Note: The stack is not working as expected because of invalid mount config and links in worker-node.

Useful commands:
```
$ docker stack ls
$ docker stack ps mbt
$ docker stack services mbt
$ docker service logs mbt_api
$ docker-machine ssh worker-node
$ docker stack rm mbt
$ docker swarm leave
$ docker-machine ls
$ docker-machine rm worker-node
$ docker swarm leave --force
```

## Kubernetes

TBD
