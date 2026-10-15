# Simulasi ROS 2 Humble Menggunakan Webots dan RViz dengan C++

Modul ini membahas simulasi ROS 2 Humble menggunakan Webots dan RViz secara bertahap, mulai dari arsitektur sistem, kontrol motor, pembacaan encoder, perhitungan odometri, hingga visualisasi robot.

**Lingkup praktik:**

- Ubuntu 22.04.
- ROS 2 Humble.
- Robot differential drive dua roda.
- Plugin driver C++.
- Node pengirim perintah C++.
- RViz untuk menampilkan estimasi gerak robot.

> **Status pengujian:** kode merupakan contoh pembelajaran yang dikembangkan dari pola integrasi resmi. Kode belum dikompilasi atau dijalankan dalam lingkungan ROS/Webots. Model RViz sengaja disederhanakan.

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

Setelah menyelesaikan modul, peserta diharapkan mampu:

1. Menjelaskan perbedaan fungsi ROS 2, Webots, dan RViz.
2. Membuat package C++ menggunakan `ament_cmake`.
3. Menghubungkan robot Webots dengan ROS 2.
4. Menerima perintah `/cmd_vel` melalui plugin C++.
5. Mengubah kecepatan robot menjadi kecepatan motor.
6. Membaca posisi roda melalui encoder simulasi.
7. Menghasilkan odometri dan transformasi koordinat.
8. Menampilkan robot serta odometri di RViz.
9. Membuat node pengirim perintah C++.
10. Memeriksa masalah secara sistematis.

### Tahapan Pembelajaran

| Tahap | Fokus | Indikator Selesai |
|---|---|---|
| 1 | Lingkungan kerja | ROS 2 dan Webots tersedia |
| 2 | Dasar komunikasi | Memahami node, topic, publisher, dan subscriber |
| 3 | Robot Webots | World dan perangkat robot dikenali |
| 4 | Driver C++ | Robot menerima `/cmd_vel` |
| 5 | Odometri | `/odom` dan TF dipublikasikan |
| 6 | RViz | Model bergerak berdasarkan odometri |
| 7 | Node C++ | Perintah gerak dikirim melalui node terpisah |
| 8 | Pengembangan | Sensor dan perilaku otomatis |

---

## 2. Arsitektur Sistem

### 2.1 Peran Komponen

| Komponen | Peran |
|---|---|
| ROS 2 | Komunikasi perintah dan data antarkomponen |
| Webots | Simulasi lingkungan, fisika, sensor, dan aktuator |
| `webots_ros2_driver` | Interface ROS 2 dengan robot Webots |
| Plugin C++ | Kendali motor dan perhitungan odometri |
| `robot_state_publisher` | Publikasi transformasi berdasarkan model URDF |
| RViz | Visualisasi model dan data ROS |

RViz bukan simulator fisika. Robot bergerak secara fisik di Webots, sedangkan RViz menampilkan model berdasarkan data dan transformasi yang diterima.

### 2.2 Alur Praktik

