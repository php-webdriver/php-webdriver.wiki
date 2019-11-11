**Consider the following `<input>` html element.**

```html
  <!-- Upload input element -->
  <input type="file" id="file_input"></input>
```

**Your upload code will look like this:**

```php
  // getting the input element
  $fileInput = $driver->findElement(WebDriverBy::id('file_input'));

  // set the file detector
  $fileInput->setFileDetector(new LocalFileDetector());

  // upload the file and immediatelly submit the form
  $fileInput->sendKeys($filePath)
      ->submit();

  // you can also just fill the file input and submit the form later
  $fileInput->sendKeys($filePath);
  // ... do some other stuff in the form, then submit the whole form:
  $form->submit(); // if form is WebDriverElement representing <form>


```

**To upload remote hosted images you need to save them locally first:**

```php
  // set local temp path
  $remote_image = __DIR__ . '/tmp/image-'.time().'.jpg';
 
  // copy file to your local box
  copy('http://www.site.com/image/photo.jpg', $remote_image);

  // getting the input element
  $fileInput = $driver->findElement(WebDriverBy::id('file_input'));

  // set the file detector
  $fileInput->setFileDetector(new LocalFileDetector());

  // upload the file and submit the form
  $fileInput->sendKeys($remote_image)->submit();

  // clean up by removing the tmp save image
  unlink($remote_image);
```

