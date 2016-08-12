> **Note:** This is a draft version for translation support in Flex theme (coming with 2.0 release, see pull request [#46](https://github.com/alexandrevicenzi/Flex/pull/46)

Flex theme supports translations (i18n) of all messages used in the theme to different languages.

## Available translations

- German (de)
- Portuguese (pt_BR)

## Hot to enable translations

At first clone the [pelican-plugins](https://github.com/getpelican/pelican-plugins/) repository and enable i18n for your pelican site by adding the following code to your `pelicanconf.py`:

```python
# Enable i18n plugin, probably you already have some others here.
PLUGINS = ['i18n_subsites']
# Enable Jinja2 i18n extension used to parse translations.
JINJA_EXTENSIONS = ['jinja2.ext.i18n']
```

With this done you can use the theme with texts in English language as usual.

### Changing to another language

The step above only enable i18n, but it won't translate anything from English.

 If you want to translate to another language you need to change `DEFAULT_LANG` and `I18N_TEMPLATES_LANG` in your  `pelicanconf.py`. You should change `LOCALE` and `OG_LOCALE` to match your new configuration too.

For example:

```python
# Default theme language.
I18N_TEMPLATES_LANG = 'en'
# Your language.
DEFAULT_LANG = 'de'
OG_LOCALE = 'de_DE'
LOCALE = 'de_DE'
```

Now your site is translated to your language.

## New translation

Want to translate Flex to another language? Great! Go to [[How to translate]] to know more about.