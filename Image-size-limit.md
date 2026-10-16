# Image size limit

WordPress scales down any image wider or taller than its "big image" limit, 2560 px unless the site changes it, and shows the scaled copy instead of yours.

So that what you export is what's shown, the plugin reads your site's current limit **at the start of every publish**. Lightroom renders every photo first, and the plugin checks each one. If any photo is larger, **nothing is published**, and Lightroom shows the photos and their sizes:

> **2 images are larger than the site allows (2560 px).**
>
> Nothing was published. WordPress would scale images wider or taller than 2560 px down to that size. Set the long edge to 2560 px or less under Image Sizing.
> portrait-01.jpg: 4000 × 2667 px
> portrait-02.jpg: 2667 × 4000 px

In the Export dialog (or the Publish Service's settings), open **Image Sizing**, tick **Resize to Fit**, choose **Long Edge**, set it to the limit or less, and publish again. New PhotoPress settings start at 2560 px.

The limit is read from your site every time, so it's always current. Test Connection shows it too. If the site turns the limit off, nothing is checked.
