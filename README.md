# 🎄 Pasko Jukebox

[![Pasko Jukebox and a Filipino parol](./.github/readme/banner.webp)](./.github/readme/banner-full.webp)

<div align="center">

**PRESS PLAY. PASKO NA!**

*Happy Filipino Christmas songs, one after another.*

[🌐 Open Pasko Jukebox](https://pasko-jukebox.pages.dev/) · [📦 Source Code](https://github.com/romellbermundo/pasko-jukebox)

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
| 2 | Mary's Boy Child | Jose Mari Chan |
| 3 | Pasko na Naman (O Kay Tulin ng Araw) | Janet Basco |
| 4 | Pasko ng Madla | Mabuhay Singers |
| 5 | Payapang Daigdig ☾ | Ogie Alcasid |
| 6 | Thank You for the Love | ABS-CBN All Stars |
| 7 | Magkasama Tayo sa Kwento ng Pasko | Sarah Geronimo, Bamboo, Lea Salonga and friends |
| 8 | Lumiliwanag ang Mundo sa Kwento ng Pasko | All-Star Cast |
| 9 | Thank You, Ang Babait Ninyo | Lyca, Darren, Juan Karlos, Darlene |
| 10 | Oyayi ☾ | Fr. Arnel Aquino, SJ |
| 11 | Isang Pamilya Tayo Ngayong Pasko | Lea Salonga, Sarah Geronimo, Bamboo, Sharon Cuneta and friends |
| 12 | Pasko ang Pinakamagandang Kwento | Mika Salamanca, Brent Manalo, ABS-CBN All Star |
| 13 | Sa Araw ng Pasko | All-Star Cast |
| 14 | Paskuhan Medley | APO Hiking Society and friends |
| 15 | Simbang Gabi ☾ | Ateneo Glee Club |
| 16 | Noche Buena | Marco Sison |
| 17 | Ikaw ang Liwanag at Ligaya | ABS-CBN All Stars |
| 18 | Halina't Sumayaw | Romell's pick |
| 19 | Family is Love | ABS-CBN All Stars |
| 20 | Emmanuel ☾ | Bukas Palad Music Ministry |
| 21 | Just Love Ngayong Christmas | ABS-CBN All Stars |
| 22 | Family is Forever | ABS-CBN All Stars |
| 23 | Andito Tayo Para sa Isa't Isa | ABS-CBN All Stars |
| 24 | Tayo ang Ligaya ng Isa't Isa | ABS-CBN All Stars |
| 25 | Noong Paskong Una ☾ | Bukas Palad Music Ministry |
| 26 | Our Stories Shine This Christmas | ABS-CBN Music All Star |
| 27 | Love, Joy, Hope: Sabay Tayo Ngayong Pasko | ABS-CBN All Stars |
| 28 | Share the Blessing | ABS-CBN All Stars |
| 29 | Isang Puso Ngayong Pasko | GMA Kapuso stars |
| 30 | Ang Aking Pasko ☾ | Bukas Palad Music Ministry |
| 31 | Love Together, Hope Together | GMA Kapuso stars |
| 32 | Love is Us this Christmas | GMA Kapuso stars |
| 33 | Feeling Blessed Ngayong Pasko | GMA Kapuso stars |
| 34 | Sabik na Sabik sa Pagdating ng Pasko | Mabuhay Singers |
| 35 | Himig ng Hangin ☾ | Bukas Palad Music Ministry |
| 36 | A Christmas Praise | Bukas Palad Music Ministry |
| 37 | Tuloy na Tuloy Pa Rin ang Pasko | APO Hiking Society |
| 38 | Kampana ng Simbahan | Melodia |
| 39 | Namamasko (Sa May Bahay) | Traditional carol |
| 40 | Bituin ☾ | Bukas Palad Music Ministry |
| 41 | Pamaskong Anyaya | Bukas Palad Music Ministry |
| 42 | Pasko Na! | Bukas Palad Music Ministry |
| 43 | Ang Pasko ay Sumapit | Bayanihan Philippine Dance Company |
| 44 | Ang Pasko'y Sumapit na Naman (Medley) | Paskong caroling |
| 45 | Gumising ☾ | Bukas Palad Music Ministry |

☾ = a slower song. Every 5th song is one, also when you shuffle.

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
["VIDEO_ID", "Song title", "Artist"],            // add "slow" as a 4th item for a slow song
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

## 🚩 Checkpoints

Each link opens the project as it was at that version.

| Version | What changed | Files |
|---|---|---|
| v1.0.0 | Add Pasko Jukebox and full README | [45e6c7a](https://github.com/romellbermundo/pasko-jukebox/tree/45e6c7a) |
| v1.1.0 | Swap three songs and add six more | [ac03d24](https://github.com/romellbermundo/pasko-jukebox/tree/ac03d24) |
| v1.2.0 | Add Pasko sa Pinas | [c13b465](https://github.com/romellbermundo/pasko-jukebox/tree/c13b465) |
| v1.3.0 | Add Ikaw ang Liwanag at Ligaya | [74aed10](https://github.com/romellbermundo/pasko-jukebox/tree/74aed10) |
| v2.0.0 | Redesign: mobile-friendly Christmas look with nativity scene | [7ad5dd1](https://github.com/romellbermundo/pasko-jukebox/tree/7ad5dd1) |
| v2.1.0 | Restyle after Harmonia Hymns winter theme | [5a0e731](https://github.com/romellbermundo/pasko-jukebox/tree/5a0e731) |
| v3.0.0 | Red and green Paskong Pinoy theme with parols and belen | [18c88f4](https://github.com/romellbermundo/pasko-jukebox/tree/18c88f4) |
| v3.1.0 | Richer Christmas scene and gradients | [8f64722](https://github.com/romellbermundo/pasko-jukebox/tree/8f64722) |
| v3.2.0 | Soft red glows and plain green cards, like the blue theme | [ce539d6](https://github.com/romellbermundo/pasko-jukebox/tree/ce539d6) |
| v3.3.0 | Light red song cards, green only on buttons | [3f796f1](https://github.com/romellbermundo/pasko-jukebox/tree/3f796f1) |
| v3.4.0 | Deep maroon background and quieter cards | [6140632](https://github.com/romellbermundo/pasko-jukebox/tree/6140632) |
| v3.5.0 | Lighter cards and more readable names | [27a3215](https://github.com/romellbermundo/pasko-jukebox/tree/27a3215) |
| v3.5.1 | Make the Play button green | [4a94224](https://github.com/romellbermundo/pasko-jukebox/tree/4a94224) |
| v3.6.0 | Livelier nativity scene | [a602b33](https://github.com/romellbermundo/pasko-jukebox/tree/a602b33) |
| v3.7.0 | Turn off captions in the player | [8bae10d](https://github.com/romellbermundo/pasko-jukebox/tree/8bae10d) |
| v3.8.0 | Add Halina't Sumayaw | [fe0edcd](https://github.com/romellbermundo/pasko-jukebox/tree/fe0edcd) |
| v3.8.1 | Use the preferred Halina't Sumayaw video | [85b479e](https://github.com/romellbermundo/pasko-jukebox/tree/85b479e) |
| v4.0.0 | Triple the playlist to 45, with a slower song every 5th | [944e779](https://github.com/romellbermundo/pasko-jukebox/tree/944e779) |
| v4.1.0 | Swap out the Paskong Pilipino themed songs | [45c38c1](https://github.com/romellbermundo/pasko-jukebox/tree/45c38c1) |
| v4.2.0 | Swap secular songs for traditional carols | [205a686](https://github.com/romellbermundo/pasko-jukebox/tree/205a686) |
| v5.0.0 | New cover art: parol over the belen at dusk | [8a93742](https://github.com/romellbermundo/pasko-jukebox/tree/8a93742) |
| v5.1.0 | Add more flair to the cover art | [317f505](https://github.com/romellbermundo/pasko-jukebox/tree/317f505) |

## 🏷️ Version History

### v5.1.0 — More flair

- Light rays from the big parol, fiesta lights, fireworks and a shooting star.

### v5.0.0 — New cover art

- A dusk scene with a giant parol over the belen, in place of the old drawing.

### v4.2.0 — Back to the carols

- Swapped five of the more secular songs for traditional carols and a hymn.

### v4.1.0 — Fresh lyrics

- Swapped out five songs built on the "Paskong Pilipino" theme. Still 45, with every 5th one slower.

### v4.0.0 — Three times the Pasko

- 45 songs: 36 upbeat and 9 slower ones.
- Every 5th song is a slower one, also after Shuffle.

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
