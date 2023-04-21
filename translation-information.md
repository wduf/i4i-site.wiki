How it works

All of the text for the website is contained in javascript files, associated by which page the text belongs to and having text in the name of the file. This is where the dictionary objects are created that hold all the translations of a given text component. Dictionary objects must be made per each block of text on a page. For example, if trying to add a new NGO that fits into the TextBlock component, a dictionary must be added for each field of the TextBlock. In this case that is the title and body section of the component. A dictionary is only needed for sections of text that will have multiple languages available. This means that things like links to other websites or names of NGOs, which do not need to be translated, also do not need dictionaries. 

An example of adding an NGO: 

```js
export let jog_title = new Dictionary();
jog_title.setText(english, "Youth without Borders");
jog_title.setText(german, "Jungendliche ohne Grenzen");
export let jog_body = new Dictionary();
jog_body.setText(english, "Youth without Borders is an organization for German refugees with a focus on protecting the rights of young refugees \
                                who may face any form of discrimination. The organization has regular meetings, hosts local events, and works with \
                                other similar NGOs.");
jog_body.setText(german, "German description of NGO");
export let jog_lang = new Dictionary();
jog_lang.setText(english, german);
export let jog_contact = new Dictionary();
jog_contact.setText(english, "info@b-umf.de");
```
This code creates a new dictionary for every part of the TextBlock that will have text. Something to note is that this example and most of the usage actually overuses the Dictionary class. As mentioned before, text that will not need translation does not need a dictionary. However, it makes sense to have all text in the text file, regardless of translation needs, and having all text as Dictionaries makes the usage consistent. 


The Dictionary Class

The custom class, Dictionary, is used to store the different translations of a given component. It stores the translations in a Map object, which maps the enum language value to its associated translation. It keeps track of which language is currently being displayed via a static variable. This ensures that the current language is held constant across all instances of the Dictionaries. The current language is held in local storage, to maintain state between refreshes. If the language is switched, the local storage variable is updated and the page is refreshed to display the update. 

There is a default language variable for each dictionary instance. It can either be set manually, or it will automatically set to the first language a dictionary received a translation for. This means if someone is trying to display the page in Persian, but the website is only half translated to Persian, the website will display all the components that have Persian translations in Persian, and any that do not in English which is the current default language. 

Adding a translation

To add a language for translation, the enum in the Dictionary class must be updated with the new language. Here is the current defined enum:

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
Which when added to the enum looks like:
```js
const Languages = {
    English: "English",
    German: "Deutsch",
    Persian: "فارسی",
    Arabic: "العربية",
};
```
This will automatically add the new language to the display, including the language switching button in the header, and the language switching functionality for any page containing translations. All that is needed after this is for the text files to be updated with translations for the new language. To do this, for every component in the text files, a new command must be issued to add the translation for the new language. In the example from above, if we were to add a new title for the jog NGO with an Arabic translation, we would need to add the line:
```js
jog_title.setText(arabic, "شباب بلا حدود");
```
This would need to be done for each component in the whole website that contains text. This is quite labor intensive, and not ideal.

 Something that can be done to make this easier is to automate the Dictionary creation by using a Google sheet or excel file to store the text. A Google sheet is currently used to send to translators, so that they do not need to look at the code for doing the translations. This google sheet can be used to automate the dictionary creation process and have live updates based on new translations. This has not yet been implemented but will make the code space much cleaner. Will require a decent amount of refactoring. 
