Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-podcast
```

Define the feed as an output format, so that Hugo writes it:

```yaml
outputFormats:
  PodcastFeed:
    mediaType: application/rss+xml
    baseName: index
    rel: alternate
    isPlainText: false
    noUgly: true
    permalinkable: true
```

A podcast is a page under `content/feed/`, here `content/feed/podcast/index.en.md`. Its feed is at `/feed/podcast/index.xml`:

```yaml
title: "My Podcast"
description: "What it is about."
slug: "podcast"
author: "Jane Doe"
email: "podcast@example.org"
featuredMedia:
  - artwork.jpg # 1400 to 3000 pixels wide and high, for Apple
categories:
  - Education > Language Learning
outputs:
  - HTML # leads visitors to the feed
  - PodcastFeed
```

An episode is a page anywhere else, which names its podcasts by their `slug` or `id`:

```yaml
title: "My First Episode"
date: 2026-01-31
description: "What we talk about."
partOfPodcast:
  - podcast
featuredMedia:
  - artwork.jpg
  - URL: https://example.org/episode-1.mp3
    name: episode-1.mp3
    type: audio/mpeg
    size: 2454439 # in bytes
    duration: "4:44"
```

Put the player into the layout of episodes. It shows nothing on a page without audio:

```go-html-template
{{ partial "audio/player" (dict "Page" . "EnableDownload" true) }}
```

Its style, script and icons come through [module-css-bundler](https://github.com/faetools/module-css-bundler) and [module-js-bundler](https://github.com/faetools/module-js-bundler), so each page needs `{{ partial "head/css" . }}` in its head and `{{ partial "footer/js" . }}` at its end.
