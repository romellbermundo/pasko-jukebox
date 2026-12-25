# 🎄 Pasko Jukebox

<div align="center">

**PRESS PLAY. PASKO NA!**

*Happy Filipino Christmas songs, one after another.*

[🌐 Open Pasko Jukebox](https://romellbermundo.github.io/pasko-jukebox/) · [📦 Source Code](https://github.com/romellbermundo/pasko-jukebox)

</div>

> **Deployment note:** The live link works after GitHub Pages is switched on. See [Publishing](#-publishing-on-github-pages).

---

## 📑 Table of Contents

- [About](#-about)
- [How It Works](#-how-it-works)
- [Features](#-features)
- [Song List](#-song-list)
- [Getting Started](#-getting-started)
- [Publishing on GitHub Pages](#-publishing-on-github-pages)
- [Under the Hood](#-under-the-hood)
- [Make It Yours](#-make-it-yours)
- [Privacy and Limitations](#-privacy-and-limitations)
- [Credits](#-credits)
- [Version History](#-version-history)

---

## 📖 About

**Pasko Jukebox** is a small web page for a cheerful Filipino Christmas. Press Play once and the songs keep going. The mix favours big, feel-good favourites.

---

## 🔄 How It Works

```text
OPEN THE PAGE
      │
      ▼
  PRESS PLAY  ◄──────────┐
      │                  │
      ▼                  │
 SONG FINISHES           │
      │                  │
      ▼                  │
 NEXT SONG LOADS ────────┘
```

---

## ✨ Features

- **▶ Autoplay next:** when a song ends, the next one starts. After the last, it loops to the first.
- **⏭ Back and Next:** move through the list.
- **🔀 Shuffle:** mix the order and start fresh.
- **👆 Tap a title:** jump straight to any song.
- **⚠ Skip on error:** a video that can't be embedded is passed over.
- **🌟 Paskong Pinoy design:** red, green and gold, with parols, palm trees, a belen under a nipa roof and Isaiah 9:6.
- **🔗 Share with your friends:** one tap to share or copy the link.
- **📱 Made for phones:** large buttons, and on tall screens the video stays in view while you browse.

---

## 🎵 Song List

| # | Song | Artist |
|---|---|---|
| 1 | Star ng Pasko | Aiza Seguerra, Juris, Yeng Constantino, Carol Banawa |
| 2 | Da Best ang Pasko ng Pilipino | ABS-CBN Music All Star |
| 3 | Pasko sa Pinas | Yeng Constantino |
| 4 | Ngayong Pasko Magniningning ang Pilipino | Gary Valenciano and Toni Gonzaga |
| 5 | Thank You for the Love | ABS-CBN All Stars |
| 6 | Magkasama Tayo sa Kwento ng Pasko | Sarah Geronimo, Bamboo, Lea Salonga and friends |
| 7 | Lumiliwanag ang Mundo sa Kwento ng Pasko | All-Star Cast |
| 8 | Thank You, Ang Babait Ninyo | Lyca, Darren, Juan Karlos, Darlene |
| 9 | Isang Pamilya Tayo Ngayong Pasko | Lea Salonga, Sarah Geronimo, Bamboo, Sharon Cuneta and friends |
| 10 | Pasko ang Pinakamagandang Kwento | Mika Salamanca, Brent Manalo, ABS-CBN All Star |
| 11 | Sa Araw ng Pasko | All-Star Cast |
| 12 | Paskuhan Medley | APO Hiking Society and friends |
| 13 | Noche Buena | Marco Sison |
| 14 | Ikaw ang Liwanag at Ligaya | ABS-CBN All Stars |
| 15 | Halina't Sumayaw | Romell's pick |

---

## 🚀 Getting Started

No install, build step or account is needed. To run it on your computer (with Python 3):

```bash
git clone https://github.com/romellbermundo/pasko-jukebox.git
cd pasko-jukebox
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). Double-clicking `index.html` may not play the videos, because YouTube expects a web address.

---

## 🌐 Publishing on GitHub Pages

1. Make the repository **Public** (needed for Pages on the free GitHub plan).
2. Open **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**.
4. Pick **main** and **/ (root)**, then **Save**.
5. Wait a few minutes, then open the live link.

---

## 🔬 Under the Hood

The code lives in `index.html`: HTML, CSS and plain JavaScript.

| Piece | Job |
|---|---|
| `songs` | The list: YouTube video ID, title, artist |
| `order` | The play order, as positions in `songs` |
| `pos` | Where you are in `order` |
| `go(p)` | Loads the song at `p`, wrapping around both ends |
| `onStateChange` | Calls `go(pos + 1)` when a video ends |
| `onError` | Skips a broken video, and stops after too many in a row |

**The key idea:** Shuffle rearranges `order`, not `songs`. The list on screen stays put while the play order changes. It uses a Fisher-Yates shuffle, which gives every order an equal chance.

The player itself is the [YouTube IFrame Player API](https://developers.google.com/youtube/iframe_api_reference).

---

## 🎨 Make It Yours

Add a line to `songs` in `index.html`:

```js
["VIDEO_ID", "Song title", "Artist"],
```

The video ID is the part after `v=` in a YouTube link.

---

## 🔒 Privacy and Limitations

- The page itself asks for no sign-in and saves nothing. The embedded YouTube player follows YouTube's own privacy terms and may show ads.
- An internet connection is required.
- Videos can be removed or blocked by their owners or by region.
- Phones may pause playback when the screen locks or you switch apps.

---

## 🙏 Credits

Songs and videos belong to their artists, composers and publishers. This page only plays them through YouTube.

**Project:** Romell Bermundo, built with help from Claude.

---

## 🏷️ Version History

### v3.8.1 — The right version

- Swapped the Halina't Sumayaw video.

### v3.8.0 — Sayaw!

- Added Halina't Sumayaw, for fifteen songs.

### v3.7.0 — Clean screen

- YouTube captions are switched off in the player.

### v3.6.0 — A busy, happy night

- A livelier scene: scattered parols, leaning palms, shepherds, animals and the Three Kings.

### v3.5.1 — Green means play

- The Play button is now green.

### v3.5.0 — Easier to read

- Slightly lighter cards, with bigger and brighter song and artist names.

### v3.4.0 — Deep maroon

- Darker maroon background and quieter song cards.

### v3.3.0 — Rosy cards

- Song cards a shade above the background. Green is kept for the buttons.

### v3.2.0 — Soft glow

- Soft red glows behind the page and plain green cards.

### v3.1.0 — More sparkle

- Richer Christmas scene (capiz-style parols, belen, church, string lights, poinsettias) and more gradients.

### v3.0.0 — Paskong Pinoy

- Red, green and gold theme with a tropical Christmas scene. No more snow.

### v2.1.0 — A little Harmonia

- New winter look inspired by Harmonia Hymns, with a share button.

### v2.0.0 — Silent night, happy songs

- New mobile-friendly Christmas design with a small nativity scene.

### v1.3.0 — Liwanag

- Added Ikaw ang Liwanag at Ligaya, for fourteen songs.

### v1.2.0 — Yeng!

- Added Pasko sa Pinas by Yeng Constantino, for thirteen songs.

### v1.1.0 — Bigger favourites

- Removed Kumukutikutitap, Himig ng Pasko and Christmas in Our Hearts.
- Added six songs, for twelve in total.

### v1.0.0 — Pasko na!

- First jukebox: nine songs, autoplay next, Back, Next and Shuffle.
