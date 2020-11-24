Berikut langkah-langkah penginstalan :



1. Pertama-tama login lah pada debian kalian masing-masing

![](https://1.bp.blogspot.com/-P-0EL3ommPA/X7x4hEDDPyI/AAAAAAAACPQ/bwYzj-Y_R6Mb5yKDD3lXDt1pU1PcaluGACLcBGAsYHQ/s566/Screenshot_1.png)




2. lalu untuk memastikan apakah kita terhubung internet, kita lakukan **ping google.com**

![](https://1.bp.blogspot.com/-_beusy-zE_s/X7vaFUvpKkI/AAAAAAAACMk/65DATCUcRbwn36IKqX_zFW74H3euUEhMwCLcBGAsYHQ/s669/Screenshot_2.png)    


3. Kemudian install packet apache web server pada debian server, dengan perintah **apt install apache2 -y**

![](https://1.bp.blogspot.com/-EX-wNjuAw-I/X7vaL_o7ydI/AAAAAAAACMo/lePDy_26IeAlcuzYDOZCHOBHFR_syBXXQCLcBGAsYHQ/s405/Screenshot_3.png)


-  tunggu hingga proses installasi selesai.

![](https://1.bp.blogspot.com/-GnbZg7uJl3A/X7xxvVfAlmI/AAAAAAAACM8/Fw4dW66fBus1Ulc-nt-N58_6Z8S2JGvDQCLcBGAsYHQ/s800/Screenshot_4.png)


4. Setelah instalasi selesai cek status apakah telah siap untuk melakukan koneksi atau belum, dengan perintah **systemctl status apache2**

![](https://1.bp.blogspot.com/-MElKe20vS5A/X7x3iCtxgUI/AAAAAAAACPA/LuzkbdcMhR8fc8WRQmfJWZwHoA3obSHXQCLcBGAsYHQ/s734/Screenshot_5.png)


5. Kemudian untuk memverifikasi bahwa semuanya berfungsi dengan benar, buka browser lalu ketikkan alamat IP server kalian, dan kalian akan melihat halaman awal default apache seperti pada gambar dibawah.

![](https://1.bp.blogspot.com/-39rkjmYCeyM/X7xyxB7Sl7I/AAAAAAAACNQ/857sJN-AkdIUC6PrefUWAjU8e4xCrak3gCLcBGAsYHQ/s1281/Screenshot_6.png)


6. Lalu masuklah kedalam folder apache menggunakan perintah **cd /etc/apache2**, dan masukkan perintah **ls -lah** untuk menampilkan seluruh file.

![](https://1.bp.blogspot.com/-5_p47F190fQ/X7x0uWi0zyI/AAAAAAAACNw/lCwAe1DqxY8kRIU4hkyu3rUar5LjEtCewCLcBGAsYHQ/s459/Screenshot_16.png)

7.  Kemudian gunakan perintah **cd sites-available** untuk masuk kedalam folder, dan gunakan perintah **ls -lah** untuk menampilkan seluruh file.

![](https://1.bp.blogspot.com/-J674R8fhHEw/X7x3AHdgKEI/AAAAAAAACOk/bvHJKU8tQho14_h6r5RrQes2AvYqAL5RACLcBGAsYHQ/s459/Screenshot_7.png)


8. Setelah itu untuk menampilkan konten file atau output dari suatu perintah dalam halaman 000-default.conf, gunakan perintah **less 000-default.conf**

![](https://1.bp.blogspot.com/-jJv83-sjCU8/X7x2oSZrBJI/AAAAAAAACOU/SLpTyZxT86wbMiVRiiCrBRGEL04SqNrLQCLcBGAsYHQ/s647/Screenshot_9.png)


9. Lalu untuk menampilkan konten file atau output dari suatu perintah dalam halaman default-ssl.conf, gunakan perintah **less default-ssl.conf**

![](https://1.bp.blogspot.com/-q7F5YSHOkvY/X7x20XESb-I/AAAAAAAACOc/k_esd_wfH8oQDXqmTqoCvOJeh00MKPYjgCLcBGAsYHQ/s538/Screenshot_11.png)


- ini hasilnya..

![](https://1.bp.blogspot.com/-4OqwV-NtMpM/X7x20M2KhVI/AAAAAAAACOY/v9jiUuDrqx8HHDwtN1xKEVzEBx9JGDpqACLcBGAsYHQ/s726/Screenshot_10.png)


10. Kemudian keluarlah dari folder sites-available dengan perintah **cd ..** ,  dan masukkan perintah **ls -lah** untuk menampilkan seluruh file.

![](https://1.bp.blogspot.com/-K3h3ohe1wto/X7x3MDapRpI/AAAAAAAACOw/73U5t_QfljQ1F-Rx4Iz86n4O9qL5SANfQCLcBGAsYHQ/s476/Screenshot_12.png)


11. Lalu gunakan perintah **cd sites-enabled** untuk masuk kedalam folder sites-enabled, dan gunakan  perintah **ls -lah** untuk menampilkan seluruh file.

![](https://1.bp.blogspot.com/-V22QGdvObzs/X7x3VDqsBAI/AAAAAAAACO4/AputqtySnYohCJjf7hAyLj-ZvnNSJNE9wCLcBGAsYHQ/s782/Screenshot_13.png)

12. Setelah itu lihat lah isi file 000-default.conf, dengan menggunakan perintah **cat 000-default.conf**

![](https://1.bp.blogspot.com/-WXTTxu5ttJU/X7x3bBaNhHI/AAAAAAAACO8/S3PFH3ihEpE14P3xDrrUQABNYs84bm1UgCLcBGAsYHQ/s663/Screenshot_14.png)     
