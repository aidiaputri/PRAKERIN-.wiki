 
![](https://1.bp.blogspot.com/-GQkVC9ukjh8/YCzAZ0xTlgI/AAAAAAAACfQ/pGwTXIn3_uMBODFiGInsJewXs1RvulOpwCLcBGAsYHQ/s309/Screenshot_8.png)

**VLOOKUP**

VLOOKUP merupakan rumus excel yang berfungsi; digunakan untuk menampilkan data dari sebuah tabel yang disusun dalam format vertikal.

Ciri penulisan fungsi nya yaitu :

=VLOOKUP(lookup_value,table_array,co_index_num) atau bisa juga dibaca =VLOOKUP(nilai kunci,letak table,nomor kolom)

**HLOOKUP**

HLOOKUP adalah fungsi yang digunakan untuk mengambil suatu nilai dari tabel lain yang akan dijadikan referensi dengan membaca data secara horisontal.

Ciri penulisan fungsi nya yaitu :

=HLOOKUP(lookup_value,table_array,row_index_num) atau bisa juga dibaca =HLOOKUP(nilai kunci,letak tabel,nomor baris)

**Contoh Soal V/HLOOKUP**

![](https://1.bp.blogspot.com/-X68qBTK7D8w/YCzAnv0WufI/AAAAAAAACfU/4i-NokvtVMoliE-wzXPvbOX1OhGKnzlXQCLcBGAsYHQ/s958/Screenshot_1.png)

**Menghitung Gaji Pokok**

Untuk menghitung gaji pokok, gunakan fungs vlookup pada sel D5. Setelah mengisinya, silahkan copy formula atau drag hingga sel D9. Bentuk penulisan fungsi nya sama dengan yang dijelaskan sebelumnya, yaitu =VLOOKUP(lookup_value,table_array,col_index_num).

lookup_value, diisi dengan nilai sebagai dasar (nilai kunci) pembacaan tabel data.
table_array, merupakan range data yang disusun tegak atau vertikal yang berfungsi sebagai tabel bantu yang akan dibaca.
col_index_num, nomor urut kolom untuk pembacaan tabel yang dimulai dari kolom paling kiri.

Rumus penulisan untuk sel D5 : **=VLOOKUP(B5;B15:E17;2)** kemudian copy hingga sel D9

![](https://1.bp.blogspot.com/-IJCeJS__-Ho/YCzAv33SO2I/AAAAAAAACfc/Ize7lar8coYjITpyYEAFQkhz_qbssM9MgCLcBGAsYHQ/s958/Screenshot_2.png)

**Menghitung Tunjangan**

Untuk menghitung tunjangan, gunakan fungsi VLOOKUP di sel E5, kemudian salin formula atau drag hingga sel E9, sebagai contoh perhatikan gambar dibawah.

Rumus penulisan untuk sel E5 : **=VLOOKUP(B5;B15:E17;3)** kemudian copy hingga sel E9

![](https://1.bp.blogspot.com/-BtuISei-518/YCzA4igVo1I/AAAAAAAACfg/m2DjLEX_CrQCctZH58tnibE7ySMzziJsgCLcBGAsYHQ/s958/Screenshot_3.png)

**Menghitung Transportasi**

Gunakan fungsi VLOOKUP di sel F5, kemudian copy formula atau drag hingga sel F9. Perhatikan gambar dibawah.

Rumus penulisan untuk sel F5 : **=VLOOKUP(B5;B15:E17;4)** kemudian copy hingga sel F9

![](https://1.bp.blogspot.com/-Xh-SPWopX98/YCzBLJYwLaI/AAAAAAAACfw/AT4Awil25swhksGZ8RJZgSnvEMm5LfeiACLcBGAsYHQ/s958/Screenshot_4.png)

**Menghitung Total Gaji**

Untuk menghitung total gaji gunakan fungsi SUM di sel G5. Setelah mengisi formula di sel G5, copy formula atau drag hingga sel G9.

Rumus penulisan untuk sel G5 : **=SUM(D5:F5) atau =D5+E5+F5** kemudian copy hingga sel G9

![](https://1.bp.blogspot.com/-Wqc0fDUoKzg/YCzBRsY_zhI/AAAAAAAACf0/-ScdQNa8DIY7S5tCRJ_pb1L5Rkd2aTpoACLcBGAsYHQ/s958/Screenshot_5.png)

**Menghitung Pajak**

Untuk menghitung pajak, gunakan fungsi HLOOKUP di sel H5, kemudian copy formula atau drag hingga sel H9, seperti gambar dibawah.

Rumus penulisan untuk sel H5 : **=HLOOKUP(B5;G14:I15;2)D5** kemudian copy hingga sel H9

![](https://1.bp.blogspot.com/-ig2Yhy8F6Oo/YCzBaWkcvFI/AAAAAAAACf8/FOTEzras7FMM3jiMnchXosiJnBKpDGSOQCLcBGAsYHQ/s959/Screenshot_6.png)

**Menghitung Gaji Bersih**

Untuk menghitung gaji bersih, gunakan fungsi SUM di sel i5, kemudian copy formula atau drag hingga sel i9, perhatikan gambar dibawah.

Rumus Penulisan untuk sel I5 : **=SUM(G5-H5) atau dengan =G5-H5** kemudian copy hingga sel I9

![](https://1.bp.blogspot.com/-oV4xblEknPw/YCzBwhcqIXI/AAAAAAAACgQ/n0RAKi7BHlkuu1BiUPhyVc8feTbtAu14ACLcBGAsYHQ/s958/Screenshot_7.png)

**Menghitung Total**

Langkah untuk perhitungan terakhir adalah menghitung total masing masing bagian yang telah dikerjakan sebelumnya, dengan menggunakan fungsi SUM pada sel D10.

Rumus penulisan untuk : 

**[sel D10] =SUM(D5:D9)**, 

**[sel E10] =SUM(E5:E9)**, 

**[sel F10] =SUM(F5:F9)**, 

**[sel G10] =SUM(G5-G9)**, 

**[sel H10] =SUM(H5:H9)**, 

**[sel i10] =SUM(I5:I9)**.

![](https://1.bp.blogspot.com/--2d4rBMRSeY/YCzB3rldEHI/AAAAAAAACgU/lXXmtEMLKLwDymyJhkrztVN4AzrT10l4gCLcBGAsYHQ/s958/Screenshot_8.png)

Hasil nya

![](https://1.bp.blogspot.com/--xwuNxev0Q8/YCzB-S3mzfI/AAAAAAAACgY/x8yz3OUiVsE_ByOL7becL7XlxS8I-RyCACLcBGAsYHQ/s960/Screenshot_9.png)


**Create Chart**
1. Select dari sel **B3** hingga **I10**.
2. Buka tools **insert**.
3. Pilih icon **Recommended Charts**.

![](https://1.bp.blogspot.com/-6SnxlN4v5jY/YCzCForMtmI/AAAAAAAACgc/D0_99jHCK6oWX_pc5dnvs_edt6sP1m4FQCLcBGAsYHQ/s962/Screenshot_10.png)

Pilihlah bagan charts yang kalian inginkan, lalu klik **OK**

![](https://1.bp.blogspot.com/-Pfeg2hZiyPY/YCzCMZVDzOI/AAAAAAAACgk/3UUHYgFLW-4E1k-a91WAMoA2ncgyqOTOQCLcBGAsYHQ/s628/Screenshot_11.png)


Kalian juga bisa memilih design untuk bagan chart sesuai dengan yang kalian inginkan pada tools design.

![](https://1.bp.blogspot.com/-PNvPY15IT4k/YCzCVBn0AhI/AAAAAAAACgo/9gsRZs9IxuYdciGLqoOZRcPeRr4A1JOlACLcBGAsYHQ/s1365/Screenshot_13.png)

Hasilnya

![](https://1.bp.blogspot.com/-Z1sKDa6fn88/YCzDMZvr93I/AAAAAAAAChA/BcPDRjyPU2oN8NZK1dzXK1pbOtBZRLoBwCLcBGAsYHQ/s1308/Screenshot_14.png)

![](https://1.bp.blogspot.com/-yGM00iOXqgc/YCzDJmahRpI/AAAAAAAACg8/sfZJ2k_AHtQBExSEWeC2Cv8zN_wsjyTuwCLcBGAsYHQ/s1303/Screenshot_12.png)

