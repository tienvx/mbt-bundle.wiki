A generator will help you generate test cases to test the system under test.

Currently there are 4 built-in generators:

1. Random: select the next transition randomly
2. Probability: select the next transition based on the probability of the transition
3. All Places: select the next transition in order to cover all places as fast as possible
3. All Transitions: select the next transition in order to cover all transitions as fast as possible


To create your own generator, run this command
```
$ docker exec -it mbt-examples_api_1 bin/console make:generator all_places_and_transitions AllPlacesAndTransitions
```
