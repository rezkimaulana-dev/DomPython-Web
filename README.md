# Nama Project

DomPython Web: Game Domino Gaple berbasis Web (Django)

# Tanggal Mulai

7 Desember 2026

# Nama Klien

Wanvy Arifha Saputra, M.Kom. (Dosen Pengampu)

# Deskripsi

DomPython Web adalah game domino gaple berbasis web yang dibuat dengan Python dan framework Django. Pemain bermain melawan tiga CPU langsung di browser: kartu dibagikan, dipasang lewat klik tombol, sampai pemenang ditentukan dari poin sisa kartu terkecil.

Project ini adalah pengembangan dari versi terminal [DomPython](https://github.com/rezkimaulana-dev/DomPython). Logika permainan (aturan, pemasangan kartu, dan strategi bot) dipakai ulang, lalu dibungkus view, template HTML, dan CSS bertema hutan Amazon.

Project ini dibuat sebagai Tugas UTS mata kuliah Pemrograman Berorientasi Objek, Politeknik Negeri Banjarmasin.

# Jenis Project

Tugas UTS (Pemrograman Berorientasi Objek)

# Anggota

| Nama                              | NIM        | Posisi     | URL Profile                                                                              |
| --------------------------------- | ---------- | ---------- | ---------------------------------------------------------------------------------------- |
| Rezki Maulana                     | C030325098 | maintainer | [https://github.com/rezkimaulana-dev](https://github.com/rezkimaulana-dev)               |
| Miftakul Huda Septian Eka Saputra | C030325070 | developer  | -                                                                                        |
| Yuda Pangestu                     | C030325106 | developer  | -                                                                                        |
| Muhammad Abdillah                 | C030325144 | developer  | [https://github.com/abiingmuhammad](https://github.com/abiingmuhammad)                   |
| Afid Maulana Triando              | C030325003 | developer  | [https://github.com/maulanatriandoafid-hash](https://github.com/maulanatriandoafid-hash) |
| Akhmad Rizal                      | C030325062 | developer  | [https://github.com/akhmadrizal982-cmyk](https://github.com/akhmadrizal982-cmyk)         |

# Fitur

- 4 pemain: Player (manusia) melawan CPU1, CPU2, dan CPU3
- Dek standar 28 kartu domino (0 sampai 6), diacak dan dibagi 7 kartu untuk tiap pemain
- Kartu dimainkan dengan klik tombol; kartu yang bisa dipasang ditandai, yang tidak cocok dinonaktifkan
- Pilihan sisi Kiri atau Kanan jika sebuah kartu cocok di kedua ujung papan
- Tombol PASS muncul otomatis jika tidak ada kartu yang cocok
- Kartu domino digambar sebagai gambar, otomatis diputar sesuai posisinya di papan
- Info lawan (jumlah kartu) dan riwayat langkah terakhir
- Permainan berakhir saat ada pemain yang kartunya habis atau semua pemain buntu (game blocked)
- Pemenang adalah pemain dengan poin sisa kartu terkecil, ditampilkan dalam pop-up menang, kalah, atau seri
- Tombol Game Baru dan Main lagi
- Tampilan responsif (desktop, tablet, dan HP)

# Teknologi

| Bagian    | Yang dipakai                                   |
| --------- | ---------------------------------------------- |
| Bahasa    | Python 3.12 atau lebih baru                    |
| Framework | Django 6.1.4                                   |
| Tampilan  | HTML (Django Template), CSS (Grid dan Flexbox) |
| State     | Django Session (cache), tanpa database         |

Django sengaja dibuat ringan: tanpa database, tanpa admin, dan tanpa login. Seluruh state permainan disimpan di session server, sehingga kartu CPU tidak pernah dikirim ke browser.

# Cara Menjalankan

```bash
git clone https://github.com/rezkimaulana-dev/DomPython-Web.git
cd DomPython-Web

python -m venv .venv
.venv\Scripts\activate            # Windows
# source .venv/bin/activate       # macOS / Linux

python -m pip install -r requirements.txt
python manage.py check
python manage.py runserver
```

Lalu buka `http://127.0.0.1:8000/` di browser. Klik kartu yang menyala untuk memasangnya. State permainan hilang jika server di-restart.

# Struktur Folder

```
DomPython-Web/
├── manage.py
├── requirements.txt
├── config/                    # pengaturan proyek Django
│   ├── settings.py
│   └── urls.py
└── game/
    ├── logic/                 # logika permainan (tanpa print dan input)
    │   ├── aturan.py          # dek, aturan jalan, giliran, poin, pemenang
    │   ├── pasang.py          # memutar dan memasang kartu di papan
    │   ├── bot.py             # strategi CPU
    │   └── engine.py          # menghubungkan logika dengan view
    ├── views.py               # 4 view: meja, game_baru, main_kartu, pass_giliran
    ├── urls.py
    ├── templates/game/
    │   ├── meja.html          # kerangka halaman
    │   └── partials/          # lawan, papan, tangan, hasil
    └── static/game/
        ├── css/               # style, lawan, papan, tangan, hasil
        └── card/              # 28 gambar kartu domino
```

# Cara Kerja Singkat

```
Browser --klik--> urls.py --> views.py --> engine.py --> logic/ (aturan, pasang, bot)
   ^                              |
   |                              v
   +------ meja.html <--- context dari engine.siapkan_context()
```

1. Klik kartu mengirim form POST berisi indeks kartu ke `/main/`.
2. `views.py` mengambil state game dari session, lalu memanggil `engine.py`.
3. `engine.py` memvalidasi langkah, memasang kartu memakai fungsi di `logic/`, lalu menjalankan giliran CPU.
4. State disimpan kembali ke session dan halaman dimuat ulang (pola Post-Redirect-Get).

# Pembagian Tugas

| Anggota                           | Bagian                                              |
| --------------------------------- | --------------------------------------------------- |
| Rezki Maulana                     | Struktur proyek, `views.py`, `engine.py`            |
| Miftakul Huda Septian Eka Saputra | `settings.py`, `lawan.html`, `tangan.html`          |
| Yuda Pangestu                     | Logika 4 pemain di `aturan.py`, tema CSS dan layout |
| Muhammad Abdillah                 | Kerangka `meja.html`, tombol Game Baru              |
| Afid Maulana Triando              | `hasil.html` dan `hasil.css`                        |
| Akhmad Rizal                      | `papan.html` dan `papan.css`                        |

# Pengembangan dengan AI

Sesuai arahan dosen pengampu, penggunaan alat bantu AI dalam project ini dicantumkan di sini:

- **Antigravity** (Google): digunakan sebagai asisten pengembangan selama pembuatan kode.
- **Claude** (Anthropic): digunakan sebagai asisten untuk perancangan struktur, penjelasan konsep, peninjauan kode, serta pembuatan dokumentasi (README, flowchart, dan slide presentasi).

Kode yang dihasilkan dengan bantuan AI ditinjau dan dijalankan oleh anggota kelompok, dan setiap anggota bertanggung jawab atas bagiannya masing-masing.

# Catatan

- Versi terminal (CLI) dari game ini ada di repositori [DomPython](https://github.com/rezkimaulana-dev/DomPython).
- Gambar kartu domino bersumber dari vektor "domino vector transparent background" di Pngtree (pngtree.com), dipotong menjadi 28 file `kecil_besar.png`. Cek lisensi dan ketentuan atribusi Pngtree sebelum dipublikasikan.
