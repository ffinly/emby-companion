<p><img src="assets/images/app-icon.png" alt="Emby Companion" width="96" height="96"></p>

# Emby Companion

**English** | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md)

---

**Elegantly Explore, Subscribe, and Play Your Emby Library**

Emby Companion is a free, native Mac app for exploring movie and TV lists and syncing your Emby library. See which titles you have and which episodes are missing. Watch directly with the built-in player, request a title through Seerr, or subscribe to it in MoviePilot.

**An Emby server is optional.** Add your own TMDB API Key to browse lists, explore 48 studios and platforms, search titles and people, and view ratings and overviews. Connect Emby and a subscription service whenever you need them.

[Download the GitHub edition (Mac)](https://github.com/ffinly/emby-companion/releases/latest) · [Website](https://mc.gpt2d.com?utm_source=github) · [SSPAI article (Chinese)](https://sspai.com/post/116958) · [Release History](https://github.com/ffinly/emby-companion/releases) · [Issues & Suggestions](https://github.com/ffinly/emby-companion/issues/new/choose)

This repository provides releases, documentation, and issue tracking. The app is closed source and does not provide media, server accounts, or third-party credentials.

## Download editions

### GitHub edition (Mac)

**The GitHub edition is completely free and requires no Pro purchase.** It supports one Emby server with multiple routes. Settings and caches are stored on your Mac, with support for encrypted backups and restores. The App Store edition also offers iCloud sync. Both editions share the same core code and receive shared improvements and applicable fixes.

**The built-in player is on by default.** No other app is required. To use SenPlayer, Infuse, or VidHub, go to **Connections & Settings → Playback → Default Player**.

### App Store edition (iPhone, iPad, Mac)

**Media Companion is now available on the App Store.** TMDB features are free, including browsing charts and lists, exploring studios, and using TMDB search for movies, shows, people, and more. You need Pro to connect to Emby, Jellyfin, or Fygo TV media libraries or to use subscription services. Pro is a one-time in-app purchase that supports Family Sharing.

The app is available in all App Store regions except mainland China and Afghanistan. [App Store download](https://apps.apple.com/app/apple-store/id6839256973?pt=129864094&ct=github&mt=8)

**TestFlight** Testers from all regions can use the invitation link. In-app purchases in TestFlight use Apple’s sandbox and do not incur charges. [Join the beta](https://testflight.apple.com/join/637gGQZd)

The Apple TV edition is still in development.

## Interface Preview

Screenshots follow the page’s light or dark theme.

### iPhone (App Store edition)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/images/iPhone.en.dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/images/iPhone.en.png">
  <img src="assets/images/iPhone.en.png" alt="Media Companion screenshots on iPhone">
</picture>

*Browse charts and lists, search your media library, and explore filmographies on TMDB.*

### Mac

macOS 26 and later use Liquid Glass. Earlier versions use the classic appearance.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/images/home.en.dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/images/home.en.png">
  <img src="assets/images/home.en.png" alt="Emby Companion: Home and studio discovery">
</picture>

*Explore studios from Home. Connect and sync Emby to show your libraries; Continue Watching appears when resumable items are available.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/images/poster-wall.en.dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/images/poster-wall.en.png">
  <img src="assets/images/poster-wall.en.png" alt="Emby Companion: list filters and poster grid">
</picture>

*Browse movie and TV lists, filter titles, and check availability in your Emby library.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/images/what-to-watch.en.dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/images/what-to-watch.en.png">
  <img src="assets/images/what-to-watch.en.png" alt="Emby Companion: What to Watch">
</picture>

*What to Watch: Find your next movie or TV show in Core Lists or your library.*

## Use with Emby Collection Sync

To automatically create list-based collections on your Emby server, pair the app with [Emby Collection Sync](https://github.com/ffinly/emby-collection-sync). The script synchronizes lists, organizes Emby collections, and optionally subscribes to missing content through MoviePilot.

Emby Companion reads the project's public list configuration online and keeps the last successful sync on your Mac. When connected to the same Emby server, it can check availability and missing episodes, play titles, and send manual subscription requests. In-app collections are automatically built from library movies using TMDB metadata; custom server collections are not displayed. Either project works independently, or you can combine them into a workflow from list organization to choosing and watching on your Mac.

## Main Features

### Discover Movies and TV

- **What to Watch:** After connecting Emby, syncing your library, and completing its TMDB metadata, pick movies and TV shows from titles available in Core Lists or your entire library, with unwatched filtering, a full-screen poster wall, and independent light and dark appearance. Collection metadata updates and metadata completion for titles outside your library do not block entry.
- **List Wall:** See how many titles in each Core List are in your library and how many you’ve watched. Reorder lists in Core List Settings and swipe left or right on the trackpad to turn pages.
- **Discover through lists:** Browse IMDb, Douban, TMDB, festival, and award lists with rankings and library status. See which lists include a title from its details. Presets follow [Emby Collection Sync](https://github.com/ffinly/emby-collection-sync). Import online lists through “Add TMDB List.”
- **Studio discovery:** Explore titles from 48 studio and platform entries across Movie Studios, Animation Studios, Western TV, and Asian TV, with filters and library, watch, and subscription status.
- **Search titles and people:** Search by title, person, collection name, or ID, including TMDB and IMDb IDs and title links. Leave the title blank to browse popular titles in the selected region. Explore taglines, overviews, ratings, credits, and filmographies, with filters for acting, directing, writing, and other credit roles. Expand a cast or crew member’s other library titles inline in details, or follow links to TMDB, IMDb, and Douban. Movie details also link to Letterboxd.
- **Core list coverage** counts each title once across the lists you choose. Click the percentage on Home to see those titles in your library.
- **Share posters:** Create posters for titles, lists, people, and collections, then save or share them. For list posters, choose a 3:4 or 9:16 aspect ratio and a light or dark appearance.

### Your Library and Playback

- **Home and Continue Watching** let you open movies, shows, or collections and resume the version you were watching. The movie total includes shorts.
- **List filters** let you narrow your library to titles on core lists, other lists, or no lists. Combine this with watch status, year, and genre.
- **Browse your library:** Explore Emby movies, TV shows, seasons, episodes, and playable versions. Filter movies, TV shows, or short films, and manage watch states. Right-click a playback version or episode to view file information and video, audio, and subtitle tracks. In Settings → Appearance, hide watch history and progress, or independently hide Libraries or Continue Watching on Home.
- **TMDB collections:** Automatically build collections from library movies, browse complete movie lists, check collection completion and missing titles, and use filters, sorting and bulk subscriptions.
- **Title matching:** If Emby has no TMDB ID for a title, the app tries the IMDb ID first. For TV shows, it can also try the TVDB ID. If there’s no unique match, the app keeps the original Emby metadata.
- **Episode groups:** When groups are available, view the automatic recommendation or switch groups manually from the season menu in the series playback section. Episode titles and summaries follow the selected group; season and episode numbers and playback order stay the same.
- **Check availability and missing episodes:** Use synchronized Emby data to check library status and check missing seasons and episodes against the current season arrangement or episode group, including missing episode numbers. Unchecked seasons and unknown totals are identified separately. You can check for missing episodes without connecting a subscription service.
- **Built-in Player** opens in a separate window with full screen, picture in picture, episode and chapter selection, playback speed, audio tracks, and subtitles.
- **Playback routes** can differ from your sync route on the same Emby server. External players can also report playback progress to Emby.
- **Multi-part movies** appear once in the version list and Continue Watching. The last part you watched is selected by default. Choose a part by its file marker, such as `PART 1` or `DISC 2`, or hover to see the full filename. Each part keeps its own progress. Full-length versions still sync progress with one another.

### Subscriptions, Caches, and Backups

- **Seerr requests:** Connect your own Seerr server to request a movie or individual seasons of a TV show from its details page. Track progress in Requests.
- **MoviePilot subscriptions:** Connect your own MoviePilot server to request movies missing from your library or seasons with missing episodes. Existing subscriptions are skipped automatically. You can search subscriptions and pause, resume, or cancel them in batches.
- **Default service:** When you connect both services, Seerr requests and MoviePilot subscriptions sync independently. Switch the default service in Connections & Settings.
- **Metadata and image caches:** List and library syncs automatically complete TMDB metadata in your selected language for country and genre filters and title details. Connecting Emby also enables caching of person and full-season episode metadata. Images load on demand. Inspect sync results, retry failures, manage caches, or rebuild the local search index. Automatically detect and repair polluted title and person names in the TMDB cache, or correct them manually.
- **Backup and restore:** Choose configuration, lists, caches, and preferences for encrypted export and selective restore.

## Languages and Display

Set interface, preset list, TMDB metadata, and poster languages independently under “Connections & Settings → Language.” The interface supports 33 languages and can follow your system settings. Preset list and TMDB metadata languages can follow the interface or be selected independently.

List synchronization reads and caches the localized names provided upstream, so switching between cached names needs no new download. Title and person metadata, episode details, and titles shown in sync history follow the **TMDB Metadata Language**, with separate caches for each language. Available Emby data is retained when corresponding metadata is missing. Refreshing metadata updates local data only, leaving server metadata unchanged.

Posters can use the original language, Chinese, or English. Cached images are reused; uncached images still require a connection. Library name mapping supports Chinese–English presets and custom display names. Blank mappings keep the original name, and changes apply only within this app.

Under “Connections & Settings → Appearance,” choose Automatic (the default, following the system), Light, or Dark mode, adjust poster size, and switch between Liquid Glass and the classic appearance on supported systems.

## Keyboard Shortcuts (macOS)

| Shortcut | Action |
| --- | --- |
| ⌘1 / ⌘2 / ⌘3 | Home / TMDB Search / Emby Library |
| ⌘4 | What to Watch |
| ⌘5 | Last list or studio visited in this session; opens the default list when none has been visited |
| ⌘6 | Open Requests (Seerr) or Subscriptions (MoviePilot) for the default service |
| ⌘, / ⌘R / ⌘F | Settings / Refresh the current page / Search |
| ⌘[ | Go back; close the current details when open |
| ⌘] | Go forward in browsing history, when available |
| Arrow keys | Move between title and episode cards; switch titles while previewing |
| Space | Preview the hovered or keyboard-selected title; press again to close |
| Return | Open full details; activate the focused option in playback dialogs |
| Esc | Close the current preview, details, or playback dialog; clear selection when no overlay is open |
| Tab / Shift+Tab | Change playback-dialog options; arrows and hover also select, and clicking outside dismisses |

**In the built-in player**, press Space to pause or resume. Drag upward from the timeline for finer control. Esc cancels an active drag or dismisses the open menu first. Press Esc from the video to exit full screen.

**Inside the full-screen poster wall:** P pauses or resumes drift, and D switches between light and dark. Press Esc on the wall, then press it again within three seconds to return.

On other browsing pages, Space works over both the poster and the text below it. Scrolling retains the selected card. If it leaves the viewport, or keyboard navigation restarts after switching to the mouse, navigation begins at the first fully visible card.

When a text field has focus, arrow keys, Space, Return, and Esc retain their normal text-field behavior. ⌘F selects all existing search text. Submitting a search releases text focus without selecting a result; press an arrow key to start selecting cards.

## Download and Get Started

Requires **macOS 14.4 or later**. Universal packages support **Apple Silicon and Intel**. Download the DMG from the [latest Release](https://github.com/ffinly/emby-companion/releases/latest) and drag **Emby Companion.app** to Applications. Quit the old version before replacing it.

You can also install with [Homebrew](https://brew.sh/):

```bash
brew install --cask ffinly/tap/emby-companion
```

You can still check for and install updates from within the app.

### First-Time Setup

On a fresh installation, open Quick Setup from Home to configure services manually, try Offline Demo, or restore an encrypted backup file. Existing users can reopen it under “Connections & Settings → About → Quick Setup.”

1. **Configure TMDB API:** You can request your own API Key free for personal use. Expand “How to Get an API Key,” follow the steps to open [TMDB API settings](https://www.themoviedb.org/settings/api), read the [API terms](https://www.themoviedb.org/api-terms-of-use), enter the **32-character API Key (v3)**, and click “Test and Save.” Do not enter the longer API Read Access Token.
2. **Configure Emby Server (optional):** Enter the server address, username, and password, then click “Sign In & Sync Emby.” Your library syncs in the background; Emby Premiere is not required. You can skip Emby and still browse lists, search, and explore studios.
3. **Set up a subscription service (optional):** Choose Seerr or MoviePilot. Skipping Emby also skips this step.
   - **Seerr:** Enter a trusted Seerr server address and click Continue or press Return. Depending on your server, sign in with an Emby account, a local Seerr account, or a Seerr API key. If detection fails, choose a sign-in method manually using the options on your Seerr sign-in page.
   - **MoviePilot:** Enter the server address, sign in with your username and password, and enter a verification code if prompted. You can also use an API token of at least **16 characters** from MoviePilot’s Settings → System → Basic Settings.
4. Click “Get Started” to finish setup. Lists and library data sync in the background. Once Emby is connected, choose the built-in player or an installed external player in **Connections & Settings → Playback → Default Player**.

Keep the default TMDB API and image addresses unless you use your own reverse proxy. “TMDB Proxy” applies only to TMDB metadata, images, and lists; when disabled, TMDB follows the system proxy. Software updates, Emby, Seerr, and MoviePilot always follow the system proxy.

You can clear TMDB, Seerr, and MoviePilot settings separately. Sign out of Emby before clearing TMDB settings; proxy settings are kept. Signing out of Emby clears its address, account, token, routes, local library, dedicated images, and search index. TMDB lists, shared caches, subscription service settings, and app preferences are kept. Pending playback progress is retained separately and resumes syncing only after signing back in to the original server and account. Media and watch history on the server are not modified.

<a id="en-emby-routes-and-players"></a>

## Routes and Players

After signing in, add and manage routes under “Connections & Settings → Emby → Manage Connections.” Routes for the same server and account share the library cache. Set the main sync route and default playback route separately. To preview and import settings, use `ecplayer://importserver` in the GitHub edition or `mediacompanion://importserver` in recent App Store and TestFlight builds. See the link format under Manage Connections. If your Emby session expires, sign in again to keep your existing routes and local cache.

### Built-in Player

Start a title from its details, your library, or Continue Watching. The player syncs progress with Emby.

| Goal | How it works |
| --- | --- |
| Start in full screen | Turn on **Start in Full Screen** in playback settings. Playback opens in a separate window by default. |
| Watch consecutive episodes | **Autoplay Next Episode** is on by default. Autoplay and manual episode selection remember your choice for the session. If you pick 4K and an episode is only available in 1080p, playback switches back to 4K when available. |
| Switch versions | When you switch versions of the same movie or episode, the player tries to continue from your current position. |
| Adjust playback speed | Open the speed menu to see the available speeds for the current playback mode, up to 3×. |
| Skip intros or credits | Both automatic options are off by default. You can skip manually when the player recognizes the corresponding markers. |
| Pick an episode | The episode list shows progress and available video details. Click an episode to switch. |
| Adjust subtitles | Size and position carry over to the next episode in the same playback session. |

The player uses [AetherEngine](https://github.com/superuser404notfound/AetherEngine). You can switch to an external player if a particular file gives you trouble.

### External players

Install your preferred external player on your Mac before selecting it.

| External Player | Versions Supporting Progress Callbacks When the Playback Window Closes |
| --- | --- |
| SenPlayer | 6.1.1 or later |
| Infuse | 8.4.7 or later |
| VidHub | 2.3.5 or later |

Progress callbacks are automatic. **Close the playback window before quitting the external player.** The app only syncs positions reported by that player. You can retry failed syncs from Home.

Keep this app running during playback to maintain the Emby session and playback history. Closing this app’s window keeps heartbeats running; quitting this app or detecting that the player has exited stops them. Valid progress callbacks that arrive later can still be received.

### Playback logs

Open “Connections & Settings → Playback → View Playback Log” to inspect player launches, heartbeats, callbacks, and synchronization. Filter, search, view records by playback request, or export `.log` files. Records and expanded ping details load automatically as you scroll. Successful pings are hidden by default and grouped in the full view. Logs stay on this device for up to seven days and 20,000 entries, excluding playback links and credentials.

## Software Updates

In the GitHub edition, check for updates manually or enable automatic checks and downloads under “Connections & Settings → Software Update.” Downloads show progress and can resume after interruption. After verification, you choose when to install and relaunch; failed verification stops installation. If an update fails, you can view and copy diagnostic details for that attempt.

Multilingual release notes follow the current interface language. Older notes available in only one language retain their original text.

## Caches and Backups

“Connections & Settings” provides cache cleanup, local search index rebuilding, and encrypted backups. Clearing local caches does not delete Emby server content. Connection and sign-in information remain, and you can synchronize again afterward. “TMDB Cache Cleanup” can clear search result caches separately while keeping lists, library metadata, and images.

When moving to another device, export an encrypted backup to transfer your settings. To include media caches or the current account’s watch history, select the corresponding items below.

| Backup Component | Included Data |
| --- | --- |
| TMDB API Settings | API address, image address, and API Key |
| Subscription Server Settings | MoviePilot and Seerr addresses, accounts, sign-in credentials, and default service |
| TMDB Lists | List contents, custom lists, list settings, and core list selection |
| TMDB Cache | Title, collection, episode, person, and episode group metadata and images |
| Media Server Settings | Server, routes, current account, sign-in token, and watch history |
| Media Library Backup | Library, local collections, episodes, episode group selections, and Emby images |
| Preferences | Language, appearance, playback and privacy preferences |

Choose what to export, set a password of at least **eight characters**, and save the `.ecbackup` file. Components for unconfigured services cannot be selected. When importing, choose again from the components included in the backup: configuration, lists, and preferences replace corresponding data, while caches are merged. Core list selection is included with “TMDB Lists.” Watch history is included with “Media Server Settings” for the current account only; restore checks the server and account and keeps newer records.

Backups may contain API keys and sign-in information. Keep the file and password secure.

## Privacy and Feedback

Connection information and caches are stored locally. Features send requests to your configured services, TMDB, and GitHub. GitHub list-definition and update requests do not include your TMDB API Key or Emby credentials.

Report bugs or suggest features through [GitHub Issues](https://github.com/ffinly/emby-companion/issues/new/choose), choosing the appropriate template.

When reporting issues, click “Export Diagnostics” under “Connections & Settings → About” and attach the generated `.txt` file, steps to reproduce, and an error screenshot. The file summarizes the version, configuration, cache and sync status, recent errors, update diagnostics, and logs from up to the **10 most recent playback sessions**, with consecutive successful pings summarized. Exporting makes no new network requests.

Diagnostics automatically hide server addresses, accounts, credentials, file paths, and title identifiers. Title names are replaced with consistent aliases within each file, and text follows the interface language at export time. The in-app playback logs and their separate export retain real titles; hide viewing content and private information before sharing those logs or screenshots.

## 📈 Star History

<a href="https://www.star-history.com/?repos=ffinly%2Femby-companion&amp;type=date&amp;legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=ffinly/emby-companion&amp;type=date&amp;theme=dark&amp;legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=ffinly/emby-companion&amp;type=date&amp;legend=top-left" />
    <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=ffinly/emby-companion&amp;type=date&amp;legend=top-left" />
  </picture>
</a>

## License and Third-Party Notices

See the [software license](LICENSE.txt) for the application's terms of use.

See **About → Open Source & Credits** for the original license texts. [Third-party notices](THIRD_PARTY_NOTICES.md) cover the playback engine, updater, and other components in the GitHub edition.

## TMDB Attribution

<a href="https://www.themoviedb.org"><img src="assets/images/tmdb-logo.svg" alt="TMDB" width="200"></a>

This product uses the TMDB API but is not endorsed or certified by TMDB.

[The Movie Database](https://www.themoviedb.org) · [API Terms of Use](https://www.themoviedb.org/api-terms-of-use)

The names and marks of Emby, Seerr, MoviePilot, the players, and TMDB belong to their respective owners. This app is not affiliated with or endorsed by those services.
