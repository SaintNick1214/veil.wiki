# VEIL · Video Encryption for Independent Libraries

[**Browser extension**](https://github.com/SaintNick1214/veil/wiki/Browser-extension)  ·  [**Download VEIL 6.2.0**](https://github.com/SaintNick1214/veil/releases/tag/v6.2.0)  ·  [Upgrade from O-DRM](https://github.com/SaintNick1214/veil/wiki/Upgrade)  ·  [Install the desktop app](https://github.com/SaintNick1214/veil/wiki/Desktop)  ·  [Open a shared movie](https://github.com/SaintNick1214/veil/wiki/Watch)  ·  [Check support](https://github.com/SaintNick1214/veil/wiki/Compatibility)

![Original, encrypted carrier and verified recovery of the same synthetic scene in VEIL](https://raw.githubusercontent.com/wiki/SaintNick1214/veil/images/panes.png)

Encrypt a video on your computer, keep the key and see what a recipient can recover. The eight-second [Orbit sample](https://github.com/SaintNick1214/veil/blob/v6.2.0/static/orbit.mp4) is enough to try the entire local workflow.

**What comes with the desktop app?** The portable app includes video comparison, Admin, Watch and signed local storage. The command-line encoder, library worker, hooks and Jellyfin plugin are **separate installs**.

**Where will playback happen?** The built-in Watch and store work on **this computer only**. A phone opening `127.0.0.1` reaches the phone itself. For another device, use [a reachable HTTPS player and store](https://github.com/SaintNick1214/veil/wiki/HTTPS) or a [verified Stream watch link](https://github.com/SaintNick1214/veil/wiki/Cloudflare-Stream).

**First launch** · [Run from source](https://github.com/SaintNick1214/veil/wiki/CLI#desktop-from-source) or use a verified archive. [Get VEIL 6.2.0](https://github.com/SaintNick1214/veil/releases/tag/v6.2.0). In **Admin → Destinations → Local storage**, check for **Verified** and choose **Open Watch**. Start with a short sample to verify recovery locally before connecting a provider. Keep an independent backup of each movie key.

## Browser extension

Watch a VEIL Grid video in its original player on [YouTube](https://github.com/SaintNick1214/veil/wiki/YouTube) or [Plex Web](https://github.com/SaintNick1214/veil/wiki/Browser-extension#plex-web) with desktop Chrome or Firefox 142+. [Other players](https://github.com/SaintNick1214/veil/wiki/Browser-extension#try-another-player) need readable frames and enough of the original Grid data to survive transcoding.

**[Tour the toolbar](https://github.com/SaintNick1214/veil/wiki/Browser-extension#toolbar-preview)** in the 0.5.6.2 source build on `main`. In this Firefox example, VEIL highlights the grant used for the current video. You can close the popup and keep watching.

<p align="center">
  <img src="https://raw.githubusercontent.com/SaintNick1214/veil/7596306d2909e459498f445ac906b9bb4b90f8fc8fe39ccb65f31497c05fb5b2/integrations/browser-extension/screenshots/firefox-playing.png" width="330" alt="Firefox shows Playing in the original video position, the grant for this video and the Stop playback control">
</p>

The **[unsigned 0.5.6 download](https://github.com/SaintNick1214/veil/wiki/Browser-extension#download-and-install)** uses a [separate vault tab](https://github.com/SaintNick1214/veil/wiki/Browser-extension#first-playback-check). Keep that tab open and unlocked while you watch.

## Find your starting point

| I want to… | Follow these guides |
| --- | --- |
| Try the desktop app offline | [Desktop quick start](https://github.com/SaintNick1214/veil/wiki/Desktop) → [First movie](https://github.com/SaintNick1214/veil/wiki/First-movie) → [Quality and size](https://github.com/SaintNick1214/veil/wiki/Quality-and-size) |
| Save an exact original and seek in the browser | [Command line](https://github.com/SaintNick1214/veil/wiki/CLI) → [Encode and restore](https://github.com/SaintNick1214/veil/wiki/Encode-and-restore) → [Local storage](https://github.com/SaintNick1214/veil/wiki/Local-storage) |
| Watch a link somebody sent me | [Watch and share](https://github.com/SaintNick1214/veil/wiki/Watch) · [Mobile and Safari](https://github.com/SaintNick1214/veil/wiki/Mobile) · [Troubleshooting](https://github.com/SaintNick1214/veil/wiki/Troubleshooting) |
| Watch a VEIL movie on YouTube, Plex Web or another site | [Install 0.5.6](https://github.com/SaintNick1214/veil/wiki/Browser-extension#download-and-install) · [Toolbar preview](https://github.com/SaintNick1214/veil/wiki/Browser-extension#toolbar-preview) · [YouTube](https://github.com/SaintNick1214/veil/wiki/YouTube) · [Plex Web](https://github.com/SaintNick1214/veil/wiki/Browser-extension#plex-web) |
| Configure services and monitor processing | [Admin Center](https://github.com/SaintNick1214/veil/wiki/Admin) · [Jobs and recovery](https://github.com/SaintNick1214/veil/wiki/Jobs) · [Security and backups](https://github.com/SaintNick1214/veil/wiki/Security) |
| Put encrypted data in object storage | [S3 and RustFS](https://github.com/SaintNick1214/veil/wiki/S3) · [Cloudflare R2](https://github.com/SaintNick1214/veil/wiki/R2) (CLI) · [Self-host Watch](https://github.com/SaintNick1214/veil/wiki/HTTPS) |
| Use a provider that converts uploaded video | [Cloudflare Stream](https://github.com/SaintNick1214/veil/wiki/Cloudflare-Stream) · [Mux](https://github.com/SaintNick1214/veil/wiki/Mux) · [PeerTube](https://github.com/SaintNick1214/veil/wiki/PeerTube) · [Grid provider CLI](https://github.com/SaintNick1214/veil/wiki/Provider-CLI) |
| Open a library item in Watch | [Jellyfin](https://github.com/SaintNick1214/veil/wiki/Jellyfin) |
| Encrypt a finished import | [Queue and worker](https://github.com/SaintNick1214/veil/wiki/Queue) → [Hook setup](https://github.com/SaintNick1214/veil/wiki/Hook-setup) → [Sonarr](https://github.com/SaintNick1214/veil/wiki/Sonarr) or [Radarr](https://github.com/SaintNick1214/veil/wiki/Radarr) |
| Process standalone completions | [NZBGet](https://github.com/SaintNick1214/veil/wiki/NZBGet) or [SABnzbd](https://github.com/SaintNick1214/veil/wiki/SABnzbd) |
| Deploy headlessly | [Docker Compose](https://github.com/SaintNick1214/veil/wiki/Docker) · [Homebrew, apt and dnf](https://github.com/SaintNick1214/veil/wiki/Packages) |
| Understand the data or contribute | [Files and formats](https://github.com/SaintNick1214/veil/wiki/Formats) · [Compatibility](https://github.com/SaintNick1214/veil/wiki/Compatibility) · [Build and verify](https://github.com/SaintNick1214/veil/wiki/Contributing) |

## Choose the storage format

| If the destination… | Choose | What happens at playback |
| --- | --- | --- |
| Keeps files byte for byte | **ODRB**, an encrypted object | Watch requests and authenticates just the ranges it needs. Run a separate restore to verify the entire original. |
| Accepts video and transcodes it | **Grid** or **Classic**, an H.264 carrier | The decoder reconstructs the complete selected layer. A damaged rendition can prevent all playback. |
| Is your own disk and you want a desktop archive | **.odrm** from the comparison app | Reopen the archive with the matching saved movie key in the desktop app. |

> **Before sharing** · A complete link with its key is enough to watch and keep the movie. For separate delivery, send the viewing key through another trusted channel. Expiry can stop new requests. It cannot erase copies.

[Project overview](https://github.com/SaintNick1214/veil/blob/v6.2.0/README.md)  ·  [Verification reports](https://github.com/SaintNick1214/veil/blob/main/docs/compatibility.md)  ·  [Version changes](https://github.com/SaintNick1214/veil/blob/v6.2.0/CHANGELOG.md)

### Technical references

[Desktop walk-through](https://github.com/SaintNick1214/veil/blob/main/README-DESKTOP.md#try-it) · [Admin](https://github.com/SaintNick1214/veil/blob/main/docs/admin.md) · [Encoder and Watch](https://github.com/SaintNick1214/veil/blob/v6.2.0/docs/byte-watch.md) · [Providers](https://github.com/SaintNick1214/veil/blob/v6.2.0/docs/providers.md) · [Library handoff](https://github.com/SaintNick1214/veil/blob/main/docs/library.md) · [Worker and hooks](https://github.com/SaintNick1214/veil/blob/v6.2.0/docs/queue.md) · [Compatibility evidence](https://github.com/SaintNick1214/veil/blob/main/docs/compatibility.md)
