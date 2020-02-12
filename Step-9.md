### [[Previous Step|Step 8]]

## Main Source File

#### Global Variable

The JSLink will be registered when the script has loaded. A global variable will be created to help install/uninstall the SharePoint solution assets for this solution.

### [index.ts](https://raw.githubusercontent.com/gunjandatta/sp-jsLinkMenu/master/src/index.ts)

```ts
import { Configuration } from "./cfg";
import { JSLink } from "./jslink";
import "./styles.css";

// Create the JSLink
JSLink();

// Set the global variable
window["JSLinkMenu"] = { Configuration }
```

### [[Next Step|Step 10]]