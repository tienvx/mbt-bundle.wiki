A subject will help model interact with the system under test

To create a subject for a new model, run this command
```
$ docker exec -it mbt-examples_api_1 bin/console make:subject pull_request PullRequest
```

Here are some useful tips:

1. Subject can be use to test any project, from api to web applications
2. Subject must implement `SubjectInterface`, which must have method `support()` to tell which model it belong to
3. When you see a bug, throw new exception, but only if value of the property `testing` is equals to `true`
