Welcome to the official Tempting documentation.

Introduction
===============
Tempting is a unique template system which uses nearly the same syntax as the Mustache template system. It doesn't provide as complex logic as other template systems on purpose: Seperating design and logic was always one of the main ambitions of the MVC concept. There is really no point in having a very complex view because that's exactly what a template system should prevent in my opinion.

Requirements
===============
Tempting works fine as long as you are running a **PHP version >= 5.4**.

However if you are using PHP7 or HHVM the performance will increase drastically.

Installation
===============
You can install Tempting via [Composer](https://getcomposer.org/).

If you don't have Composer or it doesn't work for you just [download the latest release of Tempting here](https://github.com/Chrisblue/Tempting/tags).

Setup
===============
The following steps will show you how to setup a basic environment using Tempting.
## Loading Tempting

Tempting uses the autoloader feature of Composer. If you installed Tempting via Composer you need no further setup for the autoloader. Otherwise, you have the following options:

* Add Tempting to your [PSR-4 compatible autoloader](http://www.php-fig.org/psr/psr-4/).
* Register the autloader manually:
```php
<?php
require_once '/path/to/tempting/src/Autoloader.php';
```

That's it! You should now be able to use Tempting in your project.

## Setting up the config

You can create a new instance of Tempting by using the following code:

```php
$temp = new Tempting\Tempting_Engine($_folders, $_config);
```

As you can see, there are two parameters. The first one is an array of folders. If you have for example a directory named "templates" you could just insert `array(__DIR__.'/templates/')`.

All files in this directory with the template extension (Default `.tpl`) will then be available for Tempting. The second parameter is optional and enables you to change the default setting without having to edit the class. The default config looks like this:

```php
array(
    'enable_partials' => true,
    'enable_arrays' => true,
    'extension' => '.tpl',
    'partial_max_level' => 1,
    'hide_empty_vars' => true,
    'allow_whitespaces' => false,
    'file_cache' => false
    );
```
## Configuration in detail

In this section you will learn what the options from the config-array will do.

### enable_partials

This option enables the use of partials.

If you don't want to use partials you can set this option to false to increase speed a little bit.

### enable_arrays

This option enables the use of arrays.

If you don't want to use arrays you can disable this option to get a huge performance gain.

### extension

This will setup the default extension for your template files.

### partial_max_level

This option tells how much nesting of partials is allowed. If you have a partial which inherits itself, this would normally cause some sort of infinite loop. However, Tempting doesn't allow infinite loops and will stop looping through partials according to partial_max_level.

### hide_empty_vars

If set to true, this option will hide all vars which have no value. You can set hide_empty_vars to false for debugging purposes.
> In productive environments it is recommended to set it to true, so that users can not see names of variables.

### allow_whitespaces

If set to true, this option allows you to use whitespaces between the brackets and the variable-name. This will result in a small performance loss. Tempting uses PHP's strtr function for most of the replacements. But the strtr function doesn't allow the use of patterns like RegEx.
> It is recommended to set allow_whitespaces to false.

### file_cache

File Cache will help you to speed up the instantiation of Tempting. Only use this function in a productive environment. It's main purpose is to reduce IO load. File Cache creates a file containing all template-files of a folder in compressed gzip. This file has the sha1-checksum of the folder. If you change files of a folder and file_cache is set to true you have to clear the file-cache to see changes.

> In large environments, file_cache can make a huge difference. If you have e.g. 200 files in 3 folders, Tempting would only have to get the contents of 3 files, rather than 200 files.

# More questions?

If you need any further help, just read the rest of the documentation.

If you don't find the relevant information, just report an issue. ;)