The placeholder tag allows you to display alternative data if an array or a variable is empty or not set. You could e.g. display a login form if a user is not logged in. A placeholder starts with `{{^placeholder}}` and ends with `{{/placeholder}}`.

### Data
```php
'section' => array()
```

### Template
```html
{{^section}}
<p>Section must be empty. :-/</p>
{{/section}}
```

### Output
section must be empty. :-/