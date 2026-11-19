# Wayyuh AI

Wayyuh AI adalah asisten AI satu file (`index.html`) dengan chat, proyek, memori, alat, cuaca, dan workspace kode. Dulu bernama Sunday.

## Menjalankan

```bash
python3 -m http.server 8080
```

Buka `http://localhost:8080`. Manifest, service worker, dan ikon (`manifest.webmanifest`, `sw.js`, `icons/`) membuatnya bisa dipasang sebagai aplikasi dan terbuka offline.

## Catatan migrasi dari Sunday

- Data lama (`sunday.*` di localStorage) disalin otomatis ke `wayyuh.*` saat pertama dibuka.
- Cadangan JSON dari Sunday masih bisa diimpor.
- Server AI: Supabase Edge Function `intellegence-7mit-public` (lihat `SERVER_URL` di `index.html`).
- Wallpaper kustom (IndexedDB `sunday-kv`) tidak ikut terbawa; pasang ulang dari Pengaturan.

## Foto latar

Latar beranda memakai foto pemandangan dan landmark Indonesia dari Unsplash (Bromo, Rinjani, Raja Ampat, Tegallalang, Padar, Danau Toba, Borobudur, Prambanan, Pura Ulun Danu Bratan, Monas, Masjid Istiqlal, Tugu Yogyakarta, Jam Gadang). Fotonya diacak setiap hari: seluruh daftar diurutkan acak per siklus, jadi semua foto tampil sekali sebelum ada yang berulang, dan tidak pernah sama dua hari berturut-turut. Daftarnya ada di `ID_PHOTOS` di `index.html`. Wallpaper buatan pengguna tetap diutamakan, dan latar mesh beranimasi dipakai bila foto tidak bisa dimuat.

## Trailer

Trailer peluncuran Wayyuh AI (48 detik, 1080p, 24 fps, stereo): AI yang digabung dengan E.B.I.S.I dan intelligence.7mit. Videonya (`wayyuh-ai-trailer.mp4`) sengaja tidak disimpan di git; yang disimpan hanya sumbernya, dan semuanya dibuat dari kode:

- `trailer/trailer.html` adalah linimasa kanvas yang deterministik (`window.draw(t)`).
- `trailer/render.js` merender frame demi frame dengan Playwright (jalankan `python3 -m http.server 8099` di akar repo dulu).
- `trailer/audio.py` mensintesis musiknya dengan numpy saja (detak jantung, riser, dentuman, beat penuh yang pas dengan potongan gambar).
- Gabungkan: `ffmpeg -framerate 24 -i frames/f%05d.jpg -i score.wav -c:v libx264 -crf 24 -pix_fmt yuv420p -c:a aac wayyuh-ai-trailer.mp4`.

## Akun dan sinkronisasi

Akun bersifat opsional (masuk atau daftar dari bagian Profil). Satu akun menyimpan chat, memori, proyek, catatan, tugas, pengaturan, avatar, dan aktivitas di United Wayyuh Server (Supabase), dan data itu ikut ke perangkat mana pun saat masuk.

- Basis data: tabel `public.wayyuh_sync` (satu baris per `user_id` + `key`; kunci `cfg`, `avatar`, `act`, `projects`, `memories`, `notes`, `tasks`, `memAuto`, dan `chat:<id>`). Row level security membatasi tiap akun hanya ke barisnya sendiri; `anon` tidak punya akses.
- Autentikasi: email dan kata sandi, atau **Masuk dengan Google**, lewat Supabase Auth (penyedia Google sudah aktif di project; alamat produksi harus ada di Redirect URLs). Kunci publik (`ACC_KEY`) memang aman ada di browser.
- Sinkronisasi memakai hash per baris: hanya baris yang berubah dikirim, penghapusan ikut menyebar, dan keluar dari akun membersihkan data di perangkat setelah tersimpan.
- Wallpaper buatan sendiri, lokasi cuaca, dan status tampilan perangkat tidak ikut disinkronkan.

Pengaturan yang perlu ada di dashboard Supabase supaya pendaftaran dan tautan email berfungsi: **Authentication → URL Configuration** (Site URL dan Redirect URLs berisi alamat produksi, mis. `https://ai.wayyuh.org`) dan **SMTP kustom** agar email konfirmasi terkirim ke alamat siapa pun.

