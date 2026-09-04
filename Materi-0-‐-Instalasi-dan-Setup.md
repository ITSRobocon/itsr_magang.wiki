# Instalasi ROS2 Humble dan Webots

Halaman ini merupakan panduan instalasi lingkungan pengembangan ROS2 untuk Modul ITS Robocon Programming.

Lingkungan yang digunakan adalah:

```text
Windows 10/11
      ↓
WSL 2
      ↓
Ubuntu 22.04 LTS
      ↓
ROS2 Humble Hawksbill
      ↓
VS Code dengan WSL Extension
      ↓
Webots dan RViz2
```

Panduan ini perlu diselesaikan sebelum mengikuti:

- **Materi 3: ROS2 Teori dan Turtlesim**
- **Materi 4: ROS2 Simulasi dengan Webots**

---

## Learning Outcomes

Setelah menyelesaikan bagian ini, mahasiswa diharapkan mampu:

1. menginstal WSL 2 pada Windows;
2. menginstal Ubuntu 22.04 LTS melalui WSL;
3. melakukan konfigurasi awal Ubuntu;
4. menginstal ROS2 Humble Hawksbill;
5. mengonfigurasi environment ROS2;
6. menguji komunikasi ROS2 menggunakan talker dan listener;
7. menginstal `rosdep` dan `colcon`;
8. membuat workspace ROS2;
9. menghubungkan VS Code dengan Ubuntu WSL;
10. menjalankan aplikasi GUI Linux melalui WSL;
11. menjalankan RViz2;
12. menginstal integrasi Webots untuk ROS2;
13. memverifikasi seluruh instalasi.

---

# 1. Spesifikasi Lingkungan

Panduan ini menggunakan kombinasi perangkat lunak berikut:

| Komponen | Versi atau Pilihan |
|---|---|
| Sistem operasi utama | Windows 10 atau Windows 11 |
| Linux environment | WSL 2 |
| Distribusi Linux | Ubuntu 22.04 LTS Jammy Jellyfish |
| ROS2 | ROS2 Humble Hawksbill |
| Instalasi ROS2 | Debian package |
| Editor | Visual Studio Code versi Windows |
| Integrasi editor | VS Code WSL Extension |
| Bahasa pemrograman | Python dan C++ |
| Build system | colcon |
| Dependency manager | rosdep |
| Simulator | Webots |
| Integrasi simulator | webots_ros2 |
| Visualisasi | RViz2 |
| Pemodelan robot | URDF dan Xacro |
| Version control | Git dan GitHub |

> [!IMPORTANT]
> Seluruh perintah dalam panduan ini menggunakan ROS2 Humble dan Ubuntu 22.04. Jangan mencampurkan perintah dari ROS2 Jazzy, Iron, Rolling, atau distribusi ROS2 lainnya.

Perhatikan perubahan nama berikut ketika membaca dokumentasi lain:

```text
Ubuntu 24.04    → Ubuntu 22.04
Noble           → Jammy
ROS2 Jazzy      → ROS2 Humble
jazzy           → humble
ros-jazzy-*     → ros-humble-*
/opt/ros/jazzy  → /opt/ros/humble
```

---

# 2. Mengenal Terminal yang Digunakan

Panduan ini menggunakan dua jenis terminal.

## 2.1 PowerShell

PowerShell merupakan terminal Windows.

Perintah dengan label berikut dijalankan di PowerShell:

```powershell
wsl --status
```

Beberapa perintah WSL perlu dijalankan dengan memilih:

```text
Run as administrator
```

## 2.2 Terminal Ubuntu WSL

Terminal Ubuntu digunakan untuk menjalankan perintah Linux dan ROS2.

Perintah dengan label berikut dijalankan di Ubuntu:

```bash
sudo apt update
```

> [!WARNING]
> Jangan menjalankan perintah `apt`, `source`, `ros2`, `colcon`, atau `rosdep` di PowerShell. Perintah tersebut dijalankan di terminal Ubuntu WSL.

---

# 3. Persyaratan Sistem

Sebelum memulai instalasi, pastikan komputer memenuhi persyaratan berikut:

- menggunakan Windows 10 atau Windows 11;
- memiliki akses Administrator;
- virtualisasi telah aktif;
- memiliki koneksi internet;
- memiliki ruang penyimpanan yang mencukupi;
- Windows telah diperbarui.

