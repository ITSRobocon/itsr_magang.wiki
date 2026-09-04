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

Webots merupakan simulator robot open source dan lintas platform yang menyediakan lingkungan untuk memodelkan, memprogram, dan menyimulasikan robot. Webots juga mendukung antarmuka dengan ROS.

# Lampiran: Contoh Konfigurasi CMakeLists.txt

Contoh berikut adalah referensi struktur `CMakeLists.txt` pada package berbasis catkin (ROS 1) yang mendeklarasikan dependency, message/service, serta target build node. Untuk package ROS 2, struktur build menggunakan `ament_cmake` dan `colcon` sedikit berbeda, tetapi konsep pendeklarasian dependency dan executable-nya tetap serupa.

```cmake
cmake_minimum_required(VERSION 3.0.2)
project(beginner_tutorials)

find_package(catkin REQUIRED COMPONENTS roscpp rospy std_msgs)

catkin_package()

include_directories(${catkin_INCLUDE_DIRS})

add_executable(talker src/talker.cpp)
target_link_libraries(talker ${catkin_LIBRARIES})

add_executable(listener src/listener.cpp)
target_link_libraries(listener ${catkin_LIBRARIES})
```