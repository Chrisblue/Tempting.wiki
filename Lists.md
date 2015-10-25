Lists contain multiple data and can be useful to display a lot of data.
Lists start with `{{#LIST}}` and end with `{{/LIST}}`.
There are basically two types of lists:

## Explicit Lists

Explicit lists are made from arrays which have named keys. Here is an example:

### Data
```php
'ingredients' => array(
    array('name' => 'sugar', 'amount' => '100g' ),
    array('name' => 'milk', 'amount' => '1L' ),
    array('name' => 'eggs', 'amount' => '6' ),
)
```

### Template
```html
<!Doctype html>
<html>
    <head>
        <title>{{title}}</title>
    </head>
    <body>
        <ol>{{#ingredients}}
            <li><ul>
                <li><b>Ingredient:</b> {{name}}</li>
                <li><b>Amount:</b> {{amount}}</li>
            </ul></li>
        {{/ingredients}}</ol>
    </body>
</html>
```

### Output

1. 
  * **Ingredient:** sugar
  * **Amount:** 100g
2. 
  * **Ingredient:** milk
  * **Amount:** 1L
3. 
  * **Ingredient:** eggs
  * **Amount:** 6

## Implicit Lists
Implicit Lists are made from arrays which have no named keys.

An array item from an implicit list can be displayed by using `{{.}}`

### Data
```php
'numbers' => array(1,2,3)
```

### Template
```html
<ul>{{#numbers}}
    <li>item {{.}}</li>
{{/numbers}}</ul>
```

### Output

* item 1
* item 2
* item 3