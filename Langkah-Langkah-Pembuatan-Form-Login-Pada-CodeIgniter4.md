

1. pertama tama kita menuju link https://github.com/CodeIgniter4/framework/releases/latest untuk mendapatkan source code CodeIgniter4. kemudian ganti nama folder menjadi ci4login, lalu pindahkan folder tersebut ke folder xampp > htdocs seperti gambar dibawah ini
<img width="960" alt="0000" src="https://user-images.githubusercontent.com/62319376/86897667-ece1ca00-c131-11ea-9d88-8296bcc9b552.png">.

2. lalu jangan lupa hidupkan xampp untuk mengaktifkan mysql dan apachenya
<img width="960" alt="00" src="https://user-images.githubusercontent.com/62319376/86897969-5235bb00-c132-11ea-8e4c-ac233f4dc869.png">.

3. kemudian kita jalankan cmd untuk test instalasi pada CodeIgniter 4. tuliskan php spark serve. 
<img width="960" alt="15" src="https://user-images.githubusercontent.com/62319376/86897851-2adeee00-c132-11ea-844d-2e5508db3a67.png">.

4. selanjutnya kita akan mengakses data dalam database MySQL dengan CI. pertama kita buat database praktikum dan tabel user seperti gambar dibawah ini
<img width="960" alt="16" src="https://user-images.githubusercontent.com/62319376/86898696-3ed71f80-c133-11ea-9e92-b2826cd76bb2.png">.

5.kemudian konfigurasi database  dengan cara ubah konfigurasi databasenya di app/Config/Database.php. sesuaikan nama databasenya.nama database yang saya gunakan adalah praktikum. dan ketik root pada usernamenya
<img width="960" alt="17" src="https://user-images.githubusercontent.com/62319376/86898709-44346a00-c133-11ea-97d1-ee82d27891da.png">.

6. Langkah selanjutnya adalah membuat Model . buat file model baru dengan nama User_model.php di folder app/Models. dan code nya seperti dibawah ini
<img width="960" alt="18" src="https://user-images.githubusercontent.com/62319376/86898716-45659700-c133-11ea-86e4-dea845d4c28d.png">.

7. kemudian membuat Views. buat file View baru dengan nama Login_view.php di folder app/Views. dan codenya seperti dibawah ini
<img width="960" alt="19" src="https://user-images.githubusercontent.com/62319376/86898722-472f5a80-c133-11ea-89c7-d5d6802a82d5.png">
<img width="960" alt="20" src="https://user-images.githubusercontent.com/62319376/86898732-48f91e00-c133-11ea-9494-408c8e90d9e9.png">
<img width="960" alt="21" src="https://user-images.githubusercontent.com/62319376/86898755-4e566880-c133-11ea-895a-43062a36bbed.png">.

8. lalu membuat Controller. buat file baru dengan nama Login.php di folder app/Controllers. dan codenya seperti dibawah ini
<img width="960" alt="22" src="https://user-images.githubusercontent.com/62319376/86898767-51515900-c133-11ea-827d-babf178b6548.png">
<img width="960" alt="23" src="https://user-images.githubusercontent.com/62319376/86898771-531b1c80-c133-11ea-837d-6e33fc084bb1.png">.

9. kita check terlebih dahulu di chrome, sukses atau tidak. caranya adalah ketik dibrowser localhost:8080/login dan tampilan untuk halaman login seperti dibawah ini.
<img width="960" alt="24" src="https://user-images.githubusercontent.com/62319376/86898774-544c4980-c133-11ea-9b80-a76bac4aba78.png">.

10.selanjutnya kita membuat views lagi dengan cara buat file baru dengan nama User_view.php di folder app/Views dan codenya seperti dibawah ini
<img width="960" alt="25" src="https://user-images.githubusercontent.com/62319376/86898789-57dfd080-c133-11ea-84d5-8b8ae19a4d84.png">.

11.kemudian buat Controlers dengan cara file baru dengan nama User.php dan kode sementara seperti dibawah ini.
<img width="960" alt="26" src="https://user-images.githubusercontent.com/62319376/86898807-5b735780-c133-11ea-82cf-5e2177fdf43a.png">.

12

