# Critical Livewire flaw: check the web apps your office uses

> Originally published at [https://leveloom7.com/en/blog/news-livewire-critical-flaw-website-update-1230](https://leveloom7.com/en/blog/news-livewire-critical-flaw-website-update-1230) by [leveloom7.com](https://leveloom7.com/).

News · 30 December 2026

## What happened

On 29 December 2026 the team behind Livewire published a critical security flaw and released version 4.4.14 to close it. Livewire is an add-on used in websites and web apps built with Laravel. The flaw let an outsider with no account run their own code on the server that hosts the site.

From there, an attacker could read the database and the app's secret settings. Versions 4.3.2 to 4.4.13 are affected, while 3.x and 4.0.0 to 4.3.1 are safe from this bug. Laravel News notes that the advisory is silent on whether anyone has used it in an attack.

## What it means for a small company

If none of your web tools run on Livewire, there is nothing to fix. You may not know whether they do, though. A booking page, customer portal or internal order tool could contain it without the name appearing anywhere on screen.

An affected version is exposed when outsiders can reach a page part that splits long lists into pages, a feature called WithPagination. A login screen helps only if strangers cannot sign up for an account themselves. Apps set up in the normal way for live use are exposed too, so check those as well.

If you pay an agency or freelancer for upkeep, check whether your agreement covers urgent security updates. Without that, a fix can exist while your site stays open.

## What to do now

- **List your web tools.** Include the public site, customer portals and anything staff open in a browser that was built for you.

- **Send a short question to whoever maintains each.** Ask if it uses Livewire and which exact version is live. A developer can see this with composer show livewire/livewire.

- **Get affected apps to 4.4.14 or newer.** The advisory offers no temporary workaround, so putting the update off leaves the gap open.

- **Ask whether anything looked odd before the update.** If an attack is suspected, have the APP_KEY and the stored passwords for the database, email and outside services replaced.

- **Plan for the side effects.** A new key signs users out, and data encrypted with the old key has to be encrypted again. Warn your team before it happens.

Author: the Leveloom 7 team, Warsaw. Published 30 December 2026.

Sources: [Livewire (GitHub Security Advisory)](https://github.com/livewire/livewire/security/advisories/GHSA-cj62-77f8-5j8p); [Laravel News](https://laravel-news.com/livewire-rce-vulnerability).

---

Originally published at [https://leveloom7.com/en/blog/news-livewire-critical-flaw-website-update-1230](https://leveloom7.com/en/blog/news-livewire-critical-flaw-website-update-1230). More on [leveloom7.com](https://leveloom7.com/).
