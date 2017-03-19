## How Home works?

By default, all article content is shown on Home.

If the article has a custom Summary, the custom summary is shown.
If setting `SUMMARY_MAX_LENGTH` is set, the default article summary is shown.

## How main menu works?

If `MAIN_MENU = True`, the order is: Home, `MENUITEMS`, Atom and RSS if available.

## How sidebar menu works?

The order is Pages and `LINKS`. `LINKS` are shown in a new page.

## How social menu works?

All icons are provided by [Font Awesome](http://fortawesome.github.io/Font-Awesome/).

A set of icons have a custom background, for this, you must follow the names below:

- envelope-o (for email)
- facebook
- github
- gitlab
- github-alt
- google
- linkedin
- pinterest
- reddit
- rss
- stack-overflow
- soundcloud
- twitter
- youtube
- xing

```python
MAIN_MENU = True

LINKS = (('Portfolio', 'http://alexandrevicenzi.com'),)

SOCIAL = (('linkedin', 'https://br.linkedin.com/in/alexandrevicenzi/en'),
          ('github', 'https://github.com/alexandrevicenzi'),
          ('google', 'https://google.com/+AlexandreVicenzi'),
          ('twitter', 'https://twitter.com/alxvicenzi'),
          ('rss', '//blog.alexandrevicenzi.com/feeds/all.atom.xml'))

MENUITEMS = (('Archives', '/archives.html'),
             ('Categories', '/categories.html'),
             ('Tags', '/tags.html'),)
```

> If you need more icons, you will need to add a custom background to keep all icons similar.
