# Publishing

Select the photos in Lightroom's Library, then choose **File › Export…** (⌘⇧E on a Mac, Ctrl+Shift+E on Windows). In the **Export To** menu at the top of the dialog, choose **PhotoPress (WordPress)**.

![PhotoPress in the Export dialog](images/hero.png)

The dialog has two PhotoPress sections, **PhotoPress: Publish** and **PhotoPress: Advanced**, followed by Lightroom's own sections.

To keep a website in step with Lightroom, and update edited photos with one click, use a [Publish Service](Publish-services) instead. It has the same options.

## PhotoPress: Publish

Where the photos go.

![The Publish section](images/publish-section.png)

| Option | |
|---|---|
| **Publish to** | The website, from those that passed [Test Connection](Setting-up-a-website#3-test-connection). It starts on "Choose a website…", and Export stays disabled until you choose one. |
| **Add images to a page's gallery** | Adds the published photos to the gallery on a page. See [Galleries](Galleries). |
| **Attach new images to a page** | Attaches newly uploaded photos to a page. See [Attaching images to a page](Attaching-images-to-a-page). |
| **Page Title** | Shown when either box above is ticked. The site's 40 most recently edited posts and 40 most recently edited pages, drafts and scheduled ones included. |
| **Page ID** | For a page that isn't in the list. Shown while Page Title is on "Select…". |

If you tick either box without choosing a page, Export is disabled, and the dialog says "Select a page, or uncheck …".

![A gallery and a page chosen](images/publish-section-gallery.png)

## PhotoPress: Advanced

How photos that are already on the site are handled. See [Updating images](Updating-images).

![The Advanced section](images/advanced-section.png)

| Option | Default | |
|---|---|---|
| **Update image meta-data** | On | When a photo is updated, PhotoPress reads its keywords and alt text again from the new file. Turn off to keep an image's terms and hand-written alt text. |
| **Update alt text and caption usage** | On | When a photo is updated, every post and gallery showing it gets its current alt text and caption. |
| **Duplicate existing images** | Off | Upload photos as new copies instead of updating the ones already on the site. |

The first two are shown only when **Duplicate existing images** is off, since they only apply to updates.

## Lightroom's sections

File Naming, File Settings, Image Sizing, Output Sharpening, Metadata and Watermarking are Lightroom's own. The first time you export with PhotoPress, they're set to JPEG at quality 85, sRGB, 2560 px on the long edge, with all metadata included and **location information removed**. Change them as you like. See [Image size limit](Image-size-limit) for the size.

Leave **File Naming** the same from one export to the next: the file name is how a photo is found on the site again. See [How images are matched](Updating-images#how-images-are-matched).

## Title, caption and alt text

These come from each photo's metadata, read on the site: WordPress reads the title and caption when a photo is uploaded, and PhotoPress sets alt text from its template. Set the **Title** and **Caption** in Lightroom's Metadata panel, and keep the export's **Metadata** section set to include them ("All Metadata" does).

## Presets

Save your choices as an export preset with **Add** under the Preset list, on the left of the Export dialog. A preset keeps the website, the page and every option. Check them before exporting to a different place.

## When publishing is done

A dialog shows the result, for example "WordPress: 2 new, 1 updated. Added 3 to the gallery." **Open in WordPress** opens the photo in WordPress, or the Media Library when there were several. If any photo couldn't be published, Lightroom lists it with the reason instead.
