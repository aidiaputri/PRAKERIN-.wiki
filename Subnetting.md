**Apa itu subnetting ?**
Subnetting adalah proses untuk memecahkan atau membagi sebuat network menjadi beberapa network yang lebih kecil,
atau Subnetting merupakan sebuah teknik yang mengizinkan para administrator jaringan untuk
memanfaatkan 32 bit IP address yang tersedia dengan lebih efisien.

Teknik subnetting membuat skala jaringan lebih luas dan tidak dibatas oleh kelas-kelas IP (IP Classes) A, B dan C yang sudah di atur. Dengan subnetting, maka kita bisa membuat network dengan batasan host yang lebih realistis kebutuhan Subnetting menyediakan cara yang lebih fleksibel untuk menentukan bagian mana dari sebuah 32 bit IP address yang mewakili network ID dan bagian mana yang mewakili host ID. Dengan kelas-kelas IP address standart, hanya 3 kemungkinan network ID yang tersedia : 8 bit untuk kelas A, 16 bit untuk kelas B dan 24 bit untuk kelas C.

Kelas alamat : Kelas C

Subnet mask (biner) : 11111111.11111111.11111111.00000000

Subnet mask (desimal) : 255.255.255

**PERHITUNGAN SUBNET**

Rumus menghitung jumlah IP address dalam subnet mask

**2'(32-n), dimana n= prefix subnet**

Contoh:

1.	192.168.50.1/24

2(32-24) = 2^8 = 256

Range IP = 192.168.50.1 – 192.168.50.254

IP Host    = 192.168.50.1 – 192.168.50.254

Network = 192.168.50.0

Broadcast = 192.168.50.255

Subnetmask = 255.255.255 (256-256)=0

2.	192.168.54.1/25

2(32-25) = 2^7 = 128

Range IP = 192.168.54.1 – 192.168.54.126

IP Host    = 192.168.54.1 – 192.168.54.126

Network = 192.168.54.0

Broadcast = 192.168.54.127

Subnetmask = 255.255.255 (256-128)=128

3.	192.168.10.1/26

2(32-26) = 2^6 = 64

Range IP = 192.168.10.1 – 192.168.10.62

IP Host    = 192.168.10.1– 192.168.10.62

Network = 192.168.10.0

Broadcast = 192.168.10.64

Subnetmask = 255.255.255 (256-64)=192

4.	192.168.20.2/27

2(32-27) = 2^5 = 32

Range IP = 192.168.20.1 – 192.168.20.30

IP Host    = 192.168.20.1– 192.168.20.30

Network = 192.168.20.0

Broadcast = 192.168.20.31

Subnetmask = 255.255.255 (256-32)=224

5.	192.168.40.7/28

2(32-28) = 2^4 = 16

Range IP = 192.168.40.1 – 192.168.40.14

IP Host    = 192.168.40.1 – 192.168.40.14

Network = 192.168.40.0

Broadcast = 192.168.40.15

Subnetmask = 255.255.255 (256-16)=240




6.	192.168.60.2/29

2(32-29) = 2^3 = 8

Range IP = 192.168.60.1 – 192.168.60.6

IP Host    = 192.168.60.1 – 192.168.60.6

Network = 192.168.60.0

Broadcast = 192.168.60.7

Subnetmask = 255.255.255 (256-8)=248

7.	192.168.22.1/28

2(32-28) = 2^4 = 16

Range IP = 192.168.22.1 – 192.168.22.14

IP Host    = 192.168.22.1 – 192.168.22.14

Network = 192.168.22.0

Broadcast = 192.168.22.15

Subnetmask = 255.255.255 (256-16)=240

8.	172.16.0.1/25

2(32-25) = 2^7 = 128

Range IP = 172.16.0.1 – 172.16.0.126

IP Host    = 172.16.0.1 – 192.168.22.126

Network = 172.16.0.0

Broadcast = 172.16.0.127

Subnetmask = 255.255.255 (256-128)=128

9.	172.16.2.1/26

2(32-26) = 2^6 = 64

Range IP = 172.16.2.1 – 172.16.2.62

IP Host    = 172.16.2.1 – 172.16.2.62

Network = 172.16.2.1

Broadcast = 172.16.2.63

Subnetmask = 255.255.255 (256-64)=192

10.	172.16.1.1/27

2(32-27) = 2^6 = 32

Range IP = 172.16.1.1– 172.16.1.30

IP Host    = 172.16.1.1 – 172.16.1.30

Network = 172.16.1.0

Broadcast = 172.16.1.31

Subnetmask = 255.255.255 (256-32)=224

11.	192.168.20.1/28

2(32-28) = 2^4 = 16

Range IP = 192.168.20.1 – 192.168.20.14

IP Host    = 192.168.20.1 – 192.168.20.14

Network = 192.168.20.0

Broadcast = 192.168.20.15

Subnetmask = 255.255.255 (256-16)=240
