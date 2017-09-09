This page is work-in-progress part of [#469](https://github.com/facebook/php-webdriver/issues/469) - it is supposed to summarize differences between legacy [JsonWireProtocol](https://github.com/SeleniumHQ/selenium/wiki/JsonWireProtocol) and new [W3C WebDriver](https://w3c.github.io/webdriver/webdriver-spec.html). 

# Endpoints
TBD

# New session

### JsonWireProtocol
`POST /session`
```json
{
  "desiredCapabilities": {
    "chromeOptions": {
      "binary": "/usr/bin/browser-binary",
      "args": ["--headless"]
    },
    "browserName": "chrome",
    "platform": "LINUX",
    "requiredCapabilities": {}
  }
}
```

### W3C WebDriver [[ref.](https://w3c.github.io/webdriver/webdriver-spec.html#dfn-new-session)]
`POST /session`
```json
{
  "capabilities": {
    "alwaysMatch": {
      "browserName": "firefox",
      "platformName": "linux",
      "moz:browserOptions": {
        "binary": "/usr/bin/browser-binary",
        "args": ["--start-page=http://example.com"],
      },
    },
    "firstMatch": []
  }
}

```

# Capabilities
| JsonWireProtocol [[ref.](https://github.com/SeleniumHQ/selenium/wiki/DesiredCapabilities)] | W3C WebDriver [[ref.](https://w3c.github.io/webdriver/webdriver-spec.html#capabilities)] | Note             |
|------------------|------------------|------------------|
| browserName | browserName | Lowercase |
| version | browserVersion | |
| platform | platformName | Lowercase |
| handlesAlerts | - | |
| cssSelectorsEnabled | - | |
| javascriptEnabled | - | | 
| databaseEnabled | - | | 
| locationContextEnabled | - | | 
| applicationCacheEnabled | - | | 
| browserConnectionEnabled | - | | 
| webStorageEnabled | - | | 
| acceptSslCerts | acceptInsecureCerts | | 
| rotatable | - | | 
| nativeEvents | - | | 
| proxy | proxy | | 
| unexpectedAlertBehaviour | - | | 
| elementScrollBehavior | - | | 
| - | pageLoadStrategy | | 
| - | setWindowRect | | 
| - | timeouts | | 
| - | unhandledPromptBehavior | | 
| - | <prefix>:browserSpecificCapability | Custom browser capabilities extension |


# Actions
TBD
