Draft for the upcoming release notes


## New Features

### Adds sitemap.xml generation

When a site_url is set, (and the feature is not disabled in the config), a sitemap.xml will automatically be generated during the static site building process.

### Adds RSS feed generation

When enabled, an RSS feed with your Markdown blog posts will be generated when you compile your static site.
Note that this requires that a site_url is set!

```php // config/hyde.php
'generateRssFeed' => true, // Default is true
```

A link to the RSS feed is automatically added to blog related pages, and the index page. See example of generated HTML:
```html
<link rel="alternate" type="application/rss+xml" title="HydePHP Canary RSS Feed" href="http://localhost:8080/feed.xml" />
```

## Changes

- `ext-simplexml` has been added as a requirement to `composer.json`
- The order of page builders have been changed, so that Blade and Markdown pages are compiled first.
  This allows you to browse the most common parts of the site (like the index page) while the other
  pages are being generated.
- Merge "Site URL Configuration" options. Please republish your configs.
- Remove @HydeConfigVersion annotation from config/hyde.php
- Adds page slug property to BladePages for compatibility, fixing bug where Blade pages did not render the canonical link meta tag

## Fixes

* Fix bug where categorized documentation sidebar items were not sorted by @caendesilva in https://github.com/hydephp/framework/pull/422
