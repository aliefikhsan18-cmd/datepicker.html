# 📅 Date Picker UI

Komponen UI date picker yang bersih dan interaktif, dibuat dengan HTML, CSS, dan sedikit JavaScript — tanpa framework, tanpa library tambahan.

## 📸 Tampilan

Terdiri dari dua bagian utama:
- Input field dengan placeholder `dd / mm / yyyy`
- Dropdown kalender dengan navigasi bulan dan grid tanggal

## 🛠️ Dibuat Dengan

- HTML5
- CSS3 (Flexbox, Positioning)
- JavaScript Vanilla (untuk interaksi kalender)

## 📁 Struktur Proyek

## 🚀 Cara Menjalankan

1. Clone atau unduh repositori ini
2. Buka `index.html` di browser
```bash
git clone https://github.com/username/datepicker-ui.git
cd datepicker-ui
open index.html
```

## ✨ Fitur

- ✅ HTML, CSS & JS murni — tanpa dependensi
- ✅ Input field dengan placeholder tanggal
- ✅ Tombol ikon untuk membuka/menutup kalender
- ✅ Navigasi bulan dengan tombol ◀ ▶
- ✅ Grid kalender lengkap (S M T W T F S)
- ✅ Klik tanggal otomatis mengisi input
- ✅ Tanggal hari ini ditandai warna biru
- ✅ Klik di luar kalender otomatis menutup

## 🗓️ Cara Kerja

| Aksi | Hasil |
|------|-------|
| Klik tombol 📅 | Membuka / menutup dropdown kalender |
| Klik ◀ / ▶ | Berpindah bulan sebelumnya / berikutnya |
| Klik tanggal | Mengisi input dan menutup kalender |
| Klik di luar | Menutup kalender secara otomatis |

## 🎨 Kustomisasi

**Mengubah bulan & tahun awal yang ditampilkan:**
```javascript
let currentYear  = 2022; // ganti tahun
let currentMonth = 11;   // 0 = Januari, 11 = Desember
```

https://roadmap.sh/projects/datepicker-ui

**Mengubah warna tanggal yang dipilih:**
```css
.cal-grid td.selected {
  background: #1a44cc; /* ganti warna sesuai selera */
  color: #fff;
}
```

**Mengubah warna tanggal hari ini:**
```css
.cal-grid td.today {
  background: #2255dd; /* ganti warna sesuai selera */
  color: #fff;
}
```

## 📄 Lisensi

Proyek ini bersifat open source dan tersedia di bawah [Lisensi MIT](LICENSE).

---

Dibuat sebagai bagian dari tantangan Frontend Projects di [roadmap.sh](https://roadmap.sh).




