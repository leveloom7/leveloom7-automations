# Adminer flaw lets strangers run code on your server

> Originally published at [https://leveloom7.com/en/blog/news-adminer-critical-login-page-flaw-1228](https://leveloom7.com/en/blog/news-adminer-critical-login-page-flaw-1228) by [leveloom7.com](https://leveloom7.com/).

News · 28 December 2026

## What happened

Adminer, a tool for managing databases in the browser, received an urgent security fix on 25 December 2026. Before version 6.3.4, an outsider could use its login page to run their own code on the machine behind it, with no account at all. The project rates the problem 9.8 out of 10.

Everything up to and including 6.3.3 is affected. A working example of the attack is public, although The Hacker News said it knew of no publicly reported attacks on real installations when it wrote about the flaw.

## What it means for a small company

Many office teams have never heard of Adminer, yet a developer or agency may have put it on your web server to reach the database quickly and then left it there. If it was never installed, you can stop reading here.

If it is there, do not count on a good password. Adminer contacts the database server first and checks the password later, so the attack happens before that check matters. Using only MySQL does not settle the question either, since the PostgreSQL component involved can be present anyway.

The attack does depend on how the server is set up, so some installations will escape it. Finding out takes more effort than updating.

## What to do now

- Write to your web agency, hosting contact or IT person and ask: do we have Adminer anywhere, including renamed copies, and which version is it?

- Update or remove it. Version 6.3.4 has the fix. A tool that nobody uses can simply go.

- Take care with Docker. On 25 December 2026 the official image tagged latest still contained 6.3.2, so pulling it again might not have helped. Have someone read the version number inside the running container.

- If the update has to wait, limit who can open the login page through your network or web server settings.

- Where the page was open to the internet, have the access logs checked and the Adminer files compared with clean copies. If anything was altered, change the database passwords, because an update will not undo earlier tampering.

Author: the Leveloom 7 team, Warsaw. Published 28 December 2026.

Sources: [Adminer (GitHub Security Advisory)](https://github.com/vrana/adminer/security/advisories/GHSA-ppcf-545x-q33p); [Forethreat](https://forethreat.com/news/adminer-preauth-rce-ghsa-ppcf-545x-q33p/).

---

Originally published at [https://leveloom7.com/en/blog/news-adminer-critical-login-page-flaw-1228](https://leveloom7.com/en/blog/news-adminer-critical-login-page-flaw-1228). More on [leveloom7.com](https://leveloom7.com/).
