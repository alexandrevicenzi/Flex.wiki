Flex uses [Pygments](http://pygments.org/) for code highlight and has a lot of styles ready for use.

You just need to pick up one from [here](https://github.com/alexandrevicenzi/Flex/tree/master/static/pygments) and set it in your `pelicanconf.py`.

Example:

```python
PYGMENTS_STYLE = "monokai"
```

> Remember to remove .min.css from the file name.

You can see how most of the styles look like at [Pygments Demo](https://pygments.org/demo/).

## How to add new Styles?

Except for `github` all other styles are built-in from Pygments. If you want to add a new one, you need to find a Python package that is what you want or you can [create your own](http://pygments.org/docs/styles/#creating-own-styles).

After this, you can run [this tool](https://github.com/alexandrevicenzi/Flex/tree/master/pygments) inside Flex to generate all Pygments CSS files and run `gulp` to minify.