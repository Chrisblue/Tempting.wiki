The most basic form of a tag would be a variable. A variable will be rendered unless it contains an array. Here is a quick example:

### Template:
```html
<!Doctype html>
<html>
    <head>
        <title>Who am I?</title>
    </head>
    <body>
        <p>My name is {{name}} and I am from {{region}}.</p>
        <p>I like {{likes}}.</p>
    </body>
</html>
```

### Arguments:
```php
array(
    'name' => 'Chris',
    'region' => 'Germany',
    'likes' => 'The <canvas> tag'
));
```

The output would be:
```
My name is Chris and I am from Germany.
I like the &lt;canvas&gt; tag.
```

As you can see this example also covers another function of Tempting. HTML- and PHP tags will be automatically converted, so there would be no opened canvas tag remaining. If you have user-data you don't have to care about manually converting the string.

But what, if you want to display HTML? Just add an exclamation mark right before the variable name and the string won't be converted. So `{{!likes}}` would output unfiltered HTML.