1.	Langkah pertama dalam pembuatan Form Login ini kita perlu membuat database yang berisi user_id, user_nama, user_email, user_pass
![image](https://user-images.githubusercontent.com/62321065/87160340-04b17d80-c2ed-11ea-83f4-1ea938650413.png)

2.	Sebelum pembuatan dimulai download CodeIgniter 4 yang terdapat pada website http://codeigniter.com/download. Lalu ekstrak file yang sudah didownload ke dalam folder xampp -> htdocs. Lalu untuk menjalankan codeIgniter yang sudah di letakkan di dalam folder dapat menggunakan Command Prompt dengan perintah **php spark serve**. Maka terdapat link untuk membuka tampilan pertama dari codeIgniter tersebut
![image](https://user-images.githubusercontent.com/62321065/87161240-70e0b100-c2ee-11ea-8639-911032b3256b.png)
![image](https://user-images.githubusercontent.com/62321065/87162834-adada780-c2f0-11ea-95ae-5683dd4c1732.png)
![image](https://user-images.githubusercontent.com/62321065/87162980-e0f03680-c2f0-11ea-8b22-3de12131fcf9.png)

3.	Selanjutnya untuk menghubungkan database dan codeIgniter yang sudah di download dapat dilakukan dengan mengubah isi dari file Database.php yang terdapat pada folder app -> config
![image](https://user-images.githubusercontent.com/62321065/87161602-f5333400-c2ee-11ea-80ca-8a0646505ca2.png)

4.	Lalu untuk langkah berikutnya yaitu pembuatan M_user.php pada folder app -> Models. Lalu membuat controllers dengan nama Login.php
![image](https://user-images.githubusercontent.com/62321065/87162634-63c4c180-c2f0-11ea-9c3f-d67f92c13ec4.png)
![image](https://user-images.githubusercontent.com/62321065/87162647-6a533900-c2f0-11ea-998d-b840ddfcb1b1.png) 

5.	Lalu membuat file user_form dan user_view pada folder app -> Views, program bisa di cari di Bootstrap dengan link https://getbootstrap.com/. Selanjutnya membuat file user pada folder app -> controllers 
![image](https://user-images.githubusercontent.com/62321065/87163744-09c4fb80-c2f2-11ea-91bd-aa30824f5e06.png)
![image](https://user-images.githubusercontent.com/62321065/87163757-0e89af80-c2f2-11ea-9260-d635bbdf01a7.png)
![image](https://user-images.githubusercontent.com/62321065/87163775-134e6380-c2f2-11ea-8c44-aea4b178fc91.png)

6.	Maka hasilnya :
![image](https://user-images.githubusercontent.com/62321065/87161002-17788200-c2ee-11ea-80c6-6cd6878772f2.png)
![image](https://user-images.githubusercontent.com/62321065/87161083-2f500600-c2ee-11ea-8dcb-b07996a44f83.png)
![image](https://user-images.githubusercontent.com/62321065/87164785-64128c00-c2f3-11ea-80bf-37d2eaf495f8.png)
![image](https://user-images.githubusercontent.com/62321065/87161144-468ef380-c2ee-11ea-9d54-9e83b9043c38.png)
![image](https://user-images.githubusercontent.com/62321065/87161161-4d1d6b00-c2ee-11ea-9dde-39b8880ea0f4.png)

**Keterangan**

Apabila user memasukkan email atau password salah maka akan tetap berada di halaman Login (http://localhost:8080/login) dan menampilkan alert berupa "email / password salah". Sedangkan apabila sudah benar semua maka akan masuk ke halaman selanjutnya atau ke dalam http://localhost:8080/user
