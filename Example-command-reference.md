# Example command reference
## Overview
Here is my attempt at helping others learn to use this binding. Others out there who are more experienced with this PHP binding, please add to this page as you get to it please.

## Working with elements
**NOTE:** some examples below may be done shorthand, in single line chained calls from the session object, though if we wanted to perform several actions on the same element, we could save the WebDriverElement into a variable and then make subsequent calls from that element.

### Getting text of an element
```php
$result = $driver->findElement(WebDriverBy::id('signin'))->getText();
```

### Triggering mouseover event (hover)
```php
$element = $driver->findElement(WebDriverBy::id('some_id'));
$driver->getMouse()->mouseMove($element->getCoordinates());
```

### Clicking an element (link, checkbox, etc.)
```php
$driver->findElement(WebDriverBy::id('signin'))->click();
```

### Typing into text field
```php
$driver->findElement(WebDriverBy::id("element id"))->sendKeys("I want to send this");
```

### How to clear the existing value in text field

If a text field already has a non-empty value and you want to update that field, here's how to clear the existing value:

```php
$driver->findElement(WebDriverBy::id("element id"))->clear();
```
This also works for editable divs.

### How to check if an element is visible

```php
$element = $driver->findElement(WebDriverBy::id('element id'));
if ($element->isDisplayed()) {
    // do something...
}
```

### How to reload the page

```php
$driver->navigate()->refresh();
```

More methods related to navigation can be found in [WebDriverNavigation](https://github.com/php-webdriver/php-webdriver/blob/main/lib/WebDriverNavigation.php) class.

### Interacting with special form elements (`<select>`, checkboxes, radio buttons)

Php-webdriver contain helper classes to simplify interaction with these form elements.

```php
$selectElement = $driver->findElement(WebDriverBy::name('language-select'));
$select = new WebDriverSelect($selectElement); // use WebDriverRadio for radio buttons or WebDriverCheckboxes for check boxes

// Get value of first selected option:
echo $select->getFirstSelectedOption()->getText();

// Get all selected options - useful when dealing with multi-select
$selectedOptions = $select->getAllSelectedOptions();

// Select option
$select->selectByValue('fr');
$select->selectByIndex(1);
$select->selectByVisibleText('Czech');
$select->selectByVisiblePartialText('UK');
```

See wiki page [Select, checkboxes, radio-buttons](https://github.com/php-webdriver/php-webdriver/wiki/Select,-checkboxes,-radio-buttons) for more details and examples.

## Alerts, confirmations and prompts

See dedicated page with [more examples](https://github.com/php-webdriver/php-webdriver/wiki/Alert,-tabs,-frames,-iframes).

### Alerts

```php
$driver->switchTo()->alert()->dismiss(); // dismiss
$driver->switchTo()->alert()->getText(); // get alert text, works for confirmations and prompts
```

### Confirmations

```php
$driver->switchTo()->alert()->accept(); // accept
$driver->switchTo()->alert()->dismiss(); // dismiss
```

### Prompts

```php
$driver->switchTo()->alert()->sendKeys('Test'); // enter text
$driver->switchTo()->alert()->accept(); // submit

$driver->switchTo()->alert()->dismiss(); // dismiss
```

## Windows, tabs, frames, iframes

See dedicated page with [more examples](https://github.com/php-webdriver/php-webdriver/wiki/Alert,-tabs,-frames,-iframes).

### Browser window

```php
// Maximize
$driver->manage()->window()->maximize();

// Set fullscreen mode (this obviously does not have any effect in headless mode)
$driver->manage()->window()->fullscreen(); 

// Get window size
$windowDiemensions = $this->driver->manage()->window()->getSize();
echo 'Window dimensions: ' . $windowDiemensions->getWidth() . 'x' . $windowDiemensions->getHeight(); // output something like "Window dimensions: 800x600"

// Set window size to 800x600 px
$driver->manage()->window()->setSize(new WebDriverDimension(800, 600));
```

### Window handling

#### Getting current window handle

"Window handle" is unique identifier of every top-level browsing context (window or tab).

```php
$handle = $session->getWindowHandle();
```

#### Getting all window handles

```php
$handles = $session->getWindowHandles();
```

#### Switching to window by its handle

```php
$driver->switchTo()->window($handle);
```

#### Open a new tab or window

```php
$driver->switchTo()->newWindow(); // window type (new tab or new window) could be passed as optional argument
```

See [more details and examples](https://github.com/php-webdriver/php-webdriver/wiki/Alert,-tabs,-frames,-iframes#window-tab) on window handling.

### Frames, iframes

```php
// Find an iframe element
$iframe = $session->findElement(WebDriverBy::tagName('iframe'));

// Switch to iframe inside this element
$session->switchTo()->frame($iframe); // you can also identify frame by its number (frame identifier)

// Do whatever you needed to do in the frame/iframe

// Go back to the main document
$session->switchTo()->defaultContent();  // this is the same as $session->switchTo()->frame();
```

See [more examples](https://github.com/php-webdriver/php-webdriver/wiki/Alert,-tabs,-frames,-iframes).

## Executing JavaScript via WebDriver

### Synchronous script execution

Inject a snippet of JavaScript into the page for execution in the context of the currently active page/frame.
The executed script is assumed to be synchronous and the result of evaluating the script will be returned.

  
```php
$session->executeScript('document.body.style.backgroundColor = "red";'); // this will set document background to red

$scriptResult = $session->executeScript('return document.title;'); 
// $scriptResult now contains page title
```

You may also pass elements to the JavaScript code you are executing as a second argument of `executeScript()` or `executeAsyncScript()`. Inside the script they will be available in `arguments` array:

```php
$element1 = $driver->findElement(WebDriverBy::cssSelector('.foo'));
$element2 = $driver->findElement(WebDriverBy::cssSelector('.bar'));

$this->driver->executeScript('
    var element1 = arguments[0];
    var element2 = arguments[1];
    element1.innerHTML = 'foo';
    // ...
    ',
    [$element1, $element2]
);

```

### Asynchronous script execution

The driver will pass a callback as the last argument to the snippet, and block until the callback is invoked.

You may need to define script timeout using `setScriptTimeout()` method of `WebDriverTimeouts` first.

```php
$this->driver->manage()->timeouts()->setScriptTimeout(5);
$scriptResult = $session->executeAsyncScript('
    var callback = arguments[arguments.length - 1];
    // do something, the PHP script execution will be blocked until you call callback()
    callback("you can also return something using this callback");
');

// $scriptResult now contains the returned text
```

### Get attribute of an element
```php
$title = $driver->findElement(WebDriverBy::id('signin'))->getAttribute('title');
```

### Get value of an input element

```php
$inputElement = $driver->findElement(WebDriverBy::id('username'))
$value = $inputElement->getAttribute('value');
```

## Screenshots

### Screenshot of current view

```php
// Save to file:
$driver->takeScreenshot('screenshot.png');

// Store in variable:
$screenshotData = $driver->takeScreenshot();
```

### Screenshot of an element

```php
$element = $driver->findElement(WebDriverBy::id('some_id'));

// Save to file:
$element->takeElementScreenshot('element-screenshot.png');

// Store in variable:
$elementScreenshotData = $element->takeElementScreenshot();
```

## Custom commands

Php-webdriver also allows sending any [custom command](https://github.com/php-webdriver/php-webdriver/wiki/Custom-commands).
This may be useful for some browser specific commands, which are not directly implemented in php-webdriver.
