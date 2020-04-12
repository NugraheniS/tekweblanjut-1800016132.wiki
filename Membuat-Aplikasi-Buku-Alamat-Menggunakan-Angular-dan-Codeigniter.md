### 1. Instalasi Angular

Sebelum memulai menggunakan Angular hal pertama yang harus dilakukan yaitu melakukan instalasi NodeJs dan Angular terlebih dahulu.

### 2. Memulai Angular

Setelah selesai melakukan instalasi selanjutnya membuat project baru Angular dengan menggunakan command line (cmd)/terminal dengan perintah berikut:
```
ng new buku-alamat
```
Sehingga menghasilkan output seperti berikut :  
```
Would you like to add Angular routing? (y/N). 
```
Lalu Ketik y (yes) untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.
Kemudian akan muncul pertanyaan Which stylesheet format would you like to use? 

![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/4.0.jpg)

Pilih CSS untuk membuat pengaturan style desain menggunakan CSS.

Setelah selesai akan menghasilkan folder baru bernama buku-alamat. Kemudian arahkan terminal kedalam folder yang baru saja 
dibuat dengan cara menuliskan perintah : 
```
cd buku-alamat
```
Lalu jalankan project tersebut dengan menuliskan perintah : 
``` 
ng s 
```
atau 
``` 
ng serve
```

![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/4.1.jpg)

Setelah itu jika proses berhasil akan muncul informasi Compiled successfully. Kemudian buka browser dan arahkan ke 
alamat localhost:4200. Berikut gambar aplikasi Angular yang berhasil dibuat : 
   
![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/4.2.jpg)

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
   
### 3. Memasang Template

Secara default Angular tidak menyedikan template, sehingga pada poject ini akan dibuat menggunakan Material Desain dari Google sebagai framework UI. Material desain dapat diakses melalui http://material.angular.io. 

![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/5.0.jpg)

Untuk mengintegrasikan material desain kedalam project Angular gunakan perintah berikut :

Yang pertama pastikan terminal sudah mengarah pada folder project Angular yang sebelumnya sudah dibuat. Jika server sebelumnya masih berjalan tekan Ctrl+C untuk menghentikan server Angular yang berjalan. Lalu mengintegrasikan material desain kedalam project Angular dengan menuliskan perintah berikut :
```
ng add @angular/material
```
Selanjutnya pilih tema yang akan digunakan dari 4 pilihan tema yang diberikan dalam material desain.

![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/5.2.jpg)


#### Menerapkan Template dalam Aplikasi

Selanjutnya menerapkan template dengan masuk kedalam modul **app.module.ts** dengan membuka file app.module.ts dan import modul material desain hingga seperti berikut:

![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/5.3.jpg)

Kemudian masukan komponen material desain kedalam file **app.component.html** dengan menghapus semua yang ada pada file 
tersebut lalu ganti dengan komponen toolbar seperti berikut:

```
<mat-toolbar color="primary">
  Aplikasi Buku Alamat
</mat-toolbar>
```  
Sehingga hasilnya menjadi seperti ini : 

![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/5.6.jpg)

### 4. Membuat Desain UI

Selanjutnya menambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. 
Yang pertama tambahkan CSS pada file **app.component.css** dengan kode seperti berikut :
```
.spacer {
	flex-grow: 1;
}
```
Kemudian tambahkan modul komponen Button pada **app.module.ts**.
```
...
...
import {MatToolbarModule} from '@angular/material/toolbar';
import {MatButtonModule} from '@angular/material/button';
...
.
.
imports: [
BrowserModule,
AppRoutingModule,
BrowserAnimationsModule,
MatToolbarModule,   
MatButtonModule,
MatCardModule,
]
```
Sehingga seperti berikut : 

![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/7.1.jpg)
 
Setelah itu tambahkan button pada **app.component.html** didalam Toolbar
```
<mat-toolbar color="primary">
<span>
Aplikasi Buku Alamat
</span>
<span class="spacer"></span>
<button mat-button>Tambah Alamat</button>
</mat-toolbar>
```

### 5. Membuat Card Daftar Alamat

Selanjutnya membuat card daftar alamat yang digunakan untuk menampilkan data alamat. Komponen yang digunakan adalah : 
```
Card, List, Icon, dan Button.
```
Pertama masukkan komponen Card, List, dan Icon kedalam **app.module.ts**.
```
...
import {MatCardModule} from '@angular/material/card';
import {MatListModule} from '@angular/material/list';
import {MatIconModule} from '@angular/material/icon';
...
.
.
imports: [
..
MatCardModule,
MatListModule,
MatIconModule,
]
```
Sehingga seperti berikut :

![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/8.0.jpg)

