**Fungsi IF** atau **Rumus IF** adalah salah satu fungsi Excel dalam kategori atau kelompok logical yang sering digunakan untuk melakukan uji logika tertentu pada rumus microsoft excel.

**Rumus Excel IF** akan menghasilkan sebuah nilai tertentu jika kondisi yang kita tentukan untuk di evaluasi terpenuhi (TRUE) dan akan menghasilkan nilai lainnya apabila uji logika atau kondisi itu tidak terpenuhi (FALSE).

**IF Bertingkat**
Rumus IF bertingkat yaitu dengan menggunakan IF Excel sebagai argument dari rumus IF lainnya. Fungsi ini sering juga disebut sebagai fungsi pengambilan keputusan, dimana kita menetapkan rule/aturan dalam menentukan nilai yang berbeda, sehingga nilai tersebut akan dikelompokan sesuai dengan batasan yang telah ditentukan.

Contoh Data Penggunaan Rumus IF Bertingkat

Soal :

* Jika rata - rata nilai seorang siswa lebih dari **89**, maka hasil keterangan predikat **A**.
* Jika rata - rata nilai seorang siswa lebih dari **79**, maka hasil keterangan predikat **B**.
* Jika rata - rata nilai seorang siswa lebih dari **69**, maka hasil keterangan predikat **C**.
* Jika rata - rata nilai seorang siswa lebih dari **59**, maka hasil keterangan predikat **D**.
* Jika rata - rata nilai seorang siswa kurang dari **59**, maka hasil keterangan predikat **E**.

![](https://1.bp.blogspot.com/-rGsL7jFs23I/YDfKMoTrPzI/AAAAAAAACjA/8OR4s20FpSsXoLzhL9DM5OptNQZ76mrjACLcBGAsYHQ/s1345/Screenshot_1.png)


Bentuk penulisan formula rumus **=IF(J4>=0;IF(J4<=59;"E";IF(J4<=69;"D";IF(J4<=79;"C";IF(J4<=89;"B";IF(J4<=100;"A"))))))**, Kemudian jika sudah mendapatkan hasil lakukan drag dari sel **K4** sampai **K14**.

![](https://1.bp.blogspot.com/-OIbnUlfmVKA/YDfKSvsX2bI/AAAAAAAACjE/Cn8njTTRBpkA8hYJhp--eUdCcbeLK-c4wCLcBGAsYHQ/s1345/Screenshot_2.png)

Lalu ini hasilnya...

![](https://1.bp.blogspot.com/-EZLbhGq6HxA/YDfKX58k_FI/AAAAAAAACjI/fjXYzcawF6cnZ5e2LM0w6uEosgf4zr6jwCLcBGAsYHQ/s1342/Screenshot_3.png)



**IF Ganda** / **Multi**
Rumus IF merupakan salah satu dari fungsi logika yang berfungsi mencari nilai dengan syarat dan pilihan tertentu. Rumus IF ganda/multi adalah jenis rumus logika IF yang terdiri dari 2 atau lebih IF dalam penulisan rumus.

Soal logika :

* Jika rata - rata nilai seorang siswa lebih dari **79**, maka hasil keterangan predikat **Baik**.
* Jika rata - rata nilai seorang siswa lebih dari **70**, maka hasil keterangan predikat **cukup**.
* Jika rata - rata nilai seorang siswa kurang dari **70**, maka hasil keterangan predikat **kurang**.

![](https://1.bp.blogspot.com/-HZ3Xe0Txqyk/YDfKgRqoqOI/AAAAAAAACjQ/x3aKN3TByREThh7zQJ5y8YMVLmmGshTsQCLcBGAsYHQ/s1342/Screenshot_3.png)


Bentuk Penulisan Formula Rumus : **=IF(J4>79;"BAIK";IF(J4<79;"CUKUP";"KURANG"))** , kemudian lakukan drag dari **L4** hingga **L14**.

![](https://1.bp.blogspot.com/-96BS84MzR_Y/YDfKn5nJ6_I/AAAAAAAACjY/Xjli1ef_T7UXfq05jqOtSCZdT1LBnRCjgCLcBGAsYHQ/s1342/Screenshot_4.png)



Lalu ini Hasilnya...


![](https://1.bp.blogspot.com/-a-zU744J3Jg/YDfK3eY_VeI/AAAAAAAACjg/5xhcx_1tUF0wjAj2C2E4si5D7X3_7DP5gCLcBGAsYHQ/s1340/Screenshot_5.png)
