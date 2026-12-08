# Breath Tracker

A privacy-first, passive breathing logger. Record the timing of your own breathing without a prescribed rhythm, external sensors, or a backend.

**Web app:** https://malcont.github.io/breath-tracker/ (requires GitHub Pages to be enabled).

## Usage

- Press **Space** or **I**, or tap **Inhale starts**, at each inhale onset.
- Optionally press **E** or tap **Exhale starts** at exhale onset.
- Stop & save to finish; undo an accidental marker if needed.
- View, download or share current and historical sessions.

## Measurement methodology

Raw observations are manually labelled input events, monotonic elapsed milliseconds and UTC wall-clock timestamps. Successive inhale markers define an interval. Estimated BPM = 60 × completed intervals / total completed interval duration in seconds. No estimate is available before two inhale markers. Phase intervals are calculated only when exactly one exhale marker occurs between successive inhales. Holds cannot be distinguished from phase intervals. Missed or extra taps affect estimates. Unfinished intervals are excluded. This is not a medical device or an airflow sensor; lower BPM is not necessarily better.

## Local archive and migration

Browser localStorage provides automatic saving. Download session saves an individual timestamped JSON file. Upload sessions accepts multiple JSON files and original cycle CSV exports; Import folder accepts a local directory in compatible browsers. The first tracker also exported a legacy JSON object containing session metadata and completed cycles; both original formats are supported. Legacy imports reconstruct relative marker times from recorded durations and elapsed times, label the session as legacy, and leave unrecorded UTC marker times blank. Original HTML application files do not contain saved measurements. Backup all JSON exports the entire collection. Imports validate raw events and detect duplicate session IDs; conflicting records are not silently overwritten. Statistics are recalculated from raw timestamps. Keep your archive in a local folder and back it up regularly. Browser storage is origin-specific and is not synchronized between devices. To migrate from the offline HTML version, export its JSON backup and import it into the hosted version.

## Sharing

Select Share for any session with a completed interval. By default the tracker generates a public result URL containing only the completed interval count and total duration in seconds (for example, https://malcont.github.io/breath-tracker/?cycles=6&duration=259.92). The recipient sees a read-only summary calculated from these values, without loading or importing local history. Anyone can edit URL parameters; results are self-reported, not verified. Choose Project link only for a text-and-project-link fallback. X receives the editable caption and link; LinkedIn and Facebook open standard URL-sharing dialogs and may require manually pasting the caption. Instagram requires manual posting. Download the optional PNG to attach yourself. Social crawlers may show generic project metadata, not a session-specific preview. No automatic publication is performed.

## Privacy

The static application does not send session data to GitHub or a remote database. Imports are processed in the browser. Sharing explicitly opens third-party sites; their own privacy policies apply. Do not commit personal session JSON files to this public repository.

## Deployment

No build step, dependencies or API keys. Open index.html locally, or enable GitHub Pages in Settings → Pages → Deploy from a branch → main → / (root). The website is served over HTTPS. Offline availability of the hosted website is not guaranteed; the downloaded HTML runs offline.

## Project status

Single-file implementation. Session archive and sharing features are available; Public query-parameter session summaries are available. PWA installation, cross-device synchronization and session-specific social crawler preview images are not implemented.
