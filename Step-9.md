### [[Previous Step|Step 8]]

## Main Source File

#### Global Variable

The JSLink will be registered when the script has loaded. A global variable will be created to help install/uninstall the SharePoint solution assets for this solution.

The "Commands" will be imported and included in the global variable for the SPFx solution to reference.

### [index.ts](https://raw.githubusercontent.com/gunjandatta/sp-jsLinkMenu/master/src/index.ts)

```ts
import { Configuration } from "./cfg";
import * as Commands from "./commands";
import { JSLink } from "./jslink";
import "./styles.css";

// Create the JSLink
JSLink();

// Set the global variable
window["JSLinkMenu"] = { Configuration, Commands }
```

### [[Next Step|Step 10]]