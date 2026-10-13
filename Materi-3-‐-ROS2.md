# Apa itu ROS

Sebuah robot biasanya terdiri dari banyak bagian yang bekerja secara bersamaan. Kamera membaca lingkungan, sensor mengukur kondisi robot, algoritma menentukan tindakan, dan aktuator menggerakkan roda atau lengan robot. Jika seluruh fungsi tersebut ditulis dalam satu program besar, sistem akan sulit dikembangkan, diuji, dan dipelihara.

Karena itu, pengembangan robot modern umumnya membagi sistem menjadi beberapa program kecil yang memiliki tugas berbeda. Program-program tersebut perlu saling berkomunikasi secara terstruktur. Di sinilah ROS 2 digunakan.

# Apa itu ROS 2

ROS 2 atau Robot Operating System 2 adalah kumpulan library, tools, dan mekanisme komunikasi yang digunakan untuk membangun aplikasi robot. Meskipun memiliki kata Operating System, ROS 2 bukan sistem operasi seperti Windows atau Ubuntu. ROS 2 berjalan di atas sistem operasi dan menyediakan fondasi agar berbagai komponen robot dapat dikembangkan serta dihubungkan.

Dokumentasi resmi mendeskripsikan ROS sebagai sekumpulan software library dan tools untuk membangun aplikasi robot, mulai dari driver, algoritma, hingga developer tools. ROS 2 dikembangkan untuk mempertahankan kelebihan ROS 1 sekaligus menyesuaikannya dengan kebutuhan sistem robotika yang berkembang.

ROS 2 juga memungkinkan program C++, Python, maupun bahasa lain berjalan bersamaan dan tetap dapat berkomunikasi satu sama lain secara *real time*. Sesuai slogan ROS, *"Don't reinvent the wheel. Create something new and do it faster"*, ROS menyediakan banyak plugin siap pakai mulai dari level rendah seperti driver dan protocol, sampai level tinggi seperti navigation, simulation, dan control algorithm, sehingga pengembang bisa fokus pada aplikasi ke robot, bukan menulis ulang komponen dasar.

# Memahami ROS 2

Bayangkan sebuah robot bergerak memiliki beberapa komponen berikut:

- node kamera membaca gambar;
- node deteksi objek mengolah gambar;
- node navigasi menentukan arah;
- node motor mengendalikan roda;
- node visualisasi menampilkan kondisi robot.

Setiap komponen dapat dikembangkan secara terpisah, tetapi tetap dapat bertukar data melalui ROS 2. Dengan pendekatan ini, pengembang dapat mengganti satu bagian tanpa harus menulis ulang seluruh sistem.

# Konsep Utama ROS 2

ROS 2 memiliki beberapa konsep dasar:

1. **Node** — Program kecil yang menjalankan fungsi tertentu.
2. **Topic** — Jalur komunikasi untuk mengirimkan data secara berkelanjutan.
3. **Message** — Struktur data yang dikirim melalui topic.
4. **Service** — Mekanisme komunikasi berbentuk permintaan dan jawaban.
5. **Action** — Mekanisme untuk menjalankan pekerjaan yang membutuhkan waktu dan memberikan umpan balik selama proses berjalan.
6. **Parameter** — Nilai konfigurasi yang dimiliki oleh suatu node.
7. **Package** — Unit utama untuk menyimpan kode, konfigurasi, launch file, dan dependensi.
8. **Workspace** — Direktori tempat satu atau beberapa package ROS 2 dikembangkan dan dibangun.

## Node

<img src="https://github.com/ITSRobocon/itsr_magang/blob/main/Materi-3/Node.gif?raw=true" width="500">

Node adalah program yang berjalan di ROS 2. Sebuah node bisa menerima pesan dari luar, mengirim pesan keluar, atau berjalan sendiri tanpa hubungan keluar sama sekali. Setiap fungsi robot — kamera, navigasi, kontrol motor — idealnya dipisah menjadi node-nya masing-masing agar mudah dikembangkan dan diuji secara independen.

## Format Pesan

Format pesan di ROS 2 terdiri dari **Msg** (untuk komunikasi Publish/Subscribe) dan **Srv** (untuk Service). Kedua jenis pesan inilah yang dikomunikasikan di ROS. Msg dan Srv bisa dianalogikan seperti struct dalam bahasa C yang dapat berisi banyak tipe data dalam satu pesan. Satu topic hanya bisa menerima satu jenis Msg, bisa berupa `int`, `float`, `int array`, `float array`, `string`, atau gabungan beberapa tipe data.

Contoh definisi pesan sederhana:

```
# Point.msg
float64 x
float64 y
float64 z
```

Contoh definisi service:

```
# Trigger.srv
---
bool success
string message
```

## Publish and Subscribe

<img src="https://github.com/ITSRobocon/itsr_magang/blob/main/Materi-3/PubSub.gif?raw=true" width="500">

Publish and Subscribe adalah salah satu protokol komunikasi utama di ROS 2. Publisher hanya dapat mengirim pesan dan subscriber hanya dapat menerima pesan. Pada protokol ini, **topic** memegang peran penting: ketika sebuah node mengirim pesan, pesan tersebut tidak langsung dikirim ke node lain, melainkan dikirim ke topic terlebih dahulu. Node lain yang ingin menerima pesan harus melakukan subscribe ke topic tersebut.

Protokol Publish and Subscribe bersifat *many to many*, artinya banyak node dapat mengirim maupun menerima pesan pada satu topic yang sama secara bersamaan.

## Services

<img src="https://github.com/ITSRobocon/itsr_magang/blob/main/Materi-3/Service.png?raw=true" width="500">

Services juga merupakan protokol komunikasi di ROS 2, tetapi berbasis model *call-response*, mirip protokol HTTP. Jika pada protokol PubSub subscriber mendapat update data secara *stream* terus-menerus, pada Services node client hanya akan menerima data ketika node tersebut melakukan *request* ke service server.

# Mengapa Menggunakan ROS 2?

ROS 2 membantu pengembang untuk:

- membagi sistem robot menjadi komponen modular;
- menghubungkan sensor, algoritma, dan aktuator;
- menggunakan kembali package yang sudah tersedia;
- mengembangkan node menggunakan Python atau C++;
- melakukan visualisasi dan debugging;
- menghubungkan program dengan simulator maupun robot fisik;
- mengembangkan sistem robot secara kolaboratif.

## Kelebihan

1. Mendukung multithreading — antara satu program dan program lain dapat berjalan sendiri secara bersamaan.
2. Program dengan bahasa berbeda, misalnya Python dan C++, bisa berjalan bersamaan dan saling berkomunikasi tanpa perlu menulis ulang salah satu program untuk menyamakan bahasa.
3. Komunikasi antar program sudah ditangani oleh ROS 2, sehingga tiap program bisa lebih fokus pada logika pengiriman dan penerimaan data.

## Kekurangan

1. Learning curve yang cukup curam bagi pemula.
2. Selain untuk C++, dokumentasi dan forum komunitasnya relatif tidak sebanyak bahasa lain.

# Tools yang Digunakan dalam Panduan Ini

Panduan ini menggunakan beberapa perangkat lunak utama:

| Perangkat Lunak | Peran / Fungsi |
| :--- | :--- |
| **Ubuntu di WSL 2** | Lingkungan Linux |
| **ROS 2 Humble** | Framework utama robotika |
| **VS Code** | Editor dan development environment |
| **Webots** | Simulator robot 3D |
| **RViz 2** | Alat visualisasi data sensor dan model robot |
| **Git & GitHub** | Version control serta dokumentasi proyek |

# Menggunakan ROS2 CLI dengan Demo Publisher dan Subscriber
Kita bisa mulai belajar bagaimana cara berinteraksi dengan sistem ROS2 melalui terminal. ROS2 menyediakan command-line tools yang sangat berguna untuk melihat node, topic, message, dan komunikasi antar proses. Salah satu cara paling sederhana untuk mempelajarinya adalah dengan menggunakan node demo bawaan ROS2, yaitu publisher dan subscriber.

### Persiapan awal
## 1. Konfigurasi Lingkungan ROS 2

ROS 2 terpasang sebagai kumpulan paket di sistem, jadi setiap terminal baru harus diberi tahu lokasinya dengan perintah *source*. Tanpa langkah ini, perintah `ros2` tidak dikenali.

```bash
source /opt/ros/humble/setup.bash
```
## 2. Turtlesim dan rqt

