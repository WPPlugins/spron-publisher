=== Spron Publisher ===
Contributors: spron
Tags: publishing, content, automation, blog, articles
Requires at least: 6.0
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.2.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/old-licenses/gpl-2.0.html

Send articles from Spron to your WordPress site. Review them as drafts or publish them directly.

== Description ==

Spron Publisher connects your WordPress site to [Spron](https://spron.ai/), an external article planning and writing service.
A Spron account and a plan that includes article publishing are required. The plugin is free; Spron is a separate paid service.

* Save articles as drafts for review, or publish them directly.
* Update the same post when you send an article again.
* Copy article images into your WordPress media library.
* Keep headings, lists and tables as editable WordPress blocks.

The plugin does not write articles itself or promise search rankings.

== External services ==

This plugin receives signed article deliveries from Spron after you connect your site and save your access token.
Activating the plugin alone does not contact Spron. There is no analytics or tracking call in the plugin.

Spron sends article IDs, titles, article text, image download addresses, image descriptions and any included search metadata to your site.
Your site downloads the supplied images from the storage addresses in these deliveries.
These downloads expose your server IP address and the requested image address to the storage host.
Your site responds to Spron with the post ID, post address and publication status, or an error.
The plugin does not upload your existing posts, readers, user accounts or access token to an external service.

The access token stays in your WordPress settings and is used to verify incoming requests.
Only connect a Spron account you control. Turning off the plugin stops it from receiving new deliveries.

Service: https://spron.ai/
Terms of use: https://spron.ai/terms
Privacy policy: https://spron.ai/privacy

== Installation ==

1. Install Spron Publisher and activate it.
2. Open Settings > Spron and copy the address shown under Your address in Spron.
3. In Spron, open Publish > WordPress and connect this site using that address.
4. Copy the access token Spron shows you into Settings > Spron, then save it.
5. In Spron, choose Publish mode on your calendar: new articles arrive as published posts or as drafts.
6. Send an article from Spron and check it in WordPress.

For a ZIP installation, open Plugins > Add New > Upload Plugin and select spron-publisher.zip.
On WordPress.com, your site must have a plan that supports installing plugins.
Listing this plugin in a public directory is a separate review process; a ZIP installation does not create a directory listing.

== Frequently Asked Questions ==

= Does activation start publishing? =

No. Connect your site in Spron and save the access token in WordPress. Publish mode in Spron decides whether new posts arrive as published posts or drafts.

= Does sending an article again create another post? =

The plugin uses the Spron article ID to find and update the existing post.
If that post was deleted or moved to the trash, a later delivery can create a replacement.

= What happens when I deactivate or delete the plugin? =

Your posts and media remain in WordPress. This version also keeps its settings and article metadata.
Turn off the connection in Spron too if you want Spron to stop sending articles.

= Where can I get help? =

Visit https://spron.ai/ for the service and account information.

== Screenshots ==

1. Settings > Spron: paste your access token and copy your site address into Spron.

== Changelog ==

= 1.2.0 =
* Removed tool pages. The plugin now only receives articles as posts.

= 1.1.0 =
* "Add to my site" in Spron's Tools makes a page on your site for a tool, like a calculator. Updating the tool in Spron updates the page; your page title and address stay as you set them.

= 1.0.5 =
* Publish mode in Spron decides whether new articles arrive as published posts or drafts. The choice moved from this plugin's settings to Spron.

= 1.0.4 =
* No empty block above images. Tables written in Spron's editor open without the "unexpected or invalid content" warning.

= 1.0.3 =
* Tables and images open in the block editor without the "unexpected or invalid content" warning.

= 1.0.2 =
* Keep an image caption under the image, inside the WordPress image block.

= 1.0.1 =
* Add plugin directory metadata, setup instructions, service disclosure and licensing to the installation package.

= 1.0.0 =
* Receive signed Spron articles, update posts and copy article images into WordPress.

== Upgrade Notice ==

= 1.2.0 =
Tool pages are removed. Pages made by "Add to my site" in 1.1.0 now show the text [spron_tool]; delete those pages or remove that line.
