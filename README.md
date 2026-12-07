# Anime Filler Blocker (Chrome Extension)

A browser extension that detects filler episodes on Crunchyroll and displays a warning when a filler episode begins playing.

## Website

[Add link here]

## Overview

Anime Filler Blocker is a browser extension that identifies filler episodes on Crunchyroll and notifies users when they begin watching one.

The extension uses anime episode data collected from [Anime Filler List](https://www.animefillerlist.com/shows), which is periodically scraped using a separate script and hosted through a static GitHub API that I maintain. When an episode begins playing on Crunchyroll, the extension retrieves its episode information and compares it against the collected data to determine whether it is filler.

## Tech Stack

- **JavaScript:** Web scraping, data processing, API requests, and browser extension functionality.
- **HTML/CSS:** Popup interface and warning visualization.
- **Chrome Extension APIs:** Background processing, local caching, and interaction with Crunchyroll.
- **GitHub:** Hosting the static episode data API.

## Features

- **Automatic Filler Detection:** Identifies filler episodes by comparing the currently playing Crunchyroll episode against a database of anime episode classifications.
- **Real-Time Warnings:** Displays a warning when a filler episode begins playing.
- **Related Episode Grouping:** Shows the range of consecutive filler episodes associated with the current episode rather than displaying unrelated filler episodes.
- **Persistent Data Caching:** Stores retrieved episode data in the browser's cache to reduce unnecessary API requests.
- **Automatic Data Updates:** Refreshes the cached episode database weekly to keep episode classifications up to date.
- **User-Controlled Playback:** Allows users to dismiss the warning and either skip the filler episodes manually or continue watching.

## How It Works

### Retrieving Currently Playing Episode Data

The currently playing Crunchyroll episode is identified and scraped using the `getCrunchyrollData` function in `fillerSearch.js`.

The retrieved information is then used to find the corresponding anime and episode in the filler database and determine its episode classification.

### Retrieving Anime Episode Classifications

Anime episode classifications are collected from [Anime Filler List](https://www.animefillerlist.com/shows) once a week using a script maintained in a separate GitHub repository.

The collected data is hosted through a static GitHub API and retrieved by the extension when needed. To reduce unnecessary requests, the data is stored in the browser's cache. The extension only fetches new data when no cached data exists or the cached data is more than one week old.

### Displaying Filler Warnings

When the currently playing episode is identified as filler, the extension displays a warning through an iframe.

The warning includes the range of consecutive filler episodes associated with the current episode. For example, if episodes 22–31 are filler, watching any episode within that range displays the range "22–31". Unrelated filler episodes, such as episode 41, are not included.

Users can dismiss the warning using the close button and choose whether to skip the filler episodes or continue watching.

## Project Structure

```text
CSS/
├── content.css
└── styles.css
background/
└── fillerSearch.js
constants/
└── links.js
images/
├── FillerBlockerLogo.jpg
└── warning_symbol.jpg
popup/
├── blockerPopup.html
├── fillerPopup.js
└── popup.js
manifest.json
README.md
```

## Other Versions

- [Firefox Extension](link-to-firefox-repo)

## Author

```md
Created by Caleb Ellis.

Episode classification data sourced from [Anime Filler List](https://www.animefillerlist.com/shows).
```
