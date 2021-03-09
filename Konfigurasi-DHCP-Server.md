**DHCP (Dynamic Host Configuration Protocol)** adalah protokol yang dipakai untuk memudahkan penyebaran alamat IP (internet protocol) secara otomatis ke perangkat lainnya. Tanpanya, konfigurasi harus dilakukan secara manual pada setiap komputer supaya mendapatkan alamat IP yang berbeda. Hal ini tentu akan merepotkan dan menghabiskan banyak waktu.

Dalam jaringan komputer, terdapat istilah server dan client. DHCP server adalah sebuah perangkat yang bertugas untuk mengatur dan memberikan alamat IP secara otomatis kepada komputer client yang ada. Sementara itu, komputer /perangkat lain seperti handphone yang menerima alamat IP dari DHCP server disebut DHCP client. DHCP server biasanya memberikan alamat IP khusus yang dinamis pada setiap komputer client. Jadi, alamat IP yang dikirim oleh DHCP server dapat kadaluarsa pada waktu yang ditetapkan.

## Berikut langkah - langkah konfigurasi : 

### 1. Pertama siapkan repositori terlebih dahulu, Jika  sudah save menggunakan _ctrl x_, _y_, dan _enter_.
> **nano /etc/apt/sources.list**
 
![](https://1.bp.blogspot.com/-VUoi9z4609A/YEeBpcKrolI/AAAAAAAAA8k/_QIUyq1xmU8FotoDvYBRHSq-bwddNL34wCLcBGAsYHQ/s620/1.png)

![](https://1.bp.blogspot.com/-qwhX4shGRVw/YEeBr8QQ_GI/AAAAAAAAA9I/18z3U8LQXvk_qtANwbjiohUJrObBR8-jgCLcBGAsYHQ/s620/2.png)

### 2. Jika sudah update repositornya.
> **apt-get update**

![](https://1.bp.blogspot.com/-aYmipmSB7ik/YEeBsBigUBI/AAAAAAAAA9M/L1l5BA05NcYegBNMUjBZzAsVPsuMMh99ACLcBGAsYHQ/s620/3.png)

### 3. Kemudian install dhcp servernya.
> **apt-get install isc-dhcp-server**

![](https://1.bp.blogspot.com/-iiV9i1afOKk/YEeBsYdhB6I/AAAAAAAAA9Q/pVwgVtq7WAIn7Wkova4Xrx4YX6_IPpmLACLcBGAsYHQ/s620/4.png)

### 4. Lalu buka file dhcp.conf
> **nano /etc/dhcp/dhcpd.conf**

![](https://1.bp.blogspot.com/-dkU31xWXr-U/YEeBsiHKXhI/AAAAAAAAA9U/vAMJXc8TKzwLGVXLLefsA_MReR_dwjbpgCLcBGAsYHQ/s620/5.png)

* Edit pada bagian A slightly, Hilangkan tanda # dari subnet hingga }, Kemudian edit konfigurasi ip dan domain untuk dhcp server dengan menggunakan nomor absen atau sesuai keinginan yang dibutuhkan.

![](https://1.bp.blogspot.com/-EWAhr7x0fOg/YEeBs3MNPWI/AAAAAAAAA9Y/FiZXPr5i5-0IN2ALu0H6wRtUG0WHQ1_lgCLcBGAsYHQ/s620/6.png)

### 5. Kemudian buka file isc-dhcp-server.
> **nano /etc/default/isc-dhcp-server**

![](https://1.bp.blogspot.com/-DdBWvMr2GME/YEeBtCZ7KSI/AAAAAAAAA9c/1osy7idsqJglyDF8739XjK_D-PjbHHUIgCLcBGAsYHQ/s620/7.png)

* Edit bagian **interfaceipv4** isi dengan **enp0s8**.

![](https://1.bp.blogspot.com/-ceHs7mdYUU0/YEeBtEZYOwI/AAAAAAAAA9g/2JtUXkxociAU91YBmOfDq-LVw8Wwzwx8QCLcBGAsYHQ/s620/8.png)

### 6. Selanjutnya buka file interfaces. 
> **nano /etc/network/interfaces**

![](https://1.bp.blogspot.com/-iqTQgifrL08/YEeBtsqCG1I/AAAAAAAAA9k/uyqti8cZuMQel5MkFHU_sEWw0v0axWoWwCLcBGAsYHQ/s620/9.png)

* Lalu tambahkan interface enp0s8 isi dengan ip address dan gateway yang sesuai.

![](https://1.bp.blogspot.com/-8857-BencWs/YEeBpgypdSI/AAAAAAAAA8o/enqYSZkrIK493F0E4_RUKM73zx8_hIMbQCLcBGAsYHQ/s620/10.png)

### 7. Kemudian masuk ke file resolv.conf.
> **nano /etc/resolv.conf**

![](https://1.bp.blogspot.com/-KBO3dCAn7Kw/YEeBpWZeCLI/AAAAAAAAA8g/MhNTTvtRGnEwxkk6T838sS2QjsTFJfrNQCLcBGAsYHQ/s620/11.png)

* Edit nameserver sesuai dengan ip address dhcp dan edit searchnya dengan hostnamenya.

![](https://1.bp.blogspot.com/-S7qFX3szID0/YEeBqavyl7I/AAAAAAAAA8s/SwptD3t7FqM9xD4ZZFzT8itm5JfGe3aawCLcBGAsYHQ/s620/12.png)

### 8. Setelah itu restart network hingga statusnya ok.
> **/etc/init.d/networking restart**

* Cek konfigurasi sebelumnya, Jika terdapat masalah.

![](https://1.bp.blogspot.com/-eASqPhSYKPQ/YEeBqkfcRWI/AAAAAAAAA8w/S14L_ivo6o4CThQsEsVtwbDt-4S4YwQAACLcBGAsYHQ/s620/13.png)

### 9. Kemudian reboot sistemnya.
> **systemctl reboot**

![](https://1.bp.blogspot.com/-zup2dbtCY6g/YEeBqqHFFoI/AAAAAAAAA80/BmLNGoG5TnYMxEebeux05LRdei2KP2xowCLcBGAsYHQ/s620/14.png)

### 10. Lalu restart dhcp servernya.
> **systemctl restart isc-dhcp-server**

* Jika saat merestart terjadi masalah ketik **journalctl -x** untuk melihat letak errornya, kemudian perbaiki.

![](https://1.bp.blogspot.com/-aH_QqKxg8Pk/YEeBrDqhXeI/AAAAAAAAA84/uzFLhYYI5cA-Gvyt0W1igB3O1g7E6iIogCLcBGAsYHQ/s620/15.png)

### 11. Cek status dhcp server apakah sudah aktif atau belum.
> **systemctl status isc-dhcp-server**

![](https://1.bp.blogspot.com/-bytszR91t0c/YEeBrGqEp0I/AAAAAAAAA88/_0nNSUon9q8j1OH9tmJu_w_gWePyNam2gCLcBGAsYHQ/s620/16.png)

## Pengujian

* Untuk perngujian disini menggunakan debian 9.5 dengan tampilan GUI. 

### 1. Buka komputer client kemudian lihat detail networknya.

![](https://1.bp.blogspot.com/-SpAEinRgtVw/YEeBrS1COII/AAAAAAAAA9A/OPgojGbtfK41r_EhcLUj17h4hePpvd5GQCLcBGAsYHQ/s620/17.png)

### 2. Bisa dilihat client telah mendapatkan ip address dari dhcp server yang telah dibuat.

![](https://1.bp.blogspot.com/-DJ0g8lVJRoo/YEeBr-9zZKI/AAAAAAAAA9E/rjrSeACyJG0bIfTHK15eWhFjRRUX9CmOACLcBGAsYHQ/s620/18.png)