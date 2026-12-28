# XDJ-1000MK2 Plus

A free firmware upgrade for the Pioneer XDJ-1000MK2. It gives the touch screen a new look and adds features the stock player does not have, including the other player's waveform on your screen, key sync, all eight hot cues on one page and full-screen browsing.

**[Download 1.3.7](https://github.com/spotdgtl/xdj-1000mk2-plus/releases/tag/v1.3.7)** · Released 28 December 2026. See [what's new](CHANGELOG.md) and [all releases](https://github.com/spotdgtl/xdj-1000mk2-plus/releases).

**New in 1.3.7** · The small player now flashes red with 30 seconds left, shows when playback is paused and follows your BPM precision setting. This release also fixes TAG LIST clipping and improves USB saves and linked playback.

> [!WARNING]
> **Use at your own risk.** Plus changes your player's firmware. It is an independent project, not made or supported by Pioneer DJ or AlphaTheta. Test it before you play out, and keep your original update file so you can [go back to stock](#how-to-go-back-to-the-stock-firmware).

<a href="https://ko-fi.com/spotdgtl"><img src="https://storage.ko-fi.com/cdn/kofi2.png?v=3" height="50" alt="Buy me a coffee at ko-fi.com"></a>

Tips help keep new features and fixes coming.

## Contents

| | |
|---|---|
| **Deck screen** | [Dual Waveform](#see-the-other-players-waveform) · [Remaining Time](#see-the-other-players-waveform) · [MS Readout](#see-the-other-players-waveform) · [Phase Meters](#three-phase-meters) · [Key Sync](#one-tap-key-sync) · [Key Shift](#key-shift-in-semitones) · [Camelot Keys](#camelot-or-classic-keys) · [Wide Waveform](#wider-waveforms-with-3-band) · [Tall Overview](#wider-waveforms-with-3-band) · [3-Band Waveform](#wider-waveforms-with-3-band) · [Large Time Display](#larger-time-and-real-tempo) · [Sync Tempo Display](#larger-time-and-real-tempo) · [Hide Track Title](#hide-the-track-title) · [Memory Cue Names](#memory-cue-names-in-next-cue) · [Link Info](#linked-players-at-a-glance) |
| **Hot cues and loops** | [Perform Page](#jumps-loops-and-hot-cues-on-one-page) · [Perform Layout](#compact-or-large-perform-pads) · [Gate Cue](#gate-cue-for-hot-cues) · [Quick Pads](#quick-pads-on-the-deck-screen) · [32-Beat Jump & Loop](#jumps-and-loops-up-to-32-beats) · [Rotary Loop](#set-loops-with-the-rotary) · [Instant Vinyl Release](#instant-vinyl-release) |
| **Browsing** | [Full Track Lists](#bpm-key-and-length-in-every-list) · [Column Switches](#choose-the-track-list-columns) · [Full-Screen Browsing](#swipe-for-full-screen-browsing) · [Album Covers](#covers-in-the-album-list) · [Browse Info](#track-details-while-you-browse) · [Track Info Page](#full-track-information-page) · [Track Filter](#full-screen-track-filter) · [Match Master](#match-tracks-to-the-master-player) · [My Tag Filter](#filter-by-rekordbox-my-tags) · [USB Auto Browse](#library-opens-when-you-plug-in-usb) · [Fast Browsing & Reverse Sort](#faster-lists-and-reverse-sort) |
| **Settings and touch** | [Light Theme](#dark-and-light-themes) · [Themed Headers](#coloured-title-strip-and-headers) · [Shortcut Page](#quick-settings-on-the-shortcut-page) · [Utility Settings](#new-settings-in-utility) · [Tap Tempo Box](#touch-controls-without-menus) · [Touch Controls](#touch-controls-without-menus) · [Languages](#new-screens-in-your-language) · [Custom Boot Logo](#your-own-start-up-logo-or-picture) |
| **Files and errors** | [exFAT Support](#exfat-sticks-with-cue-saving) · [WAV Extensible Support](#play-wav-files-stock-refuses) · [Error Reasons](#clear-reasons-when-a-track-wont-load) · [Emergency Loop Alert](#emergency-loop-warnings-explained) |
| **Getting started** | [How to Install](#how-to-install) · [Updates](#updates) · [Back to Stock](#how-to-go-back-to-the-stock-firmware) · [Support the Project](#support-the-project) · [What's New](CHANGELOG.md) |

## Before and after

| | Stock | Plus |
|---|---|---|
| **DECK SCREEN** | ![Stock deck screen](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/stock-deck.png) | ![New deck screen](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/deck.png) |
| **PERFORM** | ![Stock PERFORM screen](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/stock-perform.png) | ![New PERFORM page](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/perform.png) |
| **TRACK LIST** | ![Stock track list](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/stock-browse.png) | ![New track list](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@80eae268896e472165ad09126f029ede71bcf714/img/browse-list.png) |
| **TRACK FILTER** | ![Stock TRACK FILTER screen](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/stock-filter.png) | ![New TRACK FILTER screen](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/filter.png) |
| **SHORTCUT** | ![Stock SHORTCUT screen](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/stock-shortcut.png) | ![New SHORTCUT page](img/shortcut.png) |

## Features

### See the other player's waveform

The linked player's waveform scrolls in a band above yours, on the same scale, so beats in time line up and drift is easy to see. The title row shows its BPM, key and time left, and a small read-out shows how many milliseconds apart the beats are while both decks are playing or looping. Its label, such as P1, is in that player's colour, and the eye beside it hides your track's title. When the other player is in a loop, the band shows it.

Lettered flags mark the other player’s hot cues on the upper waveform. Red triangles mark memory cues.

By default, the master player shows MASTER PLAYER above its waveform. To show the other player's waveform or phase meter there, set **LINK DISPLAY ON MASTER** to **SHOW** in UTILITY.

![Deck screen with the second player's waveform above](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/deck.png)

### Linked players at a glance

Open INFO, then hold **INFO** for LINK INFO: a card for each linked player shows its track, artist, BPM and key, whether it is playing, and MASTER and SYNC tags. The selected card adds the track's colour, album, genre, length and star rating.

![LINK INFO with one linked player](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/link-info.png)

### Three phase meters

Choose a view for the top of the deck screen on the SHORTCUT page.

| Type 1 | Type 2 | Type 3 |
|:---:|:---:|:---:|
| <img src="https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/phase-meter-1.png" width="270" alt="Phase meter type 1"> | <img src="https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/phase-meter-2.png" width="270" alt="Phase meter type 2"> | <img src="https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/phase-meter-3.png" width="270" alt="Phase meter type 3"> |

### One-tap key sync

Tap the key to shift your track to the nearest key that fits the other player's; tap again to go back. Green means the keys match, grey that they do not, amber that something changed.

![Key display states](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/keysync.png)

### Key shift in semitones

Hold **TIME MODE / AUTO CUE** and press **TRACK SEARCH** to shift the key a semitone up or down, up to six, at the same tempo. Hold TIME MODE and press **MASTER TEMPO** to go back. The shift shows after the key, such as "Am +2".

### Camelot or classic keys

Set **KEY** on the SHORTCUT page to **AUTO** (as exported), **Am** or **8A** (Camelot). Every key on the screens follows it.

### Wider waveforms with 3-BAND

The waveform is wider and taller than on the stock player, is drawn the way the CDJ-3000 draws it, and scrolls smoothly with thin beat marks. An orange triangle marks where a loop starts. The track overview is taller, so breakdowns and drops are easy to spot. **3-BAND** joins BLUE and RGB, showing bass, mids and highs apart, on your waveform, the other player's and the track overview.

BLUE, RGB and 3-BAND use smoother edges to reduce flashing on thin peaks at all five zoom levels, in both DARK and LIGHT.

![Deck screen in 3-BAND](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/deck-3band.png)

### Larger time and real tempo

Larger time digits, with the milliseconds beside them. With SYNC on, TEMPO shows the tempo you are playing at, and your slider's position beneath it, such as "SLIDER +1.40".

### Hide the track title

Tap the eye in the title strip, beside the other player's label, to hide the loaded track's title on the deck screen, for example when you play an unreleased track. Tap it again to show the title. The title comes back when you turn the player off.

### Memory cue names in NEXT CUE

Set **NEXT CUE** in UTILITY to **NAMES** and the NEXT CUE box shows the names of your memory cues (the last, the next and the one after) instead of bar counts. A long name scrolls. Tracks without named memory cues still show bars. Memory cues keep their rekordbox colours on the waveforms.

### Jumps, loops and hot cues on one page

PERFORM shows all three at once, so you never switch pad modes mid-mix. Each hot cue shows where it sits in the track, and an infinity mark if it holds a loop. Turn on **HOT CUE COLOR** in UTILITY to see each cue in a lighter shade of its rekordbox colour. For a beat jump, pick a size from 1 to 32 and tap **BACK** or **FWD**.

![PERFORM with HOT CUE COLOR on: each hot cue in its own colour](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/perform-colours.png)

![PERFORM page](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/perform.png)

### Compact or large PERFORM pads

The page above is the **COMPACT** layout. For bigger keys, closer to the stock player, set **PERFORM LAYOUT** in UTILITY to **LARGE**: BEAT JUMP on the bottom row, and a top row that switches between hot cues and loops. **BANK** switches between hot cues A to D and E to H.

![PERFORM page, LARGE layout](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/perform-large.png)

### GATE CUE for hot cues

From pause, a hot cue plays while you hold it. To have it play on, as on the stock player, tap the **GATE CUE** pill above A.HOT CUE, or set **GATE CUE** in UTILITY to **OFF**.

### Quick pads on the deck screen

Tap **NEXT CUE** and hot cue pads A to H replace the track position strip. Tap again for BEAT JUMP, again for BEAT LOOP, and once more to close. A slim bar above the pads shows the waveform; tap it to search. The pads follow PERFORM LAYOUT and also work on BROWSE, INFO and TAG LIST.

In COMPACT, tap a beat jump size first, then **BACK** or **FWD** to jump. The quick pads and PERFORM share the same selection.

![Quick pads with hot cues A to H](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/quick-hotcue.png)

| BEAT JUMP | BEAT LOOP |
|:---:|:---:|
| <img src="https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/quick-jump.png" width="400" alt="Quick pads in BEAT JUMP"> | <img src="https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/quick-loop.png" width="400" alt="Quick pads in BEAT LOOP, with a 4-beat loop playing"> |

### Jumps and loops up to 32 beats

Beat jump runs from 1 to 32 beats, and a playing loop moves by up to 32 (stock: 4). Beat loop runs from 1/4 to 32 beats (stock: 1/2 to 16).

### Set loops with the rotary

1. Hold **TAG TRACK/REMOVE** and turn the rotary to pick a size, 1/4 to 32 beats.
2. Still holding, push the rotary to start the loop.
3. Turn the rotary while it plays to resize it.
4. Hold **TAG TRACK/REMOVE** and push the rotary again to leave the loop.

The waveform shows the loop size once you turn or push the rotary, until shortly after you let go of the button. A short press still tags the track.

![Loop size shown on the waveform](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/loop.png)

### Instant vinyl release

In VINYL mode, letting go of the jog or pressing PLAY brings the track straight back to full speed. Choose **INSTANT** or **KNOB** (stock) under VINYL RELEASE on the SHORTCUT page.

### BPM, key and length in every list

Every track shows its BPM, key, length and artist, in larger text, with the selected row in blue and the loaded track highlighted. Tracks in your TAG LIST show in amber (raspberry in the LIGHT theme), so you can see what you've tagged.

Press **TAG TRACK/REMOVE** to tag the loaded track. A TAGGED badge confirms it beside the title, then shrinks to a small tag icon. Press again to remove the tag; the badge says UNTAGGED. This works on the deck screen, INFO, LINK INFO and PERFORM.

![TAGGED badge beside the track title](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/deck-tagged.png)

![Track list](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@80eae268896e472165ad09126f029ede71bcf714/img/browse-list.png)

#### Matching keys in BROWSE

Load a track on a single player to highlight compatible keys in green. With Gm loaded, look for Gm, B♭, Cm and Dm. KEY SHIFT moves the reference key with the track. With no track loaded and no linked reference, the list shows no matches.

Over LINK, Plus looks first for another player acting as master, then for the selected linked player. Played and tagged tracks keep their row colour, including the key. In LIGHT, played rows are violet.

![LIGHT browser with Gm playing and the compatible Bb key highlighted in green on row 07](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/browse-key-light.png)

### Choose the track list columns

Press **MENU** in TRACK, or **MENU → SORT** in a playlist. Under **BESIDE TITLE**, choose which field appears next to the track name.

- **FOLLOW SORT** shows the active sort field, or the artist if that field already has its own column.
- **ARTIST** keeps the artist visible when the sort changes.
- **REKORDBOX** uses the extra field selected for the exported USB.

In **COLUMNS**, switch ARTIST, BPM, KEY, TIME and COLOR TAG on or off. COLOR TAG controls the small rekordbox colour square. Hide ARTIST to give long titles more room. The player remembers the column switches and starts each session on FOLLOW SORT.

![COLUMNS panel](img/columns.png)

### Swipe for full-screen browsing

Swipe down on a list for 12 rows instead of 7; the deck info folds into one line with the waveform, time left, BPM and a MASTER key. Swipe up to bring it back. Every list folds, over LINK too.

![Full-screen browsing](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@80eae268896e472165ad09126f029ede71bcf714/img/browse-full.png)

With INFO on, the info column grows to show the track's comment. The deck's INFO page folds the same way, with five rows and the whole comment.

![Full-screen browsing with INFO on](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@80eae268896e472165ad09126f029ede71bcf714/img/info-full.png)

### Covers in the ALBUM list

BROWSE > ALBUM shows each album's cover where the stock player shows a disc, also over LINK.

### Track details while you browse

With INFO on in BROWSE, the selected track's BPM, key, length, rating, cues, artist, album and genre appear beside the list. Leave a track selected for about 1.5 seconds and any artist, album or genre name that runs out of room starts scrolling. Short values stay still. This works in the 7-row and 12-row views.

![Track info beside the list](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@80eae268896e472165ad09126f029ede71bcf714/img/info.png)

### Full track information page

INFO on the deck screen shows everything about the loaded track on one page, including its file format, such as "WAV 24-bit 48 kHz", its colour and its comment. Open the album or genre from here to go to its list.

![TRACK INFORMATION page](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@80eae268896e472165ad09126f029ede71bcf714/img/info-page.png)

### Full-screen TRACK FILTER

Hold **TRACK FILTER** in a track list for a full-screen filter page with large buttons:

- **BPM** and **RANGE**: step them with − and +, or tap the BPM to type it.
- **KEY**: all 24 keys at once; tap one to outline the keys that mix with it.
- **RATING**, **COLOR** and **MY TAG**, with **CLEAR** to switch every tag off.
- **MATCH MASTER**: the master player's BPM and key (see below).

Tick the lines you want. **MATCHES** counts the tracks that fit, and **CLOSE** lists them. Hold **RESET** to clear the filter, MATCH MASTER included.

![TRACK FILTER page](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/filter.png)

On the deck screen, hold **TRACK FILTER** to open this page.

### Match tracks to the master player

Tap **MATCH MASTER** on the filter page to take the master player's BPM and key as you hear them. It follows the master's next track while it is on. If the master's track has no key, only the BPM is used. For one-press access, set **TRACK FILTER TAP** in UTILITY to **MATCH MASTER**: a short press of TRACK FILTER on the deck screen then lists the matching tracks.

### Filter by rekordbox My Tags

MY TAG shows your four rekordbox My Tag categories side by side. Tick the tags you want and set each category to **AND** or **OR**.

![MY TAG page](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/mytag.png)

### Library opens when you plug in USB

With no track loaded, the library opens by itself when a USB drive is ready. It won't open over a track, a menu or PERFORM, or once you have tapped LINK. To open it yourself, set **USB AUTO BROWSE** in UTILITY to **OFF**. Before going back to an older Plus version, set it to **ON** again: older versions can read OFF as a different NEXT CUE or phase meter setting.

### Faster lists and reverse sort

Lists open as fast as on the stock player and scroll smoothly, also over LINK. For the fastest LINK lists, use 1.3.3 or newer on both players. Tap the blue heading to reverse the order, for example to put the highest BPM first. If the sort field has no visible column, tap its separate sort label. KEY groups relative pairs in Camelot order even when you display classic key names.

![Track list sorted by KEY with a blue arrow on the active heading](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/sort-key.png)

### Dark and light themes

Set **THEME** in UTILITY to **LIGHT** for a light screen everywhere, or keep **DARK**. Waveform colours are adjusted so they stay clear on the light page; covers stay as they are.

| | DARK | LIGHT |
|---|---|---|
| **DECK SCREEN** | ![Deck screen in DARK](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/dark-deck.png) | ![Deck screen in LIGHT](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@80eae268896e472165ad09126f029ede71bcf714/img/light-deck.png) |
| **PERFORM** | ![PERFORM page in DARK](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/dark-perform.png) | ![PERFORM page in LIGHT](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@80eae268896e472165ad09126f029ede71bcf714/img/light-perform.png) |
| **TRACK LIST** | ![Track list in DARK](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@80eae268896e472165ad09126f029ede71bcf714/img/dark-browse.png) | ![Track list in LIGHT](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@80eae268896e472165ad09126f029ede71bcf714/img/light-browse.png) |

### Coloured title strip and headers

In BROWSE, press **BACK** until the list shows USB, press **MENU** and choose **BACKGROUND COLOR**. The title strip and list headers take the colour, in the stock player's shades. Over LINK, another player's lists show that player's colour.

| DECK SCREEN | TRACK LIST |
|:---:|:---:|
| <img src="https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/header-deck.png" width="400" alt="Deck screen with the title strip in GREEN"> | <img src="https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/header-list.png" width="400" alt="Track list with the header row in GREEN"> |

![The title strip in each BACKGROUND COLOR, in DARK and LIGHT](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/header-colours.png)

### Quick settings on the SHORTCUT page

SHORTCUT opens the settings you change most during a set:

- **DISPLAY**: phase meter, waveform colour, MS READOUT and WAVE INFO
- **PLAYBACK**: hot cue auto load, quantize beat value, VINYL RELEASE and TAP TEMPO BOX
- **BROWSE**: the track list, playlists, search, matching tracks, MY SETTINGS and the key style

![SHORTCUT page](img/shortcut.png)

WAVEFORM COLOR can be changed at any time, even with no track loaded and no USB drive in.

### New settings in UTILITY

Hold **MENU** to open UTILITY. Your choices are kept when the player is off.

| Setting | Choices (default first) | What it does |
|---|---|---|
| **THEME** | DARK, LIGHT | [Dark or light screens](#dark-and-light-themes) |
| **PERFORM LAYOUT** | COMPACT, LARGE | [Size of the PERFORM pads](#compact-or-large-perform-pads) |
| **GATE CUE** | ON, OFF | [Hot cues from pause play while held, or play on](#gate-cue-for-hot-cues) |
| **NEXT CUE** | BARS, NAMES | [Bar counts or memory cue names](#memory-cue-names-in-next-cue) |
| **TRACK FILTER TAP** | OFF, MATCH MASTER | [Matching tracks with one press](#match-tracks-to-the-master-player) |
| **LINK DISPLAY ON MASTER** | HIDE, SHOW | [The other player's waveform while you are MASTER](#see-the-other-players-waveform) |
| **USB AUTO BROWSE** | ON, OFF | [Library opens when you plug in USB](#library-opens-when-you-plug-in-usb) |

### Touch controls without menus

| Tap | To |
|---|---|
| The time | Switch between time remaining and time played |
| The tempo range | Step through ±6, ±10, ±16 and WIDE (TAP TEMPO BOX on) |
| The BPM | Show one or two decimal places |
| The key | Turn key sync on or off |
| The eye beside P1 | Hide or show the track title |
| GATE CUE | Switch GATE CUE on or off |
| The band at the top | Step through the other player's waveform and phase meters 1 and 2 |
| NEXT CUE | Open the quick pads, switch them to BEAT JUMP and BEAT LOOP, then close them |
| A list's sort name | Reverse the order |

### exFAT sticks, with cue saving

Use exFAT sticks and drives as well as FAT32, and save hot cues and memory points to them.

- Keep some free space: on a nearly full exFAT stick a hot cue save can fail.
- The stick you update the player from must still be FAT32.

Built on the exFAT layer of Audi Étoffe's [XDJ-1000MK2 Firmware Patcher](https://github.com/AudiEtoffe/xdj-1000mk2-firmware-patcher), which reads exFAT sticks; Plus adds saving.

### Play WAV files stock refuses

Some programs write WAV files the stock player refuses (E-8305). Plus plays them if the audio is 16 or 24-bit, 44.1 or 48 kHz.

### Clear reasons when a track won't load

Where the stock player shows only "Unsupported file format." or a code, the ERROR card says what is wrong and what to do:

- **Sample rate too high / too low**: convert to 44.1 or 48 kHz
- **Bit depth too high / too low / not supported**: convert to 16 or 24-bit
- **Too many channels**: only mono or stereo files play
- **Floating-point WAV / WAV is not PCM audio**: convert to 16 or 24-bit PCM
- **AIFF type not supported**: convert to standard AIFF or WAV
- **Not an MP3 (Layer III) file**: convert to MP3 or WAV
- **WAV / AIFF file is damaged**: re-export or re-download it
- **File not found on the stick**: re-export it from rekordbox
- **File is damaged or incomplete**: re-export or re-copy it
- **The stick has file system errors**: back it up and reformat it
- **File is empty (0 bytes)**: re-export or re-copy it

These are in English only.

### EMERGENCY LOOP warnings explained

If the player goes into EMERGENCY LOOP, a red bar under the track position strip tells you why.

### New screens in your language

The new screens follow the LANGUAGE setting in UTILITY. A few short labels, such as NO USB, stay in English.

### Your own start-up logo or picture

Replace the Pioneer DJ start-up logo with your own logo or a full-screen picture (see [How to install](#1-patch-the-firmware)).

![Start-up screen](https://cdn.jsdelivr.net/gh/spotdgtl/xdj-1000mk2-plus@v1.3.5/img/boot.png)

## How to install

No firmware is provided here. You download the official firmware from AlphaTheta, and a small patcher turns it into XDJ-1000MK2 Plus on a Mac, Windows PC or Linux computer.

**You need:** a FAT32 USB stick and the official **v1.45** firmware from the [XDJ-1000MK2 Firmware page](https://support.alphatheta.com/en-US/articles/4404821857945). Unzip it to get `XDJ1KMK2.UPD`.

### 1. Patch the firmware

**On a Mac**

**Mac users:** The notarised app is version **1.3.6**. Run it online and check that it reports firmware **1.3.7** before updating your player. Offline, the Mac app still produces 1.3.6.

1. Download `XDJ-Plus-Firmware-Patcher-1.3.6.zip` from the [latest release](https://github.com/spotdgtl/xdj-1000mk2-plus/releases/latest), unzip it and move the app to Applications. It needs macOS 12 or newer and is notarised by Apple.
2. Open it, drop in `XDJ1KMK2.UPD` and click **Patch Firmware File**.
3. Click **Show in Finder** and copy `XDJ1KMK2.UPD` from the new `XDJ1KMK2-plus` folder to the top level of the USB stick. Do not rename it.

**On Windows**

1. Download `XDJ-Plus-Firmware-Patcher-1.3.7.exe` from the [latest release](https://github.com/spotdgtl/xdj-1000mk2-plus/releases/latest). It is made for 64-bit Windows 10 and 11, with nothing to install, but has not been tested on a Windows PC yet.
2. Open it. It is not signed yet, so if Windows says "Windows protected your PC", click **More info**, then **Run anyway**.
3. Drop in `XDJ1KMK2.UPD` and click **Patch Firmware File**.
4. Click **Show in Explorer** and copy `XDJ1KMK2.UPD` from the new `XDJ1KMK2-plus` folder to the top level of the USB stick. Do not rename it.

**On Linux**

Use the Python script below, or build the command-line patcher from the [patcher](patcher) folder. You need a C compiler, Python 3 (on Debian or Ubuntu: `sudo apt install build-essential python3`) and `xdj-patch-1.3.7.py` from the [latest release](https://github.com/spotdgtl/xdj-1000mk2-plus/releases/latest):

```
git clone https://github.com/spotdgtl/xdj-1000mk2-plus.git
cd xdj-1000mk2-plus/patcher
./build-linux.sh ~/Downloads/xdj-patch-1.3.7.py
./build/xdj-plus ~/Downloads/XDJ1KMK2.UPD
```

The new file is in the `XDJ1KMK2-plus` folder next to your original. For a start-up logo or picture, add `--logo` and a PNG before the file name.

Your original file is left untouched. Keep it: it is how you go back.

<details>
<summary><b>Use your own start-up logo or picture</b></summary>

<br>

In the Mac or Windows app, click **Choose Image…** or drop an image on the preview before you patch; **Use Default** brings back the Pioneer DJ logo. The image's shape decides how it is used:

- **A wide logo**, about three times as wide as tall or wider, such as 600 × 100, sits centred on black and fades in like the stock logo.
- **Any other image fills the 800 × 480 screen**, scaled and cropped equally on both sides, as the preview shows, without the fade.

Colours are simplified to fit, so flat artwork looks cleanest; transparent areas show as black. A picture with too much detail to fit is refused, and nothing is written. Tested in the emulator only.

</details>

<details>
<summary><b>Prefer Terminal, or on Linux? Use the Python script</b></summary>

<br>

The script makes the same file as the app. Download `xdj-patch-1.3.7.py` from the [latest release](https://github.com/spotdgtl/xdj-1000mk2-plus/releases/latest) and run:

```
python3 ~/Downloads/xdj-patch-1.3.7.py ~/Downloads/XDJ1KMK2.UPD
```

If macOS offers to install Apple's Command Line Tools, accept, then run the command again. The new file is in the `XDJ1KMK2-plus` folder next to your original. For a full-screen start-up picture, add `--fullscreen` and an 800 × 480 PNG:

```
python3 ~/Downloads/xdj-patch-1.3.7.py --fullscreen ~/Downloads/picture.png ~/Downloads/XDJ1KMK2.UPD
```

</details>

### 2. Update the player

As in AlphaTheta's [Firmware Update Guide](https://support.alphatheta.com/en-US/articles/4413945754649):

1. Turn the player off and unplug the USB stick, LINK cable and computer.
2. Hold **IN** and **RELOOP/EXIT** and turn the power on.
3. When the screen asks for a USB device, release the buttons and insert the stick.
4. Wait about three minutes for the update to finish. Do not turn the power off.
5. When it says the update is completed, turn the player off, remove the stick and turn it on again.

Repeat for each player.

## Updates

From 1.3 on, you don't need to download anything new from GitHub:

- **New firmware:** when you patch, the app fetches the newest Plus build, checks that it comes from this project, and uses it. The header shows which build you get.
- **New app versions:** the Mac and Windows apps check for a newer version of themselves and ask before updating. Your files are not changed.

Then repeat the install steps with the same official `XDJ1KMK2.UPD`, without going back to the stock firmware first. Patchers from 1.3.3 on replace the older Plus file for you. With the 1.3 ones, move or delete the old `XDJ1KMK2-plus` folder first, or they stop.

Patch with internet. Without it, the apps make the version built into them, which may not be the newest.

If you have 1.2 or older, download the app for your computer from the [latest release](https://github.com/spotdgtl/xdj-1000mk2-plus/releases/latest) once. The Python script and Linux patcher also fetch new firmware, but get new versions of themselves from the release page. [CHANGELOG.md](CHANGELOG.md) lists what changed in each version.

To hear about new versions, open the **Watch** menu at the top of this page, choose **Custom** and tick **Releases**.

## How to go back to the stock firmware

1. Copy your original `XDJ1KMK2.UPD`, the file you downloaded from AlphaTheta, to the top level of the USB stick, replacing the patched one. Do not rename it.
2. Update the player as when you installed. The update screen reads **MAIN Ver1.46 -> Ver1.45**; that is expected.

Repeat for each player. To check which firmware a player runs, open **UTILITY** and look at **VERSION No.**: Plus shows **Ver 1.45+**, the stock firmware **Ver 1.45**.

Once Plus is installed, the player accepts any `XDJ1KMK2.UPD` on the stick, older versions included, so only update with files you trust.

<details>
<summary><b>Installed 1.0 or 1.0.1 in November 2026?</b></summary>

<br>

Those first builds show **Ver 1.45** like the stock firmware, so the player skips your original file. Install 1.3.7 first, then go back as above.

</details>

## Support the project

XDJ-1000MK2 Plus is free. If it makes your sets better, you can [leave a tip](https://ko-fi.com/spotdgtl): tips go toward new features, bug fixes and answers to your questions. A tip is never required.

<a href="https://ko-fi.com/spotdgtl"><img src="https://storage.ko-fi.com/cdn/kofi2.png?v=3" height="50" alt="Buy me a coffee at ko-fi.com"></a>

## Credits

Loop sizing with the rotary, the instant vinyl release, WAV files with an extensible header and the reasons in the ERROR card follow features first made by CORTISOUL & KANIS-TA of [XDJmod.fyi](https://xdjmod.fyi). The code and the error texts in XDJ-1000MK2 Plus are our own.

Key shift and the 3-band waveform build on work from the [XDJ Mod Studio](https://github.com/inter55/xdj-mod-studio) project (MIT License, copyright (c) 2026 XDJ-700 Mods contributors).

exFAT support builds on the exFAT layer of the [XDJ-1000MK2 Firmware Patcher](https://github.com/AudiEtoffe/xdj-1000mk2-firmware-patcher) by Audi Étoffe (GNU General Public License, version 2 only, copyright (C) 2026 Audi Étoffe). Our modified version of that layer is published under the same licence in the [exfat-layer](exfat-layer) folder.

## License

XDJ-1000MK2 Plus is released under the [MIT License](LICENSE). The license covers this project's own work only, not Pioneer DJ / AlphaTheta firmware. The exFAT layer in the [exfat-layer](exfat-layer) folder is under the GNU General Public License, version 2 only (see its [LICENSE](exfat-layer/LICENSE) and [Credits](#credits)).

## Please note

This changes the firmware of your player and is done at your own risk. It is an independent project and is not affiliated with, or supported by, Pioneer DJ or AlphaTheta.

---

Screenshots were captured in an emulator. The cover art in them is made up for testing.
