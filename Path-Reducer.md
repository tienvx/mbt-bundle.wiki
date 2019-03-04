A path reducer will help reducing the reproduce steps of the bug.

Currently there are 4 built-in path reducers:

1. Binary: divide the reproduce steps into 2, 4, 8 parts and so on
2. Loop: look for the same places in the reproduce steps and remove all transitions between them
3. Random: select 2 random places in the reproduce steps, replace transitions between them by the shortest path


To create your own path reducer, run this command
```
$ docker exec -it mbt-examples_api_1 bin/console make:reducer test Test
```