**Turtlesim** adalah simulator 2D ringan berisi seekor kura-kura yang bisa digerakkan. Ia dibuat khusus untuk belajar konsep ROS 2 tanpa perlu robot sungguhan. **rqt** adalah antarmuka grafis modular untuk memeriksa sistem ROS 2 (melihat service, parameter, graf node, dan lainnya).

Instal keduanya (ganti `humble` bila memakai distro lain):

```bash
sudo apt update
sudo apt install ros-humble-turtlesim
sudo apt install '~nros-humble-rqt*'
```

Pastikan paket turtlesim terpasang dengan `ros2 pkg executables turtlesim`. Daftar yang muncul memuat `draw_square`, `mimic`, `turtle_teleop_key`, dan `turtlesim_node`.

Jalankan simulatornya di terminal pertama:

```bash
ros2 run turtlesim turtlesim_node
```

Sebuah jendela biru dengan kura-kura acak akan muncul. Di terminal kedua (ingat untuk *source* lagi), jalankan kendali keyboard:

```bash
ros2 run turtlesim turtle_teleop_key
```

Gerakkan kura-kura dengan tombol panah, dan fokus harus berada di terminal kedua agar tombol terbaca. Dua program ini adalah dua node terpisah yang berkomunikasi lewat ROS 2, dan itulah yang akan kita bedah di bagian berikutnya.

Untuk membuka rqt, jalankan `rqt`. Pada pemakaian pertama, pilih menu *Plugins > Services > Service Caller* (bila daftar kosong, tekan tombol refresh). Plugin ini nanti dipakai untuk memanggil service seperti `/spawn` secara grafis.

## 3. Nodes

**Konsep.** Node adalah proses kecil dengan satu tugas spesifik, misalnya membaca sensor, mengontrol motor, atau menampilkan peta. Sistem robot dibangun dari banyak node yang bekerja sama. Setiap node bisa mengirim dan menerima data dari node lain lewat *topics*, *services*, *actions*, atau *parameters*. Keuntungan memecah sistem menjadi node: bagian yang rusak mudah dilacak, kode bisa dipakai ulang, dan node bisa ditulis dalam bahasa berbeda (C++ atau Python).

**Menjalankan node.** Bentuk umumnya `ros2 run <nama_paket> <nama_executable>`:

```bash
ros2 run turtlesim turtlesim_node
```

**Melihat node yang aktif.**

```bash
ros2 node list
```

Keluarannya, saat kedua node turtlesim berjalan, adalah `/teleop_turtle` dan `/turtlesim`.

**Remapping.** Remapping mengganti properti default sebuah node (nama node, nama topic, nama service) saat dijalankan, tanpa mengubah kodenya. Contoh mengganti nama node:

```bash
ros2 run turtlesim turtlesim_node --ros-args --remap __node:=my_turtle
```

Setelah itu `ros2 node list` menampilkan `/my_turtle`. Remapping juga dipakai untuk menghubungkan node yang memakai nama topic berbeda, misalnya agar `turtle_teleop_key` mengendalikan kura-kura kedua.

**Memeriksa node.** `ros2 node info` menampilkan semua yang dipublikasikan, dilanggani, dan disediakan sebuah node:

```bash
ros2 node info /my_turtle
```

Keluarannya dibagi menjadi beberapa kelompok:

- **Subscribers:** topic yang dilanggani node (data yang ia terima).
- **Publishers:** topic yang dipublikasikan node (data yang ia kirim).
- **Service Servers / Service Clients:** service yang disediakan atau dipanggil.
- **Action Servers / Action Clients:** action yang disediakan atau dipanggil.

Perintah ini adalah cara tercepat memahami apa yang bisa dilakukan sebuah node tanpa membaca kodenya.

## 4. Topics

**Konsep.** Topic adalah jalur data bernama dengan pola *publisher-subscriber*. Satu node mem-*publish* pesan ke sebuah topic, dan node lain yang me-*subscribe* ke topic yang sama menerimanya. Komunikasinya searah, tidak perlu saling kenal, dan tidak ada balasan. Satu topic boleh punya banyak publisher dan banyak subscriber sekaligus. Cocok untuk data yang mengalir terus-menerus seperti pembacaan sensor, posisi robot, atau perintah kecepatan.

Di turtlesim, node `turtle_teleop_key` mempublikasikan perintah gerak ke topic `/turtle1/cmd_vel`, dan node `turtlesim` melangganinya sehingga kura-kura bergerak.

**Melihat daftar topic.**

```bash
ros2 topic list
ros2 topic list -t
```

Opsi `-t` menambahkan tipe pesan di samping nama topic, misalnya `/turtle1/cmd_vel [geometry_msgs/msg/Twist]`.

**Mengintip isi topic.** `echo` menampilkan data yang sedang lewat:

```bash
ros2 topic echo /turtle1/cmd_vel
```

Saat tombol panah ditekan di terminal teleop, data kecepatan muncul di sini.

**Info topic.** Menampilkan tipe pesan serta jumlah publisher dan subscriber:

```bash
ros2 topic info /turtle1/cmd_vel
```

**Tipe pesan.** Setiap topic hanya membawa satu tipe pesan, dan publisher serta subscriber harus memakai tipe yang sama. Nama tipe berformat `paket/msg/NamaPesan`. Lihat struktur isinya dengan:

```bash
ros2 interface show geometry_msgs/msg/Twist
```

Pesan `Twist` berisi dua vektor 3D: `linear` (x, y, z) untuk kecepatan translasi dan `angular` (x, y, z) untuk kecepatan rotasi. Kura-kura 2D hanya memakai `linear.x` (maju-mundur) dan `angular.z` (berputar).

**Mempublikasikan data dari terminal.** Bentuknya `ros2 topic pub <topic> <tipe> '<data YAML>'`:

```bash
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.8}}"
```

`--once` mengirim satu pesan lalu berhenti. Ganti dengan `--rate 1` untuk mengirim terus sebanyak 1 kali per detik, sehingga kura-kura berputar membentuk lingkaran. Data harus ditulis dalam sintaks YAML, dengan spasi setelah tanda titik dua.

**Mengukur frekuensi.** Untuk melihat seberapa sering sebuah topic dipublikasikan:

```bash
ros2 topic hz /turtle1/pose
```

Turtlesim mempublikasikan posisinya ke `/turtle1/pose` kira-kira 60 kali per detik, dan angka ini muncul sebagai *average rate*.

## Hands-on 1: Topic — Menggerakkan dan Menggambar dengan Topic

**Tujuan.** Membuktikan bahwa topic adalah aliran data satu arah yang mengalir terus-menerus, lalu memakainya sebagai pengendali kura-kura tanpa `turtle_teleop_key`.

**Durasi.** 20–30 menit.
**Prasyarat.** Paket `ros-humble-turtlesim` sudah terpasang dan kita sudah bisa menjalankan `ros2 run turtlesim turtlesim_node`.
**Peralatan.** Tiga terminal. Terminal 1 menjalankan turtlesim, terminal 2 menjadi pengendali manual, terminal 3 dipakai khusus untuk mengamati.

> **Cara memakai hands-on ini.** Semua perintah ditulis lengkap agar bisa disalin langsung dari halaman ini lalu ditempel apa adanya di terminal dengan `Ctrl+Shift+V`, tanpa perlu mengubah apa pun. Tidak ada skrip atau berkas tambahan yang perlu disiapkan.

### A. Menyiapkan kanvas bersih

Terminal 1 menjalankan `ros2 run turtlesim turtlesim_node`. Terminal 2 dan 3 melakukan `source /opt/ros/humble/setup.bash`, lalu bersihkan kanvas dari jejak garis:

```bash
ros2 service call /clear std_srvs/srv/Empty
```

Sepanjang hands-on ini, setiap gerakan ditulis sebagai dua baris perintah: baris pertama menjalankan gerak selama durasi tertentu, baris kedua mengirim kecepatan nol sebagai penutup. Contoh lengkapnya:

```bash
# maju lurus 3 meter: kecepatan 2.0 m/s selama 1,5 detik
ros2 topic pub -r 20 --print 0 --times 30 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 0.0}}"
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
```

**Tugas 1 — Bedah kedua baris itu.**

1. `-r 20` mengirim 20 pesan per detik. Kalau hanya mengirim sekali, kura-kura bergerak tersendat karena subscriber hanya memakai perintah terakhir yang tiba.
2. `--times 30` menghentikan publisher setelah 30 pesan. Karena 30 pesan pada 20 Hz berarti 1,5 detik, kita tidak perlu menekan `Ctrl+C` untuk menghentikannya.
3. `--print 0` mematikan pencetakan tiap pesan supaya terminal tidak dibanjiri baris yang sama. Tanpa opsi ini, 30 baris identik akan memenuhi layar.
4. Baris kedua adalah perintah kecepatan nol. Tanpa itu, kura-kura akan meluncur sekitar satu detik setelah publisher berhenti.