## 3.1 Memeriksa Virtualisasi

1. Buka **Task Manager**.
2. Pilih tab **Performance**.
3. Pilih **CPU**.
4. Periksa bagian **Virtualization**.

Nilai yang diharapkan:

```text
Virtualization: Enabled
```

Jika masih `Disabled`, virtualisasi perlu diaktifkan melalui BIOS atau UEFI. Nama pengaturannya dapat berbeda pada setiap produsen laptop.

---

# 4. Instalasi WSL 2

WSL atau Windows Subsystem for Linux memungkinkan lingkungan Linux dijalankan di Windows tanpa instalasi dual boot.

## 4.1 Buka PowerShell sebagai Administrator

1. Klik menu **Start**.
2. Cari **PowerShell**.
3. Klik kanan PowerShell.
4. Pilih **Run as administrator**.

## 4.2 Instal WSL

Jalankan:

```powershell
wsl --install
```

Restart Windows apabila diminta.

## 4.3 Perbarui WSL

Setelah Windows kembali menyala, buka PowerShell sebagai Administrator:

```powershell
wsl --update
```

## 4.4 Gunakan WSL 2 sebagai Default

```powershell
wsl --set-default-version 2
```

## 4.5 Periksa Status WSL

```powershell
wsl --status
```

## 4.6 Tampilkan Distribusi Linux yang Tersedia

```powershell
wsl --list --online
```

Cari distribusi bernama:

```text
Ubuntu-22.04
```

> [!NOTE]
> Nama persis distribusi mengikuti hasil dari `wsl --list --online`. Gunakan nama yang ditampilkan oleh PowerShell.

---

# 5. Instalasi Ubuntu 22.04

## 5.1 Instal Ubuntu 22.04

Jalankan melalui PowerShell:

```powershell
wsl --install -d Ubuntu-22.04
```

Jika diminta, restart Windows.

## 5.2 Jalankan Ubuntu

Ubuntu dapat dibuka dari menu Start atau melalui PowerShell:

```powershell
wsl -d Ubuntu-22.04
```

## 5.3 Buat Pengguna Ubuntu

Ketika Ubuntu dibuka pertama kali, pengguna akan diminta membuat username dan password Linux:

```text
Enter new UNIX username:
New password:
Retype new password:
```

> [!NOTE]
> Karakter password tidak akan terlihat saat diketik. Hal tersebut merupakan perilaku normal terminal Linux.

Username dan password Ubuntu tidak harus sama dengan akun Windows.

## 5.4 Verifikasi Versi WSL

Buka PowerShell:

```powershell
wsl --list --verbose
```

Output yang diharapkan kurang lebih:

```text
NAME            STATE           VERSION
Ubuntu-22.04    Running         2
```

Jika kolom `VERSION` masih menunjukkan `1`, jalankan:

```powershell
wsl --set-version Ubuntu-22.04 2
```

Periksa kembali:

```powershell
wsl --list --verbose
```

## 5.5 Verifikasi Versi Ubuntu

Buka terminal Ubuntu, kemudian jalankan:

```bash
lsb_release -a
```

Output harus menunjukkan:

```text
Description: Ubuntu 22.04
Codename:    jammy
```

Pemeriksaan tambahan:

```bash
cat /etc/os-release
```

```bash
uname -a
```

> [!IMPORTANT]
> Lanjutkan instalasi hanya jika Ubuntu menunjukkan versi `22.04` dan codename `jammy`.

---

# 6. Konfigurasi Awal Ubuntu 22.04

Sistem Ubuntu perlu diperbarui sebelum ROS2 dipasang.

## 6.1 Perbarui Daftar Package

```bash
sudo apt update
```

## 6.2 Perbarui Package Sistem

```bash
sudo apt upgrade -y
```

Pembaruan ini penting terutama pada instalasi baru Ubuntu 22.04.

## 6.3 Instal Tool Dasar

```bash
sudo apt install -y \
  build-essential \
  software-properties-common \
  curl \
  wget \
  git \
  unzip \
  locales \
  python3 \
  python3-pip \
  python3-venv
```

Package tersebut mencakup:

