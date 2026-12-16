PORTOFOLIO TKJ — AAM RUDI YANTO

Halaman website (simpan semua file di folder yang sama):
- index.html / menu.html : beranda dan pintu ke halaman terpisah.
- tentang.html           : profil dan timeline pendidikan vertikal TK–SMK.
- laboratorium.html      : kartu area praktik dengan tautan ke proyek terkait.
- project.html           : dokumentasi praktik, filter kategori, foto, modal detail, dan navigasi responsif.
- kontak.html            : profil, lokasi, YouTube, dan Instagram.
- assets/tkj-lab-hero.jpg: ilustrasi banner desain, bukan dokumentasi foto kegiatan.

Perbaikan navigasi mobile terbaru: menu sekarang diposisikan sebagai panel full-width tepat setelah header sticky, background solid #081522, satu kolom vertikal, pemisah tipis, dan z-index di atas konten. Keadaan tertutup memakai display:none dan aria-hidden; tombol menu, klik di luar, Escape, dan perubahan ukuran layar menutup/membuka dengan benar. Konflik selector generik .open pada kartu Laboratorium yang sebelumnya mengubah positioning menu diperbaiki dengan mengganti nama kelas aksi kartu menjadi .lab-action. Animasi opacity dropdown yang sempat membuat latar terlihat transparan juga dihapus.

Data pribadi, pendidikan, proyek, lokasi, dan media sosial berasal dari file sumber pengguna. File sumber awal disimpan di arsip-asli/.

QA dilakukan dengan Chromium/Playwright pada 320, 390, 768, dan 1024 px di kelima halaman: menu open/closed, latar solid, orientasi vertikal, posisi di bawah header, desktop navigation, overflow horizontal, dan JavaScript. HTML, CSS, JavaScript inline, tautan internal, dan asset hero juga diperiksa.

Foto praktik dan foto-profil.jpg tidak tersedia di unggahan awal. Letakkan gambar asli dengan nama file yang dirujuk di samping HTML agar foto tampil; fallback tersedia bila gambar belum ada.
