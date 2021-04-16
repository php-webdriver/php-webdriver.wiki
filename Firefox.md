This page covers specifics of using php-webdriver with [Firefox browser](https://www.mozilla.org/en-US/firefox/new/) and [Geckodriver](https://github.com/mozilla/geckodriver).

# Contents
1. [Installation](#installation)
1. [Start Geckodriver](#start-geckodriver)
1. [Firefox Options](#firefox-options)
1. [Firefox Profile](#firefox-profile)

# Installation

First you need to install the Firefox browser. However, this is not enough, as each supported browser also needs its *browser driver*, in the case of Firefox it is *Geckodriver* (the name came from "Gecko" - browser engine used by Firefox). Browser driver is a binary file which enables the browser to be controlled using WebDriver protocol.

To use Geckodriver, you will need to [download `geckodriver`/`geckodriver.exe` executable](https://github.com/mozilla/geckodriver/releases). Make sure the path to `geckodriver`/`geckodriver.exe` is in your system PATH, so that you can easily start it. See official [Selenium documentation covering PATH setup](https://www.selenium.dev/documentation/en/webdriver/driver_requirements/). 

ℹ️ Geckodriver may be available in some Linux distributions (for example as `firefox-geckodriver` package in Ubuntu), so you can install the latest version using your system package manager.

⚠️ Make sure you have compatible version of Firefox and Geckodriver. This is most easily done by using latest stable version of Firefox and the latest released version of Geckodriver.

# Start Geckodriver

As with other browsers, there are multiple ways how to start Geckodriver instance, each suitable for different scenario.

<!-- 
## Start directly using `FirefoxDriver` class

Not implemented
-->

## Start `geckodriver` binary manually

For this case, you start geckodriver instance by yourself. It must be kept running while you start your tests. This scenario is suitable for basic local development, and also when you need to adjust the way geckodriver is started (for example the port number) or when you want to define the browser using `DesiredCapabilities` object.

```sh
$ geckodriver # or geckodriver.exe on Windows
```

Now start your PHP script in another terminal window:

```php
// my-test.php
$serverUrl = 'http://localhost:4444';
$driver = RemoteWebDriver::create($serverUrl, DesiredCapabilities::firefox());
```

```sh
$ php my-test.php
```

## Run test via Selenium server (grid) or in Docker

If you want to run your browser instances remotely (for example as a grid on CI server) or you want to start specific version of browser/Selenium in Docker, see [Selenium server wiki page](https://github.com/php-webdriver/php-webdriver/wiki/Selenium-server).

# Firefox Options

FirefoxOptions are capabilities specific to Firefox. Unlike for [ChromeOptions](https://github.com/php-webdriver/php-webdriver/wiki/Chrome#chromeoptions), php-webdriver currently does not have language-level class to set these capabilities. But there is no need to worry, they could be easily set directly, as part of DesiredCapabilities.

```php
$capabilities = DesiredCapabilities::firefox();
$capabilities->setCapability(
    FirefoxOptions::CAPABILITY, // 'moz:firefoxOptions'
    [/* list of firefoxOptions, see examples below */]
);

$driver = RemoteWebDriver::create($serverUrl, $capabilitites);
```

You can find [full list of available firefoxOptions](https://developer.mozilla.org/en-US/docs/Web/WebDriver/Capabilities/firefoxOptions) In Mozilla documentation, also see most common examples below.

#### Start Firefox in headless mode
```php
$capabilities->setCapability(
    FirefoxOptions::CAPABILITY,
    ['args' => ['-headless']]
);
```

### Set Firefox preferences (`about:config`)

Default value of `about:config` entries (Firefox preferences) could be modified using `prefs` field:

```php
$capabilities->setCapability(
    FirefoxOptions::CAPABILITY,
    [
        'prefs' => [
            'javascript.options.showInConsole' => false,
            'dom.ipc.processCount' => 4,
        ],
    ]
);
```

More information about the preferences can by found in [Firefox documentation](http://kb.mozillazine.org/About:config_entries).

### Using a Firefox executable in a non-standard location
```php
$capabilities->setCapability(
    FirefoxOptions::CAPABILITY,
    ['binary => '/home/user/Downloads/firefox-esr']
);
```

# Firefox Profile

Another option how to adjust Firefox behavior is to use custom profile. This profile is transferred to the target machine where Firefox runs.

This could be used to start Firefox with some extension, however, this feature is not yet implemented, see pull request [#596](https://github.com/php-webdriver/php-webdriver/pull/596)

### Create an instance of FirefoxProfile

```php
$profile = new FirefoxProfile();
$profile->setPreference('...', '...');
```

### Start Firefox with the profile

```php
$capabilities = DesiredCapabilities::firefox();
$capabilities->setCapability(FirefoxDriver::PROFILE, $profile);

$driver = RemoteWebDriver::create('http://localhost:4444', $capabilities);
```
