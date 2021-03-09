**DNS (Domain Name Server)** adalah sebuah sistem yang menghubungkan Uniform Resource Locator (URL) dengan Internet Protocol Address (IP Address). Normalnya, untuk mengakses internet, Kita perlu mengetikkan IP Address sebuah website. Namun dengan DNS Kita hanya perlu mengingat nama domain dan memasukkannya dalam address bar.

DNS adalah sistem yang meringkas kegiatan tersebut. DNS akan menerjemahkan domain tersebut ke dalam IP Address yang komputer pahami. Misalkan, Kita ingin mengakses Google. Daripada harus menuliskan 172.217.0.142 ke dalam address bar, Kita hanya tinggal memasukkan alamat Google.com. Tanpa DNS, Kita harus mengetikkan IP Address secara lengkap ketika ingin mengunjungi sebuah website.

## Langkah - Langkah : 

### 1. Seperti biasa langkah awal yaitu, login sebagai user/root.

### 2. Siapkan repositorinya, Jika sudah kemudian update.
> **apt-get update**

### 3. Selajutnya install paket bind9.
> **apt-get install bind9**

![](https://1.bp.blogspot.com/-OqHpr5nXcXE/YEf8VFPX_rI/AAAAAAAABA8/MaPVOtGxhmo1Fcoz5q0x1AO9NdFDmCt8gCLcBGAsYHQ/s620/1.png)

### 4. Masuk ke file hostname, isi dengan hostname yang ingin digunakan untuk dns, tekan _ctrl+x_, lalu _y_, kemudian _enter_.
> **nano /etc/hostname**


![](https://1.bp.blogspot.com/-5k1mRPqkjKo/YEf8W1alb1I/AAAAAAAABBU/CDp4xLTLoVAqFSI0MlG9Pqq7MJaAviSTwCLcBGAsYHQ/s620/2.png)

### 5. Kemudian masuk ke file hosts, Lalu edit menjadi ip address dns dan hostname yang sesuai.
> **nano /etc/hosts**

![](https://1.bp.blogspot.com/-LkMbBGO-kMo/YEf8XM0hXtI/AAAAAAAABBY/odJqEfxC1x4XbOsXqcXb-tkm8vhwLo7vwCLcBGAsYHQ/s620/3.png)

### 6. Setelah itu masuk ke file interfaces, kemudian diisikan interface enp0s8 dengan ip address yang sesuai.
> **nano /etc/network/interfaces**

![](https://1.bp.blogspot.com/-J1S4t3xe8mM/YEf8XS4tk1I/AAAAAAAABBc/Xs-BFsOhYNI95lakZRYabQLJFUfIiGBbgCLcBGAsYHQ/s620/4.png)

### 7. Pindah direktori ke bind, Lalu ketik _ls_ untuk melihat file yang ada.
> **cd /etc/bind**

![](https://1.bp.blogspot.com/-9olimd_6-_Y/YEf8XuHEJNI/AAAAAAAABBg/X1HpwqQz2kkxp7itA8CuPPKi_U7bWyOIACLcBGAsYHQ/s620/5.png)

### 8. Kemudian copy file _db.127_ dan file _db.local_, Lalu _ls_ untuk melihat hasilnya.
> **cp db.127 (nama file)**

> **cp db.local (nama file)**

![](https://1.bp.blogspot.com/-z1C5cgv2EzQ/YEf8X_zEq7I/AAAAAAAABBk/HTxjGyRuQsEfShxMtaRj0OIa6wsjmtmwwCLcBGAsYHQ/s620/6.png)

### 9. Masuk ke file named.conf.default.zones, Kemudian ubah 3 oktet ip nya menjadi 3 oktet pertama dari ip dns, serta ubah hostname menjadi dns yang digunakan dan ubah file menjadi file yang telah dicopy.
> **nano named.conf.default.zones**

![](https://1.bp.blogspot.com/-QAcA0vAnrcI/YEf8YMnB70I/AAAAAAAABBo/q-NRTDkFR_Etz_BIGiVAWyI06tp2wdNpgCLcBGAsYHQ/s620/7.png)

### 10. Selanjutnya masuk ke file db.23, Lalu ubah localhost menjadi hostname domain dan angka 1 adalah oktet terakhir.
> **nano db.23**

![](https://1.bp.blogspot.com/-qBcGxdgxM6g/YEf8YeL2wuI/AAAAAAAABBs/_icoHJObaT4TBNGghs2EQ4d88eg0czDzQCLcBGAsYHQ/s620/8.png)

### 11. Setelah itu masuk ke file db.domain, Ubah _localhost_ nya menjadi nama _domain_ dan _ip_ nya menjadi _ip address dns_.
> **nano db.domain**

![](https://1.bp.blogspot.com/-kCzrmazAy78/YEf8YpCVyzI/AAAAAAAABBw/gqhHt1zmuK02FFT4QaU8f8qvcYS8jClwgCLcBGAsYHQ/s620/9.png)

### 12.  Kemudian masuk ke file resolv.conf, dan ubah _nameserver_ menjadi _ip address_ dan _search_ menjadi _domain_.
> **nano /etc/resolv.conf**

![](https://1.bp.blogspot.com/-c0ZmFDv381U/YEf8VD8jmnI/AAAAAAAABA4/RAmTT3uKk6ElWGlGxTdCKsBCsf9h4TlYgCLcBGAsYHQ/s620/10.png)

### 13. Restart network hingga status ok.
> **/etc/init.d/networking restart**

![](https://1.bp.blogspot.com/-NObAtzW3DJE/YEf8VL-yoqI/AAAAAAAABBA/kevwdRPwxRw0SbX_MacNI4ytV2yLrPvegCLcBGAsYHQ/s620/11.png)

### 14. Cek dns apakah telah listen.
> **netstat -tulpen**

* Coba lakukan reboot jika belum muncul.

![](https://1.bp.blogspot.com/-HezgjyGjCgY/YEf8V0en_nI/AAAAAAAABBE/uSQoWexEht8iSFYeH1l6r_byZAm7CWpPQCLcBGAsYHQ/s620/12.png)

### 15. Instal paket dnsutils.
> **apt-get install dns-utils**


![](https://1.bp.blogspot.com/-wg5o6rpQ-N4/YEf8WHhXJyI/AAAAAAAABBI/SRa1vfKf1N4hVy8YN9WvNXQv7ieVmImtQCLcBGAsYHQ/s620/13.png)

### 16. Kemudian cek apakah dns sudah berhasil atau belum.
> **nslookup (ip address)**

![](https://1.bp.blogspot.com/-w5q3YgiRamQ/YEf8WHCMviI/AAAAAAAABBM/4OndIbw3UiY2hH8EFJOgbCtYd3Jb2s46gCLcBGAsYHQ/s620/14.png)

### 17. Coba lakukan cek sekali lagi, Jika hasilnya seperti ini maka sudah berhasil.
> **nslookup (domain name)**

![](https://1.bp.blogspot.com/-bRU5bDIsyMY/YEf8WtbBw0I/AAAAAAAABBQ/JIC8VGeUR0US4a4EqhAYMkpCBXvERFX6gCLcBGAsYHQ/s620/15.png)