**Eksperimen 1 — Bukti bahwa perintah nol itu perlu.** Salin baris pertama saja, tanpa baris kedua:

```bash
ros2 topic pub -r 20 --print 0 --times 30 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 0.0}}"
```

Kura-kura bergerak 1,5 detik, lalu **meluncur terus sampai sekitar satu detik kemudian**. Subscriber bukan idempoten: ia menyimpan perintah terakhir dan menerapkannya terus sampai pesan baru datang. Kura-kura baru diam setelah turtlesim mendeteksi tidak ada perintah baru selama satu detik. Pada robot sungguhan, inilah alasan node pengendali wajib mengirim kecepatan nol sebelum berhenti, bukan hanya berhenti mengirim.

![Alur publish dari terminal ke turtlesim melalui topic /turtle1/cmd_vel](images/15-topic-alur-publish.svg)

### B. Mengamati aliran data

Di terminal 3, jalankan perintah berikut dan biarkan berjalan:

```bash
ros2 topic echo /turtle1/pose
```

Pesan `turtlesim/msg/Pose` memuat lima field: `x`, `y`, `theta`, `linear_velocity`, dan `angular_velocity`. Perhatikan `theta` berubah saat kura-kura berputar dan `linear_velocity` bernilai nol saat kura-kura diam.

Untuk melihat satu field saja, tambahkan `--field`:

```bash
ros2 topic echo /turtle1/pose --field theta
```

Cek siapa saja yang bicara dan mendengarkan di topic perintah:

```bash
ros2 topic info -v /turtle1/cmd_vel
```

Untuk saat ini yang tampil adalah satu publisher, yaitu kita sendiri, dan satu subscriber, yaitu `/turtlesim`. Bacalah juga bagian *QoS profile*: turtlesim subscribe dengan kebijakan `KeepLast` kedalaman 7 dan *reliable*, jadi perintah tidak boleh hilang.

### C. Tugas 2 — Gerak dasar dari terminal

Urutkan perintah berikut dan amati hasilnya satu per satu.

Maju 3 meter, lalu berputar 90 derajat ke kiri, lalu maju mundur 3 meter:

```bash
ros2 topic pub -r 20 --print 0 --times 30 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 0.0}}"
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
ros2 topic pub -r 20 --print 0 --times 21 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 1.5}}"
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
ros2 topic pub -r 20 --print 0 --times 30 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: -2.0}, angular: {z: 0.0}}"
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
```

Perhatikan dua hal pada perintah di atas. Nilai `linear: {x: -2.0}` membuat kura-kura bergerak **mundur** tanpa mengubah arahnya. Nilai `angular: {z: 1.5}` membuat kura-kura berputar **di tempat** sebesar 1,5708 / 1,5 radian, yaitu 90 derajat. Tanda minus pada `angular` membuat arah putaran berlawanan.

**Tabel bantu putaran.** Jumlah pesan untuk berputar dihitung dari rumus berikut, dengan kecepatan sudut 1,5 rad/s dan laju 20 pesan per detik:

```
jumlah pesan = (derajat x pi/180 / 1,5) x 20
```

| Putaran | Radian | Durasi | Jumlah pesan |
| --- | --- | --- | --- |
| 45 derajat | 0,7854 | 0,52 detik | `--times 11` |
| 90 derajat | 1,5708 | 1,05 detik | `--times 21` |
| 120 derajat | 2,0944 | 1,40 detik | `--times 28` |
| 180 derajat | 3,1416 | 2,09 detik | `--times 42` |

Turunkan nilai untuk sudut lain sendiri. Seluruh perintah pada hands-on ini memakai nilai `linear.x` dan `angular.z` yang tidak pernah melebihi 3,0, sehingga kura-kura tidak pernah menabrak batas kanvas yang berukuran sekitar 11 x 11 meter.

### D. Tugas 3 — Menggambar bentuk dasar dengan topic

Semua pola berikut bertumpu pada dua hal: `linear.x` dan `angular.z` yang aktif bersamaan menghasilkan **busur**, sedangkan keduanya dipakai bergantian menghasilkan **garis lurus**.

Lingkaran penuh dengan jari-jari 1 meter. Kecepatan 1,5 m/s dan kecepatan sudut 1,5 rad/s menghasilkan jari-jari 1,0, dan satu putaran penuh butuh 2π/1,5 ≈ 4,19 detik, yaitu 84 pesan:

```bash
ros2 topic pub -r 20 --print 0 --times 84 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 1.5}, angular: {z: 1.5}}"
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
```

Setengah lingkaran, yaitu 42 pesan atau sekitar 2,09 detik:

```bash
ros2 topic pub -r 20 --print 0 --times 42 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 1.5}, angular: {z: 1.5}}"
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
```

Persegi dengan sisi 2 meter. Empat rusuk lurus dan empat putaran 90 derajat, seluruhnya diletakkan dalam satu blok:

```bash
ros2 topic pub -r 20 --print 0 --times 20 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 0.0}}"
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
ros2 topic pub -r 20 --print 0 --times 21 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 1.5}}"
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
ros2 topic pub -r 20 --print 0 --times 20 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 0.0}}"
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
ros2 topic pub -r 20 --print 0 --times 21 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 1.5}}"
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
ros2 topic pub -r 20 --print 0 --times 20 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 0.0}}"
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
ros2 topic pub -r 20 --print 0 --times 21 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 1.5}}"
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
```

Zigzag dari enam busur 45 derajat yang berlawanan arah. Ingat arah putaran dibalik hanya dengan tanda minus pada `angular.z`:

```bash
ros2 topic pub -r 20 --print 0 --times 11 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 1.5}, angular: {z: 1.5}}"
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
ros2 topic pub -r 20 --print 0 --times 11 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 1.5}, angular: {z: -1.5}}"
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
```

Ulangi pasangan terakhir itu sebanyak lima kali untuk menghasilkan enam busur.

Catatan penting: **berputar lewat topic bersifat open loop.** Kita menghitung sendiri berapa lama harus berputar, sehingga hasilnya pasti meleset sedikit. Kura-kura tidak memberi tahu sudut yang sebenarnya tercapai. Simpan pengamatan ini, karena kita akan membandingkannya dengan hands-on action yang bersifat closed loop.

![Contoh hasil pola sederhana dari tugas topic: lingkaran, setengah lingkaran, persegi, dan zigzag](images/16-topic-hasil-pola.svg)

### E. Tugas 4 — Dua publisher, satu topic

Buka terminal keempat, lalu kirim perintah berputar ke topic yang sama secara terus-menerus:

```bash
ros2 topic pub -r 10 --print 0 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 2.0}}"
```

Sementara perintah itu berjalan, jalankan perintah maju dari terminal 2:

```bash
ros2 topic pub -r 20 --print 0 --times 30 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 0.0}}"
```

Kura-kura bergerak tidak karuan. Setiap kali pesan publisher mana pun tiba, subscriber memakai pesan itu dan membuang yang sebelumnya. Tidak ada antrean, tidak ada penantian, tidak ada penolakan. Perintah `ros2 topic info -v /turtle1/cmd_vel` sekarang menampilkan dua publisher untuk satu subscriber.

![Dua publisher menulis ke topic yang sama dan kura-kura selalu mengikuti pesan terakhir yang tiba](images/17-topic-dual-publisher.svg)

Catatan penting: pada robot nyata, dua node yang sama-sama mempublikasikan ke `/cmd_vel` membuat **perilaku motor tidak dapat diprediksi**. Karena itu ROS menyediakan remapping dan nama topic yang spesifik per robot untuk mencegah tabrakan nama seperti ini.

Tutup terminal keempat dengan `Ctrl+C`, lalu pastikan kura-kura benar-benar berhenti:

```bash
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
```

### F. Tantangan

**Tantangan 1 — Tulis "ROS2" di kanvas.** Gunakan perintah `ros2 topic pub` yang sama seperti di atas, tidak perlu membuat berkas apa pun. Aturan: maksimal 15 perintah gerak, huruf boleh saling tumpang tindih, dan kura-kura harus kembali ke titik awal setelah selesai.

Bantuan: `R` bisa dibuat dari satu garis lurus, satu putaran 90 derajat, lalu turun lagi. `O` hanya satu lingkaran. `S` dapat dibentuk dari dua busur berlawanan arah. `2` dapat dibentuk dari satu busur, satu garis diagonal, lalu satu garis mendatar.

