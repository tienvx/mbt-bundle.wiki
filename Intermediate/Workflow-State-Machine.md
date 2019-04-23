> [Home](Home) / [Intermediate](Intermediate) / Workflow-State-Machine

## Terminologies

* Worflow-Net: contains workflow and state machine, is a sub-class of Petri-Net
* And-Split: ![and-split](images/workflow-state-machine/and-split.png)
* And-Join: ![and-join](images/workflow-state-machine/and-join.png)
* Or-Split: ![or-split](images/workflow-state-machine/or-split.png)
* Or-Join: ![or-join](images/workflow-state-machine/or-join.png)

## Workflow

* Can be in more than one place simultaneously
* Can be used to describe more complex logic than state machine
* Can contains And-Split, And-Join, Or-Split and Or-Join

## State Machine

* Cannot be in more than one place simultaneously
* Can be used to describe simple logic
* Can only contains Or-Split and Or-Join
