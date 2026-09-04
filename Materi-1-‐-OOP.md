Object-Oriented Programming (OOP) adalah sebuah konsep pemrograman yang berorientasi pada object, fungsi, data, dan pengolahan data yang dibungkus dalam suatu class dan object. Tujuan OOP adalah untuk mengikat data dan fungsi yang mengolah data tersebut sehingga bagian lain dari program tidak dapat mengakses data tersebut kecuali lewat fungsinya.

Terdapat enam konsep penting pada OOP:

1. Class
2. Object
3. Encapsulation
4. Abstraction
5. Polymorphism
6. Inheritance

# Class dan Object

<img src="https://github.com/ITSRobocon/itsr_magang/blob/main/Materi-1/ClassObject.png?raw=true" width="500">

Class merupakan tipe data yang ditentukan oleh pengguna (user-defined), yang di dalamnya terkandung data member (attributes) dan fungsi member (methods). Class berfungsi sebagai blueprint untuk membentuk suatu object.

```cpp
class Mahasiswa {
  public:
    // Data member class
    string nama;
    char nrp[10];
    string jurusan;

    // Fungsi member salam
    void salam() {
      cout << "Halo " << nama << endl;
    }
};
```

Jika ingin membuat object, pendefinisiannya sama dengan pendefinisian variabel biasa, yaitu menulis tipe data (nama class) diikuti nama variabelnya.

```cpp
// ClassName ObjectName
Mahasiswa mhs1;
```

Untuk mengakses data pada suatu object, gunakan format `namaObject.namaData`.

```cpp
int main() {
  // Buat objek dari class
  Mahasiswa mhs1;

  // Isi data lewat objek
  mhs1.nama = "Yohanes";
  cout << "Nama mhs1 adalah " << mhs1.nama << endl;

  return 0;
}
```

# Access Specifier

Access Specifier mendefinisikan bagaimana member class dapat diakses di luar scope class-nya. Ada 3 access specifier di C++, yaitu:

- **Public** — member yang bisa diakses dari luar class.
- **Private** — member yang tidak bisa diakses dari luar class.
- **Protected** — member yang tidak bisa diakses di luar class, tetapi bisa diakses di inherited class (penurunan class).

```cpp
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

Kode di atas akan menyebabkan error, karena attribute yang di-specify sebagai private diakses di luar scope class tersebut.

# Constructor

Constructor adalah sebuah fungsi yang akan dipanggil ketika sebuah object didefinisikan. Constructor dapat digunakan untuk menginputkan data ke dalam object ketika object pertama kali dibuat. Penamaan fungsi constructor harus sama dengan nama dari class tersebut.

```cpp
class Mahasiswa {
  public:
    string nama;
    char nrp[10];
    string jurusan;

    // Constructor isi data awal
    Mahasiswa(string nama1, string jurusan1) {
      nama = nama1;
      jurusan = jurusan1;
      cout << "constructor dipanggil..." << endl;
    }

    // Fungsi member salam
    void salam() {
      cout << "Halo " << nama << " selamat datang di jurusan " << jurusan << endl;
    }
};
```

Jika class memiliki fungsi constructor, pendefinisian object dari class tersebut harus menginputkan variabel sesuai dengan parameter di fungsi constructor.

```cpp
int main() {
  // Init objek sekaligus constructor
  Mahasiswa mhs1("Agus", "Teknik Peternakan");

  // Panggil fungsi salam
  mhs1.salam();

  return 0;
}
```

# Destructor

Berkebalikan dengan constructor, destructor adalah method di dalam class yang terpanggil saat object dari class tersebut akan dihapus. Penamaan fungsi destructor mirip dengan constructor, hanya saja terdapat simbol (~) di depan nama dari class.

```cpp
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

Constructor selalu dipanggil lebih dulu saat object dibuat, sedangkan destructor baru dijalankan saat akhir fungsi `main`, atau saat object tersebut dihancurkan.

# Inheritance

<img src="https://github.com/ITSRobocon/itsr_magang/blob/main/Materi-1/Inheritance.png?raw=true" width="300">

Inheritance atau penurunan adalah kemampuan sebuah class (base class) untuk menurunkan properti dan sifat yang dimilikinya ke dalam class lain (sub class). Inheritance berguna untuk mengurangi risiko error ketika ingin membuat class baru yang karakternya kurang lebih sama dengan class yang sudah ada.

Syntax dasarnya:

```cpp
class merkMobil {
  public:
    string merk;
};

// class <derived_class_name> : <access-specifier> <base_class_name>
class honda : public merkMobil {
  public:
    int ban;
};
```

## Jenis Penurunan

Terdapat tiga mode untuk menurunkan suatu class:

1. **Public Mode** — setiap member public dari base class akan menjadi public di subclass, dan protected member dari base class akan tetap menjadi protected member di sub class.
2. **Protected Mode** — public member dan protected member dari base class akan menjadi protected di sub class.
3. **Private Mode** — mode default jika access specifier penurunan tidak ditulis. Public member dan protected member dari base class akan menjadi private di sub class.

```cpp
class A {
  public:
    int x;
  protected:
    int y;
  private:
    int z;
};

// x jadi public, y jadi protected, z tidak bisa diakses
class B : public A {
};

// x jadi protected, y jadi protected, z tidak bisa diakses
class C : protected A {
};

// x jadi private, y jadi private, z tidak bisa diakses
class D : private A {
};
```

Contoh penggunaan inheritance:

