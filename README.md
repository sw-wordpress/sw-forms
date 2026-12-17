# SW Forms for WordPress

Build a contact form or a multi-step job application by dragging fields into place. Get an email when someone submits the form and keep a searchable copy in WordPress.

**[Try the live demo](https://wp-demo.stefanwarnat.de/sw-forms/)** · **[Download the plugin ZIP](https://github.com/sw-wordpress/sw-forms/releases/latest)** · **[Installation](#install-sw-forms)** · **[User guide](https://sw-wordpress.github.io/sw-forms/)**

Free and open source (GPL-2.0-or-later) · WordPress 6.8+ · PHP 8.2+ · English and German

| [Contact form](https://wp-demo.stefanwarnat.de/sw-forms/contact-form/) | [Job application](https://wp-demo.stefanwarnat.de/sw-forms/job-application/) |
| :---: | :---: |
| [![Contact form with name, email, subject and message fields](docs/screenshots/contact-form.png)](https://wp-demo.stefanwarnat.de/sw-forms/contact-form/) | [![First of three application steps, with fields for personal details and a Next button](docs/screenshots/job-application.png)](https://wp-demo.stefanwarnat.de/sw-forms/job-application/) |

## Ask the right questions and follow up in WordPress

- **Show fields when they matter.** Ask for a phone number only when someone requests a callback. SW Forms checks the same conditions when the form is submitted.
- **Let visitors add another person.** Use a repeatable group so a family can register several people for an event in one submission.
- **Keep track of replies.** Search the inbox for a registration, correct a typo or export the guest list as a CSV file.

![Contact form in the WordPress builder, with draggable elements on the left, field layout in the middle and properties on the right](pages/public/screenshots/sw-forms-builder.png)

## A note from Stefan

I welcome all feedback, even if it’s just a label you found confusing. I enjoy working on [feature requests and bug reports](https://github.com/sw-wordpress/sw-forms/issues) and reviewing [pull requests](https://github.com/sw-wordpress/sw-forms/pulls). Please [report security issues privately](https://github.com/sw-wordpress/sw-forms/security/advisories/new).

## Install SW Forms

1. Open the [latest GitHub release](https://github.com/sw-wordpress/sw-forms/releases/latest). Under **Assets**, download the versioned plugin ZIP (for example, `sw-forms-1.0.1.zip`). GitHub’s **Source code** archives lack the built interface and required libraries.
2. In WordPress, go to **Plugins → Add New Plugin → Upload Plugin**, select the ZIP and click **Install Now**.
3. Click **Activate Plugin**, then open **SW Forms → Forms**.

## Publish your first contact form

1. Click **New form**, enter a name and click **Create and open builder**.
2. Drag two **Input** fields and a **Text area** from **Elements** onto the form. In **Properties**, label them Name, Email and Message. Set the second input’s type to email.

   ![SW Forms editor with the First name field selected and Required field enabled in the right sidebar](docs/screenshots/editor.png)

3. In **Notifications**, check the **To** address. In **Settings**, keep **Store entries** enabled and choose how long to keep submissions.
4. Use **Preview** to test validation without storing entries or sending notifications. Click **Save** to publish the form and check that it’s **Active** in the forms list.
5. Add the **SW Forms** block to a page, select your form and publish the page. You can also paste the shortcode from **Settings → Embed** into a Shortcode block.
6. Send a test message from the published page. Check **Show entries** in the forms list and the recipient’s email inbox separately.

## Help and documentation

- [Build a form](pages/building-forms.md) or [start from a template, import a form or restore a version](pages/templates-import.md).
- [Configure embedding and design](pages/configuration.md), [set up email and webhooks](pages/notifications-webhooks.md) or [manage entries and privacy](pages/entries-privacy.md).
- [Troubleshoot missing forms, mail and delivery delays](pages/troubleshooting.md) or [read the changelog](pages/Changelog.md).

## Technical details

*Open source by Stefan Warnat – free to use, free to change, better together.*

[![Release](https://img.shields.io/github/v/release/sw-wordpress/sw-forms?sort=semver)](https://github.com/sw-wordpress/sw-forms/releases)
[![CI](https://github.com/sw-wordpress/sw-forms/actions/workflows/tests.yml/badge.svg)](https://github.com/sw-wordpress/sw-forms/actions/workflows/tests.yml)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=sw-wordpress_sw-forms&metric=coverage)](https://sonarcloud.io/summary/overall?id=sw-wordpress_sw-forms)
[![SonarQube Issues](https://sonarcloud.io/api/project_badges/measure?project=sw-wordpress_sw-forms&metric=vulnerabilities)](https://sonarcloud.io/project/issues?id=sw-wordpress_sw-forms&impactSoftwareQualities=SECURITY&resolved=false)
![PHPStan level 8](https://img.shields.io/badge/phpstan%20level-8%20of%209-brightgreen?style=flat-square&logo=php)
![PHP 8.2+](https://img.shields.io/badge/PHP-8.2%2B-777bb4?style=flat-square&logo=php&logoColor=white)
![WordPress 6.8+](https://img.shields.io/badge/WordPress-6.8%2B-21759b?style=flat-square&logo=wordpress&logoColor=white)
[![License GPL-2.0-or-later](https://img.shields.io/badge/License-GPL--2.0--or--later-blue?style=flat-square)](https://www.gnu.org/licenses/gpl-2.0.html)

### Requirements and updates

PHP 8.2+ with fileinfo, JSON and OpenSSL, WordPress 6.8+ and MySQL or MariaDB. Test multisite setups separately. The plugin has no network-specific handling.

The built-in updater checks GitHub releases and verifies signed release metadata and the ZIP checksum. See [update configuration and trusted keys (German)](docs/GITHUB-UPDATES-BETRIEB.md).

### Configuration and embedding

Global settings are under **SW Forms → Settings** (IP address handling, sender address and name,
stylesheet, CAPTCHA keys, data removal). Per-form options are in the builder's **Settings** tab.

For form ID `3`, use `[sw_form id="3" title="yes"]` in a Shortcode block or `<?php echo swf_render_form( 3 ); ?>` in a theme template.

### Background tasks

WP-Cron deletes expired entries daily and checks every five minutes for stuck webhooks.
Webhooks are delivered by [Action Scheduler](https://actionscheduler.org/), which also runs via WP-Cron.
On sites with little traffic or with `DISABLE_WP_CRON`, run cron from the server, e.g.
`*/5 * * * * wp cron event run --due-now --path=/path/to/wordpress`.

### Integrations

- **WPML** — Visitor-facing form texts can be translated with WPML String Translation.
- **WPBakery Page Builder** — Adds an **SW Forms** element with form selection.
- **Webhooks** — Send selected submission data to another system with an HMAC signature and automatic retries.

### Development

Requirements: PHP 8.2+ with Composer, Node.js 18.18+ with npm; Docker for the release dependency isolation.

```sh
composer install
(cd apps/admin && npm ci && npm run build)             # admin app and frontend runtime

composer check                                         # PHPCS (core + WordPress), PHPStan, PHPUnit
WP_ROOT=/path/to/test-wordpress composer test:wp       # integration tests, disposable WordPress only
(cd apps/admin && npm run lint && npm run typecheck && npm run test:coverage)
bin/i18n.sh update && bin/i18n.sh compile && bin/i18n.sh check   # PHP translations
```

Every change needs tests; line coverage must stay above 80 % for PHP and JavaScript/TypeScript.
Details: [docs/testing.md](docs/testing.md); release build and SonarQube: [docs/release.md](docs/release.md);
full feature list: [docs/features.md](docs/features.md). The GitHub release workflow builds the ZIP.

For custom integrations, see the [form schema](docs/schema.md), [extension guide](docs/extending.md), [hooks](docs/hooks.md) and [REST API](docs/rest-api.md). See [documentation maintenance](pages/README.md) for the user guide build and GitHub Pages deployment.

### Contributing

This plugin was implemented with AI assistance. Read the [sw-wordpress manifest](https://github.com/sw-wordpress/.github/blob/main/profile/README.md) for the background. AI agents must follow the [project rules](AGENTS.md). See the [current status](TODO.md) and [roadmap](docs/roadmap.md).

## Security and privacy

- **Spam protection.** A honeypot, minimum completion time and rate limits work on cached pages. SW Forms also uses WP Armour’s honeypot when active. Optional Cloudflare Turnstile or hCaptcha loads the provider’s script.
- **Storage.** Choose a keyed IP hash or no stored IP information for entries. A retention period of `0` keeps entries indefinitely. Background webhooks can temporarily store submissions even with **Store entries** off.
- **External copies.** Email providers and webhook recipients receive the data you configure. Deleting entries in WordPress leaves those copies intact.
- **Personal data.** WordPress privacy tools can export and erase entries matched by email fields. Handle entries without a matching email field manually.

Deactivating keeps all forms, entries and settings and only stops scheduled tasks. Deleting the plugin
removes forms, entries, uploaded files, tables, capabilities and settings only if
**Delete all forms and entries when the plugin is deleted** is enabled under **SW Forms → Settings**.

## License

[GPL-2.0-or-later](https://www.gnu.org/licenses/gpl-2.0.html) — see [LICENSE](LICENSE).

Bundled third-party components (license texts: Tom Select in `licenses/`, Action Scheduler in
`libraries/action-scheduler/` of the release build):

- [Action Scheduler](https://github.com/woocommerce/action-scheduler) — GPL-3.0-or-later
- [Tom Select](https://github.com/orchidjs/tom-select) — Apache-2.0
- [Vue](https://github.com/vuejs/core), [Vue Router](https://github.com/vuejs/router), [Pinia](https://github.com/vuejs/pinia) — MIT
- [Vue I18n](https://github.com/intlify/vue-i18n) — MIT
- [Quasar](https://github.com/quasarframework/quasar) — MIT
- [SortableJS](https://github.com/SortableJS/Sortable) — MIT
- [Material Icons](https://github.com/google/material-design-icons) (via @quasar/extras) — Apache-2.0
- [Inter](https://github.com/rsms/inter) font (via @fontsource-variable/inter) — OFL-1.1
