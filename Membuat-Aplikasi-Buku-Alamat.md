**Membuat Aplikasi Buku Alamat**
1. Pertama pastikan laptop/komputer anda sudah di install aplikasi node.js atau yang pada pertemuan sebelumnya.
2. Kemudian buka CMD dan tuliskan "ng new buku-alamat", jika sudah maka akan muncul tulisan "Would you like to add Angular routing? (y/N)" maka pilihlah "y". kemudian pilih lagi "CSS".
![image](https://user-images.githubusercontent.com/62319813/79317523-fe02ac80-7f2f-11ea-847c-043af7835e72.png)

3. Jika sudah kemudian tuliskan "ng s"
![Capture](https://user-images.githubusercontent.com/62319813/79317908-808b6c00-7f30-11ea-9714-edbe3b1d3f04.JPG)

4. Kemudian buka browser anda dan tuliskan "localhost:4200"

5. Setelah itu buka SublimeText untuk membuka semua folder yang telah di buat di angular
![image](https://user-images.githubusercontent.com/62319813/79318262-f0015b80-7f30-11ea-93b9-56db7790f133.png)

6. Kemudian memasangkan template, dengan menuliskan di CMD : "ng add @angular/material", kemudian pilihlah tema nya
![image](https://user-images.githubusercontent.com/62319813/79318858-c39a0f00-7f31-11ea-8842-057048a774eb.png)

7. memasang beberapa komponen UI kedalam aplikasi. Dengan Memasukkan modul komponen Material Desain kedalam modul "app.module.ts" Buka file "app.module.ts" dan import modul maerial desain seperti pada kode program berikut:
![image](https://user-images.githubusercontent.com/62319813/79319264-49b65580-7f32-11ea-9423-38f56dbcc8b4.png)

8. Kemudian Memasukkan komponen desain pada app.component.html
![image](https://user-images.githubusercontent.com/62319813/79319445-871ae300-7f32-11ea-9484-0635d85bed1f.png)

9. Tambahkan CSS pada file app.component.css dengan kode berikut ini:
![image](https://user-images.githubusercontent.com/62319813/79319614-bf222600-7f32-11ea-8246-3d167ba0c5fb.png)

10. Menambahkan modul komponen Button pada app.module.ts
![image](https://user-images.githubusercontent.com/62319813/79319869-1a541880-7f33-11ea-861b-55e55aa4ac07.png)

11. Tambahkan button pada app.component.html didalam Toolbar
![image](https://user-images.githubusercontent.com/62319813/79320120-74ed7480-7f33-11ea-9af5-5df776fb5e14.png)

12. Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
![image](https://user-images.githubusercontent.com/62319813/79320252-b9791000-7f33-11ea-97e7-de2a00d1b33a.png)

13. Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.
![image](https://user-images.githubusercontent.com/62319813/79320352-e75e5480-7f33-11ea-875f-228a6614574b.png)

14. Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.
![image](https://user-images.githubusercontent.com/62319813/79320405-fe04ab80-7f33-11ea-8572-7c3feed35432.png)

15. Kemudian membuat list menu. Tambahkan kode pada bagian berikut ini Pada app.module.ts.
![image](https://user-images.githubusercontent.com/62319813/79320615-48862800-7f34-11ea-9916-deecfb25ec8b.png)

16. Tuliskan juga pada app.component.html
![image](https://user-images.githubusercontent.com/62319813/79320697-6a7faa80-7f34-11ea-9b36-9f13354556cc.png)

17. Kemudian menambahkan dialog. Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
![image](https://user-images.githubusercontent.com/62319813/79320857-a74ba180-7f34-11ea-9299-5ed622078b83.png)

18. Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut. " ng generate component tambah-alamat"

19. Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:
![image](https://user-images.githubusercontent.com/62319813/79321394-7cae1880-7f35-11ea-8050-8fae98c65e80.png)

20. Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.
![image](https://user-images.githubusercontent.com/62319813/79321522-b4b55b80-7f35-11ea-82f1-95ca01906d5d.png)

21. Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:
![image](https://user-images.githubusercontent.com/62319813/79321754-05c54f80-7f36-11ea-8c51-8a2b59ea2ba5.png)

22. Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
![image](https://user-images.githubusercontent.com/62319813/79321909-3f965600-7f36-11ea-80d1-a9473a69b863.png)

23. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.
![image](https://user-images.githubusercontent.com/62319813/79322109-90a64a00-7f36-11ea-8f90-55a1edc59a45.png)

24. Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal :  ng generate component detail-alamat

25. Tambahkan kode HTML berikut ini pada detail-alamat.component.html:
![image](https://user-images.githubusercontent.com/62319813/79328346-14186900-7f40-11ea-894a-c265df47c63e.png)

26. Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
![image](https://user-images.githubusercontent.com/62319813/79328519-5f327c00-7f40-11ea-8f9f-74a11b8c3146.png)

27. Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.
![image](https://user-images.githubusercontent.com/62319813/79328644-96089200-7f40-11ea-8e08-f3dd249b5805.png)

28. membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.
 ng g c dialog-konfirmasi

29. Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
![image](https://user-images.githubusercontent.com/62319813/79328861-eb44a380-7f40-11ea-9496-2e1165a47194.png)

30. tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
![image](https://user-images.githubusercontent.com/62319813/79328909-04e5eb00-7f41-11ea-89d0-cd14be6e7856.png)

31. menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
![image](https://user-images.githubusercontent.com/62319813/79329017-352d8980-7f41-11ea-99ff-30bcbd73e649.png)

32. 


