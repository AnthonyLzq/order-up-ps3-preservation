# configs/order-up - file destinations

This folder holds the preserved PS3 disc assets and the notes for Order Up!! (PS3, BLES01470).
There is no game configuration file to install: the game takes no external config, and PS3 saves
live on the console. These are the cover/manual assets for the archive item, the mirror repo and
the portfolio card.

| File | Destination | Purpose |
|---|---|---|
| `covers/PIC1.PNG` | archive item, mirror `covers/`, portfolio `src/static/images/preservation/order-up/` | Official 1920x1080 background art, extracted from `PS3_GAME/PIC1.PNG` inside the disc image |
| `covers/pic1-1920x620.png` | portfolio card cover (`order-up.md`) | Center crop of PIC1 to the card's ideal 1920x620 |
| `covers/ICON0.PNG` | mirror + portfolio | Official 320x176 in-game icon (`PS3_GAME/ICON0.PNG`) |
| `covers/SND0.AT3` | archive item (optional) | Menu sound from the disc (`PS3_GAME/SND0.AT3`, ATRAC3) |

The ISO itself is not stored here: the original master and the rebuilt mountable copy live in the
archive.org item (`order-up-ps3-preservation-pack`). Install notes are in
`preservation-guides/order-up.md`.
