> [Home](Home) / [Intermediate](Intermediate) / Weight-Probability

## Weight

How much effort to do a transition

* For Random and Binary reducers (that use [Dijkstra](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) algorithm
* Min: 0
* Default: 1
* Not necessary integer
* The re-produce steps will contains transitions that have lower weight

## Probability

How often a transition appear in the path

* For Probability generator
* Min: 1
* Default: 1
* Must be positive integer
* The number is relative to each other. Not necessary percentage
* More information [here](https://stackoverflow.com/a/11872928)
