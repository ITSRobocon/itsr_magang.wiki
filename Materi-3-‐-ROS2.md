<h1>Apa itu ROS</h1>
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
<p>Publish and Subscribe adalah salah satu protokol komunikasi utama di ROS 2. Publisher hanya dapat mengirim pesan dan subscriber hanya dapat menerima pesan. Pada protokol ini, <strong>topic</strong> memegang peran penting: ketika sebuah node mengirim pesan, pesan tersebut tidak langsung dikirim ke node lain, melainkan dikirim ke topic terlebih dahulu. Node lain yang ingin menerima pesan harus melakukan subscribe ke topic tersebut.</p>
<p>Protokol Publish and Subscribe bersifat <em>many to many</em>, artinya banyak node dapat mengirim maupun menerima pesan pada satu topic yang sama secara bersamaan.</p>
<h2>Services</h2>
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


<p>Webots merupakan simulator robot open source dan lintas platform yang menyediakan lingkungan untuk memodelkan, memprogram, dan menyimulasikan robot. Webots juga mendukung antarmuka dengan ROS.</p>
<h1>Instalasi ROS 2</h1>
<h2>Persyaratan Sistem</h2>
<p><em>Bagian ini masih dalam penyusunan — akan dilengkapi dengan langkah instalasi ROS 2 Humble di WSL 2, konfigurasi environment, dan verifikasi instalasi.</em></p>
<h1>Lampiran: Contoh Konfigurasi CMakeLists.txt</h1>
<p>Contoh berikut adalah referensi struktur <code>CMakeLists.txt</code> pada package berbasis catkin (ROS 1) yang mendeklarasikan dependency, message/service, serta target build node. Untuk package ROS 2, struktur build menggunakan <code>ament_cmake</code> dan <code>colcon</code> sedikit berbeda, tetapi konsep pendeklarasian dependency dan executable-nya tetap serupa.</p>
<pre><code class="language-cmake">cmake_minimum_required(VERSION 3.0.2)
project(beginner_tutorials)

# Cari dependency catkin
find_package(catkin REQUIRED COMPONENTS
  roscpp
  rospy
  std_msgs
)

# Deklarasi package catkin
catkin_package(
  # INCLUDE_DIRS include
  # LIBRARIES beginner_tutorials
  # CATKIN_DEPENDS roscpp rospy std_msgs
  # DEPENDS system_lib
)

# Tambah folder header
include_directories(
  ${catkin_INCLUDE_DIRS}
)

# Buat executable talker
add_executable(talker src/talker.cpp)
target_link_libraries(talker ${catkin_LIBRARIES})

# Buat executable listener
add_executable(listener src/listener.cpp)
target_link_libraries(listener ${catkin_LIBRARIES})
</code></pre>
<h1>Navigasi</h1>
<ul>
<li>Materi 1 - Object Oriented Programming (OOP)</li>
<li>Materi 2 - Git dan Version Control</li>
<li>Materi 3 - Pengantar ROS 2</li>
<li>Materi 4 - ROS2 Simulasi (Gazebo/Webots)</li>
<li>Materi 5 - Kinematika Omni</li>
</ul></body></html>