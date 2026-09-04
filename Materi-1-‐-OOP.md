# Materi 1 - Object Oriented Programming (OOP)

Object-Oriented Programming (OOP) adalah cara mengatur kode agar lebih terstruktur dengan membagi program menjadi objek-objek. Objek-objek ini berisi data dan fungsi, memungkinkan kita untuk mengelola kompleksitas program dengan lebih mudah.

## Class dan Object

Class dan Object adalah konsep dasar dalam OOP yang penting dipahami untuk mengerti cara kerja pemrograman berorientasi objek.

Class adalah sebuah tipe data yang bersifat user-defined, seperti Struct. Class dalam OOP ibaratnya blueprint dari sebuah objek. Di dalam class, kita mendefinisikan properti (attributes) dan fungsi (methods) yang dimiliki oleh objek.

```cpp
class Car {
  public:
    // Property variabel objek
    string brand;
    string model;
    int year;

    // Method fungsi objek
    void startEngine() {
      cout << "The " << brand << " " << model << "'s engine is now running." << endl;
    }
};
```

## Attributes dan Methods

Attribute adalah variabel yang dimiliki suatu Class dan Method adalah fungsi yang dimiliki suatu Class. Attributes dan Methods di Class juga dapat disebut sebagai member dari class.

Berikut adalah contoh:

```cpp
#include <iostream>

using namespace std;

class Mobil {
public:
  string brand; // Attribute

  // Method info mobil
  void infoMobil() {
    cout << "Brand: " << brand << endl;
    cout << "Model: " << model << endl;
    cout << "Tahun: " << tahun << endl;
  }

  string model;
  int tahun;
};

int main() {
  Mobil mobil_toyota;
  mobil_toyota.brand = "Toyota";
  mobil_toyota.model = "Avanza";
  mobil_toyota.tahun = 2019;

  mobil_toyota.infoMobil();
}
```

## Access Specifier

Access Specifier mendefinisikan bagaimana member class dapat diakses di luar scope class-nya.

Ada 3 access specifier di C++, yaitu:

- **public**, dapat diakses di luar class.
- **private**, tidak dapat diakses di luar class.
- **protected**, tidak dapat diakses di luar class, tetapi dapat diakses oleh inherited class (lebih di bagian Inheritance).

```cpp
#include <iostream>

using namespace std;

class Pekerja {
public:
  string nama;
private:
  int gaji;
};

int main() {
  Pekerja pekerja1;
  pekerja1.nama = "Budi";
  pekerja1.gaji = 10000000;
  cout << pekerja1.nama << endl;
  return 0;
}
```

Kode tersebut akan menyebabkan error, dikarenakan attribute yang di-specify sebagai private diakses di luar scope Class tersebut.

## Instantiation

Object adalah instansi nyata dari class. Ketika sebuah object dibuat dari class, object memiliki data konkret dan dapat memanggil fungsi yang ada di class.

```cpp
int main() {
  // Buat objek class Car
  Car car1;

  // Isi variabel ke objek
  car1.brand = "Toyota";
  car1.model = "Corolla";
  car1.year = 2020;

  // Panggil method objek
  car1.startEngine();
  // Output: The Toyota Corolla's engine is now running.

  return 0;
}
```

## Constructor

Sebuah object dapat memiliki fungsi Constructor. Fungsi ini adalah fungsi yang digunakan untuk membuat sebuah objek sekaligus menginputkan data ke dalam objek. Penamaan fungsi constructor harus sama dengan nama dari class.

```cpp
#include <iostream>
#include <string>

using namespace std;

class Car {
  public:
    // Property variabel objek
    string brand;
    string model;
    int year;

    // Constructor saat objek dibuat
    Car(string brandInput, string modelInput, int yearInput) {
      brand = brandInput;
      model = modelInput;
      year = yearInput;
    }

    // Method fungsi objek
    void startEngine() {
      cout << "The " << brand << " " << model << "'s engine is now running." << endl;
    }
};

int main() {
  // Buat objek class Car
  Car car1("Toyota", "Corolla", 2020);

  // Panggil method objek
  car1.startEngine();
  // Output: The Toyota Corolla's engine is now running.

  return 0;
}
```

## Destructor

Berkebalikan dengan constructor, destructor adalah method di dalam class yang terpanggil saat class tersebut akan dihapus. Penamaan fungsi destructor mirip dengan constructor, hanya saja terdapat simbol (~) di depan nama dari class.

```cpp
#include <iostream>

using namespace std;

class Mahasiswa {
public:
  // Constructor cetak salam
  Mahasiswa() { cout << "Hallo!" << endl; }

  // Destructor cetak salam
  ~Mahasiswa() { cout << "Sampai jumpa!" << endl; }
};

int main() {
  Mahasiswa mhs;
  cout << "Semangat!" << endl;
}
```

Output:

```
Hallo!
Semangat!
Sampai jumpa!
```

Dari output tersebut, kita dapat melihat bahwa saat program dijalankan, hal pertama yang keluar adalah fungsi Constructor dari class Mahasiswa. Destructor dijalankan setelah fungsi print "Semangat!" dijalankan, karena fungsi Destructor tersebut berjalan saat akhir fungsi main, atau saat class yang dibuat dihancurkan.

