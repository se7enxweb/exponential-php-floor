# exponential-php-floor

A Composer metapackage that lets **Exponential 6.0.15 and later** install on every PHP
version it runs on, with Composer's security blocking left on.

> **Supported: PHP 8.0 to 8.6. Usable without support: PHP 7.4 (Exponential 6.0.15 and later).**
> On PHP 7.4 the software is designed to be usable, but there is no bug-fix or security commitment
> specific to PHP 7.4 (use it at your own risk), and the features that need PHP 8 are not available.

Exponential's kernel is usable on PHP 7.4, without support. Some of the extensions it installs by default, and some
of the libraries they use, need a newer PHP. Instead of one fixed list that only fits the
newest PHP, the kernel requires this metapackage, and each version of the metapackage
belongs to one PHP range. Composer picks the version whose PHP range matches the PHP it runs
on, and with it the set of extension releases that run there. Nobody has to choose anything
by hand.

```json
"require": {
    "se7enxweb/exponential-php-floor": "^1.0"
}
```

## Versions

| Version | PHP           | What it requires |
|---------|---------------|------------------|
| 1.0.0   | 7.4 (without support) | Superseded by 1.0.1: it also required sevenx_dse ~1.1.14 and xrowextract ~2.5.18, whose code does not run on PHP 7.4 (the 7.4 boot check found it after the release). |
| 1.0.1   | 7.4 (without support) | The last PHP 7.4 releases of the lines that moved to PHP 8.0 a few days later: bccie ~1.1.18, cjw_newsletter ~4.2.14, eztags ~2.4.23, git_manager ~2.0.22, syndication ~1.3.10, and google/recaptcha ~1.2.4 (the 1.x line that still runs on PHP 7.4). xrowextract and sevenx_dse are left out on PHP 7.4. |
| 1.0.2   | 7.4 (without support) | The set of 1.0.1, plus ezodf ~7.0.4 (Exponential activates ezodf; without it a PHP 7.4 installation logged "Extension 'ezodf' does not exist"), and eztags ~2.4.31. Both releases install on PHP 7.4 again. |
| 1.1.0   | 8.0           | The extensions that need PHP 8.0, at the versions the kernel asks for: Exponential Velocity, two-factor authentication, sqliimport, expqueue, ezodf, exp_adminui, expai, the CJW theme packages and the rest, and google/recaptcha ~1.3.1. It left out Exponential Layouts, the expsite packages and the media site theme, which run on PHP 8.0; 1.1.4 corrects that. |
| 1.2.0   | 8.1 to 8.3    | Everything of 1.1.0, plus Exponential Layouts (explayouts and its packages), the expsite packages and the media site theme (sevenx-themes-media). google/recaptcha ~1.3.1, because 1.4 and later need PHP 8.4. |
| 1.3.0   | 8.4 and later | The same set as 1.2.0 with no limit on google/recaptcha, so the current 2.x line is installed. PHP 8.5 included. |
| 1.1.1   | 8.0           | The set of 1.1.0 at the extension releases of 29 October 2026, the ones the kernel required itself before it required this metapackage (Exponential Velocity ~0.0.4.57, eztags ~2.4.29, cjw_newsletter ~4.2.19, exp_adminui ~1.0.0.54 ...). 1.1.0 allowed older releases. |
| 1.2.1   | 8.1 to 8.3    | The set of 1.2.0 at the same releases as 1.1.1, plus explayouts ~1.4.46, explayouts-ui ~1.3.31, explayouts-ui-api ~1.3.34 and sevenx-themes-media ~1.5.80. |
| 1.3.1   | 8.4 and later | The set of 1.3.0 at the same releases as 1.2.1. |
| 1.1.2, 1.2.2, 1.3.2 | 8.0; 8.1 to 8.3; 8.4 and later | The sets of 1.1.1, 1.2.1 and 1.3.1 with exp_adminui ~1.0.0.55 (the release whose footer links Exponential to exponential.earth), as the kernel requires since 29 October 2026. |
| 1.0.3   | 7.4 (without support) | The set of 1.0.2, plus Twig for the kernel's Twig template engine: se7enxweb/twig ~3.11.4, which runs on PHP 7.4. |
| 1.1.3   | 8.0           | The set of 1.1.2, plus se7enxweb/twig ~3.19.1, which runs on PHP 8.0. |
| 1.2.3, 1.3.3 | 8.1 to 8.3; 8.4 and later | The sets of 1.2.2 and 1.3.2, plus twig/twig ^3.27, the upstream releases that no security advisory affects. |
| 1.1.4   | 8.0           | The set of 1.1.3, plus Exponential Layouts (explayouts and its eleven packages), expquery-translator, the five expsite packages and the media site theme (sevenx-themes-media), at the releases 1.2.3 requires. Exponential supports PHP 8.0 with all of its extensions; 1.1.0 to 1.1.3 left these 19 packages out although they run on PHP 8.0. |
| 1.0.4, 1.1.5, 1.2.4, 1.3.4 | 7.4 (without support); 8.0; 8.1 to 8.3; 8.4 and later | The same packages as 1.0.3, 1.1.4, 1.2.3 and 1.3.3. Those tags were made before this README was corrected and still show its old text (that Layouts needed PHP 8.1); these versions carry the corrected README. |
| 1.2.5, 1.3.5 | 8.1 to 8.3; 8.4 and later | The sets of 1.2.4 and 1.3.4 with `twig/twig` `^3.27 \|\| ~3.19.1`: a platform that pins se7enxweb/twig 3.19.1 on every PHP version (Exponential Platform Legacy 3.x, and 4.6.x on PHP 8.4 and later) installs the kernel's current code again. 1.2.3, 1.2.4, 1.3.3 and 1.3.4 required `twig/twig` `^3.27` only, which se7enxweb/twig 3.19.1 cannot meet, so Composer fell back to the kernel release v6.0.14 on PHP 8.1 to 8.3 and found nothing on 8.4 and later. On its own the floor still installs `twig/twig` 3.27 or later. 1.0.x and 1.1.x needed no change. |
| 1.0.5, 1.1.6, 1.2.6, 1.3.6 | 7.4 (without support); 8.0; 8.1 to 8.3; 8.4 and later | The sets of 1.0.4, 1.1.5, 1.2.5 and 1.3.5, and Twig 2.16.5 is accepted next to Twig 3: se7enxweb/twig `~2.16.5 \|\| ~3.11.4` (7.4), `~2.16.5 \|\| ~3.19.1` (8.0), twig/twig `^2.16.5 \|\| ^3.27 \|\| ~3.19.1` (8.1 and later, where se7enxweb/twig 2.16.5 replaces twig/twig 2.16.5). Exponential Platform Legacy 2.5, Exponential Platform Nexus 2.5 and Exponential Platform Nexus CJW run on Symfony 3.4 and Twig 2; with the Twig 3 requirement of the earlier versions they could not install a kernel that needs this metapackage. |
| 1.1.12, 1.2.12, 1.3.12 | 8.0; 8.1 to 8.3; 8.4 and later | The sets of 1.1.11, 1.2.11 and 1.3.11 with cjw_newsletter `~4.3.0` (saved segments of a list and a welcome series per list). 1.0.x stays on cjw_newsletter 4.2, which is the last line for PHP 7.4. |
| 1.0.9, 1.1.13, 1.2.13, 1.3.13 | 7.4 (without support); 8.0; 8.1 to 8.3; 8.4 and later | The sets of 1.0.8, 1.1.12, 1.2.12 and 1.3.12 with the Twig releases of 2026-11-25, which carry the fixes of Twig 3.31.0 and 3.31.1 (CVE-2026-133764, -133767, -133768, -133770, -133771, -133772): se7enxweb/twig `~2.16.6 \|\| ~3.11.5` (7.4), `~2.16.6 \|\| ~3.19.2` (8.0), twig/twig `^2.16.6 \|\| ^3.31.1 \|\| ~3.19.2` (8.1 and later). Composer's security blocking refused se7enxweb/twig 2.16.5, 3.11.4 and 3.19.1 once those advisories were published, so 1.0.8 and 1.1.12 could not be installed. |
| 1.3.14  | 8.4 and later | The set of 1.3.13, plus the official MCP PHP SDK, `mcp/sdk` ^0.10, and the PSR-7 implementation its HTTP transport needs, `nyholm/psr7` ^1.8: tron 0.0.0.15 and later run the MCP protocol on the SDK where it is installed. The SDK needs PHP 8.2; 1.2.x covers PHP 8.1 as well and so leaves it out (on PHP 8.2 and 8.3 it can be added with `composer require mcp/sdk nyholm/psr7`, and tron uses its own frozen protocol layer without it). The SDK's `php-http/discovery` is a Composer plugin: the kernel's `config.allow-plugins` lists it. |
| 1.1.14, 1.2.14, 1.3.15 | 8.0; 8.1 to 8.3; 8.4 and later | The sets of 1.1.13, 1.2.13 and 1.3.14, plus Exponential Code, the browser workbench of the administration: exp_code ~0.0.0.1 and exponential-editor-assets ~0.0.0.1. Both need PHP 8.0, so 1.0.x leaves them out. |
| 1.1.15, 1.2.15, 1.3.16 | 8.0; 8.1 to 8.3; 8.4 and later | The sets of 1.1.14, 1.2.14 and 1.3.15, plus exp_oe_tiptap ~0.1.19, the Tiptap based online editor for ezxmltext fields, switchable with the Online Editor. It needs PHP 8.0, so 1.0.x leaves it out. |
| 1.1.16, 1.2.16, 1.3.17 | 8.0; 8.1 to 8.3; 8.4 and later | The sets of 1.1.15, 1.2.15 and 1.3.16 with cjw_newsletter `~5.2.0`: queue delivery through expqueue, the newsletter on the GraphQL API with recorded sign-up consent, the AI assist through expai and layout editions with Exponential Layouts. Each release has a database update (`update/database/<engine>/5.x/`, run by `ext:cjw_newsletter:dbschema --update --apply`). 1.0.x stays on cjw_newsletter 4.2, the last line for PHP 7.4. |
| 1.1.17, 1.2.17, 1.3.18 | 8.0; 8.1 to 8.3; 8.4 and later | The sets of 1.1.16, 1.2.16 and 1.3.17 with Exponential Layouts 1.5: explayouts `~1.5.1` (translated layouts, layout services, block uuids), explayouts-core `~1.0.20`, explayouts-ui `~1.3.39`, explayouts-ui-api `~1.3.47` and sevenx-themes-media `~1.5.105`, the releases that belong together. explayouts 1.5 has a database update: `php extension/explayouts/bin/php/upgrade.php -s <siteaccess>` (xne 0.3.0.102 and later run it as an extension schema fix); until it has run, no layout is drawn. 1.0.x has no Exponential Layouts. |
| 1.3.20 | 8.4 and later | The set of 1.3.19 with `mcp/sdk` `^0.9 \|\| ^0.10`. The GraphQL bundle of Exponential Platform v5 (overblog/graphql-bundle 1.x) keeps phpdocumentor/reflection-docblock on 5.x, which mcp/sdk 0.10 cannot use, so a project with Exponential Platform v5 and the Exponential 6 kernel (Exponential Platform Nexus 1.3, Exponential Platform Legacy v5) resolves only with 0.9. Composer still installs 0.10 wherever it can. expmcp requires 0.10 itself and is never installed next to 0.9. tron runs on the SDK with 0.10 and on its own protocol layer with 0.9, and its CI runs the whole suite on both, on PHP 8.4 to 8.6. |
| 1.0.11, 1.1.19 | 7.4 (without support); 8.0 | The sets of 1.0.10 and 1.1.18 with the Twig releases of 2026-12-21, which carry the fixes of Twig 3.32.1 (CVE-2026-156285 to CVE-2026-156288): se7enxweb/twig `~3.11.7` on PHP 7.4 and `~2.16.7 \|\| ~3.19.4` on PHP 8.0. The forks replace twig/twig at their own version, so Composer still matches the upstream advisories against them; the root project lists them with the fork evidence (the kernel does). On PHP 8.1 and later the upstream twig/twig 3.32.1 resolves. |
| 1.0.12 | 7.4 (without support) | The set of 1.0.11 accepting se7enxweb/twig `~2.16.7 \|\| ~3.11.7`: 1.0.11 took only the 3.11 line, so PHP 7.4 projects on the Twig 2 line (Exponential Platform Legacy 2.5, Nexus 2.5) could not install the kernel. |
| 1.1.20, 1.2.19, 1.3.21 | 8.0; 8.1 to 8.3; 8.4 and later | The sets of 1.1.19, 1.2.18 and 1.3.20 with Exponential Layouts 1.6: explayouts `~1.6.0` (layout history, visibility and page cache settings of blocks), explayouts-core `~1.0.23`, explayouts-ui `~1.3.41`, explayouts-ui-api `~1.3.49` and sevenx-themes-media `~1.5.107`, the releases that belong together. explayouts 1.6 has a database update: `php extension/explayouts/bin/php/upgrade.php -s <siteaccess>`; until it has run, layouts are shown, edited and published as before. 1.0.x has no Exponential Layouts. |
| 1.1.21, 1.2.20, 1.3.22 | 8.0; 8.1 to 8.3; 8.4 and later | The sets of 1.1.20, 1.2.19 and 1.3.21 with Exponential Velocity `~0.0.5.0`. The earlier requirement, `~0.0.4.57`, ends before 0.0.5.0, so Composer would stay on the last 0.0.4 release without saying that there is a newer one. 1.0.x has no Exponential Velocity. |

