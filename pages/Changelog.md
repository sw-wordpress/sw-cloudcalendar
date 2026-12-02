# Changelog

## Unreleased

### Bugs

- Beim Aktualisieren einer Vorlage ohne visuelles Schema wird `schema_json` wieder als SQL-NULL gespeichert, nicht als leerer String.

### Other topics

- Keep the source-event pagination test deterministic when it runs in December.
- Update Vitest and its V8 coverage provider to 5.1.2 and resolve the critical cross-spawn advisory in the admin development dependency lockfile.
- Update the iCalendar parser and WordPress integration tests for Sabre VObject 5.
- Keep admin type checks and builds compatible with TypeScript 6, including browser key generation.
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
