[Selenium server](https://selenium.dev/downloads/) is useful especially when you need to execute multiple tests at once
or your tests are run in different browsers - like on your CI server.

Selenium server receives commands from php-webdriver and starts new sessions using browser drivers. It acts like hub distributing the commands
among one or multiple nodes.

### Download

To run the standalone server, download `selenium-server-standalone-3.#.jar` (version 3.x) or selenium-server-#.jar (version 4.x). Latest version is available on the official [Selenium download page](https://www.selenium.dev/downloads/), all releases are available [in storage archive](http://selenium-release.storage.googleapis.com/index.html). 

Also note you must have Java 8+ installed on the system.

### Start the server
Run from command line terminal (replace # with server version).

```sh
java -jar selenium-server-#.jar
```

You may need to provide path to `chromedriver`/`geckodriver` binary (if they are not placed in system `PATH` directory):

```sh
# Chromedriver:
java -Dwebdriver.chrome.driver="/opt/chromium-browser/chromedriver" -jar vendor/bin/selenium-server-#.jar
# Geckodriver:
java -Dwebdriver.gecko.driver="/home/john/bin/geckodriver" -jar vendor/bin/selenium-server-#.jar
```

These options could be combined and you can define paths for both chromedriver and geckodriver.

### Grid mode

If you want to distribute browser sessions among multiple servers ("grid mode" - one Selenium hub and multiple Selenium nodes) please
[refer to the Grid documentation](https://selenium.dev/documentation/en/grid/).

### Install server using Docker

Selenium server could also be started inside Docker container with browser and browser drivers built in - see [docker-selenium project](https://github.com/SeleniumHQ/docker-selenium).

### Run tests via Selenium server

After your selenium server is up and running (either by running the jar file or in Docker), you can start to initiate the browser of your choice from your script:

```php
$host = 'http://localhost:4444/wd/hub'; // for selenium server version 2.x or 3.x
$host = 'http://localhost:4444'; // for selenium server version 4.x

$desiredCapabilities = DesiredCapabilities::chrome(); // or DesiredCapabilities::firefox(); etcv.
$driver = RemoteWebDriver::create($host, $desiredCapabilities);
```

### More information
For more information see [official grid documentation](https://www.selenium.dev/documentation/en/grid/).