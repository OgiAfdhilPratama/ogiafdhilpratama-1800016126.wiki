1. pastikan sudah terkonek dengan codeigniter 4 dengan cara php spark serve di folder kalian
<img width="960" alt="0" src="https://user-images.githubusercontent.com/62319376/87800114-363fc100-c878-11ea-809e-65da7a68a87c.png">.

2. pastikan untuk menghidupan xampp pada mysql dan apache untuk database
<img width="960" alt="1" src="https://user-images.githubusercontent.com/62319376/87800215-4fe10880-c878-11ea-8954-194c4b0d8739.png">.

3. untuk nama database yang saya gunakan adalah praktikum dengan tabel user
<img width="960" alt="2" src="https://user-images.githubusercontent.com/62319376/87800280-67b88c80-c878-11ea-837c-6bec00600851.png">.

4. buuat isi tabel user di phpMyadmin seperti dibawah ini
<img width="960" alt="3" src="https://user-images.githubusercontent.com/62319376/87800285-6a1ae680-c878-11ea-95dd-2fd5c1a68122.png">.

5. selanjutnya membuat controlers untuk login dengan kodingan dibawah ini dengan nama Login.php
<img width="960" alt="4" src="https://user-images.githubusercontent.com/62319376/87800303-6dae6d80-c878-11ea-9252-fa3a670bf0cf.png">
<img width="960" alt="5" src="https://user-images.githubusercontent.com/62319376/87800314-7141f480-c878-11ea-94b4-e7e586911962.png">.

6.selanjutnya membuat views pada login dengan nama user_form.php
<img width="960" alt="6" src="https://user-images.githubusercontent.com/62319376/87800326-73a44e80-c878-11ea-86a2-03d6da2fcad0.png">
<img width="960" alt="7" src="https://user-images.githubusercontent.com/62319376/87800335-79019900-c878-11ea-966c-a6f83ecded19.png">
<img width="960" alt="8" src="https://user-images.githubusercontent.com/62319376/87800348-7d2db680-c878-11ea-9323-38d0cc7c9ab1.png">.

7. kemudian membuat views pada user dengan nama user_view.php
<img width="960" alt="9" src="https://user-images.githubusercontent.com/62319376/87801847-8c156880-c87a-11ea-88a1-7c3b6393312e.png">
<img width="960" alt="10" src="https://user-images.githubusercontent.com/62319376/87801862-90418600-c87a-11ea-8ce6-3c828b76c180.png">
<img width="960" alt="11" src="https://user-images.githubusercontent.com/62319376/87801870-93d50d00-c87a-11ea-9c97-e1909c275616.png">
<img width="960" alt="12" src="https://user-images.githubusercontent.com/62319376/87801892-9b94b180-c87a-11ea-8186-49b3945c2b49.png">
<img width="960" alt="13" src="https://user-images.githubusercontent.com/62319376/87801911-a0596580-c87a-11ea-9874-d6edb9f5e904.png">
<img width="960" alt="14" src="https://user-images.githubusercontent.com/62319376/87801921-a3545600-c87a-11ea-9de7-bbe042be34c9.png">
<img width="960" alt="15" src="https://user-images.githubusercontent.com/62319376/87801947-abac9100-c87a-11ea-9180-3b70d0ffa0c1.png">.

8. selanjutnya membuat view pada edit dengan nama user_view_edit.php
<img width="960" alt="16" src="https://user-images.githubusercontent.com/62319376/87802249-165dcc80-c87b-11ea-9c3c-d5806ad941f3.png">
<img width="960" alt="17" src="https://user-images.githubusercontent.com/62319376/87802265-1b228080-c87b-11ea-9788-8367b01b9a14.png">.

9. lalu kita membuat models dengan nama M_user.php
<img width="960" alt="18" src="https://user-images.githubusercontent.com/62319376/87802511-8c623380-c87b-11ea-815b-e039219adcd8.png">
<img width="960" alt="19" src="https://user-images.githubusercontent.com/62319376/87802521-8f5d2400-c87b-11ea-95e1-c9497eb8012b.png">.

10. kemudian kita membuat controllers pada user dengan nama user.php