Selanjutnya buat desain card pada **app.component.html**. Dimana gambar pada matListAvatar mengarah pada folder src/assets 
dan tambahkan gambar sesuai dengan nama avatarnya agar gambar muncul sebagai avatar pada list yang dibuat.
```
<div class="container">
<mat-card>
<mat-card-header>
  <mat-card-title>Daftar Alamat</mat-card-title>
</mat-card-header>
<mat-card-content>
  <mat-list>
    <mat-list-item>
      <img matListAvatar src="assets/avatar.png" alt="...">
      <h3 matLine> Nama Lengkap </h3>
      <p matLine>
        <span> nama@domain.com </span>           
      </p>           
    </mat-list-item>
  </mat-list>
 </mat-card-content>
</mat-card>
</div>
```
Kemudian tambahkan CSS pada **app.component.css**. 
```
.container{
padding: 50px 100px 50px 100px;
}
```
Sehingga hasilnya seperti ini : 

![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/8.5.jpeg)

#### Membuat List Menu

Membuat List Menu untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah tombol ditekan. Dimana daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE.

![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/8.6.jpg)

Yang pertama tambahkan kode pada **app.module.ts** dengan kode seperti berikut :
```
...
import {MatMenuModule} from '@angular/material/menu';
..
.
.

@NgModule({
  ...
  imports: [
    ...
    MatMenuModule
  ],
  ...
})
```
Kemudian tambahkan kode pada **app.component.html**.
```
 <mat-list>
        <mat-list-item>
          ...
          .
          .
          <button mat-icon-button [matMenuTriggerFor]="menu">
            <mat-icon>more_vert</mat-icon>
          </button>
          <mat-menu #menu="matMenu">
            <button mat-menu-item>Detail</button>
            <button mat-menu-item>Edit</button>
            <button mat-menu-item>Delete</button>
          </mat-menu>
        </mat-list-item>
 </mat-list>
```

### 6. Dialog Penambahan Alamat

Selanjutnya menggunakan MatDialog untuk menambahkan data baru dengan menambahkan modul MatDialog, MatFormField, dan MatInput pada **app.module.ts**.
```
 import {MatDialogModule} from '@angular/material/dialog';
 import {MatFormFieldModule} from '@angular/material/form-field';
 import {MatInputModule} from '@angular/material/input';
 ...
 @NgModule({
  ...
  imports: [
    ...
    MatDialogModule,
    MatFormFieldModule,
    MatInputModule,
    ...
  ],
 ...
 })
```

Kemudian buat Component baru untuk membuat desain dialog dengan menuliskan perintah berikut : 
```
ng generate component tambah-alamat
```
![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/9.1.jpg)

Setelah selesai komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada **app.module.ts**. 
```
 ...
 import { TambahAlamatComponent } from './tambah-alamat/tambah-alamat.component';
 @NgModule({
  declarations: [
    AppComponent,
    TambahAlamatComponent
  ],
  ...
 })
```

Lalu tambahkan komponen pada atribut `EntryComponents` yang ada pada **app.module.ts**.
```
 @NgModule({
 ...
 entryComponents:[
    TambahAlamatComponent
  ]
  ...
  })
```   
Selanjutnya membuat desain HTML untuk menambahkan alamat baru pada file **tambah-alamat/tambah-alamat.component.html**.
```
<h3 mat-dialog-title>Tambah Alamat Baru</h3>
<div mat-dialog-content>
    <mat-form-field style="width: 100%;">
        <mat-label>Nama</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Alamat</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Kota</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Propinsi</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Kode Pos</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Nomer HP</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Email</mat-label>
        <input matInput >
    </mat-form-field>
</div>
<mat-dialog-actions>
    <span class="spacer"></span>
    <button mat-button mat-dialog-close>Batal</button>    
    <button mat-raised-button color="primary" [mat-dialog-close]="true">Simpan</button>
  </mat-dialog-actions>
``` 
Kemudian tambahkan perintah untuk menampilkan dialog dengan menambahkan kode pada file **app.component.ts **.
```
import { Component } from '@angular/core';
 //import modul dialog
 import {MatDialog, MatDialogRef, MAT_DIALOG_DATA} from '@angular/material/dialog';
 //import halaman dialog yang sudah dibuat pada tahap sebelumnya
import {TambahAlamatComponent} from './tambah-alamat/tambah-alamat.component';
@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  constructor(
  public dialog:MatDialog //menambahkan variabel dialog
  ){}
  //fungsi untuk menampilkan dialog penambahan alamat baru
  buatAlamat()
  {
		const dialogRef = this.dialog.open(TambahAlamatComponent, {
			width: '450px',      
		});
		dialogRef.afterClosed().subscribe(result => {
			console.log('Dialog ditutup');     
		});
  	}
}
```
Perintah tersebut akan memanggil **tambahAlamatComponent** yang akan ditampilkan ke dalam dialog.