| Package | Kegunaan |
|---|---|
| `build-essential` | Compiler dan tool dasar untuk proses build |
| `software-properties-common` | Pengelolaan repository Ubuntu |
| `curl` | Mengambil data melalui URL |
| `wget` | Mengunduh file |
| `git` | Version control |
| `unzip` | Mengekstrak file ZIP |
| `locales` | Mengatur locale sistem |
| `python3` | Interpreter Python 3 |
| `python3-pip` | Package manager Python |
| `python3-venv` | Membuat Python virtual environment |

## 6.4 Verifikasi Tool Dasar

```bash
git --version
```

```bash
python3 --version
```

```bash
gcc --version
```

```bash
curl --version
```

Masing-masing perintah harus menampilkan informasi versi.

---

# 7. Konfigurasi Locale UTF-8

ROS2 membutuhkan lingkungan yang mendukung UTF-8.

## 7.1 Periksa Locale

```bash
locale
```

## 7.2 Instal Package Locale

```bash
sudo apt update
sudo apt install -y locales
```

## 7.3 Buat Locale UTF-8

```bash
sudo locale-gen en_US en_US.UTF-8
```

## 7.4 Atur Locale

```bash
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
```

Aktifkan untuk terminal saat ini:

```bash
export LANG=en_US.UTF-8
```

## 7.5 Verifikasi Locale

```bash
locale
```

Output harus memuat nilai yang menggunakan:

```text
en_US.UTF-8
```

---

# 8. Instalasi ROS2 Humble

ROS2 Humble dipasang melalui package Debian pada Ubuntu 22.04.

## 8.1 Periksa Versi Ubuntu

```bash
lsb_release -cs
```

Output wajib:

```text
jammy
```

Jika output bukan `jammy`, jangan melanjutkan menggunakan panduan ini.

## 8.2 Aktifkan Repository Universe

```bash
sudo apt install -y software-properties-common
```

```bash
sudo add-apt-repository universe
```

Tekan `Enter` jika diminta.

## 8.3 Instal curl

```bash
sudo apt update
sudo apt install -y curl
```

## 8.4 Ambil Versi Terbaru ros2-apt-source

Salin perintah berikut tanpa mengubah karakter `&&`, tanda kutip, atau simbol lainnya:

```bash
export ROS_APT_SOURCE_VERSION=$(curl -s \
  https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest \
  | grep -F "tag_name" \
  | awk -F '"' '{print $4}')
```

Periksa nilai yang diperoleh:

```bash
echo $ROS_APT_SOURCE_VERSION
```

Output tidak boleh kosong.

## 8.5 Unduh ros2-apt-source

```bash
curl -L -o /tmp/ros2-apt-source.deb \
  "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
```

> [!IMPORTANT]
> Gunakan karakter `&&`, bukan teks `&amp;&amp;`. Teks `&amp;&amp;` merupakan hasil encoding HTML dan akan membuat perintah gagal.

Periksa file:

```bash
ls -lh /tmp/ros2-apt-source.deb
```

## 8.6 Instal ros2-apt-source

```bash
sudo dpkg -i /tmp/ros2-apt-source.deb
```

## 8.7 Perbarui Sistem

```bash
sudo apt update
sudo apt upgrade -y
```

## 8.8 Instal ROS2 Humble Desktop

```bash
sudo apt install -y ros-humble-desktop
```

Varian Desktop digunakan karena mencakup:

- ROS2;
- RViz2;
- demo ROS2;
- tutorial;
- tool visualisasi.

## 8.9 Instal Development Tools

```bash
sudo apt install -y ros-dev-tools
```

---

# 9. Konfigurasi Environment ROS2

Environment ROS2 harus diaktifkan agar terminal dapat menemukan perintah dan package ROS2.

## 9.1 Aktifkan ROS2 pada Terminal Saat Ini

```bash
source /opt/ros/humble/setup.bash
```

## 9.2 Verifikasi ROS2

```bash
echo $ROS_DISTRO
```

Output:

```text
humble
```

Periksa ROS2 CLI:

```bash
ros2 --help
```

## 9.3 Aktifkan ROS2 secara Otomatis

