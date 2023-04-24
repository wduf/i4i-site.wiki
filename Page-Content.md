# Adding/Editing Text Blocks

*NOTE: All content in square brackets are to be substituted for actual values*

The majority of the content on Immigration4Iran is contained in Text Blocks, which are easily editable.

1. To add or edit a Text Block, the first step is to open `+page.svelte` and the respective `Text.js` file on the page you want to edit. For example, to edit the Social Services page, you must open `src\routes\social\+page.svelte` and `src\routes\social\socialText.js`.

2. Next you can [create a Text Block](#creating-a-new-text-block) or [edit an existing Text Block](#editing-an-existing-text-block).

## Creating a new Text Block

3. **Create a copy of the TextBlock template in `+page.svelte`**

    A template can also be found here:

    ```html
    <TextBlock>
	<p slot="title"> {component.[component name].getText()} </p>
	<p slot="body"> {component.[component name].getText()} </p>
	</TextBlock>
    ```
    
    See [TextBlock](#textblock-text-block) for available sections to add, and [HTML Tags](#use-of-html-tags) to include links, lists, etc.
    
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

    Then add your text to respective sections. Note: you need a seperate component for each HTML tag used. Meaning if you want to add a link in the body of the Text Block, you must have a `body1` and `body2` component, as well as a `link` component.
    
    For adding translations, see [Adding Translations](#adding-translations).

5. **Link to text in respective tags**

    Finally, to add the text to your Text Block, add a reference to each JavaScript component.

    ```javascript
    component.[component name].getText()
    ```

    See [Links](#mylink-links) for more information about how to create a link.

## Editing an existing Text Block

3. To edit an existing Text Block, all you need to do is edit the respective JavaScript component in `Text.js`. For example to edit the body of Handbook Germany on the Social Services page, edit `handbook_body`.
    
    For adding translations, see [Adding Translations](#adding-translations).

## Adding an NGO

When adding an NGO to the NGO page, you must also create an NGO object. Adding the text and translations is the same as above, but what differs is its addition to the `+page.svelte` file. 

To add a new NGO you can add this template in `ngoArray`:

```js
new Ngo(
    [NGO website link], 
    component.[NGO name]_title.getText(),
    component.[NGO name]_langs.getText(),
    component.[NGO name]_lang.getText(),
    component.[NGO name]_body.getText(), 
    component.[NGO name]_contact.getText(), 
    component.[NGO name]_contact.getText()
    )
```

An example can be found below:

```js
function loadNGOArray() {
        ngoArray = [
            new Ngo(
                "https://www.welcome-united.org", 
                component.wu_title.getText(),
                component.available_langs.getText(), 
                component.wu_lang.getText(), 
                component.wu_body.getText(), 
                component.wu_contact.getText(), 
                component.wu_contact.getText()
                ),
            ];
    }

```

Once an NGO is added to `ngoArray`, it will appear on the NGO page.

# Formatting Text Blocks

The styling of Text Blocks can be found in `src\routes\textBlock.svelte`. Generally, to change the content of a Text Block, this file does not need to be edited.

# Adding Translations

The JavaScript components used for Text Blocks can be easily translated to other languages by editing the dictionary components. To add a translation, simply use the following code in `Text.js` (example is shown for German):

```javascript
body.setText(german, "German translation of text");
```

Currently, there is support for English, German, and Persian (with text defaulting to English if no translations are available). For adding a new language to the website, see [[Translations]].

# Use of HTML Tags

## Text Block (`<TextBlock>`)

Text Blocks are used to display text on pages, with various slots for each section of a Text Block. These slots are used to automatically and consistently format Text Blocks. A list of slots can be seen below:

### Icon (`slot="icon"`)

Icons can be added with Iconify, and will appear next to the title. First insert the following HTML code in the Text Block:

```html
<Icon slot="icon" icon="[icon name]" /> 
```

Then, make sure you have imported Iconify in the `<script>` section of the page: 

```javascript
import Icon from '@iconify/svelte';
```

### Title (`slot="title"`)

All Text Blocks must contain a title. Note that a title can be a clickable link by using the `<MyLink>` tag.

Example Title:

```html
<p slot="title"> {component.[component name].getText()} </p>
```

### Languages (`slot="languages"`)

For links to websites, it may be helpful to list which languages the website supports. This is easily done with a `languages` slot.

Add the following to a Text Block:

```html
<p slot="languages"> {component.available_langs.getText()} {component.[lang component].getText()} </p>
```

And add the supported languages to `Text.js`. It might be helpful to save a language as a JavaScript variable (note English, German, and Persian are already set variables). An example for a website with English and French is shown below.

```javascript
let french = "Français";

export let lang = new Dictionary();
lang.setText(english, `${english}, ${french}`);
```

### Body (`slot="body"`)

All Text Blocks must contain a body. To include links, or multiple paragraph tags in the body, designate the `body` slot in a [`div`](#division-div) tag. Note that a body can be a clickable link by using the `<MyLink>` tag.

Example Body:

```html
<p slot="body"> {component.[component name].getText()} </p>
```

### Contact (`slot="contact"`)

The `contact` slot can be used to include a [Mail Link](#mail-links-maillink) to an email used by an organization or website. To use the `contact` slot, follow the example below:

```html
<p slot="contact"> {component.contact.getText()} {component.[component name].getText()} </p>
```

Note that a `contact` component must exist in `Text.js`:

```javascript
export let contact = new Dictionary();
contact.setText(english, "Contact:");
contact.setText(german, "Kontact:");
contact.setText(persian, "مخاطب:");
```

## Division (`<div>`)

Division tags are used to seperate sections on a webpage, and can contain multiple `<p>` or `<MyLink>` tags. When using a `<div>` tag for the body of a Text Block, set the slot to `body` and put the paragraph tags within `<div>`.

## Links (`<MyLink>`)

`<MyLink>` can be used to easily create links to other webpages. By default, links open in a new tab (to customize the link in any way, we recommend using `<a>` instead). Here is an example use of `<MyLink>`:

```html
<MyLink
	link= "https://www.example.com"
	text= {component.[component_name].getText()} />
```

`link` is the URL which the link will redirect to.

`text` is what will be displayed.

## Mail Links (`<MailLink>`)

`<MailLink>` is used predominately for contacts, and will generate a mailto link for an inputted email. To use simply pass the email as an argument for Mail Link:

```html
<MailLink 
    slot="contact" 
    ngoContact= {ngo.getContact()} 
    ngoDisplay= {ngo.getContactDisplay()} />
```

`ngoContact` is the full email address (note that for NGOs, we generated email templates in many of the mail links to help drafting emails. This can be done in all in the mailto URL).

`ngoDisplay` is what will be displayed.

## Other Tags

Other HTML tags (`<ul>`, `<button>`, etc.) can be used for formatting and other features. Information about these tags can be found online (such as [w3schools.com](https://www.w3schools.com/html/)).
