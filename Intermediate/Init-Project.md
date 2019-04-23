> [Home](Home) / [Intermediate](Intermediate) / Init-Project

There are 3 main steps that will need to do when you start testing your project:

1. Create bundle that contain models and subjects
    1. Create a blank bundle:
    ```
    $ composer create-project tienvx/mbt-bundle-skeleton my-project
    ```
    2. If you feel lost, clone this bundle and edit it instead
    ```
    $ git@github.com:tienvx/mbt-examples-bundle.git
    ```
    3. To make life easier, we created 3 commands to allow you to generate code from your model
    ```
    $ tests/app/bin/console make:generator name ClassName
    $ tests/app/bin/console make:subject name ClassName
    $ tests/app/bin/console make:reducer name ClassName
    ```
2. Build docker images that contains the bundle
    1. Create 2 docker files (name it Dockerfile):
        1. Api
        ```
        FROM tienvx/mbt-api:v1.6.1
        RUN curl -sSL https://getcomposer.org/composer.phar -o /usr/bin/composer && \
            chmod +x /usr/bin/composer && \
            composer require -q your-name/your-bundle && \
            composer clearcache -q && \
        rm /usr/bin/composer
        ```
        2. Worker
        ```
        FROM tienvx/mbt-worker:v1.6.1
        RUN curl -sSL https://getcomposer.org/composer.phar -o /usr/bin/composer && \
            chmod +x /usr/bin/composer && \
            composer require -q your-name/your-bundle && \
            composer clearcache -q && \
        rm /usr/bin/composer
        ```
    2. Build them
        1. Api
        ```
        $ docker build -t your-name/your-api-image -f path/to/Dockerfile .
        ```
        2. Worker
        ```
        $ docker build -t your-name/your-worker-image -f path/to/Dockerfile .
        ```
3. Deploy
    1. Create docker-compose.yaml file to contains all services. You can use this [example](https://github.com/tienvx/mbt-examples/blob/master/docker-compose.yml)
    2. Replace api and worker with your image
    ```
    api:
        image: "your-name/your-api-image"
    worker:
        image: "your-name/your-worker-image"
    ```
