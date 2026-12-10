# Changelog

Console releases, newest first. Generated from `RELEASES.json` by
`tools/gen-changelog.py` -- edit the notes there, not here.

## 1.0.38 (Tisza) — 2026-12-10
`feature`

Per-account outbound sending limit (default 100 recipients/hour), and a new Login protection card on the Postfix tab: login on port 25 can be turned off, addresses that keep guessing passwords are blocked over a week-long window, accounts that never send can be made receive-only, and an email alert is sent on a suspected break-in, a targeted account or a sending-limit hit. Turn the features on from the card.

## 1.0.37 (Tisza) — 2026-11-26
`fix`

Fix: a community spam rule could reject legitimate mail on its own. Each community rule is capped at 5 points, but a rule scored again for every match, so mail carrying several .htm attachments (Outlook adds them as "Unnamed attachment (NNN).htm") reached 20 points and was rejected. Each community rule now counts at most once per message; this takes effect at the next daily rule sync after updating. Also: hovering a ham row in the Archive no longer turns it the same colour as spam.

## 1.0.36 (Tisza) — 2026-11-04
`feature`

Visual polish of the console, no behaviour change. Labels are sentence case instead of spaced capitals, headings use lighter weights and fewer font sizes, the active sidebar item and the rspamd-learning badge are quieter, and disk/memory bars stay neutral until 70%. Numbers and percentages now use the console language's format everywhere (for example 355 841 and 28,93% in Hungarian), and feed tiles show the full date.

## 1.0.35 (Tisza) — 2026-10-31
`security` · **requires a full installer run**

Installer-side fix, AlmaLinux/Rocky/RHEL only. With the stock ClamAV packaging, rspamd could not reach the clamd socket: the socket directory is 0710 clamscan:virusgroup and rspamd is not in that group, so rspamd tags every message CLAM_VIRUS_FAIL and mail is not virus-scanned, while every service reports active. The installer now sets the socket group to mtagroup (mode 660) and replaces the package's tmpfiles entry for /run/clamd.scan, and the final verify step checks that rspamd can reach the socket. Ubuntu is not affected. No console code changed. To pick it up on an existing EL host, delete /var/lib/ilexa-install/state/35-clamav.done and /var/lib/ilexa-install/state/99-verify.done, then run deploy.sh --only 35-clamav --only 99-verify --answers <your answers file>.

## 1.0.34 (Tisza) — 2026-10-18
`security` · **requires a full installer run**

Security fix: a one-click update can no longer skip a release that requires the installer. Only the target release was checked, so updating from 1.0.31 to a later release would have silently missed the installer-side fixes in 1.0.32 and 1.0.33. The dashboard's "needs installer" flag now considers the releases in between too. Includes the 1.0.33 security fix. Requires the installer.

## 1.0.33 (Tisza) — 2026-10-18
`security` · **requires a full installer run**

Security fix: jobs that run as root (language-classifier report, archive indexer and retention) now log to root-owned /var/log/ilexa instead of the web user's log directory, so the web user can no longer redirect a root write into another file through a symlink. This also ends a weekly logrotate failure. Requires the installer: re-run modules 41-hu-classify, 55-ilexa and 57-archive.

## 1.0.32 (Tisza) — 2026-10-16
`fix` · **requires a full installer run**

Installer-side fix. Forwarded mail whose rewritten (SRS) sender address is longer than 100 characters, typical of newsletter bounce addresses, was refused by T-Online (t-email.hu) with a misleading "Domain has no MXes" error, retried for five days and expired. Such senders are now rewritten to postmaster at the SRS domain as the mail leaves the server. No console code changed. To pick it up on an existing host, re-run the SRS step: delete /var/lib/ilexa-install/state/22-srs.done, then run deploy.sh --only 22-srs --answers <your answers file>.

## 1.0.31 (Tisza) — 2026-10-16
`security`

Security release: also carries the 1.0.30 Postfix network-card relay guard for hosts that have not applied it. The security-release alert email is now actually sent. Under the update checker C locale the mail program refused the non-ASCII text of the message, so no alert was ever delivered while the console recorded each one as sent. It now sends under a UTF-8 locale, falls back to sendmail with a declared charset, and records an alert as sent only when sending succeeded, retrying on the next check otherwise.

## 1.0.30 (Tisza) — 2026-10-16
`security`

