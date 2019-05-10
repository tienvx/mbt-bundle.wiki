> [Home](Home) / [Beginner](Beginner) / Start-Examples-Project

Install 4 dependencies:
* [git](https://git-scm.com/downloads)
* [docker](https://docs.docker.com/install/)
* [docker-compose](https://docs.docker.com/compose/install/)
* [bash for windows 10](https://www.windowscentral.com/how-install-bash-shell-command-line-windows-10)

Then run these commands:
```
$ git clone git@github.com:tienvx/mbt-examples.git
$ cd mbt-examples
$ docker-compose up --scale worker=4
$ # Then open terminal, run these commands once:
$ bash install.sh
$ # If you are asked for passphrase, type '1234' 4 times
```
