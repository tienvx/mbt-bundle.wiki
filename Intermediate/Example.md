> [Home](Home) / [Intermediate](Intermediate) / Example

An example will help create a login form

###### Step 1: create model
```
$ mkdir src/Resources/config/models/your-folder
$ cd src/Resources/config/models/your-folder
$ touch your-model-name.yaml
```

###### Step 2: update your model
```
framework:
    workflows:
        # http://docs.opencart.com/en-gb/system/users/api/
        # https://github.com/opencart/opencart/blob/master/upload/catalog/controller/api/login.php
        your_model_name:
            type: "state_machine"
            supports:
                - Tienvx\Bundle\MbtBundle\Subject\AbstractSubject
            metadata:
                label: "Share Unshared"
                tags: ["content sharing", "share_unshared"]
            places:
                - homepage
                - dashboard
            initial_place: homepage
            transitions:
                login:
                    from: homepage
                    to: dashboard
                    metadata:
                        label: "Login using credentials"
```

###### Step 3: generate subject
```
$ tests/app/bin/console make:subject your_model_name YourModelName
```

###### Step 4: Update your subject class to test
```
<?php

namespace Acme\Bundle\SkeletonBundle\Subject;

use Facebook\WebDriver\Exception\NoSuchElementException;
use Facebook\WebDriver\Exception\TimeOutException;
use Tienvx\Bundle\MbtBundle\Subject\AbstractSubject;
use Facebook\WebDriver\WebDriverBy;
use Facebook\WebDriver\Remote\DesiredCapabilities;
use Facebook\WebDriver\Remote\WebDriverCapabilityType;
use Facebook\WebDriver\Remote\WebDriverBrowserType;
use Facebook\WebDriver\WebDriverPlatform;
use Symfony\Component\Panther\Client;
use Facebook\WebDriver\WebDriverExpectedCondition;

class YourModelName extends AbstractSubject
{
    /**
     * @var string
     */
    protected $url = 'http://example.com';
    protected $userName = 'username';
    protected $passWord = 'password';

    /**
     * @var Client
     */
    protected $client;

    public static function support(): string
    {
        return 'your_model_name';
    }

    /**
     * @throws NoSuchElementException
     * @throws TimeOutException
     */
    public function setUp()
    {
        if (!$this->testingModel) {
            if (!$this->testingSubject) {
                $caps = new DesiredCapabilities();
                $caps->setCapability(WebDriverCapabilityType::BROWSER_NAME, WebDriverBrowserType::FIREFOX);
                $caps->setCapability('platformName', WebDriverPlatform::LINUX);
                $caps->setCapability('browserVersion', '66.0.3');
                $caps->setCapability(
                    'moz:firefoxOptions',
                    ['args' => ['-headless']]
                );
                $this->client = Client::createSeleniumClient('http://hub:4444/wd/hub', $caps);
            } else {
                $this->client = Client::createChromeClient();
            }
        }
        $this->login();
    }

    /**
     * @param $id
     *
     * @throws NoSuchElementException
     * @throws TimeOutException
     */
    private function login()
    {
        if (!$this->testingModel) {
            $this->client->get($this->url);
            $this->client->waitFor('apiom-signin-form', 1);
            $this->client->findElement(WebDriverBy::cssSelector('input[type="email"]'))->sendKeys($this->userName);
            $this->client->findElement(WebDriverBy::cssSelector('input[type="password"]'))->sendKeys($this->passWord);
            $this->client->findElement(WebDriverBy::cssSelector('button'))->click();
            $this->client->wait()->until(
                WebDriverExpectedCondition::titleContains('Dashboard')
            );
        }
    }
}

```

###### Step 5: Test your model and subject
```
$ tests/app/bin/console mbt:model:test your_model_name
$ env PANTHER_NO_HEADLESS=1 tests/app/bin/console mbt:subject:test your_model_name
```