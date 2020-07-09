Langkah-langkah membuat halaman loging_form :
1. Install Framework CodeIgniter dan template Stisla Master
2. Ekstrak here CodeIgniter dan pindahkan ke xampp htdoct dan rename dengan "login_form" dan coba buka di web localhost/login_form
![5](https://user-images.githubusercontent.com/62318770/87035830-be4e0880-c19e-11ea-9d3e-823c343b6bcd.jpeg)
![6](https://user-images.githubusercontent.com/62318770/87035837-c017cc00-c19e-11ea-8314-b2d56f7c6813.JPG)
3. Hidupkan Xampp control panel start Apache dan Mysql
![7](https://user-images.githubusercontent.com/62318770/87035843-c27a2600-c19e-11ea-9882-becea3a858ad.JPG)
4. Buat database terlebih dahulu 
![8](https://user-images.githubusercontent.com/62318770/87035844-c312bc80-c19e-11ea-86ba-596578157fec.JPG)
5. Kemudian buka teks editor (sublime text 3) dan open folder login_form yg ada di xampp htdocs tadi
![9](https://user-images.githubusercontent.com/62318770/87035847-c3ab5300-c19e-11ea-8aed-858bd57103d2.JPG)
6. Masukkan seperti dibawah App > config > App.php
![10](https://user-images.githubusercontent.com/62318770/87035850-c443e980-c19e-11ea-83c7-8808a3a1faf9.JPG)
7. Buka database.php dan isikan username dengan "root" dan database dengan nama database yang sudah dibuat "tekweb"
![11](https://user-images.githubusercontent.com/62318770/87038190-3ff36580-c1a2-11ea-850b-7ac2228eb2ff.JPG)
8. Pada file env di rename dengan meberi .env dan pada bagian CI_ENVIRONMENT = production diganti development
![12](https://user-images.githubusercontent.com/62318770/87038193-41bd2900-c1a2-11ea-913f-2f8d0753de08.JPG)
9. Masukkan template Stisla Master pada CodeIgniter bagian publik dan buat folder baru "template"
![13](https://user-images.githubusercontent.com/62318770/87038195-4255bf80-c1a2-11ea-9bb7-108369d432ac.JPG)
10. Kemudian di views buat folder baru dengan nama templates, buat file baru dengan content.php, header.php, footer.php, wrapper.php, login.php, register.php 
![14](https://user-images.githubusercontent.com/62318770/87038198-42ee5600-c1a2-11ea-8a26-af4fe9c72663.JPG)
11. Kemudian buka public > template > pages  buka file auth-login Kemudian bagi script nya menjadi 3 bagian.yang pertama untuk header, kedua login.php, dan yang terakhir untuk footer kemudian save
![15](https://user-images.githubusercontent.com/62318770/87038201-42ee5600-c1a2-11ea-9cb8-4da75918c597.JPG)
![16](https://user-images.githubusercontent.com/62318770/87038204-441f8300-c1a2-11ea-9801-09aa9d9552b0.JPG)
![17](https://user-images.githubusercontent.com/62318770/87038207-44b81980-c1a2-11ea-8ebb-183f214ae2c4.JPG)
![18](https://user-images.githubusercontent.com/62318770/87038208-4550b000-c1a2-11ea-8fef-49ad68b343dd.JPG)
12. Kemudian buka controller kemudian buat file baru dengan nama user.php kemudian buka views templates dan buka content.php Ketikan script seperti dibawah 
![19](https://user-images.githubusercontent.com/62318770/87042857-1558db00-c1a9-11ea-9613-6713d2c34e63.JPG)
13. Kemudian buka views templates dan buka wrapper.php Ketikan script seperti dibawah.
![20](https://user-images.githubusercontent.com/62318770/87042862-168a0800-c1a9-11ea-9a90-eda54c99dd2f.JPG)
14. tampilan di file user
![21](https://user-images.githubusercontent.com/62318770/87042863-17229e80-c1a9-11ea-9a62-6fc4fc1696c1.JPG)
15. Setelah itu configurasi di bagian routes.php samakan pada gambar
![22](https://user-images.githubusercontent.com/62318770/87042867-17bb3500-c1a9-11ea-8318-1b70f5fad881.JPG)
16. Maka tampilan login akan seperti ini
![23](https://user-images.githubusercontent.com/62318770/87045449-c4e37c80-c1ac-11ea-9146-ece3aaaefcc4.JPG)
17. Kemudian untuk pembuatan register, kita buka public > template > pages  buka file auth-register.html kemudian copy scriptnya dan paste di file register.php yang telah kita buat, untuk script header nya di hapus karna didalam file header.php sudah ada script nya
![24](https://user-images.githubusercontent.com/62318770/87045452-c614a980-c1ac-11ea-958d-1a2c4130a256.JPG)
![25](https://user-images.githubusercontent.com/62318770/87045454-c6ad4000-c1ac-11ea-8387-4682523bd67c.JPG)
18. Kemudian buka controllers kemudian buka file user.php dan ketikan script untuk pembuatan register seperti di bawah ini.
![26](https://user-images.githubusercontent.com/62318770/87045460-c7de6d00-c1ac-11ea-8cfa-db3da9dbc4ba.JPG)
19. tampilan pada saan register
![27](https://user-images.githubusercontent.com/62318770/87045462-c8770380-c1ac-11ea-8c46-379915f5ff33.JPG)
20. Pada database akan otomatis tertulis nama, email, dan password
![28](https://user-images.githubusercontent.com/62318770/87045463-c90f9a00-c1ac-11ea-9d96-c70b5b751777.JPG)
21. Jika berhasil login maka akan muncul seperti ini
![30](https://user-images.githubusercontent.com/62318770/87045471-cad95d80-c1ac-11ea-827c-121f8378124c.JPG)
![29](https://user-images.githubusercontent.com/62318770/87045466-c9a83080-c1ac-11ea-9c6f-afef62646d8c.JPG)
22. jika katasandi salah
![31](https://user-images.githubusercontent.com/62318770/87045472-cb71f400-c1ac-11ea-8d67-07d811d2377c.JPG)
![32](https://user-images.githubusercontent.com/62318770/87045477-cc0a8a80-c1ac-11ea-9331-a860b9b5cf94.JPG)
