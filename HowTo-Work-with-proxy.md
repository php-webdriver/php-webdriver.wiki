# Setting a proxy for your browser

Example for an HTTP and SSL proxy:

```php
$wd_host = 'http://localhost:4444/wd/hub';
$capabilities = [
    WebDriverCapabilityType::BROWSER_NAME => 'firefox',
    WebDriverCapabilityType::PROXY => [
        'proxyType' => 'manual',
        'httpProxy' => '127.0.0.1:2043',
        'sslProxy' => '127.0.0.1:2043',
    ],
];
$driver = RemoteWebDriver::create($wd_host, $capabilities);
```

See https://code.google.com/p/selenium/wiki/DesiredCapabilities#Proxy_JSON_Object for more options.

To use a proxy with a basic authentication for Chrome/Chromium, you need to use a plugin. Details https://github.com/RobinDev/Selenium-Chrome-HTTP-Private-Proxy

# Firefox 48+
Please note issues https://github.com/php-webdriver/php-webdriver/issues/334 and https://github.com/mozilla/geckodriver/issues/97 - the proxy support in Firefox 48 and newer is currently not compatible with php-webdriver. The workaround if you depend on proxy is to use Firefox 47.0.1 or Firefox ESR, or different browser.