# LE Settings

![LE Settings status tab with site feature and Telegram alert toggles and site information (local test site)](assets/le-settings-status-desktop.png)

LE Settings is a WordPress plugin that puts the site's own operations in one admin console: Telegram alerts and their delivery log, login protection, crawler and SEO preferences, redirects, the security log and WordPress debugging. It is built for the owner of a single WordPress site who wants to see at a glance what is switched on and what happened, without a separate plugin for each job.

## Tech stack

| Layer | Technologies |
|---|---|
| Application | PHP, WordPress |
| Interface | HTML, CSS, JavaScript (admin AJAX) |
| Notifications | Telegram Bot API |
| Geolocation | DB-IP Lite city and ASN databases (local `.mmdb` files) |

## See what is switched on in Status

The console has eight tabs: **Telegram**, **Protection**, **SEO & Bots**, **Redirects**, **Security Log**, **Telegram Log**, **Debug** and **Status**. The header shows failed logins in total and today. **Status** lists every site feature and every Telegram alert as an ON or OFF badge, and each badge can be switched right there, so the intended behaviour of the site is visible before anything is investigated.

## Choose which events reach Telegram

![LE Settings Telegram tab: bot credentials with masked token and chat ID, a test message button, and switches for security, content and system alerts (local test site)](assets/le-settings-telegram.png)

The **Telegram** tab holds the bot token and chat ID (both masked), a master switch, an optional country and flag in each message and a **Test message** button. Alerts come in three groups, each with its own switches: **Security** (successful and failed login, logout, brute-force lockout, password reset, role change, deleted user), **Content** (new registration, published and updated post, media upload, new, approved and spam comment) and **System** (WordPress core update, plugin activated, deactivated or deleted, 404 errors and PHP fatal errors). Every alert is sent; there is no hourly cap.

## Check every delivery in the Telegram Log

![LE Settings Telegram Log tab: today's delivery counters, local geo database status with build dates, and a log of failed-login alerts with event, delivery status, masked IP, source and message (local test site)](assets/le-settings-telegram-log.png)

**Telegram Log** counts today's alerts, deliveries, plain-text fallbacks and failures, and lists each attempt with time, event, HTTP status and retries, IP, where it came from and the message. It filters by event, status and the last 1, 7, 30 or 90 days. The log is stored as daily files in a folder that the web server does not serve and is kept 90 days. The same tab shows the local DB-IP geolocation databases, which are updated monthly without a key, and a button to update them now.

## Protect logins and pages

![LE Settings Protection tab: page and content protection, user session manager, brute force protection with maximum attempts and lockout minutes, IP whitelist and blacklist, advanced security switches and maintenance mode (local test site)](assets/le-settings-protection.png)

**Protection** redirects guests away from protected pages, hides excerpts from crawlers and sets protected pages to noindex. **Brute Force Protection** locks an address out after a set number of failed logins (5 by default) for a base time (30 minutes); with progressive penalties a repeat offender waits 12 times and then 48 times longer. An IP whitelist skips the lockout and the visitor tracking, and an IP blacklist is always blocked. **Advanced Security** adds a honeypot login field, blocks user enumeration and sends security headers. The tab also lists logged-in sessions so one can be ended, runs a maintenance mode with its own message and sets automatic updates for WordPress, plugins and themes.

## Review login attempts in the Security Log

![LE Settings Security Log tab: counters for failed logins, events, lockouts and active lockouts, manual IP unblock, delete records by IP or CIDR range, and a login attempt log with masked IPs and usernames (local test site)](assets/le-settings-security-log.png)

The **Security Log** counts failed logins in total and today, all events, lockouts and active lockouts. Each attempt shows time, event (attempt or lockout), IP, country and username, with an **Unblock** button per row. An address can be unblocked by hand, the records of an IP or an IPv4 CIDR range can be deleted from the log tables, and the list exports to CSV. IPs and usernames are masked until **Show IP/URL** is pressed.

## Tune crawlers and SEO details

![LE Settings SEO and Bots tab: homepage meta description, the crawler and AI bot list written as allow rules into robots.txt, log masking, noindex for paginated pages and plugin menu colouring (local test site)](assets/le-settings-seo-bots.png)

**SEO & Bots** sets the homepage meta description with a 150 to 160 character counter and keeps a list of search engine and AI crawler user agents (Googlebot, Bingbot, GPTBot, Claude, Perplexity and others) that can be written as allow rules into robots.txt. It also masks IPs, URLs and usernames in the logs, sets paginated pages from page 2 on to noindex, and colours the plugin menu entry.

## Redirect old addresses

![LE Settings Redirects tab: a redirect rule from an old path to a new path with the type 301 Permanent, an Add Rule button and Save Settings (local test site)](assets/le-settings-redirects.png)

**Redirects** maps an old path to a new one as a 301, 302 or 410 rule; a rule with no target answers 410 Gone, so removed pages leave search results cleanly.

## Turn on WordPress debugging

![LE Settings Debug tab: WP Debug, Debug Log File and Show Errors on Site switches with the recommended production setting, and the debug log viewer with refresh and clear buttons (local test site)](assets/le-settings-debug.png)

**Debug** switches `WP_DEBUG`, `WP_DEBUG_LOG` and `WP_DEBUG_DISPLAY` in `wp-config.php` and recommends the production setting: debug and log file on, errors on the site off, so errors are read in the admin and visitors see nothing. The debug log is shown below with **Refresh** and **Clear log**.

---

Private code: [le-settings-plugin](https://github.com/logicencoder/le-settings-plugin)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
