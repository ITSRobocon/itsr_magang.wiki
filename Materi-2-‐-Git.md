Git adalah sistem version control yang digunakan untuk melacak perubahan kode, mengelola history project, dan memungkinkan kolaborasi banyak orang dalam satu codebase tanpa saling menimpa pekerjaan.

# Kenapa Perlu Version Control

Tanpa version control, tim yang mengerjakan kode yang sama biasanya saling kirim file lewat chat atau menyimpan banyak folder seperti `project_final`, `project_final_fix`, `project_final_fix2`. Cara ini rawan konflik dan sulit dilacak siapa mengubah apa.

Dengan Git, setiap perubahan tercatat sebagai commit, punya riwayat lengkap, dan setiap orang bisa bekerja di branch masing-masing tanpa mengganggu kode orang lain.

# Instalasi dan Konfigurasi

Setelah Git terinstall, atur identitas yang akan tercatat di setiap commit.

```bash
git config --global user.name "Nama Kamu"
git config --global user.email "email@kamu.com"
```

Cek konfigurasi yang sudah diset:

```bash
git config --list
```

# Konsep Dasar

- **Repository (repo)** — folder project yang dilacak oleh Git.
- **Commit** — snapshot perubahan kode pada suatu waktu, disertai pesan penjelasan.
- **Branch** — cabang pengembangan terpisah dari branch utama, biasa dipakai untuk fitur baru.
- **Remote** — salinan repository yang tersimpan di server seperti GitHub.
- **Working directory, Staging area, Repository** — tiga area utama tempat perubahan file bergerak sebelum benar-benar tersimpan sebagai commit.

# Alur Kerja Dasar

## Membuat Repository

```bash
git init
```

Perintah ini membuat folder `.git` yang menandakan folder tersebut sudah dilacak oleh Git.

## Mengecek Status

```bash
git status
```

Menampilkan file mana yang berubah, belum di-staging, atau sudah siap di-commit.

## Menambahkan Perubahan ke Staging

```bash
git add nama_file.cpp
git add .
```

`git add .` menambahkan seluruh perubahan di folder saat ini ke staging area.

## Membuat Commit

```bash
git commit -m "Tambah fungsi kalkulasi kecepatan motor"
```

Pesan commit sebaiknya singkat, jelas, dan menjelaskan apa yang berubah, bukan sekadar "update" atau "fix".

## Melihat Riwayat Commit

```bash
git log
git log --oneline
```

# Branching

Branch dipakai supaya pengembangan fitur baru tidak langsung tercampur ke kode utama sebelum siap.

```bash
git branch fitur-kalman-filter
git checkout fitur-kalman-filter
git checkout -b fitur-kalman-filter
```

Baris pertama membuat branch baru, baris kedua berpindah ke branch tersebut, dan baris ketiga melakukan keduanya sekaligus.

Melihat daftar branch:

```bash
git branch
```

## Merge

Menggabungkan branch fitur ke branch utama setelah pengerjaan selesai.

```bash
git checkout main
git merge fitur-kalman-filter
```

Jika ada perubahan yang bentrok di file yang sama, Git akan menandai *merge conflict* dan bagian yang bentrok harus diselesaikan manual sebelum commit merge dibuat.

# Bekerja dengan Remote

## Clone Repository

```bash
git clone https://github.com/namaorganisasi/nama-repo.git
```

## Menghubungkan Repository Lokal ke Remote

```bash
git remote add origin https://github.com/namaorganisasi/nama-repo.git
```

## Push dan Pull

```bash
git push origin main
git pull origin main
```

Baris pertama mengirim commit lokal ke remote, baris kedua mengambil perubahan terbaru dari remote.

`git fetch` mengambil update dari remote tanpa langsung menggabungkannya ke branch lokal, berbeda dengan `git pull` yang langsung melakukan merge.

```bash
git fetch origin
```

# Alur Kolaborasi Tim

Alur umum yang dipakai saat kerja tim menggunakan branch per fitur:

```
main
  |
  v
buat branch fitur
  |
  v
commit perubahan
  |
  v
push ke remote
  |
  v
buat Pull Request
  |
  v
review oleh tim
  |
  v
merge ke main
```

Beberapa aturan yang biasa dipakai:

- Jangan langsung commit ke branch `main`, gunakan branch fitur terpisah.
- Satu branch untuk satu fitur atau perbaikan, jangan dicampur.
- Tulis pesan commit yang jelas agar mudah ditelusuri saat debugging.
- Lakukan `git pull` sebelum mulai kerja agar branch lokal tidak ketinggalan.

# .gitignore

File `.gitignore` dipakai untuk menandai file atau folder yang tidak perlu ikut dilacak Git, misalnya file build, folder dependency, atau file konfigurasi lokal.

```
build/
node_modules/
.env
```

Baris pertama mengabaikan folder build, baris kedua folder dependency, dan baris ketiga file environment lokal.

# Perintah yang Sering Dipakai

| Perintah | Fungsi |
|---|---|
| `git init` | Membuat repository baru |
| `git status` | Melihat status perubahan file |
| `git add` | Menambahkan file ke staging area |
| `git commit -m "pesan"` | Menyimpan perubahan sebagai commit |
| `git log` | Melihat riwayat commit |
| `git branch` | Melihat atau membuat branch |
| `git checkout` | Berpindah branch |
| `git merge` | Menggabungkan branch |
| `git clone` | Menyalin repository dari remote |
| `git push` | Mengirim commit ke remote |
| `git pull` | Mengambil dan menggabungkan perubahan remote |
| `git fetch` | Mengambil perubahan remote tanpa merge |