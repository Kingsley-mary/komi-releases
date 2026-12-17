<div align="center">

<img src="./assets/logo.svg" alt="Komi logo" width="84"/>

# Komi

Read manga, manhwa, and comics on Android — with full Mihon extension store and backup compatibility.

[![Latest Release](https://img.shields.io/github/v/release/Kingsley-mary/komi-releases?label=Download&labelColor=1D1D1B&color=D972E8&style=flat-square)](https://github.com/Kingsley-mary/komi-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Kingsley-mary/komi-releases/total?label=Downloads&labelColor=1D1D1B&color=272724&style=flat-square)](https://github.com/Kingsley-mary/komi-releases/releases)

</div>

## Download

Grab the latest signed `.apk` from [**Releases → Latest**](https://github.com/Kingsley-mary/komi-releases/releases/latest).

*Requires Android 8.0 or higher. Once installed, Komi checks for updates inside the app automatically (with an optional Beta Experiments channel under **More → Settings → Content & updates**).*

## Latest in v1.4.1

- **More Like This & `#TAG` Explorer:** Discover similar titles directly below Chapters in Series Details, tap any genre pill to browse a dedicated `#TAG` page across your sources, and get tailored **"Up Next for You"** picks when you finish the final chapter.
- **Adaptive Turbo Downloads:** Choose between **Balanced**, **Fast**, and **Turbo** speeds (with automatic HTTP 429 rate-limit backoff), `.cbz` archives by default with a folder toggle, and quick settings right inside the Downloads screen.
- **Richer Details & Cover Polish:** Author / Artist / Publisher bylines, color-coded **Ongoing / Completed / Hiatus** badges, a cover-tinted reader scrollbar, and crisp cloth-bound covers for coverless books.
- **Extension Stores:** Repositories are now called **Extension Stores** throughout Komi for a clearer, friendlier setup.
- **Optional Light Novels:** Off by default — enable anytime under **More → Settings → Reader** for LNReader stores, local `.epub` books, a frosted typography reader, tappable highlights, Text Replace Rules, and `.epub` export.

## Getting Started

Komi has no built-in sources and doesn't provide or recommend any. It works with Mihon/Tachiyomi-compatible extension stores that you add yourself:

- Tap a store's **"Add to Mihon"** or **"Add to Tachiyomi"** link in your browser and choose **Komi**.
- Paste a store URL ending in `index.min.json` or `index.pb`.
- Switching from Mihon? Import your backup (`.tachibk`) and Komi will add the stores saved in it — and you can link your existing `Mihon/downloads` folder read-only with **0 MB copied** under **More → Sync & backup**.
- Or copy store URLs from Mihon: **More → Settings → Browse → Extension repos**.

*Only add extension stores you trust. Extensions run code on your device, and you're responsible for what you add. Komi isn't affiliated with Mihon or Tachiyomi.*

## Features

### Reader & Visuals
- **Seamless Cross-Chapter Reading:** Scroll or swipe continuously between chapters in Vertical Strip (Top-to-Bottom / Bottom-to-Top) or Horizontal Paged (Right-to-Left / Left-to-Right) modes.
- **High-Resolution Webtoon Tiling:** Streams ultra-tall manhwa strips cleanly without blurriness or memory spikes.
- **Smart Reading Tools:** Guided Panel-by-Panel view, automatic 2-page landscape spreads (with cover offset), white-border cropping, adjustable webtoon side margins, smart auto-scroll, tap zones, and hardware volume-key paging.
- **Display & Comfort Controls:** Pure Black / Warm Ink / White neutral canvases, per-reader brightness slider, OLED Extra-Dim, color filters (**Warm**, **Grayscale**, **Invert**), and a scrubber tinted to each book cover's dominant color.
- **Offline Speech Bubble Translation:** On-device OCR & translation for Japanese, Korean, and Chinese raws directly inside the reader.
- **Saved Moments:** Long-press any page to clip, favorite, tag, export, or share favorite panels into your personal Moments gallery.

### Discovery, Details & Library
- **Spaces:** Dedicated **Manga**, **Manhwa**, **Comics**, and custom Spaces with automatic reading direction and space-aware Discover feeds.
- **Unified Search & Smart Discovery:** Search across all enabled sources at once, explore **More Like This** right in Series Details, tap any genre tag for a dedicated **`#TAG`** explorer, and get **"Up Next for You"** suggestions when you finish the final chapter.
- **Rich Series Details:** Cover-adaptive glow, Author / Artist / Publisher bylines, color-coded **Ongoing / Completed / Hiatus** badges, release-cadence estimates, chapter first-page cover previews, Quick Jump, and editorial cloth-bound covers for coverless books.
- **Reading Lists & Batch Actions:** Organize series into Reading Lists (shareable as `.komilist`), act on multiple titles at once with a zero-scroll thumb bar (Batch Download, Update, Mark Read/Unread, Move, Merge, Export), and keep distinct comic runs/years separate without false merging.
- **AniList & MyAnimeList Sync:** Link series to AniList or MyAnimeList and automatically track read chapters.
- **Persistent Scroll & Tab Memory:** Backing out of Details or Reader restores your exact scroll position, filters, and active Reading List.

### Extensions, Networking & Migration
- **Unified Extensions & Stores Hub:** Compatible with Mihon / Tachiyomi extension stores (`index.pb` and `index.min.json`) — extensions install privately inside Komi without cluttering your phone's app drawer, complete with live source health indicators and per-extension settings.
- **Mass Source Migration & Live Switching:** Migrate titles across extensions in bulk or switch an individual series' source mid-read while keeping all chapter progress and Reading Lists intact.
- **Built-in DNS-over-HTTPS & Cloudflare Solver:** Built-in DoH (**Cloudflare**, **Quad9**, **Google**, **AdGuard**) and an integrated WebView solver to clear source challenges smoothly.

### Offline Downloads & Local Files
- **Adaptive Turbo Downloader:** Pick **Balanced**, **Fast**, or **Turbo** download speeds with automatic HTTP 429 rate-limit backoff, `.cbz` archives by default (with a folder toggle), and a collapsed per-title queue with batch Pause / Resume / Cancel / Clear controls.
- **Smart Pre-Download & Auto-Cleanup:** Automatically pre-download upcoming chapters as you read, optionally delete chapters after finishing, and toggle global **Downloaded Only** offline mode.
- **External `Komi/` Downloads Folder:** Store downloads in a user-chosen Mihon-compatible folder that survives uninstall, with automatic migration and one-tap **Open folder**.
- **Zero-Copy Mihon Downloads Linker:** Link your existing `Mihon/downloads` folder read-only (**0 MB copied**) to read offline chapters immediately, with a review sheet to auto-match missing titles or stores.
- **Local Files & Export:** Import local `.cbz`, `.zip`, and `.pdf` files or multi-chapter folders, and export downloaded chapters as `.cbz` to share or save locally.

### Backups, Sync, Privacy & Polish
- **Multi-App Backups & Cloud Sync:** Import backups from **Mihon**, **Tachiyomi**, **SY**, **J2K**, **Komikku**, **Yokái**, **Kotatsu**, and **Tachimanga**; export back to Mihon-compatible `.tachibk` or Kotatsu `.bk.zip` anytime; schedule automatic **Local Komi Vault** backups; and sync progress across devices via **WebDAV** (CRDT merge with Android Keystore encryption).
- **Privacy & Content Controls:** Global **Incognito** mode, per-source **Private** mode (hides titles from Home, History, and Stats), NSFW filtering, and tag blacklisting.
- **Reading Stats & Wrapped:** Track reading streaks, chapters, and time spent with shareable Wrapped summary cards and reactive Komi mascot moods.
- **Optional Light Novels:** Opt-in toggle under **More → Settings → Reader** adding LNReader stores, local `.epub` imports, a frosted typography reader (Scroll & Paged modes), tappable highlights & notes, Text Replace Rules, and `.epub` export.
- **Personalization:** Warm Ink Dark & Warm Paper Light themes, customizable library grid & sorting, full Reduced Motion support, and in-app OTA updates (Stable & optional Beta Experiments).

## Screenshots

<div align="center">
  <img src="./assets/screen-home.png" alt="Home" width="200"/>
  <img src="./assets/screen-library.png" alt="Library" width="200"/>
  <img src="./assets/screen-details.png" alt="Series Details" width="200"/>
  <img src="./assets/screen-reader.png" alt="Reader" width="200"/>
</div>

## Certificate fingerprint

Verify authentic Komi APKs using the official SHA-256 signing certificate:

```plaintext
52:D7:97:D9:7E:82:49:1B:FA:34:96:A9:F5:66:2F:7B:FD:51:21:86:1F:81:BB:62:EB:8B:94:62:2F:AF:86:EE
```

## Disclaimer

Komi does not host, bundle, or recommend any content sources or extension stores. All content comes solely from third-party stores added by the user or local files on the device. Komi isn't affiliated with Mihon or Tachiyomi. Komi is free for personal use — all rights reserved.