# Dunia Anak - Hafsya

Situs belajar anak interaktif berbasis web (PWA) yang mengajarkan berbagai konsep — hewan, burung, buah, sayuran, transportasi, profesi, angka, warna, bentuk, keluarga, hijaiyah, ekspresi — lewat kartu emoji dengan suara dan animasi kegembiraan.

**Live:** https://anak.wdscrew.my.id

## Fitur

- **15 menu belajar** — Hewan (28), Burung (17), Buah (17), Sayuran (19), Makanan (25), Transportasi (34), Profesi (20), Hewan Laut (19), Serangga (15), Ekspresi (18), Hijaiyah (30 huruf), Keluarga (8), Angka (1-20), Warna (21), Bentuk (9).
- **Suara asli** — setiap hewan/burung punya file MP3 asli (CC0 dari Internet Archive). Klik kartu → suara hewan/burung berbunyi.
- **TTS** — nama kartu dibaca dengan Text-to-Speech (Indonesia/Inggris, bergantung pada pengubahan bahasa).
- **Celebration emoji** — saat kartu ditekan, emoji tersebut muncul animasi.
- **Bilingual ID/EN** — tombol pengubahan bahasa; semua menu terjual dugaan dua bahasa.
- **PWA** — bisa diinstall di HP (manifest, service worker, ikon 72–512px), offline caching.
- **Responsif** — grid menyesuaikan layar HP/desktop.
- **Floating home button** — tombol home melayang di semua layar selain home.

## Struktur Repo

```
├── index.html          # Aplikasi utama (HTML+CSS+JS, satu file)
├── manifest.json       # PWA manifest
├── sw.js               # Service worker (cache offline)
├── CHANGELOG.md        # Riwayat commit (auto-generated)
├── icons/              # Ikon PWA (SVG + PNG 72–512px)
└── sounds/             # 41 file MP3 suara hewan/burung
```

## Cara Menjalankan

**Local development:**

```bash
cd anak-repo
python3 -m http.server 8000
# Buka http://localhost:8000
```

Catatan: service worker & audio butuh HTTPS atau localhost. Untuk PWA install di HP, deploy via HTTPS (Cloudflare Pages).

**Deploy otomatis:** push ke branch `main` → Cloudflare Pages otomatis build & deploy ke `anak.wdscrew.my.id`.

## Kontribusi

Semua perubahan di-commit & push ke `main` otomatis deploy. Pastikan `CHANGELOG.md` di-update manual atau regenerate dengan `git log`.

## Lisensi

Kode: lihat file repo. Suara MP3: CC0 (Public Domain) dari Internet Archive (Sound_Effects, animals-and-birds-sound-effects).

## Riwayat

Lihat [CHANGELOG.md](CHANGELOG.md) atau tag GitHub: `v0.1.0` (awal), `v0.2.0` (menu baru), `v0.3.0` (perbaikan suara).