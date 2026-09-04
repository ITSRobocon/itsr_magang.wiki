<html><head></head><body><h1>Materi 2 - Git dan Version Control</h1>
<p>Git adalah sistem version control yang digunakan untuk melacak perubahan kode, mengelola history project, dan memungkinkan kolaborasi banyak orang dalam satu codebase tanpa saling menimpa pekerjaan.</p>
<h2>Kenapa Perlu Version Control</h2>
<p>Tanpa version control, tim yang mengerjakan kode yang sama biasanya saling kirim file lewat chat atau menyimpan banyak folder seperti <code>project_final</code>, <code>project_final_fix</code>, <code>project_final_fix2</code>. Cara ini rawan konflik dan sulit dilacak siapa mengubah apa.</p>
<p>Dengan Git, setiap perubahan tercatat sebagai commit, punya riwayat lengkap, dan setiap orang bisa bekerja di branch masing-masing tanpa mengganggu kode orang lain.</p>
<h2>Instalasi dan Konfigurasi</h2>
<p>Setelah Git terinstall, atur identitas yang akan tercatat di setiap commit.</p>
<pre><code class="language-bash">git config --global user.name "Nama Kamu"
git config --global user.email "email@kamu.com"
</code></pre>
<p>Cek konfigurasi yang sudah diset:</p>
<pre><code class="language-bash">git config --list
</code></pre>
<h2>Konsep Dasar</h2>
<ul>
<li><strong>Repository (repo)</strong> — folder project yang dilacak oleh Git.</li>
<li><strong>Commit</strong> — snapshot perubahan kode pada suatu waktu, disertai pesan penjelasan.</li>
<li><strong>Branch</strong> — cabang pengembangan terpisah dari branch utama, biasa dipakai untuk fitur baru.</li>
<li><strong>Remote</strong> — salinan repository yang tersimpan di server seperti GitHub.</li>
<li><strong>Working directory, Staging area, Repository</strong> — tiga area utama tempat perubahan file bergerak sebelum benar-benar tersimpan sebagai commit.</li>
</ul>
<h2>Alur Kerja Dasar</h2>
<h3>Membuat Repository</h3>
<pre><code class="language-bash">git init
</code></pre>
<p>Perintah ini membuat folder <code>.git</code> yang menandakan folder tersebut sudah dilacak oleh Git.</p>
<h3>Mengecek Status</h3>
<pre><code class="language-bash">git status
</code></pre>
<p>Menampilkan file mana yang berubah, belum di-staging, atau sudah siap di-commit.</p>
<h3>Menambahkan Perubahan ke Staging</h3>
<pre><code class="language-bash">git add nama_file.cpp
git add .
</code></pre>
<p><code>git add .</code> menambahkan seluruh perubahan di folder saat ini ke staging area.</p>
<h3>Membuat Commit</h3>
<pre><code class="language-bash">git commit -m "Tambah fungsi kalkulasi kecepatan motor"
</code></pre>
<p>Pesan commit sebaiknya singkat, jelas, dan menjelaskan apa yang berubah, bukan sekadar "update" atau "fix".</p>
<h3>Melihat Riwayat Commit</h3>
<pre><code class="language-bash">git log
git log --oneline
</code></pre>
<h2>Branching</h2>
<p>Branch dipakai supaya pengembangan fitur baru tidak langsung tercampur ke kode utama sebelum siap.</p>
<pre><code class="language-bash"># Buat branch baru
git branch fitur-kalman-filter

# Pindah ke branch tersebut
git checkout fitur-kalman-filter

# Buat sekaligus pindah branch
git checkout -b fitur-kalman-filter
</code></pre>
<p>Melihat daftar branch:</p>
<pre><code class="language-bash">git branch
</code></pre>
<h3>Merge</h3>
<p>Menggabungkan branch fitur ke branch utama setelah pengerjaan selesai.</p>
<pre><code class="language-bash">git checkout main
git merge fitur-kalman-filter
</code></pre>
<p>Jika ada perubahan yang bentrok di file yang sama, Git akan menandai <em>merge conflict</em> dan bagian yang bentrok harus diselesaikan manual sebelum commit merge dibuat.</p>
<h2>Bekerja dengan Remote</h2>
<h3>Clone Repository</h3>
<pre><code class="language-bash">git clone https://github.com/namaorganisasi/nama-repo.git
</code></pre>
<h3>Menghubungkan Repository Lokal ke Remote</h3>
<pre><code class="language-bash">git remote add origin https://github.com/namaorganisasi/nama-repo.git
</code></pre>
<h3>Push dan Pull</h3>
<pre><code class="language-bash"># Kirim commit lokal ke remote
git push origin main

# Ambil perubahan terbaru dari remote
git pull origin main
</code></pre>
<p><code>git fetch</code> mengambil update dari remote tanpa langsung menggabungkannya ke branch lokal, berbeda dengan <code>git pull</code> yang langsung melakukan merge.</p>
<pre><code class="language-bash">git fetch origin
</code></pre>
<h2>Alur Kolaborasi Tim</h2>
<p>Alur umum yang dipakai saat kerja tim menggunakan branch per fitur:</p>
<pre><code>main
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
</code></pre>
<p>Beberapa aturan yang biasa dipakai:</p>
<ul>
<li>Jangan langsung commit ke branch <code>main</code>, gunakan branch fitur terpisah.</li>
<li>Satu branch untuk satu fitur atau perbaikan, jangan dicampur.</li>
<li>Tulis pesan commit yang jelas agar mudah ditelusuri saat debugging.</li>
<li>Lakukan <code>git pull</code> sebelum mulai kerja agar branch lokal tidak ketinggalan.</li>
</ul>
<h2>.gitignore</h2>
<p>File <code>.gitignore</code> dipakai untuk menandai file atau folder yang tidak perlu ikut dilacak Git, misalnya file build, folder dependency, atau file konfigurasi lokal.</p>
<pre><code># Folder build
build/

# Dependency
node_modules/

# File environment
.env
</code></pre>
<h2>Perintah yang Sering Dipakai</h2>

Perintah | Fungsi
-- | --
git init | Membuat repository baru
git status | Melihat status perubahan file
git add | Menambahkan file ke staging area
git commit -m "pesan" | Menyimpan perubahan sebagai commit
git log | Melihat riwayat commit
git branch | Melihat atau membuat branch
git checkout | Berpindah branch
git merge | Menggabungkan branch
git clone | Menyalin repository dari remote
git push | Mengirim commit ke remote
git pull | Mengambil dan menggabungkan perubahan remote
git fetch | Mengambil perubahan remote tanpa merge


<h2>Navigasi</h2>
<ul>
<li>Materi 1 - Object Oriented Programming (OOP)</li>
<li>Materi 2 - Git dan Version Control</li>
<li>Materi 3 - ROS2 Teori (Turtlesim)</li>
<li>Materi 4 - ROS2 Simulasi (Gazebo/Webots)</li>
<li>Materi 5 - Kinematika Omni</li>
</ul></body></html>