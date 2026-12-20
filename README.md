# NexPlayer Modules

Official signed `.nx` modules for NexPlayer phone. Modules install
inside the app from the Modules section, or by opening the `.nx`
file with NexPlayer.

## Modules

### Vault 1.0.4 — `vault-1.0.4.nx`

Private vault for files. PIN and biometric gate, encrypted private
storage, import and export through the system picker. Vault data
stays inside the module's private storage and is removed with it.
Signed with signature v2; needs NexPlayer 5.1.0 or later. On older
NexPlayer, use `vault-1.0.3.nx`.

### NexPlayer Theme 1.0.4 — `nexplayer-theme-1.0.4.nx`

Theme builder. Load a wallpaper, icons and colours, choose blur or
solid, intensity and styles, preview in realtime, then apply.
Nothing is preloaded — the theme is built from chosen assets.
Signed with signature v2; needs NexPlayer 5.1.0 or later. On older
NexPlayer, use `nexplayer-theme-1.0.3.nx`.

### Player Controls 1.0.0 — `player-controls-1.0.0.nx`

Player gestures and lock. Swipe up or down on the left half to change
brightness and on the right half to change volume, with a small level
bar. Adds the lock button in the player's usual spot. Each feature has
its own switch. Needs NexPlayer 5.1.0 or later.

### Subtitles 1.0.0 — `subtitles-1.0.0.nx`

Download subtitles from OpenSubtitles in the player: open Audio &
Subtitles and tap **Download subtitles**. Local files are matched
exactly by their hash; SMB files by title. The chosen subtitle comes
back when you play the same video again. Uses your own free
OpenSubtitles API key, stored encrypted on the phone; deleting the
module deletes the key and every download. Each feature has its own
switch. Needs NexPlayer 5.1.0 or later.

### Updates 1.0.1 — `updates-1.0.1.nx`

Checks GitHub once a day, the first time NexPlayer opens, for a newer
NexPlayer. When one is out, a red dot appears on the Modules tab: open
the module to read what's new, download it and install. Nothing
downloads or installs without your tap, and only an update signed with
NexPlayer's own key can be installed. Works on phones and TVs. Each
feature has its own switch. Needs NexPlayer 5.1.0 or later.

### Skip Intro 1.0.0 — `skip-intro-1.0.0.nx`

Skips a show's intro and credits on its own. While an episode plays,
tap the Skip Intro button on the player to mark where the intro starts
and ends and where the credits start. Every file in that folder then
jumps past the intro and, at the credits, to the end. Marks are saved
per folder; edit or clear them from the module screen. Seeking back
into the intro does not skip it again. Files opened from another app
(content:// links) can't be marked. Each feature has its own switch.
Needs NexPlayer 5.1.0 or later.

### A-B Repeat 1.0.0 — `ab-repeat-1.0.0.nx`

Loops part of a video exactly. Tap the A-B button on the player once to
set A and again to set B: the part between them repeats. Tap a third
time to stop. Seeking, -10 or +10 inside the loop keeps it; jumping
past B goes back to A; opening another video clears it. Optional
frame-step buttons pause and move one frame per tap (off by default).
Each feature has its own switch. Nothing is saved.
Needs NexPlayer 5.2.0 or later.

### Media Info 1.0.0 — `media-info-1.0.0.nx`

A file's quality and codecs at a glance, in the app's own places. Open
⋮ → Details on a video or audio file (local or SMB): Media info sits
under the file's rows. In the player, ⋯ → Video information shows the
same for what is playing. A top line sums it up (for example
`1080p · HEVC 10-bit · 5.1 E-AC-3`), then format and bitrate, each
video, audio and subtitle track, and whether this phone decodes the
video in hardware. Copy puts it all on the clipboard. Each place has
its own switch; turned off, the app's own screens come back. Nothing
is saved. Needs NexPlayer 5.2.0 or later.

### DLNA 1.0.0 — `dlna-1.0.0.nx`

Media servers on your Wi-Fi (Jellyfin, Plex, a NAS, a TV or a PC
sharing media) show in Network by themselves. Tap one to browse its
folders and play videos and music in NexPlayer. Servers you have used
stay listed, marked "Not found" when they are off; long-press → Forget
removes one. Pictures are not shown. Needs NexPlayer 5.3.0 or later.

## Install

1. Download the `.nx` file from Releases.
2. Open it with NexPlayer, or add it from Modules **+**.
3. Signature is verified on install and on every load. The author
   key is pinned on first install; updates must match it.

## Build a module

Use the [Module Development Kit](https://github.com/BlankNameUser/NexplayerModuleDevelopmentKit):
API contract, templates, Gradle `packNx`, `nxpack` tools and a full
guide with permissions, slots and limits.

## Host

[NexPlayer](https://github.com/BlankNameUser/NexPlayer) — the host player.
