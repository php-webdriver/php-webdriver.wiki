Php-webdriver provides helper classes to simplify interaction with `<select>`, `<input type="checkbox">` and `<input type="radio">` elements.

## Select (`WebDriverSelect` helper class)

Consider following `<select>` tag, with "English" option preselected.

```html
<select name="language">
    <option value="cs">Czech</option>
    <option value="de">German</option>
    <option value="en_GB" selected>English (UK)</option>
    <option value="fr">French</option>
</select>
```

Use `WebDriverSelect` class to interact with the `<select>` element:

```php
// First find the <select> element
$selectElement = $driver->findElement(WebDriverBy::name('language'));

// Now pass it to WebDriverSelect constructor
$select = new WebDriverSelect($selectElement);

// Get value of first selected option:
echo $select->getFirstSelectedOption()->getAttribute('value'); // will return "en_GB"
echo $select->getFirstSelectedOption()->getText(); // will return "English"

// Get all available <options>
$options = $select->getOptions(); // Will return array of all available <option> elements

// Get all selected options - useful when dealing with multi-select
$selectedOptions = $select->getAllSelectedOptions(); // will contain array of all selected <option> elements

// Select option
$select->selectByValue('fr'); // Will select "French"
$select->selectByIndex(1); // Will select "German"
$select->selectByVisibleText('Czech'); // Will select "Czech"
$select->selectByVisiblePartialText('UK'); // Will select "English (UK)"

// When dealing with multi-select, following methods might be useful:
$select->deselectAll();
$select->deselectByValue('...');
$select->deselectByIndex(0);
$select->deselectByVisibleText('...');
$select->deselectByVisiblePartialText('...');
```

## Checkboxes (`WebDriverCheckboxes` helper class)
TODO

## Radio buttons (`WebDriverRadios` helper class)
TODO