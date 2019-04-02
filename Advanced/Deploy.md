## Docker Swarm

### On manager node
```
$ docker swarm init
$ docker-machine create worker-node
$ docker swarm join-token worker
$ env MBT_VERSION=v1.5.1 docker stack deploy --compose-file docker-compose.yml mbt
$ docker service scale mbt_worker=4
```

### On worker node
```
$ docker-machine ssh worker-node
$ docker swarm join --token TOKEN IP:PORT
```

Note: The stack is not working as expected because of invalid mount config and links in worker-node.

These links may help to fix invalid mount config:
* https://blog.dahanne.net/2017/11/20/docker-swarm-and-nfs-volumes/
* https://www.reddit.com/r/docker/comments/7p069n/docker_swarm_remote_volumes_best_practices/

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