```text
Terminal / node pengirim perintah C++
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

> RViz tidak otomatis mengetahui posisi robot hanya karena Webots sudah terbuka. Dalam modul ini, posisi model berasal dari TF yang dihitung berdasarkan encoder.

---

## 3. Konsep Dasar ROS 2

| Konsep | Penggunaan |
|---|---|
| Node | Komponen komunikasi ROS |
| Topic | Jalur pertukaran pesan |
| Publisher | Mengirim pesan |
| Subscriber | Menerima pesan |
| Message | Struktur data pesan |
| Parameter | Konfigurasi node |
| Package | Unit organisasi kode dan konfigurasi |
| Workspace | Direktori tempat package dibangun |
| Launch | Menjalankan beberapa komponen bersama |

Implementasi node C++ menggunakan library `rclcpp`.

### Topic Utama

| Topic | Data |
|---|---|
| `/cmd_vel` | `geometry_msgs/msg/Twist` |
| `/odom` | `nav_msgs/msg/Odometry` |
| `/tf` | Transformasi dinamis |
| `/tf_static` | Transformasi statis |
| `/clock` | Waktu simulasi |
| `/robot_description` | Deskripsi model robot |

> `/cmd_vel` merupakan perintah kecepatan. `/odom` merupakan estimasi gerakan yang dihitung dari pembacaan encoder pada contoh ini.

---

## 4. Persiapan Lingkungan

### 4.1 ROS 2 Humble

Jika ROS 2 belum terpasang, ikuti [panduan instalasi Ubuntu resmi](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html), termasuk konfigurasi repository dan pembaruan sistem.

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

Pastikan listener menerima pesan.

### 4.3 Integrasi Webots dan Dependency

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

Webots dapat dipasang secara manual. Interface juga menyediakan tawaran instalasi otomatis versi kompatibel jika Webots tidak ditemukan.

Jika terdapat beberapa instalasi, periksa:

```bash
printenv ROS2_WEBOTS_HOME
printenv WEBOTS_HOME
```

> Jangan mengarahkan variabel tersebut ke folder yang belum dipastikan benar.

### 4.4 Persiapan rosdep

Jika `rosdep` belum pernah diinisialisasi:

```bash
sudo rosdep init
```

Kemudian:

```bash
rosdep update
```

Jika konfigurasi rosdep sudah tersedia, tidak perlu mengulangi `sudo rosdep init`.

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
cd webots_cpp_demo

mkdir -p src launch worlds resource urdf
```

### 5.3 Struktur Akhir

