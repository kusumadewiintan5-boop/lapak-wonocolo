# Lapak Wonocolo Fiesta

Pasar daring UMKM Kecamatan Wonocolo, Surabaya. Pembeli melihat produk lalu memesan lewat WhatsApp. Penjual mengelola lapaknya sendiri di menu "Lapak Saya".

## Tentang pemilik proyek
- Pemilik: Intan, trainer UMKM. **Bukan programmer.** Jelaskan setiap perubahan dengan bahasa sederhana, tanpa istilah teknis.
- Sebelum mengubah kode, jelaskan dulu rencananya dalam 2–3 kalimat dan tunggu persetujuan.
- Setelah selesai, tulis ringkasan singkat: apa yang berubah dan apa yang akan dilihat pengunjung.

## Teknologi
- Situs statis tanpa build: `index.html` (tampilan + CSS), `app.js` (semua logika), `config.js` (alamat & kunci Supabase).
- Hosting: GitHub Pages dari cabang utama. Perubahan yang di-push langsung tayang.
- Data: Supabase (supabase-js v2 lewat CDN). Tabel `lapak` dan `produk`, foto di storage bucket `produk`.
- PWA: `manifest.webmanifest` + `sw.js`. **Setiap kali mengubah file situs, naikkan nomor `CACHE` di `sw.js`** (misal `lapak-wonocolo-v1` → `v2`) supaya HP pengunjung memuat versi baru.
- Tidak ada npm, framework, atau proses build. Jangan menambahkannya kecuali diminta.

## Aturan penting
- Bahasa tampilan: Bahasa Indonesia yang ramah dan mudah dipahami pedagang.
- Pertahankan desain yang ada: warna di variabel CSS `:root` (hijau `--leaf`, kuning `--marigold`, merah `--chili`), huruf Lilita One + Plus Jakarta Sans, mode gelap tetap berfungsi.
- Utamakan tampilan HP. Kebanyakan penjual dan pembeli membuka dari ponsel.
- Daftar kelurahan (`KEL`) dan kategori (`KAT`) ada di bagian atas `app.js`. Ubah di sana saja.
- `config.js` hanya boleh berisi kunci **publishable/anon**. Jangan pernah menaruh kunci `service_role`/secret di file mana pun.
- Jangan ubah struktur tabel Supabase, aturan keamanan (RLS), atau menghapus data tanpa izin eksplisit.
- Jangan hapus file `google881c793014c3d4fb.html` (verifikasi Google Search Console).
- Jangan commit atau push sebelum Intan setuju.

## Cara mengecek perubahan
- Buka `index.html` lewat server lokal sederhana (misal `python3 -m http.server`) lalu cek di ukuran layar HP.
- Pastikan: daftar produk tampil, filter kelurahan/kategori jalan, tombol pesan WhatsApp membuka nomor yang benar, dan menu "Lapak Saya" bisa login.

