**FTP (File Transfer Protocol)** adalah internet service yang dirancang untuk membuat sambungan ke server internet tertentu atau komputer, sehingga user dapat mengirimkan file ke komputer (download) atau mengirimkan file ke server (upload).

Sebelum melalukan konfigurasi silahkan instal terlebih dahulu WinSCP untuk melakukan pengujian. link download dari situs resminya https://winscp.net/eng/download.php

### 1. Login sebagai user/root.

### 2. Siapkan repositorinya.
> **nano etc/apt/sources.list**

### 3. Kemudian install paket _proFTP_.
> **apt-get install proftpd**

![](https://1.bp.blogspot.com/-DxRlzYiwCSQ/YEeTho3-pDI/AAAAAAAAA-I/_9j6_bVNaIMVbQOCuedxhPVc_gA6pCtWACLcBGAsYHQ/s620/1.png)

### 4. Buat user baru untuk mengakses ftp, Kemudian buat password dan selanjutnya tekan enter saja sampai bagian berikutnya, Lalu tekan y.
> **adduser (nama user)**

![](https://1.bp.blogspot.com/-xJYpxNAom0g/YEeTippfNGI/AAAAAAAAA-U/9cTYcygPYqURF-vhhgZYvkl9BkgRqaGwACLcBGAsYHQ/s620/2.png)

### 5. Pindah direktori ke proftpd.
> **cd /etc/proftpd**

![](https://1.bp.blogspot.com/-GKqlWeBYeqU/YEeTilSzoaI/AAAAAAAAA-Y/x50XgP2OHIoyowjNSnp7zNa8vqq7OIIawCLcBGAsYHQ/s620/3.png)

### 6. Lalu buat folder baru.
> **mkdir (nama folder)**

![](https://1.bp.blogspot.com/-1Eyo5lby2Mw/YEeTi2-r6GI/AAAAAAAAA-c/jKWnMH_e5D8RFMRgKCr77yqg2e-_8m0DgCLcBGAsYHQ/s620/4.png)

### 7. Kemudian ubah permissionnya.
> **chmod 655 (nama folder)**

![](https://1.bp.blogspot.com/-1CnbPxLAAQA/YEeTjn3F07I/AAAAAAAAA-g/gJktvcUVPbIVPrI1PyqtcWeV8BiweecaACLcBGAsYHQ/s620/5.png)

### 8. Selanjutnyabuat group.
> **addgroup (nama group)**

![](https://1.bp.blogspot.com/-qPJPoYC2fVc/YEeTkC5tM-I/AAAAAAAAA-k/dYBeICO3_F8bA4MpihdDV_-oiwcu0yPvQCLcBGAsYHQ/s620/6.png)

### 9. Kemudian restart FTPnya.
> **systemctl restart proftpd**

![](https://1.bp.blogspot.com/-Z3byjqDCwtw/YEeTkCiGCdI/AAAAAAAAA-o/z3M5xQliy9Q3jG04Let8FWvwIwj_DIKrQCLcBGAsYHQ/s620/7.png)

### 10. Jika sudah cek status FTP apakah running atau belum.
> **systemctl status proftpd**

![](https://1.bp.blogspot.com/-O32-xyhvN8k/YEeTkVIqDgI/AAAAAAAAA-s/YB1lE5m2dQsIAIt9ulLKO0Va2SJRO1EcgCLcBGAsYHQ/s620/8.png)


## Pengujian

### 1. Buka WinSCP yang sudah diinstall, Login dengan memasukan ip address pada bagian hostname, Masukkan username dan password yang telah dibuat.

![](https://1.bp.blogspot.com/-aaOiBIqqHIc/YEeTkzI88rI/AAAAAAAAA-w/UUTYlGc6Lt8VfZz08O15xcoaj7s_mTO4wCLcBGAsYHQ/s620/9.png)

### 2. Selanjutnya transfer file dari file manager ke FTP server dengan cara men-drag filenya.

![](https://1.bp.blogspot.com/-s51hHQvOaHE/YEeoGdQJlMI/AAAAAAAABAo/XOLoQMnn6yoEYhmOFq51ahCAI-S_I6iWgCLcBGAsYHQ/s620/10.png)

* Klik ok untuk men-transfer filenya.

![](https://1.bp.blogspot.com/-BvCEQ-T_GoI/YEeThq5-BaI/AAAAAAAAA-E/dNVtGXLyZU4avHmimQRyEmRzIH23eCgGgCLcBGAsYHQ/s620/11.png)

### 3. Kemudian buka FTP server pada browser dengan menuliskan ftp://ipaddress , Login dengan mengisikan username dan password yang telah dibuat.

![](https://1.bp.blogspot.com/-O1Eo0gk8Bo4/YEeoGErJYNI/AAAAAAAABAg/6ZeIUFa7rIEWMVq8vpto8Kqb-PORl6GwACLcBGAsYHQ/s620/13.png)

### 4. Jika sudah tampil file seperti ini, download file dengan meng-klik file dan klik ok.

![](https://1.bp.blogspot.com/-cLR5uS0GeXw/YEeoGarfrNI/AAAAAAAABAk/LQ0Jx2nA6PwXgTb2NOEp1u1o7jx4cbfAACLcBGAsYHQ/s620/14.png)
