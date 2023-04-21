# Updating the Live Version of the Website

This website is currently being hosted on Github Pages. To update the live version of the site, you must upload the new build to the `gh-pages` branch.

## How to Create a Local Build of your Website

*NOTE: This assumes you already have Git, node.js, and npm installed.*

1. Open up the root folder of your Svelte project.

*NOTE: You should be in the main Git branch.*

![image](https://user-images.githubusercontent.com/99445180/233639905-b2064aea-3716-4ca8-a122-0f7fe8510ed6.png)

2. Right click and open this folder in terminal.

![image](https://user-images.githubusercontent.com/99445180/233640064-f809bbb7-070e-48d0-a2cd-457dd61acd74.png)

3. Run `npm run build`.

![image](https://user-images.githubusercontent.com/99445180/233640392-6cc45b14-4323-4ca0-a06a-d7081cc4448e.png)

You will know if it worked if you see this with no errors:

![image](https://user-images.githubusercontent.com/99445180/233640519-7d4457c4-9e99-4f4c-9064-d80324a9c5ee.png)

You should now have a folder in the root folder called `build`.

![image](https://user-images.githubusercontent.com/99445180/233640874-f2b713d4-22ea-429c-b272-853ea7982f4b.png)

4. Copy everything inside of the `build` folder. It should contain a `_app` folder, one or more `.png` files, and one or more `.html` files.

![image](https://user-images.githubusercontent.com/99445180/233641283-b6b56698-624c-4685-b33d-cb52f4213bc3.png)

5. Run `git checkout gh-pages` in terminal to switch to the gh-pages branch.

You should get this message.

![image](https://user-images.githubusercontent.com/99445180/233643923-5e195cda-01a8-400c-83c5-e2c4b14756f8.png)

6. In file explorer, go back to the root folder for your Svelte project.

You should see a new set of files with one being a `.nojekyll` file.

![image](https://user-images.githubusercontent.com/99445180/233644278-953ffa66-98e8-4b98-b0d6-30d280ebab7a.png)

7. Paste the files from the main build folder into the root folder.

8. In console, type `git add *`, then `git commit m- "[your message here briefly describing what you changed]"`, then `git push origin`.

You should see a message like this:

![image](https://user-images.githubusercontent.com/99445180/233738867-f6312a62-1ddb-4a83-928e-21ba68552b90.png)

If you get an error, try typing `git pull origin` in console and trying again.
