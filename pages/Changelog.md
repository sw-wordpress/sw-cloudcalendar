# Changelog

## 1.0.1 — 2026-12-13

### Bugs

- Store `schema_json` as SQL NULL, rather than an empty string, when updating a template without a visual schema.
- Handle missing iCalendar dates and invalid optional timestamps with Sabre VObject 5, and stop recurrence expansion when the iterator has no current date.

### Other topics

- Upgrade the iCalendar dependency to Sabre VObject 5 and align the parser, static-analysis stubs and WordPress integration tests.
- Update admin runtime dependencies, PHP development tools and CI tooling; keep admin type checks and browser key generation compatible with TypeScript 6.
- Update Vitest and its V8 coverage provider to 5.1.2, resolve the critical cross-spawn advisory in the admin development dependency lockfile, and make the source-event pagination test independent of the current month.
- Add the English user guide, a real initial-state Views screenshot, searchable documentation site, documentation build/deployment workflow and maintenance instructions; exclude documentation from release packages.

Historical entries below summarise published [GitHub release notes](https://github.com/sw-wordpress/sw-cloudcalendar/releases), not an inferred history of current features. Releases 1.0.0 and 0.8.0 have no release-note body and therefore no invented entries here.

## 0.7.0 — 2026-11-08

### Feature

- Add the Date Badge List preset and document template CSS variables.

### Other topics

- Address static-analysis findings and require automated-review follow-up for changes.

Source: [0.7.0 release notes](https://github.com/sw-wordpress/sw-cloudcalendar/releases/tag/0.7.0).

## 0.6.2 — 2026-11-03

### Feature

- Configure a primary colour per view and templates per display mode.

### Other topics

- Measure performance with 2,000 monthly events and report results in pull requests.

Source: [0.6.2 release notes](https://github.com/sw-wordpress/sw-cloudcalendar/releases/tag/0.6.2).

## 0.6.1 — 2026-11-02

### Other topics

- Improve the event user interface.

Source: [0.6.1 release notes](https://github.com/sw-wordpress/sw-cloudcalendar/releases/tag/0.6.1).

## 0.6.0 — 2026-11-02

### Feature

- Add local plugin sources and shared calendar views.

### Other topics

- Expand automated testing, browser checks, coverage reporting and static analysis; update dependencies and build tooling.

Source: [0.6.0 release notes](https://github.com/sw-wordpress/sw-cloudcalendar/releases/tag/0.6.0).
