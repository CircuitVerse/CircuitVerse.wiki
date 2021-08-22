## Abstract
 
The [simulator](https://circuitverse.org/simulator) is the core product of CircuitVerse and requires fair attention in the perspective of internationalization.

The general UI interface of the Simulator is written in Rails ERB template files (Views) and can be localised simply using [Rails I18n](https://github.com/CircuitVerse/CircuitVerse/wiki/Translating-CircuitVerse-Into-Different-Languages).

The Simulator's core functionality is written in JavaScript (ES6 modules), located at ```simulator/src``` and are bundled and served using [Webpacker](https://webpack.js.org/) on the frontend.

We cannot use Rails I18n in the Webpacker served JavaScript modules. We provide translations in such modules using JavaScript Internationalization library [banana-i18n](https://github.com/wikimedia/banana-i18n).


## Translation Directory 

Translations for the Simulator are stored in JSON file format and can be located at the location ```simulator/i18n/locale.json```

The name of the translation files start with the locale value eg. en.json, hi.json etc and shall be named carefully. For the curated list of the locale names kindly visit [Locale Name List](https://gist.github.com/pavanjoshi914/fbd6ce04fe46dddfb6a4248f32391c95).

Add translations for existing supported languages or create a new JSON file in the format of ```locale.json``` to add support for new languages.

## Adding translations

The simulator is already localized for the English language. Translation file ```simulator/i18n/en.json``` can be used as a boiler plate to add support for the new languages.

Copy the existing content present in ```en.json``` do relevant edits in metadata and replace existing translations with the translations for the new language.

## Localization Rules for the Simulator

* 




 