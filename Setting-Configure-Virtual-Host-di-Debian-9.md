 Konfigurasi Virtual Host

1. Melakukan Setting terlebih dahulu network pada adapter 1 dan 2 dengan **Bridged Adapter**

![](https://1.bp.blogspot.com/-n9X669VF5bc/X8AG2EaGRdI/AAAAAAAACTw/1G5dAbTw5ns4wDftjlWcQ9egU_NeAQPlgCLcBGAsYHQ/s1013/Screenshot_32.png)

2. Login pada debian kalian

![](https://1.bp.blogspot.com/-Jm5plpTgZ7c/X7_6gBnY0NI/AAAAAAAACPg/YEt59ClgtAsbNfaABK6eZOafJUqDgsusgCLcBGAsYHQ/s566/Screenshot_1.png)

3. Menggunakan perintah **ifconfig** untuk melihat settingan IP Address pada server

![](https://1.bp.blogspot.com/-wkriwGCb9Q8/X7_6uhu7lBI/AAAAAAAACPk/I2u9hjizxfkpLROWFMHi4NQZcJ45NphggCLcBGAsYHQ/s619/Screenshot_20.png)

4. Kemudian install lynx dengan perintah **apt install lynx**, lalu ketik **y** dan **enter**

![](https://1.bp.blogspot.com/-JwI3ZBxgHKs/X7_7PdVUuwI/AAAAAAAACP4/iqoa2ohlyGYsoFC5SbXa8meWtJxy_2eTQCLcBGAsYHQ/s552/Screenshot_24.png)

5. Setelah itu buatlah folder menggunakan perintah **mkdir -p /var/www/namafolder.com/public_html**

![](https://1.bp.blogspot.com/-5u7JPXLKNbo/X7_7YIB9XlI/AAAAAAAACP8/hEWZVs3Zzt4YyorKqI4Qcc-10NyxP0_uACLcBGAsYHQ/s529/Screenshot_3.png)

6. Mengubah hak akses **/var/www menjadi 755** dengan menggunakan perintah **chmod -R 755 /var/ww**w

![](https://1.bp.blogspot.com/-eOUj8tNhcwU/X7_7ffdUdCI/AAAAAAAACQE/GhR2Ndmeq4YWJwiclzshPJd_QuXPbIGmACLcBGAsYHQ/s391/Screenshot_4.png)

7. Untuk masuk kedalam folder yang telah kita buat sebelumnya, gunakan perintah **cd /var/www/namafolder.com/public_html**

![](https://1.bp.blogspot.com/-D65yY8u-4nE/X7_7riuGTKI/AAAAAAAACQM/MMp_JS7M_CkVmmHsXkygoNYcwqdSo2TogCLcBGAsYHQ/s503/Screenshot_5.png)

8. Lalu buat file dengan perintah **touch namafile.html**

![](https://1.bp.blogspot.com/-eFRse2ELAio/X7_7zqt-Q1I/AAAAAAAACQQ/4aGJmaeOIbkpG6-5niO11VCBF4TBPL8wACLcBGAsYHQ/s501/Screenshot_6.png)

9. Masuklah kedalam file tersebut dengan perintah **nano namafile.html**

![](https://1.bp.blogspot.com/-WpD-EKRfiTc/X7_78g964tI/AAAAAAAACQY/RxAI9nkQaLcMid5jDbvvg3XkKsv4vAynwCLcBGAsYHQ/s498/Screenshot_7.png)

10. Gunakan tag html untuk membuat teks, dengan perintah **< h1 > kata apa saja yang ingin kalian ketik < / h1 >**

![](https://1.bp.blogspot.com/-jVGI6geAzQo/X7_8EppJ3dI/AAAAAAAACQc/6NHxN4TNSgAFo4lWFs48mld9g0MR-rlFQCLcBGAsYHQ/s798/Screenshot_8.png)

11. Keluar dari folder tersebut dengan perintah **cd ..**

![](https://1.bp.blogspot.com/-24iM4QjH8t4/X7_8Nz2OeuI/AAAAAAAACQk/UvNiTGby2X0gQgSGanT7UEjoYEf5Y86wwCLcBGAsYHQ/s418/Screenshot_9.png)

12. Lalu masuk kedalam folder yang lain menggunakan perintah **cd namafolder**

![](https://1.bp.blogspot.com/-E-fcIcVV_uc/X7_8VCeiFPI/AAAAAAAACQs/yZz3gxzXkUMW0vCpP8gl4KdikohK1dk2ACLcBGAsYHQ/s390/Screenshot_10.png)

13. Untuk membuka file yang telah kita buat sebelumnya, gunakan perintah **nano index.html**

![](https://1.bp.blogspot.com/-FVUrpFB2o4M/X7_8b-mQfhI/AAAAAAAACQw/NxYJ3xoTazg-PGdDEWmaJ87mpQFUhMh2QCLcBGAsYHQ/s483/Screenshot_11.png)

14. Gunakan tag html untuk membuat teks, dengan perintah **< h1 > kata apa saja yang kalian inginkan < / h1 >**

![](https://1.bp.blogspot.com/-AfMpU6lamXg/X7_8kBJHLwI/AAAAAAAACQ4/tVTmKZazTgIjGtSi8-xvxDIkBZAhp1eDwCLcBGAsYHQ/s679/Screenshot_12.png)

15. Masuklah kedalam folder dengan perintah **cd /etc/apache2** dan kedalam folder yang lainnya dengan perintah **cd sites-available**

![](https://1.bp.blogspot.com/-lSD9cqdoEx0/X7_8qoqyXaI/AAAAAAAACRA/vIT3BV1f76ksacOjuDsOHXVbm1-j2SSTACLcBGAsYHQ/s606/Screenshot_13.png)

16. Setelah itu menyalin file 000-default.conf ke file kita dengan menggunakan perintah **cp 000-default.conf namafile.conf**

![](https://1.bp.blogspot.com/-f_x6RKpS2Lg/X7_87HqtHEI/AAAAAAAACRU/8DLLnbyvAx8DZOoK2F7maE0JUXVrvqdlwCLcBGAsYHQ/s646/Screenshot_14.png)

![](https://1.bp.blogspot.com/-r4Ujr25KC3A/X8AInPoNMAI/AAAAAAAACT8/2_pDxUDPtI8lrdiJ0OLOGRXV4DCqi5XGQCLcBGAsYHQ/s632/Screenshot_15.png)

17. Lalu buka file yang telah dibuat sebelumnya dengan perintah **nano namafile.com**

![](https://1.bp.blogspot.com/-HraAOSnpvDI/X8ADpKIzXSI/AAAAAAAACTk/JxEOBAH6vXEtHGydsBfmCDnrteWpR3qpgCLcBGAsYHQ/s510/Screenshot_16.png)

18. Edit lah file seperti pada gambar dibawah ini, jika sudah save dengan tekan **ctrl+x** --> **y** --> **enter**

![](https://1.bp.blogspot.com/-DuHWYi0zTRI/X7_9OdmJkXI/AAAAAAAACRk/xULVd9BXHMI1udX1AoHbaJnCWHKVaHtdACLcBGAsYHQ/s683/Screenshot_17.png)

19. Masukkan perintah **cp (file yang ingin dicopy) (file yang dituju)** untuk meng-copy folder 1 ke folder 2

![](https://1.bp.blogspot.com/-Z9cyM7AlEaA/X7_9YNzX_9I/AAAAAAAACRw/WkSjSL95AuQVmjRk-c5xWm7gXqW6DYD9wCLcBGAsYHQ/s612/Screenshot_18.png)

20. Masuk ke dalam file kedua yang telah di buat sebelumnya dengan perintah **nano namafile.conf**

![](https://1.bp.blogspot.com/-jWDAQhpTtzQ/X7_9gqhcdBI/AAAAAAAACR4/sLhn5nww-wYsJJA_spZJFLXXos1HAzYBgCLcBGAsYHQ/s505/Screenshot_19.png)

21. Edit file tersebut seperti pada gambar dibawah ini, jika sudah save dengan **ctrl+x** --> **y** --> **enter**

![](https://1.bp.blogspot.com/-Po1RUiOUbGw/X7_9qAfq9YI/AAAAAAAACSE/vbPwIu0H-awUmptp6DFdmdZ2mSDx0z1FQCLcBGAsYHQ/s761/Screenshot_21.png)

22. Mengechek terlebih dahulu apakah service port 80 telah berjalan atau belum, dengan perintah **netstat -tlpn**

![](https://1.bp.blogspot.com/-tjVVf7Em5ak/X7___1EihoI/AAAAAAAACTY/2kpAt1hdzI8cKB9XXPu4TkX091wfysOlwCLcBGAsYHQ/s769/Screenshot_22.png)

23.Mengaktifkan virtal hostnya dengan perintah **a2ensite namafile.conf**

![](https://1.bp.blogspot.com/-QfbpMTeN8xw/X7_925MkKFI/AAAAAAAACSQ/XAaK2799s5USCFRgCdUBjKtW3ZHmxkBXwCLcBGAsYHQ/s563/Screenshot_23.png)

24. buka file /etc/hosts dengan perintah **nano /etc/hosts**
 
![](https://1.bp.blogspot.com/-MwNSmY8yWO8/X7_990ftrYI/AAAAAAAACSY/I-30vdEhXzIbIeTwfZ8kb2-3vAujvHNWwCLcBGAsYHQ/s781/Screenshot_25.png)

25. Memuat ulang apache2 nya dengan perintah **systemctl reload apache2**

![](https://1.bp.blogspot.com/-lA1k8el5bA0/X7__EQefmtI/AAAAAAAACS0/StZM6jMmQ5U4jDVRzw_aPfE25r9x0wnFwCLcBGAsYHQ/s575/Screenshot_31.png)

Test Pengujian 

1. Masuklah kedalam lynx kalian dengan perintah **lynx servername**

![](https://1.bp.blogspot.com/-xwaUGwIt2uA/X7__NxvydwI/AAAAAAAACS4/yNKcY45RWrMje8wW2-nWnU-eNSkaVSBTACLcBGAsYHQ/s491/Screenshot_26.png)

2. Seperti inilah keluaran tampilannya, jika ingin keluar kalian bisa tekan **Q** --> **Y**

![](https://1.bp.blogspot.com/-6N_27PYEKuM/X7__UYLKu9I/AAAAAAAACTA/npI35u6QJg4jEC7RXE6u3xz1bB7D6gI-wCLcBGAsYHQ/s779/Screenshot_27.png)

3.  Masuklah kedalam lynx kalian dengan perintah **lynx servername**

![](https://1.bp.blogspot.com/-ducWEP3S5Mg/X7__aeQksJI/AAAAAAAACTE/qVHWkIJC0r0bjgt2xXGE4HZzWZpP5hC8ACLcBGAsYHQ/s461/Screenshot_28.png)

4. Seperti inilah keluaran tampilannya, jika ingin keluar kalian bisa tekan **Q** --> **Y**

![](https://1.bp.blogspot.com/-jLFb_Gdo-84/X7__f5kR8DI/AAAAAAAACTM/YLRdXCFpzschjDsoM2Xtzk7zJs_zdIOSwCLcBGAsYHQ/s780/Screenshot_29.png)


