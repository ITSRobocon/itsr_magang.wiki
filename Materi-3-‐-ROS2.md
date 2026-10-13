<html><head></head><body><h1>Apa itu ROS</h1>
<p>Sebuah robot biasanya terdiri dari banyak bagian yang bekerja secara bersamaan. Kamera membaca lingkungan, sensor mengukur kondisi robot, algoritma menentukan tindakan, dan aktuator menggerakkan roda atau lengan robot. Jika seluruh fungsi tersebut ditulis dalam satu program besar, sistem akan sulit dikembangkan, diuji, dan dipelihara.</p>
<p>Karena itu, pengembangan robot modern umumnya membagi sistem menjadi beberapa program kecil yang memiliki tugas berbeda. Program-program tersebut perlu saling berkomunikasi secara terstruktur. Di sinilah ROS 2 digunakan.</p>
<h1>Apa itu ROS 2</h1>
<p>ROS 2 atau Robot Operating System 2 adalah kumpulan library, tools, dan mekanisme komunikasi yang digunakan untuk membangun aplikasi robot. Meskipun memiliki kata Operating System, ROS 2 bukan sistem operasi seperti Windows atau Ubuntu. ROS 2 berjalan di atas sistem operasi dan menyediakan fondasi agar berbagai komponen robot dapat dikembangkan serta dihubungkan.</p>
<p>Dokumentasi resmi mendeskripsikan ROS sebagai sekumpulan software library dan tools untuk membangun aplikasi robot, mulai dari driver, algoritma, hingga developer tools. ROS 2 dikembangkan untuk mempertahankan kelebihan ROS 1 sekaligus menyesuaikannya dengan kebutuhan sistem robotika yang berkembang.</p>
<p>ROS 2 juga memungkinkan program C++, Python, maupun bahasa lain berjalan bersamaan dan tetap dapat berkomunikasi satu sama lain secara <em>real time</em>. Sesuai slogan ROS, <em>"Don't reinvent the wheel. Create something new and do it faster"</em>, ROS menyediakan banyak plugin siap pakai mulai dari level rendah seperti driver dan protocol, sampai level tinggi seperti navigation, simulation, dan control algorithm, sehingga pengembang bisa fokus pada aplikasi ke robot, bukan menulis ulang komponen dasar.</p>
<h1>Memahami ROS 2</h1>
<p>Bayangkan sebuah robot bergerak memiliki beberapa komponen berikut:</p>
<ul>
<li>node kamera membaca gambar;</li>
<li>node deteksi objek mengolah gambar;</li>
<li>node navigasi menentukan arah;</li>
<li>node motor mengendalikan roda;</li>
<li>node visualisasi menampilkan kondisi robot.</li>
</ul>
<p>Setiap komponen dapat dikembangkan secara terpisah, tetapi tetap dapat bertukar data melalui ROS 2. Dengan pendekatan ini, pengembang dapat mengganti satu bagian tanpa harus menulis ulang seluruh sistem.</p>
<h1>Konsep Utama ROS 2</h1>
<p>ROS 2 memiliki beberapa konsep dasar:</p>
<ol>
<li><strong>Node</strong> — Program kecil yang menjalankan fungsi tertentu.</li>
<li><strong>Topic</strong> — Jalur komunikasi untuk mengirimkan data secara berkelanjutan.</li>
<li><strong>Message</strong> — Struktur data yang dikirim melalui topic.</li>
<li><strong>Service</strong> — Mekanisme komunikasi berbentuk permintaan dan jawaban.</li>
<li><strong>Action</strong> — Mekanisme untuk menjalankan pekerjaan yang membutuhkan waktu dan memberikan umpan balik selama proses berjalan.</li>
<li><strong>Parameter</strong> — Nilai konfigurasi yang dimiliki oleh suatu node.</li>
<li><strong>Package</strong> — Unit utama untuk menyimpan kode, konfigurasi, launch file, dan dependensi.</li>
<li><strong>Workspace</strong> — Direktori tempat satu atau beberapa package ROS 2 dikembangkan dan dibangun.</li>
</ol>
<h2>Node</h2>
&lt;img src="https://github.com/ITSRobocon/itsr_magang/blob/main/Materi-3/Node.gif?raw=true" width="500"&gt;
<p>Node adalah program yang berjalan di ROS 2. Sebuah node bisa menerima pesan dari luar, mengirim pesan keluar, atau berjalan sendiri tanpa hubungan keluar sama sekali. Setiap fungsi robot — kamera, navigasi, kontrol motor — idealnya dipisah menjadi node-nya masing-masing agar mudah dikembangkan dan diuji secara independen.</p>
<h2>Format Pesan</h2>
<p>Format pesan di ROS 2 terdiri dari <strong>Msg</strong> (untuk komunikasi Publish/Subscribe) dan <strong>Srv</strong> (untuk Service). Kedua jenis pesan inilah yang dikomunikasikan di ROS. Msg dan Srv bisa dianalogikan seperti struct dalam bahasa C yang dapat berisi banyak tipe data dalam satu pesan. Satu topic hanya bisa menerima satu jenis Msg, bisa berupa <code>int</code>, <code>float</code>, <code>int array</code>, <code>float array</code>, <code>string</code>, atau gabungan beberapa tipe data.</p>
<p>Contoh definisi pesan sederhana:</p>
<pre><code># Point.msg
float64 x
float64 y
float64 z
</code></pre>
<p>Contoh definisi service:</p>
<pre><code># Trigger.srv
---
bool success
string message
</code></pre>
<h2>Publish and Subscribe</h2>
&lt;img src="https://github.com/ITSRobocon/itsr_magang/blob/main/Materi-3/PubSub.gif?raw=true" width="500"&gt;
<p>Publish and Subscribe adalah salah satu protokol komunikasi utama di ROS 2. Publisher hanya dapat mengirim pesan dan subscriber hanya dapat menerima pesan. Pada protokol ini, <strong>topic</strong> memegang peran penting: ketika sebuah node mengirim pesan, pesan tersebut tidak langsung dikirim ke node lain, melainkan dikirim ke topic terlebih dahulu. Node lain yang ingin menerima pesan harus melakukan subscribe ke topic tersebut.</p>
<p>Protokol Publish and Subscribe bersifat <em>many to many</em>, artinya banyak node dapat mengirim maupun menerima pesan pada satu topic yang sama secara bersamaan.</p>
<h2>Services</h2>
&lt;img src="https://github.com/ITSRobocon/itsr_magang/blob/main/Materi-3/Service.png?raw=true" width="500"&gt;
<p>Services juga merupakan protokol komunikasi di ROS 2, tetapi berbasis model <em>call-response</em>, mirip protokol HTTP. Jika pada protokol PubSub subscriber mendapat update data secara <em>stream</em> terus-menerus, pada Services node client hanya akan menerima data ketika node tersebut melakukan <em>request</em> ke service server.</p>
<h1>Mengapa Menggunakan ROS 2?</h1>
<p>ROS 2 membantu pengembang untuk:</p>
<ul>
<li>membagi sistem robot menjadi komponen modular;</li>
<li>menghubungkan sensor, algoritma, dan aktuator;</li>
<li>menggunakan kembali package yang sudah tersedia;</li>
<li>mengembangkan node menggunakan Python atau C++;</li>
<li>melakukan visualisasi dan debugging;</li>
<li>menghubungkan program dengan simulator maupun robot fisik;</li>
<li>mengembangkan sistem robot secara kolaboratif.</li>
</ul>
<h2>Kelebihan</h2>
<ol>
<li>Mendukung multithreading — antara satu program dan program lain dapat berjalan sendiri secara bersamaan.</li>
<li>Program dengan bahasa berbeda, misalnya Python dan C++, bisa berjalan bersamaan dan saling berkomunikasi tanpa perlu menulis ulang salah satu program untuk menyamakan bahasa.</li>
<li>Komunikasi antar program sudah ditangani oleh ROS 2, sehingga tiap program bisa lebih fokus pada logika pengiriman dan penerimaan data.</li>
</ol>
<h2>Kekurangan</h2>
<ol>
<li>Learning curve yang cukup curam bagi pemula.</li>
<li>Selain untuk C++, dokumentasi dan forum komunitasnya relatif tidak sebanyak bahasa lain.</li>
</ol>
<h1>Tools yang Digunakan dalam Panduan Ini</h1>
<p>Panduan ini menggunakan beberapa perangkat lunak utama:</p>

