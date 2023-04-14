# Adding/Editing Text Blocks

The majority of the content on Immigration4Iran is contained in text blocks, which are easily editable.

1. To add or edit a text block, the first step is to open `+page.svelte` and the respective `Text.js` file on the page you want to edit. For example, to edit the Social Services page, you must open `src\routes\social\+page.svelte` and `src\routes\social\socialText.js`.

2. Next you can [create a text block](#creating-a-new-text-block) or [edit an existing text block](#editing-an-existing-text-block).

## Creating a new text block

3. **Create a copy of the TextBlock template in `+page.svelte`**

    A template can also be found here:

    ```html
    <TextBlock>
	<p slot="title"> {component.[component name].getText()} </p>
	<p slot="body"> {component.[component name].getText()} </p>
	</TextBlock>
    ```
    
    See [TextBlock](#textblock-text-block) for availble sections to add, and [HTML Tags](#use-of-html-tags) to include links, lists, etc.
    
    Wherever you create the copy is where it will appear on the page.

4. **Add text for the title, body, etc. in `Text.js`**

    All text on Immigration4Iran is saved in JavaScript components, in order for ease of translation. 

    Create a copy of the template for text, and create a new variable names for each component (e.g. `NGO_title`).

    ```javascript
    export let title = new Dictionary();
    title.setText(english, "Title");
    export let body = new Dictionary();
    body.setText(english, "Body");
    ```

    Then add your text to respective sections. Note: you need a seperate component for each HTML tag used. Meaning if you want to add a link in the body of the text block, you must have a `body1` and `body2` component, as well as a `link` component.
    
    For adding translations, see [Adding Translations](#adding-translations).

5. **Link to text in respective tags**

    Finally, to add the text to your text block, add a reference to each JavaScript component.

    ```javascript
    component.[component name].getText()
    ```

    See [Links](#mylink-links) for more information about how to create a link.

## Editing an existing text block

3. To edit an existing text block, all you need to do is edit the respective JavaScript component in `Text.js`. For example to edit the body of Handbook Germany on the Social Services page, edit `handbook_body`.
    
    For adding translations, see [Adding Translations](#adding-translations).

# Formatting Text Blocks

The styling of text blocks can be found in `src\routes\textBlock.svelte`. Generally, to change the content of a text block, this file does not need to be edited.

# Adding Translations

The JavaScript components used for text blocks can be easily translated to other languages by editing the dictionary components. To add a translation, simply use the following code in `Text.js`:

```javascript
body.setText(german, "German translation of text");
```

Currently, there is support for English, German, and Persian (with text defaulting to English if no translations are available). For adding a new language to the website, see [[Translations]].

# Use of HTML Tags

## `<TextBlock>` Text Block

## `<div>` Division

## `<MyLink>` Links

## `<p>` Paragraph

## `<ul>` Unordered List