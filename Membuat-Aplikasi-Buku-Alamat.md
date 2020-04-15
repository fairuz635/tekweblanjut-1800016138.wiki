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

32. Mengunduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.
![image](https://user-images.githubusercontent.com/62319813/79332098-6b213c80-7f46-11ea-8326-0fd47b597411.png)
![image](https://user-images.githubusercontent.com/62319813/79332173-88560b00-7f46-11ea-85c4-2dbb96805bb8.png)

33. memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:
![image](https://user-images.githubusercontent.com/62319813/79332281-c2271180-7f46-11ea-821f-c474031d0a77.png)

34. Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal. " ng g service api"

35. Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.
![image](https://user-images.githubusercontent.com/62319813/79332499-1f22c780-7f47-11ea-829f-af7aa9ed7fe6.png)

36. Selanjutnya adalah membuat fungsi pada api.service.ts. Perhatikan kode berikut:
![image](https://user-images.githubusercontent.com/62319813/79332630-601adc00-7f47-11ea-9685-b7df6840e41e.png)

37. Setelah itu, memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.
![image](https://user-images.githubusercontent.com/62319813/79332822-ac661c00-7f47-11ea-8a6d-c091807ee71a.png)

38. Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut:
![image](https://user-images.githubusercontent.com/62319813/79332908-d6b7d980-7f47-11ea-9b08-487856427e3b.png)

39. Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.
![image](https://user-images.githubusercontent.com/62319813/79333003-00710080-7f48-11ea-9ad3-9816b75d37c7.png)

40. Buatlah data sample dengan mengeksekusi kode sql berikut ini:
![image](https://user-images.githubusercontent.com/62319813/79333162-3b733400-7f48-11ea-82da-de30c2451387.png)

41. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.
![image](https://user-images.githubusercontent.com/62319813/79333236-5e9de380-7f48-11ea-9273-a0ad9026a713.png)

42. Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
![image](https://user-images.githubusercontent.com/62319813/79333288-79705800-7f48-11ea-9fb7-b55852aa17a6.png)

43. Kemudian coba menggunakan link ini "http://localhost/rest-api/index.php/api/data "
![image](https://user-images.githubusercontent.com/62319813/79333381-a0c72500-7f48-11ea-8316-2cebe7b76e4d.png)

44. update file api.service.ts sehingga menjadi seperti kode berikut:
![image](https://user-images.githubusercontent.com/62319813/79333547-f00d5580-7f48-11ea-8052-6bfb58190842.png)

45. Update file app.component.ts.
![image](https://user-images.githubusercontent.com/62319813/79333694-2d71e300-7f49-11ea-9783-85bfd14c682a.png)

46. update file app.component.html sehingga seperti pada kode berikut:
![image](https://user-images.githubusercontent.com/62319813/79333860-72961500-7f49-11ea-9d2b-1e7d2d773f5a.png)

47. buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:
![image](https://user-images.githubusercontent.com/62319813/79333952-a1ac8680-7f49-11ea-9b71-6a46ee63db2b.png)

48. buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:
![image](https://user-images.githubusercontent.com/62319813/79334095-e0424100-7f49-11ea-87f6-c514592792b5.png)

49. buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:
![image](https://user-images.githubusercontent.com/62319813/79334163-fbad4c00-7f49-11ea-864c-f9d6d54646e7.png)

50. tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:
![image](https://user-images.githubusercontent.com/62319813/79334277-2d261780-7f4a-11ea-9199-ce3466475efb.png)

51. buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:
![image](https://user-images.githubusercontent.com/62319813/79334380-62cb0080-7f4a-11ea-9e67-b322052eeed7.png)

52. sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.
![image](https://user-images.githubusercontent.com/62319813/79334484-9443cc00-7f4a-11ea-9773-ad3d345afd49.png)

53. buka file app.component.ts dan sesuaikan kode dengan kode berikut:
![image](https://user-images.githubusercontent.com/62319813/79334579-be958980-7f4a-11ea-918e-56d88c7e9545.png)

54. buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:
![image](https://user-images.githubusercontent.com/62319813/79334628-d705a400-7f4a-11ea-8b64-b83410681438.png)

55. buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:
![image](https://user-images.githubusercontent.com/62319813/79334683-f0a6eb80-7f4a-11ea-9195-a57b6a0da367.png)

56. buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
![image](https://user-images.githubusercontent.com/62319813/79334761-19c77c00-7f4b-11ea-8310-b165ccf3dca4.png)

57. sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:
![image](https://user-images.githubusercontent.com/62319813/79334866-41b6df80-7f4b-11ea-9643-b100d44d2446.png)

58. sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:
![image](https://user-images.githubusercontent.com/62319813/79334941-614e0800-7f4b-11ea-861c-46acbce3876a.png)

59. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:
![image](https://user-images.githubusercontent.com/62319813/79335051-95292d80-7f4b-11ea-80d7-2a3f31275cb2.png)

60. Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:
![image](https://user-images.githubusercontent.com/62319813/79335138-b558ec80-7f4b-11ea-89a9-a58bbd17ae66.png)

61. Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.
![image](https://user-images.githubusercontent.com/62319813/79335216-d4f01500-7f4b-11ea-9d8f-9122ddea0fce.png)

62. Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:
![image](https://user-images.githubusercontent.com/62319813/79335343-0d8fee80-7f4c-11ea-8d8d-cd897a765750.png)

63. File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.
![image](https://user-images.githubusercontent.com/62319813/79335405-2ef0da80-7f4c-11ea-9326-1fab95874ae6.png)

64. HASIL AKHIR:
![image](https://user-images.githubusercontent.com/62319813/79335545-63fd2d00-7f4c-11ea-9e68-3ceec50f4ed4.png)
![image](https://user-images.githubusercontent.com/62319813/79335471-4760f500-7f4c-11ea-9829-783232b51b20.png)
![image](https://user-images.githubusercontent.com/62319813/79335503-534cb700-7f4c-11ea-811c-fdc38e1201e6.png)
![image](https://user-images.githubusercontent.com/62319813/79335521-5b0c5b80-7f4c-11ea-8c97-8229d1ba2e79.png)

Kesulitan dalam mengerjakan tugas ini adalah materi yang banyak, tetapi dengan pemahaman yang masih minim dikarenakan kuliah online. Kemudian dalam mengerjakan tugas ini harus teliti, karena jika ada kesalahan walaopun itu kecil maka tidak akan berhasil.