## 4 Pilar OOP

Terdapat 4 konsep OOP yang perlu dipahami yaitu Inheritance, Polymorphism, Encapsulation, Abstraction.

### Inheritance

Inheritance adalah sifat OOP yang memungkinkan sebuah class mewarisi atribut dan metode lain dari class lain. Dengan inheritance, bisa dibuat sebuah class baru menggunakan atribut dan method dari class yang sudah ada, sekaligus menambahkan atau mengubah method dan atribut yang ada.

```cpp
// Hasil inheritance class Car
class Truck : public Car {
  public:
    // Tambahan property Truck
    int loadCapacity;

    // Method khusus Truck
    void loadCargo(int weight) {
      if (weight <= loadCapacity) {
        cout << "The truck is loaded with " << weight << " kg of cargo." << endl;
      } else {
        cout << "The load exceeds the truck's capacity!" << endl;
      }
    }
};

int main() {
  // Buat objek class Truck
  Truck truck1;
  truck1.brand = "Ford";       // Inherited from Car
  truck1.model = "F-150";      // Inherited from Car
  truck1.year = 2022;          // Inherited from Car
  truck1.loadCapacity = 3000;  // Specific to Truck

  truck1.startEngine();
  // Output: The Ford F-150's engine is now running.

  truck1.loadCargo(2500);
  // Output: The truck is loaded with 2500 kg of cargo.

  return 0;
}
```

### Polymorphism

Polymorphism adalah salah satu konsep utama dalam Object-Oriented Programming (OOP) yang memungkinkan objek dari berbagai class untuk diperlakukan sebagai objek dari class yang sama, dengan cara yang berbeda. Dalam OOP, polymorphism memungkinkan satu fungsi, metode, atau operator untuk memiliki beberapa bentuk implementasi yang berbeda, tergantung pada objek yang memanggilnya.

Polymorphism dibagi menjadi 2 yaitu *compile time* dan *run time*.

*Compile time* adalah polymorphism yang ditentukan ketika compile, yang termasuk ke *Compile time polymorphism* adalah Function Overloading dan Operator Overloading. *Run time* adalah polymorphism yang ditentukan ketika program berjalan, yang termasuk ke dalam *Run time polymorphism* adalah Function Overriding.

#### Function Overloading

Function Overloading adalah beberapa fungsi dengan nama yang sama dapat memiliki beberapa bentuk berbeda.

```cpp
#include <iostream>

using namespace std;

class MathOperation {
  public:
    // Jumlah dua integer
    int add(int a, int b) {
      return a + b;
    }

    // Jumlah dua double
    double add(double a, double b) {
      return a + b;
    }

    // Jumlah tiga integer
    int add(int a, int b, int c) {
      return a + b + c;
    }
};

int main() {
  MathOperation math;
  cout << "Addition of two integers: " << math.add(5, 3) << endl;
  // Output: 8

  cout << "Addition of two doubles: " << math.add(2.5, 3.7) << endl;
  // Output: 6.2

  cout << "Addition of three integers: " << math.add(1, 2, 3) << endl;
  // Output: 6

  return 0;
}
```

#### Function Overriding

Function overriding adalah mengganti metode dari class induk untuk memberikan implementasi yang berbeda.

```cpp
#include <iostream>

using namespace std;

class Animal {
  public:
    // Method suara default
    virtual void sound() {
      cout << "This animal makes a sound." << endl;
    }
};

class Dog : public Animal {
  public:
    // Override suara anjing
    void sound() override {
      cout << "The dog barks." << endl;
    }
};

class Cat : public Animal {
  public:
    // Override suara kucing
    void sound() override {
      cout << "The cat meows." << endl;
    }
};

int main() {
  Animal animal;
  Dog dog;
  Cat cat;

  animal.sound();
  // Output: This animal makes a sound.

  dog.sound();
  // Output: The dog barks.

  cat.sound();
  // Output: The cat meows.

  return 0;
}
```

### Encapsulation

Encapsulation adalah prinsip utama OOP yang bertujuan untuk menyembunyikan detail implementasi suatu class dan hanya mengizinkan bagian yang diperlukan untuk diakses dari luar class. Terdapat tiga access modifiers pada encapsulation yaitu:

1. **Private** → hanya dapat diakses oleh kelas itu sendiri
2. **Protected** → dapat diakses oleh kelas itu dan child class yang inherit terhadap kelas itu
3. **Public** → dapat diakses dari mana saja

### Abstraction

Abstraction adalah salah satu pilar utama dari Object-Oriented Programming (OOP) yang berfokus pada menyembunyikan detail implementasi yang kompleks dan hanya memperlihatkan fitur atau informasi yang relevan kepada pengguna.

Contohnya pada fungsi `pow()` dari `<math.h>`, ketika dipakai, kita tidak perlu mengetahui detail implementasi kompleksnya. Kita hanya perlu tahu informasi yang relevan: input dan outputnya.

## Navigasi

- Materi 1 - Object Oriented Programming (OOP)
- Materi 2 - Git dan Version Control
- Materi 3 - ROS2 Teori (Turtlesim)
- Materi 4 - ROS2 Simulasi (Gazebo/Webots)
- Materi 5 - Kinematika Omni