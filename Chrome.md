This page covers specifics of using php-webdriver with Chrome/Chromium browser.

# Contents
1. [Installation](#installation)
1. [Start ChromeDriver](#start-chromedriver)

# Installation

First you need to install Chrome / Chromium browser. However this is not enough, each supported browser needs also its *browser driver*, in this case it is *ChromeDriver*. Browser driver is a binary file which enables the browser to be controlled using WebDriver protocol.

To use ChromeDriver, you will need [download `chromedriver` executable](https://chromedriver.chromium.org/). Make sure path to `chromedriver` is in your system PATH, so that you can easily start it. See official [Selenium documentation covering PATH setup](https://www.selenium.dev/documentation/en/webdriver/driver_requirements/). 

ℹ️ Chromedriver may be available in some Linux distributions (for example as `chromium-chromedriver` package in Ubuntu), so you can install lates version using your system package manager.

⚠️ Make sure you have compatible version of Chrome and ChromeDriver. If your tests started to suddenly fail, it may be possible your Chrome was auto-updated and your ChromeDriver is no longer compatible.

# Start ChromeDriver

As with other browsers, there are multiple ways how to start ChromeDriver instance, each suitable for different scenario.

## Start directly using `ChromeDriver` class

In this case php-webdriver takes care of starting and setting up chromedriver. This is suitable for simple cases, when you run the browser locally on your computer.

If you installed chromedriver in your system PATH, you can just start it like this:

```php
$driver = ChromeDriver::start();
$driver->get('https://google.com');
```
When ChromeDriver is installed elsewhere, define path to chromedriver executable using `WEBDRIVER_CHROME_DRIVER` environment variable:

```php
putenv('WEBDRIVER_CHROME_DRIVER=/path/to/chromedriver');
$driver = ChromeDriver::start();
```
or you can define the environment variable before starting the PHP script:
```sh
$ export WEBDRIVER_CHROME_DRIVER=/path/to/chromedriver
$ php my-test.php
```
```php
// my-test.php
$driver = ChromeDriver::start();
```

## Start `chromedriver` binary manually

In this case you start chromedriver instance by yourself. It must be kept running while you start your tests. This scenario is suitable when you want to adjust the way chromedriver is started (for example the port number) or when you want to define the browser using DesiredCapabilities object.

```sh
$ chromedriver --port=4444
```

Now start your PHP script in another terminal window:

```php
// my-test.php
$host = 'http://localhost:4444';
$driver = RemoteWebDriver::create($host, DesiredCapabilities::chrome());
```

```sh
$ php my-test.php
```

## Run test via Selenium server (grid) or in Docker

If you want to run your browser instances remotely (for example as a grid on CI server) or you want to start specific version of browser/Selenium in Docker, see [Selenium server wiki page](https://github.com/php-webdriver/php-webdriver/wiki/Selenium-server).