Tambahkan perintah sourcing ke `.bashrc`:

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
```

> [!IMPORTANT]
> Gunakan karakter `>>`, bukan teks `&gt;&gt;`.

Muat ulang `.bashrc`:

```bash
source ~/.bashrc
```

## 9.4 Periksa Environment Variable

```bash
printenv | grep -i ROS
```

Output seharusnya mencakup:

```text
ROS_VERSION=2
ROS_PYTHON_VERSION=3
ROS_DISTRO=humble
```

## 9.5 Periksa Baris pada bashrc

```bash
tail -n 10 ~/.bashrc
```

Pastikan baris berikut tidak ditambahkan berulang kali:

```bash
source /opt/ros/humble/setup.bash
```

Jika perlu mengedit `.bashrc`:

```bash
nano ~/.bashrc
```

Simpan menggunakan:

```text
Ctrl + O
Enter
Ctrl + X
```

---

# 10. Pengujian Talker dan Listener

Pengujian ini memastikan instalasi ROS2 dapat menjalankan node dan mengirim message melalui topic.

## 10.1 Jalankan Talker

Buka terminal Ubuntu pertama:

```bash
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_cpp talker
```

Output akan memuat pesan seperti:

```text
Publishing
```

Biarkan terminal pertama tetap berjalan.

## 10.2 Jalankan Listener

Buka terminal Ubuntu kedua:

```bash
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_py listener
```

Listener seharusnya menerima message dari talker.

## 10.3 Periksa Node

Buka terminal Ubuntu ketiga:

```bash
ros2 node list
```

## 10.4 Periksa Topic

```bash
ros2 topic list
```

Topic berikut seharusnya muncul:

```text
/chatter
```

## 10.5 Lihat Message

```bash
ros2 topic echo /chatter
```

## 10.6 Periksa Informasi Topic

```bash
ros2 topic info /chatter
```

## 10.7 Hentikan Program

Tekan:

```text
Ctrl + C
```

pada terminal talker dan listener.

Jika talker dan listener dapat berkomunikasi, instalasi dasar ROS2 telah berhasil.

---

# 11. Instalasi rosdep dan colcon

## 11.1 Pengertian rosdep

`rosdep` digunakan untuk membaca dan memasang dependensi yang diperlukan oleh package ROS2.

## 11.2 Pengertian colcon

`colcon` digunakan untuk membangun satu atau beberapa package di dalam workspace ROS2.

## 11.3 Instal rosdep dan colcon

```bash
sudo apt update
sudo apt install -y \
  python3-rosdep \
  python3-colcon-common-extensions
```

## 11.4 Inisialisasi rosdep

```bash
sudo rosdep init
```

Kemudian:

```bash
rosdep update
```

> [!NOTE]
> `sudo rosdep init` umumnya hanya dijalankan satu kali. Jika muncul pesan bahwa file konfigurasi sudah tersedia, lanjutkan dengan `rosdep update`.

Jangan menggunakan:

```bash
sudo rosdep update
```

## 11.5 Verifikasi

```bash
rosdep --version
```

```bash
colcon --help
```

---

# 12. Instalasi Dependensi Pemodelan Robot

Instal package yang diperlukan untuk URDF, Xacro, joint state, dan TF2:

```bash
sudo apt install -y \
  ros-humble-xacro \
  ros-humble-robot-state-publisher \
  ros-humble-joint-state-publisher \
  ros-humble-joint-state-publisher-gui \
  ros-humble-tf2-tools
