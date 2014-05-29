_Note that it is not yet pushed._

FirefoxProfile is the class managing the firefox profile. You can find more details in https://code.google.com/p/selenium/wiki/FirefoxDriver. Here is the guide of using FirefoxProfile in `facebook/php-webdirver`.

### Create an instance of FirefoxProfile
    $profile = new FirefoxProfile();

### Set Preferences
    // Let's set the start up home page to github.com/facebook/php-webdriver !
    $profile->setPreference(
      'browser.startup.homepage',
      'https://github.com/facebook/php-webdriver/'
    );

### Launch with Firefox extensions
    $profile->addExtension('/path/to/firefox/extension1.xpi')
            ->addExtension('/path/to/firefox/extension2.xpi');

### Starting Firefox with the above configuration
    $caps = DesiredCapabilities::firefox();
    $caps->setCapability(FirefoxDriver::PROFILE, $profile);

    $driver = RemoteWebDriver::create($url, $caps);