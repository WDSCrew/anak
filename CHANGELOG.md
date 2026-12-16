d890484 2026-12-14 Initial: anak site
4853b89 2026-12-14 Update: Tambah teks Hafsya, ganti Suara jadi Buah-buahan
0170241 2026-12-14 Fix: Responsive grid untuk mobile (auto-fit minmax 100px)
8ed1204 2026-12-14 Unify Shapes & Fruits layout to match Animals (emoji cards, same padding, TTS desc)
5da59a3 2026-12-14 Add PWA: manifest.json, sw.js, icons, fullscreen support
992ed61 2026-12-14 Add PWA icon PNGs (72-512px)
e7fa1c0 2026-12-14 Shapes: hapus deskripsi, tampilkan hanya emoji & nama
4e9260a 2026-12-14 Add Angka menu (1-10) dengan visual apel untuk counting
68c899d 2026-12-14 Add bilingual support (ID/EN) for all menus with language switcher
d092ca5 2026-12-14 Simplify Fruits & Numbers: hapus warna & jumlah apel, hanya emoji + nama
52dd88c 2026-12-14 Fix: tambah renderAnimals() di setLang() agar bahasa hewan berubah
7fb0d5d 2026-12-14 Add Family menu: Papa, Mama, Kakak, Adik, Kakek, Nenek, Paman, Bibik
e79255a 2026-12-14 Home: 2 kolom; Family: grid seperti Buah; Bibik → Bibi
84fccf0 2026-12-14 Animal sounds: Web Audio API (realistic synthesis, no TTS)
3564997 2026-12-14 Fix animal sounds: more natural Web Audio synthesis
3780837 2026-12-14 Replace Web Audio synthesis with real animal sound MP3s (CC0 from Internet Archive)
b78cf5d 2026-12-14 Fix syntax error: remove leftover Web Audio code breaking navigation
2d9df44 2026-12-14 Fix: stop previous animal sound when new one clicked (no overlap)
3f3df7a 2026-12-14 Add floating home button (FAB) - visible on all screens except home
104f3a6 2026-12-14 Expand data: Numbers 1-20, Colors 19, Fruits 24, Family 16
4bdf600 2026-12-14 Fix numbers: remove emoji overflow, use styled text numbers 1-20, remove apple count
f8f443e 2026-12-14 Add white color, fix fruits (14 items), restore family (8), limit animal sounds to 3s
7fe142f 2026-12-14 Replace animal emojis with real photos from Unsplash
6b7086f 2026-12-14 Revert animals to emoji (photos looked bad)
545dbc3 2026-12-14 Update app icon to cute girl illustration (SVG + PNG icons)
4e248fb 2026-12-14 Add new menus: Makanan (20 items) and Transportasi (20 items)
5df6ca7 2026-12-14 Fix language switcher for Foods and Transport menus
d6ce643 2026-12-14 Bump SW cache version to v2 for new menus
99a5694 2026-12-14 Add 3 fruits: Lemon, Jeruk Nipis (Lime), Pir (Pear)
642e409 2026-12-14 Change animal emojis to full body versions
5f9d087 2026-12-14 Change chicken emoji to rooster 🐓 (full body)
80d5379 2026-12-14 Add new Hijaiyah menu (28 Arabic letters)
4138335 2026-12-14 Add Lam Alif (لا) to Hijaiyah menu
7f4e241 2026-12-14 Fix Hijaiyah: move Lam Alif before Hamzah, remove transliteration & bilingual
9135b6e 2026-12-14 Add 18 new animals (total 27)
6f62470 2026-12-14 Add new Profesi menu with 20 professions
7bba8ff 2026-12-14 Remove professions without person emojis (keep 14)
29e81c2 2026-12-14 Add Detektif (🕵️) to Profesi menu
f5e3fa5 2026-12-14 Fix animal sounds: only 9 animals with existing sound files, others silent
50ba6f0 2026-12-14 Add sound files for all 27 animals (downloaded from Internet Archive)
2fdd503 2026-12-15 Fix Hijaiyah card style to match others; compact main menu for mobile
b377247 2026-12-15 Responsive menu grid (3-5 cols); Hijaiyah TTS uses Arabic pronunciation
153f345 2026-12-15 Increase menu button size on mobile (minmax 100px -> 3 cols)
867d84c 2026-12-15 Reorder animals: domesticated/farm/pet first, then wild animals
189f672 2026-12-15 Add two new menus: Hewan Laut (18) and Serangga (17)
127cae4 2026-12-15 Add three new menus: Burung (17), Sayuran (17), Ekspresi (18)
43ecaa2 2026-12-15 Move vegetables (Broccoli, Carrot, Corn) from Makanan to Sayuran menu
18509fe 2026-12-15 Fix sayuran: remove items without proper emojis (Labu, Kembang Kol, Bayam), add 6 new with emojis
7c3bcbd 2026-12-15 Remove Phoenix (mythical) from birds, fix duplicate name Burung Hantu → Burung Hitam
f78a7ee 2026-12-15 Remove non-insects from Serangga: Bakteri, Keong, Cacing, Jaring Laba-laba
e6ac2e0 2026-12-15 Add 10 new food items to Makanan menu (Burger, Pizza, Sosis, Nugget, Salad, Teh, Jus, Siomay, Sate)
44c080b 2026-12-15 Add 25 new transport items to Transportasi menu (Traktor, Ambulans, Mobil Pemadam, Mobil Polisi, Van, Monorel, Kereta Gunung, Gondola, Kereta Kabel, Suspension Railway, Ferry, Canoe, Rowboat, Kapal Besar, dan lain-lain)
cf6697f 2026-12-15 Rename Bawang to Bawang Bombay di menu Sayuran
eb22d1c 2026-12-15 Reorder main menu by category (Hewan, Manusia, Makanan, Transportasi, Dasar, Agama)
f936bcc 2026-12-15 Group Makanan, Buah, and Sayuran together in main menu
fdf601d 2026-12-15 Remove Ngengat (Moth) from Sayuran menu
ccb5352 2026-12-15 Reorder main menu: Keluarga, Profesi, Ekspresi, Buah, Sayuran, Makanan, Hewan, Hewan Laut, Burung, Serangga
91c00f7 2026-12-15 Add 7 new professions to Profesi menu (Perawat, Pegawai Kantor, Pekerja Pabrik, Penyanyi, Aktor, Nelayan, Teknisi)
7d05b96 2026-12-15 Remove Nelayan and Teknisi from Profesi menu
d02833b 2026-12-15 Remove Alpukat (Avocado) from Sayuran menu
5468aee 2026-12-15 Remove Nugget from Makanan menu
e6c774f 2026-12-15 Fix Sea Animals: Lobster name, Anjing Laut (was Lumba-lumba Laut), remove Cumi Raksasa
df0d862 2026-12-15 Add Cacing and Kepik to Serangga menu
2b71d9c 2026-12-15 Remove Kepik from Serangga menu
3912270 2026-12-15 Add Struk (Ostrich) to Burung menu
9168b3e 2026-12-15 Change Burung Hitam to Gagak, replace Struk with Dodo
f407001 2026-12-15 Add Belalang and Siput to Serangga menu (note: 🦗 duplicate emoji with Jangkrik)
0cae001 2026-12-15 Remove Kereta Expres, Kereta Ringan, Monorel, Kereta Gunung from Transportasi menu
cfcbd8a 2026-12-15 Remove Bus Layanan, Bus Troli, Kereta, Stasiun Kereta, Pesawat Terbang/Pesawat Turun from Transportasi menu
920d9a4 2026-12-15 Add Ikan Buntal (Pufferfish) to Sea Animals menu
b473ef3 2026-12-15 Add 🦪 Abalone (Kerang baru) to Sea Animals menu
31943f1 2026-12-15 Rename 🦪 entry from Kerang to Abalone for clarity
de09c8b 2026-12-15 Add soundType to bird entries and verify animalSounds has bird sounds
ecbabc4 2026-12-15 Add soundType and animalSounds entries for all 17 bird species
94341c7 2026-12-15 Make celebration show emoji of pressed card across all grids
d34fec2 2026-12-15 fix: show the pressed card emoji in celebration
958a9b6 2026-12-15 feat: play bird calls when a bird card is tapped
f8c512b 2026-12-15 feat: add a chirp for the generic bird card
aeae28f 2026-12-16 fix: chick and duckling sounds now distinct from chicken/duck
ad0ace8 2026-12-16 fix: bird sounds now play from dedicated bird.mp3
8946c89 2026-12-16 fix: each bird card plays its own species-specific sound
4a04c01 2026-12-16 fix: bird card click now reloads the correct sound source
8312ae5 2026-12-16 feat: replace chick and duckling sounds with actual baby bird recordings
db6865e 2026-12-16 fix: trim leading/trailing silence from all sound files
---

## Riwayat (2026-12-16)

### Dokumentasi
- `93e61bb` - docs: expand README with full per-menu content listing
- `68d85e8` - docs: add README with app overview, features, and structure
- `b116c83` - docs: add CHANGELOG.md with full commit history

### Fitur
- `db6865e` - fix: trim silence from all sound files

### Perubahan sebelumnya
- `189f672` - feat: add two new menus (Hewan Laut and Serangga)
- `d890484` - feat: initial anak site setup
