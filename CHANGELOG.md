# Changelog

All notable changes to `NotTodayHoney` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/).

## v0.2.0 - 2026-12-07

### What's Changed

#### Added

- PHP 8.6 support (tested with Laravel 13) (#34)
- Laravel 13 is now covered by CI (#34)

#### Chores

- Bump dev dependencies to latest minors (Larastan, Pint, Rector, PHPStan plugins, Testbench); Pest 5 used on PHP 8.6 (#34)
- Run PHPStan on PHP 8.6; bump `shivammathur/setup-php` to 2.40.0 (#34)

**Full Changelog**: https://github.com/Vinksyunit/NotTodayHoney/compare/v0.1.3...v0.2.0

## v0.1.3 - 2026-06-28

### What's Changed

#### Fixed

- Login traps no longer return **HTTP 500** when a submission contains a non-string credential — array-style fields (`log[]=x`) or JSON `null` values. Such input is now normalized to a string and treated as a failed login (never accepted) instead of throwing a `TypeError` under `declare(strict_types=1)`. Affects all three login traps (WordPress, phpMyAdmin, Generic Admin) via the shared `HandlesTrapBehavior` trait. (#27)

#### Documentation

- Generate sitemap for Google Search Console (#26)
- Add Google Search Console verification file (#22)
- Add NotTodayHoney logo stickers (#19) and Starkado sponsor logo (#18)
- Fix misleading listener registration examples (#17)

#### Chores

- Add Cloudflare analytics (#23)
- Enhance CI/CD security and dependency management (#21)
- Bump github-actions group dependencies (#25) and `dependabot/fetch-metadata` 3.0.0 → 3.1.0 (#20)

**Full Changelog**: https://github.com/Vinksyunit/NotTodayHoney/compare/v0.1.2...v0.1.3

## v0.1.2 - 2026-04-16

### What's Changed

#### Added

- Whitelisted IPs now dispatch `AttackerProbingEvent` / `AttackerIntrusionAttemptEvent` / `AttackerAttackingEvent` with `isTest() === true`, without blocking or persisting a detection record (#15)
- `AttackerAlertEvent` contract now includes `isTest(): bool`

#### Fixed

- The documented `isTest()` escape hatch on `AttackerAlertEvent` was never implemented — whitelisted IPs never dispatched events at all (#15)

#### Documentation

- Upgraded VitePress to 1.6.4 with associated dependency updates

**Full Changelog**: https://github.com/Vinksyunit/NotTodayHoney/compare/v0.1.1...v0.1.2

## v0.1.1 - 2026-04-15

### Added

- Laravel Boost AI guidelines and skill (#14)

### Changed

- Upgraded PHPStan CI workflow to PHP 8.4
- Added `declare(strict_types=1)` to test files
- Updated `orchestra/testbench` dev requirement to `^11.1` (#13)

### Fixed

- Documentation: added missing migration publishing step to the installation guide

### Dependencies

- Bump `ramsey/composer-install` from 3 to 4 (#7)
- Bump `actions/setup-node` from 4 to 6 (#9)
- Bump `actions/checkout` from 4 to 6 (#11)
- Bump `dependabot/fetch-metadata` from 2.4.0 to 3.0.0 (#10)

## v0.1.0 - Initial Release - 2026-04-14

### 🎉 Initial Release

First public release of **NotTodayHoney** — a Laravel honeypot package that detects and blocks malicious bots and attackers.

#### Added

- **Honeypot traps**: WordPress wp-login, phpMyAdmin, and Generic admin panel
- **HTTP fingerprinting**: WP REST API users endpoint, vulnerable plugin readme.txt, phpMyAdmin session cookies
- **3-level alert system** (Probing, Intrusion Attempt, Attacking) with configurable thresholds and block durations
- **Laravel events**: `ProbeEvent`, `IntrusionAttemptEvent`, `AttackingEvent`, `TrapCampaignDetectedEvent`
- **Leaked credential detection** via truncated SHA256 comparison
- **`nottodayhoney.block` middleware** for IP blocking
- **Per-IP and global rate limiting** with campaign detection
- **Timing normalization** (Timebox-based minimum response time)
- **Artisan commands**: `honey:hash-password` and `honey:generate-salt`
- **IP whitelist support**
- **VitePress documentation site** with guides

#### Fixed

- Whitelisted IPs bypass rate limiting
- `TrapCampaignDetectedEvent` dispatched only on first global limit breach

## 0.1.0 - 2026-04-14

### Added

- Honeypot traps: WordPress wp-login, phpMyAdmin, and Generic admin panel
- HTTP fingerprinting (WP REST API users endpoint, vulnerable plugin readme.txt, phpMyAdmin session cookies)
- 3-level alert system (Probing, Intrusion Attempt, Attacking) with configurable thresholds and block durations
- Laravel events: `ProbeEvent`, `IntrusionAttemptEvent`, `AttackingEvent`, `TrapCampaignDetectedEvent`
- Leaked credential detection via truncated SHA256 comparison
- `nottodayhoney.block` middleware for IP blocking
- Per-IP and global rate limiting with campaign detection
- Timing normalization (Timebox-based minimum response time)
- `honey:hash-password` and `honey:generate-salt` Artisan commands
- IP whitelist support
- VitePress documentation site with guides

### Fixed

- Whitelisted IPs bypass rate limiting
- `TrapCampaignDetectedEvent` dispatched only on first global limit breach
