# Incremental Game
# Content version history
```
   Time         ver       author               Changes
 08-09-2021     0.1       Tekad          Initial Document
 03-10-2021     0.2       Tekad          Penambahan save local data dan save cloud dengan firebase
```

# 1. Introduction
Incremental Game, atau bisa disebut juga Game Clicker, adalah video game yang game playnya terdiri dari pemain yang melakukan tindakan sederhana seperti mengklik layar berulang kali, bahkan mengklik menjadi tidak perlu di beberapa titik, karena game tersebut dimainkan sendiri, termasuk saat pemain tidak ada, maka game ini disebut idle.

## 1.1. Purpose & Objective
Incremental ditargetkan untuk pemain casual agar dapat dimainkan di sela-sela aktifitas para pemain. Target utama dalam game ini adalah untuk mendapatkan coin sebanyak-banyaknya dengan cara mengklik/tap dengan menggunakan dan mengupgrade kemampuan yang tersedia.

## 1.2. Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut: • Klik/tap untuk menambah gold (Tap to collect gold) • Menambah gold secara otomatis sesuai modifiernya ( Auto Collect Gold) • Membuka dan mengupgrade kemampuan pemain (Unlock Resource) • Membuat penyimpanan cloud dan local

# 2. Technical Overview
## 2.1. Target System Requirements
•	Platform/OS: Android 4.1 API level 16
•	RAM: 512MB
## 2.2. Tools Used
```
Users      tool          use            
prog     Unity       2018.3.3f1          
prog     Java SDK    JDK & JRE 8             
prog     Firebase        -       
```     
## 2.3. Engines & Middleware
Game ini akan dibuat menggunakan Unity2D game engine dan Database yang digunakan menggunakan Firebase.

## 2.4. File Format
```
Type     Extension        Description            
Asset     .png       asset gambar untuk game          
Code      .cv          code C# untuk game     
```
        
## 2.5. Technical Code
### 2.5.1. Technical specification
```
Type                     Description                    
Platform                Android Mobile                 
Programming language         C# 
```

# 3. Technical Feature
## 3.1. Unlock Resource
Ketika koin yang dimiliki player sudah cukup atau lebih besar daripada harga resource yang belum dibuka, maka player dapat membuka (unlock) resource tersebut.
### 3.1.1. Implementation 1 – Active/Deadactive Game Object
Setiap resource unlock cost merupakan game object sehingga ketika game object tersebut active maka resource yang mewakili game object resource unlock cost tersebut akan ter-unlock.
### 3.1.2. Selected Implementation
Fitur unlock resource akan menggunakan implementasi 1 karena lebih mudah dalam pengerjaannya
## 3.2. Tap to Collect Gold
Player dapat men-tap gambar koin pada layar untuk mendapatkan gold. Banyaknya gold yang didapat setiap tap adalah total output gold setiap resource yang sudah ter-unlock.
### 3.2.1. Implementation 1 – Tap Area
Membuat game object Tap Area yang mencakup semua area yang dapat di tap oleh player untuk mendapatkan gold.
### 3.2.2. Selected Implementation
Dengan menggunakan Tap Area maka player dapat tap dimana saja asal didalam Tap Area tersebut.
## 3.3. Auto Collect Gold
Player akan mendapatkan gold secara otomatis tanpa perlu tap koin setiap detik. Jumlah gold yang didapatkan per detik adalah 10% dari output gold normal (dengan tap koin)
### 3.3.1. Implementation 1 – Game Manager
Game manager akan mengeksekusi fungsi auto-collect setiap detik. Dalam fungsi tersebut dapat berisi menghitung jumlah gold yang didapat lalu tambahkan ke property total gold pada game manager
### 3.3.2. Selected Implementation
Selected Implementation 1 yaitu game manager karena belum ada solusi lain
## 3.4. Save data local
Load data dari storage local.
### 3.4.1. Implementation 1 – playerPrefs
Load data menggunakan PlayerPrefs. Data yang akan di load dalam bentuk JSON, maka kita perlu konversi ke class UserProgressData. Jika tidak didapatkan key datanya, maka perlu dibuatkan key baru dan load permainan baru.
### 3.4.2. Selected Implementation
Selected Implementation 1 yaitu playerPrefs karena lebih cepat pengerjaannya dan sudah didukung oleh Unity.
## 3.5. save data cloud
Load data dari storage cloud
## 3.5.1. Implementation 1 – FireBase
Dapatkan cloud storage-nya terlebih dahulu. Kemudian dapatkan datanya dalam bentuk JSON. Lalu konversi data JSON tersebut ke class UserProgressData. Jika berhasil mendapatkan file JSON, maka load scene permainannya. Jika tidak berhasil mendapatkan file JSON, maka load game dari local storage.
### 3.5.2. Selected Implementation
Selected Implementation 1 yaitu firebase karena belum ada solusi lain
# 4. Technical Design
## 4.1. Class Diagram
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/09953f8c-f22d-46c4-a5b2-ad1b812675c4/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20211006%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211006T155425Z&X-Amz-Expires=86400&X-Amz-Signature=d026f166d7694ab5082bf851c946ae3aca0844b8dcc2fc5435acfc9eab5c8338&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)
## 4.2. Activity Diagram
 
# 5. Administrative Data
## 5.1. Firebase

# 6. Other Notes
Modul ini digunakan untuk mengimplementasikan game Incremental Tugas Studi independent Agate