**Tantangan 2 — Mengukur dan melaporkan.** Kumpulkan data berikut dan tulis jawabannya di laporan:

```bash
ros2 topic hz /turtle1/pose
ros2 topic bw /turtle1/pose
ros2 topic info -v /turtle1/cmd_vel
ros2 topic list -t
```

1. Berapa Hz pose kura-kura dan berapa besar datanya per detik?
2. Berapa banyak publisher dan subscriber pada `/turtle1/cmd_vel` setelah semua perintah selesai dijalankan?
3. Kalau kura-kura bergerak dalam lingkaran dengan jari-jari 1,0 meter dan kecepatan sudut 1,0 rad/s, berapa kecepatan linear yang dipakai?

### G. Cek pemahaman

1. Mengapa kura-kura tidak berhenti seketika ketika publisher dihentikan dengan `Ctrl+C`?
2. Kalau dua publisher mengirim pesan berbeda ke topic yang sama dalam waktu yang sangat dekat, mana yang dipakai subscriber?
3. Topik `/turtle1/pose` dibaca oleh plot di rqt. Apakah itu membuat `/turtlesim` menjadi publisher kedua atau subscriber kedua pada topik pose? Jelaskan.
4. Untuk data posisi robot, apakah lebih tepat memakai topic atau service? Kenapa?

> **Jawaban.**
> 1. Subscriber menyimpan perintah terakhir dan menerapkannya terus sampai pesan baru datang. Turtlesim mengembalikan kecepatan ke nol secara otomatis setelah satu detik tanpa perintah baru, karena itu kura-kura meluncur sesaat sebelum benar-benar diam. Pada robot sungguhan, node harus mengirim kecepatan nol secara eksplisit.
> 2. Yang dipakai adalah pesan yang **terakhir tiba**, sebab tidak ada antrean dan tidak ada prioritas. Inilah alasan `/cmd_vel` tidak boleh punya lebih dari satu publisher.
> 3. Pembaca tambahan membuat topic itu punya **subscriber tambahan**, bukan publisher tambahan. `Publisher count` tetap satu, karena tugas publisher adalah mengirim, bukan membaca.
> 4. Topic, karena posisi berubah terus-menerus dan pendengarnya butuh data terbaru yang mengalir setiap saat. Service hanya mengembalikan satu nilai setiap kali dipanggil, tidak sesuai untuk data yang berubah setiap milidetik.

## 5. Services

**Konsep.** Service memakai pola *request-response* (permintaan lalu jawaban), seperti memanggil fungsi di node lain. Node **client** mengirim satu request, node **server** memprosesnya dan mengirim satu response. Berbeda dengan topic yang mengalir terus, service hanya berjalan saat dipanggil, jadi cocok untuk tugas singkat dan sesekali: mereset simulasi, mengubah mode, atau menanyakan satu nilai. Satu service hanya punya satu server, tetapi boleh dipanggil banyak client.

**Daftar service.**

```bash
ros2 service list
ros2 service list -t
```

Pada turtlesim terdapat service seperti `/clear`, `/reset`, `/spawn`, `/kill`, `/turtle1/set_pen`, dan `/turtle1/teleport_absolute`. Setiap node juga memiliki enam service parameter (misalnya `/turtlesim/get_parameters`) yang akan dibahas di bagian Parameters.

**Tipe service.** Perintah `ros2 service type /clear` menampilkan tipenya, yaitu `std_srvs/srv/Empty`. Tipe `Empty` berarti request dan response tidak membawa data sama sekali. Untuk mencari semua service dengan tipe tertentu, pakai `ros2 service find std_srvs/srv/Empty`.

**Struktur tipe service.** Tipe service (`.srv`) terdiri dari dua bagian yang dipisahkan garis `---`: bagian atas adalah struktur request, bagian bawah adalah struktur response.

```bash
ros2 interface show turtlesim/srv/Spawn
```

Keluarannya kira-kira:

```
float32 x
float32 y
float32 theta
string name # Optional.
---
string name
```

Artinya, untuk memanggil `/spawn` kita mengirim posisi `x`, `y`, sudut `theta`, dan `name` opsional. Response-nya berisi `name` kura-kura yang dibuat.

**Memanggil service.** Bentuknya `ros2 service call <nama_service> <tipe> '<argumen YAML>'`:

```bash
ros2 service call /clear std_srvs/srv/Empty
ros2 service call /spawn turtlesim/srv/Spawn "{x: 2, y: 2, theta: 0.2, name: ''}"
```

Perintah pertama menghapus jejak garis kura-kura. Perintah kedua memunculkan kura-kura baru, dan terminal menampilkan response berisi nama yang dihasilkan (`turtle2` bila `name` dikosongkan). Hal yang sama bisa dilakukan lewat plugin Service Caller di rqt.

## Hands-on 2: Service — Melipat dan Mewarnai Kanvas Turtlesim

**Tujuan.** Memahami pola *request-response* secara praktis: membuat, memindahkan, mewarnai, dan menghapus kura-kura dengan satu panggilan yang pasti selesai dan mengembalikan jawaban.

**Durasi.** 20–30 menit.
**Prasyarat.** `turtlesim_node` sudah berjalan dan kita sudah bisa menjalankan `ros2 service call`.
**Peralatan.** Dua terminal, ditambah satu terminal untuk `rqt` bila ingin memanggil service lewat antarmuka grafis.

> **Cara memakai hands-on ini.** Semua perintah ditulis lengkap agar bisa disalin langsung dari halaman ini lalu ditempel apa adanya di terminal dengan `Ctrl+Shift+V`. Tidak ada skrip atau berkas tambahan yang perlu disiapkan.

### A. Inventaris service turtlesim

Jalankan turtlesim baru agar arena benar-benar bersih, lalu di terminal kedua:

```bash
ros2 service list -t
```

Keluarannya jauh lebih banyak daripada topic turtlesim, karena setiap node memiliki enam service parameter. Pisahkan keduanya:

```bash
ros2 service list -t | grep turtlesim/srv
ros2 service list -t | grep parameter
```

Service khusus turtlesim dapat dikelompokkan seperti ini:

| Service | Tipe | Isi request | Isi response | Fungsi |
| --- | --- | --- | --- | --- |
| `/clear` | `std_srvs/srv/Empty` | — | — | Hapus jejak garis |
| `/reset` | `std_srvs/srv/Empty` | — | — | Hapus jejak garis, kembalikan semua kura-kura ke tengah kanvas |
| `/spawn` | `turtlesim/srv/Spawn` | `x`, `y`, `theta`, `name` | `name` | Tambah kura-kura baru |
| `/kill` | `turtlesim/srv/Kill` | `name` | — | Hapus kura-kura |
| `/turtleN/set_pen` | `turtlesim/srv/SetPen` | `r`, `g`, `b`, `width`, `off` | — | Atur warna dan lebar garis |
| `/turtleN/teleport_absolute` | `turtlesim/srv/TeleportAbsolute` | `x`, `y`, `theta` | — | Pindah posisi tanpa melalui lintasan |
| `/turtleN/teleport_relative` | `turtlesim/srv/TeleportRelative` | `linear`, `angular` | — | Pindah posisi relatif terhadap posisi sekarang |

Perhatikan polanya. `Empty` berarti request dan response kosong; sisanya berarti ada data yang dikirim dan ada jawaban yang diterima. Buka struktur lengkap salah satu service untuk melihat pemisah `---` di dalamnya:

```bash
ros2 interface show turtlesim/srv/SetPen
```

![Anatomi pemanggilan service: client mengirim request, server memproses lalu mengirim response](images/18-service-anatomi.svg)

![Daftar service turtlesim beserta tipe dan kelompok request-response](images/19-service-daftar-turtlesim.svg)

**Tugas 1 — Bedakan `/clear` dan `/reset`.** Keduanya sama-sama bertipe `Empty` dan sama-sama menghapus jejak garis, tapi efeknya tidak sama:

```bash
ros2 service call /spawn turtlesim/srv/Spawn "{x: 6.0, y: 6.0, theta: 0.0, name: 'kura_a'}"
ros2 service call /clear std_srvs/srv/Empty
ros2 service call /reset std_srvs/srv/Empty
```

Perhatikan kolom response pada terminal. `Empty` tidak membawa apa pun, sedangkan `Spawn` membalas nama kura-kura yang dibuat:

