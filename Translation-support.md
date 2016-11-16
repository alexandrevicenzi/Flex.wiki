Flex theme supports translations (i18n) of all messages used in the theme to different languages since version 2.0.

## Available translations

| Language | Code |
|----------|:----:|
| German :de: | de |
| Hungarian :hungary: | hu_HU |
| Italian :it:| it |
| French :fr: | fr |
| Portuguese (Brazil) :brazil: | pt_BR |
| Russian :ru: | ru |

English :us: is the default language.

## How to enable translations

> If you will use in English only, you can skip this.

At first clone the [pelican-plugins](https://github.com/getpelican/pelican-plugins/) repository and enable i18n for your pelican site by adding the following code to your `pelicanconf.py`:

```python
# Enable i18n plugin, probably you already have some others here.
PLUGINS = ['i18n_subsites']
# Enable Jinja2 i18n extension used to parse translations.
JINJA_EXTENSIONS = ['jinja2.ext.i18n']
```

With this done you can use the theme with texts in the English language as usual.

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

Now your site is translated into your language.

## Using more than one language (using subsites)

You're able to deliver content in more than just one language. Basically, that means writing articles in more than just one language and add a `Lang:` meta-tag to the article or page. If you don't want to translate everything please see the following settings in the docs of i18n_subsites:

- `I18N_UNTRANSLATED_ARTICLES`
- `I18N_UNTRANSLATED_PAGES`

In addition, you have to override some settings for each language:

```python
I18N_SUBSITES = {
    'de': {
        'SITENAME': 'Titel der Seite in deutscher Sprache',
        }
    }
```

## New translation

Want to translate Flex to another language? Great! Go to [[How to translate]] to know more about.