ChromeDriver is implementation of WebDriver protocol for Chrome/Chromium browsers. You will need to download ChromeDriver executable to run tests in Chrome/Chromium from https://chromedriver.chromium.org/

The binary is necessary if you run tests via Selenium standalone server or directly via ChromeDriver. 

### Run test via Selenium server

If you have `chromedriver.exe`/`chromedriver` in the system PATH directory path or in the same directory as Selenium server, you don't need any additional setup.

However if you have `chromedriver.exe`/`chromedriver` elsewhere, you must pass path to the binary like this: 

```bat
$ java -jar selenium-server-standalone-3.141.59.jar -Dwebdriver.chrome.driver=/path/to/chromedriver.exe
```

Then initiate the browser:

```php
$capabilities = DesiredCapabilities::chrome(); 
$driver = RemoteWebDriver::create($host, $capabilities, 5000);
```

### Run tests directly via ChromeDriver

After downloading the binary, you can start Chrome even without the Selenium standalone server jar:

```php
  putenv('WEBDRIVER_CHROME_DRIVER=/path/to/chromedriver');
  $driver = ChromeDriver::start();
```

