# Kebijakan Keamanan

## Melaporkan kerentanan
Jika Anda menemukan masalah keamanan (termasuk pelanggaran privasi, XSS, atau data pribadi), silakan:

1. **Jangan buat issue publik** — ini bisa membahayakan pengguna anak
2. Email ke: security@wdscrew.my.id (atau contact maintainer)
3. Sertakan detail yang cukup untuk direproduksi
4. Berikan waktu yang wajar untuk diperbaiki sebelum publikasi

## Data pribadi
Proyek ini tidak mengumpulkan data pribadi anak:
- Tidak ada akun pengguna
- Tidak ada analytics yang melacak anak
- Semua data hanya di browser lokal (PWA offline)
- Suara dan konten statis saja

## Keamanan PWA
- HTTPS wajib (sudah di Cloudflare Pages)
- Service worker tidak mengakses API eksternal
- Tidak ada form atau input dari pengguna

## Perbaikan cepat
Jika ada celah, tolong laporkan melalui email di atas. Terima kasih! 🙏