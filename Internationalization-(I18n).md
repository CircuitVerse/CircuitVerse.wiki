# Internationalization in CircuitVerse main platform

## Introduction

CircuitVerse as an online learning platform aims at providing facilities and services for rich learning experience to our users in English as well as in their own native language.

Internationalization, also abbreviated as I18n, is a process of abstracting the strings out of application in form of keyed dictionaries (we use ```.yml``` file format) and having their translations in the desired language so that the platform can be represented in multiple languages.

Internationalization and localization of CircuitVerse primary and secondary platforms aims at creating a flexible I18n infrastructure in such a way that creating, editing, modifying, and managing translations in all the CircuitVerse platforms can be done in an easier way.

For more information about I18n in Rails refer to the official documentation describing Rails I18n API, [Here](https://guides.rubyonrails.org/i18n.html).

## Overview

### Framework used

We use [rails-i18n](https://github.com/svenfuchs/rails-i18n) gem which is shipped with Ruby on Rails by default. It is an easy to use and extensible framework for translating Rails platform into multiple languages.

Framework API provides basic two functions along with rich set of attribute readers and writers for general usecase of I18n in Rails - 

* ```t()``` for translation of strings
* ```l()``` for localization of Date and Time objects

### Translation Directory and file format used

All the translations are Placed in ```config/locale``` folder using YAML as a translation file format.

YAML are highly readable data serialization files providing data storage in the form of key-value pairs . They are also widely used as configuration files including storage of translation files in the Rails community.

### Structure of YAML file, locale specific YAML files and Nesting

We name the YAML file belonging to the particular language by the locale name of the language (en.yml, hi.yml). Locale names are standard acronyms defined for each language according to the [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) standards. 

For English language locale is ```en```. Contributor can visit curated list of locale along with their language names, [Here](https://gist.github.com/pavanjoshi914/fbd6ce04fe46dddfb6a4248f32391c95)

Rails I18n support nesting of keys - 

* Every file must start with locale as top level key/namespace
* All the keys present inside the file shall be nested inside top level locale key using ```one tab space```.

   ```
     en:
       key1: "string1"
       key2: "string2"
       .
       .
       .
   ```

   <strong>Top level namespace should be declared carefully as using top level key right YAML file is served by Rails I18n.</strong>

* Rails I18n support further nesting of keys as follows -

  en.yml

  ```
  en:
    key1: "string1"
    key2: "string2"
    key3:
        key4: "string4"
        key5: "string5"
  ```
  key1 and key2 are present at toplevel namespace and key4, key5 are nested inside key3, all keys are nested in ```en:``` which is required.


### How to perform translation

Translations YAML files are stored in form of key-value pairs, keys are passed into the translation function and it will match the key passed, to the keys present in locale specific yml files and will return the string.

Example - 

In View
```
t('hello_world')

```
In config/locale/en.yml

```
en:
  hello_world: "hello, World!"
```

In config/locale/hi.yml
```
hi:
  hello_world: "नमस्ते दुनिया!"
```
According to the current language set by the user, Rails I18n will match the key present in the locale specific YAML file and will return the string.


## Rails I18n setup

