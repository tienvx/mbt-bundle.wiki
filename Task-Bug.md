## Task

To test a model (or a business logic), all you need to do is create a task.
To create a task, we need to provide these information:

![create task](./images/getting-started/2.png)

1. Title: a short description of the task, to tell the difference between 2 tasks
2. Model: which model you want to test
3. Generator: how to test the model
    1. Random: go through transitions of the model randomly
    2. Probability: go through transitions in a probability defined in the model
    3. All places (state machine only): try to go through transitions that can cover all places as quick as possible
    4. All transitions (state machine only): try to go through all transitions as quick as possible
3. Reducer: when a bug is captured, how to reduce the reproduce steps
    1. Random: choose 2 random places in the reproduce path, replace the steps between them by the shortest path, then try to reproduce again, then repeat
    2. Loop: choose 2 places in the reproduce path that are exactly the same, remove all steps between them, then try to reproduce again, then repeat
    3. Binary: divide the reproduce path by 2, replace the steps between the first place and the place at the middle by the shortest path, then try to reproduce, then do again with the steps between the middle place and the last place, then repeat, but this time divide by 4

## Bug

Anything that prevent the **Generator** to complete walking through the model can be captured and reported as a bug.
When a bug is found, we can see these information:

![bug](./images/getting-started/4.png)

1. Title: you can change the default title of the bug, so that it can tell what is the real problem
2. Status: can be
    1. New
    2. Reducing
    3. Reported
3. Path: Reproduce steps (or path)
4. Length: Number of steps in the reproduce path
5. Task: Which task this bug belong to
6. Bug Message: The real error that prevent the generator to complete its job
7. Messages count
8. Created at
9. Updated at
