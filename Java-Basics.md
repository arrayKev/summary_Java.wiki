# Part #1
## Hello World!
Program untuk mengeprint "Hello World!" pada console. Ini kebiasaan banget buat mulai belajar suatu bahasa. Buat nunjukin karakteristik suatu bahasa aja seh. Tidak hanya di java kebanyakan bahasa pemrograman membutuhkan main method. Main method harus dibuat pada suatu public class dan hanya boleh ada 1 main method dalam satu file. Ada juga beberapa bahasa lain yang main methodnya bisa berdiri sendiri, tidak didalam block suatu class, disebut First-Class Function, dimana fungsi memiliki kedudukan yang sama dengan variabel lain. 
> Main method adalah fungsi yang akan dipanggil saat program dijalankan sebagai starting point. Tidak semua bahasa pemrograman menggunakan fungsi sebagai starting point nya.
```java
package MyPackage;

public class MyClass {
    public static void main(String[] args) {

        System.out.println("Hello World!");
    }
}
```
Package dan Method nda dibahas dulu di sini.

## Syntax
Mulai dari sintaks dulu. Di java semua statement harus diakhiri dengan ";", simbol "{" dan "}" digunakan untuk membuka dan mengakhiri blok kode. Statement, method dan pemgkondisian bisa ditulis dalam blok kode. Simbol "(" dan ")" digunakan sebagai tempat kita menuliskan argumen, parameter pada sebuah fungsi atau ekspresi pada pengkondisian serta casting. 

## Comment 
Kadang kita ingin menambahkan komentar atau tulisan lain pada file source code. Kita bisa menggunakan comment dengan meneyrtakan double backslash seperti ini.
```java
// Ini adalah comment
```
atau diikuti dengan simbol bintang setelah backslash dan diakhiri simbol bintang sebelum backslash untuk membuat multi line comment.
```java
/* 
Ini comment baris ke-1
Ini comment baris ke-2
Ini comment baris ke-3
*/
```

## Identifier 
Identifier adalah nama dari sebuah variabel yang dapat digunakan untuk merujuk variabel tersebut. 

Aturan penulisan identifier di Java:
1. Identifier yang valid harus mengandung setidaknya 1 karakter [a-z], [A-Z], [0-9].
2. Tidak mengandung simbol misal "#", "%", "@", dll.
3. Bukan merupakan nama dari sebuah tipe data, keyword dari java atau class lain bawaan java.
4. Tidak boleh diawali dengan angka dan seluruhnya merupakan angka.
5. Tidak boleh ada whitespace (spasi, enter, tab) pada penamaan identifier.

Kebiasaan programmer java dalam membuat identifier:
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
Variabel adalah tempat untuk menyimpan suatu nilai dalam memori. Variabel dapat menyimpan suatu data dengan nilai tertentu sesuai dengan tipe data yang telah dideklarasikan. Suatu variabel hanya bisa digunakan untuk menyimpan data dengan tipe yang sama.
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

###### Keyword: final
Digunakan pada variabel agar nilainya tidak dapat diubah lagi (konstan). 
```java
final int a; // Deklarasi
```

## Data Type
Tipe data adalah klasifikasi data agar compiler atau interpreter mengetahui bagaimana data akan digunakan dan direpresentasikan. Tipe data juga dapat menentukan kemungkinan operasi yang diperbolehkan terhadap suatu data serta alokasi memori. 
###### Klasifikasi tipe data berdasarkan beberapa faktor
1. Primitive & Non-Primitive 
   
   Primitif atau built-in data type adalah tipe data bawaan yang terdapat pada bahasa pemrograman tertentu. Non-Primitif bisa juga reference, adalah tipe data yang didefinisikan oleh user. Bisa berisi kumpulan data Primitif. Implementasinya dalam bentuk class. 

2. Atomic Type & Composite 

   Atomic type adalah tipe data tunggal yang tidak bisa dibagi juga termasuk primitif. Sementara Composite type adalah tipe data yang bisa dibagi-bagi. Misal string atau array dari sebuah integer. 

