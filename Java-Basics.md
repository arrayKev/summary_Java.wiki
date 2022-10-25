# Part #1
## Hello World
Program untuk mengeprint "Hello World" pada console. Ini kebiasaan banget buat mulai belajar suatu bahasa. Buat nunjukin karakteristik suatu bahasa aja seh. Tidak hanya di java kebanyakan bahasa pemrograman membutuhkan main method. Main method harus dibuat pada suatu public class dan hanya boleh ada 1 main method dalam satu file. Ada juga beberapa bahasa lain yang main methodnya bisa berdiri sendiri, tidak didalam block suatu class, disebut First-Class Function, dimana fungsi memiliki kedudukan yang sama dengan variabel lain. 
> Main method adalah fungsi yang akan dipanggil saat program dijalankan sebagai starting point. Tidak semua bahasa pemrograman menggunakan fungsi sebagai starting point nya.
```java
package MyPackage;

public class MyClass {
    public static void main(String[] args) {

        System.out.println("Hello World!");
    }
}
```
Package dan Method nda dikupas dulu di sini.

## Syntax
Mulai dari sintaks dulu. Di java semua statement harus diakhiri dengan ";", simbol "{" dan "}" digunakan untuk membuka dan mengakhiri blok kode. Statement, method dan pemgkondisian bisa ditulis dalam blok kode. Simbol "(" dan ")" digunakan sebagai tempat kita menuliskan argumen, parameter pada sebuah fungsi atau ekspresi pada pengkondisian serta casting. 

## Identifier 
Identifier adalah nama dari sebuah variabel yang dapat digunakan untuk merujuk variabel tersebut. 

Aturan penulisan identifier di Java:
1. Identifier yang valid harus mengandung setidaknya 1 karakter [a-z], [A-Z], [0-9].
2. Tidak mengandung simbol misal "#", "%", "@", dll.
3. Bukan merupakan nama dari sebuah tipe data, keyword dari java atau class lain bawaan java.
4. Tidak boleh diawali dengan angka. 
5. Tidak boleh ada spasi pada penamaan identifier.

Kebiasaan programmer java dalam menggunakan identifier:
1. Mudah dibaca dan tidak mengandung terlalu banyak karakter, jangan pelit juga kalo kasi nama.
2. Method dinamai sesuai dengan tugasnya (Biasanya method hanya melakukan satu tugas saja). Penamaannya dengan camel case misal "addFriend".
3. Variabel juga dinamai pake camel case.
4. Class dinamai pake pascal case. Hampir sama kek camel case, tapi huruf depannya uppercase. Misal "MyClass". Penamaan class disesuaikan dengan nama
file dimana class itu berada. Best Practice nya memang 1 file itu 1 class, tapi nga ada larangan juga, supaya lebih terorganisir aja. 

[Gaya penulisan program](https://www.anbidev.com/gaya-penulisan-program/) -> Umum

## Access Modifier
Harusnya emang dibahas aja di awal. Access modifier digunakan untuk menspesifikasi aksesbilitas atau menentukan scope dari sebuah variabel, method, constructor, field, class, atau class. Ada 4 tipe access modifier yang tersedia di java:
1. Private: Level aksesnya dibatasi pada class dimana ia berada. Tidak bisa diakses di luar class. Untuk menggunakannya bisa dengan menuliskan keyword "private" di awal.
2. Default: Level aksesnya dibatasi pada package dimana ia berada. Terjadi secara bawaan, tidak membutuhkan penulisan keyword, langsung dianggap default.
3. Protected: Bisa diakses diluar ataupun didalam package dimana ia berada. Bisa diakses dari luar package namun melalui pewarisan aja. Tidak bisa digunakan pada class. Bisa digunakan pada innner class.
4. Public: Bisa diakses di mana saja.
> Main method dan class dimana ia berada harus memiliki access modifier public agar dapat diakses oleh sistem. Pada satu file hanya boleh ada satu public class aja, boleh lebih tapi harus Inner Class. 

## Variable
Variabel adalah tempat untuk menyimpan suatu nilai dalam memori.
###### Deklarasi 
Membuat suatu variabel. Perintah untuk menyiapkan ruang pada memori sesuai dengan tipe yang dideklarasikan.
###### Insialisasi
Memberi nilai pada suatu variabel.
###### Assignment
Penugasan, perintah untuk mengubah nilai suatu variabel. 
```java
int a; // Deklarasi

a = 12; // Inisialisasi

int b = 15; // Deklarasi dan inisialisasi 

b = 20; // Assignment
```