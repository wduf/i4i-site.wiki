## How it works

All of the text for the website is contained in JavaScript files. This is where the dictionary objects are created that hold all the translations of a given text component. Dictionary objects must be made per each block of text on a page. For example, if trying to add a new NGO that fits into the TextBlock component, a dictionary must be added for each field of the TextBlock. A dictionary is only needed for sections of text that will have multiple languages available.

An example of using translations can be found on [Page Content](wiki/Page-Content#adding-translations).


## Default language

There is a default language variable for each dictionary instance. It can either be set manually, or it will automatically be set to the first language a dictionary with a translation. This means if someone is trying to display the page in Persian, but the TextBlock does not currently have a Persian translation, the text will display in the default language (currently English). 

## Adding a translation

To add a language for translation, the `enum` in the Dictionary class must be updated with the new language. Here is the current defined `enum`:

```js
const Languages = {
    English: "English",
    German: "Deutsch",
    Persian: "فارسی",
};
```

If we wanted to add a translation, say for Arabic, you just need to add a line such as 

```js
Arabic: "العربية",
```

Which when added to the `enum` looks like:

```js
const Languages = {
    English: "English",
    German: "Deutsch",
    Persian: "فارسی",
    Arabic: "العربية",
};
```

This will automatically add the new language to the display, including the language switching button in the header, and the language switching functionality for any page containing translations. Finally translations need to be added for the text within TextBlocks. A guide to do this can be found [here](wiki/Page-Content#adding-translations).

## Recommendation

Translating each is quite labor intensive, and not ideal.

A Google Sheet or Excel file can potentially automate the process, and currently the translators are using Google sheets to translate the website's content. 