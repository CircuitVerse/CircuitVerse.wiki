## Abstract

Managing keys in an efficient way is an important aspect of internationalization in terms of naming of keys, avoiding duplication of keys and organization of keys.
 
Rules for localization offer a set of basic rules which can be used during project implementation and by future contributors. Rules for localization will help us to introduce new keys and modify existing one easily.

## Style for key naming
 
Keys can be named using ```snake_case``` or  ```camelCase``` . For long key names ```snake_case``` is obviously more readable and shall be used for naming of keys.
 
## Explicit naming of keys

Rails provides many lookup techniques including lazy lookup which may not help in understanding the purpose of the key completely.
 
Explicit key names help in understanding the purpose and where it belongs easily. Consequently keys shall be named as ```key_prefix/namespace + key_name``` 
 
```Key prefix``` shall be named according to the context of the ```current resource``` or ```file name``` in which key will be used. Key prefix for the particular key name can be more than one depending on the level of nesting done for the key name.
 
```Key name``` shall be named according to the purpose of the key and considering context as well.

Example - 

```
 Meaningful

t("teachers.main_heading") 

 Not Meaningful

t(".main_heading") 

```

## Treating keys as methods
 
In order to avoid collisions and duplication of keys, keys shall be treated as methods in a particular namespace or in the whole translation file.
 
Care shall be taken while introducing a new key in particular namespace of translation. Same key names can be valid but in different namespaces.

Example - 
Not valid
```
en:
  main_heading: "string1"
  main_heading: "string2" 
```
Valid
```
en:
  namespace1:
            main_heading: "string1"
  namespace2:
            main_heading: "string2"
```

## Translation Directory

* we support nested directory structure, and advice to follow exact codebase structure. (eg. for ```app/views/``` create ```config/locales/views``` to store yml files)

* Second level nesting should be done following codebase structure. (eg. for ```app/views/logix``` create ```config/locale/views/logix```)

* Considering performance factor, further nesting should be avoided as much as possible and a single YAML file for one module, holding translation for one language is advisable. (eg. ```config/locale/views/logix/en.yml``` )

Similarly, this can be followed for the models, forms and other relevant modules.


## Module Specific I18n Rules

There can be many other sections but some of the major Rails sections to be localized are as follows -

* Views
* Models
* Forms
* Controllers
* I18n in gems

### I18n for general strings and strings repeating throughout the app

General and very specific strings such as ```delete``` ```edit``` ```update``` ```launch``` shall be placed by creating YAML file directly at ```config/locale/en.yml``` (for English language)

Similar rule shall also be followed for the strings repeating throughout the app.

## I18n in Views

* case1: 

If there is a single file in the module we don't include the erb name for the file. here we use ```view_folder_name: i.e about:``` as a top level namespace
  ```
  For views/about/index.html.erb
  For single template based modules we use only the folder name as a namespace.

Right

  en:
    about:
      all_keys present for about page
      
      
Wrong

   about:
    index:
      all_keys present for about page

  ```
 * Case 2: 

If a file with multiple ERB templates present (having a lot of static strings). here we use View_folder_name + ERB template name as a top level namespace
 ``` For views/logix/teachers.html.erb  and views/logix/contribute.html.erb
 
 en:
  logix:
    teachers:
      all keys present for teachers page
      
    contribute:
       all keys present for contribute page
 ```
 * Case3:

 Module with multiple erb files and most of the templates are route based like update, edit,delete (such modules usually possess less number of strings)
Best example of such case is ```Announcement module```

```
For views/announcements/_announcement.html.erb
we don't introduce a separate namespace for partial. keys present in them shall be named under announcements: namespace

Right

en:
  announcements:
    keys for partials

Wrong
en:
  announcement_partial:
    keys for partial
```

## Some other situations to deal with

* Keys which are being used throughout the app should be present in ```general``` namespace
```
create directory structure as config/locales/general
en:
  general:
    edit: "EDIT"
    delete: "DELETE"
```
* Rails provides helpers for more automated translations for forms 

```
for views/announcements/_form.html.erb

create directory structure config/locales/forms/announcements/en.yml

en:
  helpers:
    label:
      all labels translations
    submit:
      translations for submit button

```
we don't have to use any t() function in forms rails will automatically look up for translations when translations will be put in proper namespaces.



## Rules for Naming of keys
1. headings shall end with ```_heading``` suffix
2. main paragraphs shall be named as ```main_description``` and submain para with ```submain_description
3. eg of I18n in cards
```
teacher_card:
        heading: "I am a Teacher"
        item1_text: "Introduce the platform to your students"
        item2_text: "Promote the platform within your circles"
        item3_text: "Create exciting educational content using CircuitVerse"
```

4. If string posses instance variables in it they shall be translated via string interpolation
```
t("hii_there",name: @name.name)

en:
  hii_there: "hi there %{name}"
```
5. strings containing anchor tags or any html based things can be localized via adding ```_html``` suffix to key name
Rails will automatically escape html and html based part will be interpreted as html and not static string
```
t("hii_there_html")

en:
  hii_there_html: "some string with html"
```
