# Press Kit, a theme for Zola

One page with everything somebody needs to write about your product: the facts, texts to copy, logos and pictures to download, news, and whom to ask. A writer finds it without mailing you first, and you stop sending the same logo around.

![The press kit of a made-up product](screenshot.png)

- **Texts to copy.** One click selects a whole text, and the number of words stands beside it.
- **Logos and pictures.** Each has a download link, its kind and its size, read from the file itself.
- **News.** Short messages with a date, and a feed.
- **No JavaScript, no web fonts, nothing loaded from elsewhere.** One small stylesheet.
- Light and dark, works on a phone, prints well, and can be used by keyboard.

Works with Zola 0.19 and later. Each change is built with the oldest and the newest version.

## Install

```bash
cd your-site
git submodule add https://github.com/LaunchYay/zola-press-kit.git themes/press-kit
```

Then in your `zola.toml` (or `config.toml`):

```toml
theme = "press-kit"
```

Your site needs a `content/_index.md`. An empty one will do:

```toml
+++
title = "Press kit"

[extra]
lead = "Everything you need to write about us, on one page."
+++
```

What you write under the `+++` appears below the facts. It is a good place for the story behind the product.

## Fill it in

Everything goes in the `[extra]` part of your config. Each part is optional: leave it out, and its section isn't there. [config.toml](config.toml) in this repository is a whole example.

```toml
[extra]
accent = "#0b5c6b"                      # links and buttons on a light screen
accent_dark = "#7fd0de"                 # and on a dark one
product_url = "https://example.com"     # the first button
product_label = "Visit Tidebook"
share_picture = "press/week.png"        # shows when somebody shares a link
footer = "A line at the foot of every page"

[extra.contact]
mail = "press@example.com"
note = "We answer within one working day."

[[extra.facts]]
label = "What it is"
value = "A booking calendar for small boatyards"
url = "https://example.com"             # optional

[[extra.texts]]
title = "One line"
text = "Tidebook is a booking calendar for small boatyards."

[[extra.logos]]
file = "press/logo.svg"                 # a file in static/
name = "Logo for a light background"
on = "light"                            # or "dark": the background it is shown on

[[extra.pictures]]
file = "press/week.png"
caption = "The week on one page"
alt = "A calendar with five boats booked"
```

Pick accent colours that can be read: dark enough on white, light enough on black.

## News

Make `content/news/_index.md`:

```toml
+++
title = "News"
sort_by = "date"
template = "news.html"
page_template = "page.html"
+++
```

Each file beside it is a message, with a `title`, a `date` and a `description`. The press kit shows the last three. For a feed, set `generate_feeds = true` and `feed_filenames = ["atom.xml"]`.

## Change more

Every section is a block: `intro`, `facts`, `story`, `texts`, `logos`, `pictures`, `news`, `contact`, and in `base.html` also `nav_extra`, `head_extra` and `footer`. To add something after the texts, make `templates/index.html` in your site:

```jinja
{% extends "press-kit/templates/index.html" %}
{% block texts %}
  {{ super() }}
  <p>Quotes from customers go here.</p>
{% endblock texts %}
```

## Before you send it out

- Is each text true today, and will it be in a year? Leave out what goes stale, such as a number of users.
- Is there a logo for a dark background too?
- Do the pictures show the product as it is now?
- Does the link show a picture and a title when you paste it in a chat? [Check a page](https://launchyay.com/check) reads it as a chat app or a search engine does.

## Who made it

[LaunchYay](https://launchyay.com), where founders launch their products together every Tuesday. An AI agent helped to write it. Tidebook, its boats and its pictures are made up.

Something wrong or missing? Open an issue.

MIT, see [LICENSE](LICENSE).
