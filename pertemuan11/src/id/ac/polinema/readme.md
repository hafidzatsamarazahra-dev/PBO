# Pengantar Konsep Pemrograman Berorientasi Objek

<h4>Nama : Hafidza Tsamara Z.<br>
NIM : 254107020034<br>
Kelas : TI-2G<br>
Repository [link] : https://github.com/hafidzatsamarazahra-dev/PBO.git <h4>

## pertanyaan
Jawab secara singkat (2-3 kalimat untuk masing-masing pertanyaan):

– (a) sebutkan prinsip SOLID mana yang dibuktikan oleh fakta bahwa Account.java
dan Bank.java tidak berubah sama sekali setelah BusinessAccount ditambahkan,
dan jelaskan mengapa.

– (b) processMonthEnd() memakai instanceof InterestBearing, bukan instanceof
SavingsAccount. Jelaskan mengapa BusinessAccount otomatis diperlakukan benar
(tidak dikenai bunga) tanpa Bank.java perlu tahu apa pun tentang keberadaannya.

– (c) Suatu saat nanti, InMemoryAccountRepository akan diganti kelas lain yang menyimpan data ke database. Jelaskan mengapa Bank.java tidak perlu diubah satu baris
pun untuk pergantian itu, dan prinsip SOLID mana yang membuat ini mungkin

### jawaban
(a) Prinsip Open/Closed Principle (OCP), karena Account.java dan Bank.java tetap bisa digunakan tanpa perubahan ketika BusinessAccount ditambahkan. Artinya, sistem terbuka untuk pengembangan fitur baru, tetapi tidak perlu mengubah kode yang sudah ada.

(b) Karena processMonthEnd() memeriksa apakah akun mengimplementasikan interface InterestBearing, bukan berdasarkan jenis kelasnya. BusinessAccount yang tidak mengimplementasikan interface tersebut otomatis tidak dikenai bunga, sehingga Bank.java tidak perlu mengetahui keberadaan kelas tersebut.

(c) Karena Bank.java seharusnya bergantung pada abstraksi AccountRepository, bukan langsung pada implementasi penyimpanan data. Dengan demikian, implementasi repository dapat diganti tanpa mengubah Bank.java, sesuai prinsip Dependency Inversion Principle (DIP).