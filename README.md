# NusantaraDrive — Rental Mobil Indonesia

Aplikasi web statis interaktif untuk katalog dan simulasi pemesanan rental mobil populer di Indonesia lengkap dengan gambar armada dan tarif normal harian (IDR). Siap di-deploy langsung menggunakan **GitHub Pages**.

## Fitur Utama
- **Katalog 6 Armada Populer Indonesia**: Honda Brio Satya/RS, Toyota All New Avanza, Toyota Kijang Innova Zenix, Mitsubishi Pajero Sport, Toyota Fortuner VRZ/GR, dan Toyota Alphard Hybrid.
- **Filter, Pencarian & Pengurutan**: Saring berdasarkan kategori (`City Car`, `MPV Keluarga`, `SUV`, `Luxury MPV`), basis paket (`Lepas Kunci` / `Mobil + Sopir`), kata kunci, dan urutan harga.
- **Kalkulator & Modal Booking**: Hitung otomatis subtotal harian, diskon 10% untuk sewa ≥ 7 hari, layanan tambahan (antar-jemput bandara/stasiun & child seat), dan simpan pesanan ke `localStorage`.
- **Drawer Booking Saya**: Lihat dan batalkan pesanan tersimpan langsung di browser.
- **Grafik Perbandingan Tarif**: Visualisasi perbandingan harga normal harian antara paket Lepas Kunci dan Mobil + Sopir menggunakan Chart.js.

## Struktur Folder
```text
nusantaradrive-rental-mobil/
├── index.html
├── assets/
│   ├── honda-brio.jpg
│   ├── toyota-avanza.jpg
│   ├── toyota-innova-zenix.jpg
│   ├── mitsubishi-pajero-sport.jpg
│   ├── toyota-fortuner.jpg
│   └── toyota-alphard.jpg
├── .gitignore
├── LICENSE
└── README.md
```

## Cara Upload ke GitHub
1. Buat repository baru di GitHub (misalnya `nusantaradrive-rental-mobil`).
2. Ekstrak file ZIP ini di komputer Anda.
3. Jalankan perintah berikut di terminal di dalam folder proyek:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: NusantaraDrive rental mobil Indonesia"
   git branch -M main
   git remote add origin https://github.com/USERNAME/nusantaradrive-rental-mobil.git
   git push -u origin main
   ```
4. *(Opsional)* Aktifkan **GitHub Pages** melalui **Settings → Pages → Deploy from a branch (`main` / `/root`)** untuk menjalankan aplikasi secara online.

## Daftar Harga Normal Harian (Referensi)
| Mobil | Kategori | Lepas Kunci / 24 Jam | Mobil + Sopir / Hari |
| --- | --- | ---: | ---: |
| Honda Brio Satya / RS | City Car | Rp300.000 | Rp400.000 |
| Toyota All New Avanza | MPV Keluarga | Rp375.000 | Rp550.000 |
| Toyota Kijang Innova Zenix | MPV Keluarga | Rp750.000 | Rp950.000 |
| Mitsubishi Pajero Sport | SUV | Rp1.200.000 | Rp1.450.000 |
| Toyota Fortuner VRZ / GR | SUV | Rp1.200.000 | Rp1.500.000 |
| Toyota Alphard Hybrid | Luxury MPV | Rp2.800.000 | Rp3.300.000 |

## Lisensi
MIT License
