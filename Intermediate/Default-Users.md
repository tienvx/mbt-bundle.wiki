> [Home](Home) / [Intermediate](Intermediate) / Default-Users

To get password for default users, run these command:

```
$ docker exec -it mbt-examples_api_1 bin/console security:encode-password
$ # choose 1 (Tienvx\Bundle\MbtApiBundle\Entity\User)
$ # then type your password
$ # then replace '$' by '$$'
$ # then put it in docker-compose.yml
```