Perangkat Lunak | Peran / Fungsi
-- | --
Ubuntu di WSL 2 | Lingkungan Linux
ROS 2 Humble | Framework utama robotika
VS Code | Editor dan development environment
Webots | Simulator robot 3D
RViz 2 | Alat visualisasi data sensor dan model robot
Git & GitHub | Version control serta dokumentasi proyek


<p>Urutan belajar yang disarankan: node dulu, karena semuanya berpijak padanya; topic untuk aliran data; service untuk panggilan singkat; parameter untuk konfigurasi; lalu action untuk tugas panjang yang butuh pemantauan.</p>
<p><strong>Catatan sumber.</strong> Materi ini mengikuti urutan tutorial resmi <a href="https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools.html">Beginner: CLI Tools</a> milik ROS 2 Humble. Saat penyusunan, situs docs.ros.org memblokir pembacaan otomatis, sehingga isinya ditulis dari pengetahuan penulis tentang ROS 2 Humble dan bukan dikutip dari halaman tersebut. Nilai angka di keluaran terminal (misalnya <code>69</code> atau frekuensi 60 Hz) bisa sedikit berbeda di komputer Anda. Bila ada perintah yang hasilnya berbeda, bandingkan dengan halaman resmi.</p>
<h1>Lampiran: Contoh Konfigurasi CMakeLists.txt</h1>
<p>Contoh berikut adalah referensi struktur <code>CMakeLists.txt</code> pada package berbasis ROS2 yang mendeklarasikan dependency, message, serta target build node.</p>
<pre><code class="language-cmake">cmake_minimum_required(VERSION 3.5)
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
</code></pre></body></html># Apa itu ROS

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

