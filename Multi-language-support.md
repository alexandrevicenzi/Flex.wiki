> **Note:** This is a draft version for translation support in Flex theme (coming with 2.0 release, see pull request [#46](https://github.com/alexandrevicenzi/Flex/pull/46)

Flex theme supports translation of all messages used in the theme to different languages via [i18n_subsites](https://github.com/getpelican/pelican-plugins/tree/master/i18n_subsites) plugin.

In order to use Flex you need to enable `i18n_subsites` or bypass translations.

## ByPass

Bypass means that anything will be translated. It's like version 1.x, only in English.

In order to bypass you need to change your `pelicanconf.py`. This can be done in two different ways.

### Using built-in Flex bypass

```python
import sys
 
 # THEME must be `/some/path/Flex/`
sys.path.append(THEME)

JINJA_EXTENSIONS = ['ext.i18n_bypass.i18n']

# Other Pelican conf...
```

### Using your own bypass

```python
import jinja2.ext

class ByPassTrans(jinja2.ext.InternationalizationExtension):

    def __init__(self, environment):
      super(ByPassTrans, self).__init__(environment)
      self._install_null()

JINJA_EXTENSIONS = [ByPassTrans]

# Other Pelican conf...
```

## Translation with `i18n_subsites`

> See the following for working with `i18n_subsites` in more depth:
> - [i18n_subsites README](https://github.com/getpelican/pelican-plugins/blob/master/i18n_subsites/README.rst)
> - [i18n_subsites documentation for localizing](https://github.com/getpelican/pelican-plugins/blob/master/i18n_subsites/localizing_using_jinja2.rst)
> - [i18n_subsites hints for language buttons](https://github.com/getpelican/pelican-plugins/blob/master/i18n_subsites/implementing_language_buttons.rst)

### Setting up everything

At first clone the [pelican-plugins](https://github.com/getpelican/pelican-plugins/) repo and enable the language support for your pelican site with adding this to your `pelicanconf.py` file:

```python
# Enable plugin, probably you already have some others here
PLUGINS = ['i18n_subsites']
# Enable JINJA2 Extensions to parse the "trans" tags within the theme
JINJA_EXTENSIONS = ['jinja2.ext.i18n']
```
With this done you can use the theme with texts in English language as usual.

### Using a different language with Flex theme

You can use the theme in your own language (without the subsites for different languages). For this to work you need the translation of the theme. Probably this is not done yet :) I'll walk you through a quick start, but recommend to read the full documentation of `i18n_subsites` plugin.

### Translating the theme texts

All translateable content of the theme is wrapped in `{% trans %}` blocks that have to be extracted with `pybabel` and then have to be translated by someone.

To extract the messages you need `pybabel` installed and the newest `messages.pot` file for the theme version you have in theme's root directory. If there is none you have to create it with `pybabel`:
```bash
pybabel extract --mapping babel.cfg --output messages.pot ./
```
This file has all the translateble strings. To get a new translation for the theme you have to initialize the message catalogs that contain all the strings for your language:
```bash
pybabel init --input-file messages.pot --output-dir translations/ --locale lang --domain messages
```
`lang` is the language as a correct language code. This creates a new language in the `translation` directory that has to be translated. Basically this means translating all the snippets from English to your language by filling all the `msgstr` strings. Please look for any `#,fuzzy` stuff in there which leads to compile failures.
If you already have the translations `*.po` files you only have to update those to get the newest messages out of the template:
```bash
pybabel update --input-file messages.pot --output-dir translations/ --domain messages
```
After that the new language can be compiled to binary format:
```bash
pybabel compile --directory translations/ --domain messages
```
### Using the language

If you have the compiled language file you can use this language for the theme. If you only want the theme in your language without any subsites please change the `DEFAULT_LANG` parameter to match your language in `pelicanconf.py`. You shoudl also change `LOCALE` and `OG_LOCALE` to match and have date and time show up and translating to your language.

## Using more than one language (using subsites)

You're able to deliver content in more than just one language. Basically that means wrinting articles in more than just one language and add a `Lang:` meta-tag to the article or page. If you don't want to translate everything please see the following settings in the docs of i18n_subsites:
- `I18N_UNTRANSLATED_ARTICLES`
- `I18N_UNTRANSLATED_PAGES`

In addition you have to override some settings for each language:
```python
I18N_SUBSITES = {
    'de': {
        'SITENAME': 'Titel der Seite in deutscher Sprache',
        }
    }
```
For more information please see the [readme for i18n_subsites](https://github.com/getpelican/pelican-plugins/tree/master/i18n_subsites)
