# 📋 Lembar Soal — Sweet Crumbs Bakery
**Mata Pelajaran:** Pemrograman Web  
**Topik:** HTML & CSS Dasar  
**Jumlah Soal:** 10  
**File yang dikerjakan:** `index.html`, `about.html`, `contact.html`, `style.css`

---

## Petunjuk Umum

1. Buka semua file menggunakan teks editor (VS Code, dll.)
2. Cari komentar `<!-- TULIS JAWABANMU DI SINI -->` atau `/* TULIS JAWABANMU DI BAWAH INI */`
3. Tulis kode HTML/CSS di tempat yang sudah ditandai
4. Setelah selesai, buka `index.html` di browser untuk melihat hasilnya
5. **Jangan mengubah bagian kode yang tidak ada soalnya!**

---

## Daftar Soal

| No | File | Topik | Keterangan |
|----|------|-------|------------|
| 1  | `index.html` | Tag `<title>` | Mengisi judul halaman browser |
| 2  | `index.html` | Tag `<link>` | Menghubungkan file CSS eksternal |
| 3  | `index.html` | Navigasi (`<ul>`, `<li>`, `<a>`) | Membuat menu navigasi 3 item |
| 4  | `index.html` | Tag `<p>` dengan class | Menampilkan harga produk |
| 5  | `index.html` | Unordered list (`<ul>`) | Daftar keunggulan toko |
| 6  | `about.html` | `<h1>`, `<p>`, `<ol>`, `<ul>` | Heading, paragraf, dan daftar tim |
| 7  | `style.css`  | CSS Flexbox pada `nav ul` | Navigasi horizontal tanpa bullet |
| 8  | `style.css`  | CSS `color`, `font-size`, `font-weight` | Styling harga produk |
| 9  | `style.css`  | CSS Grid pada `.team-list` | Daftar tim 2 kolom |
| 10 | `style.css`  | CSS `:nth-child(even)` | Zebra stripe pada tabel |

---

## Detail Soal

### SOAL 1 — `index.html`
**Lokasi:** Di dalam tag `<head>`, pada tag `<title>`  
**Tugas:** Isi tag `<title>` dengan teks: **Sweet Crumbs Bakery**  
**Contoh hasil:** Tab browser akan menampilkan nama toko

---

### SOAL 2 — `index.html`
**Lokasi:** Di dalam tag `<head>`, setelah tag `<title>`  
**Tugas:** Tambahkan tag `<link>` untuk menghubungkan file `style.css`  
**Petunjuk atribut yang digunakan:** `rel`, `href`

---

### SOAL 3 — `index.html`
**Lokasi:** Di dalam tag `<nav>`, setelah `<div class="logo">`  
**Tugas:** Buat navigasi dengan struktur `<ul>` → `<li>` → `<a>`  
Isi link menuju: `index.html`, `about.html`, `contact.html`

---

### SOAL 4 — `index.html`
**Lokasi:** Di dalam `.product-card` pertama (Croissant Butter)  
**Tugas:** Tambahkan `<p class="price">` berisi teks **Rp 18.000**

---

### SOAL 5 — `index.html`
**Lokasi:** Di dalam `<section class="why-us">`  
**Tugas:** Buat `<ul>` dengan 4 `<li>` berisi keunggulan toko  
(Boleh menggunakan contoh yang ada atau menulis sendiri)

---

### SOAL 6 — `about.html`
**Lokasi:** 3 tempat berbeda di halaman `about.html`  
**Tugas (6A):** Tambahkan `<h1>` dan `<p>` di bagian hero  
**Tugas (6B):** Buat `<ol>` berisi minimal 3 misi perusahaan  
**Tugas (6C):** Buat `<ul class="team-list">` berisi 4 nama anggota tim

---

### SOAL 7 — `style.css`
**Lokasi:** Selector `nav ul`  
**Tugas:** Tambahkan 3 property CSS agar navigation tampil horizontal:
- Hilangkan bullet point
- Tampilkan item secara sejajar (gunakan `display: flex`)
- Beri jarak antar item sebesar **24px**

---

### SOAL 8 — `style.css`
**Lokasi:** Selector `.product-card .price`  
**Tugas:** Tambahkan 3 property CSS:
- Warna teks: `#c0392b`
- Ukuran font: `1.1rem`
- Ketebalan teks: bold

---

### SOAL 9 — `style.css`
**Lokasi:** Selector `.team-list`  
**Tugas:** Tambahkan property CSS agar daftar tampil dalam **2 kolom**  
Gunakan `display: grid` dan `grid-template-columns`

---

### SOAL 10 — `style.css`
**Lokasi:** Selector `.hours-table tr:nth-child(even)`  
**Tugas:** Tambahkan `background-color: #fff8f0` agar baris genap tabel  
memiliki warna berbeda (efek zebra stripe)

---

## ✅ Kriteria Penilaian

| Soal | Bobot |
|------|-------|
| Soal 1–5 (HTML dasar) | 5 poin per soal = 25 poin |
| Soal 6 (HTML about, 3 sub-tugas) | 15 poin |
| Soal 7–10 (CSS) | 15 poin per soal = 60 poin |
| **Total** | **100 poin** |

---

*File ini dibuat untuk latihan HTML & CSS tingkat dasar.*
