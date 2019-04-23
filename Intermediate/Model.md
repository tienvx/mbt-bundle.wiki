> [Home](Home) / [Intermediate](Intermediate) / Model

A model is a yaml file that describe your business logic
Here are some example models:
![models](images/getting-started/models.png)

These information are needed when defining a model:

1. type: can be workflow or state_machine
    1. workflow: can be in more than one place simultaneously
    2. state_machine: cannot be in more than one place simultaneously
2. supports
3. metadata
    1. label: describe what model is, to tell difference between 2 models
    2. tags
4. places: list all places in this model
5. initial_place: the first place for **generator** to walk through the model
6. transitions: list all transitions in this model
    1. from: the start place
    2. to: the end place
    3. guard: the condition of this condition, whether the **generator** can go through this transition or not
    4. metadata
        1. label: describe the transition
        2. probability: How often a transition appear in the path
        3. weight: How much effort to do a transition

Here are some useful tips:

1. Try to make your model simple
2. Try to split your business logic into small models
3. Try to use directories to manage your models
