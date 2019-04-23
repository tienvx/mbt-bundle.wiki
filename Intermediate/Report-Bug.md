> [Home](Home) / [Intermediate](Intermediate) / Report-Bug

To report a bug to external service (e.g. Slack, Gmail), we have to do 2 things:

1. Configure services we want to report the bug. There are 3 places to do so:
    1. List services out in `reporters.yaml`. Here are some example configuration taken from [mbt-examples](https://github.com/tienvx/mbt-examples) project:
    ```
    monolog:
        channels: ['mbt']
        handlers:
            slack:
                type: slack
                token: 'xxxx-xxxxxxxxxxx-xxxxxxxxx-xxxxxxxxxx-xxxxxx'
                channel: '#name-of-channel'
                channels: [mbt]
                level: error
            swift:
                type: swift_mailer
                from_email: 'mbt@example.com'
                to_email:   'error@example.com'
                # or list of recipients
                # to_email:   ['dev1@example.com', 'dev2@example.com', ...]
                subject:      'A Bug Was Found!'
                formatter: mbt.bug_formatter
                content_type: text/html
                channels: [mbt]
                level: error
    ```
    2. Depend on each service, we may need to add additional environment variables to `docker-compose.yml`, for example:
    ```
    MAILER_URL: 'smtp://localhost:25?encryption=ssl&auth_mode=login&username=&password='
    ```
    3. If service need additional code to work, we need to install the bundle in `Dockerfile`
    ```
    RUN composer require symfony/swiftmailer-bundle
    ```
2. When creating new task, remember toggle 'Report Bug' on ![report-bug](images/report-bug/report-bug.png)

Enjoy:
1. ![slack](images/report-bug/slack.png)
2. ![gmail](images/report-bug/gmail.png)

Notes:
1. If you don't know how to get smtp information for gmail, check it out [here](https://support.teamgate.com/hc/en-us/articles/115002064229-How-to-set-up-Outgoing-SMTP-email-settings-while-using-2-step-verification-in-Gmail-)
2. If you don't know how to get slack api token, check it out [here](https://get.slack.help/hc/en-us/articles/215770388-Create-and-regenerate-API-tokens)
3. If you want to verify the bug before report it:
    1. Don't toggle 'Report Bug' on while creating tasks
    2. Once you done verify the bug, use report bulk action ![report bulk action](images/report-bug/report-action.png)
