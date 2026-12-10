# Changelog

All notable changes to `local_securitytxt` are documented here.

## 1.2.0 - 2026-12-10

The plugin code is functionally unchanged from 1.1.3. Tested on Moodle 4.5 LTS, 5.1, 5.2, 5.3
and Moodle Workplace 4.5, 5.1 and 5.3.

### Added

- A marketplace icon for the plugin listing. It is not part of the plugin itself and is excluded
  from the release zip.

### Changed

- The supported Moodle range now runs through 5.3 (`$plugin->supported = [405, 503]`).
- The plugin now lives in the repository root instead of `local/securitytxt/`. If you install from
  git, clone the repository straight into `local/securitytxt` of your Moodle directory.
- Project documents (specs, plans, agent instructions) are no longer in the repository; it now
  contains only the plugin, README, LICENSE and CHANGELOG.
- A `.gitattributes` file keeps CI configuration, git metadata and the marketplace icon out of the
  release zip.
- The tests declare their coverage and data providers as PHPUnit attributes next to the existing
  doc-comment tags, so they run without deprecations on PHPUnit 11 (Moodle 5.x) and still work on
  PHPUnit 9.6 (Moodle 4.5).

### Fixed

- Tests only: the expiry-date tests built their dates in the local timezone while the plugin
  computes in UTC, so some of them failed between 16:00 and 24:00 UTC (Moodle PHPUnit runs in
  Australia/Perth). They now use `gmdate`.
- Tests only: the settings tests now log in as administrator, because Moodle Workplace filters the
  admin settings per tenant and the settings page was empty without a user.

## 1.1.3 - 2026-09-30

Documentation only; the plugin code is unchanged from 1.1.2.

### Added

- An administrator guide (`docs/administrator-guide.md`) with the tasks for publishing a security.txt,
  forwarding to an existing one, checking the result and extending the expiry date.
- A support section in the README with the common causes of a 404, a stale cache, a rejected mode
  switch and missing expiry notifications.

## 1.1.2 - 2026-09-25

Documentation only; the plugin code is unchanged from 1.1.1.

### Fixed

- The Apache rewrite rule in the README was offered for ".htaccess or vhost", but placed directly in
  a `<VirtualHost>` it never matched, because there the path includes its leading slash, so
  `/.well-known/security.txt` kept returning 404. The README now gives the `.htaccess`/`<Directory>`
  form and the `<VirtualHost>` form separately, and notes that `mod_rewrite` must be enabled.

## 1.1.1 - 2026-09-25

### Fixed

- Switching between the two publication methods is now checked as a whole. Choosing "Redirect"
  with an empty, non-https or self-referencing address used to store the mode anyway, which took the
  public `security.txt` offline (HTTP 404) until the address was corrected. The mode now only
  changes when the settings the new mode needs are valid in the same save; otherwise the current
  `security.txt` stays online and the page says why. The same applies when switching back to the
  fields with Contact or Expires still empty.
- The check against redirecting to this site's own `security.txt` compared addresses as text, so
  `https://site:443/.well-known/security.txt`, an encoded character in the path or extra path after
  the plugin script slipped through and caused a redirect loop. Addresses are now compared as
  normalised host, port and path, both when saving and when serving, so an own address set from the
  command line or `$CFG->forced_plugin_settings` is not used either.

## 1.1.0 - 2026-09-24

### Added

- A choice at the top of the settings page between filling in the fields and redirecting to a
  `security.txt` the organisation already publishes elsewhere, for example a centrally managed or
  digitally signed file. In redirect mode the endpoint answers with an HTTP 302 to that address, so
  the file reaches the visitor unchanged; the fields are hidden, not required and not served, and the
  expiry notification is skipped because the organisation maintains Expires in its own file. Stored
  field values are kept, so switching back needs no retyping. Existing sites keep the fields mode.

## 1.0.1 - 2026-09-21

Independently reviewed and functionally tested; no open findings.

### Added

- Dutch translation of every interface string.
- An "Uitvoer testen" block on the settings page with two links, one to the plugin's own script and
  one to the real `/.well-known/security.txt` address, so an administrator can see for themselves
  whether the web server routing is in place.
- A `LICENSE` file with the full GPL v3 text, alongside the per-file boilerplate headers.

### Fixed

- `$plugin->supported` declared the supported Moodle versions as a list instead of the two-number
  range Moodle expects, which made `all_plugins_ok()` throw for every plugin on the site.
- Installing or upgrading logged a debugging notice for Contact and Expires, because both fields
  offered an empty default that their own validation then refused. Neither field has a default now.
- A line break inside Encryption, Preferred-Languages, Canonical or Policy added an extra field to
  the served file. Such a value is now collapsed onto its own line.

## 1.0.0 - 2026-09-16

First stable release. Functionally identical to 1.0.0-rc1.

## 1.0.0-rc1 - 2026-09-16

First release candidate. Feature-complete with the full automated test suite passing; awaiting the independent review and functional test before it is marked stable.

### Added

- Settings page under Site administration > Security with the RFC 9116 fields: Contact, Expires, Encryption, Preferred-Languages, Canonical and Policy.
- Public `wellknown.php` endpoint serving the file as `text/plain` with CRLF line endings, without a Moodle session, and HTTP 404 while the plugin is unconfigured.
- Validation refusing an empty or whitespace-only Contact, a missing Expires and an Expires date in the past.
- Automatic Canonical suggestion based on the site address, which never overwrites a value the administrator set.
- Daily scheduled task warning site administrators 30 days before the expiry date and once after it passes, through the Moodle notification bell.
- Capability `local/securitytxt:manage`, granted to the Manager role by default.
