Some drafts for documentation pages. WIP, feel free to ignore.


## URL Configuration

Hyde offers a few options to configure URLs and links for compiled files. Here is an overview.

### Site URL

If you want, you can set your site's URL in the Hyde config, or in the .env file.

The URL will then be used in meta tags to create permalinks.
If you are serving your site from a subdirectory, you will
need to include that in the path without a trailing slash.


```php
// Default
'site_url' => env('SITE_URL', null),

// Examples
'site_url' => env('https://example.org'),
'site_url' => env('https://example.org/blog'),
```