## Halaman hukum

`/terms/` (Ketentuan Layanan) dan `/privacy/` (Kebijakan Privasi) adalah halaman statis di `terms/index.html` dan `privacy/index.html`. Kontak keluhan: halo@7mit.org.

## Model Fast dan Pro

Tombol model di kotak chat menawarkan **Fast** dan **Pro**. Aplikasi mengikuti server: jika jawaban status (GET) atau ping server memuat daftar `models` (array string, atau objek dengan `id`, `label`, `description`, `model`), daftar itu yang dipakai. Jika tidak, aplikasi memakai dua id standar, `fast` dan `pro`, dan mengirim id yang dipilih sebagai field `model` di setiap permintaan. Bila server menolak model dengan error 400 yang menyebut "model", aplikasi kembali ke model pertama dan memberi tahu pengguna.

## Unggah media dan berkas

- **Unggah media** (ikon gambar): gambar (diperkecil di perangkat) dan video. Video dikirim sebagai 6 cuplikan gambar berurutan dan suaranya tidak ikut. Video hingga 300 MB, selama browser bisa membukanya.
- **Unggah berkas** (ikon klip): semua jenis berkas. Server hanya membaca gambar secara langsung, jadi sisanya dibaca di browser lalu dikirim sebagai teks: teks dan kode, PDF (teks per halaman, atau 3 halaman pertama sebagai gambar bila hasil pindai), Word, PowerPoint, Excel, OpenDocument, RTF, isi ZIP/EPUB, dan teks mentah dari berkas biner. Audio dan biner yang tidak terbaca hanya dikirim nama dan ukurannya. Dokumen hingga 60 MB.
- Server membaca sekitar 30.000 karakter per pesan, jadi isi berkas dipotong (16.000 karakter per berkas, 24.000 per pesan) dan diberi tanda "dipotong". Maksimal 8 lampiran per pesan. Bisa juga dengan seret-lepas atau tempel (paste).
- Pustaka PDF dan ZIP (pdf.js dan JSZip dari cdnjs) dimuat hanya saat dibutuhkan.

## Fitur AI (alat, persona, saran, diagram)

- **31 alat AI baru** (total 69 perintah `/`), muncul di palet, Jelajahi, dan `/bantuan`: menulis (`/balas`, `/email`, `/nada`, `/caption`, `/judul`), koding (`/debug`, `/review`, `/regex`, `/sql`, `/tes`), bisnis dan karier (`/lamaran`, `/cv`, `/wawancara`, `/bisnis`, `/swot`, `/notulen`, `/pitch`), sehari-hari (`/liburan`, `/makan`, `/olahraga`, `/anggaran`, `/hadiah`), belajar (`/belajar`, `/kartu`), berpikir (`/bandingkan`, `/keputusan`), dan alat (`/analisis`, `/ocr`, `/diagram`, `/mindmap`, `/rangkumchat`). Perintah yang butuh teks panjang bisa dipasangkan dengan berkas yang diunggah.
- **Persona**: 10 peran (guru sabar, programmer senior, editor, pelatih karier, konsultan bisnis, teman curhat, kritikus jujur, si singkat, penulis kreatif, peneliti kritis). Pilih di menu "+" atau Pengaturan, Gaya jawaban. Ikut tersinkron ke akun.
- **Saran pertanyaan lanjutan**: tiga chip setelah jawaban panjang (bisa dimatikan di Pengaturan). Memakai satu permintaan tambahan ke model pertama.
- **Ubah jawaban** (ikon kilau di bawah jawaban): lebih singkat/detail, sederhanakan, poin-poin, tabel, nada formal/santai, terjemahkan, periksa kesalahan, beri contoh, buat soal latihan. **Simpan ke catatan** menyimpan jawaban ke daftar catatan.
- **Diagram otomatis**: blok kode ` ```mermaid ` dalam jawaban digambar sebagai diagram (pustaka Mermaid dari jsDelivr, dimuat hanya saat dibutuhkan), dengan tombol salin kode, unduh SVG, dan lihat kode. Bila sintaksnya tidak valid, kode ditampilkan apa adanya.