```cpp
#include <bits/stdc++.h>
#include <string>

using namespace std;

class merkMobil {
  public:
    string merk;

    // Cetak nama merk
    void cetak_merk() {
      cout << "Merk: " << merk << endl;
    }
};

// class <derived_class_name> : <access-specifier> <base_class_name>
class honda : public merkMobil {
  public:
    int ban;

    // Cetak jumlah ban
    void cetak_ban() {
      cetak_merk();
      cout << "ban: " << ban << endl;
    }
};

int main() {
  honda jazz;
  jazz.merk = "jazz";
  jazz.ban = 4;
  jazz.cetak_ban();

  return 0;
}
```

# Polymorphism

<img src="https://github.com/ITSRobocon/itsr_magang/blob/main/Materi-1/Polymorphism.png?raw=true" width="300">

Polymorphism berarti memiliki banyak bentuk. Sifat ini terjadi ketika terdapat banyak class yang berkaitan dengan class lain karena inheritance. Inheritance memungkinkan kita menurunkan atribut dan sifat dari suatu class ke class lain, sedangkan polymorphism menggunakan sifat tersebut untuk menyelesaikan tugas yang berbeda dengan cara yang berbeda pula.

<img src="https://github.com/ITSRobocon/itsr_magang/blob/main/Materi-1/Polymorphism2.png?raw=true" width="600">


Terdapat dua jenis polymorphism:

- **Compile time polymorphism** — terdiri dari dua metode, yaitu function overloading dan operator overloading.
- **Run time polymorphism** — terdiri dari satu metode, yaitu virtual functions.

## Function Overloading

Function Overloading adalah beberapa fungsi dengan nama yang sama tetapi memiliki parameter berbeda.

```cpp
#include <bits/stdc++.h>

using namespace std;

class Geeks {
  public:
    // Fungsi terima satu int
    void func(int x) {
      cout << "value of x is " << x << endl;
    }

    // Fungsi terima satu double
    void func(double x) {
      cout << "value of x is " << x << endl;
    }

    // Fungsi terima dua int
    void func(int x, int y) {
      cout << "value of x and y is " << x << ", " << y << endl;
    }
};

int main() {
  Geeks obj1;

  // Panggil fungsi sesuai parameter
  obj1.func(7);
  obj1.func(9.132);
  obj1.func(85, 64);

  return 0;
}
```

## Virtual Functions (Function Overriding)

Virtual function adalah dasar dari run time polymorphism. Dengan virtual function, sub class dapat mengganti implementasi method dari base class-nya sendiri.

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
  dog.sound();
  cat.sound();

  return 0;
}
```

# Encapsulation

Mengikat suatu data dengan fungsi yang mengolahnya di dalam sebuah class dinamakan encapsulation. Sebagai contoh, misal terdapat 2 bagian di dalam sebuah perusahaan, yaitu bagian keuangan dan bagian sales. Bagian keuangan menyimpan dan mengolah data keuangannya sendiri, begitu pula bagian sales dengan datanya sendiri. Jika bagian sales ingin tahu data keuangan, mereka tidak bisa langsung mengambil data tersebut, melainkan harus menghubungi bagian keuangan lewat fungsi yang disediakan.

```cpp
#include <bits/stdc++.h>
#include <string>

using namespace std;

class admin {
  private:
    int pass;

  public:
    // Set password baru
    void setPass(int x) {
      pass = x;
    }

    // Berikan password tersimpan
    int givePass() {
      return pass;
    }
};

class user {
  public:
    int pass;

    // Cetak password diterima
    void printPass() {
      cout << "Pass: " << pass << endl;
    }
};

int main() {
  // Generate object
  admin adm1;
  user usr1;

  // Admin set password pertama
  adm1.setPass(1234);

  // User minta password
  usr1.pass = adm1.givePass();

  // User cetak password
  usr1.printPass();

  cout << "Hello world!" << endl;

  return 0;
}
```

# Abstraction

Abstraction merupakan salah satu fitur penting dalam OOP di C++. Abstraction berarti hanya menampilkan informasi yang penting dan menyembunyikan detail implementasi lainnya.

Contoh sederhana, fungsi `pow()` dari header `<math.h>` yang berguna untuk menghitung nilai perpangkatan. Ketika dipakai, kita tidak perlu tahu detail implementasi kompleksnya di dalam header, cukup tahu input dan outputnya.

```cpp
#include <bits/stdc++.h>

using namespace std;

int main() {
  int a = pow(4, 2);
  cout << "4 pangkat 2 adalah: " << a << endl;
  return 0;
}
```

Berikut contoh penerapan abstraction menggunakan class sendiri, di mana nilai variabel tidak dimodifikasi langsung, melainkan lewat fungsi `set()` dan ditampilkan lewat fungsi `print()`.

```cpp
#include <bits/stdc++.h>

using namespace std;

class abstraction {
  private:
    int a, b;

  public:
    // Set nilai a dan b
    void set(int x, int y) {
      a = x;
      b = y;
    }

    // Cetak nilai a dan b
    void print() {
      cout << "a = " << a << endl;
      cout << "b = " << b << endl;
    }
};

int main() {
  abstraction obj1;
  obj1.set(4, 3);
  obj1.print();

  return 0;
}
```

# Referensi

- http://digilib.mercubuana.ac.id/manager/t!@file_artikel_abstrak/Isi_Artikel_491981375699.pdf
- https://www.geeksforgeeks.org/object-oriented-programming-in-cpp/?ref=lbp
- https://www.w3schools.com/cpp/cpp_access_specifiers.asp