3. Basic (fundamental) & Generated (derived)

> Istilahnya ada beberapa tapi intinya sama aja. Di java sendiri biasa disebut Primitive dan Non-primitive.

###### Klasifikasi tipe data primitif
1) Numeric: Merepresentasikan angka
2) Character: Merepresentasikan karakter tapi di memori tetep disimpan sebagai bilangan biner^x
              sesuai dengan ASCII value.
3) Boolean: Merepresentasikan nilai benar dan salah.

###### Tipe data numerik
Bisa dibagi lagi jadi integer (bilangan bulat) dan floating point (desimal/real). Memiliki default value 0 untuk integer dan 0.0 untuk floating point. Tipe data numerik ada 6 yaitu:
1) Byte (Bilagnan bulat dengan kapasitas 8-bit)
2) Short (Bilangan bulat dengan kapasitas 16-bit)
3) Integer (Bilangan bulat dengan kapsaitas 32-bit)
4) Long (Bilangan bulat dengan kapasitas 64-bit)
5) Float (Bilangan real dengan kapasitas 32-bit, 6 sampai 7 digit desimal)
6) Double (Bilangan real dengan kapasitas 64-bit, 15 digit desimal) 
```java
byte a = 127;
short b = 32_767;
int c = 2_147_483_647;
long d = 9_223_372_036_854_775_807;
float e = 20.000f;
double f = 21.000d;
```
> Sebenernya kalo penulisan nilai numerik lebih dari 3 digit untuk bilangan bulat bisa langsung misal "20120". Tapi biar lebih gampang dibaca bisa ditulis "20_120". 

Untuk mengetahui nilai maksimum atau minimum suatu tipe data numerik kita bisa mengakses field dari helper class-nya. 
```java
System.out.println(Integer.MAX_VALUE); // Mengeprint nilai maksimum dari tipe data integer.
System.out.println(Long.MIN_VALUE); // Mengeprint nilai minimum dari tipe data long.
```

