Using custom CSS, it is very easy to change the default theme's colors.

Add the following CSS to your custom CSS file (if it's not already set up, see an example configuration [here](Configuration-example)) and change colors to yours:

```css
:root {
    // "--accent-color-*" variables are primary (accent) colors used for links and buttons
    // "--accent-color-secondary-*" variables are secondary colors used when hovering links and buttons
    // "--*-text" variables are text color to be used for elements which background is set to the corresponding "--accent-color-*" color

    // Light mode colors
    --accent-color-light: #56a408;
    --accent-color-secondary-light: #63c206;
    --light-text: #FFFFFF;

    // Dark mode colors
    --accent-color-dark: #6ea833;
    --accent-color-secondary-dark: #80c23e;
    --dark-text: #111111;

    // Do not modify anything after this line
    // --------------------------------------------

    // Set global variables to the "light" ones if user prefers light mode (or have no prefs)
    @media (prefers-color-scheme: light), (prefers-color-scheme: no-preference) {
        --accent-color: var(--accent-color-light);
        --accent-color-secondary: var(--accent-color-secondary-light);
        --text: var(--light-text);
    }

    // Set global variables to the "dark" ones if user prefers dark mode
    @media (prefers-color-scheme: dark) {
        --accent-color: var(--accent-color-dark);
        --accent-color-secondary: var(--accent-color-secondary-dark);
        --text: var(--dark-text);
    }

    // Set global variables to the "light" ones if user explicitly sets mode to light
    body.light-theme {
        --accent-color: var(--accent-color-light);
        --accent-color-secondary: var(--accent-color-secondary-light);
        --text: var(--light-text);
    }

    // Set global variables to the "dark" ones if user explicitly sets mode to dark
    body.dark-theme {
        --accent-color: var(--accent-color-dark);
        --accent-color-secondary: var(--accent-color-secondary-dark);
        --text: var(--dark-text);
    }

    // Set system's accent color
    accent-color: var(--accent-color);
}

// Links
a {
    color: var(--accent-color);
}

// Links, hovered
a:hover {
    color: var(--accent-color-secondary);
}

// Tag cloud links (buttons)
.tag-cloud a {
    background-color: var(--accent-color);
    color: var(--text);
}

// Tag cloud links, hovered
.tag-cloud a:hover {
    background-color: var(--accent-color-secondary);
}

// Buttons
a.btn,
section#isso-thread section.auth-section p.post-action input {
    background-color: var(--accent-color);
    color: var(--text);
}

// Buttons, hovered
a.btn:hover {
    background-color: var(--accent-color-secondary);
}
```