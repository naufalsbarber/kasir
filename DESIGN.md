# DESIGN.md — Kasir Naufal's Barber

Sistem desain kasir digital Naufal's Barber (Jl. Ahmad No. 09, Pamoyanan, Cicendo, Bandung).
Diturunkan dari UI yang ada di `index.html` (versi "gaya ref", Des 2026). Bukan salinan brand lain.
Nilai yang ditandai *(tebakan)* belum diuji di HP kasir asli.

## Overview
- Pemakai: kasir/kapster di HP Android, sering sambil berdiri, layar diterangi lampu barbershop. Owner memantau dari jauh.
- Tugas utama per layar: catat transaksi secepat mungkin, tutup kas tanpa salah hitung.
- Karakter: terang dan lega, permukaan putih di atas krem hangat, aksi hitam berbentuk kapsul, emas hanya untuk aksen.
- Momen khas: kartu hitam "nota" untuk angka pemasukan + garis putus-putus emas (sobekan nota) di atas total.

## Colors
| Token | Hex | Peran |
|---|---|---|
| `--bg` | `#f4f1ec` | Latar aplikasi, header, sheet |
| `--card` | `#ffffff` | Kartu, list, input, chip |
| `--track` | `#ebe6dd` | Track segmen, lingkaran inisial |
| `--ink` | `#1b1916` | Teks utama, tombol utama, kartu nota, menu bawah |
| `--cream` | `#f3eee1` | Teks di atas ink |
| `--gold` | `#a8895a` | Hanya garis/dekorasi (kontras rendah, jangan untuk teks) |
| `--gold2` | `#c9ad7c` | Aksen di atas ink (label kartu nota, inisial terpilih) |
| `--gold-ink` | `#7a5c2e` | Teks emas di atas terang (harga, link) — 6,18:1 di putih |
| `--muted` | `#675f52` | Teks sekunder — 5,59:1 di `--bg` |
| `--ok` | `#2f6b42` | Status berhasil, angka bersih |
| `--bad` | `#a23c30` | Error field, selisih minus |
| `--warn` | `#8a5d18` | Peringatan |

Aturan: kontras teks ≥ 4,5:1 (hitung, jangan kira). Hierarki dari ukuran dan tebal, bukan dari memucatkan teks.

## Typography
- Display/brand: **Josefin Sans** 600–700 — hanya nama toko dan judul brand.
- Body & angka: **Plus Jakarta Sans** 400–700 (fallback Manrope, sistem). Angka uang pakai `tabular-nums`.
- Skala: judul layar 26/700 · judul kartu 17/700 · angka besar 40+/700, tracking -0.02em · body 15–16/500 · caption 13/500.
- Huruf: sentence case. Tidak ada label kapital semua, berat maksimal 700.

## Layout
- Satu kolom, lebar maks 560px, padding sisi 16px. Grid layanan 2 kolom, gap 12.
- Jarak antar-grup > jarak di dalam grup (grup: Kapster / Pembayaran / Pelanggan).
- Header lengket (translucent), menu bawah melayang; konten diberi padding bawah 104px + safe-area.
- Semua tepi memakai `env(safe-area-inset-*)`.

## Elevation and depth
- Kartu: border transparan + `--shadow-border` (ring 5% + bayangan lembut). Hover (hanya `@media (hover:hover)`) → `--shadow-border-hover`.
- Header: `rgba(244,241,236,.82)` + `backdrop-filter: blur(18px) saturate(160%)`. Fallback padat di `prefers-reduced-transparency`.
- Menu bawah: pil `rgba(27,25,22,.92)`, bayangan `0 10px 30px rgba(20,14,6,.28)`.
- Sheet (form transaksi, tutup kas) di atas scrim gelap; `overscroll-behavior: contain`.

## Shapes
- Kartu 22px · kartu nota 24px · stat/kasirbar 20px · sheet 28px atas · input 14px · bayar 18px.
- Tombol, chip, pill, datebar, menu: kapsul (999px).
- Garis laci/sub-baris: 8px.

## Components
- **Tombol utama** `.btn.gold`: kapsul hitam, tinggi 52, teks cream. Satu per layar.
- **Tombol sekunder** `.btn.ghost`: putih, border `--line`. `.btn.sm` tinggi 40.
- **Kartu layanan**: putih, nama 17/700, harga 20/700 `--gold-ink`, tombol bulat hitam "+" 32px di kanan bawah. "Layanan lain" = kartu bergaris putus.
- **Chip kapster**: kapsul putih + lingkaran inisial 32px. Terpilih = hitam, inisial emas.
- **Pilih bayar**: dua kartu 64px dengan radio bulat; terpilih = border ink 2px + radio terisi.
- **Kartu nota** `.sum`: ink, label `--gold2`, angka besar cream, garis putus emas, 3 kolom Pelanggan/Tunai/QRIS.
- **Kasirbar**: "Kasir sekarang" + tombol "Ganti kasir".
- **Error field** `.ferr`: teks `--bad` + ikon alert di bawah field, border field merah, `role="alert"`, fokus ke error pertama.
- **Toast**: hanya konfirmasi singkat, `role="status"` `aria-live="polite"`. Bukan tempat error.
- **Menu bawah**: 5 item dengan ikon + label (label wajib), terpilih = latar putih 12%.

## Motion
- Easing `cubic-bezier(0.22,1,0.36,1)`, 150–250ms, hanya `transform`/`opacity`/`box-shadow`.
- Tekan: `:active { transform: scale(.97) }`.
- `prefers-reduced-motion`: tanpa geser/skala, cukup fade.

## Do's and don'ts
- **Do** satu aksi hitam per layar; sisanya putih/outline.
- **Do** error di field + cara membetulkannya ("Nomor WA kurang digit. Contoh: 081234567890").
- **Do** tampilkan angka uang lengkap format id-ID (`Rp25.000`).
- **Don't** pakai `--gold` untuk teks, gradient, glow, emoji label, atau label kapital semua.
- **Don't** hilangkan label menu bawah atau tombol tutup (×) — karyawan harus selalu tahu jalan keluar.
- **Don't** ubah data, logika, modul login (MASUK), atau key Supabase saat mengerjakan UI.

## Responsive behavior
- Target 360–430px lebar. Di 320px grid layanan tetap 2 kolom; nama panjang membungkus.
- Di layar ≥ 600px konten tetap 560px di tengah; menu bawah maks 536px.
- Target sentuh ≥ 44px.

## Known gaps
- Belum dites di HP kasir asli (cahaya toko, Android lama) *(tebakan: blur bisa berat di HP murah)*.
- Font dari Google Fonts: saat offline pertama kali, tampil font cadangan.
- Belum ada mode gelap (sengaja; app hanya terang).
- Teks tombol "Memeriksa..." di modul login masih tiga titik; modul login tidak disentuh.