###### Tipe data character
Merepresentasikan huruf dan simbol. Di java tipe character bisa di assign ke tipe integer karena representasinya di memori tetep numerik sesuai ASCII value. Misal "a" di memori bernilai 97 di memori. Ditulis dengan mengapit karakter dengan petik 1 ('). Memiliki kapasitas 16-bit.
```java
char a = 'a';
```

###### Boolean 
Bernilai benar atau salah. Tulis aja "true" atau "false". Default value nya false. Memiliki kapasitas 1-bit.

```java
boolean benar = true;
boolean salah = false;
```

###### String
Kumpulan dari character. Merupakan tipe data non-primitif. Pembuatannya secara literal dengan mengapit sekumpulan character dengan petik 2 ("). String bisa ditambahkan dengan melakukan konkatenasi menggunakan operator penjumlahan(+). Ada banyak method bawaan yang bisa digunakan, dibahas di bagian lain aja.

```java
String a = "This code is ruined!";
```
Bisa juga menambahkan multi-line string seperti ini,
```java
String text = """
                Hi,
                How are you?
                """;
```

###### Keyword: var
Keyword var bisa digunakan untuk sebagai pengganti tipe data. Secara otomatis variabel akan menetapkan tipe data sesuai dengan nilai yang diberikan pada variabel tersebut. Tipe data akan mengikuti nilai yang diinisialisasi, nantinya tipe data tidak bisa lagi diubah. Selain itu keyword 'var' tidak dapat digunakan pada sebuah class atau sebagai global variable. Keyword var bisa digunakan pada tipe data primitif dan non-primitif dengan syarat: 
1. Harus diinisialisasi, Nilainya tidak boleh null.
2. Tidak merupakan atau digunakan sebagai generic type. 
3. Tidak digunakan dengan lambda expression.
4. Tidak digunakan sebagai parameter sebuah method atau return type.

> Global Variable: Variabel yang dideklarasikan di awal kode dan dapat diakses pada semua bagian program. Misal pada public class dimana main method berada.

```java
var a = "This code is ruined!";
var b = 132;
var c = true;
```

[More about 'var' keyword](https://www.geeksforgeeks.org/var-keyword-in-java/)

###### Helper Class
Sekedar disinggung aja, nda bakal dibahas terlalu dalem disini. Tipe data primitif juga ada representasinya dalam bentuk class. Biasanya ini dipake kalo misalnya kita perlu beberapa fungsi tertentu yang udah dibuatin untuk memudahkan kita dalam mengolah data atau mengirim variabel sebagai argumen bagi parameter yang memerlukan objek dari tipe data primitif. 

## Type Casting 
Type casting adalah ketika kita menugaskan sebuah nilai dari tipe data numerik primitif menjadi tipe data primitif lain. Di java, terdapat 2 tipe casting:
1. Widening Casting (otomatis) : Melakukan konversi dari tipe data dengan kapasitas yang lebih kecil menjadi tipe dengan kapasitas yang lebih besar. Misal dari integer menjadi short. (byte -> short -> char -> int -> long -> float -> double)
2. Narrowing Casting (manual)  : Melakukan konversi dari tipe data dengan kapasitas yang lebih besar menjadi tipe dengan kapasitas yang lebih kecil. Misal dari integer menjadi long. (double -> float -> long -> int -> char -> short -> byte)
```java
// Widening casting
int a = 12;
long b = a;

// Narrowing Casting
int a = 12;
short b = (short) a;
```
Jika nilai dari tipe data yang akan dikonversi melampaui kapasitas tipe data tujuan (besar -> kecil) maka nilainya tidak akan sesuai. 

# Part #2
## Data Structure (Brief)
Struktur data adalah organisasi, managemen dan format penyimpanan data yang dipilih untuk mencapai efisiensi dalam pengaksesan dan modifikasi data. Lebih 
sepesifiknya lagi struktur data adalah sebuah koleksi dari nilai data, relasi diantaranya dan fungsi atau operasi yang berlaku. Struktur data juga termasuk dalam tipe komposit atau tipe agregat yang merupakan koleksi dari sebuah tipe data atomik yang sejenis. 
## Array
Array adalah kumpulan data dengan tipe yang sama yang disimpan bersamaan pada satu variabel. Saat membuat array elemen pertama dari sebuah array akan memiliki address yang disebut Array Base Address yang merupakan lokasi array pada memori. Nantinya elemen-elemen lain pada array akan disimpan berdekatan dengan sesuai dengan tipe yang didefinisikan. Ukuran dari array tidak bisa diubah, jika ingin mengubah ukurannya kita bisa membuat array baru kemudian di assign ke variabel yang sama. Jika sudah ada nilai yang ditugaskan pada array maka kita bisa menginisialisasinya secara langsung atau menyalin nilai-nilai yang ada ke array yang baru dengan perulangan, biasanya for each loop. Array memiliki default value sesuai dengan tipe data yang didefinisikan. 

> Array merupakan data struktur statis yang artinya alokasi memorinya tetap, tidak bisa dimodifikasi. Di java array merupakan object.

Array dapat dibuat dengan keyword new diikuti dengan tipe data dan kapasitas array. Saat dibuat array harus diinisialisasi kapasitasnya. 

###### Index
Kita bisa mengakses elemen pada array dengan menggunakan index. Index untuk elemen pertama dimulai dari angka 0.

```java
// Membuat array
int[] a = {1,2,3,4,5};
int[] b = new int[5]; 

// Menugaskan array baru pada sebuah variabel
a = new int[] {1,2,3,4,5,6};
b = new int[10];

// Mengakses elemen pada array pada indeks tertentu
System.out.println(a[5]);
a[5] = 88;

// Mengeprint semua elemen yang ada pada array
System.out.println(Arrays.toString(a))
```

###### Multi Dimensional Array
Array multi dimensi itu array yang elemennya adalah array, gampangannya array dalam array. Aplikasinya biasanya untuk menghitung matriks. Selain itu sama kek array biasa. 
```java
// Membuat array multidimensi
int[][] a = {{1, 2}, {3, 4}, {5, 6}};
int[][] b = new int[3][2];

// Menugaskan array baru pada sebuah variabel
a = new int[4][5];
b = new int[][] {{1, 2}, {3, 4}, {5, 6}};

// Mengakses elemen pada array pada indeks tertentu
System.out.println(a[3][2]);
a[3][1] = 44;

// Mengeprint semua elemen yang ada pada array
System.out.println(Arrays.toString(b)); // output -> [[I@41629346, [I@404b9385, [I@6d311334]
System.out.println(Arrays.toString(b[2])); // output -> [5, 6]
```

Karena merupakan object array tidak bisa langsung di print dengan mengirimkan variabelnya pada fungsi .println(). Jika langsung di print maka yang akan di print justru malah alamatnya pada memori. Method .toString() milik class Arrays dapat digunakan untuk menyusun array dan mengembalikannya sebagai string. Saat kita ingin mengeprint elemen pada array kita tidak dapat langsung mengeprint variabel nya karena isinya adalah objek jadi yang di print adalah alamat dari elemen ke x pada memori. Untuk dapat mengakses nilai pada dimensi terdalam kita harus mengakses dimensi terdalamnya, tergantung banyaknya dimensi. 

> Secara pribadi aku kurang setuju dengan istilah dynamic array. Ya, karena pada dasarnya array nda bisa diubah, selain menugaskan nilai yang baru pada elemennya. Itu juga kenapa array merupakan struktur data statis. Ada struktur data lain yang memiliki karakterisitik seperti array yaitu Arraylist yang merupakan turunan dari struktur data list dan sifatnya dinamis.

Object dan static/dynamic data structure nda dibahas dulu di sini.

## Operators
###### Assignment Operator 
Operator yang digunakan untuk melakukan penugasan.
- Assignment (=)
- Addition Assignment (+=)
- Subtraction Assignment (-=)
- Multiplication Assignment (*=)
- Division Assignment (/=)
- Modulus Assignment (%=)
- Bitwise AND assignment (&=)
- Bitwise OR assignment (|=)
- Bitwise XOR assignment (^=)
- Bit right shift assignment (>>=)
- Bit left shift assignment (<<=)

Yang bitwise dibahas di bitwise operator.
```java
int a = 7;
a = 10; 

System.out.println(a += 3); // Menghasilkan 13
```
###### Arithmatic Operators
Operator yang diguankan untuk melakukan operasi aritmatika sederhana. Melibatkan setidaknya 2 operand dan sebuah operator. Bisa dilakukan lebih dari satu operasi dalam sebuah perintah, aturannya sama seperti yang biasa kita pakai. Mod, pembagian, perkalian diprioritaskan lebih dulu dan kedudukannya sama, diikuti dengan penjumlahan dan pengurangan, kedudukannya sama. Jika ada lebih dari satu operator sejenis dalam satu perintah maka operasi akan dilakukan dari operator terdepan dengan kedudukan yang lebih tinggi. Operasi yang ingin diprioritaskan terlebih dulu bisa diapit dengan tanda kurung.
- Addition (+)
- Subtraction (-)
- Multiplication (*)
- Division (/)
- Modulus (%) -> Sisa bagi
```java
int a = 10;

System.out.println(a + 2); // Menghasilkan 12
System.out.println(a - 2); // Menghasilkan 8
System.out.println(a * 2); // Menghasilkan 20
System.out.println(a / 2); // Menghasilkan 5
System.out.println(a % 2); // Menghasilkan 0

int b = 2 - 2 * (4 + 2) / 2 // Menghasilkan -4
System.out.println(b);
```
###### Comparison Operator
Operator perbandingan adalah operator yang dapat mengembalikan nilai benar atau salah (boolean). Bernilai benar jika ekspresi juga benar dan salah jika sebaliknya. 
- Equal to (==)

Ekspresi bernilai benar jika nilai-nilai yang dibandingkan sama.
```java
boolean checkA = 12 == 13-1;
System.out.println(checkA); // true
boolean checkB = 12 == 15/3;
System.out.println(checkB); // false
```
- Not equal to (!=)

Ekspresi bernilai benar jika nilai-nilai yang dibandingkan berbeda.
```java
boolean checkA = 12 != 13-1;
System.out.println(checkA); // false
boolean checkB = 12 != 15/3;
System.out.println(checkB); // true
```
- Greater than (>)

Ekspresi bernilai benar jika nilai yang dibandingkan lebih besar daripada pembandingnya.
```java
System.out.println(12 > 15); // false
System.out.println(12 > 15/3); // true
```
- Less than (<)

Ekspresi bernilai benar jika nilai yang dibandingkan lebih kecil daripada pembandingnya.
```java
System.out.println(12 < 15); // true
System.out.println(12 < 15/3); // false
```
- Greater than or equal to (>=)

Ekspresi bernilai benar jika nilai yang dibandingkan lebih besar sama dengan pembandingnya.
```java
System.out.println(12 >= 12); // true
System.out.println(12 >= 11); // false
```
- Less than or equal to (<=)

Ekspresi bernilai benar jika nilai yang dibandingkan lebih kecil sama dengan pembandingnya.
```java
System.out.println(12 <= 12); // true
System.out.println(12 <= 13); // false
```
> Biasanya operator perbandingan digunakan dalam pengkondisian, bisa secara eksplisit dengan langsung menambahkan ekspresi pada statement atau secara implisit dengan menyimpannya dalam sebuah variabel.
###### Logical Operator
Operator yang digunakan untuk menentukan kondisi berdasarkan 1 atau 2 kondisi. 
> Bayak juga yang menyebut logical operator sebagai operator boolean karena digunakan untuk menentukan (dengan atau tanpa perbandingan) nilai boolean. 
- And (&&)

Jika kedua kondisi yang dibandingkan bernilai benar maka ekspresi akan bernilai benar. 
```java
boolean a = true;
boolean b = false;
boolean c = true;

System.out.println(a && c); // true
System.out.println(a && b); // false
``` 
- Or (||)

Jika salah satu kondisi saja bernilai benar maka ekspresi akan bernilai benar. 

```java
boolean a = true;
boolean b = false;
boolean c = true;
boolean d = false;

System.out.println(a || c); // true
System.out.println(a || b); // true
System.out.println(b || d); // false
```

- Not (!)

Digunakan untuk membalikkan kondisi.
```java
boolean a = true;
boolean b = false;

System.out.println(!a); // false
System.out.println(!(a && b)) // true
```
> Operator Not juga termasuk unary karena dia hanya bekerja dengan 1 operand atau beberapa operasi yang disederhanakan menjadi sebuah operand.

###### Unary Operator 
Unary operator adalah operator yang hanya membutuhkan sebuah operand. 
- Minus (-)
Operator yang digunakan untuk mendefinisikan nilai negatif pada tipe data numerik.
```java
int a = -10;
float b = 10.00f; 
```
- Increment (++)
Digunakan untuk menambah nilai sebanyak 1 setiap kali statement dieksekusi. Increment bisa digunakan dengan 2 cara yaitu post-increment dan pre-increment. Post-increment akan mempertahankan nilai aslinya sampai pada saat statement dieksekusi dan melakukan increment sebelum statement selanjutnya dieksekusi. Sementara
pre-increment akan langsung melakukan increment dan mengganti nilainya saat itu juga saat statement dieksekusi.
```java
var a = 10;
System.out.println(a++); // Menghasilkan 10
System.out.println(++a); // Menghasilkan 12
```
- Decrement (--)
Digunakan untuk mengurangi nilai sebanyak 1 setiap kali statement dieksekusi. Sama seperti increment, decrement juga bisa post-decrement dan pre-decrement.
```java
var a = 10;
System.out.println(a--); // Menghasilkan 10
System.out.println(--a); // Menghasilkan 8
```

###### Bitwise Operator / Binary Operator
Bitwise operator digunakan untuk memanipulasi nilai dari sebuah variabel dalam skala bit.
- Bitwise OR (|)
