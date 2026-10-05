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

### Alokasi Ruang Disk di Windows

<img src="https://raw.githubusercontent.com/ITSRobocon/itsr_magang/refs/heads/main/Materi-0/partisi.png" alt="partisi" height="400"/>

1. Klik kanan tombol **Start** Windows $\rightarrow$ pilih **Disk Management**.
2. Klik kanan pada partisi yang punya ruang lega (biasanya Drive C: atau D:) $\rightarrow$ pilih **Shrink Volume**.
3. Masukkan jumlah ruang untuk Ubuntu (minimal 30.000 MB atau 30 GB, disarankan 50–100 GB) $\rightarrow$ klik **Shrink**.
4. Biarkan ruang hasil shrink tersebut menjadi **Unallocated Space**.

---

### Mematikan Fast Startup & BitLocker

1. **Matikan Fast Startup**: Buka *Control Panel* $\rightarrow$ *Power Options* $\rightarrow$ *Choose what the power buttons do* $\rightarrow$ klik *Change settings that are currently unavailable* $\rightarrow$ hilangkan centang pada **Turn on fast startup** $\rightarrow$ Save changes.
2. **Matikan BitLocker** (jika aktif): Cari *Manage BitLocker* di Windows Search. Jika statusnya *On*, matikan (*Turn off BitLocker*) agar Ubuntu bisa membaca drive saat instalasi.

![opsi bitlocker](https://github.com/ITSRobocon/itsr_magang/blob/main/Materi-0/bitlocker.png?raw=true)

![matikan bitlocker](https://github.com/ITSRobocon/itsr_magang/blob/main/Materi-0/bitlocker-off.png?raw=true)

---

### Boot ke Flashdisk & Instalasi Ubuntu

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