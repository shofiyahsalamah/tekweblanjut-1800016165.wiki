NAMA: SHOFIYAH SALAMAH

NIM: 1800016165

KELAS: C

Langkah-langkah pengerjaan:

1. langkah pertama kita harus memastikan sudah menginstal Angular pada node js.

2. lalu buka cmd untuk memulai pembuatan  folder projek dengan mengetikkan  ng new buku-alamat.

   ![image](https://user-images.githubusercontent.com/62321226/79117256-d89d6380-7db4-11ea-80ef-49bdf3e8e2f6.png)

3. lalu setelah mengetikkan ng new buku-alamat, maka akan ada keluaran would you like to add Angular routing?. nah disitu 
   kita pilih y yang berarti yes.

4. setelah itu akan muncul lagi keluaran yaitu "Which stylesheet format would you like to use?". disitu pilih css lalu 
   enter.

5. lalu arahkan terminal ke folder yang telah dibuat tadi dengan perintah cd buku-alamat.

6. lalu ketikkan perintah ng serve, dan tunggu hingga muncul "compiled successfully", setelah itu buka localhost: 4200 di 
   browser.

   ![image](https://user-images.githubusercontent.com/62321226/79149886-0bb21800-7df2-11ea-91ee-bdbddf8f11a1.png)

7. ketikka ng @angular/material di cmd.

   ![image](https://user-images.githubusercontent.com/62321226/79150781-87f92b00-7df3-11ea-927b-27fbba983eb1.png)

8. lalu pilih indigo/pink dan enter.

9. setelah itu buka aplikasi sublime dan open file app.module.ts untuk Memasukkan modul komponen Material Desain kedalam 
   modul.

10.lalu buka file app.component.html untuk Memasukkan komponen desain pada file tersebut.

11. lalu buka app.component.css untuk menambahkan css.

12. setelah itu ketikkan button pada app.module.ts, untuk menambahkan komponen button.

13. lalu  buka app.component.html untuk menambahkan button didalam toolbar.

14. lalu ke app.module.ts untuk menambahkan card, list, dan icon.

15. setelah itu desain card di bagian app.component.html. dan masukan gambar di src/assets dan sesuaikan alamatnya, lalu 
    tambahkan gambar dengan nama avatar.png.

16. lalu tambahkan lagi css pada bagian app.component.css.

17. langkah selanjutnya yaitu membuat list menu dengan menambahkan kode pada app.module.ts dan pada app.module.html, 
    dengan kdoe yang berbeda.

18. selanjutnya pada file app.module.ts tambahkan modul MatDialog, MatFormField, dan MatInput.

19. setelah itu kembali ke cmd untuk menambahkan komponent baru dengan perintah ng generate component tambah-alamat. dan 
    akan menambahkan komponen baru yang secara otomatis, dan akan secara otomatis menambahkan kode baru pada 
    app.module.ts.

   ![image](https://user-images.githubusercontent.com/62321226/79205565-4fdfff80-7e68-11ea-81ee-e1c8057d03d7.png)

20. setelah itu tambahkan komponen pada atribut entryComponents yang ada pada app.modue.ts.

21. setelah itu buka file tambah-alamat.component.html dan membuat kode html.

22. lalu buka app.componenet.ts untuk menambahkan kode untuk menampilkan dialog.

23. lalu tambahkan perintah "click" pada app.component.html.

24. setelah itu kembali ke cmd dan ketikkan perintah ng generate component detail-alamat.

   ![image](https://user-images.githubusercontent.com/62321226/79205620-61290c00-7e68-11ea-87cd-b0b8391eb7de.png)

25. lalu buka file detail-alamat.component.html di sublime dan mengetikkan kode html.

26. setelah itu ke app.module.ts dan tambahkkan detailAlamatComponent pada entryComponenets.

27. lalu tambahkan tombol detail pada list menu yang ada di app.component.html.

28. kembali ke cmd dan menegtikkan perintah ng g c dialog-konfirmasi.

   ![image](https://user-images.githubusercontent.com/62321226/79205642-69814700-7e68-11ea-8683-95f7e798325d.png)

29. lalu buka file app.module.ts dan pada entryComponent tambahkan atributDialogKonfirmasi, lalu import 
    DialogKonfirmasiComponent pada app.component, dan tambahkan fungsi untuk menampilkan dialog.

30. selanjutnya tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.

31. dan pada dialog-konfirmasi.ts tambahkan fungsi konfirmasi().

32. langkah selanjutnya jalankan apache dan mysql pada xampp, lalu pindahkan file aplikasi yang telah di download pada 
    folder htdocs yang di xampp dan jangan lupa untuk di ekstrak. lalu rename menjadi rest-api.

   ![image](https://user-images.githubusercontent.com/62321226/79151742-30f45580-7df5-11ea-94f3-309ba2f5d41a.png)

33. lalu pasang http pada app.module.ts.

34. lalau ke cmd dan ketikan perintah  ng g service api.

   ![image](https://user-images.githubusercontent.com/62321226/79151776-42d5f880-7df5-11ea-892b-ffebbc4d8812.png)

35. lalu tuliskan kode dan fungsi pada api.service.ts.

36. setelah itu tambahkan kode pada file app.component.ts.

37. untuk mengecek status rest-api ketikkan sebagai berikut, jika sudah terhubung maka akan ada output ok

   ![image](https://user-images.githubusercontent.com/62321226/79151935-8d577500-7df5-11ea-91b0-17e2b259d94f.png)

38. langkah selanjutnya yaitu buka pada browser dengan alamat  localhost/phpmyadmin untuk membuat database. dan buat 
    database dengan nama database yaitu buku-alamat, lalau mebuat table dengan nama table alamat dengan kolom yang 
    berisikan (id, nama, hp, email, alamat, kota, propinsi, dan kode pos)

    ![image](https://user-images.githubusercontent.com/62321226/79149926-1c628e00-7df2-11ea-8ea8-63773709b5b9.png)

39. lalu ke bagial sql dan ketikkan INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, 
    `propinsi`,`kodepos`) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 
    Umbulharjo', 'Yogyakarta', 'DIY','23456');

    ![image](https://user-images.githubusercontent.com/62321226/79149943-22f10580-7df2-11ea-83cf-3d69333ac87e.png)

40. setelah itu buka file database.php di sublime dan pada atribut database isikan dengan buku_alamat

41. selanjutnya ubah kode pada api.service.ts, app.component.ts, dan app.component.html, dengan kode yang berbeda

42. selanjutnya adalah menambahkan data baru. dimulai dengan sesuaikan kode pada api.service.ts, tambah- 
    alamat.component.html dan tambah-alamat.component.ts

43. lalu buka app.module.ts dan tambahkan form.

44. lalu buka file app.component.ts dan sesuaikan kode untuk membuat data secara otomatis diperbarui ketika terdapat 
    pembaharuan. 

45. lalu pada file app.component.html sesuaiakan trigger pada tombol yang membuka dialog detail, dan buka 
    app.component.ts, detail-alamat.component.ts, dan detail-alamat.componenet.html untuk menyesuaikan kode.

46. selanjutnya buka file app.component.html dan tambahkan parameter item pada edit alamat, dan item.id pada konfirmasi 
    hapus.

47. selanjutnya adalah menyesuaikan kode pada app.component.ts dan tambah-alamat ccomponent.ts.

48. selnjutnya adalah membuat fungsi penghapusan data. yang pertama perlu memodifikasi kode pada app.component.ts.

49. dan berikut adalah hasil dari setiap coding:

  APP.MODULE.TS

![image](https://user-images.githubusercontent.com/62321226/79145712-4d8b9000-7deb-11ea-9b33-ce26aa30621f.png)
![image](https://user-images.githubusercontent.com/62321226/79145719-53817100-7deb-11ea-843b-f44ceabf29fa.png)

  APP.COMPONENT.HTML

![image](https://user-images.githubusercontent.com/62321226/79145754-6005c980-7deb-11ea-8820-7e0ba1a33c52.png)

  APP.COMPONENT.TS

![image](https://user-images.githubusercontent.com/62321226/79145815-790e7a80-7deb-11ea-8a65-3da21791b0ad.png)
![image](https://user-images.githubusercontent.com/62321226/79145842-8592d300-7deb-11ea-8a98-f557d609fba7.png)

  APP.COMPONENT.CSS


![image](https://user-images.githubusercontent.com/62321226/79145871-90e5fe80-7deb-11ea-9fbc-25c695370084.png)

  TAMBAH-ALAMAT.COMPONENT.HTML

![image](https://user-images.githubusercontent.com/62321226/79147551-503bb480-7dee-11ea-9fe4-82b9bd91b41a.png)

  TAMBAH-ALAMAT.COMPONENT.TS

![image](https://user-images.githubusercontent.com/62321226/79147591-5e89d080-7dee-11ea-8a7c-5ca6a020f1c3.png)

  DETAIL-ALAMAT.COMPONENT.HTML

![image](https://user-images.githubusercontent.com/62321226/79147614-68133880-7dee-11ea-822d-8f3a62e66f24.png)

  DETAIL-ALAMAT.COMPONENT.TS

![image](https://user-images.githubusercontent.com/62321226/79147644-75302780-7dee-11ea-8d09-8072bda2cbe3.png)

  DIALOG-KONFIRMASI.COMPONENT.HTML

![image](https://user-images.githubusercontent.com/62321226/79147667-7f522600-7dee-11ea-8d23-3fad6d20613f.png)

  DIALOG-KONFIRMASI.COMPONENT.TS

![image](https://user-images.githubusercontent.com/62321226/79147685-89742480-7dee-11ea-9485-d98bdb09c3b9.png)

  API.SERVICE.TS

![image](https://user-images.githubusercontent.com/62321226/79147712-93962300-7dee-11ea-8319-b216fccf819a.png)

  API.PHP

![image](https://user-images.githubusercontent.com/62321226/79147743-9e50b800-7dee-11ea-9a6c-edf017420cab.png)
![image](https://user-images.githubusercontent.com/62321226/79147753-a4469900-7dee-11ea-8165-45bb3a7feb7c.png)

  DATABASE.PHP

![image](https://user-images.githubusercontent.com/62321226/79147772-ac063d80-7dee-11ea-9e8b-15a2a8ccde4b.png)

  Berikut adalah Hasil Pengerjaan

![image](https://user-images.githubusercontent.com/62321226/79148638-005ded00-7df0-11ea-8e72-b7855f97d097.png)
![image](https://user-images.githubusercontent.com/62321226/79148678-1370bd00-7df0-11ea-9f8a-8acf4e89a31d.png)
![image](https://user-images.githubusercontent.com/62321226/79148708-24b9c980-7df0-11ea-97b6-685dadb936bd.png)

MENDISTRIBUSIKAN APLIKASI KE WEBSITE

1. pertama ke cmd dan ketikkan peritan ng build --base-href ./

![image](https://user-images.githubusercontent.com/62321226/79150753-7ca5ff80-7df3-11ea-8bc7-682fe1d3f237.png)

2. dan akan terbuat folder dist pada folder buku-alamat tadi

3. lalu Pindahkan isi folder tersebut pada folder htdocs pada Xampp, dan rename dengan buku-alamat

4. lalu akses melalui browser dengan mengetikkan localhost/buku-alamat

5. berikut adalah hasilnya 

![image](https://user-images.githubusercontent.com/62321226/79148773-4450f200-7df0-11ea-8bb3-401c397cb2a2.png)