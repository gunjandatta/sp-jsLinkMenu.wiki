### [[Previous Step|Step 3]]

## Configuration

The SharePoint assets required for this solution.

### Code Overview

* JSLink Demo List
     * Sets the "JSLink" property of the default "All Items" view

#### "JSLink" Property

The JSLink property is available on a List, View and Field. The property must be a relative url to the file. The ~site, ~sitecollection, ~layouts, ~sitelayouts and ~sitecollectionlayouts can be used.

### [cfg.ts](https://raw.githubusercontent.com/gunjandatta/sp-jsLinkMenu/master/src/cfg.ts)

```ts
import { Helper, SPTypes } from "gd-sprest-bs";

/**
 * Configuration
 */
export const Configuration = Helper.SPConfig({
    ListCfg: [
        {
            ListInformation: {
                Title: "JSLink Demo",
                BaseTemplate: SPTypes.ListTemplateType.GenericList
            },
            ViewInformation: [
                {
                    ViewName: "All Items",
                    JSLink: "~sitecollection/siteassets/jslink-menu.js"
                }
            ]
        }
    ]
});
```

### [[Next Step|Step 5]]