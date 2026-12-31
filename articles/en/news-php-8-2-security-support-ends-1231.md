# PHP 8.2 loses security support: what to ask your web host

> Originally published at [https://leveloom7.com/en/blog/news-php-8-2-security-support-ends-1231](https://leveloom7.com/en/blog/news-php-8-2-security-support-ends-1231) by [leveloom7.com](https://leveloom7.com/).

News · 31 December 2026

## What happened

Security support for PHP 8.2 ends on 31 December 2026. PHP is the software that runs behind many company websites and online shops, and the project that maintains it will publish no fixes for this version after that day. Its latest security release, 8.2.37, came out on 17 December 2026.

## What it means for a small company

Very little will look different in January. Your pages will load and your contact form will still send messages. The risk is that when a new weakness is discovered, a site still using the old version could have nobody to repair it.

There is no need to rush into a weekend rebuild. "Resist the temptation to panic," says Jake Knott of watchTowr, who told eSecurity Planet that systems reachable from the internet should be patched first. The PHP team also notes that the critical issues in the December release depend on non-default settings or unusual setups.

Your hosting contract matters here. Pantheon, for example, will stop offering 8.2 to new sites on 14 March 2027. Until then, it says, existing 8.2 sites will receive security patches where these are available. With cPanel, longer cover comes through eligible providers or subscriptions, and each domain has to be switched to the patched build. Neither arrangement repairs an outdated plugin.

Already on PHP 8.3 or 8.4? Security fixes continue until December 2027 and December 2028 respectively, so routine updates are enough for now.

## What to do now

- Email your host or web agency and ask which PHP version serves your live site. A test site on the same server may use a different one.

- Ask whether the 17 December 2026 fixes are active on that site. An update shown in a hosting panel helps only once the site uses it.

- If you are on 8.2, ask for the name of whoever supplies the next patch and the date that cover ends.

- Choose a newer version that your plugins support, and have it tried on a staging copy.

- Let the colleague who handles orders test that copy, including payment, the confirmation email and a refund.

- Agree how to roll back before the live site is changed.

If your site is ready to move, upgrading makes more sense than paying for extended cover.

Author: the Leveloom 7 team, Warsaw. Published 31 December 2026.

Sources: [The PHP Project](https://www.php.net/archive/2026.php); [eSecurity Planet](https://www.esecurityplanet.com/vulnerabilities/news-php-82-end-of-support/).

---

Originally published at [https://leveloom7.com/en/blog/news-php-8-2-security-support-ends-1231](https://leveloom7.com/en/blog/news-php-8-2-security-support-ends-1231). More on [leveloom7.com](https://leveloom7.com/).
