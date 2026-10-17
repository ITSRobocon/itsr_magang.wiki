# Simulasi ROS 2 Humble Menggunakan Webots dan RViz dengan C++

Modul ini membahas simulasi ROS 2 Humble menggunakan Webots dan RViz secara bertahap, mulai dari komunikasi ROS, kontrol motor, pembacaan encoder, odometri, hingga visualisasi robot.

## Lingkup Praktik

- Ubuntu 22.04.
- ROS 2 Humble.
- Robot differential drive dua roda.
- Plugin driver C++.
- Odometri berdasarkan encoder.
- Visualisasi menggunakan RViz.
- Node pengirim perintah C++.

> **Status pengujian:** kode dalam modul merupakan contoh pembelajaran. Kode belum diuji build dan simulasi secara menyeluruh pada lingkungan ROS/Webots. Perbedaan versi package dan konfigurasi robot dapat memerlukan penyesuaian.

> **Prinsip urutan praktik:** setiap checkpoint build hanya menggunakan file yang sudah dibuat pada bagian sebelumnya. Node `velocity_publisher` baru ditambahkan ke CMake setelah kode node tersebut selesai dibuat.

## Daftar Isi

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
11. [Konfigurasi Build Tahap Pertama](#11-konfigurasi-build-tahap-pertama)
12. [Launch Terintegrasi](#12-launch-terintegrasi)
13. [Checkpoint Pertama: Build dan Simulasi](#13-checkpoint-pertama-build-dan-simulasi)
14. [Kendali Melalui Terminal](#14-kendali-melalui-terminal)
15. [Visualisasi di RViz](#15-visualisasi-di-rviz)
16. [Node Pengirim Perintah C++](#16-node-pengirim-perintah-c)
17. [Sensor dan Obstacle Avoidance](#17-sensor-dan-obstacle-avoidance)
18. [Troubleshooting](#18-troubleshooting)
19. [Latihan Bertahap](#19-latihan-bertahap)
20. [Batasan dan Pengembangan](#20-batasan-dan-pengembangan)
21. [Referensi](#21-referensi)
---

## 1. Tujuan Pembelajaran

Setelah menyelesaikan modul, peserta diharapkan mampu:

1. Menjelaskan fungsi ROS 2, Webots, dan RViz.
2. Membuat package C++ menggunakan `ament_cmake`.
3. Menghubungkan robot Webots dengan ROS 2.
4. Mengendalikan robot melalui `/cmd_vel`.
5. Mengubah kecepatan robot menjadi kecepatan roda.
6. Membaca encoder roda.
7. Menghasilkan odometri dan TF.
8. Menampilkan estimasi gerak robot di RViz.
9. Membuat node pengirim perintah C++.
10. Melakukan debugging secara bertahap.

### Tahapan Praktik

| Tahap | Komponen | Pengujian |
|---|---|---|
| 1 | Environment | ROS dan integrasi Webots tersedia |
| 2 | World | Robot, motor, dan encoder sesuai |
| 3 | Plugin driver | Build shared library |
| 4 | Simulasi | World dan driver terhubung |
| 5 | Kendali terminal | Robot merespons `/cmd_vel` |
| 6 | Odometri dan RViz | Model bergerak berdasarkan encoder |
| 7 | Publisher C++ | Node terpisah mengirim perintah |

> Jangan melanjutkan ke tahap berikutnya jika checkpoint sebelumnya belum berhasil.

---

## 2. Arsitektur Sistem

### 2.1 Pembagian Tugas

| Komponen | Tugas |
|---|---|
| ROS 2 | Komunikasi perintah dan data |
| Webots | Simulasi robot dan lingkungan |
| `webots_ros2_driver` | Interface robot Webots dengan ROS 2 |
| Plugin C++ | Kendali motor dan perhitungan odometri |
| `robot_state_publisher` | Transformasi berdasarkan model URDF |
| RViz | Visualisasi model dan data ROS |

Webots menjalankan simulasi fisika.

RViz menampilkan model dan data yang diterima dari ROS. RViz bukan pengganti simulator fisika.

### 2.2 Alur Sistem

```text
Terminal / node publisher C++
              |
              | /cmd_vel
              v
      Plugin driver C++
              |
              | Perintah motor
              v
       Robot di Webots
              |
              | Encoder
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

> RViz tidak otomatis mengetahui posisi robot di Webots. Pada modul ini, posisi model berasal dari odometri encoder dan TF.

---

## 3. Konsep Dasar ROS 2

| Konsep | Penggunaan |
|---|---|
| Node | Komponen program ROS |
| Topic | Jalur pertukaran pesan |
| Publisher | Mengirim pesan |
| Subscriber | Menerima pesan |
| Message | Struktur data pesan |
| Parameter | Konfigurasi node |
| Package | Organisasi kode dan konfigurasi |
| Workspace | Tempat package dibangun |
| Launch | Menjalankan beberapa komponen bersama |

Implementasi C++ menggunakan `rclcpp`.

### Topic Utama

| Topic | Fungsi |
|---|---|
| `/cmd_vel` | Perintah kecepatan |
| `/odom` | Estimasi gerakan |
| `/tf` | Transformasi dinamis |
| `/tf_static` | Transformasi statis |
| `/clock` | Waktu simulasi |
| `/robot_description` | Deskripsi model robot |

Pesan kendali:

```text
geometry_msgs/msg/Twist
```

Pesan odometri:

```text
nav_msgs/msg/Odometry
```

> `/cmd_vel` adalah perintah, bukan pengukuran. Pada contoh ini, `/odom` dihitung dari encoder, bukan dari integrasi `/cmd_vel`.

---

## 4. Persiapan Lingkungan

### 4.1 Instalasi ROS 2 Humble

Jika ROS belum terpasang, ikuti [panduan instalasi ROS 2 Humble di Ubuntu](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html).

Selesaikan konfigurasi repository dan pembaruan sistem sebelum memasang paket ROS.

Setelah repository siap:

```bash
sudo apt update
sudo apt install ros-humble-desktop ros-dev-tools
```

Aktifkan environment:

```bash
source /opt/ros/humble/setup.bash
```

### 4.2 Uji Komunikasi

Terminal pertama:

```bash
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_cpp talker
```

Terminal kedua:

```bash
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_cpp listener
```

**Checkpoint:** listener menerima pesan dari talker.

Hentikan kedua program setelah pengujian.

### 4.3 Dependency Praktik

```bash
sudo apt install \
  build-essential \
  python3-colcon-common-extensions \
  python3-rosdep \
  ros-humble-webots-ros2 \
  ros-humble-rviz2 \
  ros-humble-robot-state-publisher \
  ros-humble-tf2-ros \
  ros-humble-nav-msgs
```

Webots dapat dipasang mengikuti [panduan integrasi Webots di Ubuntu](https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Installation-Ubuntu.html).

### 4.4 Persiapan rosdep

Jika belum pernah diinisialisasi:

```bash
sudo rosdep init
```

Kemudian:

```bash
rosdep update
```

Jika rosdep sudah diinisialisasi, tidak perlu mengulangi `sudo rosdep init`.

### 4.5 Hindari Environment Workspace Lama

Gunakan terminal yang tidak memuat workspace lama yang sudah dipindahkan atau dihapus.

Jika muncul warning path lama, periksa konfigurasi shell:

```bash
grep -nE 'setup.bash|local_setup.bash' \
  ~/.bashrc ~/.profile ~/.bash_profile 2>/dev/null
```

Periksa hasilnya dan komentari hanya baris yang mengarah ke workspace yang sudah tidak digunakan.

> Jangan menghapus konfigurasi shell secara keseluruhan. Setelah memperbaiki konfigurasi, buka terminal baru.

---

## 5. Workspace dan Package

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
cd ~/webots_cpp_ws/src/webots_cpp_demo

mkdir -p src launch worlds resource urdf
```

### 5.3 Struktur Tahap Pertama

Sebelum build pertama, struktur yang disiapkan adalah:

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

> Pada tahap pertama, `velocity_publisher.cpp` belum diperlukan dan belum dicantumkan dalam CMake.

### 5.4 Mengapa Launch Menggunakan Python?

Kontrol robot menggunakan C++.

Python hanya digunakan untuk konfigurasi peluncuran Webots, driver, state publisher, dan RViz.

---

## 6. Robot Webots

### 6.1 World Dasar

Buka [tutorial dasar integrasi Webots](https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Setting-Up-Simulation-Webots-Basic.html).

Unduh world melalui tautan **Download this world file**.

Simpan sebagai:

```text
~/webots_cpp_ws/src/webots_cpp_demo/worlds/my_world.wbt
```

### 6.2 Nama Perangkat

| Komponen | Nama |
|---|---|
| Robot | `my_robot` |
| Motor kiri | `left wheel motor` |
| Motor kanan | `right wheel motor` |
| Encoder kiri yang ditambahkan | `left wheel sensor` |
| Encoder kanan yang ditambahkan | `right wheel sensor` |

Dimensi contoh:

```text
Radius roda     = 0.025 m
Jarak antarroda = 0.090 m
```

> Sesuaikan nama dan dimensi jika menggunakan robot lain.

### 6.3 Menambahkan Encoder

Pada daftar `device` joint roda kiri, tambahkan:

```text
PositionSensor {
  name "left wheel sensor"
}
```

Pada daftar `device` joint roda kanan, tambahkan:

```text
PositionSensor {
  name "right wheel sensor"
}
```

Contoh struktur perangkat kiri:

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

> Contoh tersebut hanya menunjukkan penempatan perangkat. Pertahankan properti motor dan konfigurasi joint yang sudah ada.

### 6.4 Checklist World

- [ ] Nama robot adalah `my_robot`.
- [ ] Nama kedua motor sesuai.
- [ ] Encoder berada pada joint roda yang benar.
- [ ] Nama encoder sesuai.
- [ ] World sudah disimpan.
- [ ] Konfigurasi controller eksternal pada world contoh dipertahankan.

---

## 7. Kinematika Differential Drive

### 7.1 Notasi

| Simbol | Arti |
|---|---|
| $v$ | Kecepatan maju robot |
| $\omega$ | Kecepatan putar robot |
| $r$ | Radius roda |
| $L$ | Jarak antarroda |
| $\dot{\phi}_L$ | Kecepatan sudut roda kiri |
| $\dot{\phi}_R$ | Kecepatan sudut roda kanan |

### 7.2 Perintah Motor

$$
\dot{\phi}_L = \frac{v-\omega L/2}{r}
$$

$$
\dot{\phi}_R = \frac{v+\omega L/2}{r}
$$

### 7.3 Odometri Encoder

$$
\Delta s_L = r\Delta\phi_L
$$

$$
\Delta s_R = r\Delta\phi_R
$$

$$
\Delta s = \frac{\Delta s_R+\Delta s_L}{2}
$$

$$
\Delta\theta = \frac{\Delta s_R-\Delta s_L}{L}
$$

Integrasi titik tengah:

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

> Odometri encoder adalah estimasi. Slip dan putaran roda ketika robot tertahan dapat menyebabkan perbedaan dengan gerakan sebenarnya.

---

## 8. Plugin Driver C++

Plugin diturunkan dari:

```cpp
webots_ros2_driver::PluginInterface
```

Fungsi utamanya:

- `init()`: menyiapkan perangkat dan komunikasi.
- `step()`: memperbarui motor dan odometri.

Plugin tidak memiliki `main()` karena dimuat oleh driver sebagai shared library.

### 8.1 Membuat Driver

Buat:

```text
src/robot_driver.cpp
```

Isi:

```cpp
#include <algorithm>
#include <cmath>
#include <cstdint>
#include <functional>
#include <limits>
#include <memory>
#include <stdexcept>
#include <string>
#include <unordered_map>

#include <webots/motor.h>
#include <webots/position_sensor.h>
#include <webots/robot.h>

#include "geometry_msgs/msg/transform_stamped.hpp"
#include "geometry_msgs/msg/twist.hpp"
#include "nav_msgs/msg/odometry.hpp"
#include "pluginlib/class_list_macros.hpp"
#include "rclcpp/rclcpp.hpp"
#include "tf2_ros/transform_broadcaster.h"
#include "webots_ros2_driver/PluginInterface.hpp"
#include "webots_ros2_driver/WebotsNode.hpp"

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

    if (
      left_motor_ == 0 ||
      right_motor_ == 0 ||
      left_sensor_ == 0 ||
      right_sensor_ == 0)
    {
      throw std::runtime_error(
        "Motor atau encoder tidak ditemukan. "
        "Periksa nama perangkat pada world.");
    }

    const double infinity =
      std::numeric_limits<double>::infinity();

    wb_motor_set_position(left_motor_, infinity);
    wb_motor_set_position(right_motor_, infinity);

    wb_motor_set_velocity(left_motor_, 0.0);
    wb_motor_set_velocity(right_motor_, 0.0);

    const int sampling_period =
      static_cast<int>(wb_robot_get_basic_time_step());

    if (sampling_period <= 0) {
      throw std::runtime_error(
        "Basic timestep Webots tidak valid.");
    }

    wb_position_sensor_enable(left_sensor_, sampling_period);
    wb_position_sensor_enable(right_sensor_, sampling_period);

    cmd_sub_ =
      node_->create_subscription<geometry_msgs::msg::Twist>(
        "/cmd_vel",
        rclcpp::QoS(10),
        std::bind(
          &RobotDriver::onCommand,
          this,
          std::placeholders::_1));

    odom_pub_ =
      node_->create_publisher<nav_msgs::msg::Odometry>(
        "/odom",
        rclcpp::QoS(10));

    tf_broadcaster_ =
      std::make_unique<tf2_ros::TransformBroadcaster>(node_);

    RCLCPP_INFO(
      node_->get_logger(),
      "Driver C++ siap.");
  }

  void step() override
  {
    const double sim_time = wb_robot_get_time();

    double v = command_.linear.x;
    double w = command_.angular.z;

    const double command_age =
      sim_time - last_command_time_;

    if (
      last_command_time_ < 0.0 ||
      command_age < 0.0 ||
      command_age > command_timeout_)
    {
      v = 0.0;
      w = 0.0;
    }

    double left_speed =
      (v - w * wheel_separation_ / 2.0) / wheel_radius_;

    double right_speed =
      (v + w * wheel_separation_ / 2.0) / wheel_radius_;

    const double limit = std::min(
      wb_motor_get_max_velocity(left_motor_),
      wb_motor_get_max_velocity(right_motor_));

    const double peak = std::max(
      std::abs(left_speed),
      std::abs(right_speed));

    // Skala kedua roda bersama agar rasio kecepatan terjaga.
    if (limit <= 0.0) {
      left_speed = 0.0;
      right_speed = 0.0;
    } else if (peak > limit) {
      const double scale = limit / peak;
      left_speed *= scale;
      right_speed *= scale;
    }

    wb_motor_set_velocity(left_motor_, left_speed);
    wb_motor_set_velocity(right_motor_, right_speed);

    const double left =
      wb_position_sensor_get_value(left_sensor_);

    const double right =
      wb_position_sensor_get_value(right_sensor_);

    if (
      !std::isfinite(left) ||
      !std::isfinite(right))
    {
      return;
    }

    // Sampel pertama menjadi acuan encoder dan waktu.
    if (!initialized_) {
      previous_left_ = left;
      previous_right_ = right;
      previous_time_ = sim_time;
      initialized_ = true;
      return;
    }

    const double dt = sim_time - previous_time_;

    if (dt <= 0.0) {
      previous_left_ = left;
      previous_right_ = right;
      previous_time_ = sim_time;
      return;
    }

    const double dl =
      wheel_radius_ * (left - previous_left_);

    const double dr =
      wheel_radius_ * (right - previous_right_);

    previous_left_ = left;
    previous_right_ = right;
    previous_time_ = sim_time;

    const double ds = (dr + dl) / 2.0;

    const double dtheta =
      (dr - dl) / wheel_separation_;

    x_ += ds * std::cos(yaw_ + dtheta / 2.0);
    y_ += ds * std::sin(yaw_ + dtheta / 2.0);
    yaw_ += dtheta;

    yaw_ = std::atan2(
      std::sin(yaw_),
      std::cos(yaw_));

    const rclcpp::Time stamp(
      static_cast<std::int64_t>(
        std::llround(sim_time * 1e9)),
      RCL_ROS_TIME);

    nav_msgs::msg::Odometry odom;

    odom.header.stamp = stamp;
    odom.header.frame_id = "odom";
    odom.child_frame_id = "base_link";

    odom.pose.pose.position.x = x_;
    odom.pose.pose.position.y = y_;
    odom.pose.pose.position.z = 0.0;

    odom.pose.pose.orientation.x = 0.0;
    odom.pose.pose.orientation.y = 0.0;
    odom.pose.pose.orientation.z =
      std::sin(yaw_ / 2.0);
    odom.pose.pose.orientation.w =
      std::cos(yaw_ / 2.0);

    odom.twist.twist.linear.x = ds / dt;
    odom.twist.twist.angular.z = dtheta / dt;

    odom_pub_->publish(odom);

    geometry_msgs::msg::TransformStamped transform;

    transform.header = odom.header;
    transform.child_frame_id = "base_link";

    transform.transform.translation.x = x_;
    transform.transform.translation.y = y_;
    transform.transform.translation.z = 0.0;

    transform.transform.rotation =
      odom.pose.pose.orientation;

    tf_broadcaster_->sendTransform(transform);
  }

private:
  void onCommand(
    geometry_msgs::msg::Twist::ConstSharedPtr msg)
  {
    if (
      !std::isfinite(msg->linear.x) ||
      !std::isfinite(msg->angular.z))
    {
      command_ = geometry_msgs::msg::Twist{};
      last_command_time_ = wb_robot_get_time();
      return;
    }

    command_ = *msg;
    last_command_time_ = wb_robot_get_time();
  }

  webots_ros2_driver::WebotsNode * node_{nullptr};

  WbDeviceTag left_motor_{0};
  WbDeviceTag right_motor_{0};
  WbDeviceTag left_sensor_{0};
  WbDeviceTag right_sensor_{0};

  rclcpp::Subscription<
    geometry_msgs::msg::Twist>::SharedPtr cmd_sub_;

  rclcpp::Publisher<
    nav_msgs::msg::Odometry>::SharedPtr odom_pub_;

  std::unique_ptr<
    tf2_ros::TransformBroadcaster> tf_broadcaster_;

  geometry_msgs::msg::Twist command_;

  const double wheel_radius_{0.025};
  const double wheel_separation_{0.090};
  const double command_timeout_{0.5};

  double last_command_time_{-1.0};
  double previous_left_{0.0};
  double previous_right_{0.0};
  double previous_time_{0.0};

  double x_{0.0};
  double y_{0.0};
  double yaw_{0.0};

  bool initialized_{false};
};

}  // namespace webots_cpp_demo

PLUGINLIB_EXPORT_CLASS(
  webots_cpp_demo::RobotDriver,
  webots_ros2_driver::PluginInterface)
```

### 8.2 Penjelasan Driver

- `onCommand()` menyimpan perintah terbaru.
- `step()` mengubah perintah menjadi kecepatan roda.
- Timeout menggunakan waktu simulasi.
- Encoder digunakan untuk menghitung perpindahan.
- `/odom` dan TF menggunakan timestamp dari waktu Webots.
- Posisi awal odometri adalah `(0, 0, 0)`.
- Covariance belum dimodelkan.
- Tanda encoder diasumsikan sesuai arah maju.
- Plugin tidak memanggil `wb_robot_step()` sendiri.

### 8.3 Karakter `*` yang Benar

Karakter `*` tidak boleh dihapus seluruhnya karena digunakan untuk:

```cpp
// Pointer.
webots_ros2_driver::WebotsNode * node;

// Dereference pesan.
command_ = *msg;

// Perkalian.
const double distance = radius * angle;
```

> Salin kode dari blok kode, bukan dari teks yang sudah berubah menjadi entity HTML seperti `&lt;` atau `&gt;`.

---

## 9. Registrasi Plugin

### 9.1 `plugins.xml`

Buat pada root package:

```xml
<?xml version="1.0"?>
<library path="robot_driver">
  <class
    type="webots_cpp_demo::RobotDriver"
    base_class_type="webots_ros2_driver::PluginInterface">
    <description>
      Driver differential drive C++ dengan odometri encoder.
    </description>
  </class>
</library>
```

### 9.2 `resource/driver.urdf`

```xml
<?xml version="1.0"?>
<robot name="my_robot">
  <webots>
    <plugin type="webots_cpp_demo::RobotDriver"/>
  </webots>
</robot>
```

### 9.3 Konsistensi Nama

| Lokasi | Nilai |
|---|---|
| Class C++ | `webots_cpp_demo::RobotDriver` |
| Macro export | `webots_cpp_demo::RobotDriver` |
| Class XML | `webots_cpp_demo::RobotDriver` |
| Plugin URDF | `webots_cpp_demo::RobotDriver` |
| Library CMake | `robot_driver` |
| Library path XML | `robot_driver` |

> `driver.urdf` adalah konfigurasi plugin, bukan model visual lengkap.

---

## 10. Model Visual RViz

Buat `urdf/robot.urdf`:

```xml
<?xml version="1.0"?>
<robot name="demo_visual">

  <link name="base_link">
    <visual>
      <origin xyz="0 0 0.04" rpy="0 0 0"/>
      <geometry>
        <box size="0.10 0.07 0.04"/>
      </geometry>
      <material name="blue">
        <color rgba="0.1 0.4 0.9 1.0"/>
      </material>
    </visual>
  </link>

  <link name="front_indicator">
    <visual>
      <geometry>
        <box size="0.02 0.02 0.02"/>
      </geometry>
      <material name="red">
        <color rgba="0.9 0.1 0.1 1.0"/>
      </material>
    </visual>
  </link>

  <joint name="front_indicator_joint" type="fixed">
    <parent link="base_link"/>
    <child link="front_indicator"/>
    <origin xyz="0.055 0 0.04" rpy="0 0 0"/>
  </joint>

</robot>
```

Model ini merupakan proxy visual ilustratif, bukan replika dimensi robot world.

### Struktur TF

```text
odom
└── base_link
    └── front_indicator
```

| Transformasi | Penerbit |
|---|---|
| `odom -> base_link` | Plugin C++ |
| `base_link -> front_indicator` | `robot_state_publisher` |

> Jangan menerbitkan transformasi yang sama dari dua komponen sekaligus.

Model hanya menggunakan joint fixed. Animasi roda dan `/joint_states` belum diimplementasikan.

---

## 11. Konfigurasi Build Tahap Pertama

Pada tahap ini, hanya plugin driver yang dibangun.

**Jangan menambahkan `velocity_publisher` pada CMake tahap pertama.**

### 11.1 `CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.8)
project(webots_cpp_demo)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(nav_msgs REQUIRED)
find_package(tf2_ros REQUIRED)
find_package(pluginlib REQUIRED)
find_package(webots_ros2_driver REQUIRED)

add_library(robot_driver SHARED
  src/robot_driver.cpp
)

ament_target_dependencies(robot_driver
  rclcpp
  geometry_msgs
  nav_msgs
  tf2_ros
  pluginlib
  webots_ros2_driver
)

pluginlib_export_plugin_description_file(
  webots_ros2_driver
  plugins.xml
)

install(TARGETS robot_driver
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin
)

install(DIRECTORY
  launch
  worlds
  resource
  urdf
  DESTINATION share/${PROJECT_NAME}
)

ament_export_libraries(robot_driver)

ament_package()
```

### 11.2 `package.xml`

```xml
<?xml version="1.0"?>
<package format="3">
  <name>webots_cpp_demo</name>
  <version>0.0.1</version>

  <description>
    Simulasi differential drive dengan Webots,
    odometri encoder, dan visualisasi RViz.
  </description>

  <maintainer email="student@example.com">student</maintainer>
  <license>Apache-2.0</license>

  <buildtool_depend>ament_cmake</buildtool_depend>

  <depend>rclcpp</depend>
  <depend>geometry_msgs</depend>
  <depend>nav_msgs</depend>
  <depend>tf2_ros</depend>
  <depend>pluginlib</depend>
  <depend>webots_ros2_driver</depend>

  <exec_depend>launch</exec_depend>
  <exec_depend>launch_ros</exec_depend>
  <exec_depend>ament_index_python</exec_depend>
  <exec_depend>robot_state_publisher</exec_depend>
  <exec_depend>rviz2</exec_depend>

  <export>
    <build_type>ament_cmake</build_type>
  </export>
</package>
```

Sesuaikan metadata maintainer.

---

## 12. Launch Terintegrasi

Buat `launch/simulation.launch.py`:

```python
import os

from ament_index_python.packages import get_package_share_directory

from launch import LaunchDescription
from launch.actions import EmitEvent, RegisterEventHandler
from launch.event_handlers import OnProcessExit
from launch.events import Shutdown
from launch_ros.actions import Node

from webots_ros2_driver.webots_controller import WebotsController
from webots_ros2_driver.webots_launcher import WebotsLauncher


def generate_launch_description():
    package_dir = get_package_share_directory(
        'webots_cpp_demo'
    )

    world_path = os.path.join(
        package_dir,
        'worlds',
        'my_world.wbt'
    )

    driver_path = os.path.join(
        package_dir,
        'resource',
        'driver.urdf'
    )

    visual_path = os.path.join(
        package_dir,
        'urdf',
        'robot.urdf'
    )

    with open(visual_path, 'r', encoding='utf-8') as file:
        visual_description = file.read()

    webots = WebotsLauncher(
        world=world_path,
        ros2_supervisor=True
    )

    driver = WebotsController(
        robot_name='my_robot',
        parameters=[{
            'robot_description': driver_path,
            'use_sim_time': True,
        }]
    )

    state_publisher = Node(
        package='robot_state_publisher',
        executable='robot_state_publisher',
        output='screen',
        parameters=[{
            'robot_description': visual_description,
            'use_sim_time': True,
        }]
    )

    rviz = Node(
        package='rviz2',
        executable='rviz2',
        output='screen',
        parameters=[{
            'use_sim_time': True,
        }]
    )

    shutdown_handler = RegisterEventHandler(
        OnProcessExit(
            target_action=webots,
            on_exit=[
                EmitEvent(event=Shutdown())
            ]
        )
    )

    return LaunchDescription([
        webots,
        webots._supervisor,
        driver,
        state_publisher,
        rviz,
        shutdown_handler,
    ])
```

### 12.1 Waktu Simulasi

Supervisor menerbitkan waktu simulasi pada `/clock`.

Contoh mengaktifkannya melalui:

```python
ros2_supervisor=True
```

dan memasukkannya ke launch:

```python
webots._supervisor
```

### 12.2 Perbedaan `robot_description`

| Komponen | Nilai |
|---|---|
| `WebotsController` | Path konfigurasi driver |
| `robot_state_publisher` | Isi XML model visual |

> Node publisher belum dijalankan pada launch ini. Pengujian pertama menggunakan perintah terminal.

---

## 13. Checkpoint Pertama: Build dan Simulasi

### 13.1 Pemeriksaan File

Pastikan file berikut sudah tersedia:

```text
src/robot_driver.cpp
launch/simulation.launch.py
worlds/my_world.wbt
resource/driver.urdf
urdf/robot.urdf
plugins.xml
CMakeLists.txt
package.xml
```

> `velocity_publisher.cpp` belum diperlukan.

### 13.2 Build

Gunakan terminal baru:

```bash
source /opt/ros/humble/setup.bash

cd ~/webots_cpp_ws

rosdep install \
  --from-paths src \
  --ignore-src \
  --rosdistro humble \
  -y

colcon build \
  --symlink-install \
  --packages-select webots_cpp_demo
```

**Checkpoint build:**

- [ ] Package selesai dibangun.
- [ ] Tidak ada error compiler.
- [ ] Tidak ada error linker.

Jika masih ada target `velocity_publisher` dari konfigurasi sebelumnya, gunakan CMake tahap pertama lalu konfigurasi ulang:

```bash
colcon build \
  --symlink-install \
  --packages-select webots_cpp_demo \
  --cmake-clean-cache
```

### 13.3 Menjalankan Simulasi

Hanya lanjutkan jika build berhasil:

```bash
source ~/webots_cpp_ws/install/setup.bash

ros2 launch webots_cpp_demo simulation.launch.py
```

**Checkpoint simulasi:**

- [ ] World terbuka.
- [ ] Driver terhubung dengan robot.
- [ ] Motor dan encoder ditemukan.
- [ ] RViz terbuka.
- [ ] Tidak ada error pemuatan plugin.

### 13.4 Memeriksa Topic

Terminal baru:

```bash
source /opt/ros/humble/setup.bash
source ~/webots_cpp_ws/install/setup.bash

ros2 node list
ros2 topic list -t
```

Target topic:

```text
/cmd_vel
/odom
/tf
/tf_static
/clock
/robot_description
```

`/odom` dipublikasikan setelah tersedia pembacaan encoder valid dan selisih waktu positif.

---

## 14. Kendali Melalui Terminal

Gunakan satu publisher kendali pada satu waktu.

Karena driver menggunakan timeout, kirim perintah periodik.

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

### 14.6 Uji Timeout

1. Kirim perintah maju.
2. Hentikan publisher.
3. Biarkan simulasi berjalan.
4. Amati penghentian motor setelah perintah kedaluwarsa.

> Timeout dihitung menggunakan waktu simulasi. Jika simulasi pause, umur perintah tidak bertambah.

### Checkpoint Kendali

- [ ] Robot merespons perintah maju.
- [ ] Robot merespons perintah putar.
- [ ] Robot berhenti ketika menerima perintah nol.
- [ ] Timeout bekerja ketika publisher dihentikan.

---

## 15. Visualisasi di RViz

### 15.1 Fixed Frame

Atur:

```text
Global Options
└── Fixed Frame: odom
```

### 15.2 RobotModel

Tambahkan:

```text
Add -> RobotModel
```

Gunakan sumber deskripsi topic:

```text
/robot_description
```

### 15.3 TF

Tambahkan:

```text
Add -> TF
```

Target struktur:

```text
odom
└── base_link
    └── front_indicator
```

### 15.4 Odometry

Tambahkan:

```text
Add -> Odometry
```

Pilih:

```text
/odom
```

### 15.5 Uji Visualisasi

Kirim perintah maju dan putar.

**Checkpoint:**

- [ ] Robot bergerak di Webots.
- [ ] Nilai `/odom` berubah.
- [ ] Model bergerak di RViz.
- [ ] Penanda merah menunjukkan bagian depan model.

> RViz menampilkan estimasi encoder relatif terhadap titik awal odometri. Posisi absolut awal robot di world tidak disalin ke frame `odom`.

Simpan konfigurasi RViz setelah display sesuai.

> Selesaikan checkpoint ini sebelum menambahkan node publisher C++.

---

## 16. Node Pengirim Perintah C++

Pada tahap ini, driver dan simulasi sudah diuji menggunakan terminal.

Sekarang tambahkan node C++ terpisah untuk mengirim perintah.

### 16.1 Perbedaan Plugin dan Node

| Komponen | Bentuk Build | Memiliki `main()` |
|---|---|---|
| `robot_driver` | Shared library | Tidak |
| `velocity_publisher` | Executable | Ya |

### 16.2 Membuat Kode Publisher

Buat:

```text
src/velocity_publisher.cpp
```

Isi:

```cpp
#include <chrono>
#include <cmath>
#include <functional>
#include <memory>

#include "geometry_msgs/msg/twist.hpp"
#include "rclcpp/rclcpp.hpp"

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
        rclcpp::QoS(10));

    timer_ = create_wall_timer(
      100ms,
      std::bind(
        &VelocityPublisher::publishCommand,
        this));
  }

private:
  void publishCommand()
  {
    geometry_msgs::msg::Twist command;

    const double linear =
      get_parameter("linear_speed").as_double();

    const double angular =
      get_parameter("angular_speed").as_double();

    if (
      std::isfinite(linear) &&
      std::isfinite(angular))
    {
      command.linear.x = linear;
      command.angular.z = angular;
    }

    publisher_->publish(command);
  }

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

### 16.3 Memperbarui CMake

Setelah kode publisher lengkap, tambahkan blok berikut pada `CMakeLists.txt`, sebelum `ament_package()`:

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

> Tambahkan satu kali saja. Jangan membuat target dengan nama yang sama dua kali.

### 16.4 Build Tahap Kedua

Hentikan simulasi sebelum memperbarui hasil build.

```bash
cd ~/webots_cpp_ws

source /opt/ros/humble/setup.bash

colcon build \
  --symlink-install \
  --packages-select webots_cpp_demo

source install/setup.bash
```

**Checkpoint build kedua:**

- [ ] Shared library driver berhasil dibangun.
- [ ] Executable publisher berhasil dibangun.
- [ ] Tidak ada error `undefined reference to main`.

### 16.5 Menjalankan Simulasi

Terminal pertama:

```bash
source /opt/ros/humble/setup.bash
source ~/webots_cpp_ws/install/setup.bash

ros2 launch webots_cpp_demo simulation.launch.py
```

### 16.6 Menjalankan Publisher

Terminal kedua:

```bash
source /opt/ros/humble/setup.bash
source ~/webots_cpp_ws/install/setup.bash

ros2 run webots_cpp_demo velocity_publisher \
  --ros-args \
  -p linear_speed:=0.05 \
  -p angular_speed:=0.2
```

> Pastikan publisher terminal dari bagian sebelumnya sudah dihentikan.

### 16.7 Mengubah Parameter

Terminal ketiga:

```bash
source /opt/ros/humble/setup.bash

ros2 param set /velocity_publisher linear_speed 0.0
ros2 param set /velocity_publisher angular_speed 0.0
```

Dua perintah tersebut merupakan dua pembaruan terpisah.

### 16.8 Catatan Waktu

Publisher menggunakan wall timer, sedangkan driver menggunakan waktu simulasi.

Artinya:

- Publisher mengirim berdasarkan waktu nyata.
- Timeout driver mengikuti waktu Webots.
- Jika simulasi berjalan jauh lebih cepat daripada waktu nyata, timeout dapat terpicu di antara pesan.

Untuk praktik awal, gunakan laju simulasi mendekati waktu nyata.

Pengendalian berdasarkan durasi simulasi memerlukan rancangan timer dan clock yang konsisten dengan `use_sim_time`.

### Struktur Akhir

```text
webots_cpp_demo/
├── src/
│   ├── robot_driver.cpp
│   └── velocity_publisher.cpp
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

---

## 17. Sensor dan Obstacle Avoidance

Bagian ini merupakan pengembangan lanjutan. Modul inti belum menyediakan executable obstacle avoidance.

### 17.1 Konfigurasi Sensor

Jika world memiliki `ds0` dan `ds1`, `resource/driver.urdf` dapat dikembangkan menjadi:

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

> Nama perangkat harus sesuai world. Jangan menambahkan konfigurasi perangkat yang tidak tersedia.

### 17.2 Arsitektur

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

1. Tunggu kedua sensor menerima data.
2. Validasi pengukuran.
3. Bergerak maju ketika area aman.
4. Hentikan gerak maju dan berbelok ketika rintangan dekat.
5. Kirim nol ketika data kedaluwarsa.
6. Gunakan satu sumber kontrol pada satu waktu.

Ikuti [tutorial lanjutan Webots](https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Setting-Up-Simulation-Webots-Advanced.html) untuk pengembangan berikutnya.

> Jika menambahkan node baru, buat kode lengkap terlebih dahulu, kemudian tambahkan target CMake dan lakukan build.

---

## 18. Troubleshooting

### 18.1 Urutan Diagnosis

```text
Environment
    |
    v
Package dan build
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

### 18.2 Warning Path Workspace Lama

Contoh:

```text
The path '.../install' in the environment variable
AMENT_PREFIX_PATH doesn't exist
```

Periksa konfigurasi shell:

```bash
grep -nE 'setup.bash|local_setup.bash' \
  ~/.bashrc ~/.profile ~/.bash_profile 2>/dev/null
```

Komentari referensi workspace lama yang sudah tidak digunakan, lalu buka terminal baru.

> Warning environment dan error compiler/linker merupakan hal berbeda. Baca error fatalnya secara terpisah.

### 18.3 `undefined reference to main`

Jika target yang gagal adalah `velocity_publisher`:

1. Periksa apakah masih berada pada tahap pertama.
2. Pada tahap pertama, hapus target publisher dari CMake.
3. Pada tahap kedua, pastikan `velocity_publisher.cpp` lengkap.
4. Pastikan fungsi `main()` tersedia.
5. Pastikan CMake menunjuk file yang benar.

> Jangan menambahkan `main()` ke plugin driver untuk memperbaiki error executable publisher.

### 18.4 Package Tidak Ditemukan

```bash
source /opt/ros/humble/setup.bash
source ~/webots_cpp_ws/install/setup.bash

ros2 pkg prefix webots_cpp_demo
```

Periksa hasil build dan workspace yang di-source.

### 18.5 Plugin Gagal Dimuat

Cocokkan:

```text
Class C++:
webots_cpp_demo::RobotDriver

Class XML:
webots_cpp_demo::RobotDriver

Plugin URDF:
webots_cpp_demo::RobotDriver

Library CMake:
robot_driver

Library path XML:
robot_driver
```

### 18.6 Kode Rusak Saat Disalin

Periksa apakah file mengandung:

```text
&lt;
&gt;
&amp;
```

Dalam kode C++, gunakan karakter asli:

```cpp
#include <memory>

node_->get_logger();

if (a > b && b > 0) {
  // ...
}
```

Jangan menghapus seluruh `*` karena pointer, dereference, dan perkalian memerlukannya.

### 18.7 Motor atau Encoder Tidak Ditemukan

Periksa nama:

```text
left wheel motor
right wheel motor
left wheel sensor
right wheel sensor
```

Nama joint tidak selalu sama dengan nama device.

### 18.8 Robot Tidak Bergerak

```bash
ros2 topic info /cmd_vel --verbose
ros2 topic echo /cmd_vel
```

Pastikan:

- [ ] Simulasi tidak pause.
- [ ] Driver terhubung.
- [ ] Perintah diterbitkan periodik.
- [ ] Hanya satu publisher kendali aktif.
- [ ] Motor ditemukan.
- [ ] Timeout tidak terus terpicu.

### 18.9 Robot Bergerak, RViz Diam

```bash
ros2 topic echo /odom

ros2 run tf2_ros tf2_echo odom base_link
```

Periksa:

1. Encoder memberikan nilai valid.
2. `/odom` berubah.
3. TF tersedia.
4. Fixed Frame adalah `odom`.
5. RobotModel menggunakan `/robot_description`.

### 18.10 Masalah Waktu

```bash
ros2 topic echo /clock
```

Pastikan Supervisor berjalan dan visualisasi menggunakan waktu simulasi.

### 18.11 Arah Odometri Salah

Periksa:

- Sumbu joint.
- Tanda encoder.
- Motor kiri dan kanan.
- Radius roda.
- Jarak antarroda.

> Jangan mengubah TF secara sembarang untuk menutupi kesalahan encoder atau konfigurasi joint.

### 18.12 Reset World

Contoh belum memiliki reset handler lengkap.

Untuk mengulang pengujian:

1. Hentikan publisher.
2. Hentikan launch.
3. Jalankan ulang launch.
4. Jalankan kembali publisher.

---

## 19. Latihan Bertahap

### Latihan 1: Komunikasi

- Identifikasi node.
- Identifikasi publisher dan subscriber `/cmd_vel`.
- Jelaskan perbedaan `/cmd_vel` dan `/odom`.

**Keluaran:** tabel node, topic, tipe pesan, dan fungsi.

### Latihan 2: Kendali Terminal

Uji maju, mundur, putar, melengkung, dan timeout.

**Keluaran:** dokumentasi perintah dan pengamatan.

### Latihan 3: Odometri

- Gerakkan robot lurus.
- Amati posisi dan orientasi.
- Putar di tempat.
- Bandingkan Webots dan RViz.

**Keluaran:** analisis konsistensi gerak.

### Latihan 4: Publisher C++

- Buat node lengkap.
- Tambahkan target CMake.
- Build ulang.
- Jalankan dan ubah parameter.

**Keluaran:** penjelasan alur publisher, driver, dan motor.

### Latihan 5: Model Lengkap

Kembangkan model:

```text
base_link
├── left_wheel_link
├── right_wheel_link
└── sensor_link
```

Tambahkan `/joint_states` dari encoder jika joint roda dibuat bergerak.

**Keluaran:** visualisasi joint mengikuti simulasi.

### Latihan 6: Perilaku Otomatis

- Tambahkan sensor.
- Buat node obstacle avoidance.
- Tambahkan validasi dan timeout sensor.
- Tambahkan target CMake setelah kode lengkap.

**Keluaran:** robot merespons rintangan tanpa publisher manual.

---

## 20. Batasan dan Pengembangan

Jalur inti:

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

Belum dicakup:

- Model visual identik dengan robot world.
- Animasi roda melalui `/joint_states`.
- Kalibrasi dan covariance odometri.
- Sensor fusion.
- SLAM.
- Navigasi otonom.
- Reset handler lengkap.
- Arbitrase beberapa sumber `/cmd_vel`.
- Pengendalian lintasan berbasis waktu simulasi.

### Urutan Pengembangan

1. Validasi kendali motor.
2. Validasi encoder dan odometri.
3. Lengkapi model visual.
4. Tambahkan joint state.
5. Tambahkan sensor.
6. Implementasikan obstacle avoidance.
7. Lanjutkan ke pemetaan atau navigasi.

### Prinsip Penyusunan Praktikum

- Buat kode sebelum menambahkan target build.
- Pisahkan pengujian driver dan node pengendali.
- Gunakan checkpoint yang jelas.
- Jangan meminta peserta melompati bagian untuk menyelesaikan dependency.
- Bedakan hasil yang sudah diimplementasikan dengan rencana pengembangan.
- Jangan menganggap build berhasil berarti simulasi sudah benar.

---

## 21. Referensi

1. [Webots: Simulator dan Dokumentasi](https://cyberbotics.com/#webots)
2. [Tutorial ROS 2 Humble](https://docs.ros.org/en/humble/Tutorials.html)
3. [Instalasi ROS 2 Humble di Ubuntu](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
4. [Instalasi Integrasi Webots](https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Installation-Ubuntu.html)
5. [Integrasi Robot Webots Dasar](https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Setting-Up-Simulation-Webots-Basic.html)
6. [Sensor dan Obstacle Avoidance](https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Setting-Up-Simulation-Webots-Advanced.html)
7. [URDF dan Robot State Publisher](https://docs.ros.org/en/humble/Tutorials/Intermediate/URDF/Using-URDF-with-Robot-State-Publisher.html)
8. [Panduan RViz](https://docs.ros.org/en/humble/Tutorials/Intermediate/RViz/RViz-User-Guide/RViz-User-Guide.html)
9. [Supervisor dan Waktu Simulasi](https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Simulation-Supervisor.html)