Setelah itu tambahkan trigger pada tombol TAMBAH ALAMAT pada Toolbar dengan menambahkan perintah   (click)="tambahAlamat()" pada file **app.component.html**.
```
 <mat-toolbar color="primary">
  <span>
    Aplikasi Buku Alamat
  </span>
  <span class="spacer"></span>
  <button mat-button (click)="buatAlamat()">Tambah Alamat</button>
</mat-toolbar>
```
![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/9.5.jpg)

Sehingga hasinya seperti berikut : 

![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/9.7.jpg)

### 7. Dialog Detail Alamat

Selanjutnya membuat dialog detail alamat untuk menampilkan data alamat secara detail apabila tombol detail di klik pada bagian list menu. Berikut langkah membuat dialog detailnya : 

Yang pertama buat komponen baru dengan menuliskan perintah berikut : 
```
ng generate component detail-alamat
```
![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/10.0.jpg)

Lalu tambahkan kode HTML pada **detail-alamat.component.html**.
```
<h3 mat-dialog-title>Haryanto Effendi</h3>
<div mat-dialog-content>
<mat-list>
    <h3 matSubheader>Detail Alamat</h3>
    <mat-list-item>
        <mat-icon matListIcon>call</mat-icon>
        <h3 mat-line>087730300127</h3>
        <mat-divider></mat-divider>
    </mat-list-item>
    <mat-list-item>
        <mat-icon matListIcon>email</mat-icon>
        <h3 mat-line>email@domain.com</h3>
        <mat-divider></mat-divider>
    </mat-list-item>
    <mat-list-item>
        <mat-icon matListIcon>place</mat-icon>
        <h3 mat-line>Jl. Gaza no 34</h3>
        <p mat-line>Kota Yogyakarta</p>
        <p mat-line>Daerah Istimewa Yogyakarta</p>
        <mat-divider></mat-divider>
    </mat-list-item>
</mat-list>
</div>
<mat-dialog-actions>
    <span class="spacer"></span>
    <button mat-button mat-dialog-close>Tutup</button>
  </mat-dialog-actions>
```

Kemudian tambahkan komponen `DetailAlamatComponent` pada `EntryComponents` dalam file **app.module.ts**. Lalu tambahkan juga komponen `DetailAlamatComponent` pada **app.component.ts** dan buat fungsi untuk membuka dialog.
```
...
import {DetailAlamatComponent} from './detail-alamat/detail-alamat.component';
...
export class AppComponent {
  constructor(public dialog:MatDialog){}
  ...
  //membuka dialog detail alamat
	  detailAlamat()
	  {
	    const dialogRef = this.dialog.open(DetailAlamatComponent, {
	      width: '450px',      
	    });	
	    dialogRef.afterClosed().subscribe(result => {
	      console.log('The dialog was closed');     
	    });
	  }
}
```
Selanjutnya panggil fungsi `detailAlamat()` melalui tombol DETAIL pada list menu **app.component.html.**
```
 ...
  <mat-menu #menu="matMenu">
            <button mat-menu-item (click)="detailAlamat()">Detail</button>
            <button mat-menu-item>Edit</button>
            <button mat-menu-item>Delete</button>
 </mat-menu>
 ...
```
![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/10.4.jpg)

Sehingga hasilnya seperti berikut : 

![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/10.5.jpg)

#### Membuat Dialog Konfirmasi Hapus Data

Selanjutnya membuat dialog konfirmasi yang diperlukan ketika pengguna akan menghapus data yang berfungsi untuk memastikan bahwa pengguna benar-benar akan menghapus data.  
Berikut langkah membuat dialog konfirmasinya : 
 
Langkah pertama buat komponen dialog-konfirmasi menggunakan perintah seperti berikut : 
```
ng g c dialog-konfirmasi
```
Kemudian tambahkan `DialogKonfirmasiComponent` pada atribut `entryComponents` dalam file **app.module.ts.** Lalu Import 
komponen `DialogKonfirmasiComponent` pada **app.component.ts** dan tambahkan fungsi untuk menampilkan dialog.
```
...
 import {DialogKonfirmasiComponent} from './dialog-konfirmasi/dialog-konfirmasi.component';
 .
 .
 ...
 konfirmasiHapus()
 {
		const dialogRef = this.dialog.open(DialogKonfirmasiComponent, {
			width: '450px',      
		});
		dialogRef.afterClosed().subscribe(result => {
			if(result == true)
			{
				console.log('Menghapus data');
			}
		});
 }
 ...
```
Lalu tambahkan kode HTML pada file **dialog-konfirmasi/dialog-konfirmasi.html.**

![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/10.8.jpg)
 
Setelah itu tambahkan fungsi `konfirmasi()` pada **dialog-konfirmasi/dialog-konfirmasi.ts **
```
...
 import { MatDialogRef} from '@angular/material/dialog';
 .
 .
 .
 konfirmasi()
  {
    	this.dialogRef.close(true);
  }
```
Sehingga hasilnya seperti berikut : 

![](https://github.com/NugraheniS/tekweblanjut-1800016132/blob/master/Pictures/10.12.jpg)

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






   
