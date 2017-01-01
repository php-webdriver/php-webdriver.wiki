Consider the following `<input>` html element.

```
<input type='file' id='file_input'></input>
```

```
<?php
  // getting the input element
  $fileInput = $driver->findElement(
    WebDriverBy::id('file_input')
  );

  // set the file detector
  $fileInput->setFileDetector(new LocalFileDetector());

  // upload the file and submit the form
  $fileInput->sendKeys($filePath)->submit();
```
