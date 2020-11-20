 1. Buatlah user dengan divisinya masing - masing dan 5 file laporan disetiap foldernya, dengan permission yang tepat, sesuai user dan groupnya masing - masing, dengan chmod dan user (user, group. other atau ugo)

Divisi 1 

Group : Komisaris

Folder : CEO

User : 1

Divisi 2 

Group : Manajer Keuangan

Folder : Keuangan

User : 3



A. Divisi 1

1. Membuat user dengan perintah **useradd**

![](https://1.bp.blogspot.com/-Hs_lVDszubI/X7bCNVZaD8I/AAAAAAAACHU/b-lJuNya8pktYYczcMQTN1e1za-Ac9FMQCLcBGAsYHQ/s418/Screenshot_1.png)


2. Membuat group dengan perintah **groupadd**,

   Membuat folder / direktori dengan perintah **mkdir**

![](https://1.bp.blogspot.com/-tyVSO9Rw0IQ/X7bCj-EnINI/AAAAAAAACHg/NUKy8YJGcdssLAHqOcn7jDYVLkB_35RgwCLcBGAsYHQ/s388/Screenshot_2.png)


4. Setelah itu, daftarkan folder tersebut sebagai home direktori dari user yang telah dibuat dengan perintah **usermod - a namauser -d namafolder -G namagroup**

![](https://1.bp.blogspot.com/-U-UR6NhvBpA/X7bDsVz7oLI/AAAAAAAACHs/r-ngt_J-tZY1ph2cgfZZpChqn4Fdq2lzQCLcBGAsYHQ/s556/Screenshot_3.png)


5. Lihatlah daftar group dan user dengan perintah **cat /etc/group** 

![](https://1.bp.blogspot.com/-1pRGgxk6MtU/X7bD8j7_lXI/AAAAAAAACH0/IwhA6Uh5lSslu-cfIxTgem_BuhsB40oQACLcBGAsYHQ/s394/Screenshot_4.png)

![](https://1.bp.blogspot.com/-fWnzpG3kn2k/X7bD-N2KuVI/AAAAAAAACH4/saKK9hCy8o8ztFpIlksmnKH0C-f4hDNrACLcBGAsYHQ/s307/Screenshot_5.png)



6. Kemudian buatlah 5 file dalam folder tersebut dengan menggunakan perintah **touch**, Lalu lihatlah hasilnya dengan perintah **ls** 

![](https://1.bp.blogspot.com/-Zdy0O_9JKHg/X7bETDLQA1I/AAAAAAAACIE/5Te1FcJ2n1kXlxxd85sDSMqtbgbqkaJkgCLcBGAsYHQ/s694/Screenshot_6.png)


7. Kita ubah permission file sebelumnya menggunakan perintah **chmod ugo+rwx namafile**, Kemudian cek dengan menggunakan perintah **ls-lah**

 ![](https://1.bp.blogspot.com/-GqOTjTSpkhY/X7bEdat1OmI/AAAAAAAACII/FzqyL5ShdYIAW0HONX3fXV77XQsQjSgUACLcBGAsYHQ/s520/Screenshot_7.png)


8. Lalu kita akan mengubah kepemilikan file / folder ke user lain dengan perintah chown dan cek dengan perintah **ls -lah**

![](https://1.bp.blogspot.com/-smIhpokX8BI/X7bElVCpVcI/AAAAAAAACIQ/IUx-koepicQ_VvJMEaR-OAzR39dtRLjdQCLcBGAsYHQ/s664/Screenshot_8.png)


9. Lakukan pengujian :
    - Masukkan perintah **su username**
    - Masukkan perintah **nano namafile**

![](https://1.bp.blogspot.com/-Bh4BuvHj_OI/X7bEx8vSWZI/AAAAAAAACIY/-diItjfwfzATKTrlP9PNJo6pISir5eZMACLcBGAsYHQ/s577/Screenshot_9.png)


10. Maka disitu terdapat pemberitahuan **'Directory '.' is not writable'**, berarti user poetri tidak memiliki akses untuk menulis dan hanya user yang telah terdaftar saja yang bisa menulis

![](https://1.bp.blogspot.com/-re28RgC6TjQ/X7bE5N1c9dI/AAAAAAAACIg/Qg1WGOtGl0Yiv9scu_d5NwthhDRXg19cwCLcBGAsYHQ/s784/Screenshot_10.png)


11. Masukkan perintah **chgrp namagroup namafile** untuk mengubah kepemilikkan group terhadap file atau folder

![](https://1.bp.blogspot.com/-odq4UDRQOWE/X7bFDxjb96I/AAAAAAAACIo/DKe5WmQATU0IOk_wbQgmvi5-KLxUX0oyQCLcBGAsYHQ/s521/Screenshot_11.png)




B. Divisi 2

1. Membuat user dengan perintah **useradd**

![](https://1.bp.blogspot.com/-QeNTUlPIomk/X7bFOpLPlRI/AAAAAAAACIw/iRkfkULEVOESKYD-onvIXuSKmQ-2SLTZwCLcBGAsYHQ/s394/Screenshot_12.png)


2. Membuat group dengan perintah **groupadd**
   Membuat folder / direktori dengan perintah **mkdir**

![](https://1.bp.blogspot.com/-_XALdkZxaTY/X7d1MFV78HI/AAAAAAAACJA/T1eVlD0OgJcJDsvXYUtpScfKpIpz3V-bQCLcBGAsYHQ/s424/Screenshot_13.png)


4. Setelah itu, daftarkan folder tersebut sebagai home direktori dari user yang telah dibuat dengan perintah **usermod - a namauser -d namafolder -G namagroup**

![](https://1.bp.blogspot.com/-O9-DiB6h5mc/X7d1Z8rqenI/AAAAAAAACJE/qmcmtJyF0IkBHQeWo3WJP1HjaXrLZobEQCLcBGAsYHQ/s623/Screenshot_14.png)


5. Lihatlah daftar group dan user dengan perintah **cat /etc/group** 

![](https://1.bp.blogspot.com/-7Pq6IxEzeWQ/X7d2AUKkVcI/AAAAAAAACJQ/qKt3fYEjbJM5jhbiZSXEld0O6-sL7uapACLcBGAsYHQ/s344/Screenshot_15.png)

![](https://1.bp.blogspot.com/-q7hw8cWMilM/X7d2AYOM7UI/AAAAAAAACJU/4CIjU15AJZ0c6pyHlo6QB7vWCBu7qBCCwCLcBGAsYHQ/s408/Screenshot_16.png)



6. Kemudian buatlah 5 file dalam folder tersebut dengan menggunakan perintah **touch**, Lalu lihatlah hasilnya dengan perintah **ls** 

![](https://1.bp.blogspot.com/-5TDoIMnev2o/X7d2pXQqCaI/AAAAAAAACJg/vSyXt4nltFoZvACwaI01UNBNv2lZSMyZACLcBGAsYHQ/s670/Screenshot_17.png)


7. Kita ubah permission file **Laporan_Tr1.txt** dengan perintah **chmod u+x,g+w,o+x Laporan_Tr1.txt** , Kemudian cek dengan menggunakan perintah **ls -lah**

![](https://1.bp.blogspot.com/-NcL5eiRw_nE/X7d22_lmHaI/AAAAAAAACJk/QDJ56vC91BwXuYAhABmKL3bWcnFc8HrTwCLcBGAsYHQ/s601/Screenshot_18.png)


8. Lalu kita ubah kepemilikkan file / folder ke user lain dengan perintah **chown** dan cek dengan perintah **ls -lah**

![](https://1.bp.blogspot.com/-YZhwm7jIUBA/X7d3BbL0qII/AAAAAAAACJo/rHW-GtssWA096WiVwrS8-E2uTSrBBl1PACLcBGAsYHQ/s623/Screenshot_19.png)


9. Lakukan pengujian :
    - Masukkan perintah **su namauser**
    - Masukkan perintah **nano namafile**

![](https://1.bp.blogspot.com/-dVtsPx40F94/X7d3P0TouSI/AAAAAAAACJs/4f3oEkHkbksltjriLac0rPFzlWY0Kbp1wCLcBGAsYHQ/s592/Screenshot_20.png)


10. Maka ada pemberitahuan bahwa **'File 'Laporan_Tr1.txt' is unwritable'**, yang berarti user icha tidak memiliki akses untuk menulis, kecuali user root memberi akses kepada user atmajaya untuk menulis

![](https://1.bp.blogspot.com/-S1v5n-Zyw5Q/X7d3u89PMOI/AAAAAAAACJ4/xcE5ScpJeCcesLywEQirhUKo-NbJLRx0ACLcBGAsYHQ/s756/Screenshot_21.png)




