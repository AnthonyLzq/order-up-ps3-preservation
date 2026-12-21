# Order Up!! PS3 Preservation (2012)

Working preservation and playability restoration for **Order Up!!** (2012, PlayStation 3, SuperVillain Studios / Ignition / Funbox), tested on a PS3 4.93 CEX with PS3HEN 3.5.0 and webMAN MOD 1.47.50e.

- Portfolio guide: https://www.anthonylzq.dev/preservation/order-up/
- Archive.org item: https://archive.org/details/order-up-ps3-preservation-pack

## Contents

- `preservation-guides/order-up.md` - the working configuration: verified EU BLES01470 ISO and its makeps3iso rebuild with SHA-256, install over HEN + webMAN with curl, the problem/fix table and the disc notes.
- `configs/order-up/` - the preserved PS3 disc assets (ICON0, PIC1 background art, SND0 sound) with per-file destinations in its README.
- `CHECKSUMS.txt` - SHA-256 of the Archive.org item files; verify with `shasum -a 256 -c CHECKSUMS.txt`.

## Sources

- Original master: `01_Order Up!! (Europe) (En,Fr,De,Es,It).iso` (1,347,747,840 bytes), SHA-256 `f33c8d05185e41fbc8023dd88ed309a11171008f0815fd36a99db2cb96d3d10e`, BLES01470.
- Rebuilt mountable copy: `02_Order Up (rebuild).iso` (1,078,347,776 bytes), SHA-256 `e67a8b8349ee96fff0826b0227f7666bf86b6c79a13cecf283f92feb9959452a` (extractps3iso + makeps3iso from bucanero/ps3iso-utils).
- Research dossier: `order-up-dossier.md` in the Archive.org item.

## Notes

No configuration file is installed (PS3 saves live on the console). Use curl for FTP uploads to webMAN's server, not lftp. No Steam Input layout: the game uses the native PS3 gamepad (DualShock 3; Move optional).
