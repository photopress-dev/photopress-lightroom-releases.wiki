# Installing

## Requirements

| | |
|---|---|
| **Lightroom Classic** | A current version. The plugin is tested on macOS. |
| **WordPress** | 6.6 or later |
| **PhotoPress** | The PhotoPress WordPress plugin, installed and active on the site |
| **WordPress account** | One that can upload media: Author role or higher |

## Install

1. Download the latest `PhotoPress-Lightroom-x.y.z.zip` from the [latest release](https://updates.photopress.io/lightroom/download).
2. Unzip it. You get a folder named **PhotoPress.lrplugin**.
3. Move it to Lightroom's Modules folder, and create the **Modules** folder if it isn't there:
   - **Mac:** `~/Library/Application Support/Adobe/Lightroom/Modules`. In Finder, choose **Go › Go to Folder…** and paste the path.
   - **Windows:** `%APPDATA%\Adobe\Lightroom\Modules`, which is `C:\Users\<your name>\AppData\Roaming\Adobe\Lightroom\Modules`. In File Explorer, paste the path into the address bar and press Enter.
4. Restart Lightroom Classic.

Instead of steps 3 and 4, you can keep **PhotoPress.lrplugin** anywhere you like, open **File › Plug-in Manager**, click **Add**, and choose it. Don't move or delete it afterwards: Lightroom loads it from there.

PhotoPress then appears in the Plug-in Manager as installed and running:

![PhotoPress in Lightroom's Plug-in Manager](images/plugin-list.png)

## Updating

The plugin tells you when a new version is out, in the export dialog and in the Plug-in Manager's **License** section, with a **Download** button. It checks at most once a day, after you publish. Download the new version and replace **PhotoPress.lrplugin** with it, in the same place. Restart Lightroom. Your websites, passwords, export settings and license are kept.

## Uninstalling

Delete **PhotoPress.lrplugin** from the Modules folder and restart Lightroom, or, if you added it in the Plug-in Manager, select it there and click **Remove**. Remove your websites in the Plug-in Manager first if you want their passwords deleted from Lightroom.

The plugin works for 14 days from first use. After that, publishing needs a [license](License).

Next: [Setting up a website](Setting-up-a-website).
