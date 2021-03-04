# Permission Hak Akses & Kepemilikan
**CHMOD** adalah kependekan dari CHange MODe, atau terjemahan bebasnya adalah merubah mode. Mode disini adalah mode akses dari suatu file / direktori di sistem operasi Linux. Chmod berfungsi untuk mengatur hak akses atau permission terhadap suatu file/direktori kepada user, group dan other. Ada tiga jenis hak akses yang biasanya dipakai chmod beserta simbolnya, yaitu:

* r = read
* w = write
* x = execute

Setiap file dan folder mempunyai kepemilikan yaitu owner dan group. Sedangkan others digunakan untuk user yang tidak menjadi pemilik serta tidak di dalam group yang sama. Semua file yang ada di dalam Linux mempunyai tiga tipe user

* user = Semua user yang membuat dan memiliki file/direktori.
* group = Semua user merupakan anggota dari group yang sama.
* others = Semua user lain di dalam sistem yang bukan owner atau member dari sebuah group.

Jadi kepemilikan file linux menjadi
> Ugo . u yaitu user . g yaitu group dan o yaitu other.

Dan permission file linux akan seperti ini
> d rwx rwx rwx

**d** diartikan sebagai direktori, **rwx pertama** merupakan permission untuk **user** , **rwx kedua** merupakan permission untuk group , **rwx ketiga** merupakan permission untuk **other** dan tanda - yang berarti **tidak ada permission**.

Perintah chmod juga dapat menggunakan angka/numerik untuk mendeklarasikan tipe hak akses yang diinginkan.

* 0 = — = No permission
* 1 = –x = Execute
* 2 = -w- = Write
* 3 = -wx = Write and Execute
* 4 = r– = Read
* 5 = r-x = Read and Execute
* 6 = rw- = Read and Write
* 7 = rwx = Read, Write, and Execute

Atau 7 berasal dari 1+2+4 yang artinya 1 (execute), 2 (write), 4 (read) jadi 7 menjadi (execute, write, dan read).

# Tugas