Security release. The Postfix network card can no longer open a relay: mynetworks refuses public ranges broader than /16 (IPv6: /48) and more than one /16 of public ranges in total, and relay_domains accepts only domain names and $mydestination (no top-level domains, static:all or line breaks). Both the console and its helper check it. The card can now also save the installer IPv6 default ([::1]/128).

## 1.0.29 (Tisza) — 2026-10-14
`security`

Security and usability release. Saving a Postfix restriction chain can no longer leave the server without relay protection: both the console and its helper refuse it. Every release now asks first and names the message, and the message viewer lists attachments (details only, dangerous types flagged). The Admin and System pages are one Settings page with group tabs and a search box, the audit log is its own page again, the Overview gains a "Needs attention" card, and there are many keyboard, contrast and screen-reader fixes.

## 1.0.28 (Tisza) — 2026-09-30
`fix`

The nightly database backup script now arrives by console update too. Until now it was written out by an installer module, so every fix to it — including 1.0.27's truncated-dump fix — needed a full installer run. No behaviour change in this release: the script is the same, only its delivery path changes, and the old path keeps working.

## 1.0.27 (Tisza) — 2026-09-30
`security` · **requires a full installer run**

Database backup fix. On hosts with no off-host target (BACKUP_TARGET) no backup was being taken at all — the job exited early — and a truncated dump was shipped and logged as verified, because a short dump is still a valid gzip file, so nothing reported the failure. A verified local copy is now always kept (30 days, root-only), dumps are checked by content, and failures are emailed. Installer-side: re-run the installer to pick this up.

## 1.0.26 (Tisza) — 2026-09-29
`fix` · **requires a full installer run**

Installer-side fixes. Forwarded mail now passes SPF (SRS), and mail from bulk providers — Amazon SES, Mailchimp, Brevo and others — is no longer held up by greylisting; for Brevo it was not a delay but an outright block. No console code changed, so re-run the installer to pick these up.

## 1.0.25 (Tisza) — 2026-09-11
`security`

A firewalld reload no longer silently disarms every active Fail2Ban ban.

## 1.0.24 (Duna) — 2026-09-05
`fix`

Housekeeping release: the app bundle no longer carries internal development scratch, which was half its file count and was unpacked on every host. No credentials were ever exposed. Includes 1.0.23s English-default fix.

## 1.0.23 (Duna) — 2026-09-05
`fix`

A console that has never had a language chosen now starts in English instead of Hungarian; hosts with an explicit choice already on disk are unaffected. This release also carries the installer work behind AlmaLinux 10 support — 12 fixes, and a wizard that now completes end-to-end on EL10.

## 1.0.22 (Duna) — 2026-09-01
`feature`

The explanation header on the Archive, Reported spam, Blocklist and Allowlist pages is now collapsible and closed by default, matching the other pages. On an English console, 49 strings that still rendered in Hungarian are fixed -- including the column headers shown on narrow screens, the audit CSV export header, and the sign-in risk reasons, which had no English at all.

## 1.0.21 (Duna) — 2026-09-01
`feature`

The long explanation at the top of the IOC and Campaigns pages is now collapsible and closed by default, matching the sections on the System and Admin pages. Both pages now open on their actual content, with the explanation still one click away.

## 1.0.20 (Duna) — 2026-09-01
`feature`

The Admin page cards are now collapsible, matching the System page: everything is closed on a fresh visit, and saving a setting reopens the card you were working in instead of dumping you at the top.

## 1.0.19 (Duna) — 2026-08-31
`fix`

Fixes the DNSBL count on the "Blocked mail" card: warn-only (warn_if_reject) events were counted as blocks, substantially inflating the 7-day DNSBL figure. The per-list DNSBL breakdown is removed -- the log names whichever list replied first, not which ones actually matched.

## 1.0.18 (Duna) — 2026-08-27
`security` · **requires a full installer run**

Email exposure: multi-provider (XposedOrNot+LeakCheck+HudsonRock) hourly mailbox sweep on a shared on-disk API budget; spam@/ham@ now require an authenticated sender that is a real mailbox (Bayes-poisoning path closed); switchable postgrey greylisting; dashboard per-source markers. The report gate, postgrey and the hourly cron need the installer (--only 20-postfix 21-greylist 58-report-learn). Enable the sweep providers on the System tab.

## 1.0.14 (Duna) — 2026-08-27
`fix`

A security release now also sends an email notice, not just a red tile.

## 1.0.13 (Duna) — 2026-08-26
`fix`

The release tarball source can be overridden for testing.

## 1.0.12 (Duna) — 2026-08-26
`fix`