### Hands-on: Menggambar Persegi Lewat Topic

**Tujuan:** menggerakkan kura-kura membentuk persegi dengan mem-*publish* pesan `Twist` secara bergantian (maju, lalu belok), sambil memantau posisinya lewat topic `/turtle1/pose`.

1. **Terminal 1**: jalankan simulator.

   ```bash
   source /opt/ros/humble/setup.bash
   ros2 run turtlesim turtlesim_node
   ```

2. **Terminal 2**: pantau posisi kura-kura. Biarkan terminal ini terbuka dan perhatikan nilai `x`, `y`, dan `theta`.

   ```bash
   source /opt/ros/humble/setup.bash
   ros2 topic echo /turtle1/pose
   ```

3. **Terminal 3**: kirim satu perintah maju, lalu satu perintah belok sekitar 90°.

   ```bash
   source /opt/ros/humble/setup.bash
   ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 1.5, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"
   ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.57}}"
   ```

4. Ulangi pasangan perintah pada langkah 3 sebanyak **4 kali** secara berurutan.

**Hasil yang diharapkan:**
- Kura-kura meninggalkan jejak berbentuk persegi (kira-kira, karena belokan tidak presisi 90°).
- Pada Terminal 2, `x` dan `y` berubah saat kura-kura maju, sedangkan `theta` berubah saat kura-kura belok.

**Coba sendiri:** ubah `linear.x` menjadi `0.8` dan `angular.z` menjadi `2.09` (sekitar 120°), lalu ulangi 3 kali. Bentuk apa yang terbentuk?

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

### Hands-on: Menggambar Garis Merah dan Memunculkan Kura-kura Kedua

**Tujuan:** memanggil beberapa service berurutan: mengubah warna pena, memindahkan kura-kura, memunculkan kura-kura baru, lalu menghapusnya.

1. **Terminal 1**: jalankan simulator.

   ```bash
   source /opt/ros/humble/setup.bash
   ros2 run turtlesim turtlesim_node
   ```

2. **Terminal 2**: ubah pena `turtle1` menjadi merah dan tebal.

   ```bash
   source /opt/ros/humble/setup.bash
   ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{r: 255, g: 0, b: 0, width: 5}"
   ```

