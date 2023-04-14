# Adding/Editing Variables

*NOTE: All content in square brackets are to be substituted for actual values*

Variables are used to change aspects of the theme such as color, font, etc. Please follow the instructions for adding and editing variables in `src\theme.js`.

1. To add variables, use this format in `src\theme.js`:
	
    ```javascript
    export let [variable name] = [value];
    ```

2. To use the new variables, import in `src\routes\pageWrapper.svelte`, using this format:
	
    ```javascript
	import { [variable name 1], [variable name 2], ... , color1 } from "../theme.js";
    ```

3. In `src\routes\pageWrapper.svelte`, add each variable to the `<main>` tag under the style option with using this format:
	
	```html
   <main style="
	--[variable name 1]: {[value1]};
	--[variable name 2]: {[value2]};
	...">
	```


# For Fonts Only:

1. To add a font, you need first a font URL. Font URLs can be found on [Google Fonts]("fonts.google.com") and adding a style, as shown below. Please make sure to check the licence for a font before using it.

<p align="center">
<img src="select-family.png"
     alt="Select Style" />
</p>

2. Next, you can select "@import" and copy the shown code:

<p align="center">
<img src="url.png"
     alt="URL" />
</p>

3. Finally, in `src\routes\pageWrapper.svelte`, add font URL to the `<style>` tag (within `<svelte:head>`), using this format:

	```css
	@import url('[font URL]')
	```
	
	An example for Open Sans is shown below:

	```css
	@import url('https://fonts.googleapis.com/css2?family=Open+Sans&display=swap');
	```