```
requester: making request: turtlesim.srv.Spawn.Request(x=6.0, y=6.0, theta=0.0, name='kura_a')

response:
turtlesim.srv.Spawn.Response(name='kura_a')
```

**Jawaban ada di dalam response.** Inilah perbedaan penting dengan topic: kalau server tidak mengembalikan apa pun, pemanggil tidak punya cara untuk tahu apakah permintaannya benar-benar berhasil, selain membaca log.

### B. Tugas 2 — Tiga kura-kura, tiga warna

Kanvas turtlesim berukuran sekitar 11 x 11 meter dengan titik asal di kiri bawah, jadi angka 0 sampai 11 selalu aman dipakai. Semua nilai sudut pada service ditulis dalam radian, bukan derajat. Panggil tiga service spawn berikut satu per satu:

```bash
ros2 service call /spawn turtlesim/srv/Spawn "{x: 1.5, y: 5.5, theta: 0.0, name: 'turtle_merah'}"
ros2 service call /spawn turtlesim/srv/Spawn "{x: 5.5, y: 5.5, theta: 0.0, name: 'turtle_hijau'}"
ros2 service call /spawn turtlesim/srv/Spawn "{x: 5.5, y: 1.5, theta: 0.0, name: 'turtle_biru'}"
```

Lalu atur warna dan lebar pena masing-masing. Field `off: 0` berarti pena menyala, dan nilai warna bergerak dari 0 sampai 255:

```bash
ros2 service call /turtle_merah/set_pen turtlesim/srv/SetPen "{r: 255, g: 0, b: 0, width: 3, off: 0}"
ros2 service call /turtle_hijau/set_pen turtlesim/srv/SetPen "{r: 0, g: 200, b: 0, width: 3, off: 0}"
ros2 service call /turtle_biru/set_pen turtlesim/srv/SetPen "{r: 0, g: 80, b: 255, width: 3, off: 0}"
```

Cek tiga hal berikut:

1. Ketiga kura-kura muncul di kanvas, masing-masing dengan warna dan lebar garis berbeda.
2. Tiga baris `response:` memuat nama yang berbeda sesuai permintaan kita.
3. Setiap kura-kura sekarang punya topic dan service sendiri dengan nama berawalan `/turtle_merah/`:

```bash
ros2 service list -t | grep turtle_
ros2 topic list -t | grep turtle_
```

**Tantangan 1 — Nama yang bentrok.** Panggil `spawn` lagi dengan nama yang sama:

```bash
ros2 service call /spawn turtlesim/srv/Spawn "{x: 3.0, y: 3.0, theta: 0.0, name: 'turtle_merah'}"
```

Server menolak permintaan itu dan tidak ada kura-kura baru yang muncul. Bandingkan dengan nama kosong, yang membuat server memberi nama otomatis seperti `turtle4`. Service yang gagal bukan berarti sistem berhenti: pemanggil hanya perlu membaca response atau pesan errornya.

### C. Contoh teleport dengan pena menyala

Untuk berpindah posisi tanpa meninggalkan garis, pena harus dimatikan lebih dulu, baru dinyalakan lagi setelah teleport selesai. Perhatikan bahwa pemanggilan `{off: 1}` tidak mengubah warna dan lebar yang sudah disetel sebelumnya:

```bash
ros2 service call /turtle_merah/set_pen turtlesim/srv/SetPen "{off: 1}"
ros2 service call /turtle_merah/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 8.5, y: 1.5, theta: 0.0}"
ros2 service call /turtle_merah/set_pen turtlesim/srv/SetPen "{off: 0}"
```

Sekarang bandingkan dengan teleport saat pena masih menyala:

```bash
ros2 service call /turtle_merah/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 1.5, y: 5.5, theta: 0.0}"
```

Kanvas kini berisi garis panjang yang menghubungkan posisi lama dan posisi baru. Teleport memindahkan kura-kura secara instan, tanpa membuat kura-kura berjalan melewati lintasan itu, sehingga garis antara dua titik tetap tergambar selama pena menyala. Kembalikan kura-kura ke posisi semula memakai urutan tiga perintah yang benar.

### D. Tugas 3 — Menulis dengan tiga warna

Kura-kura digerakkan lewat topic, sama seperti pada hands-on topic. Bedanya hanya nama topic yang dipakai: setiap kura-kura punya topic perintahnya sendiri, yaitu `/turtle_merah/cmd_vel`, `/turtle_hijau/cmd_vel`, dan `/turtle_biru/cmd_vel`.

Contoh satu gerakan kura-kura merah:

```bash
ros2 topic pub -r 20 --print 0 --times 20 /turtle_merah/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 0.0}}"
ros2 topic pub --once /turtle_merah/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
```

Susun tiga kura-kura itu menjadi satu tulisan dengan aturan berikut:

1. Kura-kura merah menggambar huruf pertama, hijau huruf kedua, biru huruf ketiga.
2. Setiap kura-kura digerakkan dalam wilayahnya sendiri, jadi tidak saling menimpa.
3. Huruf kedua dan ketiga dipindahkan dulu ke titik awal yang jauh dari huruf pertama, yaitu memakai tiga perintah set_pen dan teleport pada bagian C.
4. Setelah selesai, pindahkan semua kura-kura ke barisan bawah dengan pola yang sama, lalu lihat tulisan dari jauh.

![Hasil tiga kura-kura berwarna yang menggambar satu tulisan, masing-masing dengan lebar garis berbeda](images/20-service-hasil-tiga-kura-kura.svg)

### E. Tugas 4 — Menghapus kura-kura yang tidak dipakai

```bash
ros2 service call /kill turtlesim/srv/Kill "{name: 'turtle_hijau'}"
ros2 service list -t | grep turtle_hijau
ros2 topic list -t | grep turtle_hijau
```

Kedua perintah terakhir tidak menghasilkan apa pun. Menghapus satu entitas di turtlesim menghapus seluruh *"dunia"* milik kura-kura itu: topic `/turtleN/pose`, topic `/turtleN/color_sensor`, serta service `set_pen`, `teleport_relative`, dan `teleport_absolute`. Ini pelajaran penting untuk sistem robot nyata, karena node yang mempublikasikan ke kanal kura-kura yang sudah dihapus akan menerima error dan harus tahu cara menanganinya.

### F. Tugas 5 — Mengukur respons dan memeriksa penanganan error

```bash
time ros2 service call /clear std_srvs/srv/Empty
```

Bandingkan dengan pemanggilan service yang memang tidak ada:

```bash
ros2 service call /tidak_ada std_srvs/srv/Empty
```

Perintah kedua tidak langsung error, melainkan menampilkan `waiting for service to become available...` lalu **berhenti di situ** sampai kita menekan `Ctrl+C`. Inilah karakter service: pemanggil selalu menunggu jawaban. Pada robot sungguhan, bayangkan kita sedang menunggu node navigasi yang belum siap; menunggu tanpa batas waktu adalah sumber *hang* yang harus dihindari. Pola yang umum dipakai adalah memberi batas waktu pada panggilan dan menyiapkan tindakan setelah gagal.

Dengan `rqt` (Plugins > Services > Service Caller), ulangi langkah spawn, set_pen, dan kill lewat jendela grafis. Hasilnya sama, hanya cara berbeda memanggil server yang sama.

### G. Cek pemahaman

1. Apa yang terjadi pada kura-kura dan pada kanvas setelah `/clear` dibanding `/reset`?
2. Kenapa `spawn` mengembalikan nama, sementara `clear` tidak mengembalikan apa pun?
3. Kalau node server `/turtlesim` dimatikan sementara client memanggil `/spawn`, apa yang terjadi pada client? Bandingkan dengan kondisi `/cmd_vel` yang publisher-nya dihentikan.
4. Untuk kebutuhan "ganti warna pena setiap kali operator menekan tombol di laptop", lebih tepat topic atau service? Jelaskan alasannya.

> **Jawaban.**
> 1. `/clear` hanya menghapus jejak garis; semua kura-kura tetap di posisi masing-masing. `/reset` menghapus jejak garis sekaligus membuang semua kura-kura hasil `/spawn`, lalu mengembalikan `turtle1` ke titik tengah dengan orientasi awal.
> 2. Karena nama kura-kura baru bisa juga dibiarkan kosong dan ditentukan oleh server. Kembalian nama itu berguna bagi client: client bisa langsung memakai nama tersebut untuk memanggil `set_pen`, `teleport_absolute`, atau `kill` pada kura-kura yang baru dibuat. `clear` tidak menghasilkan apa pun, sehingga response kosong memang wajar.
> 3. Client akan menunggu tanpa batas dengan pesan `waiting for service to become available...`, karena tidak ada server yang bisa menjawab. Sebaliknya, jika publisher `/cmd_vel` dihentikan, subscriber kura-kura hanya akan diam setelah waktu henti perintah habis; tidak ada yang "menunggu", karena topic memang tidak punya konsep jawaban.
> 4. Service, karena setiap penekanan tombol adalah satu peristiwa yang butuh satu jawaban tegas: warna sudah berhasil diubah atau gagal. Kalau memakai topic, client tidak akan pernah tahu apakah perintahnya diterima karena tidak ada respons balik.

