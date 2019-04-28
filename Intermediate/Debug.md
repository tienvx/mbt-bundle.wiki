> [Home](Home) / [Intermediate](Intermediate) / Debug

## Debug Api

1. Apply this patch
    ```patch
    diff --git a/docker-compose.yml b/docker-compose.yml
    index 6584338..8a43102 100644
    --- a/docker-compose.yml
    +++ b/docker-compose.yml
    @@ -16,7 +16,7 @@ services:
             depends_on:
                 - db
         api:
    -        image: 'tienvx/mbt-api'
    +        image: 'tienvx/mbt-api:debug'
             ports:
                 - 80:80
             volumes:
    @@ -33,7 +33,7 @@ services:
                 USER_PASSWORD: '$$2y$$13$$gWuD7B7irvHWJo7kMx9w8eJpLEuSZiR5iMgK1p2foCeYPsjsAk0k.'
                 ADMIN_PASSWORD: '$$2y$$13$$3rT10fXyh9o12mVSaPnbmu92HX3anslUtXabjXu6zdYojpopeFVba'
         worker:
    -        image: 'tienvx/mbt-e2e-worker'
    +        image: 'tienvx/mbt-e2e-worker:debug'
             volumes:
                 - './config/packages/dev/models:/usr/local/src/app/config/packages/dev/models'
                 - './src/Subject:/usr/local/src/app/src/Subject'
    @@ -46,6 +46,7 @@ services:
             environment:
                 DATABASE_URL: 'mysql://root:root@db:3306/db'
                 MESSENGER_TRANSPORT_DSN: 'amqp://guest:guest@queue:5672/%2f/messages'
    +            PHP_IDE_CONFIG: "serverName=mbt-worker"
         admin:
             image: 'tienvx/mbt-admin'
             ports:
    ```
2. Update configuration ![Configuration](images/debug/api/1.png)
3. Set mapping
    1. Subject ![Subject](images/debug/api/2.png)
    2. Vendor ![Vendor](images/debug/api/3.png)
3. Set breakpoints and start listening ![Breakpoint](images/debug/api/4.png)

Then you can able to debug the api.

## Debug worker

TBD
