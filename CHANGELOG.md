# Changelog

Notable changes for each release are listed here.

## [1.5.1] - 2026-12-09

- Qualify Omarchy theme colors in QML for Qt 6.12 compatibility.
- Refresh the dashboard preview.

## [1.1.5] - 2026-12-09

- Skip duplicate storage probes while an earlier `df` is still running for the same mount, and retry once it exits.

## [1.1.4] - 2026-11-23

- Prefer Apple SMC fan inputs exposed by ACPI `APP0001:00`; fall back to any hwmon `fan*_input` sensor.

## [1.1.3] - 2026-11-10

- Bound the full collector to five seconds plus SIGKILL grace; kill stuck descendants, clear stale metrics, and retry on the next poll.

## [1.1.2] - 2026-11-10

- Kill storage queries that ignore SIGTERM so they cannot block metric refreshes.

## [1.1.1] - 2026-11-04

- Use `coretemp`, `k10temp`, then `zenpower` as CPU-temperature sources; keep additional hwmon readings in the dropdown and note when the 16-sensor limit truncates the list.
- Keep the hover summary stable while hovered; hover again to refresh its snapshot.
- Use the popup foreground for the dashboard CPU severity color while preserving the bar's own foreground.
- Keep the Metrics header shared across views; show plugin version beside Help & links in About.

## [1.1.0] - 2026-10-13

- Add an About page with plugin version and project links.
- Add English and Spanish translations with a persistent System / English / Español selector.
- Keep version out of the metrics hero.
- Reserve bar-widget width for three-digit CPU percentages to prevent layout shifts.
- Keep the product name `System Info` unchanged in both locales.

## [1.0.0] - 2026-10-06

Initial release.

- Add a CPU-percentage bar widget with threshold colors and a four-metric hover summary.
- Add a click-open system dashboard with per-core CPU, memory, mounted storage, temperature, and fan readings.
- Add a button to open or focus `btop`.
- Handle unavailable sensors and failed or slow storage queries without showing stale readings.
