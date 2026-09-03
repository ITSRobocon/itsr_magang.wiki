# Apa itu ROS 2
## Robot tidak hanya membutuhkan satu program

Sebuah robot biasanya terdiri dari banyak bagian yang bekerja secara bersamaan. Kamera membaca lingkungan, sensor mengukur kondisi robot, algoritma menentukan tindakan, dan aktuator menggerakkan roda atau lengan robot. Jika seluruh fungsi tersebut ditulis dalam satu program besar, sistem akan sulit dikembangkan, diuji, dan dipelihara.

Karena itu, pengembangan robot modern umumnya membagi sistem menjadi beberapa program kecil yang memiliki tugas berbeda. Program-program tersebut perlu saling berkomunikasi secara terstruktur. Di sinilah ROS 2 digunakan.

## pengertian ROS 2

ROS 2 atau Robot Operating System 2 adalah kumpulan library, tools, dan mekanisme komunikasi yang digunakan untuk membangun aplikasi robot. Meskipun memiliki kata Operating System, ROS 2 bukan sistem operasi seperti Windows atau Ubuntu. ROS 2 berjalan di atas sistem operasi dan menyediakan fondasi agar berbagai komponen robot dapat dikembangkan serta dihubungkan.

Dokumentasi resmi mendeskripsikan ROS sebagai sekumpulan software library dan tools untuk membangun aplikasi robot, mulai dari driver, algoritma, hingga developer tools. ROS 2 dikembangkan untuk mempertahankan kelebihan ROS 1 sekaligus menyesuaikannya dengan kebutuhan sistem robotika yang berkembang.

## Cara sederhana memahami ROS 2

Bayangkan sebuah robot bergerak memiliki beberapa komponen berikut:

- node kamera membaca gambar;
- node deteksi objek mengolah gambar;
- node navigasi menentukan arah;
- node motor mengendalikan roda;
- node visualisasi menampilkan kondisi robot.

Setiap komponen dapat dikembangkan secara terpisah, tetapi tetap dapat bertukar data melalui ROS 2. Dengan pendekatan ini, pengembang dapat mengganti satu bagian tanpa harus menulis ulang seluruh sistem.

## Konsep utama ROS 2

ROS 2 memiliki beberapa konsep dasar:

1. Node: 
Program kecil yang menjalankan fungsi tertentu.
2. Topic: 
Jalur komunikasi untuk mengirimkan data secara berkelanjutan.
3. Message: 
Struktur data yang dikirim melalui topic.
4. Service: 
Mekanisme komunikasi berbentuk permintaan dan jawaban.
5. Action
Mekanisme untuk menjalankan pekerjaan yang membutuhkan waktu dan memberikan umpan balik selama proses berjalan.
6. Parameter
Nilai konfigurasi yang dimiliki oleh suatu node.
7. Package
Unit utama untuk menyimpan kode, konfigurasi, launch file, dan dependensi.
8. Workspace
Direktori tempat satu atau beberapa package ROS 2 dikembangkan dan dibangun.

## Mengapa menggunakan ROS 2?

ROS 2 membantu pengembang:

- membagi sistem robot menjadi komponen modular;
- menghubungkan sensor, algoritma, dan aktuator;
- menggunakan kembali package yang sudah tersedia;
- mengembangkan node menggunakan Python atau C++;
- melakukan visualisasi dan debugging;
- menghubungkan program dengan simulator maupun robot fisik;
- mengembangkan sistem robot secara kolaboratif.

## Tools yang digunakan dalam panduan ini

Panduan ini menggunakan beberapa perangkat lunak utama:

| Perangkat Lunak | Peran / Fungsi |
| :--- | :--- |
| **Ubuntu di WSL 2** | Lingkungan Linux |
| **ROS 2 Jazzy** | Framework utama robotika |
| **VS Code** | Editor dan development environment |
| **Webots** | Simulator robot 3D |
| **RViz 2** | Alat visualisasi data sensor dan model robot |
| **Git & GitHub** | Version control serta dokumentasi proyek |

Webots merupakan simulator robot open source dan lintas platform yang menyediakan lingkungan untuk memodelkan, memprogram, dan menyimulasikan robot. Webots juga mendukung antarmuka dengan ROS.





2. Definisi ROS 2
[!NOTE]

Meskipun mengandung istilah Operating System, ROS 2 bukanlah OS seperti Ubuntu atau Windows.

ROS 2 adalah sebuah middleware (kumpulan pustaka perangkat lunak, protokol komunikasi, dan perangkat bantu pengembang) yang berjalan di atas sistem operasi host untuk membangun sistem
