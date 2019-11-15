### [[Previous Step|Step 7]]

## Demo

### Configuration

#### Reference TypeScript

Run ```npm link typescript``` to link this solution to the version of typescript installed w/ NodeJS. You only need to run this once.

#### Build the solution

Run ```npm run build``` to create the ```dist/sp-jslinkMenu.js``` bundled JavaScript file.

#### Upload SharePoint Assets

Access your SharePoint site and upload the ```dist/sp-jslinkMenu.js``` file to the ```Site Assets``` library root folder.

#### Install the Solution

Ensure you are view a "Classic Page". There is a link in the bottom left which will allow you to view the page in classic mode. Press (F-12 or Ctrl+Shift+I) to access the developer tools. Type in the following to load the library, to make the ```JSLinkMenu``` global variable available.

```js
var s = document.createElement("script"); s.src = "/sites/demo/siteassets/sp-jslinkMenu.js"; document.head.appendChild(s);
```

#### Create the Document Set

```js
JSLinkMenu.Configuration.install()
```

![Install Solution](https://github.com/gunjandatta/sp-jsLinkMenu/blob/master/images/demo-install.png)

### Test

Make sure you are viewing the "Classic Page". There is a link in the bottom left to revert to it. In a real-world solution, you will need to set the list settings to ensure the "Classic Experience" is selected.

#### Access the List


#### Uninstall Solution

To uninstall the solution, access the document set homepage and run the uninstall command from the browser console.

```js
JSLinkMenu.Configuration.uninstall()
```

![Uninstall Solution](https://github.com/gunjandatta/sp-jsLinkMenu/blob/master/images/demo-uninstall.png)