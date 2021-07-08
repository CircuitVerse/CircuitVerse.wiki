# Internationalization

## Introduction

CircuitVerse as an online learning platform aims at providing facilities and services for rich learning experience to our users in English as well as in their own native language. 

Internationalization, also abbreviated as I18n, is a process of abstracting the strings out of application in form of keyed dictionaries (using ```.yml``` file format) and having their translations in the desired language so that the platform can be represented in multiple languages.

Internationalization and localization of CircuitVerse primary and secondary platforms aims at creating a flexible I18n infrastructure in such a way that creating, editing, modifying, and managing translations in all the CircuitVerse platforms can be done in an easier way.

For more information about I18n in Rails you can refer to the official documentation, [Here](https://guides.rubyonrails.org/i18n.html).
## Overview

### Framework used

We use [rails-i18n](https://github.com/svenfuchs/rails-i18n) gem which is shipped with Ruby on Rails by default. It is an easy to use and extensible framework for translating Rails platform into multiple languages.

Framework API provides basic two functions along with rich set of attribute readers and writers for general setup of I18n in Rails - 

* ```t()``` for translation of strings
* ```l()``` for localization of Date and Time objects


### Translation Directory and file format used

All the translations are Placed in ```config/locale``` folder using YAML as a translation file format.

YAML are highly readable data serialization files providing data storage in the form of key-value pairs .They are also widely used as configuration files including storage of translation files in the Rails community.

### Structure of YAML file, locale specific YAML files and Nesting

We name the yml file belonging to the particular language by the locale name of the language. Locale names are standard acronyms defined for each language according to the [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) standards. For English language locale is ```en```

Content of the yml file should start with the locale name as the top level namespace. this is convention helps the translation function to look into the right yml file for the current language of the user. 

top level namespace should be declared carefully as using this only corresponding yml file is served by Rails I18n.

Rails i18n supports nesting of keys and we nest one key into the other using one tab space. All the keys of the file should be nested inside the locale name key.further, we can nest one key inside another key also.

For Example - A YAML file for locale ```en``` looks like

en.yml

```
en:
  key1: "string1"
  key2: "string2"
  key3:
      key4: "string4"
      key5: "string5"
```

Here key1 and key2 are present directly at toplevel and key4, key5 are nested inside key3
### How to perform translation

Translations in yml files are stored in form of key-value pairs, generally keys are passed into the translation function and function will match the key passed to the keys present in locale specific yml files and will return the string.

For example, if we have to translate the string  ```hello, World!``` present in any of the views for English and Hindi language.

In View
```
# Use translation function in place of strings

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
According to the current language set by the user, Rails i18n will match the key present in the locale specific yml file and will return the string.


## Rails I18n setup