The numbers are chosen to read in PHP order: a higher minor version always means a higher
PHP floor. Composer installs the highest version whose `php` requirement the running PHP meets
(1.0.3 rather than 1.0.2, 1.0.1 or 1.0.0 on PHP 7.4). The kernel names the lowest patch release of each line it
accepts, `~1.0.3 || ~1.1.4 || ~1.2.3 || ~1.3.3`, so a version that would allow older extension
releases than the kernel asks for, or leave out Twig (1.0.0 to 1.0.2, 1.1.0 to 1.1.2, 1.2.0 to 1.2.2, 1.3.0 to 1.3.2), or leave out Exponential Layouts on PHP 8.0 (1.1.0 to 1.1.3), is never installed.

### Twig

Since 1.0.3, 1.1.3, 1.2.3 and 1.3.3 the metapackage, not the kernel, requires Twig, because no
single Twig requirement installs on every PHP version with Composer's security blocking on:
upstream twig/twig up to 3.26 is affected by security advisories, and 3.27 and later need PHP 8.1.
On PHP 8.1 and later the metapackage requires twig/twig ^3.27. On PHP 7.4 and 8.0 it requires
se7enxweb/twig, the maintained Twig 3 line for those PHP versions, which provides the same
`Twig\` classes. The kernel itself must not require twig/twig: se7enxweb/twig replaces twig/twig,
so a twig/twig requirement would make Composer apply the twig/twig advisories to it.

Since 1.2.5 and 1.3.5 the requirement on PHP 8.1 and later is `twig/twig` `^3.27 || ~3.19.1`. A project
that requires se7enxweb/twig 3.19.1 itself (Exponential Platform Legacy 3.x does on every PHP version,
4.6.x allows it) meets it through the fork, which replaces twig/twig 3.19.1; nothing else can, because
upstream twig/twig 3.19 is blocked by its security advisories. Without such a project Composer still
chooses `twig/twig` 3.27 or later, the highest release that matches.

Since 1.0.5, 1.1.6, 1.2.6 and 1.3.6 every range also accepts Twig 2.16.5, the se7enxweb/twig release with the
2026 security fixes backported to the 2.x line. The 2.5 platforms (Symfony 3.4) require se7enxweb/twig ^2.16.5
themselves; Composer then installs Twig 2 for them and still chooses Twig 3 everywhere else, because it takes
the highest release the other requirements allow. The kernel's Twig template engine (`.twig` templates) needs
Twig 3.15 or later: with an older Twig the kernel switches that engine off and logs why, and the `.tpl` and
`.stpl` engines work as before.

### GraphQL

The metapackage does not require `webonyx/graphql-php`, on any PHP range, although the kernel's GraphQL
API runs on it (version 15, `^15.32.3`). The platforms the kernel is installed into bring a GraphQL
library of their own for their GraphQL bundle, which cannot be installed next to `webonyx/graphql-php`
15: Exponential Platform Legacy 3.x installs `ibexa/graphql-php` 0.13 on every PHP version from 8.0, and
4.6.x on PHP 7.4 installs `se7enxweb/graphql-php` 14.11. Both replace `webonyx/graphql-php`. Checked with
Composer 2.10.3, security blocking on, on 31 October 2026: with `webonyx/graphql-php` `^15.32.3` added to
this metapackage, 4.6.x on PHP 7.4 and 3.x on PHP 8.0 and 8.1 could not be resolved.

The kernel lists the library under `suggest` and `require-dev` instead: the kernel installed on its own
(`composer create-project`, or `composer install` in a checkout) installs it on every PHP version from
7.4 to 8.6, 4.6.x on PHP 8.0 and later and 5.x install version 15 themselves, and anywhere else
`composer require webonyx/graphql-php:^15.32.3` adds it. Without it, or with a platform's 0.13 or 14,
only the kernel's GraphQL API is unavailable, and says why (`./console exp:graphql:status`).

## What is not available on PHP 7.4

On PHP 7.4 Composer leaves out what cannot run there, and the kernel says so instead of failing:

- **Exponential Velocity** (the application server) needs PHP 8.0. `exp:velocity start`
  refuses with a message on 7.4; Apache or nginx with PHP-FPM, and the built-in `php`
  engine, work as before.
- **Exponential Layouts** (explayouts), the expsite packages and the media site theme need PHP 8.0.
- Two-factor authentication, sqliimport 2.x, expqueue, exp_adminui,
  exp_enhanced_link, expai, expchangeclass, ezownerchange 1.4 and the CJW theme packages
  declare PHP 8.0 and are not installed on PHP 7.4. xrowextract and sevenx_dse do not run on
  PHP 7.4 and are left out by 1.0.1 and later. ezodf is installed on PHP 7.4 from 1.0.2 (ezodf 7.0.4).
- Exponential Code (exp_code, exponential-editor-assets) and the Tiptap online editor (exp_oe_tiptap) need PHP 8.0;
  on PHP 7.4 rich text is edited with the Online Editor (ezoe) alone.

## Maintaining it

- Every version is a git tag and a GitHub release. **A published tag is permanent**: it is
  never moved, deleted or re-cut. A mistake is fixed by the next version.
- When an extension publishes a release that runs on an older PHP again, the version for
  that range gets a new patch release (for example 1.0.1) that requires it.
- When the kernel's own requirements change, the version for each range is released again
  with the same rules.
- Check what is already published before choosing a number:
  `git tag -l --sort=version:refname` and `gh release list`.

## License

GNU General Public License v2.0 (or any later version), like Exponential.

## Copyright

Copyright (C) 1998 - 2026 Exponential Foundation and 7x; All rights reserved.
