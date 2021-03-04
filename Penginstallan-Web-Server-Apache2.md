
![](https://user-images.githubusercontent.com/78775747/108833898-04f25500-7600-11eb-8d94-741cd01a4e9d.jpg)

Apache adalah salah satu dari jenis-jenis webserver yang dapat dijalankan di berbagai sistem operasi seperti Linux,Unix,Microsoft Windows dan lain-lain yang digunakan untuk melakukan pengaturan fasilitas web menggunakan sebuah protokol yang disebut HTTP(Hypertext Transfer Protocol) Adapun kelebihan dan kekurangan webserver apache :

# Kelebihan
1.Open-source dan gratis, bahkan untuk tujuan komersial.

2.Software yang andal dan stabil.

3.Patch keamanan yang terus-menerus diperbarui.

4.Fleksibel karena memiliki struktur berbasis modul.

5.Kemudahan konfigurasi dan tidak sulit bagi pemula.


# Kekurangan
1.Terjadi gangguan pada performa jika suatu website menerima traffic dengan jumlah sangat tinggi.

2.Terlalu banyak opsi konfigurasi yang bisa mengarah ke rentannya keamanan.

Login terlebih dahulu

Selanjutnya install apache dengan memasukan perintah
# 1. Langkah awal silahkan Login.

![](https://1.bp.blogspot.com/-OX0xxtAcaUk/YDOWJA_2xpI/AAAAAAAAAwg/dx7wuGS7l_8wZdoK6tyk_tAbYR0X4OdjwCLcBGAsYHQ/s1360/1.png)

# 2. Masukan repository dahulu ketik, *nano /etc/apt/sources.list*, tambahkan respository seperti dikotak merah.

![](https://1.bp.blogspot.com/-cUUHvUHWcF8/YDOWMXiEScI/AAAAAAAAAxI/ZuH9Ma00uHYiAcWEPICUREprzvyglR1pACLcBGAsYHQ/s1360/2.png)

![](https://1.bp.blogspot.com/-DDzHOr2dNic/YDOWMXwU61I/AAAAAAAAAxM/Sxcf_pux5KsFwg4CoRNNTKgqR7tYaepJwCLcBGAsYHQ/s1306/3.png)

# 4. Jika sudah Ketik, *apt-get update*.

![](https://1.bp.blogspot.com/-K-twfZ-b5a8/YDOWMhld40I/AAAAAAAAAxQ/JDcmQAAF1PYEO9YloQQ0Lk_scs_L9BFHACLcBGAsYHQ/s1360/4.png)

# 5. Kemudian ketik, *apt-get install apache2* dan tambahkan huruf *y* seperti dikotak merah.

![](https://1.bp.blogspot.com/-Qr4-LfOC5pE/YDOWNKCPnYI/AAAAAAAAAxU/RearmO20pW442hIuALB_szI9GlrzIvnzwCLcBGAsYHQ/s1360/5.png)

# 6. Lalu buka browser ketik alamat ip server kalian untuk mengecek server berfungsi atau tidak.

![](https://1.bp.blogspot.com/-y7CFNX_WJ5s/YDOWNy6nIHI/AAAAAAAAAxk/rwast8S-NskOszAHRbqvpFZCOXWSBpNFACLcBGAsYHQ/s1360/9.png)

# 7. Setelah itu jika ingin membuat folder masuk ke, *cd /var/www/* dan *ls -lah* untuk melihat isi direktori.

![](https://1.bp.blogspot.com/-a68g_-kR7YE/YDOWI75Y-1I/AAAAAAAAAwc/zth1BseVNbsLWeWN-I3MDb6M--91IEvCQCLcBGAsYHQ/s1360/10.png)

# 8. Kemudian *mkdir -p (nama folder)*.

![](https://1.bp.blogspot.com/-_f86pmEgkjo/YDOWNXKekfI/AAAAAAAAAxc/oNTYOr6YIwk-JStCvH6lZgDXh_I6S0DggCLcBGAsYHQ/s1360/7.png)

# 9. Selanjutnya untuk mengubah file permission, *chmod -R 755 (nama file)*.

![](https://1.bp.blogspot.com/-fvZzz2NqzDU/YDOWJ4UN45I/AAAAAAAAAwo/vzLFbeQLYPcXGQwomXFd19jrDiqOUlmswCLcBGAsYHQ/s1360/12.png)

# 10. Kemudian, *cd(nama file)*, *filetest.txt.* untuk melihat file direkrotinya.

![](https://1.bp.blogspot.com/-mzU6A7dXpUQ/YDOWKZoSOZI/AAAAAAAAAws/Xqo6u-QR-D852BN8JJtrVugUzx74oA80wCLcBGAsYHQ/s1360/13.png)

# 11. Jika sudah masuk ke file direktori tambahkan nama file seperti dibawah.

![](https://1.bp.blogspot.com/-0MQWHF-ry8M/YDOWKiUNIjI/AAAAAAAAAww/UiRq-l6R3V8z6Tjra186PCi-yxM66vdyACLcBGAsYHQ/s1360/14.png)

# 12. Kemudian ketik, *cd /etc/apache2*, *cd sites-available* untuk masuk kedalam folder dan *ls -lah* untuk melihat file direktorinya.

![](https://1.bp.blogspot.com/-hpXu2f443l4/YDOWK2qrSYI/AAAAAAAAAw0/wvAb7OX_ypkY7ovxXVQWTkOjFzL3YwTHACLcBGAsYHQ/s1360/15.png)

# 13. *cp 000-default.conf (nama file).conf* untuk mencopy file.

![](https://1.bp.blogspot.com/-sDeL5apH294/YDOWLIdZCVI/AAAAAAAAAw4/5vSURl0L4q4w43kcS1XRPBVi_IhrP5IUQCLcBGAsYHQ/s1360/16.png)

# 14. Kemudian *nano (nama file).conf* tambahkan nama file disamping html.

![](https://1.bp.blogspot.com/-TkcCVyF5DPc/YDOWLjYUbjI/AAAAAAAAAw8/sfMOQWTW9dgl8dirBY7JFKuEemgramIrwCLcBGAsYHQ/s1360/17.png)

# 15. Lalu reload dengan *systemctl reload apache2*.

![](https://1.bp.blogspot.com/-Es-D1WOjSUk/YDOWL3WLQGI/AAAAAAAAAxE/LawOcw0JvjUq9DfgaIBw4KG01HfaeZ2RwCLcBGAsYHQ/s1360/19.png)

# 16. Kemudian masuk ke *cd /var/www/*, *mv sumsang -t html*, dan *ls -lah*.

![](https://1.bp.blogspot.com/-pObh6CitoRs/YDOWL1M7fMI/AAAAAAAAAxA/S7HnkGZUEq0SUgHuINHKA_xUB4aJPtuCgCLcBGAsYHQ/s1360/18.png)

# 17. Setelah itu masuk ke folder, *cd html* dan *ls -lah* untuk melihat isi folder yang ada

![](https://1.bp.blogspot.com/-yPUmfonZWKE/YDOWOBKm82I/AAAAAAAAAxo/ypWyqOnVMm0m2e8gBMAouW7_mg5gQF7OwCLcBGAsYHQ/s1360/Screenshot_1.png)

# 18. Kemudian reload lagi dengan, *systemctl reload apache2*

![](https://1.bp.blogspot.com/-Es-D1WOjSUk/YDOWL3WLQGI/AAAAAAAAAxE/LawOcw0JvjUq9DfgaIBw4KG01HfaeZ2RwCLcBGAsYHQ/s1360/19.png)

# 19. Lalu buka browser lagi ketik alamat IP server kalian seperti tadi untuk mengecek sistem berhasil atau tidak, kemudian jika berhasil klik *Filetest.txt*

![](https://1.bp.blogspot.com/-_oiTFVtluCk/YDOWOfz2PhI/AAAAAAAAAxs/YmbeuD5eu3EDgg-yXL3g_4DFhO64wAM1QCLcBGAsYHQ/s1360/Screenshot_2.png)

![](https://1.bp.blogspot.com/-qhd-tX7wn70/YDOWOs08iyI/AAAAAAAAAxw/BH1fTo_gGoQ8MS6dscWUt0Hsz7YW8YpjgCLcBGAsYHQ/s1360/Screenshot_3.png)