```

## Fungsi Package

| Package | Fungsi |
|---|---|
| `ros-humble-xacro` | Membuat file URDF modular |
| `ros-humble-robot-state-publisher` | Mempublikasikan transformasi robot berdasarkan URDF |
| `ros-humble-joint-state-publisher` | Mempublikasikan nilai joint |
| `ros-humble-joint-state-publisher-gui` | Mengubah nilai joint melalui GUI |
| `ros-humble-tf2-tools` | Memeriksa struktur transformasi TF |

---

# 13. Membuat Workspace ROS2

Workspace yang digunakan dalam modul ini adalah:

```text
~/ros2_ws
```

## 13.1 Buat Workspace

```bash
mkdir -p ~/ros2_ws/src
```

## 13.2 Masuk ke Workspace

```bash
cd ~/ros2_ws
```

## 13.3 Aktifkan Underlay ROS2

```bash
source /opt/ros/humble/setup.bash
```

## 13.4 Build Workspace

```bash
colcon build
```

## 13.5 Periksa Hasil Build

```bash
ls
```

Output yang diharapkan:

```text
build
install
log
src
```

Keterangan:

| Folder | Fungsi |
|---|---|
| `src` | Menyimpan source code package |
| `build` | Menyimpan file sementara proses build |
| `install` | Menyimpan package yang selesai dibangun |
| `log` | Menyimpan log proses build |

## 13.6 Aktifkan Overlay Workspace

```bash
source ~/ros2_ws/install/setup.bash
```

## 13.7 Aktifkan Overlay secara Otomatis

Lakukan langkah ini hanya setelah workspace berhasil dibangun.

```bash
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
```

Muat ulang:

```bash
source ~/.bashrc
```

## 13.8 Urutan Sourcing

Urutan yang benar adalah:

```bash
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
```

Instalasi ROS2 Humble disebut **underlay**, sedangkan workspace lokal disebut **overlay**.

## 13.9 Build dengan Symlink Install

Untuk pengembangan package Python:

```bash
cd ~/ros2_ws
colcon build --symlink-install
```

## 13.10 Build Package Tertentu

Untuk menghemat sumber daya:

```bash
colcon build --packages-select nama_package
```

Contoh:

```bash
colcon build --packages-select robot_controller
```

## 13.11 Membatasi Proses Build

Untuk laptop dengan RAM terbatas:

```bash
colcon build --parallel-workers 1
```

## 13.12 Instal Dependensi Workspace

Ketika package telah ditambahkan ke folder `src`:

```bash
cd ~/ros2_ws
```

```bash
rosdep install \
  --from-paths src \
  --ignore-src \
  --rosdistro humble \
  -r -y