The Blocked mail card now counts virus rejections again.

## 1.0.11 (Duna) — 2026-08-26
`feature`

The Blocked mail and Data-breach cards are now collapsed by default.

## 1.0.10 (Duna) — 2026-08-26
`fix`

The version row now acts in place: check/install no longer jump to the System page, and checking no longer blanks the version state.

## 1.0.9 (Duna) — 2026-08-26
`feature`

The ilexa version row is now clickable — check and install from it; the separate update card is gone.

## 1.0.8 (Duna) — 2026-08-26
`feature`

The installed ilexa version now appears in the System-info panel, colour-coded.

## 1.0.7 (Duna) — 2026-08-25
`fix`

More reliable updates: the sqlite snapshot waits out concurrent writes, and the version tile is correct immediately after an update.

## 1.0.6 (Duna) — 2026-08-25
`fix`

Automatically retry transient CDN failures when fetching and verifying the release manifest.

## 1.0.5 (Duna) — 2026-08-25
`fix`

Fix the version tile going blank after an update; failed attempts no longer report a rollback that never happened.

## 1.0.4 (Duna) — 2026-08-25
`fix`

Fix the version status tile going blank right after a successful update.

## 1.0.3 (Duna) — 2026-08-25
`fix`

Fix audit-log duplication when applying an update (update-run.json ownership).

## 1.0.2 (Duna) — 2026-08-25
`fix`

Fix: three bugs found in the update-apply pipeline's own first rehearsal, resolved.

## 1.0.1 (Duna) — 2026-08-25
`fix`

Fix: check-views.php now catches diagnostics from bootstrap.php's own top-level code too.

## 1.0.0 (Duna) — 2026-08-25
`feature`

Baseline release: version display, update checking, database migration framework.

<!-- generated-from-releases-json: do not edit above this line -->

# Installer changes

The installer is not separately versioned — it ships with whatever console
release it carries — so notable changes are dated here. Hand-written; the
generator never touches anything below the marker above.

## 2026-09-05 — AlmaLinux 10 support

First real EL10 install (AlmaLinux 10.1). Eight fixes; the platform is now
real-host-verified, with one caveat that needs an operator decision.

- **rspamd cannot be GPG-verified on EL10.** Upstream's key self-signs with
  SHA-1, `rpm-sequoia` rejects it, and EL10 ships no `SHA1.pmod`. The installer
  now fails with that explanation instead of a bare dnf error; the new
  `RSPAMD_ALLOW_UNSIGNED=yes` answer opts in, disabling `gpgcheck` for the
  rspamd repo only and reporting it in the review summary.
- **Postfix lookup tables follow the platform.** `postfix_map_type()` asks
  `postconf -m`, so EL10 gets `lmdb:` where EL9 gets `hash:`. Berkeley DB is
  gone from EL10 and no `postfix-hash` package exists.
- **`opendkim-genkey` moved to `opendkim-tools`** — installed by capability
  check. Without it no DKIM keys were generated at all.
- **DKIM tables get explicit ownership and mode.** EL10's root umask of 027
  made them unreadable by the opendkim user; EL9's 022 had made them work by
  accident.
- **`php-imap` is optional now** (`pkg_install_optional()`). It does not exist
  on EL10 and one missing name failed the whole transaction.
- **PostfixAdmin 4.0.1 → 4.0.5.** Composer 2.10 blocks packages carrying
  security advisories; 4.0.1 pinned `spomky-labs/otphp ^10.0`, all of which are
  flagged, so `vendor/` was never built and everything downstream of it failed.
  Not EL10-specific — any platform hits this once Composer ≥2.10 arrives.
- **fail2ban's `recidive` jail** reads a log that does not exist on a fresh
  host; it is now pre-created, since fail2ban refuses to start without it.
- **`50-web` logs composer and `upgrade.php` failures** instead of discarding
  them.

## 2026-09-04 — wizard by default

- `install.sh` with no `--fqdn` now hands over to the interactive wizard
  instead of installing unattended from a generated answers file. `--fqdn`
  keeps the old behaviour exactly; `--wizard` forces the interactive path.
- `save_answers()` quotes values. An unquoted `GEOBLOCK_COUNTRIES="ru cn br kr"`
  came back as `ru` on re-read and executed the rest as a command.
- `deploy.sh --help` no longer prints two lines of the script's own source.
- 21 screenshots added under `docs/screenshots/`, indexed in
  `docs/SCREENSHOTS.md`.
