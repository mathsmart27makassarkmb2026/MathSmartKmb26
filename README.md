# 🏫 MathSmart SMP - Panduan Setup Lengkap

## 📁 Struktur Folder Proyek

```
mathschool/
├── index.html          ← File utama (buka ini di browser)
├── css/
│   └── style.css       ← Tampilan & animasi
└── js/
    ├── data.js         ← Semua data materi, video, quiz, info
    ├── materi.js       ← Logika halaman materi
    ├── video.js        ← Logika halaman video
    ├── quiz.js         ← Logika quiz interaktif
    └── main.js         ← Fungsi umum & informasi
```

---

## ⚡ Cara Menjalankan (PALING MUDAH)

### Opsi 1: Langsung buka di browser
1. Extract/salin semua file ke satu folder
2. Klik dua kali `index.html`
3. Website langsung jalan! ✅

### Opsi 2: Pakai VS Code + Live Server (Direkomendasikan)
1. Install [VS Code](https://code.visualstudio.com/)
2. Install extension **Live Server** (klik Extensions → cari "Live Server")
3. Buka folder proyek di VS Code
4. Klik kanan `index.html` → **Open with Live Server**
5. Browser otomatis terbuka 🎉

---

## 🛠️ Software yang Perlu Diinstall

### Wajib:
| Software | Kegunaan | Link |
|----------|----------|------|
| Browser modern | Menjalankan website | Chrome/Firefox/Edge |
| VS Code | Editor kode | https://code.visualstudio.com/ |

### Opsional (jika ingin hosting online):
| Software | Kegunaan | Link |
|----------|----------|------|
| Node.js | Untuk server lokal | https://nodejs.org/ |
| Git | Version control | https://git-scm.com/ |

---

## 📦 Library yang Digunakan (sudah termasuk via CDN)

| Library | Versi | Kegunaan |
|---------|-------|----------|
| Tailwind CSS | 3.x | Framework CSS utility |
| Google Fonts | - | Font Plus Jakarta Sans |
| YouTube Embed | - | Video pembelajaran |

**Tidak perlu install npm/pip apapun!** Semua library dimuat otomatis lewat internet (CDN).

---

## 📚 Fitur yang Ada

### 1. 📖 Materi Lengkap
- Kelas 7 Semester 1 & 2 (8 topik)
- Kelas 8 Semester 1 & 2 (8 topik)
- Kelas 9 Semester 1 & 2 (8 topik)
- Total: **24 topik materi** dengan penjelasan detail
- Klik kartu materi → muncul popup detail lengkap

### 2. 🎥 Video Pembelajaran
- 9 video dari YouTube (Ruangguru, Zenius, Math Academy)
- Filter per kelas
- Tonton langsung di dalam website

### 3. 📝 Quiz Interaktif
- Pilih kelas, semester, dan topik
- 10 soal per quiz dengan timer 30 detik/soal
- Langsung muncul: jawaban benar/salah + nilai akhir
- Sistem poin (10 poin per soal benar)
- Kategori nilai: Sangat Baik, Baik, Cukup, Perlu Belajar Lagi

### 4. 📢 Informasi Sekolah
- Pengumuman terbaru
- Berita & kegiatan
- Tips belajar matematika

---

## ✏️ Cara Mengedit Konten

### Tambah/Edit Materi
Buka `js/data.js`, cari `MATERI_DATA`, tambahkan objek baru:
```javascript
{
  id: "7-1-5",           // Format: kelas-semester-nomor
  title: "Nama Topik",
  icon: "✏️",
  color: "from-pink-500 to-rose-700",
  badge: "Kategori",
  badgeColor: "bg-pink-900 text-pink-300",
  sub: ["Sub-topik 1", "Sub-topik 2"],
  content: `<p>Isi materi dalam format HTML</p>`
}
```

### Tambah Video
Buka `js/data.js`, cari `VIDEO_DATA`, tambahkan:
```javascript
{
  id: "v10",
  title: "Judul Video",
  channel: "Nama Channel",
  kelas: "7",
  semester: "1",
  topik: "Topik",
  thumb: "https://img.youtube.com/vi/VIDEO_ID/hqdefault.jpg",
  youtubeId: "VIDEO_ID",   // Ambil dari URL YouTube
  desc: "Deskripsi video"
}
```

### Tambah Soal Quiz
Buka `js/data.js`, cari `QUIZ_DATA`, tambahkan soal:
```javascript
{ 
  q: "Pertanyaan?", 
  opts: ["Pilihan A", "Pilihan B", "Pilihan C", "Pilihan D"], 
  ans: 0   // Index jawaban benar (0=A, 1=B, 2=C, 3=D)
}
```

### Ganti Nama Sekolah
Buka `index.html`, cari dan ganti "MathSmart SMP" dengan nama sekolahmu.

---

## 🌐 Cara Upload ke Internet (Hosting Gratis)

### Opsi 1: GitHub Pages (Gratis)
1. Buat akun di [github.com](https://github.com)
2. Buat repository baru
3. Upload semua file
4. Settings → Pages → Deploy from branch: main
5. Website online di: `https://username.github.io/nama-repo`

### Opsi 2: Netlify (Drag & Drop, Gratis)
1. Buat akun di [netlify.com](https://netlify.com)
2. Drag & drop folder `mathschool` ke dashboard Netlify
3. Langsung online! Website punya URL sendiri.

### Opsi 3: Vercel (Gratis)
1. Buat akun di [vercel.com](https://vercel.com)
2. Import dari GitHub atau upload langsung
3. Deploy otomatis

---

## 🎨 Kustomisasi Tampilan

### Ganti Warna Utama
Buka `css/style.css`, cari `#7c3aed` (violet) dan ganti dengan warna pilihanmu.
Contoh warna:
- Biru: `#2563eb`
- Hijau: `#059669`
- Merah: `#dc2626`
- Oranye: `#ea580c`

### Ganti Font
Buka `index.html`, cari link Google Fonts dan ganti nama fontnya.

---

## ❓ FAQ

**Q: Apakah butuh internet?**
A: Ya, untuk pertama kali loading (Tailwind CSS, Google Fonts, YouTube). Setelah itu bisa jalan offline kecuali video.

**Q: Bisa dipakai di HP?**
A: Ya! Website sudah responsive untuk mobile.

**Q: Bagaimana cara menambah mata pelajaran lain?**
A: Duplikat file `js/data.js` dan ubah isinya. Struktur bisa dikembangkan untuk mapel lain.

**Q: Apakah data quiz tersimpan?**
A: Saat ini tidak (data hilang saat refresh). Untuk menyimpan nilai, perlu backend database.

---

## 📞 Pengembangan Lanjutan

Jika ingin fitur tambahan:
- ✅ Login siswa & guru
- ✅ Penyimpanan nilai ke database
- ✅ Leaderboard
- ✅ Tugas & pengumpulan jawaban
- ✅ Forum diskusi

Perlu teknologi tambahan: **Node.js + Express + MySQL/MongoDB** atau **Firebase**.

---

*Dibuat dengan ❤️ untuk pendidikan matematika Indonesia*
