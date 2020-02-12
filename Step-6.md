### [[Previous Step|Step 5]]

## Commands

### Code Overview

* Menu Command References
  * The menu commands will be stored in separate files, so we can reference them from both the SP2013 and SPFx solutions.
  * We will export all command files, so it can be imported into a "Commands" component.
  * Each command will be a function that has the "selected items" as an array.
* Command 1
     * Gets the selected list items from the view
     * Displays an alert with the number of selected items
* Command 2
     * Gets the selected list items from the view
     * Renders each selected list item "Title" property in a modal dialog

### [index.ts](https://raw.githubusercontent.com/gunjandatta/sp-jsLinkMenu/master/src/commands/index.ts)

```ts
export * from "./command1";
export * from "./command2";
```

### [command1.ts](https://raw.githubusercontent.com/gunjandatta/sp-jsLinkMenu/master/src/commands/command1.ts)

```ts
/**
 * The click event for 'Command 1'
 * @param items - The selected list items.
 */
export const Command1 = (items: Array<any>) => {
    // Alert how many items are selected
    alert("Number of items selected: " + items.length);
}
```

### [command2.ts](https://raw.githubusercontent.com/gunjandatta/sp-jsLinkMenu/master/src/commands/command2.ts)

```ts
import { Components } from "gd-sprest-bs";

/**
 * The click event for 'Command 2'
 * @param items - The selected list items.
 */
export const Command2 = (items: Array<any>) => {
    // Create html to display in a dialog
    let content = "";

    // Parse the items
    for (let i = 0; i < items.length; i++) {
        let item = items[i];

        // Add the item info
        content += "<p>" + item.Title + "</p>";
    }

    // Get the element to render the modal to
    let elModal = document.querySelector("#jslink-dlg");
    if (elModal == null) {
        // Create the element
        elModal = document.createElement("div");
        elModal.id = "jslink-dlg";
        document.body.appendChild(elModal);
    }

    // Create a dialog
    let dlg = Components.Modal({
        el: elModal,
        title: "Selected Items",
        body: content,
        onClose: (el) => {
            // Remove the element from the page
            document.body.removeChild(dlg.el);
        }
    });

    // Show the dialog
    dlg.show();
}
```

### [[Next Step|Step 7]]