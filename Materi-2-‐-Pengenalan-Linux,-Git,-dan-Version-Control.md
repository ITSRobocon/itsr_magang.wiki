# Materi 2: Pengenalan Linux, Git, dan Version Control

**Programming Division — ITS Robocon Team 2025**

Modul ini membahas dua hal yang akan dipakai setiap hari saat memprogram robot: **terminal Linux** dan **Git**. Hampir semua pekerjaan di ROS2 dilakukan lewat terminal Ubuntu, dan semua kode tim disimpan serta digabungkan lewat Git.

> **Syarat:** Ubuntu sudah terpasang (lihat Materi 0). Buka terminal dengan `Ctrl + Alt + T`.
>
> **Cara belajar:** jangan hanya membaca. Ketik dan jalankan setiap perintah di terminal sendiri, karena kebiasaan tangan lebih penting daripada hafalan.

## Daftar Isi

**Bagian A: Linux**

- [1. Mengenal Linux dan Terminal](#1-mengenal-linux-dan-terminal)
- [2. Struktur Direktori](#2-struktur-direktori)
- [3. Navigasi: `pwd`, `ls`, `cd`](#3-navigasi-pwd-ls-cd)
- [4. Membuat, Menyalin, Memindah, dan Menghapus](#4-membuat-menyalin-memindah-dan-menghapus)
- [5. Melihat dan Mengedit Isi File](#5-melihat-dan-mengedit-isi-file)
- [6. Redirect dan Pipe](#6-redirect-dan-pipe)
- [7. Mencari File dan Teks](#7-mencari-file-dan-teks)
- [8. Permission dan `sudo`](#8-permission-dan-sudo)
- [9. Instalasi Software dengan `apt`](#9-instalasi-software-dengan-apt)
- [10. Proses dan Informasi Sistem](#10-proses-dan-informasi-sistem)
- [11. Jaringan dan SSH](#11-jaringan-dan-ssh)
- [12. Environment Variable dan `.bashrc`](#12-environment-variable-dan-bashrc)

**Bagian B: Git**

- [13. Apa itu Git?](#13-apa-itu-git)
- [14. Instalasi dan Konfigurasi Awal](#14-instalasi-dan-konfigurasi-awal)
- [15. Alur Dasar: `init`, `add`, `commit`](#15-alur-dasar-init-add-commit)
- [16. Melihat Riwayat dan Perubahan](#16-melihat-riwayat-dan-perubahan)
- [17. `.gitignore`](#17-gitignore)
- [18. Branch dan Merge](#18-branch-dan-merge)
- [19. Remote: GitHub, `push`, `pull`, `clone`](#19-remote-github-push-pull-clone)
- [20. Membatalkan Perubahan](#20-membatalkan-perubahan)
- [21. Menangani Merge Conflict](#21-menangani-merge-conflict)
- [22. Alur Kerja Tim](#22-alur-kerja-tim)

**Penutup**

- [Cheat Sheet](#cheat-sheet)
- [Latihan](#latihan)

---

# Bagian A: Linux

## 1. Mengenal Linux dan Terminal

**Linux** adalah sistem operasi (seperti Windows atau macOS). **Ubuntu** adalah salah satu distribusi (distro) Linux yang paling populer dan dipakai oleh ROS2.

**Terminal** adalah jendela tempat kita mengetik perintah teks. Program yang membaca dan menjalankan perintah itu disebut **shell**, dan shell bawaan Ubuntu adalah **bash**.

Kenapa memakai terminal, padahal ada tampilan grafis?

- **Cepat dan bisa diulang.** Satu baris perintah bisa menggantikan banyak klik, dan bisa disimpan dalam script.
- **Wajib untuk robot.** Robot sering tidak punya layar. Kita mengaksesnya lewat terminal dari jarak jauh (SSH).
- **Standar di ROS2.** Menjalankan node, membuat package, dan build semuanya lewat terminal.

Saat terminal dibuka, akan muncul tampilan seperti ini:

```
ricii@laptop:~$
```

| Bagian | Arti |
| --- | --- |
| `ricii` | Nama user |
| `laptop` | Nama komputer |
| `~` | Lokasi saat ini (`~` berarti folder home) |
| `$` | Tanda siap menerima perintah (user biasa). Untuk root tandanya `#` |

Format umum sebuah perintah:

```bash
perintah [opsi] [argumen]
```

Contoh: `ls -l /home`. Di sini `ls` adalah perintah, `-l` adalah opsi, dan `/home` adalah argumen.

> **Penting:** Linux **membedakan huruf besar dan kecil** (*case sensitive*). `Dokumen`, `dokumen`, dan `DOKUMEN` adalah tiga nama yang berbeda.

### Meminta bantuan

```bash
man ls          # buka manual perintah ls (keluar dengan tombol q)
ls --help       # ringkasan opsi
whatis ls       # penjelasan satu baris
```

---

## 2. Struktur Direktori

Linux tidak punya drive `C:` atau `D:`. Semuanya berawal dari satu akar yang disebut **root** (`/`).

```
/
├── bin        program dasar (ls, cp, ...)
├── boot       file untuk booting
├── dev        file perangkat (disk, USB, ...)
├── etc        file konfigurasi sistem
├── home       folder pribadi setiap user
│   └── ricii  <- ini folder home (disingkat ~)
├── opt        software tambahan (ROS2 biasanya di /opt/ros)
├── tmp        file sementara
├── usr        program dan library
└── var        data yang berubah (log, dan lainnya)
```


![Struktur direktori Linux](images/08-linux-direktori.svg)

Dua istilah penting:

- **Path absolut:** alamat lengkap dari root, selalu diawali `/`. Contoh: `/home/ricii/Documents`.
- **Path relatif:** alamat dihitung dari lokasi sekarang. Contoh: `Documents/tugas`.

Simbol path yang sering dipakai:

| Simbol | Arti |
| --- | --- |
| `/` | Root, atau pemisah antar folder |
| `~` | Folder home user (`/home/namauser`) |
| `.` | Folder saat ini |
| `..` | Satu folder di atasnya (parent) |
| `-` | Folder sebelumnya (khusus untuk `cd`) |

---

## 3. Navigasi: `pwd`, `ls`, `cd`

### `pwd` (print working directory)

Menampilkan lokasi kita sekarang.

```bash
pwd
# /home/ricii
```

### `ls` (list)

Menampilkan isi folder.

```bash
ls              # isi folder saat ini
ls -l           # tampilan detail (permission, ukuran, tanggal)
ls -a           # tampilkan juga file tersembunyi (diawali titik)
ls -lh          # ukuran mudah dibaca (KB, MB)
ls -la          # gabungan: detail + file tersembunyi
ls Documents    # isi folder Documents
```

Contoh keluaran `ls -l`:

```
drwxr-xr-x 2 ricii ricii 4096 Okt  5 10:00 proyek
-rw-r--r-- 1 ricii ricii  120 Okt  5 10:05 catatan.txt
```

Karakter pertama `d` berarti direktori, `-` berarti file biasa. Sisanya dibahas di bagian [Permission](#8-permission-dan-sudo).

### `cd` (change directory)

Berpindah folder.

```bash
cd Documents        # masuk ke folder Documents (relatif)
cd /etc             # masuk ke /etc (absolut)
cd ..               # naik satu level
cd ../..            # naik dua level
cd ~                # ke folder home (sama dengan `cd` saja)
cd -                # kembali ke folder sebelumnya
```

> Kalau nama folder mengandung spasi, tulis dengan tanda kutip atau garis miring terbalik: `cd "Folder Saya"` atau `cd Folder\ Saya`. Sebaiknya hindari spasi pada nama file dan folder, pakai `_` atau `-`.

---

## 4. Membuat, Menyalin, Memindah, dan Menghapus

### `mkdir` (make directory)

```bash
mkdir proyek                # buat satu folder
mkdir a b c                 # buat tiga folder sekaligus
mkdir -p proyek/src/utils   # -p: buat seluruh jalur, termasuk folder induk
```

### `touch`

Membuat file kosong (atau memperbarui waktu modifikasi file yang sudah ada).

```bash
touch catatan.txt
touch main.cpp robot.cpp
```

### `cp` (copy)

```bash
cp catatan.txt salinan.txt          # salin file
cp catatan.txt proyek/              # salin ke dalam folder
cp -r proyek proyek_backup          # -r: salin folder beserta isinya
```

### `mv` (move / rename)

`mv` dipakai untuk memindah **dan** mengganti nama.

```bash
mv catatan.txt proyek/              # pindahkan file ke folder
mv catatan.txt laporan.txt          # ganti nama
mv proyek/ ~/Documents/             # pindahkan folder
```

### `rm` (remove)

```bash
rm salinan.txt          # hapus file
rm -r proyek_backup     # hapus folder beserta isinya
rm -i file.txt          # tanya konfirmasi dulu
rmdir folder_kosong     # hapus folder, hanya jika kosong
```

> **Peringatan:** di terminal **tidak ada Recycle Bin**. File yang dihapus dengan `rm` hilang permanen.
> Jangan pernah menjalankan `rm -rf /` atau `rm -rf ~`, dan jangan menyalin perintah `rm -rf` dari internet tanpa memahaminya. Biasakan memakai `ls` untuk melihat target sebelum menghapus, atau pakai `rm -i`.

### Latihan singkat

```bash
cd ~
mkdir -p latihan/src
cd latihan
touch src/main.cpp README.md
cp README.md README_backup.md
mv README_backup.md src/
ls -R          # -R: tampilkan isi semua subfolder
```

---

## 5. Melihat dan Mengedit Isi File

### Melihat isi

```bash
cat file.txt            # tampilkan seluruh isi
less file.txt           # tampilkan per halaman (q untuk keluar, / untuk mencari)
head file.txt           # 10 baris pertama
head -n 5 file.txt      # 5 baris pertama
tail file.txt           # 10 baris terakhir
tail -f log.txt         # ikuti file yang terus bertambah (Ctrl+C untuk berhenti)
wc -l file.txt          # hitung jumlah baris
```

`tail -f` berguna sekali untuk memantau log program yang sedang berjalan.

### Menulis teks cepat dengan `echo`

```bash
echo "Halo Robocon"
echo "Halo Robocon" > halo.txt
```

### Mengedit dengan `nano`

`nano` adalah editor teks terminal yang paling ramah pemula.

```bash
nano catatan.txt
```

| Tombol | Fungsi |
| --- | --- |
| `Ctrl + O`, lalu `Enter` | Simpan |
| `Ctrl + X` | Keluar |
| `Ctrl + K` | Potong baris |
| `Ctrl + U` | Tempel |
| `Ctrl + W` | Cari |

> Kamu juga bisa membuka editor grafis dari terminal, misalnya `code .` untuk membuka VS Code di folder saat ini (jika VS Code sudah terpasang).

---

## 6. Redirect dan Pipe

Setiap perintah punya **output** (hasil di layar). Kita bisa mengalihkan atau menyambungkannya.

![Redirect dan pipe](images/10-redirect-pipe.svg)

### Redirect: `>` dan `>>`

```bash
ls > daftar.txt         # tulis output ke file (menimpa isi lama)
echo "baris baru" >> daftar.txt   # tambahkan di akhir file
```

- `>` **menimpa** isi file.
- `>>` **menambah** di akhir file.

### Pipe: `|`

Pipe mengirim output satu perintah menjadi input perintah berikutnya.

```bash
ls -l | less                    # lihat hasil ls per halaman
cat log.txt | grep "error"      # tampilkan hanya baris yang mengandung "error"
ls | wc -l                      # hitung jumlah file di folder
history | tail -n 5             # 5 perintah terakhir
```

Pipe adalah alat yang sangat kuat: perintah kecil yang sederhana bisa digabung menjadi pekerjaan yang besar.

---

## 7. Mencari File dan Teks

### `find`: mencari file

```bash
find . -name "main.cpp"             # cari file bernama main.cpp mulai dari folder saat ini
find ~ -name "*.cpp"                # semua file berakhiran .cpp di folder home
find . -type d -name "src"          # cari folder (d) bernama src
find . -type f -size +10M           # file biasa (f) lebih besar dari 10 MB
```

### `grep`: mencari teks di dalam file

```bash
grep "robot" catatan.txt            # baris yang mengandung kata "robot"
grep -i "robot" catatan.txt         # -i: abaikan huruf besar/kecil
grep -n "robot" catatan.txt         # -n: tampilkan nomor baris
grep -r "TODO" .                    # -r: cari di semua file dalam folder
grep -rn "cout" src/                # cari "cout" di folder src beserta nomor barisnya
```

### `which`: mencari lokasi program

```bash
which g++
# /usr/bin/g++
```

---

## 8. Permission dan `sudo`

Setiap file punya aturan siapa yang boleh membaca (**r**ead), menulis (**w**rite), dan menjalankan (e**x**ecute). Lihat dengan `ls -l`:

```
-rwxr-xr-- 1 ricii tim 120 Okt  5 10:05 run.sh
```

Bagian `-rwxr-xr--` dibagi menjadi 4 bagian:

```
-   rwx   r-x   r--
│    │     │     │
│    │     │     └── other  (semua orang lain)
│    │     └──────── group  (grup pemilik)
│    └────────────── user   (pemilik file)
└─────────────────── jenis: - file, d direktori
```

| Huruf | Arti | Angka |
| --- | --- | :---: |
| `r` | read (baca) | 4 |
| `w` | write (tulis) | 2 |
| `x` | execute (jalankan) | 1 |

Angka dijumlahkan per kelompok. `rwx` = 4+2+1 = **7**, `r-x` = 4+1 = **5**, `r--` = **4**. Jadi `rwxr-xr--` setara dengan `754`.

![Cara membaca permission](images/09-permission.svg)

### `chmod`: mengubah permission

```bash
chmod +x run.sh         # beri izin execute
chmod -x run.sh         # cabut izin execute
chmod 755 run.sh        # rwxr-xr-x
chmod 644 catatan.txt   # rw-r--r--
```

Setelah diberi izin execute, script bisa dijalankan dengan `./run.sh`.

### `chown`: mengubah pemilik

```bash
sudo chown ricii:ricii file.txt
```

### `sudo`

`sudo` menjalankan perintah dengan hak **administrator (root)**. Dibutuhkan untuk mengubah hal-hal milik sistem, misalnya memasang software.

```bash
sudo apt update
```

> **Hati-hati:** root bisa mengubah dan menghapus apa saja. Pakai `sudo` hanya jika perlu dan jika kamu paham perintahnya. Jangan menjalankan perintah `sudo` dari sumber yang tidak dikenal.

---

## 9. Instalasi Software dengan `apt`

Ubuntu memasang software lewat **package manager** bernama `apt`. Software diambil dari repositori resmi.

```bash
sudo apt update                 # perbarui daftar paket yang tersedia
sudo apt upgrade                # perbarui paket yang sudah terpasang
sudo apt install git            # pasang paket (contoh: git)
sudo apt install build-essential g++ cmake
sudo apt remove nama_paket      # hapus paket
apt search nama                 # cari paket
```

Urutan yang benar: jalankan `sudo apt update` **dulu** sebelum `apt install` supaya daftar paketnya terbaru.

Jika perlu menjawab pertanyaan `Y/n` secara otomatis, tambahkan `-y`:

```bash
sudo apt install -y git
```

---

## 10. Proses dan Informasi Sistem

### Proses

Setiap program yang berjalan adalah sebuah **proses** dengan nomor unik (**PID**).

```bash
ps                  # proses di terminal ini
ps aux              # semua proses di sistem
top                 # monitor proses secara live (q untuk keluar)
htop                # versi top yang lebih nyaman (sudo apt install htop)
kill 1234           # minta proses dengan PID 1234 berhenti
kill -9 1234        # paksa berhenti
pkill nama_program  # hentikan berdasarkan nama
```

Tombol keyboard saat program berjalan di terminal:

| Tombol | Fungsi |
| --- | --- |
| `Ctrl + C` | Hentikan program yang sedang berjalan |
| `Ctrl + Z` | Jeda program (kirim ke background) |
| `Ctrl + D` | Akhiri input / keluar dari shell |

Menjalankan program di background dengan `&`:

```bash
./program &         # jalan di background
jobs                # lihat daftar job
fg                  # bawa job ke foreground
```

### Informasi sistem

```bash
whoami              # nama user saat ini
uname -a            # informasi kernel dan sistem
lsb_release -a      # versi Ubuntu
df -h               # sisa ruang disk
du -sh folder/      # ukuran sebuah folder
free -h             # pemakaian RAM
date                # tanggal dan jam
```

---

## 11. Jaringan dan SSH

### Cek koneksi

```bash
ping google.com         # tes koneksi (Ctrl+C untuk berhenti)
ip a                    # lihat alamat IP komputer ini
hostname -I             # alamat IP saja
```

### Mengunduh file

```bash
wget https://contoh.com/file.zip         # unduh file
curl https://contoh.com                  # tampilkan isi respons
```

### SSH: mengakses komputer lain

**SSH** memungkinkan kita masuk ke komputer lain (misalnya komputer di dalam robot) lewat terminal.

```bash
ssh namauser@192.168.1.10
```

Menyalin file antar komputer dengan `scp`:

```bash
scp program.cpp namauser@192.168.1.10:~/proyek/      # kirim ke robot
scp namauser@192.168.1.10:~/log.txt .                # ambil dari robot
```

Untuk mengakses komputer, server SSH harus terpasang di komputer tujuan (`sudo apt install openssh-server`).

---

## 12. Environment Variable dan `.bashrc`

**Environment variable** adalah variabel yang dibaca oleh shell dan program.

```bash
echo $HOME              # /home/ricii
echo $USER              # ricii
echo $PATH              # daftar folder tempat shell mencari program
export NAMA_ROBOT="R1"  # buat variabel (hanya untuk terminal ini)
echo $NAMA_ROBOT
```

`PATH` berisi daftar folder yang dicari saat kamu mengetik nama perintah. Itulah sebabnya `ls` bisa dijalankan dari mana saja.

### `.bashrc`

`~/.bashrc` adalah file yang dijalankan **setiap kali terminal baru dibuka**. Di sinilah pengaturan permanen ditulis.

```bash
nano ~/.bashrc
```

Tambahkan di baris paling bawah:

```bash
alias ll='ls -lah'
export NAMA_ROBOT="R1"
```

Terapkan tanpa menutup terminal:

```bash
source ~/.bashrc
```

> **Kaitannya dengan ROS2:** agar perintah `ros2` dikenal, environment ROS2 harus di-*source*. Biasanya baris berikut ditambahkan ke `.bashrc`:
>
> ```bash
> source /opt/ros/<distro>/setup.bash
> ```
>
> Ganti `<distro>` dengan versi ROS2 yang terpasang (misalnya `humble`). Jika lupa melakukan ini, muncul error `ros2: command not found`.

---

# Bagian B: Git

## 13. Apa itu Git?

**Git** adalah sistem *version control*: alat untuk mencatat setiap perubahan pada kode dari waktu ke waktu.

Tanpa Git, kita sering menemui folder seperti ini:

```
kode_robot_final.cpp
kode_robot_final_revisi.cpp
kode_robot_final_revisi2_BENAR.cpp
kode_robot_final_JANGAN_DIHAPUS.cpp
```

Dengan Git, kita punya **satu** file, dan seluruh riwayat perubahannya tersimpan rapi. Manfaatnya:

- **Riwayat.** Bisa kembali ke versi kode mana pun yang pernah disimpan.
- **Kerja tim.** Banyak orang bisa mengerjakan proyek yang sama tanpa saling menimpa.
- **Eksperimen aman.** Coba fitur baru di *branch* terpisah, tanpa merusak kode utama.
- **Backup.** Kode tersimpan di server (GitHub) dan tidak hilang jika laptop rusak.

> **Git dan GitHub itu berbeda.** Git adalah program yang berjalan di komputer kita. GitHub adalah layanan web untuk menyimpan repository Git secara online (ada juga GitLab, Bitbucket).

### Istilah penting

| Istilah | Arti |
| --- | --- |
| **Repository (repo)** | Folder proyek yang dilacak Git |
| **Commit** | Satu "foto" kondisi proyek pada suatu waktu, lengkap dengan pesan |
| **Branch** | Cabang jalur pengerjaan |
| **Remote** | Salinan repo di server (misalnya GitHub) |
| **Clone** | Mengunduh repo dari remote |
| **Push** | Mengirim commit lokal ke remote |
| **Pull** | Mengambil dan menggabungkan perubahan dari remote |
| **Merge** | Menggabungkan dua branch |

### Tiga area kerja Git

![Perjalanan perubahan file di Git](images/11-git-tiga-area.svg)

Cara membacanya: kita mengedit file, memilih perubahan mana yang akan dicatat (`add`), mencatatnya sebagai satu versi (`commit`), lalu mengirimnya ke server (`push`).

---

## 14. Instalasi dan Konfigurasi Awal

```bash
sudo apt update
sudo apt install -y git
git --version
```

Atur identitas satu kali saja. Informasi ini akan menempel di setiap commit.

```bash
git config --global user.name "Nama Kamu"
git config --global user.email "emailkamu@example.com"
git config --global init.defaultBranch main
git config --global core.editor nano
```

Cek hasilnya:

```bash
git config --list
```

> Gunakan email yang sama dengan akun GitHub kamu agar commit terhubung ke akun tersebut.

---

## 15. Alur Dasar: `init`, `add`, `commit`

### Membuat repo baru

```bash
mkdir proyek-robot
cd proyek-robot
git init
```

Perintah `git init` membuat folder tersembunyi `.git` yang menyimpan seluruh riwayat. **Jangan hapus atau ubah isinya secara manual.**

### Siklus kerja harian

```bash
echo "# Proyek Robot" > README.md     # 1. buat atau ubah file
git status                           # 2. lihat kondisi
git add README.md                    # 3. masukkan ke staging
git commit -m "Tambah README"        # 4. simpan sebagai commit
```

### `git status`

Perintah yang paling sering dipakai. Ia menunjukkan file mana yang baru, berubah, atau sudah di-staging.

```
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
```

### `git add`

```bash
git add main.cpp        # satu file
git add src/            # satu folder
git add .               # semua perubahan di folder saat ini
```

### `git commit`

```bash
git commit -m "Pesan commit"
```

#### Menulis pesan commit yang baik

Pesan commit adalah catatan untuk teman satu tim (dan dirimu di masa depan).

| Kurang baik | Lebih baik |
| --- | --- |
| `update` | `Tambah fungsi baca sensor ultrasonik` |
| `fix` | `Perbaiki crash saat file konfigurasi kosong` |
| `asdf` | `Ganti nama class Motor menjadi MotorController` |

Panduan singkat:

- Awali dengan kata kerja (Tambah, Perbaiki, Ubah, Hapus).
- Satu commit = satu perubahan yang utuh.
- Cukup singkat (sekitar 50 karakter) tetapi jelas.

---

## 16. Melihat Riwayat dan Perubahan

```bash
git log                     # riwayat lengkap
git log --oneline           # ringkas, satu baris per commit
git log --oneline --graph   # dengan gambar cabang
git diff                    # perubahan yang belum di-staging
git diff --staged           # perubahan yang sudah di-staging
git show <id-commit>        # detail satu commit
```

Contoh `git log --oneline`:

```
a1b2c3d Tambah fungsi baca sensor ultrasonik
9f8e7d6 Tambah README
```

Kode `a1b2c3d` adalah ID commit. Cukup tulis 7 karakter pertamanya.

Membaca keluaran `git diff`:

```diff
-    int speed = 10;
+    int speed = 20;
```

Baris dengan `-` dihapus, baris dengan `+` ditambahkan.

---

## 17. `.gitignore`

Tidak semua file perlu dimasukkan ke Git, misalnya hasil kompilasi, file sementara, atau data pribadi. Daftarkan di file bernama `.gitignore` di folder root repo.

```
# Hasil build C++
build/
*.o
a.out

# ROS2
install/
log/

# File editor
.vscode/
*.swp

# Rahasia (jangan pernah di-commit!)
.env
*.key
```

Aturan umum: yang di-commit adalah **kode sumber**, bukan hasil dari kode tersebut.

> **Jangan pernah commit password, token, atau kunci rahasia.** Setelah masuk ke riwayat Git, data itu sangat sulit dihapus sepenuhnya, apalagi jika sudah di-push ke GitHub.

---

## 18. Branch dan Merge

**Branch** adalah jalur pengerjaan terpisah. Kita bisa mengembangkan fitur baru di branch sendiri tanpa mengganggu `main` (kode utama yang stabil).

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch fitur-sensor
    checkout fitur-sensor
    commit id: "C"
    commit id: "D"
    checkout main
    commit id: "E"
    merge fitur-sensor
```

### Perintah branch

```bash
git branch                      # daftar branch (tanda * = branch aktif)
git branch fitur-sensor         # buat branch baru
git switch fitur-sensor         # pindah ke branch itu
git switch -c fitur-motor       # buat sekaligus pindah
git switch main                 # kembali ke main
git branch -d fitur-sensor      # hapus branch yang sudah di-merge
```

### Alur kerja dengan branch

```bash
git switch -c fitur-sensor      # 1. buat branch baru
# ... edit file ...
git add .
git commit -m "Tambah pembacaan sensor"
git switch main                 # 2. kembali ke main
git merge fitur-sensor          # 3. gabungkan fitur ke main
git branch -d fitur-sensor      # 4. hapus branch yang sudah selesai
```

> Pastikan semua perubahan sudah di-commit sebelum pindah branch. Jika belum, Git bisa menolak pindah atau membawa perubahan itu ke branch baru.

Nama branch sebaiknya jelas dan tanpa spasi, misalnya `fitur-sensor`, `fix-crash-motor`, atau `docs-readme`.

---

## 19. Remote: GitHub, `push`, `pull`, `clone`

Remote adalah salinan repo di server yang dipakai bersama. Setiap anggota punya salinan sendiri di laptop, dan bertukar perubahan lewat `push` dan `pull`.

![Remote: GitHub dan laptop tim](images/12-git-remote.svg)

### Persiapan

1. Buat akun di [github.com](https://github.com).
2. Buat repository baru lewat tombol **New** (jangan centang opsi README jika repo lokal sudah ada isinya).
3. Siapkan cara login. GitHub **tidak menerima password biasa** untuk Git di terminal. Pilih salah satu:
   - **Personal Access Token (PAT)** dipakai sebagai pengganti password saat memakai alamat `https://`. Buat di *Settings > Developer settings > Personal access tokens*.
   - **SSH key** (lebih praktis untuk jangka panjang), langkahnya ada di bawah.

#### Membuat SSH key (opsional, direkomendasikan)

```bash
ssh-keygen -t ed25519 -C "emailkamu@example.com"
cat ~/.ssh/id_ed25519.pub
```

Salin hasil `cat` (seluruh satu baris), lalu tempel di GitHub pada *Settings > SSH and GPG keys > New SSH key*. Uji koneksi:

```bash
ssh -T git@github.com
```

> Hanya bagikan file berakhiran `.pub` (kunci publik). File `id_ed25519` **tanpa** `.pub` adalah kunci privat dan tidak boleh diberikan kepada siapa pun.

### Menghubungkan repo lokal ke GitHub

```bash
git remote add origin https://github.com/username/proyek-robot.git
git remote -v                   # cek alamat remote
git branch -M main              # pastikan nama branch adalah main
git push -u origin main         # kirim pertama kali
```

`origin` adalah nama panggilan untuk alamat remote. Opsi `-u` menyimpan hubungan itu, sehingga selanjutnya cukup menulis `git push`.

### Perintah harian

```bash
git push                        # kirim commit ke remote
git pull                        # ambil dan gabungkan perubahan dari remote
git fetch                       # ambil saja, tanpa menggabungkan
git clone https://github.com/username/proyek-robot.git   # unduh repo
```

`git clone` otomatis membuat folder baru berisi repo lengkap dan menyiapkan `origin`.

> **Kebiasaan baik:** jalankan `git pull` **sebelum** mulai bekerja dan sebelum `git push`, supaya kamu selalu memakai versi terbaru.

---

## 20. Membatalkan Perubahan

Kesalahan itu wajar, dan Git menyediakan cara untuk memperbaikinya.

![Cara membatalkan perubahan](images/14-git-undo.svg)

| Situasi | Perintah |
| --- | --- |
| Batalkan perubahan file yang **belum** di-`add` | `git restore namafile` |
| Keluarkan file dari staging (perubahan tetap ada) | `git restore --staged namafile` |
| Ubah pesan commit **terakhir** (belum di-push) | `git commit --amend -m "Pesan baru"` |
| Buat commit baru yang membatalkan commit lama (aman) | `git revert <id-commit>` |
| Pindahkan HEAD ke commit lama, perubahan tetap ada | `git reset --soft <id-commit>` |
| Buang semua perubahan sampai commit tertentu | `git reset --hard <id-commit>` |

> **Peringatan:**
> - `git restore namafile` **membuang perubahan yang belum di-commit** dan tidak bisa dikembalikan.
> - `git reset --hard` menghapus perubahan secara permanen.
> - Jangan memakai `reset` atau `--amend` pada commit yang sudah di-`push` dan dipakai orang lain. Gunakan `git revert` karena aman untuk riwayat bersama.

Menyimpan perubahan sementara dengan `stash` (misalnya saat harus pindah branch tetapi pekerjaan belum selesai):

```bash
git stash               # simpan perubahan sementara
git switch main
# ... kerjakan hal lain ...
git switch fitur-sensor
git stash pop           # kembalikan perubahan yang disimpan
```

---

## 21. Menangani Merge Conflict

**Conflict** terjadi saat dua orang mengubah **baris yang sama** pada file yang sama. Git tidak tahu versi mana yang benar, jadi kita yang memutuskan. Ini hal yang normal dan bukan tanda kamu salah.

Saat `git merge` atau `git pull` menemui konflik, Git menandai file seperti ini:

```
<<<<<<< HEAD
int speed = 10;
=======
int speed = 20;
>>>>>>> fitur-motor
```

- Bagian antara `<<<<<<< HEAD` dan `=======` adalah versi **milikmu** (branch saat ini).
- Bagian antara `=======` dan `>>>>>>>` adalah versi **dari branch lain**.

![Alur merge conflict](images/13-merge-conflict.svg)

### Langkah penyelesaian

1. Jalankan `git status` untuk melihat file mana yang konflik.
2. Buka file, pilih (atau gabungkan) versi yang benar, lalu **hapus semua tanda** `<<<<<<<`, `=======`, `>>>>>>>`.

   ```
   int speed = 20;
   ```

3. Simpan file, lalu:

   ```bash
   git add namafile
   git commit -m "Selesaikan konflik pada speed motor"
   ```

4. Jika ingin membatalkan merge dan kembali seperti semula: `git merge --abort`.

Cara mengurangi konflik: sering `pull`, buat commit kecil, dan bagi pekerjaan supaya tiap orang mengubah file yang berbeda.

---

## 22. Alur Kerja Tim

Alur yang umum dipakai di tim, dan cocok untuk tim Robocon:

```mermaid
flowchart TD
    A[git pull di main] --> B[git switch -c fitur-baru]
    B --> C[Edit kode, add, commit]
    C --> D[git push -u origin fitur-baru]
    D --> E[Buat Pull Request di GitHub]
    E --> F[Teman mereview kode]
    F --> G[Merge ke main]
    G --> A
```

**Pull Request (PR)** adalah permintaan di GitHub agar branch kita digabung ke `main`. Di sana teman bisa memberi komentar dan menyetujui sebelum digabung. Ini menjaga `main` tetap bersih dan berfungsi.

Aturan sederhana untuk tim:

1. Jangan langsung bekerja di `main`. Selalu buat branch sendiri.
2. `git pull` sebelum mulai bekerja.
3. Commit kecil dan sering, dengan pesan yang jelas.
4. Satu branch untuk satu tugas atau fitur.
5. Jangan commit file hasil build atau data rahasia (lihat `.gitignore`).
6. Review kode teman dengan sopan dan jelas.

### Fork (untuk ikut berkontribusi ke repo orang lain)

1. Klik **Fork** di GitHub untuk menyalin repo ke akunmu.
2. `git clone` hasil fork itu.
3. Buat branch, commit, dan `push`.
4. Buka Pull Request dari fork ke repo asli.

---

# Cheat Sheet

### Linux

| Perintah | Fungsi |
| --- | --- |
| `pwd` | Lokasi saat ini |
| `ls -la` | Isi folder, detail, termasuk file tersembunyi |
| `cd <folder>` | Pindah folder (`..` naik, `~` home, `-` sebelumnya) |
| `mkdir -p a/b` | Buat folder (termasuk induknya) |
| `touch f` | Buat file kosong |
| `cp -r a b` | Salin file atau folder |
| `mv a b` | Pindah atau ganti nama |
| `rm -r a` | Hapus (permanen!) |
| `cat`, `less`, `head`, `tail` | Lihat isi file |
| `nano f` | Edit file |
| `>`, `>>`, `\|` | Redirect dan pipe |
| `find . -name "x"` | Cari file |
| `grep -rn "teks" .` | Cari teks di dalam file |
| `chmod +x f` | Beri izin execute |
| `sudo` | Jalankan sebagai administrator |
| `sudo apt install x` | Pasang software |
| `ps aux`, `top`, `kill` | Proses |
| `df -h`, `free -h` | Disk dan RAM |
| `ssh user@ip` | Masuk ke komputer lain |
| `source ~/.bashrc` | Muat ulang konfigurasi terminal |

### Git

| Perintah | Fungsi |
| --- | --- |
| `git init` | Buat repo baru |
| `git clone <url>` | Unduh repo |
| `git status` | Lihat kondisi |
| `git add .` | Staging semua perubahan |
| `git commit -m "pesan"` | Simpan commit |
| `git log --oneline` | Riwayat ringkas |
| `git diff` | Lihat perubahan |
| `git branch` | Daftar branch |
| `git switch -c <nama>` | Buat dan pindah branch |
| `git merge <nama>` | Gabungkan branch |
| `git pull` | Ambil perubahan dari remote |
| `git push` | Kirim commit ke remote |
| `git restore <file>` | Batalkan perubahan file |
| `git stash` / `git stash pop` | Simpan dan kembalikan sementara |

---

# Latihan

### Latihan Linux

1. Buat struktur folder berikut hanya dengan perintah terminal:

   ```
   robocon/
   ├── src/
   │   └── main.cpp
   ├── docs/
   │   └── catatan.txt
   └── README.md
   ```

2. Isi `catatan.txt` dengan tiga baris teks memakai `echo` dan `>>`. Lalu tampilkan baris ke-2 dan ke-3 saja (petunjuk: `head`, `tail`, dan pipe).
3. Salin folder `robocon` menjadi `robocon_backup`, lalu hapus `robocon_backup`.
4. Cari semua file berakhiran `.cpp` di folder home kamu.
5. Cari kata `include` di semua file `.cpp` dalam sebuah folder beserta nomor barisnya.
6. Pasang `htop` dengan `apt`, lalu lihat program mana yang memakai RAM paling besar.
7. Tambahkan `alias ll='ls -lah'` ke `.bashrc` dan pastikan perintah `ll` berfungsi.

### Latihan Git

1. Buat repo baru `latihan-git`, tambahkan `README.md`, dan buat commit pertama.
2. Buat file `main.cpp` berisi program "Hello Robocon", lalu commit dengan pesan yang baik.
3. Buat branch `fitur-sapa`, ubah pesan di `main.cpp`, lalu commit. Kembali ke `main` dan `merge` branch tersebut.
4. Buat `.gitignore` yang mengabaikan folder `build/` dan file `*.o`. Buktikan dengan membuat file `tes.o` lalu cek `git status`.
5. Buat repo di GitHub, hubungkan dengan `git remote add`, lalu `push`.
6. Berpasangan dengan teman: satu orang `clone` repo yang lain, mengubah `README.md`, lalu `push`. Pemilik repo menjalankan `git pull` untuk melihat perubahan itu.
7. **Tantangan konflik:** dua orang mengubah baris yang sama di `README.md`, lalu coba `push` bergantian. Selesaikan konflik yang muncul.
8. Gunakan `git log --oneline --graph` untuk melihat riwayat hasil latihan.

---

> **Langkah selanjutnya:** setelah nyaman dengan terminal dan Git, lanjut ke materi OOP dan ROS2. Simpan hasil latihan dan project kamu di repository GitHub sendiri.
