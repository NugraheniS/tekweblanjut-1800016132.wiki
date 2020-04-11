### Memulai Angular

1. Membuat project baru Angular dengan menggunakan command line (cmd) NodeJs dengan perintah berikut:
   ```
   ng new buku-alamat
   ```
2. Sehingga menghasilkan output seperti berikut :  
   ```
   Would you like to add Angular routing? (y/N). 
   ```
   Ketik y (yes) untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.
3. Kemudian akan muncul pertanyaan Which stylesheet format would you like to use? 

   Pilih CSS untuk membuat pengaturan style desain menggunakan CSS.
4. Setelah selesai akan menghasilkan folder baru bernama buku-alamat. Arahkan terminal kedalam folder yang baru saja 
   dibuat dengan cara menuliskan perintah : 
   ```
   cd buku-alamat
   ```
5. Lalu masuk kedalam folder aplikasi Angular tulislah perintah : 
   ``` 
    ng s 
   ```
   atau 
   ``` 
   ng serve
   ```
   seperti pada gambar berikut:
6. Setelah itu jika proses berhasil akan muncul informasi Compiled successfully. Kemudian buka browser dan arahkan ke 
   alamat localhost:4200. Berikut gambar aplikasi Angular yang berhasil dibuat : 
   
   Berikut struktur file pada Angular :
   ``` 
   + e2e
   + node_modules
   + src
   + app
    - app-routing-module.ts
    - app.component.css
    - app.component.html
    - app.component.spec.ts
    - app.component.ts
    - app.module.ts
   + assets
   + environments 
   ``` 
   
### Memasang Template

1. Pastikan terminal sudah mengarah pada folder project Angular yang sebelumnya sudah dibuat. Jika server sebelumnya masih 
   berjalan, tekan Ctrl+C untuk menghentikan server Angular yang berjalan. Lalu mengintegrasikan material desain kedalam 
   project Angular dengan menuliskan perintah berikut :
   ```
   ng add @angular/material
   ```
2. Selanjutnya pilih tema yang akan digunakan dari 4 pilihan tema yang diberikan dalam material desain.

#### Menerapkan Template dalam Aplikasi

1. Masuk modul kedalam modul app.module.ts dengan membuka file app.module.ts dan import modul maerial desain seperti 
   berikut:
   
2. Kemudian memasukkan komponen material desain kedalam file app.component.html dengan menghapus semua yang ada pada file 
   tersebut kemudian ganti dengan komponen toolbar seperti berikut:
  
   Sehingga hasilnya menjadi seperti ini : 

### Membuat Desain UI
#### Membuat Toolbar

Selanjutnya menambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut: 
1. Tambahkan CSS pada file app.component.css dengan kode seperti berikut :

2. Kemudian tambahkan modul komponen Button pada app.module.ts
 
3. Setelah itu tambahkan button pada app.component.html didalam Toolbar

### Membuat Card Daftar Alamat

Selanjutnya membuat card daftar alamat yang digunakan untuk menampilkan data alamat. Komponen yang digunakan adalah : 
```
Card, List, Icon, dan Button.
```
1. Masukkan komponen Card, List, dan Icon kedalam app.module.ts

2. Selanjutnya buat desain card pada app.component.html. Diama gambar pada matListAvatar mengarah pada folder src/assets 
   sehingga tambahkan gambar dengan nama avatar.png agar gambar muncul sebagai avatar pada list yang dibuat.

3. Kemudian tambahkan CSS pada app.component.css. 

### Membuat List Menu

Membuat List Menu untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah tombol ditekan. Dimana daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE.

1. Tambahkan kode pada app.module.ts dengan kode seperti berikut :

2. Kemudian tambahkan kode pada app.component.html.

### Dialog Penambahan Alamat

Selanjutnya menggunakan MatDialog untuk menambahkan data baru. Berikut langkah menambahkan dialog : 
1. Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts.

2. Kemudian buat Component baru untuk membuat desain dialog dengan menuliskan perintah berikut : 
   ```
   ng generate component tambah-alamat
   ```

3. Setelah selesai komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. 

4. Lalu tambahkan komponen pada atribut EntryComponents yang ada pada app.module.ts.
   
5. Selanjutnya membuat desain HTML untuk menambahkan alamat baru pada file tambah-alamat/tambah-alamat.component.html.
 
6. Kemudian tambahkan perintah untuk menampilkan dialog dengan menambahkan kode pada file app.component.ts. 

7. Setelah itu tambahkan trigger pada tombol TAMBAH ALAMAT pada Toolbar dengan menambahkan perintah 
   (click)="tambahAlamat()" pada file app.component.html.

### Dialog Detail Alamat

Selanjutnya membuat dialog detail alamat untuk menampilkan data alamat secara detail. Berikut langkah membuat dialog detailnya : 

1. Buat komponen baru dengan menuliskan perintah berikut : 
   ```
   ng generate component detail-alamat
   ```
2. Tambahkan kode HTML pada detail-alamat.component.html.

3. Kemudian tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. Lalu tambahkan juga 
   komponen DetailAlamatComponent pada app.component.ts dan buat fungsi untuk membuka dialog.

4. Selanjutnya panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.

### Membuat Dialog Konfirmasi Hapus Data

Selanjutnya membuat dialog konfirmasi yang diperlukan ketika pengguna akan menghapus data. Berikut langkah membuat dialog konfirmasinya : 
 
1. Buat komponen dialog-konfirmasi menggunakan perintah seperti berikut : 
   ```
   ng g c dialog-konfirmasi
   ```
2. Kemudian tambahkan DialogKonfirmasiComponent pada atribut entryComponents dalam file app.module.ts. Lalu Import 
   komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.

3. Tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
 
4. Setelah itu tambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts 

Sehingga hasilnya seperti berikut : 

### Membuat API menggunakan Codeigniter

#### Instalasi Codeigniter
Framework PHP yang akan digunakan untuk membuat API adalah Codeigniter. Hal ini dipilih untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Berikut langkah untuk membuat API menggunakan Codeigniter :  

1. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi lalu 
   pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.

2. Pastikan isi folder rest-api seperti berikut :

#### Mengatur Koneksi HTTP Angular
Selanjutnya membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Berikut langkah untuk melakukan pengaturan koneksi HTTP pada angular : 

1. Pasang modul HTTP pada app.module.ts seperti berikut:

2. Selanjutnya membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.
   ```
   ng g service api
   ```
3. Kemudian tuliskan kode pada file api.service.ts.

4. Selanjutnya adalah membuat fungsi pada api.service.ts.

5. Lalu memanggil data pada server melalui komponen app.component.ts dengan menambahkan kode berikut pada file   
   app.component.ts.

6. Kemudian jalankan aplikasi Angular lalu periksa halaman console pada browser yaitu pada bagian Network.
   Jika permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server sesuai dengan 
   yang diharapkan akan muncul seperti berikut :  






   
