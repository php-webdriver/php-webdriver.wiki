Since version 1.8.0, php-webdriver allows sending custom commands to the remote end.

This is useful for eg. vendor-specific commands, which are not part of the [W3C WebDriver standard](https://w3c.github.io/webdriver/) and are only available in specific browsers, or for commands which were not yet implemented in this library.

```php
$driver = RemoteWebDriver::create($host, $capabilitites);

// Execute Mozilla vendor-specific print command
$driver->executeCustomCommand(
    '/session/:sessionId/moz/print/', 
    'POST'
);

// Execute Mozilla vendor-specific full-page screenshot command
$screenshot = $driver->executeCustomCommand(
    '/session/:sessionId/moz/screenshot/full/',
    'POST'
);
file_put_contents('full.png', base64_decode($screenshot));

// Execute Appium command to get content of the system clipboard
$clipboard = $driver->executeCustomCommand(
    '/session/:sessionId/appium/device/get_clipboard/',
    'POST'
);

// Execute ChromeDevTools protocol command
$result = $driver->executeCustomCommand(
    '/session/:sessionId/chromium/send_command_and_get_result',
    'POST',
    ['cmd' => 'Runtime.evaluate', 'params' => ['expression' => 'window.location.toString()']]
);
```
