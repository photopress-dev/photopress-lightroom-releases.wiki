# License

PhotoPress for Lightroom Classic works for **14 days** from the first time you use it. After that, publishing needs a license. Setting up websites and Test Connection keep working without one.

A license is for PhotoPress for Lightroom Classic only. PhotoPress for Capture One has its own.

## Buy a license

Open **File › Plug-in Manager**, select **PhotoPress**, and click **Buy a License** in the **License** section. Checkout is run by Polar, which handles the payment and any sales tax. Your license key is shown on the page right after checkout. Copy it from there. It isn't in Polar's order confirmation email, but the email links to Polar's customer portal ([polar.sh/photopress/portal](https://polar.sh/photopress/portal)), where you can sign in with the email address you bought with and find your key any time.

If PhotoPress doesn't work for you, ask within 14 days of buying for a full refund: see the [Refund Policy](https://photopress.io/refunds/). Buying or activating a license means you agree to the [Terms of Use](https://photopress.io/terms/). The [Privacy Policy](https://photopress.io/privacy/) says what the plugin sends, and to whom.

## Activate it

1. In **File › Plug-in Manager › PhotoPress**, find the **License** section.
2. Paste your key under **License key**, and click **Activate**.

The status then says who it's licensed to, and how many computers the license covers. Your computer needs to be online to activate.

## Two computers

A license can be activated on **two computers**, for example a desktop and a laptop. To move it to a new computer, click **Deactivate on This Computer** on the old one first. That frees the activation for the new one.

If you can't get to the old computer any more, sign in to [Polar's customer portal](https://polar.sh/photopress/portal) with the email address you bought with and deactivate it there, or [ask for help](https://github.com/photopress-dev/photopress-lightroom-releases/issues/new/choose) and we'll free it. A computer deactivated in the portal stops publishing at its next license check; entering the key there activates it again.

## New versions

A license is for one major version: a version 1 license works with every 1.x release. Version 2 will need a new license, and the plugin will say so when you update. If you'd rather not upgrade, keep using version 1: it keeps working with your license for as long as your site's WordPress and PhotoPress support it (if they stop, the plugin says so), and earlier releases stay on the [Releases](https://updates.photopress.io/lightroom/releases) page.

## Working offline

The plugin checks your license with the license server about once a week, when you publish. If it can't reach the server, for example on a laptop away from the internet, publishing keeps working for two weeks after the last successful check. Then connect to the internet and publish again.

## If your license stops working

The Plug-in Manager's **License** section, and the message when publishing is refused, say why:

| Message | |
|---|---|
| "The license key could not be activated: License key activation limit already reached." | It's active on two computers already. Deactivate it on one of them, in the plugin or in Polar's customer portal. |
| "The license key could not be activated: …" for another reason | The license is disabled, or was refunded. [Ask for help](https://github.com/photopress-dev/photopress-lightroom-releases/issues/new/choose). |
| "The license key is no longer valid on this computer" | It was deactivated (perhaps in Polar's customer portal), disabled or refunded. Enter the key again to activate it; if that's refused, [ask for help](https://github.com/photopress-dev/photopress-lightroom-releases/issues/new/choose). |
| "This license key was not found." | Check the key for typos; copy and paste it from Polar's customer portal. |
| "This license key is not for PhotoPress for Lightroom Classic." | It's a key for another product, such as PhotoPress for Capture One, or for another version of this one. |
| "Your license key is for another version of PhotoPress for Lightroom Classic." | You've updated to a new major version. Buy a license for it, or go back to the version your license is for. |
| "This version of PhotoPress for Lightroom Classic no longer works with this site." | The site's PhotoPress for WordPress has been updated past what this version supports. Update the plugin to its latest version. |
| "The license could not be checked for 14 days." | Connect to the internet and publish again. |
