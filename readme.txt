=== Spron – Daily SEO Articles on Autopilot ===
Contributors: spron
Tags: seo, ai writer, content, blog, auto publish
Requires at least: 6.0
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.2.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/old-licenses/gpl-2.0.html

Daily SEO articles, researched, written and published to your WordPress site by Spron. Receive them as drafts or as live posts.

== Description ==

[Spron](https://spron.ai/) is an automated SEO content service for small businesses, online stores, solo founders and marketing teams. It reads your website, researches what your customers search for on Google, then writes, checks and publishes one article a day to your blog, with images.

This plugin is the WordPress side of that service. It receives each finished article from Spron and saves it as a normal WordPress post: as a draft you review first, or as a live post published on its own.

**[Spron website](https://spron.ai/)** | **[WordPress setup guide](https://spron.ai/integrations/wordpress)** | **[Pricing](https://spron.ai/pricing)** | **[Help center](https://spron.ai/help/en)**

The plugin is free and open source. A Spron account with a paid plan is required, because the research and writing happen in Spron, not on your site.

= What is Spron? =

Most small businesses know that articles bring customers from Google, and now from AI answers such as ChatGPT. Few have the time to research and write one every day, or the budget for an agency. Spron does that work for you: it finds the topics, writes and checks the articles, and publishes them to your site. This short film shows the problem and how Spron solves it.

https://www.youtube.com/watch?v=g0byegu6wFk

= What Spron does for your business =

* **Learns your business.** Add your website address and Spron reads your site to learn what you sell, who your customers are and how you write. You can correct anything it learned.
* **Finds what your customers search for.** Spron researches the questions and searches your customers type into Google, with monthly search volume and difficulty for each one.
* **Plans a content calendar.** One topic for each day, each built around a search your customers make.
* **Writes one article a day.** 30 articles a month, in your brand voice, with images, internal links, a meta description and a clean address (slug).
* **Checks every article before it goes out.** Four automated checks: research, repetition against the content you already have, claims about your brand, and sources. An article that fails a check is held back.
* **Publishes to your WordPress site.** Through this plugin, as a draft or as a live post.
* **Writes in 46 languages.** The writing language is chosen separately from the country your customers are in.

The goal is steady, useful content on your own website, so customers can find you on Google and in AI answers such as ChatGPT, without an SEO team or an agency.

= What this plugin does on your WordPress site =

* **Saves each article as a WordPress post.** Title, content, excerpt (the article's meta description) and address (slug).
* **Drafts or live posts.** Publish mode in Spron decides whether new articles arrive as published posts or as drafts.
* **Editable blocks.** Headings, paragraphs, lists, tables and images arrive as WordPress blocks, so you can edit an article in the block editor like any post you wrote yourself.
* **Images in your media library.** Article images are copied into your media library with their descriptions (alt text), and the featured image is set on the post.
* **Structured data.** The search structured data (JSON-LD) that Spron sends with an article is added to that post's page.
* **Updates, not duplicates.** When you republish an article from Spron, the same post is updated. A retried delivery never creates a second post.
* **Signed deliveries only.** Every delivery is checked against your access token, a signature and a timestamp. Requests that fail the check are rejected.
* **Nothing extra.** No tracking, no ads, no admin notices and no changes to your theme. One settings screen: Settings > Spron.

= How it works =

1. Create a Spron account and add your website address.
2. Check what Spron learned about your business on the Brand page.
3. Install this plugin and connect your site. It takes a few minutes and needs no coding.
4. Spron plans your calendar and writes one article a day.
5. Each ready article is sent to your WordPress site, as a draft or a live post.

= Connect Spron to WordPress =

Install and activate this plugin, then open Integrations > WordPress in Spron and enter your site address. Spron shows an access token once; paste it into Settings > Spron in WordPress and save. The connection turns active on its own, and from then on each ready article arrives as a post. The full steps are under Installation and in the [WordPress setup guide](https://spron.ai/integrations/wordpress). This video shows the connection from start to finish.

https://www.youtube.com/watch?v=BcN-mKifvFo

= You stay in control =

* Read and edit every article in Spron's editor before it goes live.
* Choose draft delivery if you want to review each post in WordPress first.
* You own the articles and images Spron writes for you. They stay on your website if you cancel.
* Spron does not use your content to train AI models.
* Disconnect any time. Posts already on your site stay there.

= What Spron does not do =

* It does not promise a Google position, an amount of traffic, or a mention by ChatGPT or any other AI assistant.
* It does not build backlinks.
* It does not have a person review each article. The checks are automated and the articles are written by AI, so they can contain mistakes. Businesses in health, finance or law should have a qualified person review every article.

= Pricing =

This plugin is free. Spron is a paid subscription, billed monthly, every 3 months or yearly; every plan includes the same features. There is no free trial. First-time subscribers have a [14-day money-back guarantee](https://spron.ai/money-back-guarantee), with conditions. Current prices are on [spron.ai/pricing](https://spron.ai/pricing).

= Not only WordPress =

Spron also publishes to Shopify, Wix, Webflow, Framer, Ghost, Notion, Next.js, Strapi, Zapier and any custom site through a webhook. See [all integrations](https://spron.ai/integrations).

= Support =

Guides are in the [Spron help center](https://spron.ai/help/en). You can also write to support@spron.ai.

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

1. In your WordPress admin, open Plugins > Add New, search for Spron, then install and activate it.
2. In Spron (app.spron.ai), open Integrations > WordPress. Enter your site address under Your WordPress site address and press Connect WordPress. The address must use HTTPS.
3. Copy the access token Spron shows you. It is shown only once.
4. In WordPress, open Settings > Spron, paste the access token and save.
5. Go back to Spron. The connection shows Waiting for plugin, then turns active on its own.
6. In Spron, choose Publish mode on your calendar: new articles arrive as published posts or as drafts.
7. To send articles that were ready before you connected, press Send pending on the connection.

In Spron, only a workspace owner or admin can connect a site.
On WordPress.com, your site must have a plan that supports installing plugins.
A step-by-step guide with a video is at https://spron.ai/integrations/wordpress

== Frequently Asked Questions ==

= What is Spron? =

Spron is a subscription service that researches, writes, checks and publishes blog articles for a business website, so the business can be found on Google and in AI answers without a content team or an agency. It is made by Comet Unit, LLC in the United States. The website is https://spron.ai/

= Do I need a Spron account? =

Yes. This plugin only receives articles; the research and writing happen in Spron. The plugin is free, and Spron is a separate paid service. Current prices are on https://spron.ai/pricing

= Does the plugin write articles or run AI on my site? =

No. Nothing is written on your server and you do not add an AI key. Spron writes and checks each article, then sends the finished article to your site. The plugin saves it as a post.

= Does activation start publishing? =

No. Connect your site in Spron and save the access token in WordPress. Publish mode in Spron decides whether new posts arrive as published posts or drafts.

= Can I review articles before they are published? =

Yes. Every article can be read and edited in Spron first. You can also set Publish mode to Draft, so each article arrives in WordPress as a draft and you publish it yourself.

= Where do my articles go in WordPress? =

They are saved as WordPress posts. Their images are saved in your media library, and the featured image is set on each post.

= Can I edit the posts in WordPress? =

Yes. Articles arrive as WordPress blocks (headings, paragraphs, lists, tables and images), so you edit them in the block editor like any other post.

= Does it work with my theme? =

Articles are standard WordPress posts, so your theme shows them the way it shows your other posts.

= Does sending an article again create another post? =

The plugin uses the Spron article ID to find and update the existing post.
If that post was deleted or moved to the trash, a later delivery can create a replacement.

= What happens when I edit an article in Spron after it was published? =

Edits are saved in Spron but are not sent on their own. Press Republish in the article editor to send the latest version; the same WordPress post is updated.

= How many articles will I get? =

Spron plans one article a day, 30 a month. An article that fails one of the automated checks is held back, so a month can deliver fewer than 30.

= Which languages does Spron write in? =

46 languages. You can write in one language for customers in another country, for example English for customers in Germany.

= Does Spron guarantee rankings or traffic? =

No. Results depend on your market, your competition and your website. What Spron commits to is the work: researched and checked articles, published on a steady schedule.

= Does Google penalize AI-written content? =

Google says it rewards helpful, reliable content however it is produced. Spron's part is the research and the checks; your part is to review the facts only you know, such as prices and product details.

= Is the connection secure? =

Your site only accepts deliveries that carry your access token and a valid signature made with it, sent within the last few minutes. The token stays in your WordPress settings. The plugin does not send your existing posts, readers or user accounts anywhere. See External services for the details.

= What does my site need? =

WordPress 6.0 or later, PHP 7.4 or later, an HTTPS address, and the WordPress REST API reachable from the internet. If a security plugin or firewall blocks the REST API, allow the address shown under Your address in Spron on the Settings > Spron screen.

= How do I stop publishing to WordPress? =

Press Disconnect on the WordPress integration page in Spron. Spron stops sending new articles; the posts already on your site stay there.

= What happens when I deactivate or delete the plugin? =

Your posts and media remain in WordPress. This version also keeps its settings and article metadata.
Turn off the connection in Spron too if you want Spron to stop sending articles.

= Do I keep my articles if I cancel Spron? =

Yes. Articles already written are yours to keep, edit or delete, and they stay on your website. The one exception is a money-back refund, where the refunded articles come down.

= Where can I get help? =

Open the help center at https://spron.ai/help/en or write to support@spron.ai. The WordPress setup guide is at https://spron.ai/integrations/wordpress

== Screenshots ==

1. Content calendar in Spron: one article for each day, with its status and the monthly searches for its keyword.
2. Keywords: the searches Spron found for your business, with monthly volume, trend and difficulty.
3. Articles: every article and its status, from draft to published.
4. Article editor: read and edit an article before it goes live, with its content score.
5. Brand: what Spron learned about your business and your customers, which you can correct.
6. Integrations: connect WordPress and the other platforms Spron publishes to.

== Changelog ==

= 1.2.1 =
* Plugin renamed to Spron.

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
