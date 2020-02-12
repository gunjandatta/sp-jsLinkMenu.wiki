### [[Previous Step|Step 7]]

## Custom CSS Styling

* JSLink Menu
     * Display a pointer when hovering over the link
     * Required css to display the dropdown menu

### [styles.css](https://raw.githubusercontent.com/gunjandatta/sp-docset/master/src/styles.css)

```css
#jslink-menu {
    cursor: pointer;
}

.bs .jslink-menu-ddl.dropdown-menu {
    border: none;
    display: block;
    position: relative;
}
```

### [[Next Step|Step 9]]