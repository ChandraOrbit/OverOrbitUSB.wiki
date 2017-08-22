# OverOrbitUSB
"Saya adalah manusia biasa yang mencoba melihat dari kacamata universalitas." -Chandra Orbit.

###Informasi Umum
OverOrbitUSB adalah alat untuk menghasilkan sketsa untuk Arduinos saat digunakan sebagai HID Attack. Perangkat ini dirancang di sekitar perangkat dengan chip ATMEGA32U4, seperti CJMCU-BEETLE, atau perangkat LilyGo "BadUSB" baru yang muncul di ebay dan aliexpress yang terlihat seperti stik USB namun mengandung Arduino. 
Beberapa alat lain di luar sana yang melakukan hal serupa tidak memiliki banyak pilihan penyesuaian seperti opsi Bypass UAC atau opsi gelembung notifikasi. Saya ingin sesuatu yang bisa dengan cepat menghasilkan muatan khusus dan itu tidak memerlukan tambahan untuk dipasang di luar perpustakaan Python standar dan Arduino IDE. Ini adalah rilis pertama, jadi harapkan masalah.

###Persyaratan
- Arduino yang mendukung emulasi keyboard
- Python 2.7 (versi Python 3 dalam prosesnya)
- Arduino IDE: https://www.arduino.cc/en/Main/Software
- NicoHood's HID: https://github.com/NicoHood/HID/ (Ini dapat diinstal langsung dari Arduino IDE dari menu: Sketch -> Sertakan Library-> manage Libraries and search for "HID-Project")

###Menggunakan
1. mulai dengan meluncurkan OverOrbitUSB.py
2. Pilih OS target
3. Pilih payload spesifik
4. Isi pengaturan yang diperlukan
5. Buat file .ino
6. Buka file .ino di Arduino IDE
7. Flash sketsa ke perangkat Arduino Anda

### Catatan

1. Setelah mengedipkan muatan, IDE Arduino akan melepaskan Arduino, maka secara otomatis akan menyambung kembali, dan mengirimkan muatannya. Siap untuk karakter untuk tiba-tiba diketik ke layar; Saya sarankan untuk memiliki notepad atau yang serupa buka dan fokus saat anda flash sketsa
2. OverOrbitUSB saat ini menjatuhkan file .ino dan berkas Metasploit .rc di direktori kerja, jadi cari di sana.
3. Untuk teknik UAC Bypass, timing adalah kunci. Perangkat lama akan membuka Terminal dengan hak Admin dengan kecepatan lebih lambat, dan oleh karena itu Anda mungkin perlu menyesuaikan penundaan () pada fungsi BypassUAC dalam sketsa.
4. Ini baru permulaan. Banyak muatan, fitur, opsi dan penambahan akan semakin banyak.
5. Tolong berkontribusi jika ada sesuatu yang perlu ditambahkan.

##Penolakan
Jangan melakukan sesuatu yang ilegal dengan ini.
Penggunaan OverOrbitUSB untuk menyerang target tanpa persetujuan bersama adalah ilegal. Ini adalah tanggung jawab pengguna akhir untuk mematuhi semua undang-undang lokal, provinsi / negara bagian dan federal yang berlaku. Pengembang menganggap TIDAK bertanggung jawab dan TIDAK bertanggung jawab atas penyalahgunaan atau kerusakan yang disebabkan oleh program ini.

##Tentang saya
Anda bisa menemukan saya di: www.orbitsolusi.com

##Terima kasih
Terima kasih untuk istri saya yang cantik karena telah menyelesaikan malam-malam saya saat saya mengerjakan ini, dan dukungan fantastis yang selalu dia berikan kepada saya.

### CHANGELOG

V0.1
- Ditambahkan muatan baru yang mengambil username dan computername dan mengirimkannya ke pendengar
- opsi penyesuaian ke gelembung pemberitahuan.
- komit awal