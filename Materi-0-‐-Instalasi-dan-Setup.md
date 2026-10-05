# Instalasi ROS2

## Instalasi Ubuntu 22.04

Sebelum meng-install ROS2, kita perlu meng-install terlebih dahulu agar kita bisa menjalankan ROS2. Terdapat 2 opsi yang dapat kamu pilih, Dual boot atau menggunakan VM (Virtual Machine). Dual boot dapat dipilih ketika kamu lebih mau mengorbankan penyimpanan, sedangkan VM dapat dipilih ketika kamu leibh mau mengorbankan RAM.

### Dual Boot

Dual boot artinya kamu membagi penyimpanan di laptopmu menjadi 2. Dalam kasus ini 1 bagian dipakai untuk OS asal kamu (kemungkinan besar windows) dan 1 bagian yang lain dipakai untuk ubuntu 22.04.

#### Persiapan Awal

1. **Backup Data**: Simpan file penting dari Windows ke drive eksternal atau cloud.
2. **Flashdisk & ISO Ubuntu**:
* Unduh [Ubuntu Desktop ISO](https://releases.ubuntu.com/jammy/) dari situs resmi Ubuntu.
* Unduh software [Rufus](https://rufus.ie/en/#download) untuk membuat bootable flashdisk.
* Tancapkan flashdisk (minimal 8 GB), buka Rufus, pilih ISO Ubuntu, lalu klik **Start** (gunakan skema partisipasi **GPT / UEFI**).
<!--  ![rufus](https://raw.githubusercontent.com/ITSRobocon/itsr_magang/refs/heads/main/Materi-0/rufus.png) -->
<img src="https://raw.githubusercontent.com/ITSRobocon/itsr_magang/refs/heads/main/Materi-0/rufus.png" alt="rufus" height="600"/>


---

#### Alokasi Ruang Disk di Windows

<img src="https://raw.githubusercontent.com/ITSRobocon/itsr_magang/refs/heads/main/Materi-0/partisi.png" alt="partisi" height="400"/>

1. Klik kanan tombol **Start** Windows $\rightarrow$ pilih **Disk Management**.
2. Klik kanan pada partisi yang punya ruang lega (biasanya Drive C: atau D:) $\rightarrow$ pilih **Shrink Volume**.
3. Masukkan jumlah ruang untuk Ubuntu (minimal 30.000 MB atau 30 GB, disarankan 50–100 GB) $\rightarrow$ klik **Shrink**.
4. Biarkan ruang hasil shrink tersebut menjadi **Unallocated Space**.

---

#### Mematikan Fast Startup & BitLocker

1. **Matikan Fast Startup**: Buka *Control Panel* $\rightarrow$ *Power Options* $\rightarrow$ *Choose what the power buttons do* $\rightarrow$ klik *Change settings that are currently unavailable* $\rightarrow$ hilangkan centang pada **Turn on fast startup** $\rightarrow$ Save changes.
2. **Matikan BitLocker** (jika aktif): Cari *Manage BitLocker* di Windows Search. Jika statusnya *On*, matikan (*Turn off BitLocker*) agar Ubuntu bisa membaca drive saat instalasi.

![opsi bitlocker](https://github.com/ITSRobocon/itsr_magang/blob/main/Materi-0/bitlocker.png?raw=true)

![matikan bitlocker](https://github.com/ITSRobocon/itsr_magang/blob/main/Materi-0/bitlocker-off.png?raw=true)

---

#### Boot ke Flashdisk & Instalasi Ubuntu

1. Restart laptop sambil menekan tombol BIOS/Boot Menu (biasanya **F12**, **F2**, **F10**, **F11**, atau **Del** tergantung merek laptop, dapat searching di google mengenai cara masuk ke BIOS nya yaaa ^_^ ).
2. Pilih flashdisk kamu dari daftar Boot Menu.
3. Di menu GRUB Ubuntu, pilih **Try or Install Ubuntu**.
4. Setelah masuk desktop trial, buka aplikasi **Install Ubuntu**.
5. Ikuti petunjuk di layar (pilih bahasa, tata letak keyboard, dan hubungkan ke Wi-Fi).
6. Pada menu opsi instalasi (*Installation type*):
* Pilih **Install Ubuntu alongside Windows Boot Manager** (Opsi paling aman & otomatis).
* *Alternatif:* Jika opsi di atas tidak muncul, pilih **Something else**, lalu cari *Unallocated Space* yang sudah dibuat tadi, buat partisi root (`/`) berformat `ext4`, dan lanjutkan instalasi.


7. Buat nama pengguna (*username*) serta *password*, lalu tunggu proses instalasi selesai.
8. Setelah selesai, cabut flashdisk dan klik **Restart Now**.

Setiap kali kamu menyalakan laptop, menu **GRUB** akan muncul untuk memilih masuk ke **Ubuntu** atau **Windows Boot Manager**.

Tentu. Aku tambahkan bagian **Virtual Machine (VM)** dengan gaya dan tingkat detail yang sama seperti bagian Dual Boot. Untuk gambar, aku buat placeholder dengan base URL yang bisa kamu ganti nanti.

 Berikut versi yang bisa langsung ditempel setelah bagian Dual Boot:

 Bagian Virtual Machine — Instalasi Ubuntu 22.04✓

### Virtual Machine (VM)

 Virtual Machine (VM) adalah cara menjalankan Ubuntu di dalam sistem operasi yang sedang kamu gunakan, tanpa perlu membagi partisi penyimpanan atau melakukan dual boot. Dalam kasus ini, Ubuntu 22.04 akan berjalan sebagai sistem operasi virtual di dalam Windows menggunakan software virtualisasi seperti **VirtualBox** atau **VMware Workstation**.

 Metode ini cocok untuk kamu yang tidak ingin mengubah partisi Windows atau ingin lebih mudah berpindah antara Windows dan Ubuntu. Namun, karena Ubuntu berjalan di dalam Windows, VM akan menggunakan sebagian **RAM, CPU, dan penyimpanan** laptop.

 > **Catatan:** Performa Ubuntu di VM umumnya lebih rendah dibandingkan instalasi Ubuntu secara langsung melalui dual boot. Untuk menjalankan ROS2 dan simulator seperti Gazebo, pastikan laptop memiliki spesifikasi yang cukup.

 #### Persiapan Awal

 Sebelum membuat Virtual Machine, siapkan beberapa hal berikut:

 1. **Ubuntu 22.04 ISO**
   - Unduh Ubuntu Desktop 22.04 dari situs resmi Ubuntu.
   - Gunakan file ISO yang sama seperti pada metode dual boot.
   - [[Ubuntu Desktop ISO](https://releases.ubuntu.com/jammy/)](<https://releases.ubuntu.com/jammy/>)
2. **Software Virtual Machine**
    Kamu dapat menggunakan salah satu software berikut:
   - **VirtualBox** — gratis dan cukup mudah digunakan untuk pemula.
   - **VMware Workstation** — alternatif lain dengan fitur virtualisasi yang cukup lengkap.
3. **Spesifikasi Laptop**
    Pastikan laptop memiliki resource yang cukup untuk menjalankan Windows dan Ubuntu secara bersamaan. Sebagai gambaran, kamu dapat mengalokasikan:
     Jangan mengalokasikan seluruh RAM atau CPU laptop ke Virtual Machine karena Windows tetap membutuhkan resource untuk berjalan.
   - **RAM:** minimal 4 GB untuk Ubuntu, disarankan 6–8 GB jika RAM laptop mencukupi.
   - **CPU:** minimal 2 core, disarankan 4 core.
   - **Storage:** minimal 30 GB, disarankan 50 GB atau lebih.

---

 #### Instalasi VirtualBox

 Pada tutorial ini, kita akan menggunakan **VirtualBox** sebagai contoh.

 1. Unduh dan install VirtualBox dari situs resminya.
2. Buka aplikasi VirtualBox setelah proses instalasi selesai.

<img src="https://raw.githubusercontent.com/ITSRobocon/itsr_magang/refs/heads/main/Materi-0/virtualbox.png" alt="VirtualBox" height="500"/> 

3. Klik tombol **New** untuk membuat Virtual Machine baru.
4. Masukkan nama Virtual Machine, misalnya `Ubuntu 22.04`.
5. Pada bagian **ISO Image**, pilih file ISO Ubuntu 22.04 yang sudah kamu download.
6. Pastikan tipe sistem operasi terdeteksi sebagai **Linux** dan versinya sebagai **Ubuntu (64-bit)**.

<img src="https://raw.githubusercontent.com/ITSRobocon/itsr_magang/refs/heads/main/Materi-0/create-vm.png" alt="Membuat Virtual Machine" height="500"/>
---

 #### Mengatur Resource Virtual Machine

 Setelah memilih ISO, kamu perlu menentukan resource yang akan digunakan oleh Ubuntu.

 1. Atur jumlah **RAM** yang akan diberikan kepada Virtual Machine.
   - Minimal: **4096 MB (4 GB)**
   - Disarankan: **6144–8192 MB (6–8 GB)** jika RAM laptop mencukupi.
2. Atur jumlah **CPU**.
   - Minimal: **2 CPU**
   - Disarankan: **4 CPU** jika tersedia.
3. Jangan memberikan seluruh resource laptop kepada Virtual Machine. Sisakan resource yang cukup agar Windows tetap dapat berjalan dengan lancar.

<img src="https://raw.githubusercontent.com/ITSRobocon/itsr_magang/refs/heads/main/Materi-0/resource-vm.png" alt="Pengaturan resource Virtual Machine" height="500"/>


---

 #### Mengatur Penyimpanan Virtual Machine

 Ubuntu membutuhkan ruang penyimpanan untuk sistem operasi, aplikasi, dan workspace ROS2.

 1. Buat virtual hard disk baru.
2. Gunakan ukuran minimal **30 GB**.
3. Disarankan menggunakan **50–100 GB** jika kamu nantinya akan menggunakan ROS2, package tambahan, simulator, atau menyimpan banyak workspace.
4. Gunakan tipe disk virtual default yang disediakan VirtualBox.
5. Jika tersedia pilihan **Dynamically allocated**, pilihan ini dapat digunakan agar ukuran file virtual disk bertambah sesuai kebutuhan.

<img src="https://raw.githubusercontent.com/ITSRobocon/itsr_magang/refs/heads/main/Materi-0/storage-vm.png" alt="Pengaturan storage Virtual Machine" height="500" />


---

 #### Memulai Instalasi Ubuntu

 Setelah konfigurasi Virtual Machine selesai:

 1. Pilih Virtual Machine `Ubuntu 22.04` yang baru dibuat.
2. Klik **Start**.
3. VirtualBox akan menjalankan Ubuntu menggunakan file ISO yang telah dipilih.
4. Pada menu Ubuntu, pilih **Try or Install Ubuntu**.
5. Setelah masuk ke desktop Ubuntu, buka aplikasi **Install Ubuntu**.

<img src="https://raw.githubusercontent.com/ITSRobocon/itsr_magang/refs/heads/main/Materi-0/ubuntu-install-vm.png" alt="Installer Ubuntu pada Virtual Machine" height="500"/>

 6. Ikuti petunjuk instalasi:
   - Pilih bahasa.
   - Pilih layout keyboard.
   - Hubungkan ke Wi-Fi jika diperlukan.
   - Pilih jenis instalasi yang diinginkan.
7. Karena Ubuntu berjalan di dalam virtual hard disk, kamu dapat menggunakan pilihan instalasi default dan melanjutkan proses instalasi.
8. Buat username dan password.
9. Tunggu hingga proses instalasi selesai.

---

 #### Restart Virtual Machine

 Setelah instalasi selesai:

 1. Ubuntu akan meminta untuk melakukan restart.
2. Restart Virtual Machine.
3. Jika Ubuntu meminta untuk melepas installation media, ikuti instruksi yang muncul.
4. Setelah restart, Ubuntu akan masuk ke sistem yang telah ter-install pada virtual hard disk.

<img src="https://raw.githubusercontent.com/ITSRobocon/itsr_magang/refs/heads/main/Materi-0/ubuntu-desktop-vm.png" alt="Ubuntu Desktop pada Virtual Machine" height="500"/> 
 Sekarang Ubuntu 22.04 sudah dapat dijalankan melalui VirtualBox tanpa perlu melakukan dual boot.

---

 #### Pengaturan Tambahan untuk ROS2

 Sebelum mulai menggunakan ROS2, terdapat beberapa pengaturan tambahan yang disarankan ketika menggunakan Ubuntu di dalam Virtual Machine.

 1. **Install Guest Additions**
    Guest Additions membantu meningkatkan integrasi antara Ubuntu dan sistem operasi host, seperti resolusi layar, mouse, clipboard, dan shared folder.
2. **Aktifkan Virtualization pada BIOS/UEFI**
    Jika VirtualBox tidak dapat menjalankan Virtual Machine atau muncul masalah terkait virtualization, pastikan fitur virtualisasi CPU seperti **Intel VT-x** atau **AMD-V/SVM** telah aktif pada BIOS/UEFI.
3. **Atur Video Memory**
    Jika menggunakan aplikasi dengan tampilan grafis, seperti **RViz** atau simulator, alokasikan video memory yang cukup pada pengaturan Display Virtual Machine.
4. **Gunakan Shared Clipboard**
    Fitur shared clipboard dapat memudahkan proses copy-paste antara Windows dan Ubuntu.
5. **Perhatikan Performa**
    Jika ROS2 terasa lambat, terutama ketika menjalankan **RViz** atau simulator, kurangi beban aplikasi Windows atau tingkatkan resource Virtual Machine jika spesifikasi laptop memungkinkan.

 > **Catatan:** Untuk pembelajaran ROS2 dasar, VM sudah cukup. Namun, jika nantinya kamu akan menggunakan simulator atau aplikasi yang membutuhkan performa grafis tinggi, **dual boot biasanya memberikan performa yang lebih baik** dibandingkan VM.

