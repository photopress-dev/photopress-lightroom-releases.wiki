# Updating images

Publish a photo again, after editing it for example, and the plugin updates the image already on your site instead of adding a second copy.

## What stays and what changes

The image is replaced **in place**:

| Stays the same | Changes |
|---|---|
| Its ID, attachment page and URL | The image itself, and all its sizes |
| Every post, page and gallery that shows it | Title and caption, from the new file |
| Featured images, and anything else that uses it | Keywords and alt text, if **Update image meta-data** is on |
| | Alt text and captions where it's shown, if **Update alt text and caption usage** is on |

Because the URL stays the same, browsers and CDNs may show the old version for a while. PhotoPress clears the caches it can.

## How images are matched

Photos are matched by **file name**: the name Lightroom gives the exported file under **File Naming**. `IMG_1234.jpg` matches an image on the site whose file is `IMG_1234.jpg`, including the versions WordPress makes of it (`IMG_1234-scaled.jpg`, `IMG_1234-rotated.jpg`).

WordPress changes some names when it saves an upload: spaces become hyphens, and some characters are removed. `My Photo (2).jpg` is stored as `My-Photo-2.jpg`. The plugin matches either way. Names with accents match too, however the accented letters are encoded.

So:

- **Keep File Naming the same.** Rename the photo, or change the File Naming template, and the next publish adds a new image.
- **Images you uploaded to WordPress yourself are matched too**, if they have the same name.
- `IMG_1234-1.jpg`, which is how WordPress names a second upload of the same name, is a different image.
- Two different photos with the same name (from two cameras, for example) would update each other. Rename one of them.

## Uploading a copy instead

Tick **Duplicate existing images** under **PhotoPress: Advanced**. Every photo is then uploaded as a new one, and WordPress gives copies a `-1`, `-2` name. Later publishes still match the original, not the copies.
