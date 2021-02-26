# **Rumus LEFT**.
Rumus Excel **Left** merupakan fungsi teks yang digunakan untuk mengambil karater atau beberapa karakter yang berada paling kiri dalam suatu sel yang memuat string (teks). 

Berikut sistematika format dari rumus ini:

`=LEFT(text;[num_chars])`

* Syntax **LEFT** : nama dari rumus digunakan untuk mendeklarasikan fungsi teks untuk mengambil karakter paling kiri.
* **teks** : teks yang ingin kita ambil sebagian katanya teks ini bisa terdapat di dalam sel,maupun teks hasil sebuah rumus Excel yang ingin diambil sebagian karakternya yang dimulai dari yang paling kiri. 
* **[num_chars]** : untuk menuliskan seberapa banyak huruf atau kata atau karakter yang ingin kita ambil dari sebagian teks.

contoh : **=left(C1,12)**

Sebagai contoh kita akan mengambil huruf atau sebuah karakter di sel C1 dan jumlah karakter yang ingin kita ambil adalah 12 dan diambil dimulai dari kiri.

contoh eksekusi :

![](https://1.bp.blogspot.com/-MyHRkAfDyjE/YDkkVo3wzWI/AAAAAAAACoA/OJrF7HqYJ0wyMoypq2ztPYw0J-ZIyjkpgCLcBGAsYHQ/s621/Screenshot_1.png)


kalian bisa lihat pada gambar diatas ketika jumlah karakternya kurang dari nol maka hasilnya akan tertulis #VALUE!

# **Rumus MID.**
Rumus Excel **MID** adalah fungsi teks yang digunakan untuk mengambil karakter atau beberapa karakter tengah dari suatu sel yang memuat string (teks).

Berikut sistematika format dari rumus ini:

`=MID(text;start_num;num_chars)`

* Syntax **MID** :  nama rumus digunakan untuk mendeklarasikan fungsi teks untuk mengambil karakter tengah.
* **teks** : teks yang ingin kita ambil sebagian karakternya teks ini bisa terdapat di dalam sel. 
* **start_num** : Posisi karakter pertama yang ingin kita ambil. Jika ingin mengambil dari karakter pertama sebuah teks maka AwalKarakter ini kita isi dengan nilai angka 1, misalnya : "EXCEL" dengan index1=E, 2=X, 3=C, 4=E dan 5=L.
* **num_chars** : untuk menuliskan seberapa banyak  karakter yang ingin kita ambil dari sebagian teks. 


contoh :

**=mid(B1,1,12)**

Sebagai contoh kita akan menggunakan rumus mid untuk mengambil sebuah kata atau karakter dari sebuah teks di cell b1 di awalan kata 1 dan mengambil kata sebanyak 12 karakter.

contoh Eksekusi  :

![](https://1.bp.blogspot.com/-LMeisVQeJh4/YDkkk-AcyPI/AAAAAAAACoI/r2NpO6o43Z0gcrndvH-QFCofcnrLySjpwCLcBGAsYHQ/s499/Screenshot_3.png)

kalian bisa lihat pada gambar diatas ketika jumlah karakternya kurang dari nol maka hasilnya akan tertulis #VALUE!

# **Rumus RIGHT.**
Rumus Excel **RIGHT** adalah fungsi teks yang digunakan untuk mengambil karakter atau beberapa karakter yang berada di paling kanan dari suatu sel yang memuat string (teks).

Berikut sistematika format dari rumus ini:

`=RIGHT(text;[num_chars])`

* Syntax **RIGHT** : nama dari rumus digunakan untuk mendeklarasikan fungsi teks untuk mengambil karakter paling kanan.
* **teks** : teks yang ingin kita ambil sebagian katanya teks ini bisa terdapat di dalam sel. 
* **[num_chars]** : untuk menuliskan seberapa banyak huruf atau kata atau karakter yang ingin kita ambil dari sebagian teks.

contoh : **=right(C1,12)**

Sebagai contoh kita akan mengambil kata kata atau sebuah karakter di cell C1 dan jumlah karakter yang ingin kita ambil adalah 12 dan diambil dimulai dari kanan.

contoh eksekusi  :

![](https://1.bp.blogspot.com/-ExI-NAth4hs/YDkkcnYjedI/AAAAAAAACoE/wtlFcb6qA8UPr3nXj4jU7HsSI9qJutIuwCLcBGAsYHQ/s617/Screenshot_2.png)



kalian bisa lihat pada gambar diatas ketika jumlah karakternya kurang dari nol maka hasilnya akan tertulis #VALUE!
