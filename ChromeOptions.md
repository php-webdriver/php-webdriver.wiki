ChromeOptions is the class managing the chrome capabilities in ChromeDriver. You can find more details in https://sites.google.com/a/chromium.org/chromedriver/capabilities. Here is the guide of using ChromeOptions in `php-webdriver/webdriver`.

### Create an instance of ChromeOptions
```php
    $options = new ChromeOptions();
```

### Start headless Chrome

```php
    $options->addArguments(['--headless', 'window-size=1024,768']);
```
### Using a different Chrome executable
```php
    // Setting the binary is optional. 
    $options->setBinary('/home/php-webdriver/chrome/my_chrome_binary');
```
### Adding Arguments
```php
    // Available options:
    // http://peter.sh/experiments/chromium-command-line-switches/
    $options->addArguments([
      '--window-size=571,428',
    ]);
```
### Adding Experimental Capabilities
```php
    // Available capabilities:
    // http://chromedriver.chromium.org/capabilities
    $options->setExperimentalOption('excludeSwitches', ['enable-automation']);
```
### Launch with Chrome extensions
```php
    // Setting extensions is also optional
    $options->addExtensions([
      '/path/to/chrome/extension1.crx',
      '/path/to/chrome/extension2.crx',
    ]);
```
### Starting Chrome with the above configuration
```php
    $caps = DesiredCapabilities::chrome();
    $caps->setCapability(ChromeOptions::CAPABILITY, $options);

    $driver = RemoteWebDriver::create($serverUrl, $caps);
```