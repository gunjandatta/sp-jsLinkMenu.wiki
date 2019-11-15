### [[Previous Step|Step 4]]

## JSLink File

### Code Overview

* Register JSLink
     * Custom Header
          * Renders the default header, but wraps it in a div element so we can retrieve it
          * The header is where we will append our custom link to
     * Custom Footer
          * Gets the header element and adds the custom link to it
          * Calls the Menu class to display a menu dropdown list when clicking on it

### [jslink.ts](https://raw.githubusercontent.com/gunjandatta/sp-jsLinkMenu/master/src/jslink.ts)

```ts
import { Helper } from "gd-sprest-bs";
import { Menu } from "./menu";

declare var RenderHeaderTemplate, RenderFooterTemplate;

/**
 * JSLink
 */
export const JSLink = () => {
    // Create the JSLink
    Helper.JSLink.register({
        Templates: {
            Header: ctx => {
                // Render the default header
                return "<div id='jslink-header'>" + RenderHeaderTemplate(ctx) + "</div>";
            },
            Footer: ctx => {
                // See if the menu doesn't exists
                if (!Menu.Exists()) {
                    // Create the menu link
                    let elMenu = Menu.CreateLink(document.querySelector("#jslink-header"));

                    // Create the menu
                    new Menu(elMenu, ctx);
                }

                // Render the default footer
                return RenderFooterTemplate(ctx);
            }
        }
    });
}
```

### [[Next Step|Step 6]]