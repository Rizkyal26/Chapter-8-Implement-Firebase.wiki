# Welcome to the Chapter-8-Implement-Firebase wiki!

## Content Version History

| TIME | VER | AUTHOR | CHANGE |
| ------ | ------ | ------ | ------ |
| 09-09-2021 | 0.0 | Agate Academy | Initial Document | 
| 10-09-2021 | 0.1 | Rizky Alfiansyah | Menambahkan fitur Firebase agar game dapat load dari penyimpanan local dan penyimpanan Cloud | 

## 1. Introduction 
Incremental game adalah game casual dimana player harus memainkan game ini dengan mengumpulkan gold coin sebanyak mungkin. Player bertujuan untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya. Di sini kita akan menggunakan elemen tap-tap untuk menghasilkan gold yang memperkaya player.

## 1.1 Purpose & Objective
 Incremental Game ditargetkan untuk anak-anak sampai remaja. game ini diharap dapat dimainkan mereka di sela-sela waktu istirahat dengan santai sambil mendengarkan bgm yang terdapat pada game ini.
target utama game ini adalah player mampu mengkoleksi semua achivement yang ada. achievement dapat di beli dengan jumlah gold coin tertentu. tidak hanya itu, achievement ini dapat di upgrade untuk meningkatkan pula koin yang telah di dapat

## 1.2 Project Scope
 pada game ini akan di implementasikan fitur-fitur berikut ini : 
1. tap area coin
2. sistem Auto Collect Resource pada Incremental Game.
3. Singleton pada script.
4. Mengimplementasi fitur Unlock dan Upgrade Resource.
5. Mengimplementasi fitur Firebase dan Load From cloud

## 2. Technical Overview
## 2.1  Target System Requirements
Platform/OS: Android 4.1.1 (Jellybean) / Windows 7 Sp1
RAM: 512 MB

## 2.2 Tool Used
| USERS | TOOL | USE | 
| ------ | ------ | ------ |
| Prog | Java_Sdk | JDk | 
| Prog | Unity | 2018.3.3 |
| Prog | Firebase | FirebaseAnalytics and FirebaseStorage Package | 

## 2.3 Engine & Middleware
game ini dibuat dengan Unity2D Engine dngan mengimplementasikan sistem penyimpanan data ke Server Cloud dengan menggunakan Firebase.

## 2.4 File Format
| Category | Format | Notes | 
| ------ | ------ | ------ |
| Assets| .PNG | JDk | Image Used In game |
| Code Scripts | .CS | GameScript |
| Firebase | Plugin | Plugins

## 3. Technichal Feature
### 3.1 Fitur A
Pada game, objek-objek seperti Coin, Achievement dan tap area akan terpengaruh bila di ta., jika di tap, gold akan terus bertambah sesuai jumlah achievement ketika dimainkan.
#### 3.1.1 Solution 1
Player dapat tap area sekitar koin untuk mendapatkan koin dan mengumpulkan nya sebanyak mungkin tanpa batas. Namun hal ini memerlukan proses yang cukup lama karena koin yang ditambahkan berkisar +2
#### 3.1.2 Solution 2 
Player dapat meng upgrade koin dan mengupgrade Achievement. Achievement dapat di Upgrade ke beberapa tahap. Tiap achievement mendapatkan perolehan Gold yang berbeda sesuai level nya.
#### 3.1.3 Selected Implementation 
Disarankan Untuk Player bermai dengan memanfaatkan fitur ke 2 yaitu upgrade Achievement. Hal ini didasarkan agar perolehan gold bisa lebih banyak dan cepat terkumupul

### 3.2 Fitur B
Pada game ini terdapat fitur autosave (menyimpan data secara otomatis) bisa melalui Penyimpanan Lokal ataupun Cloud server Firebase
#### 3.2.1 Solution 1
Load From Local
	Pada fitur ini data permainan kita akan di simpan pada penyimpanan lokal (Internal Atau External). Kelebihan fitur ini adalah game bisa di load secara offline tanpa jaringan internet 
#### 3.2.2 Solution 2
Load From Cloud
	Pada fitur ini data permainan kita akan di simpan pada penyimpanan server/Cloud dengan media perantara Firebase. Kelebihan fitur ini adalah data game akan di back up ke server dan tidak mudah terhapus secara tidak sengaja 
#### 3.2.3 Selected Implementation
Karena game ini bisa dijalankan secara Offline atau Online. Maka untuk penyimpanan data game lebih di sarankan secara “Load From Cloud” hal ini agar menghemat ruang memori dan menjamin data game supaya tidak mudah terhapus secara tidak sengaja. 

## 4. Technical Design 
### 4.1 Class Diagram
![](https://github.com/Rizkyal26/Chapter-8-Implement-Firebase/blob/Step1/Wiki_Images/Class%20Diagram.drawio.png) <br>

### 4.2 Activity Diagram 
![](https://github.com/Rizkyal26/Chapter-8-Implement-Firebase/blob/Step1/Wiki_Images/UML.drawio.png)

## 5 Administrative Data
### 5.1 Server 
| ITEM | VALUE | 
| ------ | ------ | 
| HOST IP | 74.125.24.100 | 
| DOMAIN NAME | https://console.firebase.google.com/ | 

### 5.2 Storage
| ITEM | VALUE | 
| ------ | ------ | 
| Domain Name | gs://dilo-incremental-game-7c739.appspot.com | 

### 5.3 OTHER
| ITEM | VALUE | 
| ------ | ------ | 
| PROJECT NAME | INCREMENTAL GAME |
| PACKAGE NAME |  com.Agate.IncrementalGame