```

---

# 14. Instalasi Visual Studio Code

VS Code dipasang pada Windows, sedangkan source code dan tool ROS2 berjalan di Ubuntu WSL.

## 14.1 Instal VS Code pada Windows

Unduh Visual Studio Code melalui:

https://code.visualstudio.com/Download

Saat instalasi, aktifkan opsi untuk menambahkan VS Code ke PATH apabila tersedia.

> [!WARNING]
> Pada alur modul ini, jangan memasang VS Code menggunakan `sudo apt install code` di Ubuntu.

## 14.2 Instal Ekstensi WSL

1. Buka VS Code.
2. Pilih menu **Extensions**.
3. Cari `WSL`.
4. Instal ekstensi WSL dari Microsoft.

## 14.3 Buka Workspace dari Ubuntu

Buka terminal Ubuntu:

```bash
cd ~/ros2_ws
```

Jalankan:

```bash
code .
```

Pada penggunaan pertama, VS Code akan menyiapkan komponen yang dibutuhkan untuk terhubung ke WSL.

## 14.4 Periksa Koneksi WSL

Periksa indikator di sudut kiri bawah VS Code.

Pastikan VS Code menunjukkan bahwa jendela telah terhubung ke WSL atau Ubuntu.

## 14.5 Ekstensi yang Disarankan

### Ekstensi utama

- WSL
- Python
- C/C++
- ROS

### Ekstensi pendukung

- CMake Tools
- XML
- YAML
- GitLens

Pastikan ekstensi yang digunakan untuk pengembangan dipasang atau diaktifkan pada environment WSL, bukan hanya pada sisi lokal Windows.

## 14.6 Verifikasi Terminal VS Code

Buka terminal di VS Code:

```text
Terminal → New Terminal
```

Jalankan:

```bash
uname -a
```

Kemudian:

```bash
echo $ROS_DISTRO
```

Output:

```text
humble
```

---

# 15. Pengujian GUI pada WSL

Webots dan RViz2 membutuhkan dukungan aplikasi GUI.

## 15.1 Instal Aplikasi Pengujian

```bash
sudo apt update
sudo apt install -y x11-apps
```

## 15.2 Jalankan xeyes

```bash
xeyes
```

Jika jendela `xeyes` muncul, dukungan aplikasi GUI Linux telah berfungsi.

## 15.3 Periksa Environment Display

```bash
echo $DISPLAY
```

```bash
echo $WAYLAND_DISPLAY
```

## 15.4 Jika GUI Tidak Muncul

Tutup Ubuntu. Buka PowerShell sebagai Administrator:

```powershell
wsl --update
```

Kemudian:

```powershell
wsl --shutdown
```

Buka kembali Ubuntu dan jalankan:

```bash
xeyes
```

---

# 16. Pengujian RViz2

RViz2 adalah tool visualisasi ROS2. RViz2 bukan simulator fisika.

RViz2 dapat digunakan untuk menampilkan:

- model URDF;
- transformasi TF;
- LaserScan;
- PointCloud;
- Odometry;
- Path;
- Marker;
- Pose;
- data sensor lainnya.

## 16.1 Pastikan RViz2 Terpasang

RViz2 sudah termasuk dalam `ros-humble-desktop`.

Untuk memastikan package tersedia:

```bash
sudo apt update
sudo apt install -y ros-humble-rviz2
```

## 16.2 Jalankan RViz2

```bash
source /opt/ros/humble/setup.bash
rviz2
```

## 16.3 Verifikasi Package

```bash
ros2 pkg list | grep rviz
```

## 16.4 Menghentikan RViz2

Tutup jendela RViz2 atau tekan:

```text
Ctrl + C
```

pada terminal yang menjalankan RViz2.

> [!TIP]
> Pada laptop dengan sumber daya terbatas, RViz2 tidak perlu selalu dijalankan bersamaan dengan Webots.

---

# 17. Instalasi Webots dan webots_ros2

## 17.1 Pengertian Webots

Webots merupakan simulator robot yang digunakan untuk:

- membuat lingkungan simulasi;
- menguji gerakan robot;
- menggunakan sensor virtual;
- mengendalikan aktuator;
- menguji algoritma sebelum diterapkan pada robot fisik.

`webots_ros2` menyediakan integrasi antara Webots dan ROS2.

Salah satu komponennya adalah:

```text
webots_ros2_driver
```

## 17.2 Instal webots_ros2

Gunakan package resmi ROS2 Humble:

```bash
sudo apt update
sudo apt install -y ros-humble-webots-ros2
```

## 17.3 Verifikasi Package

```bash
ros2 pkg list | grep webots
```

Output seharusnya menampilkan package yang berhubungan dengan Webots.

## 17.4 Jalankan Contoh Webots

Aktifkan ROS2:

```bash
source /opt/ros/humble/setup.bash
```

Jalankan contoh:

```bash
ros2 launch webots_ros2_universal_robot multirobot_launch.py
```

Jika instalasi Webots belum ditemukan, `webots_ros2` dapat menampilkan tawaran untuk memasang versi Webots yang kompatibel.

## 17.5 Periksa Node dan Topic

Ketika simulasi berjalan, buka terminal baru:

```bash
ros2 node list
```

Periksa topic:

```bash
ros2 topic list
```

## 17.6 Memeriksa Lokasi Webots

```bash
echo $ROS2_WEBOTS_HOME
```

```bash
echo $WEBOTS_HOME
```

Contoh lokasi instalasi Webots di Linux:

```text
/usr/local/webots
/snap/webots/current/usr/share/webots
```

Jika Webots benar-benar berada di `/usr/local/webots`, environment variable dapat diatur menggunakan:

```bash
export WEBOTS_HOME=/usr/local/webots
```

Untuk membuatnya permanen:

```bash
echo "export WEBOTS_HOME=/usr/local/webots" >> ~/.bashrc
source ~/.bashrc
```

> [!WARNING]
> Jangan menetapkan `WEBOTS_HOME` sebelum memastikan lokasi instalasi Webots.

---

# 18. Instalasi webots_ros2 dari Source

Bagian ini bersifat opsional.

Untuk pengguna pemula, gunakan package rilis:

```bash
sudo apt install -y ros-humble-webots-ros2
```

Instalasi dari source digunakan jika:

- tim perlu memodifikasi `webots_ros2`;
- proyek membutuhkan versi tertentu;
- fitur yang dibutuhkan tidak tersedia pada package rilis;
- tim telah menentukan branch atau commit tertentu.

## 18.1 Buat Workspace

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
```

## 18.2 Clone Repository

```bash
git clone --recurse-submodules \
  https://github.com/cyberbotics/webots_ros2.git \
  src/webots_ros2
```

## 18.3 Instal Dependensi

```bash
rosdep install \
  --from-paths src \
  --ignore-src \
  --rosdistro humble \
  -r -y
```

## 18.4 Build Package

```bash
colcon build --symlink-install
```