### 1. Pertama login terlebih dahulu .
![](https://1.bp.blogspot.com/-2Ocv982s5mM/YEEnYC5252I/AAAAAAAAA14/BGcl3eIzKvQ3HvH7rfx7e__sgDGFHP-BwCLcBGAsYHQ/s620/0.png)

### 2. selanjutnya buat user.
> **useradd(nama user)**

![](https://1.bp.blogspot.com/-M8g-HuYkQrE/YEEnYFuqm7I/AAAAAAAAA18/7MjuSKOp7bkS37NmX69b92i2_Ic3K7pnwCLcBGAsYHQ/s620/1.png)

### 3. kemudian buat group.
> **groupadd(nama group)**

![](https://1.bp.blogspot.com/-mK20oR46BKg/YEEnYGs-j0I/AAAAAAAAA2A/vMUtOxuXpEU3IriyTbFLOZCD_kZKgxHpQCLcBGAsYHQ/s620/2.png)

### 4. Setelah itu buat folder baru.
> **mkdir -p(nama folder)**

![](https://1.bp.blogspot.com/-rzvAqsB4zog/YEEnY7bHdRI/AAAAAAAAA2E/JUt75XjuFWAUgl0BdXhq8nwfljI-1-1pACLcBGAsYHQ/s620/3.png)

### 5. Lalu bagi user yang telat dibuat, kedalam grup yang berbeda.

![](https://1.bp.blogspot.com/-aumX0z4iWWo/YEEnZCLaVSI/AAAAAAAAA2I/86i46cAnMSkUDJtjcPBOHgvyGE7m2yUawCLcBGAsYHQ/s620/4.png)

### 6. kemudian cek user yang telah ditambahkan ke grup.
> **cat /etc/group**

![](https://1.bp.blogspot.com/-ltw9jfkqKQU/YEEnZY8nSzI/AAAAAAAAA2M/Fl-7MgFt2m0ZMF6aoQmFVcuq8EIm506MwCLcBGAsYHQ/s620/5.png)

* Bisa dilihat, User telah ditambahkan digroup.

![](https://1.bp.blogspot.com/-hHhfAo4YV4o/YEEnZ38-jjI/AAAAAAAAA2Q/q0vzFZ-OAwI4AELFqRPiaKg4Sa4YVL-uwCLcBGAsYHQ/s620/6.png)

### 7. Kemudian masuk ke folder baru, Lalu buat file baru.
> **touch(filename.txt)**
* Lakukan pada setiap folder.

![](https://1.bp.blogspot.com/-7QQpzQFJob8/YEEnZzEKVLI/AAAAAAAAA2U/B-er8fFBB_Up1IWGhWejtVaVNUK58d9DQCLcBGAsYHQ/s620/7.png)

![](https://1.bp.blogspot.com/-J4up7P3CXGY/YEEnaIy6RvI/AAAAAAAAA2Y/aB23XRXZv_sXFHzULtZlvJTnS_dG2uaTACLcBGAsYHQ/s620/8.png)

![](https://1.bp.blogspot.com/-Ixb9RqKP3Bs/YEEnaeiudcI/AAAAAAAAA2c/CgxfXI8OgqEpdpkVaD_MYW8RMYHk2-VIACLcBGAsYHQ/s620/9.png)


# g+w filename

### 1. Pertama pindah direktori.
> **cd (namagroup)**

> **ls -lah**

![](https://1.bp.blogspot.com/-oAv1GEDKptE/YEEoViytyQI/AAAAAAAAA24/03EHmaSSVygdEvn-xQ5LNIdRso1w41J-gCLcBGAsYHQ/s620/1.png)

### 2. Lalu ubah permission file.
> **chmod g+w (namafile).txt**

![](https://1.bp.blogspot.com/-iY754W_8uoA/YEEoVi2Tn6I/AAAAAAAAA20/wyjc7pt3p50Jx2abaeZd0faZVrrcnp3hwCLcBGAsYHQ/s620/2.png)

### 3. Kemudian ubah kepemilikan file.
> **chown -R (nama user):(nama grup) (nama file)**

![](https://1.bp.blogspot.com/-rfXDKtxOMgo/YEEoVpii37I/AAAAAAAAA28/Tgspn2Trem4q4P5EtkNxLcZXNoZp4d-hACLcBGAsYHQ/s620/3.png)

### 4. Masuk sebagai user untuk mengetes permission dan kepemilikan.
> **su (nama user)**

> **nano (nama file).txt**

![](https://1.bp.blogspot.com/-uxF32znljWo/YEEoWjJ6b4I/AAAAAAAAA3A/IbFqJDLAqegT2CoGaE4IblxSkuJLGSYPACLcBGAsYHQ/s620/4.png)

### 5. Kemudian coba edit filenya lalu save dengan _ctrl x_, tekan _y_, kemudian _enter_. File dapat disimpan karena telah mendapat hak akses dan diedit oleh pemilik folder.

![](https://1.bp.blogspot.com/-mJoe_vaQ1RE/YEEoXFGxwgI/AAAAAAAAA3E/PStrrdO7_pw_J_aZK4EOE76hG0wA6TVGACLcBGAsYHQ/s620/5.png)

### 6. Coba untuk mengeditnya dengan _user yang berbeda group_.
> **su (nama user)**

> **nano (nama file).txt**

![](https://1.bp.blogspot.com/-Xu1a6sm2baY/YEEoXKt30iI/AAAAAAAAA3I/qPxPgzCV3y8wIVhM0VaZbYZsY7wSoIVnACLcBGAsYHQ/s620/6.png)

### 7. Kemudian jika disave akan error permission denied.

![](https://1.bp.blogspot.com/-Gm1x9WpwOQ0/YEEoXZpBPPI/AAAAAAAAA3M/hXutWgjgI7QvmFj6uloIcwyRH64CwdcmQCLcBGAsYHQ/s620/7.png)


# g-wx filename

### 1. Pertama masuk ke direktori.
> **cd (nama folder)**

> **ls -lah**

![](https://1.bp.blogspot.com/-gLCZLPhIz6k/YEEpA85zY9I/AAAAAAAAA3k/fRRV7TImvL80OhLXZ9WGe2FR0cEf0YlIQCLcBGAsYHQ/s620/1.png)

### 2. Ubah hak akses.
> **chmod g+wx (nama file)**

![](https://1.bp.blogspot.com/-Tl1XQ82nzlc/YEEpA4yRYgI/AAAAAAAAA3g/yFVtt_JB24wRoPrmde9Kk51n07OJtenCQCLcBGAsYHQ/s620/2.png)

### 3. Ubah lagi hak aksesnya.
> **chmod g-wx (nama file)**

![](https://1.bp.blogspot.com/-6dmyc_136_s/YEEpA8M03sI/AAAAAAAAA3o/02XkAUykrRIBkWaNMjxYtVu7ss7AWLTCQCLcBGAsYHQ/s620/3.png)

### 4. Kemudian ubah kepemilikan.
> **chown (nama user):(nama group)(nama file)**

> **ls -lah**

![](https://1.bp.blogspot.com/-Sst-JV3JRvc/YEEpB-aDxiI/AAAAAAAAA3s/kjiOOyCPrvA0WcjuUPRNnRJcVvZJh1nOACLcBGAsYHQ/s620/4.png)

### 5. Selanjutnya tes edit file, Masuk sebagain pemegang kepemilikan file.
> **su (nama user)**

> **nano (nama file).txt**

![](https://1.bp.blogspot.com/-SFQW25vhH_c/YEEpCMIO8CI/AAAAAAAAA3w/guveRLGDzp4kGiZvubsOOug1aN3tsj5NwCLcBGAsYHQ/s620/5.png)

### 6. Jika _is not writable_ berati file dapat diedit.

![](https://1.bp.blogspot.com/-LczdxdHZk4Y/YEEpCLexbLI/AAAAAAAAA30/9Y2HY4B6FuA4EpARUFvcegJYmx0cWXtUACLcBGAsYHQ/s620/6.png)

7. Selanjutnya coba _user yang berbeda_ group dan coba edit filenya.
> **su (nama user)**

> **nano (nama file).txt**

![](https://1.bp.blogspot.com/-COQVFFdRy-Y/YEEpCv4iGpI/AAAAAAAAA34/s_hfKbrkyjoRVWcGsvER4oeEJC7YI3lAgCLcBGAsYHQ/s620/7.png)

8. Disini dikatakan _is unwritable_ yang berarti file tidak dapat diedit, karena tidak mendapatkan hak akse.

![](https://1.bp.blogspot.com/-IkW1z1bwlEc/YEEpDK2X5GI/AAAAAAAAA38/Itn8AuTm0-E3YWu3KTYyWAwIJtvDJRyHwCLcBGAsYHQ/s620/8.png)


# o+w

### 1. Pertama masuk ke direktori
> **cd (nama group)**

> **ls -lah**

![](https://1.bp.blogspot.com/-O7PARBSYX3k/YEEpo9WfExI/AAAAAAAAA4Y/fW8HTdl9XBcwKvTgYwMh2WvtLkFECsISwCLcBGAsYHQ/s620/1.png)

### 2. Ubah kepemilikan file
> **chown (nama user):(nama group) (nama file).txt**

> **ls -lah**

![](https://1.bp.blogspot.com/-eaN7nV8USTE/YEEpo70YPcI/AAAAAAAAA4c/vvwLWP_0nQkQAnjkQM_QAGsNrjaaZ-xHgCLcBGAsYHQ/s620/2.png)

### 3. Ubah permission file
> **chmod o+w (nama file).txt**

> **ls -lah**

![](https://1.bp.blogspot.com/-K163maj5jvA/YEEpo1qVQII/AAAAAAAAA4U/PHHT6uqN_O4cEe5Js62UzcztPzdD9xdbgCLcBGAsYHQ/s620/3.png)

### 4. Masuk sebagai _user yang berbeda_
> **su nama user**

> **nano (nama file).txt**

![](https://1.bp.blogspot.com/-xPnLnAwHX1s/YEEpp_FTK4I/AAAAAAAAA4g/PIzkCEQXnpctWe764wCDg_zwhPinzlUDACLcBGAsYHQ/s620/4.png)

### 5.  _is not writable_ berarti file dapat diedit.

![](https://1.bp.blogspot.com/-orPD2UyNLnc/YEEpqPxiaiI/AAAAAAAAA4k/bSwHKEy4p4Ezou3JYZ21I1Sgge6KXPHMgCLcBGAsYHQ/s620/5.png)

### 6. Kemudian coba masuk sebagai user yang sama.
> **su (nama user)**

> **nano (nama file).txt**

![](https://1.bp.blogspot.com/-dw6Vghpj0eg/YEEpqOGSfyI/AAAAAAAAA4o/YxIb5aEkj7o9O3MnKJRaceXzcuzaMrT8QCLcBGAsYHQ/s620/6.png)

### 7. _is unwritable_ yang berarti file tidak dapat diedit, karena tidak mendapat hak akses kepemilikan.

![](https://1.bp.blogspot.com/-ZTuDA6Zh9zs/YEEpqshQ3YI/AAAAAAAAA4s/InQ1sCYEpBgZj7oh7tcSR9aNVz9ZT38hQCLcBGAsYHQ/s620/7.png)


# o-rwx

### 1. Pertama masuk ke direktori utama.
> **cd ..**

> **ls -lah**

![](https://1.bp.blogspot.com/-rD577dC6NT4/YEEqZv13L5I/AAAAAAAAA5I/yD2j6FB9rxMmDUFJGHauF6Ll8aElustJgCLcBGAsYHQ/s620/1.png)

### 2. Kemudian ubah permission folder.
> **chmod o-rwx (nama group)**

> **ls -lah**

![](https://1.bp.blogspot.com/-gCtuiZTSj-s/YEEqZk797SI/AAAAAAAAA5E/cBGcHtdDRtkkRjpvnEfcz7dTnFUUgtvHgCLcBGAsYHQ/s620/2.png)

### 3. Masuk ke folder yang telah diubah permissionnya, kemudian masuk sebagai user yang berbeda.
> **su (nama user)**

> **nano (nama file).txt**

![](https://1.bp.blogspot.com/-v1-S8Mi97cI/YEEqZzZMJTI/AAAAAAAAA5M/HrnugP7SF6wtzO8zy2DhCfdQwn3xUjLAACLcBGAsYHQ/s620/3.png)

### 4. _permission denied_ dimana user yang diluar grup tidak mendapatkan akses read, write dan execute.

![](https://1.bp.blogspot.com/-wxSwUtpsGoo/YEEqatLgdwI/AAAAAAAAA5Q/h32C1EIv2qIPJldU2bU4Exl6BtOw5kG-wCLcBGAsYHQ/s620/4.png)