## 6. Parameters

**Konsep.** Parameter adalah nilai konfigurasi milik sebuah node, mirip pengaturan (*settings*) yang bisa dibaca dan diubah saat node berjalan. Contohnya warna latar, batas kecepatan, atau nama frame. Parameter bisa bertipe integer, float, boolean, string, atau daftar. Karena menempel pada node, nama lengkapnya selalu berbentuk `/nama_node:nama_parameter`. Di balik layar, parameter diakses melalui service, itulah sebabnya tiap node punya service seperti `get_parameters` dan `set_parameters`.

**Daftar parameter.** Tampilkan parameter semua node, atau satu node saja:

```bash
ros2 param list
ros2 param list /turtlesim
```

Node `/turtlesim` memiliki tiga parameter warna latar: `background_r`, `background_g`, `background_b`, ditambah `use_sim_time` yang dimiliki hampir semua node.

**Membaca nilai.** Bentuknya `ros2 param get <node> <parameter>`:

```bash
ros2 param get /turtlesim background_r
```

Hasilnya `Integer value is: 69`. Tipe datanya ikut ditampilkan sehingga kita tahu nilai apa yang harus diberikan saat mengubahnya.

**Mengubah nilai.** Bentuknya `ros2 param set <node> <parameter> <nilai>`:

```bash
ros2 param set /turtlesim background_r 150
```

Latar jendela turtlesim langsung berubah menjadi lebih ungu. Perubahan lewat `set` hanya berlaku selama node berjalan dan hilang saat node dimulai ulang.

**Melihat semua parameter sebuah node.** Perintah `ros2 param dump` menampilkan seluruh parameter beserta nilainya dalam format YAML:

```bash
ros2 param dump /turtlesim
```

Simpan ke file agar bisa dipakai lagi:

```bash
ros2 param dump /turtlesim > turtlesim.yaml
```

**Memuat parameter dari file.** Untuk menerapkan file YAML tersebut ke node yang sedang berjalan:

```bash
ros2 param load /turtlesim turtlesim.yaml
```

**Memuat saat node dijalankan.** Agar nilai tersimpan langsung dipakai sejak awal, berikan file YAML lewat argumen `--params-file`:

```bash
ros2 run turtlesim turtlesim_node --ros-args --params-file turtlesim.yaml
```

Cara ini umum dipakai untuk robot sungguhan: nilai konfigurasi disimpan di file YAML, bukan ditulis ulang di kode.

## 7. Actions

**Konsep.** Action dirancang untuk tugas yang berjalan lama, misalnya menavigasi robot ke titik tujuan, memutar lengan robot, atau mengambil objek. Seperti service, action memakai model client-server, tetapi dengan tiga bagian yang berbeda:

- **Goal:** permintaan tugas dari client, misalnya "putar sampai sudut 1,57 radian".
- **Feedback:** laporan kemajuan berkala dari server selama tugas berlangsung, misalnya "sisa putaran 0,8 radian".
- **Result:** hasil akhir yang dikirim server setelah tugas selesai.

Perbedaan pentingnya dengan service: service membuat client menunggu sampai jawaban datang, sedangkan action memberi kabar kemajuan di tengah jalan dan **bisa dibatalkan** (*cancel*) sebelum selesai. Secara internal, action dibangun dari topic dan service: goal, result, dan cancel memakai service, sedangkan feedback dan status memakai topic.

**Mengenali action di turtlesim.** `ros2 node info /turtlesim` menampilkan bagian *Action Servers* berisi `/turtle1/rotate_absolute`, yaitu action untuk memutar kura-kura ke sudut absolut. Node `/teleop_turtle` tercatat di *Action Clients*. Pada teleop, tombol G, B, V, C, D, E, R, dan T mengirim goal rotasi ke sudut tertentu, dan tombol F membatalkan putaran yang sedang berjalan.

**Daftar dan info action.**

```bash
ros2 action list
ros2 action list -t
ros2 action info /turtle1/rotate_absolute
```

Perintah `list -t` menambahkan tipe action, yaitu `turtlesim/action/RotateAbsolute`. Perintah `info` menampilkan siapa yang menjadi client dan server action tersebut.

**Struktur tipe action.** Tipe action (`.action`) terdiri dari tiga bagian yang dipisahkan `---`: goal, result, lalu feedback.

```bash
ros2 interface show turtlesim/action/RotateAbsolute
```

Keluarannya kira-kira:

```
float32 theta
---
float32 delta
---
float32 remaining
```

Bacaannya: goal berisi `theta` (sudut tujuan dalam radian), result berisi `delta` (selisih sudut dari posisi awal), dan feedback berisi `remaining` (sisa putaran).

**Mengirim goal dari terminal.** Bentuknya `ros2 action send_goal <nama_action> <tipe_action> <goal>`:

```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.57}"
```

Kura-kura berputar ke arah yang diminta. Terminal menampilkan bahwa goal diterima beserta ID-nya, lalu result berisi nilai `delta` dan status akhir `SUCCEEDED`. Untuk ikut melihat laporan kemajuan, tambahkan `--feedback`:

```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: -1.57}" --feedback
```

Selama putaran, nilai `remaining` terus turun sampai mendekati nol. Itulah feedback yang dikirim server setiap beberapa saat. Bila goal dibatalkan di tengah jalan, statusnya menjadi `CANCELED`, bukan `SUCCEEDED`.

## Hands-on 3: Action — Memutar Kura-kura dengan Sudut yang Pasti

**Tujuan.** Menjalankan ketiga bagian action sekaligus: goal yang diminta, feedback kemajuan yang mengalir selama proses, serta result dan pembatalannya. Kita juga membandingkan belok *open loop* dari hands-on topic dengan belok *closed loop* milik action.

**Durasi.** 25–35 menit.
**Prasyarat.** `turtlesim_node` sudah berjalan dan kita sudah bisa menjalankan `ros2 action send_goal`.
**Peralatan.** Tiga terminal. Terminal 1 menjalankan turtlesim, terminal 2 menjadi client action, terminal 3 mengamati.

> **Cara memakai hands-on ini.** Semua perintah ditulis lengkap agar bisa disalin langsung dari halaman ini lalu ditempel apa adanya di terminal dengan `Ctrl+Shift+V`. Tidak ada skrip atau berkas tambahan yang perlu disiapkan.

### A. Membongkar satu nama action

Mulai dari turtlesim yang baru, lalu di terminal kedua:

```bash
ros2 action list -t
ros2 action info /turtle1/rotate_absolute
```

Sekarang perhatikan nama yang lebih panjang di balik nama tersebut:

```bash
ros2 topic list -t | grep rotate_absolute
ros2 service list -t | grep rotate_absolute
```

Tabel di bawah ini merinci kanal yang muncul dari kedua perintah di atas, termasuk `goal_handle` yang dipakai ROS di balik layar:

| Kanal | Jenis | Isi | Peran |
| --- | --- | --- | --- |
| `_action/goal` | service | `RotateAbsolute_Goal` | Goal yang dikirim client |
| `_action/goal_handle` | service | `GoalRequest` / `GoalResponse` | Server memberi identitas goal |
| `_action/cancel` | service | `CancelGoal` | Permintaan membatalkan |
| `_action/result` | service | `GetResult` | Hasil akhir |
| `_action/status` | topic | `GoalStatusArray` | Status goal yang dikirim berkala |
| `_action/feedback` | topic | `RotateAbsolute_Feedback` | Kemajuan selama tugas berjalan |

![Anatomi action: goal dikirim client, feedback mengalir selama server bekerja, result dikirim saat selesai, dan cancel menghentikan](images/21-action-anatomi.svg)

![Satu nama action yang dipecah menjadi tiga service dan dua topic](images/23-action-topik-tersembunyi.svg)

Perhatikan bahwa `status` dan `feedback` dikirim lewat topic, sedangkan `goal`, `cancel`, dan `result` memakai service. Inilah bukti langsung bahwa action dibangun di atas topic dan service.

### B. Tugas 1 — Goal sederhana