3. Pindahkan `turtle1` ke dua titik berbeda secara berurutan.

   ```bash
   ros2 service call /turtle1/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 2.0, y: 8.0, theta: 0.0}"
   ros2 service call /turtle1/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 8.0, y: 8.0, theta: 3.14}"
   ```

4. Munculkan kura-kura kedua dengan nama sendiri di pojok kanan bawah.

   ```bash
   ros2 service call /spawn turtlesim/srv/Spawn "{x: 9.0, y: 2.0, theta: 1.57, name: 'turtle_b'}"
   ```

5. Hapus kura-kura kedua, lalu bersihkan jejak garis.

   ```bash
   ros2 service call /kill turtlesim/srv/Kill "{name: 'turtle_b'}"
   ros2 service call /clear std_srvs/srv/Empty
   ```

**Hasil yang diharapkan:**
- Langkah 2: terminal menampilkan response kosong, dan pena `turtle1` berubah merah.
- Langkah 3: `turtle1` berpindah posisi dengan jejak merah tebal di antara titik-titik tersebut, dan hadapannya mengikuti `theta`.
- Langkah 4: `turtle_b` muncul dan terminal menampilkan `name='turtle_b'` pada response.
- Langkah 5: `turtle_b` hilang dan semua jejak garis terhapus.

**Coba sendiri:** panggil `/spawn` sekali lagi dengan `name: 'turtle_b'` dua kali berturut-turut tanpa `/kill` di antaranya. Apa yang dikatakan response pada pemanggilan kedua, dan mengapa?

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

### Hands-on: Memutar Kura-kura ke Beberapa Sudut dan Membatalkan Goal

**Tujuan:** mengirim beberapa goal berurutan, membandingkan `delta` dan `remaining`, lalu membatalkan goal yang sedang berjalan.

1. **Terminal 1**: jalankan simulator.

   ```bash
   source /opt/ros/humble/setup.bash
   ros2 run turtlesim turtlesim_node
   ```

2. **Terminal 2**: kirim tiga goal berurutan dengan feedback. Catat nilai `delta` pada tiap result.

   ```bash
   source /opt/ros/humble/setup.bash
   ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 3.0}" --feedback
   ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 0.5}" --feedback
   ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: -2.5}" --feedback
   ```

3. **Terminal 3**: jalankan kendali keyboard untuk mencoba pembatalan.

   ```bash
   source /opt/ros/humble/setup.bash
   ros2 run turtlesim turtle_teleop_key
   ```

   Tekan salah satu tombol rotasi (misalnya `R`), lalu segera tekan `F` sebelum putaran selesai.

**Hasil yang diharapkan:**
- Langkah 2: pada tiap goal, `remaining` turun mendekati nol dan status akhirnya `SUCCEEDED`. Nilai `delta` berbeda-beda karena sudut awal tiap goal berbeda (sudut akhir goal sebelumnya).
- Langkah 3: putaran berhenti di tengah jalan. Ini adalah pembatalan (*cancel*), yang tidak dimiliki topic maupun service.

**Coba sendiri:** jalankan `ros2 action info /turtle1/rotate_absolute` saat Terminal 3 masih terbuka. Siapa yang tercatat sebagai action client dan action server?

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

Urutan belajar yang disarankan: node dulu, karena semuanya berpijak padanya; topic untuk aliran data; service untuk panggilan singkat; parameter untuk konfigurasi; lalu action untuk tugas panjang yang butuh pemantauan.

**Catatan sumber.** Materi ini mengikuti urutan tutorial resmi [[Beginner: CLI Tools](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools.html)](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools.html) milik ROS 2 Humble. Saat penyusunan, situs docs.ros.org memblokir pembacaan otomatis, sehingga isinya ditulis dari pengetahuan penulis tentang ROS 2 Humble dan bukan dikutip dari halaman tersebut. Nilai angka di keluaran terminal (misalnya `69` atau frekuensi 60 Hz) bisa sedikit berbeda di komputer Anda. Bila ada perintah yang hasilnya berbeda, bandingkan dengan halaman resmi.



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