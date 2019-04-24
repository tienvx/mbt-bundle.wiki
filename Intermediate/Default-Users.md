> [Home](Home) / [Intermediate](Intermediate) / Default-Users

To get password for default users, run these command:

```
$ docker-compose exec api bin/console security:encode-password
$ # choose 1 (Tienvx\Bundle\MbtApiBundle\Entity\User)
$ # then type your password
$ # then replace '$' by '$$'
$ # then put it in docker-compose.yml
```
