# Setting a proxy for your browser

Example for an HTTP and SSL proxy:

```php
$seleniumServerUrl = 'http://localhost:4444';

$proxyUrl = '127.0.0.1:2043'; // if the proxy requires authentication, use URL in format 'username:password@127.0.0.1:2043'

$capabilities = [
    WebDriverCapabilityType::BROWSER_NAME => 'firefox',
    WebDriverCapabilityType::PROXY => [
        'proxyType' => 'manual',
        'httpProxy' => $proxyUrl,
        'sslProxy' => $proxyUrl,
    ],
];
$driver = RemoteWebDriver::create($seleniumServerUrl, $capabilities);
```

See [W3C WebDriver specification](https://www.w3.org/TR/webdriver/#proxy) for more proxy configuration options.