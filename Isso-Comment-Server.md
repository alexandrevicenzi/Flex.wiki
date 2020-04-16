Flex has an integration with the [Isso](https://posativ.org/isso/) comment server.

To enable the Isso integration, first follow the [installation instructions on the Isso documentation](https://posativ.org/isso/docs/install/). Then, add the following to your config:

```python
ISSO_URL = "//comments.example.tld"
```
(replace `comments.example.tld` with wherever your comment server is located).

### Optional parameters

There are additional, optional parameters which can be used to configure the integration.

| Parameter | What does it do? |
|:---------:|------------------|
| `ISSO_EMBED_JS_PATH` | the path to the `embed.min.js` or `embed.dev.js` file for Isso. The default is to use the `isso.min.js` in `static/isso`. |
| `ISSO_OPTIONS` | a dictionary of Isso option to value. The option is automatically prepended with `data-isso-`. See https://posativ.org/isso/docs/configuration/client/ for all of the options. |

### Example Configuration
```python
# Isso settings
ISSO_URL = '//comments.sumnerevans.com'
ISSO_EMBED_JS_PATH = '/static/javascript/isso-dev.min.js'
ISSO_OPTIONS = {
    'avatar': 'false',
    'gravatar': 'true',
    'reply-to-self': 'true',
    'reply-notifications': 'true',
}
```