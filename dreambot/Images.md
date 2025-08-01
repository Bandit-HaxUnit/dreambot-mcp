# org.dreambot.api.utilities.Images

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/utilities/Images.html)

Loads an image from a URL, automatically checks against a cached file location based on script name
 Will not use invalid calculated cache locations.


## Methods

- `static java.awt.image.BufferedImage loadImage ​(java.lang.String url)()` — Loads an image from a URL, automatically checks against a cached file location based on script name
 Will not use invalid calculated cache locations.
- `static java.awt.image.BufferedImage loadImage ​(java.lang.String url,
         java.lang.String cacheParent)()` — Loads an image from a URL, automatically checks against a cached file location based on the cache parent parameter
 Appends cacheParent to the general cache path of scripts.path/.cache/Images