```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.5708}"
```

Kura-kura berputar 90 derajat berlawanan arah jarum jam. Terminal menampilkan beberapa hal penting:

```
Waiting for an action server to become available...
Sending goal:
     theta: 1.5708

Goal accepted with ID: 8f2c1e0b...

Result:
    delta: 1.5707
Goal finished with status: SUCCEEDED
```

1. **Goal accepted with ID** berarti server menyatakan menerima tugas ini dan memberi identitas goal. Client baru boleh menunggu hasil setelah titik ini.
2. **Result `delta`** adalah selisih sudut antara orientasi awal dan orientasi akhir, sehingga nilainya mendekati `theta` yang kita minta.
3. **Status** adalah jawaban akhir, dengan beberapa kemungkinan: `SUCCEEDED`, `CANCELED`, `ABORTED`, atau `UNKNOWN`.

Kura-kura berputar dengan kecepatan tetap 1 rad/s, sehingga goal sebesar 90 derajat (±1,57 rad) selesai sekitar 1,6 detik.

### C. Eksperimen 1 — Open loop versus closed loop

Siapkan posisi awal yang sama persis untuk kedua percobaan. Kembalikan kura-kura ke titik tengah kanvas dengan orientasi nol memakai tiga perintah service berikut:

```bash
ros2 service call /clear std_srvs/srv/Empty
ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{off: 1}"
ros2 service call /turtle1/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 5.5, y: 5.5, theta: 0.0}"
ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{off: 0}"
```

Catat orientasi awal:

```bash
ros2 topic echo /turtle1/pose --field theta --once
```

Lalu berputar dengan cara open loop, yaitu memakai perkiraan durasi seperti pada hands-on topic, dan catat lagi orientasinya:

```bash
ros2 topic pub -r 20 --print 0 --times 21 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 1.5}}"
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
ros2 topic echo /turtle1/pose --field theta --once
```

Ulangi posisi awal yang sama, kali ini berputar memakai action:

```bash
ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{off: 1}"
ros2 service call /turtle1/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 5.5, y: 5.5, theta: 0.0}"
ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{off: 0}"
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.5708}"
ros2 topic echo /turtle1/pose --field theta --once
```

Selisih orientasi pada percobaan open loop biasanya beberapa derajat, sedangkan pada percobaan action tidak lebih dari 0,02 rad, karena turtlesim terus memeriksa selisih orientasinya dan baru menyatakan `SUCCEEDED` saat selisih itu turun di bawah ambang 0,02 rad. Inilah alasan robot sungguhan lebih memilih action untuk berputar ke sudut tertentu: client tidak perlu menebak berapa lama harus menunggu.

### D. Tugas 2 — Melihat feedback

Kirim goal sebesar putaran penuh agar sempat mengamati:

```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 3.14}" --feedback
```

Nilai `remaining` turun dari 3,14 menuju nol, dan di akhir terminal mencetak `Result` beserta status akhirnya. Selama perintah itu berjalan, terminal ketiga bisa melihat kanal yang sama secara mentah:

```bash
ros2 topic echo /turtle1/rotate_absolute/_action/feedback
```

Isinya jauh lebih cepat dari yang nyaman dibaca mata. Turtlesim mengirim feedback pada setiap siklus gambar, yaitu sekitar 60 kali per detik. Pada robot sungguhan, node biasanya membatasi laju feedback ke 5 sampai 10 Hz supaya bandwidth tidak terbuang dan tampilan antarmuka tetap ringan.

Perhatikan juga topik status:

```bash
ros2 topic echo /turtle1/rotate_absolute/_action/status
```

Isinya berupa larik berisi `status_list`, dan setiap elemen punya `status` berupa angka. Angka tersebut memakai konstanta dari `action_msgs/msg/GoalStatus`:

| Angka | Nama | Arti |
| --- | --- | --- |
| 0 | `STATUS_UNKNOWN` | Status tidak dikenal |
| 1 | `STATUS_ACCEPTED` | Goal diterima, belum mulai |
| 2 | `STATUS_EXECUTING` | Sedang berjalan |
| 3 | `STATUS_CANCELING` | Permintaan batal diterima, sedang menghentikan |
| 4 | `STATUS_SUCCEEDED` | Berhasil |
| 5 | `STATUS_CANCELED` | Dibatalkan atas permintaan client |
| 6 | `STATUS_ABORTED` | Dihentikan server, bukan atas permintaan client |

Perhatikan bahwa saat goal berjalan, angka 2 muncul berulang kali. Inilah bukti bahwa client tahu secara persis tugasnya sedang dikerjakan, bukan sekadar menunggu jawaban.

![Keluaran terminal send_goal dengan feedback yang menurun dan status akhir](images/22-action-feedback-terminal.svg)

### E. Tugas 3 — Membatalkan di tengah jalan

Jalankan perintah berikut, lalu tekan `Ctrl+C` ketika `remaining` masih jauh dari nol:

```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 3.14}" --feedback
```

Urutan yang terjadi:

1. Terminal mencetak `Canceling goal...` lalu `Goal canceled.`
2. Kura-kura berhenti berputar sebelum sampai 180 derajat.
3. Terminal mencetak `Goal finished with status: CANCELED`.
4. Tekan `Ctrl+C` sekali lagi untuk menutup perintah.

Di terminal ketiga, topic status memperlihatkan perpindahan angka 2 (executing), 3 (canceling), lalu 5 (canceled).

Inilah pembeda utama dari service: pada service kita hanya bisa menunggu, sedangkan pada action kita bisa berhenti di tengah jalan dan tahu persis bahwa tugas itu **dibatalkan**, bukan gagal dan bukan berhasil.

**Eksperimen 2 — Berjalan tanpa menunggu.** Perintah `send_goal` juga punya opsi waktu tunggu:

```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 3.14}" -t 1
```

Client berhenti menunggu setelah 1 detik dan mencetak `Timed out waiting for result after 1 seconds.`, tetapi kura-kura **tetap berputar sampai selesai**. Bandingkan dengan `Ctrl+C`: membatalkan selalu berarti client mengirim permintaan cancel, sedangkan kehabisan waktu hanya memutuskan client untuk tidak menunggu lagi.

### F. Tugas 4 — Dua jebakan yang perlu diketahui

**Jebakan 1 — Goal kedua datang sebelum goal pertama selesai.** Jalankan goal besar di terminal kedua:

```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 3.14}" --feedback
```

Sebelum goal itu selesai, kirim goal lain dari terminal ketiga:

```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.5708}"
```

Goal yang pertama berstatus `ABORTED`, bukan `CANCELED`. Status `ABORTED` berarti server menghentikan tugas atas keputusannya sendiri. Kura-kura langsung berputar menuju 90 derajat.

**Jebakan 2 — Perintah kecepatan datang saat goal berjalan.** Jalankan goal di terminal kedua:

```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 3.14}" --feedback
```

Lalu kirim perintah kecepatan dari terminal ketiga:

```bash
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
```

Goal langsung berstatus `ABORTED` dan turtlesim mencetak peringatan `Velocity command received during rotation goal. Aborting goal`. Peringatan yang muncul di terminal pertama adalah pengingat bahwa **hanya ada satu sumber perintah gerak** yang boleh aktif. Pada robot sungguhan, dua node yang sama-sama mengirim kecepatan membuat motor bergetar atau berputar ke arah yang tidak terduga. Praktisnya: biarkan action selesai, baru kirim perintah topik.

### G. Tantangan

**Tantangan 1 — Segitiga sama sisi.** Kembalikan kura-kura ke titik tengah bawah kanvas lebih dulu:

```bash
ros2 service call /clear std_srvs/srv/Empty
ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{off: 1}"
ros2 service call /turtle1/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 5.5, y: 1.5, theta: 0.0}"
ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{off: 0}"
```

Sudut belok segitiga sama sisi adalah 120 derajat, yaitu 2,0944 rad. Tiga belok pertama memakai arah berlawanan jarum jam, sehingga nilai `theta` dikurangi 2,0944 setiap kali. Jalankan baris demi baris dan amati apakah kura-kura kembali ke titik awal setelah belok ketiga:

```bash
# rusuk pertama
ros2 topic pub -r 20 --print 0 --times 24 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 0.0}}"
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: -2.0944}"

# rusuk kedua, belok 120 derajat searah jarum jam lagi
ros2 topic pub -r 20 --print 0 --times 24 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 0.0}}"
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: -4.1888}"

# rusuk ketiga, belok terakhir yang menutup segitiga tepat di titik awal
ros2 topic pub -r 20 --print 0 --times 24 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 0.0}}"
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: -6.2832}"
```