```text
webots_cpp_ws/
└── src/
    └── webots_cpp_demo/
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

> File `velocity_publisher.cpp` dibuat pada bagian 16. CMake lengkap pada bagian 11 sudah mencantumkan file tersebut. Selesaikan pembuatan seluruh file sebelum melakukan build.

### 5.4 Mengapa Launch Masih Python?

Kode kontrol dan publisher menggunakan C++.

File Python hanya mengatur peluncuran Webots, driver, state publisher, dan RViz.

---

## 6. Robot Webots

### 6.1 Menggunakan World Resmi

Buka [tutorial dasar integrasi Webots](https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Setting-Up-Simulation-Webots-Basic.html).

Unduh world melalui tautan **Download this world file**, lalu simpan sebagai:

```text
~/webots_cpp_ws/src/webots_cpp_demo/worlds/my_world.wbt
```

### 6.2 Nama Perangkat

Contoh ini menggunakan:

| Komponen | Nama |
|---|---|
| Robot | `my_robot` |
| Motor kiri | `left wheel motor` |
| Motor kanan | `right wheel motor` |
| Encoder kiri yang ditambahkan | `left wheel sensor` |
| Encoder kanan yang ditambahkan | `right wheel sensor` |

Dimensi robot contoh:

```text
Radius roda     = 0.025 m
Jarak antarroda = 0.090 m
```

> Nama dan dimensi harus disesuaikan jika menggunakan model robot lain.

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

Contoh struktur perangkat joint kiri:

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

> Pertahankan properti motor yang sudah ada. Contoh di atas hanya memperlihatkan struktur penempatan perangkat, bukan pengganti seluruh konfigurasi joint.

Untuk joint rotasional, `PositionSensor` membaca posisi sudut dalam radian. Sensor harus diaktifkan dan pembacaan pertama tersedia setelah periode sampling pertama.

### 6.4 Checklist

- [ ] Nama robot sesuai dengan launch.
- [ ] Nama motor sesuai dengan kode.
- [ ] Encoder ditambahkan pada joint yang benar.
- [ ] Nama encoder sesuai dengan kode.
- [ ] World disimpan.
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

### 7.2 Konversi Perintah Motor

$$
\dot{\phi}_L = \frac{v-\omega L/2}{r}
$$

$$
\dot{\phi}_R = \frac{v+\omega L/2}{r}
$$

| Perintah | Respons Ideal |
|---|---|
| $v > 0,\ \omega = 0$ | Maju |
| $v < 0,\ \omega = 0$ | Mundur |
| $v = 0,\ \omega \neq 0$ | Berputar |
| $v \neq 0,\ \omega \neq 0$ | Melengkung |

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

> Odometri encoder merupakan estimasi, bukan ground truth. Putaran roda akibat slip atau saat robot tertahan dapat menghasilkan estimasi gerak yang berbeda dari gerak sebenarnya.

---

## 8. Plugin Driver C++

Plugin diturunkan dari `webots_ros2_driver::PluginInterface`.

- `init()` menyiapkan perangkat dan komunikasi.
- `step()` memperbarui motor dan odometri.
- Plugin dimuat sebagai shared library.
- Plugin tidak memiliki `main()`.
- Plugin tidak memanggil `wb_robot_step()` sendiri.

### 8.1 `src/robot_driver.cpp`

```cpp
#include <algorithm>
#include <cmath>
#include <cstdint>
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
        [this](geometry_msgs::msg::Twist::ConstSharedPtr msg)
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
          last_command_ti*e_ = wb_robot_get_time();
        *);

    odom_pub_ =
      node_->c*eate_publisher<nav_msgs::msg::Odom*try>(
        "/odom",
        rcl*pp::QoS(10));

    tf_broadcaster_*=
      std::make_unique<tf2_ros::*ransformBroadcaster>(node_);

    *CLCPP_INFO(
      node_->get_logge*(),
      "Driver C++ siap.");
  }*
  void step() override
  {
    co*st double sim_time = wb_robot_get_*ime();

    double v = command_.li*ear.x;
    double w = command_.ang*lar.z;

    const double command_a*e =
      sim_time - last_command_*ime_;

    // Timeout menggunakan *aktu simulasi.
    if (
      last*command_time_ < 0.0 ||
      comma*d_age < 0.0 ||
      command_age >*command_timeout_)
    {
      v = *.0;
      w = 0.0;
    }

    doub*e left_speed =
      (v - w * whee*_separation_ / 2.0) / wheel_radius*;

    double right_speed =
      *v + w * wheel_separation_ / 2.0) /*wheel_radius_;

    const double l*mit = std::min(
      wb_motor_get*max_velocity(left_motor_),
      w*_motor_get_max_velocity(right_moto*_));

    const double peak = std:*max(
      std::abs(left_speed),
 *    std::abs(right_speed));

    /* Skala kedua roda bersama agar ras*o kecepatan terjaga.
    if (limit*<= 0.0) {
      left_speed = 0.0;
*     right_speed = 0.0;
    } else*if (peak > limit) {
      const do*ble scale = limit / peak;
      le*t_speed *= scale;
      right_spee* *= scale;
    }

    wb_motor_set*velocity(left_motor_, left_speed);*    wb_motor_set_velocity(right_mo*or_, right_speed);

    const doub*e left =
      wb_position_sensor_*et_value(left_sensor_);

    const*double right =
      wb_position_s*nsor_get_value(right_sensor_);

  * if (
      !std::isfinite(left) |*
      !std::isfinite(right))
    *
      return;
    }

    // Sampe* pertama menjadi acuan encoder dan*waktu.
    if (!initialized_) {
  *   previous_left_ = left;
      pr*vious_right_ = right;
      previo*s_time_ = sim_time;
      initiali*ed_ = true;
      return;
    }

 *  const double dt = sim_time - pre*ious_time_;

    if (dt <= 0.0) {
*     previous_left_ = left;
      *revious_right_ = right;
      prev*ous_time_ = sim_time;
      return*
    }

    const double dl =
    * wheel_radius_ * (left - previous_*eft_);

    const double dr =
    * wheel_radius_ * (right - previous*right_);

    previous_left_ = lef*;
    previous_right_ = right;
   *previous_time_ = sim_time;

    const double ds = (dr + dl) / 2.0;

    const double dtheta =
      (dr - dl) / wheel_separation_;

    x_ += ds * std::cos(yaw_ + dtheta / 2.0);
    y_ += ds * std::sin(yaw_ + dtheta / 2.0);
    yaw_ += dtheta;

    yaw_ = std::atan2(
      std::sin(yaw_),
      std::cos(yaw_));

    const auto stamp = rclcpp::Time(
      static_cast<std::int64_t>(
        std::llround(sim_time * 1e9)),
      RCL_ROS_TIME);

    nav_msgs::msg::Odometry odom;

    odom.header.stamp = stamp.to_msg();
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

### 8.2 Penjelasan Penting

- Lambda subscriber harus ditulis lengkap:

  ```cpp
  [this](geometry_msgs::msg::Twist::ConstSharedPtr msg)
  {
    // Isi callback.
  }
  ```

- Penugasan waktu menggunakan operator `=`:

  ```cpp
  last_command_time_ = wb_robot_get_time();
  ```

- Timeout `0.5` menggunakan detik waktu simulasi.
- Timestamp odometri dan TF berasal dari waktu Webots.
- Posisi awal odometri ditetapkan pada `(0, 0, 0)`.
- Odometri dihitung dari encoder, bukan dari integrasi perintah.
- Covariance belum dimodelkan.
- Contoh mengasumsikan tanda encoder kedua roda konsisten dengan arah maju.
- Pemeriksaan `dt <= 0` bukan implementasi reset handler lengkap.

> Untuk menguji ulang setelah reset world, hentikan dan jalankan kembali launch agar state driver diinisialisasi ulang.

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
| Class pada XML | `webots_cpp_demo::RobotDriver` |
| Plugin pada URDF | `webots_cpp_demo::RobotDriver` |
| Target library CMake | `robot_driver` |
| Library path XML | `robot_driver` |

> `driver.urdf` merupakan konfigurasi driver, bukan model visual lengkap.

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

> Jangan menerbitkan `odom -> base_link` dari dua komponen sekaligus.

Karena joint model ini semuanya fixed, contoh dasar belum membutuhkan publikasi `/joint_states`.

---

## 11. Konfigurasi Build

### 11.1 `CMakeLists.txt`

Konfigurasi berikut sudah mencakup driver dan publisher pada bagian 16.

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

add_executable(velocity_publisher
  src/velocity_publisher.cpp
)

ament_target_dependencies(velocity_publisher
  rclcpp
  geometry_msgs
)

install(TARGETS robot_driver
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin
)

install(TARGETS velocity_publisher
  DESTINATION lib/${PROJECT_NAME}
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

> Jangan menambahkan target `velocity_publisher` lagi jika sudah menggunakan CMake lengkap ini.

### 11.2 `package.xml`

Gunakan manifest berikut:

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

Ganti metadata maintainer sesuai identitas pengelola package.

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

### 12.1 Supervisor dan Waktu Simulasi

`Ros2Supervisor` menerbitkan waktu simulasi pada `/clock`.

Contoh mengaktifkannya melalui:

```python
ros2_supervisor=True
```

dan memasukkannya ke launch:

```python
webots._supervisor
```

RViz dan state publisher menggunakan:

```python
'use_sim_time': True
```

### 12.2 Dua Penggunaan `robot_description`

| Komponen | Nilai |
|---|---|
| `WebotsController` | Path file konfigurasi driver |
| `robot_state_publisher` | Isi XML model visual |

> Jangan menukarkan file konfigurasi plugin dengan model visual robot.

---

## 13. Build dan Menjalankan Simulasi

> Sebelum build, buat juga `src/velocity_publisher.cpp` pada bagian 16 karena sudah dicantumkan dalam CMake.

Dari root workspace:

```bash
cd ~/webots_cpp_ws

source /opt/ros/humble/setup.bash

rosdep install \
  --from-paths src \
  --ignore-src \
  --rosdistro humble \
  -y

colcon build \
  --symlink-install \
  --packages-select webots_cpp_demo

source install/setup.bash

ros2 launch webots_cpp_demo simulation.launch.py
```

### Target Pengamatan

- [ ] World terbuka di Webots.
- [ ] Driver terhubung dengan `my_robot`.
- [ ] Motor dan encoder ditemukan.
- [ ] RViz terbuka.
- [ ] Tidak ada error pemuatan plugin.

### Memeriksa Node dan Topic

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

`/odom` mulai dipublikasikan setelah encoder memberikan sampel valid dan tersedia selisih waktu positif.

---

## 14. Mengendalikan Robot

Kirim perintah periodik karena driver menggunakan timeout.

### 14.1 Maju

```bash
ros2 topic pub --rate 10 \
  /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.1}, angular: {z: 0.0}}"
```

### 14.2 Mundur

Hentikan publisher sebelumnya, lalu:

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

### 14.6 Menguji Timeout

1. Kirim perintah maju periodik.
2. Hentikan publisher menggunakan `Ctrl+C`.
3. Biarkan simulasi tetap berjalan.
4. Amati penghentian motor setelah umur perintah melewati timeout.

> Timeout dihitung menggunakan waktu simulasi. Jika simulasi pause, waktu timeout juga tidak bertambah.

> Gunakan satu publisher kontrol pada satu waktu. Jangan menjalankan publisher terminal bersamaan dengan `velocity_publisher`.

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

### 15.5 Target Hasil

- [ ] Robot bergerak di Webots.
- [ ] Posisi `/odom` berubah.
- [ ] Model sederhana bergerak di RViz.
- [ ] Penanda merah menunjukkan bagian depan model.

> RViz menampilkan estimasi encoder relatif terhadap titik awal odometri. Posisi awal absolut robot di world Webots tidak disalin ke frame `odom`.

Simpan konfigurasi RViz setelah display sesuai.

---

## 16. Node Pengirim Perintah C++

Node ini terpisah dari plugin driver.

- Plugin mengubah perintah menjadi gerak motor.
- Publisher menghasilkan perintah kecepatan.
- Publisher memiliki `main()`.
- Publisher dijalankan menggunakan `ros2 run`.

### 16.1 `src/velocity_publisher.cpp`

```cpp
#include <chrono>
#include <cmath>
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
      [this]()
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

> Lambda timer harus menyertakan `[this]()` sebelum badan fungsi.

### 16.2 Build

Target publisher sudah tersedia pada CMake bagian 11.

```bash
cd ~/webots_cpp_ws

source /opt/ros/humble/setup.bash

colcon build \
  --symlink-install \
  --packages-select webots_cpp_demo

source install/setup.bash
```

### 16.3 Menjalankan Publisher

Ketika simulasi aktif:

```bash
ros2 run webots_cpp_demo velocity_publisher \
  --ros-args \
  -p linear_speed:=0.05 \
  -p angular_speed:=0.2
```

### 16.4 Mengubah Parameter

Pada terminal lain:

```bash
ros2 param set /velocity_publisher linear_speed 0.0
ros2 param set /velocity_publisher angular_speed 0.0
```

> Dua perubahan parameter tersebut merupakan dua operasi terpisah, bukan satu pembaruan atomik.

### 16.5 Catatan Waktu

Publisher menggunakan wall timer.

Driver menggunakan waktu simulasi untuk timeout dan odometri.

Karena itu:

- Frekuensi publisher mengikuti waktu nyata.
- Timeout mengikuti waktu Webots.
- Jika simulasi berjalan jauh lebih cepat daripada waktu nyata, timeout dapat terpicu di antara dua pesan.

Untuk pengendalian berbasis durasi simulasi, gunakan rancangan timer dan clock ROS yang konsisten dengan `use_sim_time`.

---

## 17. Sensor dan Obstacle Avoidance

Bagian ini merupakan pengembangan lanjutan. Modul inti belum menyediakan executable obstacle avoidance.

### 17.1 Konfigurasi Sensor Jarak

Jika world memiliki `ds0` dan `ds1`, konfigurasi `resource/driver.urdf` dapat dikembangkan menjadi:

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

> Nama perangkat harus sesuai dengan world. Jangan menambahkan konfigurasi perangkat yang tidak tersedia.

Sensor jarak pada tutorial menghasilkan pesan `sensor_msgs/msg/Range`, bukan `LaserScan`.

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
2. Validasi nilai pengukuran.
3. Bergerak maju ketika area depan aman.
4. Hentikan gerak maju dan berbelok ketika rintangan dekat.
5. Kirim perintah nol ketika data kedaluwarsa.
6. Jangan jalankan publisher manual bersamaan dengan node otomatis.

Gunakan [tutorial lanjutan Webots](https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Setting-Up-Simulation-Webots-Advanced.html) sebagai referensi implementasi.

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

### 18.2 Package Tidak Ditemukan

```bash
source /opt/ros/humble/setup.bash
source ~/webots_cpp_ws/install/setup.bash

ros2 pkg prefix webots_cpp_demo
```

Periksa hasil build dan workspace yang di-source.

### 18.3 Plugin Gagal Dimuat

Cocokkan:

```text
Class C++:
webots_cpp_demo::RobotDriver

Class pada plugins.xml:
webots_cpp_demo::RobotDriver

Plugin pada driver.urdf:
webots_cpp_demo::RobotDriver

Library CMake:
robot_driver

Library path XML:
robot_driver
```

### 18.4 Error Sintaks C++

Periksa bahwa file sumber tidak mengandung entity HTML:

```text
&lt;
&gt;
&amp;
```

Dalam kode C++, gunakan karakter aslinya:

```cpp
#include <memory>

node_->get_logger();

if (a > b && b > 0) {
  // ...
}
```

Jangan menghapus seluruh karakter `*` secara otomatis. Karakter tersebut juga digunakan secara sah untuk pointer, perkalian, dan dereference.

Contoh penggunaan yang benar:

```cpp
webots_ros2_driver::WebotsNode * node;
command_ = *msg;
const double distance = radius * angle;
```

### 18.5 Motor atau Encoder Tidak Ditemukan

Periksa:

```text
left wheel motor
right wheel motor
left wheel sensor
right wheel sensor
```

Nama joint tidak selalu sama dengan nama device.

### 18.6 Robot Tidak Bergerak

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
- [ ] Timeout tidak terus terpicu akibat perbedaan laju simulasi.

### 18.7 Robot Bergerak, RViz Diam

```bash
ros2 topic echo /odom
ros2 run tf2_ros tf2_echo odom base_link
```

Periksa:

1. Encoder menghasilkan nilai valid.
2. `/odom` berubah.
3. TF tersedia.
4. Fixed Frame adalah `odom`.
5. RobotModel menggunakan `/robot_description`.

### 18.8 Masalah Waktu

```bash
ros2 topic echo /clock
```

Pastikan Supervisor berjalan dan node visualisasi menggunakan waktu simulasi.

### 18.9 Arah Odometri Salah

Periksa:

- Sumbu joint.
- Tanda encoder.
- Motor kiri dan kanan.
- Radius roda.
- Jarak antarroda.

> Jangan mengubah TF secara sembarang untuk menutupi kesalahan tanda encoder atau konfigurasi joint.

### 18.10 Reset World

Contoh belum memiliki reset handler lengkap.

Untuk pengujian awal:

1. Hentikan publisher.
2. Hentikan launch.
3. Jalankan ulang launch.
4. Jalankan kembali publisher bila diperlukan.

---

## 19. Latihan Bertahap

### Latihan 1: Komunikasi

- Identifikasi node.
- Identifikasi publisher dan subscriber `/cmd_vel`.
- Jelaskan perbedaan `/cmd_vel` dan `/odom`.

**Keluaran:** tabel node, topic, tipe pesan, dan fungsi.

### Latihan 2: Kendali

Uji maju, mundur, putar, melengkung, dan timeout.

**Keluaran:** dokumentasi perintah dan pengamatan.

### Latihan 3: Odometri

- Gerakkan robot lurus.
- Amati posisi dan orientasi.
- Putar di tempat.
- Bandingkan Webots dan RViz.

**Keluaran:** analisis konsistensi arah gerak.

### Latihan 4: Publisher C++

- Jalankan `velocity_publisher`.
- Ubah parameter.
- Pastikan hanya satu sumber kontrol aktif.

**Keluaran:** penjelasan alur publisher, driver, dan motor.

### Latihan 5: Model Lengkap

Kembangkan model:

```text
base_link
├── left_wheel_link
├── right_wheel_link
└── sensor_link
```

Jika joint roda dibuat bergerak, tambahkan `/joint_states` dari encoder dengan nama joint yang sesuai URDF.

**Keluaran:** model dan state joint mengikuti simulasi.

### Latihan 6: Perilaku Otomatis

- Tambahkan sensor jarak.
- Buat node obstacle avoidance C++.
- Tambahkan validasi dan timeout sensor.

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

Urutan pengembangan yang disarankan:

1. Validasi kendali motor.
2. Validasi encoder dan odometri.
3. Lengkapi model visual.
4. Tambahkan joint state.
5. Tambahkan sensor.
6. Implementasikan obstacle avoidance.
7. Lanjutkan ke pemetaan atau navigasi.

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
10. [Referensi PositionSensor](https://cyberbot*