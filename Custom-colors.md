Using custom CSS, it is very easy to change the default theme's colors.

Add the following CSS to your custom CSS file (if it's not already set up, see an example configuration [here](Configuration-example)) and change colors to yours:

```css
:root {
    --accent-color-light: #56a408;
    --accent-color-secondary-light: #63c206;
    --light-text: #FFFFFF;

    --accent-color-dark: #6ea833;
    --accent-color-secondary-dark: #80c23e;
    --dark-text: #111111;

    @media (prefers-color-scheme: light), (prefers-color-scheme: no-preference) {
        --accent-color: var(--accent-color-light);
        --accent-color-secondary: var(--accent-color-secondary-light);
        --text: var(--light-text);
    }

    @media (prefers-color-scheme: dark) {
        --accent-color: var(--accent-color-dark);
        --accent-color-secondary: var(--accent-color-secondary-dark);
        --text: var(--dark-text);
    }

    body.light-theme {
        --accent-color: var(--accent-color-light);
        --accent-color-secondary: var(--accent-color-secondary-light);
        --text: var(--light-text);
    }

    body.dark-theme {
        --accent-color: var(--accent-color-dark);
        --accent-color-secondary: var(--accent-color-secondary-dark);
        --text: var(--dark-text);
    }

    accent-color: var(--accent-color);
}

a {
    color: var(--accent-color);
}

a:hover {
    color: var(--accent-color-secondary);
}

.tag-cloud a {
    background-color: var(--accent-color);
    color: var(--text);
}

.tag-cloud a:hover {
    background-color: var(--accent-color-secondary);
}

a.btn,
section#isso-thread section.auth-section p.post-action input {
    background-color: var(--accent-color);
    color: var(--text);
}

a.btn:hover {
    background-color: var(--accent-color-secondary);
}
```