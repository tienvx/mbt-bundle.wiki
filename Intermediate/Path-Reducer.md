> [Home](Home) / [Intermediate](Intermediate) / Path-Reducer

A path reducer will help reducing the reproduce steps of the bug.

Currently there are 3 built-in path reducers:

1. Binary: divide the reproduce steps into 2, 4, 8 parts and so on
2. Loop: look for the same places in the reproduce steps and remove all transitions between them
3. Random: select 2 random places in the reproduce steps, replace transitions between them by the shortest path


To create your own path reducer, run this command
```
$ tests/app/bin/console make:reducer name ClassName
```
