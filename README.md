# Breath Tracker

A privacy-first, passive breathing logger. Record the timing of your own breathing without a prescribed rhythm, external sensors, or a backend.

**Web app:** https://malcont.github.io/breath-tracker/ (requires GitHub Pages to be enabled).

## Usage

- Press **Space** or **I**, or tap **Inhale starts**, at each inhale onset.
- Optionally press **E** or tap **Exhale starts** at exhale onset.
- Stop & save to finish; undo an accidental marker if needed.
- View, download or share current and historical records.

## Measurement methodology

Raw observations are manually labelled input events, monotonic elapsed milliseconds and UTC wall-clock timestamps. Successive inhale markers define an interval. Estimated BPM = 60 × completed intervals / total completed interval duration in seconds. No estimate is available before two inhale markers. Phase intervals are calculated only when exactly one exhale marker occurs between successive inhales. Holds cannot be distinguished from phase intervals. Missed or extra taps affect estimates. Unfinished intervals are excluded. This is not a medical device or an airflow sensor; lower BPM is not necessarily better.

## Pace interpretation

The estimated mean rate is classified using unrounded values: below 3/min (very slow), 3 to below 5 (below research reference), 5–6 (research reference band), above 6 to below 12 (below adult resting reference), 12–20 (adult resting reference), and above 20 (above resting reference). These are descriptive application categories, not diagnostic thresholds or performance rankings. The 5–6/min reference is motivated by slow-breathing and cardiovascular-resonance research; individual resonance requires physiological measurements. Manual timing cannot measure ventilation, oxygenation, CO₂, pH, HRV, autonomic activity, perfusion or health benefits. Breathe comfortably, without forcing a slower pace.

## Local archive and migration

Browser localStorage provides automatic saving. Download session saves an individual timestamped JSON file. Upload sessions accepts multiple JSON files and original cycle CSV exports; Import folder accepts a local directory in compatible browsers. The first tracker also exported a legacy JSON object containing session metadata and completed cycles; both original formats are supported. Legacy imports reconstruct relative marker times from recorded durations and elapsed times, label the session as legacy, and leave unrecorded UTC marker times blank. Original HTML application files do not contain saved measurements. Backup all JSON exports the entire collection. Imports validate raw events and detect duplicate session IDs; conflicting records are not silently overwritten. Statistics are recalculated from raw timestamps. Keep your archive in a local folder and back it up regularly. Browser storage is origin-specific and is not synchronized between devices. To migrate from the offline HTML version, export its JSON backup and import it into the hosted version.

## Sharing

Select Share for any record with a completed interval. The app produces a compact visual text summary with estimated rate, mean interval, interval count, completed duration, descriptive pace category and a record address. Dates and raw timestamps are omitted. The address contains only the completed interval count and total duration; both older URL formats remain supported. Recipients see a read-only summary and contextual pace interpretation. Results are self-reported and URL parameters are editable.

X and LinkedIn receive the complete text as a single caption. LinkedIn prefilling is unofficial and may be unreliable; its button also attempts to write the caption to the clipboard, never to read it. Facebook and Instagram require manually pasting the caption. No automatic publishing is offered. Social previews may be generic.

## Privacy

The static application does not send session data to GitHub or a remote database. Imports are processed in the browser. Sharing explicitly opens third-party sites; their own privacy policies apply. Do not commit personal record JSON files to this public repository. Opening or sharing a record address may disclose its two numerical parameters to web infrastructure and social platforms. The private history remains local.

## Deployment

No build step, dependencies or API keys. Open index.html locally, or enable GitHub Pages in Settings → Pages → Deploy from a branch → main → / (root). The website is served over HTTPS. Offline availability of the hosted website is not guaranteed; the downloaded HTML runs offline.

## Project status

Single-file implementation. Session archive and sharing features are available; Public query-parameter session summaries are available. PWA installation, cross-device synchronization and session-specific social crawler preview images are not implemented.