Perhatikan bahwa `theta` boleh ditulis lebih kecil dari nol atau lebih besar dari 180 derajat. Server menormalikannya sendiri dan selalu memilih arah putaran terpendek.

**Tantangan 2 — Bandingkan presisi.** Ulangi langkah pada tantangan 1 memakai belok 90 derajat, yaitu 1,5708 rad, dan lima rusuk. Catat selisih orientasi setelah bangun selesai untuk yang memakai action, lalu ulangi bangun yang sama memakai belok open loop dari hands-on topic dan bandingkan keduanya.

**Tantangan 3 — Menutup dengan satu laporan.** Kumpulkan laporan singkat yang berisi: ID goal, jumlah baris feedback, nilai `delta`, status akhir, dan selisih orientasi awal terhadap orientasi akhir untuk belok open loop dan closed loop.

### H. Cek pemahaman

1. Mengapa action tidak bisa disebut "topic yang lambat saja"?
2. Apa bedanya membaca `Goal accepted with ID` dengan membaca `Result` pada terminal?
3. Saat kita menekan `Ctrl+C` pada `ros2 action send_goal`, apakah goal-nya dibatalkan atau hanya jendela terminal-nya yang tertutup?
4. Mengapa turtlesim menolak perintah `cmd_vel` yang datang saat rotasi sedang berjalan, dan apa akibatnya kalau aturan itu diabaikan pada robot sungguhan?

> **Jawaban.**
> 1. Karena action membawa identitas goal, status yang bisa dipantau, dan jalur pembatalan. Topic hanya mengirim pesan tanpa identitas dan tanpa jawaban, sehingga mustahil diketahui apakah sebuah tugas yang sedang berjalan masih berjalan atau sudah selesai.
> 2. `Goal accepted with ID` adalah konfirmasi server bahwa tugas diterima dan mulai dikerjakan, sedangkan `Result` adalah jawaban atas tugas itu beserta status akhirnya. Keduanya terpisah karena ada jeda cukup panjang di antaranya, dan pada jeda itulah feedback terus mengalir.
> 3. Goal-nya dibatalkan. `send_goal` memasang penangkap `Ctrl+C` yang mengirim permintaan cancel, sehingga kura-kura berhenti dan statusnya menjadi `CANCELED`. Tanpa penangkap itu, goal akan tetap berjalan di server sampai selesai.
> 4. Karena turtlesim hanya mengizinkan satu sumber perintah gerak pada satu waktu. Kalau aturan itu diabaikan, node-node pengirim perintah akan saling menimpa, sehingga arah dan kecepatan robot menjadi tidak dapat diprediksi, dan pengaman seperti tombol emergency stop ikut gagal bekerja karena tidak tahu perintah mana yang harus dihentikan.

## 8. Perbandingan dan Catatan Sumber

Tiga mekanisme komunikasi ini dipilih berdasarkan sifat data dan tugasnya. Tabel berikut merangkum perbedaannya.

| Aspek | Topic | Service | Action |
| --- | --- | --- | --- |
| Pola | Publisher-subscriber | Request-response | Goal, feedback, result |
| Arah | Satu arah, terus mengalir | Dua arah, satu kali panggil | Dua arah, berjalan lama |
| Jumlah pengirim | Banyak publisher dan subscriber | Satu server, banyak client | Satu server, banyak client |
| Feedback dan pembatalan | Tidak ada | Tidak ada | Ada |
| Cocok untuk | Data sensor, posisi, perintah kecepatan | Reset, ubah mode, tanya satu nilai | Navigasi, gerak lengan, tugas panjang |
| Contoh di turtlesim | `/turtle1/cmd_vel` | `/spawn` | `/turtle1/rotate_absolute` |
| Perintah utama | `ros2 topic` | `ros2 service` | `ros2 action` |

Urutan belajar yang disarankan: node dulu, karena semuanya berpijak padanya; topic untuk aliran data; service untuk panggilan singkat; parameter untuk konfigurasi; lalu action untuk tugas panjang yang butuh pemantauan. Tiga mekanisme itu masing-masing punya latihan terminal tersendiri: Hands-on 1 untuk topic, Hands-on 2 untuk service, dan Hands-on 3 untuk action.

**Catatan sumber.** Materi ini mengikuti urutan tutorial resmi [Beginner: CLI Tools](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools.html) milik ROS 2 Humble. Saat penyusunan, situs docs.ros.org memblokir pembacaan otomatis, sehingga isinya ditulis dari pengetahuan penulis tentang ROS 2 Humble dan bukan dikutip dari halaman tersebut. Nilai angka di keluaran terminal (misalnya `69` atau frekuensi 60 Hz) bisa sedikit berbeda di komputer Anda. Bila ada perintah yang hasilnya berbeda, bandingkan dengan halaman resmi.



# Lampiran: Contoh Konfigurasi CMakeLists.txt

Contoh berikut adalah referensi struktur `CMakeLists.txt` pada package berbasis ROS2 yang mendeklarasikan dependency, message, serta target build node.

```cmake
cmake_minimum_required(VERSION 3.5)
project(cpp_pubsub)

if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 14)
endif()

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(std_msgs REQUIRED)

add_executable(talker src/publisher_member_function.cpp)
ament_target_dependencies(talker rclcpp std_msgs)

install(TARGETS
  talker
  DESTINATION lib/${PROJECT_NAME})

ament_package()
```

# Lampiran: Daftar Gambar Hands-on

Catatan untuk tim dokumentasi. Sembilan gambar di bawah dipakai pada tiga hands-on. Semuanya memakai format SVG seperti gambar Materi 1 dan Materi 2, dan diletakkan di folder `images/`. Alt text pada gambar sudah menjelaskan isi gambarnya, sehingga cukup dijadikan panduan menggambar.

| File | Dipakai di | Isi gambar yang diharapkan |
| --- | --- | --- |
| `images/15-topic-alur-publish.svg` | Hands-on 1, bagian A | Diagram tiga kotak: terminal publisher mengirim `geometry_msgs/msg/Twist` ke topic `/turtle1/cmd_vel`, lalu ke node `/turtlesim` yang menggerakkan kura-kura. Panah satu arah, labeli jumlah publisher dan subscriber. |
| `images/16-topic-hasil-pola.svg` | Hands-on 1, bagian D | Empat panel hasil turtlesim: lingkaran penuh, setengah lingkaran, persegi, dan zigzag. Tandai ukuran kanvas dengan titik asal di kiri bawah agar angka koordinat pada tantangan mudah dipahami. |
| `images/17-topic-dual-publisher.svg` | Hands-on 1, bagian E | Dua publisher menulis ke topic yang sama, panah kedua publisher bertemu di satu subscriber. Tuliskan bahwa pesan terakhir yang tiba yang dipakai. |
| `images/18-service-anatomi.svg` | Hands-on 2, bagian A | Diagram client dan server bertukar dua arah: panah request ke kanan, panah response ke kiri. Beri contoh `Spawn`: request berisi `x`, `y`, `theta`, `name`, response berisi `name`. |
| `images/19-service-daftar-turtlesim.svg` | Hands-on 2, bagian A | Tangkapan layar terminal `ros2 service list -t` dengan highlight enam service turtlesim, dikelompokkan menurut ada-tidaknya request dan response. |
| `images/20-service-hasil-tiga-kura-kura.svg` | Hands-on 2, bagian D | Kanvas turtlesim berisi tiga kura-kura yang menggambar satu tulisan, masing-masing dengan warna dan lebar garis berbeda. |
| `images/21-action-anatomi.svg` | Hands-on 3, bagian A | Diagram alur action: goal dikirim client, server mengirim feedback berulang selama bekerja, cancel dapat menghentikan, lalu result dikirim saat selesai. |
| `images/22-action-feedback-terminal.svg` | Hands-on 3, bagian D | Tangkapan layar terminal `ros2 action send_goal --feedback` dengan baris `remaining` menurun dan dua baris akhir `Result` serta `Goal finished with status`. |
| `images/23-action-topik-tersembunyi.svg` | Hands-on 3, bagian A | Tangkapan layar keluaran `ros2 topic list -t` dan `ros2 service list -t` yang disaring `rotate_absolute`, menunjukkan nama `_action/goal`, `_action/cancel`, `_action/result`, `_action/status`, dan `_action/feedback`. |

Semua tangkapan layar sebaiknya diambil dari ROS 2 Humble di Ubuntu, dengan ukuran jendela terminal yang sama supaya terlihat seragam.
