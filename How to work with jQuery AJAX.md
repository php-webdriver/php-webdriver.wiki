```php
$submitButton = $driver->findElement(\WebDriverBy::id('Submit'));
$submitButton->click();
waitForAjax($driver);
$anotherButton = $driver->findElement(webdriverby::id('secondButton'));
```

* Where waitForAjax method is defined as
* Two methods are defined use one of these
```php
function waitForAjax($driver)
{
    do {
        sleep(2);
    } while ($driver->executeScript('return jQuery.active'));
}
```

```php
function waitForAjax($driver)
{
    // wait for at most 30s, retry every 2000ms (2s)
    $driver->wait(30, 2000)->until(
        function ($driver) {
            return !$driver->executeScript('return jQuery.active');
        }
    );
}
```

Original article/Other solutions
http://agilesoftwaretesting.com/?p=111