## 18.5 Aktifkan Workspace

```bash
source install/setup.bash
```

## 18.6 Verifikasi

```bash
ros2 pkg list | grep webots
```

> [!IMPORTANT]
> Hindari memasang versi package rilis dan source yang berbeda tanpa memahami urutan overlay. Workspace lokal yang di-source dapat menimpa package dari `/opt/ros/humble`.

---

# 19. Optimasi untuk Laptop Terbatas

Webots dipilih untuk menyediakan jalur simulasi yang lebih mudah diakses oleh perangkat dengan sumber daya terbatas.

Performa tetap dipengaruhi oleh:

- spesifikasi komputer;
- kompleksitas world;
- jumlah robot;
- konfigurasi sensor;
- geometri model;
- kualitas mesh;
- konfigurasi grafis;
- aplikasi yang berjalan bersamaan.

Webots tidak selalu lebih ringan daripada simulator lain dalam seluruh kondisi.

## 19.1 Simpan Workspace di Filesystem Linux

Gunakan:

```text
~/ros2_ws
```

Hindari menggunakan:

```text
/mnt/c/Users/nama_pengguna/ros2_ws
```

## 19.2 Build Package yang Dibutuhkan

```bash
colcon build --packages-select nama_package
```

## 19.3 Batasi Parallel Worker

```bash
colcon build --parallel-workers 1
```

Kombinasi keduanya:

```bash
colcon build \
  --packages-select nama_package \
  --parallel-workers 1
```

## 19.4 Gunakan Symlink Install untuk Python

```bash
colcon build --symlink-install
```

## 19.5 Sederhanakan Simulasi

Gunakan strategi berikut:

- mulai dari satu robot;
- gunakan world sederhana;
- batasi jumlah objek;
- gunakan bentuk collision sederhana;
- hindari mesh CAD dengan polygon sangat tinggi;
- pisahkan geometri visual dan collision;
- kurangi resolusi kamera;
- kurangi frekuensi sensor jika tidak dibutuhkan;
- hindari efek visual yang tidak diperlukan;
- tutup RViz2 ketika hanya menggunakan Webots;
- tutup Webots ketika hanya mengembangkan node ROS2.

## 19.6 Gunakan ROS2 CLI untuk Debugging

Sebelum membuka RViz2, periksa sistem menggunakan:

```bash
ros2 node list
```

```bash
ros2 topic list
```

```bash
ros2 topic info /nama_topic
```

```bash
ros2 topic echo /nama_topic
```

## 19.7 Hentikan WSL Setelah Digunakan

Keluar dari Ubuntu:

```bash
exit
```

Buka PowerShell:

```powershell
wsl --shutdown
```

---

# 20. Tes Akhir Instalasi

Lakukan seluruh pemeriksaan berikut sebelum masuk ke Materi 3.

## 20.1 Ubuntu

```bash
lsb_release -cs
```

Output:

```text
jammy
```

## 20.2 ROS2

```bash
echo $ROS_DISTRO
```

Output:

```text
humble
```

## 20.3 ROS2 CLI

```bash
ros2 --help
```

Perintah harus menampilkan bantuan ROS2 CLI.

## 20.4 colcon

```bash
colcon --help
```

Perintah harus menampilkan bantuan `colcon`.

## 20.5 rosdep

```bash
rosdep --version
```

Perintah harus menampilkan versi `rosdep`.

## 20.6 Workspace

```bash
cd ~/ros2_ws
colcon build
```

Workspace harus berhasil dibangun.

## 20.7 RViz2

```bash
rviz2
```

Jendela RViz2 harus terbuka.

## 20.8 Webots

```bash
ros2 pkg list | grep webots
```

Package Webots ROS2 harus ditemukan.

## 20.9 VS Code

```bash
cd ~/ros2_ws
code .
```

VS Code harus membuka workspace dalam environment WSL.

## 20.10 Talker dan Listener

Terminal pertama:

```bash
ros2 run demo_nodes_cpp talker
```

Terminal kedua:

```bash
ros2 run demo_nodes_py listener
```

Listener harus menerima message dari talker.

---

# 21. Checklist Instalasi

Gunakan checklist berikut untuk memastikan instalasi telah selesai:

- [ ] WSL telah terpasang.
- [ ] WSL telah diperbarui.
- [ ] Ubuntu 22.04 telah terpasang.
- [ ] Ubuntu menggunakan WSL 2.
- [ ] Codename Ubuntu adalah `jammy`.
- [ ] Package Ubuntu telah diperbarui.
- [ ] Locale UTF-8 telah aktif.
- [ ] ROS2 Humble Desktop telah terpasang.
- [ ] `ROS_DISTRO` menunjukkan `humble`.
- [ ] Talker dan listener dapat berkomunikasi.
- [ ] `rosdep` telah diinisialisasi.
- [ ] `colcon` dapat digunakan.
- [ ] Workspace `~/ros2_ws` berhasil dibangun.
- [ ] VS Code dapat membuka workspace melalui WSL.
- [ ] Aplikasi GUI Linux dapat dibuka.
- [ ] RViz2 dapat dijalankan.
- [ ] Package `webots_ros2` telah terpasang.
- [ ] Contoh Webots dapat dijalankan.

Jika seluruh bagian telah dicentang, lingkungan pengembangan siap digunakan untuk Materi 3 dan Materi 4.

---

# 22. Troubleshooting Singkat

## 22.1 Perintah ros2 Tidak Ditemukan

```text
ros2: command not found
```

Jalankan:

```bash
source /opt/ros/humble/setup.bash
```

Verifikasi:

```bash
echo $ROS_DISTRO
```

## 22.2 ROS_DISTRO Kosong

```bash
source /opt/ros/humble/setup.bash
```

Kemudian:

```bash
echo $ROS_DISTRO
```

## 22.3 Workspace setup.bash Tidak Ditemukan

Jika muncul:

```text
No such file or directory:
~/ros2_ws/install/setup.bash
```

Build workspace terlebih dahulu:

```bash
cd ~/ros2_ws
source /opt/ros/humble/setup.bash
colcon build
source install/setup.bash
```

## 22.4 rosdep Sudah Diinisialisasi

Jika konfigurasi `rosdep` sudah tersedia, jangan menjalankan `sudo rosdep init` kembali.

Gunakan:

```bash
rosdep update
```

## 22.5 Package Tidak Ditemukan

Build workspace:

```bash
cd ~/ros2_ws
colcon build --symlink-install
```

Aktifkan overlay:

```bash
source install/setup.bash
```

Periksa package:

```bash
ros2 pkg list | grep nama_package
```

## 22.6 Dependensi Package Belum Terpasang

```bash
cd ~/ros2_ws
rosdep install \
  --from-paths src \
  --ignore-src \
  --rosdistro humble \
  -r -y
```

## 22.7 VS Code Tidak Ditemukan

Jika muncul:

```text
code: command not found
```

Pastikan:

- VS Code dipasang di Windows;
- VS Code ditambahkan ke PATH;
- ekstensi WSL telah dipasang;
- terminal Ubuntu telah dibuka ulang.

## 22.8 GUI Tidak Muncul

Dari PowerShell:

```powershell
wsl --update
wsl --shutdown
```

Buka kembali Ubuntu dan uji:

```bash
xeyes
```

## 22.9 RViz2 Tidak Terbuka

```bash
sudo apt update
sudo apt install -y ros-humble-rviz2
```

Kemudian:

```bash
source /opt/ros/humble/setup.bash
rviz2
```

## 22.10 Build Menghabiskan Banyak RAM

```bash
colcon build --parallel-workers 1
```

Atau:

```bash
colcon build \
  --packages-select nama_package \
  --parallel-workers 1
```

---

# 23. Referensi Resmi

Panduan ini disusun berdasarkan dokumentasi resmi berikut:

- https://learn.microsoft.com/en-us/windows/wsl/install
- https://learn.microsoft.com/en-us/windows/wsl/setup/environment
- https://docs.ros.org/en/humble/
- https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html
- https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html
- https://code.visualstudio.com/docs/remote/wsl
- https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Installation-Ubuntu.html
- https://github.com/cyberbotics/webots_ros2

---

# 24. Navigasi Modul

Sebelumnya:

- **Materi 2: Git dan Version Control**

Setelah instalasi selesai:

- **Materi 3: ROS2 Teori dan Turtlesim**
- **Materi 4: ROS2 Simulasi dengan Webots**

Kembali ke:

- [[Home]]