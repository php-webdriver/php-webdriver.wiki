This page covers specifics of using php-webdriver with Chrome/Chromium browser.

# Contents
1. [Installation](#installation)
1. [Start ChromeDriver](#start-chromedriver)
1. [ChromeOptions](#chromeoptions)
1. [Chrome DevTools protocol](#chrome-devtools-protocol-cdp)

# Installation

First you need to install Chrome / Chromium browser. However this is not enough, as each supported browser also needs its *browser driver*, in this case it is *ChromeDriver*. Browser driver is a binary file which enables the browser to be controlled using WebDriver protocol.

To use ChromeDriver, you will need to [download `chromedriver`/`chromedriver.exe` executable](https://chromedriver.chromium.org/). Make sure the path to `chromedriver`/`chromedriver.exe` is in your system PATH, so that you can easily start it. See official [Selenium documentation covering PATH setup](https://www.selenium.dev/documentation/en/webdriver/driver_requirements/). 

ℹ️ Chromedriver may be available in some Linux distributions (for example as `chromium-chromedriver` package in Ubuntu), so you can install the latest version using your system package manager.

⚠️ Make sure you have compatible version of Chrome and ChromeDriver (the major version number must match, for example Chrome 86.x needs ChromeDriver 86.x). If your tests started to suddenly fail, it may be possible your Chrome was auto-updated and your ChromeDriver is no longer compatible and needs to be updated to the latest version as well.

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

// ... your code

// Don't forget to always call quit() at the end so that the chromedriver process is terminated
$driver->quit();
```

## Start `chromedriver` binary manually

In this case you start chromedriver instance by yourself. It must be kept running while you start your tests. This scenario is suitable when you want to adjust the way chromedriver is started (for example the port number) or when you want to define the browser using `DesiredCapabilities object.

```sh
$ chromedriver --port=4444 # or chromedriver.exe on Windows
```

Now start your PHP script in another terminal window:

```php
// my-test.php
$serverUrl = 'http://localhost:4444'; // if you don't start chromedriver with "--port=4444" as above, default port will be 9515
$driver = RemoteWebDriver::create($serverUrl, DesiredCapabilities::chrome());
```

```sh
$ php my-test.php
```

## Run test via Selenium server (grid) or in Docker

If you want to run your browser instances remotely (for example as a grid on CI server) or you want to start specific version of browser/Selenium in Docker, see [Selenium server wiki page](https://github.com/php-webdriver/php-webdriver/wiki/Selenium-server).

# ChromeOptions

ChromeOptions is class managing additional capabilities specific to ChromeDriver. As such, those options are relevant only for Chromium-based browsers. The class has convenient methods for setting ChromeDriver-specific capabilities.

Full documentation of available ChromeOptions is available [official ChromeDriver homepage](https://chromedriver.chromium.org/capabilities).

See below for examples how to set and use ChromeOptions in php-webdriver:

### General usage

```php
// Create an instance of ChromeOptions:
$chromeOptions = new ChromeOptions();

// Configure $chromeOptions, see examples bellow:
$chromeOptions->addArguments(...);

// Create $capabilities and add configuration from ChromeOptions
$capabilities = DesiredCapabilities::chrome();
$capabilities->setCapability(ChromeOptions::CAPABILITY_W3C, $chromeOptions);

// Start the browser with $capabilities
// A) When using RemoteWebDriver::create()
$driver = RemoteWebDriver::create($serverUrl, $capabilities);
// B) When using ChromeDriver::start to start local Chromedriver
$driver = ChromeDriver::start($capabilities);
```

### Using a Chrome executable in a non-standard location

```php
$chromeOptions->setBinary('/home/user/Downloads/my_chrome_binary');
```

### Add command-line arguments

Add command-line arguments to use when starting Chrome using `addArguments()` .

See [full list of Chrome arguments](https://peter.sh/experiments/chromium-command-line-switches/).

#### Start Chrome in headless mode
```php
$chromeOptions->addArguments(['--headless']);
```

#### Start with predefined window size

Since Chromedriver 139 in headless mode use:
```php
$chromeOptions->addArguments(['--screen-info={1024x768}']);
```
See [Chromium docs](https://chromium.googlesource.com/chromium/src/+/main/components/headless/screen_info/README.md) for more information.


For non-headles Chromedriver:

```php
$chromeOptions->addArguments(['--window-size=1024,768']);
```

#### Start maximized
```php
$chromeOptions->addArguments(['--start-maximized']);
```

### Start with extension
```php

// Load extension from crx file
$chromeOptions->addExtensions([
    '/path/to/chrome/extension1.crx',
    '/path/to/chrome/extension2.crx',
]);

// Load base-64 extension from string
$chromeOptions->addEncodedExtensions([$base64EncodedExtension]);

```

### Add other capabilities, profile preferences etc.

Other options, not exposed via ChromeOptions, could be set using `setExperimentalOption()`.

See [ChromeDriver documentation](https://chromedriver.chromium.org/capabilities#TOC-Recognized-capabilities) for list of all options.

```php
// Set profile preferences
// Please note most `prefs` are not supported with Chrome in headless mode, see https://bugs.chromium.org/p/chromium/issues/detail?id=775911
$chromeOptions->setExperimentalOption(
    'prefs', 
    ['enable_referrers' => false, 'intl.accept_languages' => 'cs,cs-CZ,en']
);

// Set other chrome-capability
$chromeOptions->setExperimentalOption('excludeSwitches', ['disable-popup-blocking']);
```

# Chrome DevTools protocol (CDP)

Using php-webdriver, you can also execute commands from [Chrome DevTools protocol](https://chromedevtools.github.io/devtools-protocol/).

This may be quite useful in case you need some simple Chrome quirks (like changing user agent, manipulating geolocation etc.),
and you still want all features and benefits of Selenium and WebDriver.

Because CDP commands are executed on top of WebDriver HTTP protocol, it does not provide the benefits of CDP control
directly via WebSockets (for example binding to CDP events). This is possible using [dedicated libraries](https://github.com/jakubkulhan/chrome-devtools-protocol), but this on the other hand works only with local Chrome and have other limitations.

## Create an instance of `ChromeDevToolsDriver` class

#### With local Chrome
```php
$driver = ChromeDriver::start();

$devTools = $driver->getDevTools(); // returns ChromeDevToolsDriver instance
```

#### With remote Chrome
```php
$driver = RemoteWebDriver::create($serverUrl, DesiredCapabilities::chrome());

$devTools = new ChromeDevToolsDriver($driver);
```

## CDP examples

With `ChromeDevToolsDriver` instance in `$devTools` variable, you can execute various CDP commands.

See also [official documentation](https://chromedevtools.github.io/devtools-protocol/).

#### Get performance metrics

```php
$devTools->execute('Performance.enable');

$metrics = $devTools->execute('Performance.getMetrics');
```

#### Emulate geolocation

```php
$coordinates = [
    'latitude' => 50.1028,
    'longitude' => 14.4566,
    'accuracy' => 1,
];

$devTools->execute('Emulation.setGeolocationOverride', $coordinates);

$driver->get(/* URL of webpage which uses geolocation */);
```

#### Set custom request header

Specifies whether to always send extra HTTP headers with the requests from this page.


```php
$devTools->execute('Network.enable');
$devTools->execute('Network.setExtraHTTPHeaders', ['headers' => (object) ['My-Header' => 'My-Value']]);

// Following requests will include your additional headers:
$driver->get(/* URL */);
```

#### Change user-agent

Override browser user agent with the given string.

```php
$devTools->execute(
    'Network.setUserAgentOverride',
    ['userAgent' => 'Mozilla/5.0 (X11; Linux x86_64; rv:83.0) Gecko/20100101 Firefox/83.0']
);
```