<img width="960" alt="20" src="https://user-images.githubusercontent.com/62319376/87802768-dd722780-c87b-11ea-8195-b2f14effb4aa.png">
<img width="960" alt="21" src="https://user-images.githubusercontent.com/62319376/87802774-e06d1800-c87b-11ea-9588-6f4bc2125fb8.png">
<img width="960" alt="22" src="https://user-images.githubusercontent.com/62319376/87802779-e19e4500-c87b-11ea-9c9e-cb38d09e32b5.png">

11. maka tampilan awal login witch CRUD seperti dibawah ini
<img width="960" alt="23" src="https://user-images.githubusercontent.com/62319376/87803474-b49e6200-c87c-11ea-855b-b558f808aff9.png">.

12.Kemudian Masukan Email Dan Password Sesuai Pada Database yang dibuat tadi (email:ogi@gmail.com pass:12345) Lalu Login
<img width="960" alt="24" src="https://user-images.githubusercontent.com/62319376/87803485-ba944300-c87c-11ea-8878-c7285231e7e3.png">.

13.Tampilan Pada Halaman User Ketika Sudah Login Disini Kita Bisa Melakukan CRUD
<img width="960" alt="25" src="https://user-images.githubusercontent.com/62319376/87803970-6c337400-c87d-11ea-99ee-4623d688f41f.png">.

14. Kita Klik Menambahkan Data Tampilan Akan Seperti Ini
<img width="960" alt="26" src="https://user-images.githubusercontent.com/62319376/87803981-6f2e6480-c87d-11ea-89ff-104d4e1908a8.png">.

15.Sebagai Contoh Kita Tulis Namanya Universitas Ahmad Dahlan Dan Emailnya AhmadDahlan@gmail.com Lalu Klik Simpan Data
<img width="960" alt="27" src="https://user-images.githubusercontent.com/62319376/87803990-70f82800-c87d-11ea-81d6-0c9ec14528f5.png">.

16.Data Yang Kita Simpan Tadi Akan Masuk Ke Table Dan Tampilan Seperti Ini
<img width="960" alt="28" src="https://user-images.githubusercontent.com/62319376/87804004-735a8200-c87d-11ea-8ba9-0c37bc88c2bf.png">.

17. Lalu Kita Coba Edit(Update) Data Yang Sudah Kita Tambahkan Tadi Tampilan Seperti Ini
<img width="960" alt="29" src="https://user-images.githubusercontent.com/62319376/87804633-57a3ab80-c87e-11ea-98c2-d90eabd33516.png">.

18. Kita Ubah Menjadi Namanya EditDataMahasiswa Dan Emailnya mahasiswa@gmail.com dan pass 9999. Kemudian Kita Klik Simpan Data
<img width="960" alt="30" src="https://user-images.githubusercontent.com/62319376/87804646-5c685f80-c87e-11ea-8a4c-52899ecab481.png">.

19. Tampilan Akan Berubah Seperti Ini Setelah Kita Edit Data (Update)
<img width="960" alt="31" src="https://user-images.githubusercontent.com/62319376/87804655-612d1380-c87e-11ea-8f2e-a5c9b8d1869c.png">.

20.Kita Coba Untuk Delete Data Dan Akan Muncul Alert Seperti Ini " Apakah Anda Yakin Untuk Menghapus Data" ?
<img width="960" alt="32" src="https://user-images.githubusercontent.com/62319376/87804989-da2c6b00-c87e-11ea-9845-556f9bda4e69.png">

21.Setelah Kita Klik OK Tampilan Berubah Seperti Ini Data Yang Sudah Di Delete Akan Terhapus
<img width="960" alt="33" src="https://user-images.githubusercontent.com/62319376/87804999-ddbff200-c87e-11ea-9c41-633945e712ce.png">

22. pada bagian ini , ini adalah profile kita saat masuk saat login,profile yang saya gunakan adalah ogi afdhil
<img width="960" alt="34" src="https://user-images.githubusercontent.com/62319376/87805227-342d3080-c87f-11ea-8e31-fd4fafc14a97.png">.

23.bagian ini adalah untul logout dari profile 
<img width="960" alt="35" src="https://user-images.githubusercontent.com/62319376/87805230-368f8a80-c87f-11ea-9e05-eabd817579b2.png">.

24.jika klik logout makan kembali ke menu login
<img width="960" alt="36" src="https://user-images.githubusercontent.com/62319376/87805279-45763d00-c87f-11ea-8cd9-f006a1c6e044.png">







