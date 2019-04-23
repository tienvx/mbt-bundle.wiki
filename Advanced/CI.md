> [Home](Home) / [Advanced](Advanced) / CI

We support 3 endpoints so that we can integrate it with CI:

1. Create bulk tasks for all models
```
curl 'http://localhost/mbt-api/bulk-create-all' -H 'Content-Type: application/json' -H 'Authorization: Bearer [TOKEN]' --data '{"title":"Bulk Tasks For All Models","generator":"random","metaData":{"maxPathLength":300,"transitionCoverage":100,"placeCoverage":100},"reducer":"loop","takeScreenshots":true,"reportBug":true}'
```
2. Create bulk tasks by model tag(s)
```
curl 'http://localhost/mbt-api/bulk-create-tags' -H 'Content-Type: application/json' -H 'Authorization: Bearer [TOKEN]' --data '{"title":"Bulk Tasks By Model's Tags","tags":["shopping cart","checkout","product"],"generator":"random","metaData":{"maxPathLength":300,"transitionCoverage":100,"placeCoverage":100},"reducer":"loop","takeScreenshots":true,"reportBug":true}'
```
3. Create bulk tasks by models
```
curl 'http://localhost/mbt-api/bulk-create' -H 'Content-Type: application/json' -H 'Authorization: Bearer [TOKEN]' --data '{"title":"Bulk Tasks By Models","models":["/mbt-api/models/article","/mbt-api/models/pull_request"],"generator":"random","metaData":{"maxPathLength":300,"transitionCoverage":100,"placeCoverage":100},"reducer":"loop","takeScreenshots":true,"reportBug":true}'
```

Note:
* Login to get token
```
curl 'http://localhost/mbt-api/login_check' -H 'Content-Type: application/json' --data '{"username":"admin","password":"admin"}'
```
* By default, token last for 1 hour
