On this page you will learn how to use tags to create dynamic templates. Tempting replaces tags with the contents of variables whenever they are defined. Content between double curly brackts _(`{{` and `}}`)_ is considered a tag.

# Existing Tags

As of version 1.0, there are **four types of tags** which will be replaced with content according to their meaning.

## Partials

A partial is the inclusion of another template-file into the current file. The most common example would be the inclusion of a head and footer file. Partials start with `>` and contain the filename.

### Main:
```html
{{>head}}
<p>My name is {{name}} and I am from {{region}}.</p>
<p>I like {{likes}}.</p>
{{>foot}}
```

### Head (head.tpl):
```html
<!Doctype html>
<html>
    <head>
        <title>Who am I?</title>
    </head>
    <body>
```

### Foot (foot.tpl):
```html
    <footer>
        <hr />
        <p>Copyright text, etc.</p>
    </footer>
    </body>
</html>
```

The example would output the contents of the main template file with a custom head and foot area. Partials can be very useful to quickly change template parts globally.

> **Note:** A partial can also include another partial and so on. But the allowed level of nesting depends on the configuration of partial_max_level.

