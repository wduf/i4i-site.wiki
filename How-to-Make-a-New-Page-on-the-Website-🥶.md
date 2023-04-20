# Adding a new Web Page

*NOTE: All content in square brackets are to be substituted for actual values*

1. First create a new folder with the name of the page.

2. Set up the new page header and page wrapper. This will allow the header to be displayed on the new page.

```html
<main>
    <PageWrapper>
        <Header/>
        -- New Div or feature for this web page
        
    </PageWrapper>
</main>
```

3. Add css styling below the <main> tag

```css
<style>
	*
	{
		margin: 0;
		padding: 0;
		box-sizing: border-box;
	}

	-- More css styling format
</style>
```

4. Add required imports below the <style> tag

```javascript
<script>
	import { base } from "$app/paths";
        import Header from "./header.svelte";
	import TextBlock from "./textBlock.svelte";
	import * as component from "./mainPage.js";
	import {Dictionary} from "./dictionary.js";
	import PageWrapper from "./pageWrapper.svelte";
	import Icon from "@iconify/svelte";
</script>
```