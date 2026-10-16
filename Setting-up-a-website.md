# Setting up a website

## 1. Create an application password in WordPress

The plugin logs in to WordPress with an **application password**, not your normal password.

1. In WordPress, go to **Users › Profile**.
2. Under **Application Passwords**, enter a name such as "Lightroom" and click **Add New Application Password**.
3. Copy the password WordPress shows. It's shown only once.

Your site needs HTTPS for application passwords.

## 2. Add the website in Lightroom

Open **File › Plug-in Manager**, select **PhotoPress**, and fill in:

| Field | |
|---|---|
| **Name** | Optional. How the site is shown when you export. Without it, the site's address is used. |
| **Site address** | The address of the WordPress site, for example `example.com` or `https://example.com`. Without `https://`, it's added for you. |
| **Username** | Your WordPress username. |
| **Application password** | The password from step 1. It's stored in Lightroom's encrypted password store. |

![PhotoPress in the Plug-in Manager](images/settings-website.png)

Each change is saved as you make it.

## 3. Test Connection

Click **Test Connection**. It checks, in order, and stops at the first problem:

| Check | If there's a problem |
|---|---|
| The address is a WordPress site with its REST API on | "This address doesn't look like a WordPress site." Check the address. "A server with the specified hostname could not be found" means the address is misspelled. |
| The login works | "The username or application password is wrong.", or "WordPress didn't receive the login": some web servers remove the login header, and your host can turn that off. |
| PhotoPress is installed and active | "PhotoPress isn't installed on this site." |
| Your account can upload media | Use an account with the Author role or higher. |
| The WordPress features publishing needs are available | Either WordPress is older than 6.6, or a security plugin has turned some features off. The message says which, and lists them. |
| PhotoPress is up to date | "The PhotoPress plugin installed on this WordPress website is out of date." Update PhotoPress. |

When everything is fine, it shows the account it connected as, and the site's image size limit:

> ✅ Connected as photographer. PhotoPress is installed; images can be published, updated and added to galleries. Images may be up to 2560 px on the long edge; larger ones are not published.

A website can be published to once it has passed Test Connection. If you change its address, username or password later, test it again.

## More than one website

Once a website has connected, the **Website** menu appears at the top, with **Add Website** and **Remove This Website** next to Test Connection. Add as many websites as you publish to, and use the menu to switch between them. Remove has no confirmation, and the website's password is deleted with it.

Next: [Publishing](Publishing).
