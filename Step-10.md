### [[Previous Step|Step 9]]

## Demo

### Configuration

#### Reference TypeScript

Run ```npm link typescript``` to link this solution to the version of typescript installed w/ NodeJS. You only need to run this once.

#### Build the solution

Run ```npm run build``` to create the ```dist/jslink-menu.js``` bundled JavaScript file.

#### Upload SharePoint Assets

Access your SharePoint site and upload the ```dist/jslink-menu.js``` file to the ```Site Assets``` library root folder.

#### Install the Solution

Ensure you are view a "Classic Page". There is a link in the bottom left which will allow you to view the page in classic mode. Press (F-12 or Ctrl+Shift+I) to access the developer tools. Type in the following to load the library, to make the ```JSLinkMenu``` global variable available.

```js
var s = document.createElement("script"); s.src = "/sites/demo/siteassets/jslink-menu.js"; document.head.appendChild(s);
```

#### Create the Demo JSLink List

```js
JSLinkMenu.Configuration.install()
```

![Install Solution](https://github.com/gunjandatta/sp-jsLinkMenu/blob/master/images/demo-install.png)

### Test

Make sure you are viewing the "Classic Page". There is a link in the bottom left to revert to it. In a real-world solution, you will need to set the list settings to ensure the "Classic Experience" is selected.

#### Access the List

Access the "JSLink Demo" list and add some dummy data to it. Make sure you view the page in "Classic" mode.

![Demo List](https://github.com/gunjandatta/sp-jsLinkMenu/blob/master/images/demo-list.png)

#### Additional Options Menu

Click on the "Addition Options" link to display the menu.

![Demo List](https://github.com/gunjandatta/sp-jsLinkMenu/blob/master/images/demo-menu.png)

#### Option 1

Select some list items and select "Option 1" from the menu.

![Demo List](https://github.com/gunjandatta/sp-jsLinkMenu/blob/master/images/demo-option-1.png)

#### Option 2

Select some list items and select "Option 2" from the menu.

![Demo List](https://github.com/gunjandatta/sp-jsLinkMenu/blob/master/images/demo-option-2.png)

#### Uninstall Solution

To uninstall the solution, access the document set homepage and run the uninstall command from the browser console.

```js
JSLinkMenu.Configuration.uninstall()
```

![Uninstall Solution](https://github.com/gunjandatta/sp-jsLinkMenu/blob/master/images/demo-uninstall.png)

### [Upgrade to SPFx](https://github.com/gunjandatta/spfx-listMenu/wiki)

The [SPFx list customizer](https://docs.microsoft.com/en-us/sharepoint/dev/spfx/extensions/get-started/building-simple-cmdset-with-dialog-api) is the JSLink equivalent for customizing list views and fields. The next step in this code example is to create an SPFx solution to target modern pages.