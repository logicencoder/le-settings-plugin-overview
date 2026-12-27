# LE Settings

![LE Settings status tab with site feature and Telegram alert toggles and site information (local test site)](assets/le-settings-status-desktop.png)

This is my test bed for how I look after my own WordPress site. I wanted it to send me a message when something happens there, and to have some security features in it.

LE Settings puts all of that in one place in the WordPress admin: Telegram alerts and a log of whether they arrived, protection of the login, preferences for crawlers and SEO, redirects, the security log and WordPress debugging. You see at a glance what is switched on and what happened, and you do not need a separate plugin for each job.

## Tech stack

| Layer | Technologies |
|---|---|
| Application | PHP, WordPress |
| Interface | HTML, CSS, JavaScript |
| Notifications | Telegram Bot API |
| Geolocation | DB-IP Lite |

## Status

The first question is always the same: what is switched on at all? **Status** answers it. Every feature of the site and every Telegram alert has an ON or OFF badge there, and you switch it right on the badge.

The other tabs are **Telegram**, **Protection**, **SEO & Bots**, **Redirects**, **Security Log**, **Telegram Log** and **Debug**, eight together. At the top you still see how many logins have failed, in total and today.

## Telegram messages

![LE Settings Telegram tab: bot credentials with masked token and chat ID, a test message button, and switches for security, content and system alerts (local test site)](assets/le-settings-telegram.png)

A message on the phone is quicker than looking into the admin. In the **Telegram** tab you put in the bot token and chat ID, both masked, and with **Test message** you try whether it works. One switch turns everything on or off, and messages can carry the country and its flag.

You choose what is worth a message, each event with its own switch:

- **Security**: a successful or failed login, logout, a brute-force lockout, password reset, a changed role, a deleted user
- **Content**: a new registration, a published or updated post, a media upload, a new, approved or spam comment
- **System**: a WordPress core update, a plugin activated, deactivated or deleted, 404 errors and PHP fatal errors

## Telegram Log

![LE Settings Telegram Log tab: today's delivery counters, local geo database status with build dates, and a log of failed-login alerts with event, delivery status, masked IP, source and message (local test site)](assets/le-settings-telegram-log.png)

When no message comes, is everything quiet, or is it just not being delivered? The **Telegram Log** counts today's alerts, how many arrived, how many had to go as plain text and how many failed. Below is every attempt with its time, event, HTTP status and retries, IP, where it came from and the text. You can filter it by event, by status and by the last 1, 7, 30 or 90 days.

In the same tab are the DB-IP databases that tell the country from an address, with a button to update them now.

## Login and page protection

![LE Settings Protection tab: page and content protection and the user session manager (local test site)](assets/le-settings-page-protection.png)

**Protection** has two parts. One is for content: guests are sent away from protected pages, crawlers do not get the excerpts, and these pages are set to noindex.

The other is for the login. **Brute Force Protection** stops somebody who keeps guessing the password, and you can keep your own list of addresses to let in or keep out. **Advanced Security** adds more protection on top.

In the same tab you see who is logged in and can end their session, switch on a maintenance mode with your own message, and set automatic updates of WordPress, plugins and themes.

## Security Log

![LE Settings Security Log tab: counters for failed logins, events, lockouts and active lockouts, manual IP unblock, delete records by IP or CIDR range, and a login attempt log with masked IPs and usernames (local test site)](assets/le-settings-security-log.png)

Here you see who has been trying the door. The **Security Log** counts failed logins in total and today, all events, lockouts and those that are active now. Each row has the time, whether it was an attempt or a lockout, the IP, country and user name, and an **Unblock** button in case it was you who forgot the password.

An address can be unblocked by hand too, the records of one IP or of a whole IPv4 CIDR range can be deleted, and the list exports to CSV. IPs and user names stay masked until you press **Show IP/URL**.

## SEO and bots

![LE Settings SEO and Bots tab: homepage meta description, the crawler and AI bot list written as allow rules into robots.txt, log masking, noindex for paginated pages and plugin menu colouring (local test site)](assets/le-settings-seo-bots.png)

In **SEO & Bots** you write the description of the homepage, with a counter that keeps you between 150 and 160 characters. There is a list of search engines and AI crawlers, such as Googlebot, Bingbot, GPTBot, Claude and Perplexity, and it can be written into robots.txt as rules that allow them.

A few smaller things are here as well: masking of IPs, URLs and user names in the logs, noindex for paginated pages from page 2 on, and a colour for the plugin in the menu.

## Redirects

![LE Settings Redirects tab: a redirect rule from an old path to a new path with the type 301 Permanent, an Add Rule button and Save Settings (local test site)](assets/le-settings-redirects.png)

When a page moves, its old address should lead to the new one. In **Redirects** you write the old path, the new path and the type: 301, 302 or 410. If there is nowhere to send people, leave the target empty and the site answers 410 Gone, so the page disappears from search results cleanly.

## WordPress debugging

![LE Settings Debug tab: WP Debug, Debug Log File and Show Errors on Site switches with the recommended production setting, and the debug log viewer with refresh and clear buttons (local test site)](assets/le-settings-debug.png)

Normally you would have to edit `wp-config.php` for this. **Debug** has switches for `WP_DEBUG`, `WP_DEBUG_LOG` and `WP_DEBUG_DISPLAY` and tells you what is right for a live site: debug and the log file on, errors on the page off. You read the errors in the admin and visitors see nothing. The log is right below, with **Refresh** and **Clear log**.

---

Private code: [le-settings-plugin](https://github.com/logicencoder/le-settings-plugin)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
