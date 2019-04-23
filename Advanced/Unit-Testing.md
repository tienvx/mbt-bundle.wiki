> [Home](Home) / [Advanced](Advanced) / Unit-Testing

## Unit Testing

![testing pyramid](https://upload.wikimedia.org/wikipedia/commons/6/64/Testing_Pyramid.svg)

In testing pyramid, MBT-Bundle work best with E2E and Integration testing. What if I want to apply MBT-Bundle to unit testing?
Although we do not recommend you to do so, but there is a way to do it:
1. Put these [services](https://github.com/tienvx/mbt-unit-examples/blob/master/docker-compose.yml) into your CI config file
2. In your CI config file, create a server with your latest code from development branch
3. From your subject (PHP code), request to that server to test
4. Finally, continue edit your CI config file, create tasks to start testing your service:
```
curl 'http://localhost/mbt-api/bulk-create-tags' -H 'Content-Type: application/json' -H 'Authorization: Bearer [TOKEN]' --data '{"title":"Bulk Tasks By Model's Tags","tags":["shopping cart","checkout","product"],"generator":"random","metaData":{"maxPathLength":300,"transitionCoverage":100,"placeCoverage":100},"reducer":"loop","takeScreenshots":true,"reportBug":true}'
```

### Notes
1. The docker image tienvx/mbt-unit only support slack reporter, you may want to extend it, add more libraries to allow
to send bug reports to where you want
2. The runner only have 1 worker, so this work best if your service have small number of models. If your unit test cases
run very slow, try split your code with related models into a new service.
