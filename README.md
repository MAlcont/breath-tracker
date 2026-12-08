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

Select Share for any session with a completed interval. The app produces one post containing the complete breathing log followed by its session-specific result URL, for example https://malcont.github.io/breath-tracker/?session=6_259.92. Older links using cycles and duration parameters still work. The recipient sees a read-only summary derived from the completed interval count and total duration; no raw timestamps, session ID or local history are included. Results are self-reported and URL parameters are editable.

X and LinkedIn receive the complete text and URL as a single caption. LinkedIn prefilling is unofficial and may be unreliable. Facebook opens a URL-sharing dialog and requires manually pasting the caption; Instagram requires manual posting. The same full text is available for manual selection and copying without clipboard permissions. No image, project-link-only mode, or automatic publishing is offered. Social previews may be generic.


## Privacy

The static application does not send session data to GitHub or a remote database. Imports are processed in the browser. Sharing explicitly opens third-party sites; their own privacy policies apply. Do not commit personal session JSON files to this public repository.

## Deployment

No build step, dependencies or API keys. Open index.html locally, or enable GitHub Pages in Settings → Pages → Deploy from a branch → main → / (root). The website is served over HTTPS. Offline availability of the hosted website is not guaranteed; the downloaded HTML runs offline.

## Project status

Single-file implementation. Session archive and sharing features are available; Public query-parameter session summaries are available. PWA installation, cross-device synchronization and session-specific social crawler preview images are not implemented.
