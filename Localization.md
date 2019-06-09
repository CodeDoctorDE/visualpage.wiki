Include the script with this line of code in your html file! Please add jquery too!
```html
<script src="https://visualpage.tk/api/localization.js"></script>
```

If you want to setup a language text, you must add the lang class to the element and write #lang to every attribute you want to localize!
To localize the page, use the method `localize(file, errorCallback, successCallback);`!

To use a custom prefix, use the method `localize(file, errorCallback, successCallback, prefix);`!

## Example

### HTML File:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script src="https://codedoctorde.github.io/visualpage/api/localization.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Localization Example</title>
    <script>
        $(document).ready(function () {
            localize("https://codedoctorde.github.io/api/examples/localization.json",function(){
                // Error
                alert("Couldn't load the language file!");
            },function(){
                // Success
                console.log("Successfully loaded the language file!");
            });
        });
    </script>
</head>
<body>
    <p class="lang">#lang welcome</p>
    <footer>
        Localization by github.com/CodeDoctorDE
    </footer>
</body>
</html>
```
See a preview from this file [here](https://codedoctorde.github.io/api/examples/localization.html)

### JSON File:
```json
{"welcome":"Welcome on the page!"}
```