# Simulasi ROS 2 Humble Menggunakan Webots dan RViz dengan C++

Modul ini membahas simulasi ROS 2 Humble menggunakan Webots dan RViz secara bertahap, mulai dari arsitektur sistem, kontrol motor, pembacaan encoder, perhitungan odometri, hingga visualisasi robot.

**Lingkup praktik:**

- Ubuntu 22.04.
- ROS 2 Humble.
- Robot differential drive dua roda.
- Plugin driver C++.
- RViz untuk menampilkan estimasi gerak robot.

> **Catatan pengujian:** kode dalam modul ini merupakan contoh pembelajaran yang dikembangkan dari pola API dokumentasi resmi. Kode belum diuji melalui build dan simulasi pada perangkat pengguna. Model RViz sengaja disederhanakan.

## Daftar Isi

1. [Tujuan Pembelajaran](#1-tujuan-pembelajaran)
2. [Arsitektur Sistem](#2-arsitektur-sistem)
3. [Konsep Dasar ROS 2](#3-konsep-dasar-ros-2)
4. [Persiapan Lingkungan](#4-persiapan-lingkungan)
5. [Workspace dan Package](#5-workspace-dan-package)
6. [Robot Webots](#6-robot-webots)
7. [Kinematika Differential Drive](#7-kinematika-differential-drive)
8. [Plugin Driver C++](#8-plugin-driver-c)
9. [Registrasi Plugin](#9-registrasi-plugin)
10. [Model Visual RViz](#10-model-visual-rviz)
11. [Konfigurasi Build](#11-konfigurasi-build)
12. [Launch Terintegrasi](#12-launch-terintegrasi)
13. [Build dan Menjalankan Simulasi](#13-build-dan-menjalankan-simulasi)
14. [Mengendalikan Robot](#14-mengendalikan-robot)
15. [Visualisasi di RViz](#15-visualisasi-di-rviz)
16. [Node Pengirim Perintah C++](#16-node-pengirim-perintah-c)
17. [Sensor dan Obstacle Avoidance](#17-sensor-dan-obstacle-avoidance)
18. [Troubleshooting](#18-troubleshooting)
19. [Latihan Bertahap](#19-latihan-bertahap)
20. [Batasan dan Pengembangan](#20-batasan-dan-pengembangan)
21. [Referensi](#21-referensi)

---

## 1. Tujuan Pembelajaran

Setelah menyelesaikan modul ini, targetnya peserta mampu:

1. Menjelaskan perbedaan fungsi ROS 2, Webots, dan RViz.
2. Membuat package C++ menggunakan `ament_cmake`.
3. Menghubungkan robot Webots dengan ROS 2.
4. Menerima perintah `/cmd_vel` melalui plugin C++.
5. Mengubah kecepatan robot menjadi kecepatan motor.
6. Membaca posisi roda dari sensor simulasi.
7. Menghasilkan odometri dan transformasi koordinat.
8. Menampilkan robot serta odometri di RViz.
9. Memeriksa masalah secara sistematis.

### Tahapan Pembelajaran

| Tahap | Fokus | Indikator Selesai |
|---|---|---|
| 1 | Lingkungan kerja | ROS 2 dan Webots tersedia |
| 2 | Dasar komunikasi | Memahami node, topic, publisher, dan subscriber |
| 3 | Robot Webots | World dan perangkat robot dikenali |
| 4 | Driver C++ | Robot menerima `/cmd_vel` |
| 5 | Odometri | `/odom` dan TF dipublikasikan |
| 6 | RViz | Model bergerak berdasarkan odometri |
| 7 | Pengembangan | Sensor, perilaku otomatis, dan model lebih lengkap |

---

## 2. Arsitektur Sistem

### 2.1 Peran Setiap Komponen

#### ROS 2

ROS 2 menjadi sarana komunikasi antarkomponen.

Node dapat:

- Mengirim pesan melalui publisher.
- Menerima pesan melalui subscriber.
- Bertukar pesan pada topic tertentu.

Implementasi C++ menggunakan library `rclcpp`.

#### Webots

Webots menyediakan lingkungan untuk memodelkan, memprogram, dan menyimulasikan robot, termasuk:

- Fisika.
- Sensor.
- Aktuator.
- Lingkungan simulasi.

#### RViz

RViz merupakan visualizer 3D untuk ROS.

RViz dapat menampilkan:

- Model robot.
- TF.
- Odometri.
- Laser scan.
- Point cloud.
- Berbagai pesan ROS lainnya.

> RViz bukan pengganti simulator fisika Webots.

#### `webots_ros2_driver`

Package ini menyediakan antarmuka ROS 2 dengan Webots.

Tutorial resminya mendukung plugin Python maupun C++. Pada modul ini, implementasi driver menggunakan C++.

### 2.2 Alur Praktik

```text
Perintah dari terminal / node C++
                |
                | /cmd_vel
                v
       Plugin driver C++
                |
                | Perintah motor
                v
         Robot di Webots
                |
                | Pembacaan encoder
                v
       Perhitungan odometri
                |
                +---- /odom
                |
                +---- TF: odom -> base_link
                              |
                              v
                            RViz
```

> **Penting:** RViz tidak otomatis mengetahui posisi robot hanya karena Webots sudah terbuka. Pada contoh ini, posisi visual robot berasal dari TF yang dihitung berdasarkan encoder.

---

## 3. Konsep Dasar ROS 2

Sebelum mengikuti integrasi Webots, pahami terlebih dahulu topic, workspace, package, dan launch.

| Konsep | Penggunaan dalam Modul |
|---|---|
| Node | Proses atau komponen komunikasi ROS |
| Topic | Jalur pertukaran pesan |
| Publisher | Mengirim pesan |
| Subscriber | Menerima pesan |
| Message | Struktur data yang dipertukarkan |
| Parameter | Konfigurasi node |
| Package | Unit organisasi kode dan konfigurasi |
| Workspace | Direktori tempat package dibangun |
| Launch | Menjalankan beberapa komponen bersama |

### Topic yang Digunakan

```text
/cmd_vel : geometry_msgs/msg/Twist
/odom    : nav_msgs/msg/Odometry
/tf      : Transformasi koordinat
/clock   : Waktu simulasi
```

> `/cmd_vel` adalah perintah kecepatan, bukan hasil pengukuran gerak.

---

## 4. Persiapan Lingkungan

### 4.1 ROS 2 Humble

Jika ROS 2 belum terpasang, ikuti terlebih dahulu [panduan instalasi Ubuntu resmi](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html), termasuk konfigurasi repository.

Setelah repository ROS tersedia:

```bash
sudo apt update
sudo apt install ros-humble-desktop ros-dev-tools
```

Aktifkan environment:

```bash
source /opt/ros/humble/setup.bash
```

Instalasi desktop mencakup ROS, RViz, demo, dan tutorial.

#### Uji Komunikasi

Buka dua terminal.

**Terminal 1:**

```bash
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_cpp talker
```

**Terminal 2:**

```bash
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_py listener
```

Pastikan listener menerima pesan dari talker.

### 4.2 Integrasi Webots

Pasang package integrasi:

```bash
sudo apt install ros-humble-webots-ros2
```

Dokumentasi menyediakan:

- Instalasi Webots secara manual.
- Instalasi otomatis versi kompatibel ketika integrasi tidak menemukan Webots.

Jika terdapat beberapa instalasi, pemilihan dapat dipengaruhi oleh:

- `ROS2_WEBOTS_HOME`.
- `WEBOTS_HOME`.

> **Saran:** gunakan instalasi biner terlebih dahulu. Jangan langsung mencampur package biner dengan source dari branch pengembangan.

### 4.3 Dependency Praktik

Pasang dependency yang digunakan dalam modul:

```bash
sudo apt install \
  build-essential \
  python3-colcon-common-extensions \
  python3-rosdep \
  ros-humble-rviz2 \
  ros-humble-robot-state-publisher \
  ros-humble-tf2-ros \
  ros-humble-nav-msgs
```

---

## 5. Workspace dan Package

Package C++ menggunakan:

- `ament_cmake`.
- `pluginlib`.
- `webots_ros2_driver`.

### 5.1 Membuat Workspace

```bash
source /opt/ros/humble/setup.bash

mkdir -p ~/webots_cpp_ws/src
cd ~/webots_cpp_ws/src
```

### 5.2 Membuat Package

```bash
ros2 pkg create webots_cpp_demo \
  --build-type ament_cmake \
  --license Apache-2.0 \
  --dependencies \
  rclcpp \
  geometry_msgs \
  nav_msgs \
  tf2_ros \
  pluginlib \
  webots_ros2_driver
```

Buat direktori tambahan:

```bash
cd webots_cpp_demo

mkdir -p launch worlds resource urdf
```

### 5.3 Struktur Direktori

```text
webots_cpp_ws/
└── src/
    └── webots_cpp_demo/
        ├── src/
        │   └── robot_driver.cpp
        ├── launch/
        │   └── simulation.launch.py
        ├── worlds/
        │   └── my_world.wbt
        ├── resource/
        │   └── driver.urdf
        ├── urdf/
        │   └── robot.urdf
        ├── plugins.xml
        ├── CMakeLists.txt
        └── package.xml
```

### 5.4 Mengapa Launch Masih Python?

Kode kontrol robot tetap menggunakan C++.

File Python hanya digunakan untuk mengatur peluncuran proses, mengikuti pola launch integrasi resmi.

---

## 6. Robot Webots

### 6.1 Menggunakan World Dasar Resmi

Buka [tutorial dasar integrasi Webots](https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Setting-Up-Simulation-Webots-Basic.html).

Pada bagian penyiapan world, unduh melalui tautan **Download this world file**.

Simpan sebagai:

```text
~/webots_cpp_ws/src/webots_cpp_demo/worlds/my_world.wbt
```

World tersebut sudah menyediakan robot sederhana untuk latihan integrasi.

### 6.2 Nama Perangkat

Contoh driver menggunakan nama berikut:

```text
Robot:
  my_robot

Motor kiri:
  left wheel motor

Motor kanan:
  right wheel motor
```

Dimensi robot contoh:

```text
Radius roda          = 0.025 m
Setengah jarak roda  = 0.045 m
Jarak antarroda      = 0.090 m
```

> Nilai tersebut berlaku untuk robot contoh, bukan otomatis untuk robot buatan sendiri.

### 6.3 Menambahkan Encoder Roda

Untuk pengembangan odometri, tambahkan `PositionSensor` pada masing-masing joint roda.

Pada daftar `device` joint roda kiri, pertahankan motor yang sudah ada, lalu tambahkan:

```text
PositionSensor {
  name "left wheel sensor"
}
```

Pada joint roda kanan:

```text
PositionSensor {
  name "right wheel sensor"
}
```

Contoh bentuk daftar perangkat kiri:

```text
device [
  RotationalMotor {
    name "left wheel motor"
  }
  PositionSensor {
    name "left wheel sensor"
  }
]
```

> Jangan menghapus konfigurasi motor lain yang sudah ada.

`PositionSensor` digunakan untuk membaca posisi sudut dalam radian.

Sensor harus diaktifkan. Pembacaan pertama baru tersedia setelah periode sampling pertama.

### 6.4 Checklist World

- [ ] Nama robot sesuai dengan `robot_name` pada launch.
- [ ] Nama kedua motor sesuai dengan kode.
- [ ] Kedua encoder sudah ditambahkan.
- [ ] World sudah disimpan.
- [ ] Robot dikonfigurasi untuk koneksi controller eksternal sebagaimana world contoh.

---

## 7. Kinematika Differential Drive

Kecepatan maju dan kecepatan putar diubah menjadi kecepatan sudut motor berdasarkan radius roda dan jarak antarroda.

### 7.1 Notasi

| Simbol | Arti |
|---|---|
| $v$ | Kecepatan maju robot |
| $\omega$ | Kecepatan putar robot |
| $r$ | Radius roda |
| $L$ | Jarak antarroda |
| $\dot{\phi}_L$ | Kecepatan sudut roda kiri |
| $\dot{\phi}_R$ | Kecepatan sudut roda kanan |

### 7.2 Rumus Kontrol

Kecepatan roda kiri:

$$
\dot{\phi}_L = \frac{v-\omega L/2}{r}
$$

Kecepatan roda kanan:

$$
\dot{\phi}_R = \frac{v+\omega L/2}{r}
$$

### 7.3 Interpretasi Perintah

| Perintah | Respons Ideal |
|---|---|
| $v > 0,\ \omega = 0$ | Maju |
| $v < 0,\ \omega = 0$ | Mundur |
| $v = 0,\ \omega > 0$ | Berputar |
| $v > 0,\ \omega \neq 0$ | Bergerak melengkung |

### 7.4 Odometri Encoder

Perpindahan roda kiri:

$$
\Delta s_L = r\Delta\phi_L
$$

Perpindahan roda kanan:

$$
\Delta s_R = r\Delta\phi_R
$$

Perpindahan rata-rata:

$$
\Delta s = \frac{\Delta s_R+\Delta s_L}{2}
$$

Perubahan orientasi:

$$
\Delta\theta = \frac{\Delta s_R-\Delta s_L}{L}
$$

### 7.5 Integrasi Titik Tengah

Posisi diperbarui menggunakan pendekatan titik tengah:

$$
x_{\text{baru}} =
x+\Delta s\cos\left(\theta+\frac{\Delta\theta}{2}\right)
$$

$$
y_{\text{baru}} =
y+\Delta s\sin\left(\theta+\frac{\Delta\theta}{2}\right)
$$

$$
\theta_{\text{baru}} = \theta+\Delta\theta
$$

> Ini merupakan rancangan odometri pembelajaran. Estimasi encoder tidak sama dengan posisi ground truth. Roda dapat berputar saat robot slip atau tertahan.

---

## 8. Plugin Driver C++

Plugin mengimplementasikan `PluginInterface` dengan:

- `init()` untuk inisialisasi.
- `step()` untuk pembaruan setiap langkah simulasi.

Dalam pola plugin ini, interaksi dengan controller library Webots menggunakan C API meskipun implementasinya ditulis dalam C++.

### 8.1 Membuat File Driver

Buat:

```text
src/robot_driver.cpp
```

Driver berikut menggabungkan:

- Subscriber `/cmd_vel`.
- Kontrol motor.
- Timeout perintah.
- Pembacaan encoder.
- Publisher `/odom`.
- TF `odom -> base_link`.

```cpp
#include <algorithm>
#include <cmath>
#include <cstdint>
#include <limits>
#include <memory>
#include <stdexcept>
#include <string>
#include <unordered_map>

#include "rclcpp/rclcpp.hpp"
#include "geometry_msgs/msg/twist.hpp"
#include "geometry_msgs/msg/transform_stamped.hpp"
#include "nav_msgs/msg/odometry.hpp"
#include "tf2_ros/transform_broadcaster.h"

#include "pluginlib/class_list_macros.hpp"
#include "webots_ros2_driver/PluginInterface.hpp"
#include "webots_ros2_driver/WebotsNode.hpp"

#include <webots/motor.h>
#include <webots/position_sensor.h>
#include <webots/robot.h>

namespace webots_cpp_demo
{

class RobotDriver : public webots_ros2_driver::PluginInterface
{
public:
  void init(
    webots_ros2_driver::WebotsNode * node,
    std::unordered_map<std::string, std::string> & properties) override
  {
    (void)properties;
    node_ = node;

    left_motor_ = wb_robot_get_device("left wheel motor");
    right_motor_ = wb_robot_get_device("right wheel motor");
    left_sensor_ = wb_robot_get_device("left wheel sensor");
    right_sensor_ = wb_robot_get_device("right wheel sensor");

    if (!left_motor_ || !right_motor_ ||
        !left_sensor_ || !right_sensor_)
    {
      throw std::runtime_error(
        "Motor atau encoder tidak ditemukan. Periksa nama perangkat.");
    }

    const double infinity =
      std::numeric_limits<double>::infinity();

    wb_motor_set_position(left_motor_, infinity);
    wb_motor_set_position(right_motor_, infinity);

    wb_motor_set_velocity(left_motor_, 0.0);
    wb_motor_set_velocity(right_motor_, 0.0);

    const int period =
      static_cast<int>(wb_robot_get_basic_time_step());

    wb_position_sensor_enable(left_sensor_, period);
    wb_position_sensor_enable(right_sensor_, period);

    cmd_sub_ =
      node_->create_subscription<geometry_msgs::msg::Twist>(
        "/cmd_vel",
        rclcpp::QoS(10),
        [this](geometry_msgs::msg::Twist::ConstSharedPtr msg)
        {
          if (!std::isfinite(msg->linear.x) ||
              !std::isfinite(msg->angular.z))
          {
            return;
          }

          command_ = *msg;
          last_command_time_ * wb_robot_get_time();
        });
*    odom_pub_ =
      node_->creat*_publisher<nav_msgs::msg::Odometry*(
        "/odom",
        rclcpp:*QoS(10));

    tf_broadcaster_ =
 *    std::make_unique<tf2_ros::Tran*formBroadcaster>(node_);

    RCLC*P_INFO(
      node_->get_logger(),*      "Driver C++ siap.");
  }

  *oid step() override
  {
    const *ouble sim_time = wb_robot_get_time*);

    double v = command_.linear*x;
    double w = command_.angular*z;

    // Hentikan robot jika per*ntah sudah kedaluwarsa.
    if (si*_time - last_command_time_ > comma*d_timeout_)
    {
      v = 0.0;
 *    w = 0.0;
    }

    double lef*_speed =
      (v - w * wheel_sepa*ation_ / 2.0) / wheel_radius_;

  * double right_speed =
      (v + w** wheel_separation_ / 2.0) / wheel*radius_;

    // Skala kedua roda *ersama agar rasio kecepatannya ter*aga.
    const double limit = std:*min(
      wb_motor_get_max_veloci*y(left_motor_),
      wb_motor_get*max_velocity(right_motor_));

    *onst double peak =
      std::max(*        std::abs(left_speed),
    *   std::abs(right_speed));

    if*(limit > 0.0 && peak > limit)
    *
      const double scale = limit * peak;
      left_speed *= scale;
*     right_speed *= scale;
    }

*   wb_motor_set_velocity(left_moto*_, left_speed);
    wb_motor_set_v*locity(right_motor_, right_speed);*
    const double left =
      wb_*osition_sensor_get_value(left_sens*r_);

    const double right =
   *  wb_position_sensor_get_value(rig*t_sensor_);

    if (!std::isfinit*(left) || !std::isfinite(right))
 *  {
      return;
    }

    // Ab*ikan sampel awal karena belum ada *elisih posisi.
    if (!initialize*_)
    {
      previous_left_ = le*t;
      previous_right_ = right;
*     previous_time_ = sim_time;
  *   initialized_ = true;
      retu*n;
    }

    const double dt = si*_time - previous_time_;

    if (d* <= 0.0)
    {
      previous_left* = left;
      previous_right_ = r*ght;
      previous_time_ = sim_ti*e;
      return;
    }

    const *ouble dl =
      wheel_radius_ * (*eft - previous_left_);

    const *ouble dr =
      wheel_radius_ * (*ight - previous_right_);

    prev*ous_left_ = left;
    previous_rig*t_ = right;
    previous_time_ = s*m_time;

    const double ds = (dr*+ dl) / 2.0;
    const double dthe*a = (dr - dl) / wheel_separation_;*
    x_ += ds * std::cos(yaw_ + dt*eta / 2.0);
    y_ += ds * std::si*(yaw_ + dtheta / 2.0);
    yaw_ +=*dtheta;

    yaw_ = std::atan2(
  *   std::sin(yaw_),
      std::cos(*aw_));

    // Timestamp berasal d*ri waktu simulasi Webots.
    cons* auto stamp = rclcpp::Time(
      *tatic_cast<int64_t>(
        std::*lround(sim_time * 1e9)),
      RCL*ROS_TIME);

    nav_msgs::msg::Odo*etry odom;

    odom.header.stamp * stamp;
    odom.header.frame_id =*"odom";
    odom.child_frame_id = *base_link";

    odom.pose.pose.po*ition.x = x_;
    odom.pose.pose.p*sition.y = y_;

    odom.pose.pose*orientation.z =
      std::sin(yaw* / 2.0);

    odom.pose.pose.orien*ation.w =
      std::cos(yaw_ / 2.*);

    odom.twist.twist.linear.x * ds / dt;
    odom.twist.twist.ang*lar.z = dtheta / dt;

    odom_pub*->publish(odom);

    geometry_msg*::msg::TransformStamped transform;*
    transform.header = odom.heade*;
    transform.child_frame_id = "*ase_link";

    transform.transfor*.translation.x = x_;
    transform*transform.translation.y = y_;
    *ransform.transform.rotation =
    * odom.pose.pose.orientation;

    *f_broadcaster_->sendTransform(tran*form);
  }

private:
  webots_ros2*driver::WebotsNode * node_{nullptr*;

  WbDeviceTag left_motor_{0};
 *WbDeviceTag right_motor_{0};
  WbD*viceTag left_sensor_{0};
  WbDevic*Tag right_sensor_{0};

  rclcpp::S*bscription<
    geometry_msgs::msg*:Twist>::SharedPtr cmd_sub_;

  rc*cpp::Publisher<
    nav_msgs::msg:*Odometry>::SharedPtr odom_pub_;

 *std::unique_ptr<
    tf2_ros::Tran*formBroadcaster> tf_broadcaster_;
*  geometry_msgs::msg::Twist comman*_;

  const double wheel_radius_{0*025};
  const double wheel_separat*on_{0.090};
  const double command*timeout_{0.5};

  double last_comm*nd_time_{-1.0};
  double previous_*eft_{0.0};
  double previous_right*{0.0};
  double previous_time_{0.0*;

  double x_{0.0};
  double y_{0*0};
  double yaw_{0.0};

  bool in*tialized_{false};
};

}  // namesp*ce webots_cpp_demo

PLUGINLIB_EXPO*T_CLASS(
  webots_cpp_demo::RobotD*iver,
  webots_ros2_driver::Plugin*nterface)
```

### 8.2 Hal yang Pe*lu Dipahami

1. **Tidak ada `main(*` pada plugin.**  
   Plugin dimua* oleh driver melalui `pluginlib`.
*2. **Tidak memanggil `wb_robot_ste*()` sendiri.**  
   Pembaruan dila*ukan melalui metode `step()` yang *ipanggil integrasi.

3. **Odometri*menggunakan pembacaan encoder.**  *   Driver tidak langsung menginteg*asikan `/cmd_vel`.

4. **Timeout 0*5 detik merupakan pilihan desain.**  
   Nilai ini bukan nilai wajib *OS.

5. **Covariance belum dimodel*an.**  
   Jangan menganggap pesan*siap digunakan untuk sensor fusion*hanya karena field covariance memi*iki nilai default.

6. **Arah enco*er harus konsisten.**  
   Contoh *engasumsikan arah positif encoder *edua roda sesuai dengan arah maju *obot. Periksa kembali jika menggun*kan model lain.

---

## 9. Regist*asi Plugin

### 9.1 `plugins.xml`
*Buat file berikut pada root packag*:

```text
plugins.xml
```

Isi:

*``xml
<?xml version="1.0"?>
<libra*y path="robot_driver">
  <class
  * type="webots_cpp_demo::RobotDrive*"
    base_class_type="webots_ros2*driver::PluginInterface">
    <des*ription>
      Driver differential*drive C++ dengan odometri encoder.*    </description>
  </class>
</li*rary>
```

Nama `robot_driver` har*s sesuai dengan nama library pada *Make.

### 9.2 `resource/driver.ur*f`

Buat:

```text
resource/driver*urdf
```

Isi:

```xml
<?xml versi*n="1.0"?>
<robot name="my_robot">
* <webots>
    <plugin type="webots*cpp_demo::RobotDriver"/>
  </webot*>
</robot>
```

> File ini adalah *onfigurasi driver, bukan model vis*al lengkap. URDF minimal ini hanya*mendeklarasikan plugin tanpa link *an joint.

---

## 10. Model Visua* RViz

Untuk RViz, buat file terpi*ah:

```text
urdf/robot.urdf
```

*odel berikut hanya proxy visual se*erhana, bukan representasi dimensi*lengkap robot pada world.

```xml
*?xml version="1.0"?>
<robot name="*emo_visual">

  <link name="base_l*nk">
    <visual>
      <origin xy*="0 0 0.04" rpy="0 0 0"/>
      <g*ometry>
        <box size="0.10 0.*7 0.04"/>
      </geometry>
      *material name="blue">
        <col*r rgba="0.1 0.4 0.9 1.0"/>
      <*material>
    </visual>
  </link>
*  <link name="front_indicator">
  * <visual>
      <geometry>
       *<box size="0.02 0.02 0.02"/>
     *</geometry>
      <material name="*ed">
        <color rgba="0.9 0.1 *.1 1.0"/>
      </material>
    </*isual>
  </link>

  <joint name="f*ont_indicator_joint" type="fixed">*    <parent link="base_link"/>
   *<child link="front_indicator"/>
  * <origin xyz="0.055 0 0.04" rpy="0*0 0"/>
  </joint>

</robot>
```

#*# 10.1 Struktur TF

```text
odom
└*─ base_link
    └── front_indicato*
```

### 10.2 Pembagian Tanggung *awab

| Transformasi | Penerbit |
*---|---|
| `odom -> base_link` | P*ugin C++ |
| `base_link -> front_i*dicator` | `robot_state_publisher`*|

`robot_state_publisher` menggun*kan deskripsi URDF untuk memublika*ikan transformasi robot.

> Jangan*menerbitkan `odom -> base_link` da*i dua komponen sekaligus.

---

##*11. Konfigurasi Build

### 11.1 `C*akeLists.txt`

Ganti isi `CMakeLis*s.txt`:

```cmake
cmake_minimum_re*uired(VERSION 3.8)
project(webots_*pp_demo)

set(CMAKE_CXX_STANDARD 1*)
set(CMAKE_CXX_STANDARD_REQUIRED *N)

find_package(ament_cmake REQUI*ED)
find_package(rclcpp REQUIRED)
*ind_package(geometry_msgs REQUIRED*
find_package(nav_msgs REQUIRED)
f*nd_package(tf2_ros REQUIRED)
find_*ackage(pluginlib REQUIRED)
find_pa*kage(webots_ros2_driver REQUIRED)
*add_library(robot_driver SHARED
  *rc/robot_driver.cpp
)

ament_targe*_dependencies(robot_driver
  rclcp*
  geometry_msgs
  nav_msgs
  tf2_*os
  pluginlib
  webots_ros2_drive*
)

pluginlib_export_plugin_descri*tion_file(
  webots_ros2_driver
  *lugins.xml
)

install(TARGETS robo*_driver
  ARCHIVE DESTINATION lib
* LIBRARY DESTINATION lib
  RUNTIME*DESTINATION bin
)

install(DIRECTO*Y
  launch
  worlds
  resource
  u*df
  DESTINATION share/${PROJECT_N*ME}
)

ament_export_libraries(robo*_driver)

ament_package()
```

Kon*igurasi tersebut mencakup:

- Shar*d library driver.
- Dependency kom*ilasi.
- Ekspor plugin.
- Instalas* direktori konfigurasi.

### 11.2 *package.xml`

Pertahankan metadata*package yang sudah dibuat.

Pastik*n dependency berikut tersedia:

``*xml
<buildtool_depend>ament_cmake<*buildtool_depend>

<depend>rclcpp<*depend>
<depend>geometry_msgs</dep*nd>
<depend>nav_msgs</depend>
<dep*nd>tf2_ros</depend>
<depend>plugin*ib</depend>
<depend>webots_ros2_dr*ver</depend>

<exec_depend>launch<*exec_depend>
<exec_depend>launch_r*s</exec_depend>
<exec_depend>ament*index_python</exec_depend>
<exec_d*pend>robot_state_publisher</exec_d*pend>
<exec_depend>rviz2</exec_dep*nd>
```

Pastikan bagian export te*ap tersedia:

```xml
<export>
  <b*ild_type>ament_cmake</build_type>
*/export>
```

> Jangan menambahkan*dependency yang sama dua kali jika*sudah dibuat oleh `ros2 pkg create*.

---

## 12. Launch Terintegrasi*
Buat:

```text
launch/simulation.*aunch.py
```

Isi:

```python
impo*t os

from ament_index_python.pack*ges import get_package_share_direc*ory

from launch import LaunchDesc*iption
from launch.actions import *mitEvent, RegisterEventHandler
fro* launch.event_handlers import OnPr*cessExit
from launch.events import*Shutdown

from launch_ros.actions *mport Node

from webots_ros2_drive*.webots_launcher import WebotsLaun*her
from webots_ros2_driver.webots*controller import WebotsController*

def generate_launch_description(*:
    package_dir = get_package_sh*re_directory('webots_cpp_demo')

 *  world_path = os.path.join(
     *  package_dir, 'worlds', 'my_world*wbt'
    )

    driver_path = os.p*th.join(
        package_dir, 'res*urce', 'driver.urdf'
    )

    vi*ual_path = os.path.join(
        p*ckage_dir, 'urdf', 'robot.urdf'
  * )

    with open(visual_path, 'r'* encoding='utf-8') as file:
      * visual_description = file.read()
*    webots = WebotsLauncher(
     *  world=world_path,
        ros2_s*pervisor=True
    )

    driver = *ebotsController(
        robot_nam*='my_robot',
        parameters=[
            {
                'robot_description': driver_path,
                'use_sim_time': True,
            }
        ]
    )

    sta*e_publisher = Node(
        packag*='robot_state_publisher',
        *xecutable='robot_state_publisher',*        output='screen',
        p*rameters=[
            {
                'robot_description': visual_description,
                'use_sim_time': True,
            }
        ]
    )

    rviz = Node(
      * package='rviz2',
        executab*e='rviz2',
        output='screen'*
        parameters=[{'use_sim_time': True}]
    )

    shutdown_hand*er = RegisterEventHandler(
       *OnProcessExit(
            target_*ction=webots,
            on_exit=*EmitEvent(event=Shutdown())]
     *  )
    )

    return LaunchDescri*tion([
        webots,
        webots._supervisor,
        driver,
        state_publisher,
        rviz,
        shutdown_handler,
    ])
*``

### 12.1 Mengapa Menggunakan S*pervisor?

`Ros2Supervisor` memubl*kasikan waktu simulasi pada `/cloc*`.

Supervisor diperlukan ketika n*de lain menggunakan:

```text
use_*im_time = true
```

Launch juga ha*us memasukkan:

```python
webots._*upervisor
```

### 12.2 Perbedaan *ua `robot_description`

| Komponen*| Nilai yang Diberikan |
|---|---|*| `WebotsController` | Path konfig*rasi driver |
| `robot_state_publi*her` | Isi XML model visual |

> K*nfigurasi driver dan model visual *bot.
- [ ] RViz terbuka.
- [ ] Tidak ada pesan motor atau encoder tidak ditemukan.

### 13.2 Memeriksa Node dan Topic

Pada terminal baru:

```bash
source /opt/ros/humble/setup.bash
source ~/webots_cpp_ws/install/setup.bash

ros2 node list
ros2 topic list
```

Periksa keberadaan topic:

```text
/cmd_vel
/odom
/tf
/tf_static
/clock
/robot_description
```

> Daftar ini merupakan target rancangan modul, bukan jaminan hasil sebelum konfigurasi berhasil.

---

## 14. Mengendalikan Robot

Driver menggunakan timeout perintah. Oleh karena itu, kirim perintah secara periodik.

### 14.1 Maju

```bash
ros2 topic pub --rate 10 \
  /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.1}, angular: {z: 0.0}}"
```

### 14.2 Mundur

Hentikan publisher sebelumnya menggunakan `Ctrl+C`, lalu:

```bash
ros2 topic pub --rate 10 \
  /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: -0.1}, angular: {z: 0.0}}"
```

### 14.3 Berputar

```bash
ros2 topic pub --rate 10 \
  /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.0}, angular: {z: 0.5}}"
```

### 14.4 Melengkung

```bash
ros2 topic pub --rate 10 \
  /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.1}, angular: {z: 0.5}}"
```

### 14.5 Berhenti

Hentikan publisher gerak, kemudian:

```bash
ros2 topic pub --once \
  /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.0}, angular: {z: 0.0}}"
```

> Jalankan satu publisher kontrol saja selama pengujian. Ini menghindari perintah yang saling bergantian dari beberapa sumber.

---

## 15. Visualisasi di RViz

RViz menyediakan display:

- RobotModel.
- TF.
- Odometry.

Tambahkan display melalui tombol **Add**. Periksa status masing-masing display untuk membantu diagnosis.

### 15.1 Mengatur Fixed Frame

Pada:

```text
Global Options
└── Fixed Frame
```

Isi:

```text
odom
```

### 15.2 Menambahkan RobotModel

Pilih:

```text
Add -> RobotModel
```

Gunakan sumber deskripsi topic:

```text
/robot_description
```

### 15.3 Menambahkan TF

Pilih:

```text
Add -> TF
```

Target struktur:

```text
odom
└── base_link
    └── front_indicator
```

### 15.4 Menambahkan Odometry

Pilih:

```text
Add -> Odometry
```

Gunakan topic:

```text
/odom
```

### 15.5 Menguji Gerak

Kirim perintah maju.

Target hasil:

- [ ] Robot bergerak di Webots.
- [ ] Nilai posisi `/odom` berubah.
- [ ] Model sederhana bergerak di RViz.
- [ ] Penanda merah menunjukkan sisi depan model.

> **Batas interpretasi:** RViz menampilkan estimasi encoder relatif terhadap titik awal odometri, bukan posisi absolut world Webots. Posisi awal world tidak otomatis disalin ke frame `odom`.

### 15.6 Menyimpan Konfigurasi

Simpan konfigurasi RViz melalui menu penyimpanan konfigurasi agar display tidak perlu diatur ulang.

Konfigurasi mencakup display, properti, dan pengaturan visualisasi.

---

## 16. Node Pengirim Perintah C++

Plugin sebelumnya sudah menggunakan C++.

Bagian ini menambahkan node C++ terpisah untuk menghasilkan perintah gerak.

### 16.1 Membuat Publisher

Buat:

```text
src/velocity_publisher.cpp
```

Isi:

```cpp
#include <chrono>
#include <memory>

#include "rclcpp/rclcpp.hpp"
#include "geometry_msgs/msg/twist.hpp"

using namespace std::chrono_literals;

class VelocityPublisher : public rclcpp::Node
{
public:
  VelocityPublisher()
  : Node("velocity_publisher")
  {
    declare_parameter<double>("linear_speed", 0.05);
    declare_parameter<double>("angular_speed", 0.0);

    publisher_ =
      create_publisher<geometry_msgs::msg::Twist>(
        "/cmd_vel",
        10);

    timer_ = create_wall_timer(
      100ms,
      
      {
        geometry_msgs::msg::Twist command;

        command.linear.x =
          get_parameter("linear_speed").as_double();

        command.angular.z =
          get_parameter("angular_speed").as_double();

        publisher_->publish(command);
      });
  }

private:
  rclcpp::Publisher<
    geometry_msgs::msg::Twist>::SharedPtr publisher_;

  rclcpp::TimerBase::SharedPtr timer_;
};

int main(int argc, char ** argv)
{
  rclcpp::init(argc, argv);

  rclcpp::spin(
    std::make_shared<VelocityPublisher>());

  rclcpp::shutdown();
  return 0;
}
```

### 16.2 Menambahkan Target CMake

Tambahkan pada `CMakeLists.txt` sebelum `ament_package()`:

```cmake
add_executable(velocity_publisher
  src/velocity_publisher.cpp
)

ament_target_dependencies(velocity_publisher
  rclcpp
  geometry_msgs
)

install(TARGETS velocity_publisher
  DESTINATION lib/${PROJECT_NAME}
)
```

### 16.3 Build Ulang

```bash
cd ~/webots_cpp_ws

colcon build --symlink-install

source install/setup.bash
```

### 16.4 Menjalankan Publisher

Jalankan ketika simulasi aktif:

```bash
ros2 run webots_cpp_demo velocity_publisher \
  --ros-args \
  -p linear_speed:=0.05 \
  -p angular_speed:=0.2
```

> **Catatan desain:** node ini menggunakan wall timer untuk mengirim perintah periodik. Node belum merupakan pengendali lintasan berbasis waktu simulasi. Untuk latihan gerak berdasarkan durasi simulasi, gunakan clock ROS dan `use_sim_time` secara konsisten.

---

## 17. Sensor dan Obstacle Avoidance

Pengembangan berikutnya menggunakan sensor jarak dan node terpisah untuk menghasilkan perintah penghindaran rintangan.

Nama perangkat pada konfigurasi harus cocok dengan nama sensor Webots.

### 17.1 Konfigurasi Sensor

Contoh konfigurasi driver untuk sensor world resmi:

```xml
<?xml version="1.0"?>
<robot name="my_robot">
  <webots>

    <device reference="ds0" type="DistanceSensor">
      <ros>
        <topicName>/left_sensor</topicName>
        <alwaysOn>true</alwaysOn>
      </ros>
    </device>

    <device reference="ds1" type="DistanceSensor">
      <ros>
        <topicName>/right_sensor</topicName>
        <alwaysOn>true</alwaysOn>
      </ros>
    </device>

    <plugin type="webots_cpp_demo::RobotDriver"/>

  </webots>
</robot>
```

> Pastikan `ds0` dan `ds1` benar-benar tersedia sebelum menggunakan konfigurasi tersebut.

### 17.2 Arsitektur Pengembangan

```text
Sensor Webots
     |
     +---- /left_sensor
     |
     +---- /right_sensor
                  |
                  v
        Node obstacle avoidance C++
                  |
                  v
              /cmd_vel
                  |
                  v
             Driver motor
```

### 17.3 Rancangan Perilaku

Rancangan yang disarankan:

1. Jangan bergerak sebelum kedua sensor menerima data.
2. Validasi nilai pengukuran.
3. Jika area depan aman, bergerak maju.
4. Jika rintangan dekat, hentikan gerak maju dan berbelok.
5. Jika data sensor kedaluwarsa, kirim kecepatan nol.
6. Jangan jalankan publisher manual bersamaan dengan node otomatis.

Untuk implementasi lanjutan, gunakan https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Setting-Up-Simulation-Webots-Advanced.html.

---

## 18. Troubleshooting

Gunakan urutan diagnosis berikut:

```text
Environment
    |
    v
Package
    |
    v
Launch
    |
    v
Koneksi robot
    |
    v
Perangkat
    |
    v
Topic kontrol
    |
    v
Odometri
    |
    v
TF dan RViz
```

### 18.1 Package Tidak Ditemukan

Periksa:

```bash
source /opt/ros/humble/setup.bash
source ~/webots_cpp_ws/install/setup.bash

ros2 pkg prefix webots_cpp_demo
```

Jika belum ditemukan:

- Periksa hasil build.
- Periksa lokasi workspace yang di-source.
- Pastikan package berada dalam direktori `src`.

### 18.2 Plugin Gagal Dimuat

Cocokkan nama class:

```text
C++:
webots_cpp_demo::RobotDriver

plugins.xml:
webots_cpp_demo::RobotDriver

driver.urdf:
webots_cpp_demo::RobotDriver
```

Periksa nama library:

```text
Library CMake:
robot_driver

Library plugins.xml:
robot_driver
```

### 18.3 Motor atau Encoder Tidak Ditemukan

Periksa ejaan nama perangkat:

```text
left wheel motor
right wheel motor
left wheel sensor
right wheel sensor
```

> Jangan menyamakan nama joint dengan nama device.

### 18.4 Robot Tidak Bergerak

Periksa topic:

```bash
ros2 topic info /cmd_vel --verbose
ros2 topic echo /cmd_vel
```

Kemudian pastikan:

- [ ] Simulasi tidak sedang pause.
- [ ] Driver terhubung.
- [ ] Perintah dikirim periodik.
- [ ] Tidak ada publisher lain yang mengirim nol.
- [ ] Motor berhasil dikenali.

### 18.5 Robot Bergerak, RViz Diam

Periksa:

```bash
ros2 topic echo /odom
```

Periksa TF:

```bash
ros2 run tf2_ros tf2_echo odom base_link
```

Lanjutkan pemeriksaan:

1. Apakah posisi encoder berubah?
2. Apakah `/odom` berubah?
3. Apakah TF tersedia?
4. Apakah Fixed Frame RViz menggunakan `odom`?
5. Apakah RobotModel membaca `/robot_description`?

### 18.6 Masalah Waktu atau TF

Periksa:

```bash
ros2 topic echo /clock
```

Pastikan:

- Supervisor berjalan.
- Node visualisasi menggunakan waktu simulasi.

### 18.7 Arah Odometri Salah

Untuk model selain robot contoh, periksa:

- Arah sumbu joint.
- Tanda encoder.
- Apakah motor kiri dan kanan tertukar.
- Radius roda.
- Jarak antarroda.

> Jangan memperbaiki arah visual dengan sembarang mengubah TF jika penyebabnya ada pada tanda encoder atau konfigurasi joint.

### 18.8 Setelah Reset Simulasi

Untuk tahap awal:

1. Tutup launch.
2. Jalankan kembali simulasi.
3. Pastikan state odometri dan koneksi diinisialisasi ulang.

> Contoh ini belum menyertakan reset handler maupun pemulihan state odometri otomatis.

---

## 19. Latihan Bertahap

### Latihan 1: Memahami Komunikasi

1. Jalankan simulasi.
2. Periksa node dan topic.
3. Temukan publisher serta subscriber `/cmd_vel`.
4. Jelaskan perbedaan `/cmd_vel` dan `/odom`.

**Keluaran:** tabel node, topic, tipe pesan, dan fungsi.

### Latihan 2: Kontrol Dasar

Uji:

- Maju.
- Mundur.
- Putar.
- Gerak melengkung.
- Berhenti karena timeout.

**Keluaran:** dokumentasi perintah dan pengamatan.

### Latihan 3: Validasi Odometri

1. Gerakkan robot lurus.
2. Amati perubahan posisi `x`, `y`, dan orientasi.
3. Putar robot di tempat.
4. Bandingkan gerak Webots dengan estimasi RViz.

**Keluaran:** analisis konsistensi arah gerak.

### Latihan 4: Node Kontrol C++

1. Jalankan `velocity_publisher`.
2. Ubah parameter kecepatan.
3. Pastikan hanya satu sumber kontrol aktif.

**Keluaran:** penjelasan alur publisher, driver, dan motor.

### Latihan 5: Model Visual Lengkap

Kembangkan URDF menjadi:

```text
base_link
├── left_wheel_link
├── right_wheel_link
└── sensor_link
```

Jika joint roda dibuat bergerak, tambahkan publikasi `/joint_states` dari encoder agar visualisasi roda mengikuti hasil pengukuran.

**Keluaran:** model visual dengan state joint yang mengikuti simulasi.

### Latihan 6: Perilaku Otomatis

1. Tambahkan sensor jarak.
2. Buat node obstacle avoidance C++.
3. Tambahkan validasi data.
4. Tambahkan timeout sensor.

**Keluaran:** robot menghindari rintangan tanpa publisher manual.

---

## 20. Batasan dan Pengembangan

Contoh inti merancang jalur:

```text
Perintah ROS
    |
    v
Driver C++
    |
    v
Motor Webots
    |
    v
Encoder
    |
    v
Odometri dan TF
    |
    v
RViz
```

Namun, contoh belum mencakup:

- Model visual yang identik dengan robot simulasi.
- Animasi roda melalui `/joint_states`.
- Kalibrasi dan covariance odometri.
- Sensor fusion.
- SLAM.
- Navigasi otonom.
- Pemulihan setelah reset.
- Arbitrase beberapa sumber `/cmd_vel`.

### Urutan Pengembangan yang Disarankan

1. Selesaikan kontrol motor.
2. Validasi odometri.
3. Lengkapi model visual.
4. Tambahkan sensor.
5. Implementasikan obstacle avoidance.
6. Lanjutkan ke pemetaan atau navigasi.

---

## 21. Referensi

1. [Webots: Simulator dan Dokumentasi](https://cyberbotics.com/#webots)
2. https://docs.ros.org/en/humble/Tutorials.html
3. https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html
4. https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Installation-Ubuntu.html
5. https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Setting-Up-Simulation-Webots-Basic.html
6. https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Setting-Up-Simulation-Webots-Advanced.html
7. https://docs.ros.org/en/humble/Tutorials/Intermediate/URDF/Using-URDF-with-Robot-State-Publisher.html
8. https://docs.ros.org/en/humble/Tutorials/Intermediate/RViz/RViz-User-Guide/RViz-User-Guide.html
9. https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Simulation-Supervisor.html
````*