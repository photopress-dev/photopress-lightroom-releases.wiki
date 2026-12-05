# Troubleshooting

## Start with Test Connection

In **File › Plug-in Manager › PhotoPress**, choose the website and click **Test Connection**. It names most problems with the site, the login and PhotoPress. See [Setting up a website](Setting-up-a-website#3-test-connection).

## My website isn't in the Publish to menu

Only websites that passed **Test Connection** are listed. A website you changed (address, username or password) needs testing again. If no website has connected yet, the dialog says so instead of showing the menu.

## The Export button is disabled

The dialog says why at the bottom. Usually no website is chosen, or a page option is ticked without a page. After the 14-day trial, it's disabled until a license is activated: see [License](License).

## "PhotoPress needs a license."

The trial has ended, or your license can't be used any more. The message says which. See [If your license stops working](License#if-your-license-stops-working).

## PhotoPress doesn't appear in Lightroom

Check that the folder is named **PhotoPress.lrplugin**, that it's in the Modules folder (or added in the Plug-in Manager), and that you restarted Lightroom. If it's listed in the Plug-in Manager with an error, include that error when you [report a problem](https://github.com/photopress-dev/photopress-lightroom-releases/issues/new/choose).

## A photo was added again instead of updated

Photos are matched by file name. See [How images are matched](Updating-images#how-images-are-matched). Check that:

- The **File Naming** settings are the same as last time, and the photo wasn't renamed.
- **Duplicate existing images** is off, under PhotoPress: Advanced.

Then delete the extra copy in WordPress, and remove it from any gallery it was added to.

## "Select a page, or uncheck …"

**Add images to a page's gallery** or **Attach new images to a page** is ticked, but no page is chosen. Choose one, or untick the box. Lightroom remembers ticked boxes from last time, and presets keep them too.

## "… images are larger than the site allows"

See [Image size limit](Image-size-limit).

## "This image is already on the site, and it cannot be updated."

Updating needs PhotoPress on the site. Install or update it, or tick **Duplicate existing images** to publish a new copy.

## Changes to the plugin don't show up

Lightroom loads plugins when it starts. After installing a new version, restart Lightroom.

## The plugin's log

The plugin records what it did in `PhotoPress.log`, in Lightroom's log folder:

- **Mac:** `~/Library/Logs/Adobe/Lightroom/LrClassicLogs`. In Finder, choose **Go › Go to Folder…** and paste it.
- **Windows:** `%LOCALAPPDATA%\Adobe\Lightroom\Logs\LrClassicLogs`, which is `C:\Users\<your name>\AppData\Local\Adobe\Lightroom\Logs\LrClassicLogs`. In File Explorer, paste it into the address bar and press Enter.

Before Lightroom Classic 14, the log folder is **LrClassicLogs** in your Documents folder, on either system.

The log has each Test Connection result, and for each photo whether it was new or updated, how it was matched, and gallery results.

When you [report a problem](https://github.com/photopress-dev/photopress-lightroom-releases/issues/new/choose), paste the lines from around that time. Remove your site's address or file names if you'd rather not share them.
