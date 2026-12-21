# Pengantar Konsep Pemrograman Berorientasi Objek

<h4>Nama : Hafidza Tsamara Z.<br>
NIM : 254107020034<br>
Kelas : TI-2G<br>
Repository [link] : https://github.com/hafidzatsamarazahra-dev/PBO.git <h4>

## jawaban pertanyaan
(a) Jelaskan mengapa query ditulis dengan ? pada PreparedStatement, dan apa yang akan terjadi pada Sci-fi's bila SQL dirakit dengan penyambungan teks.

Tanda tanya (?) digunakan sebagai parameter agar nilai input dipisahkan dari perintah SQL sehingga lebih aman dari SQL injection. Jika menggunakan penyambungan teks, tanda petik pada nama Sci-fi's dapat merusak sintaks SQL dan menyebabkan query gagal dijalankan.

(b) FrmKategori hampir tidak berubah saat backend pindah dari memori ke database. Konsep OOP apa yang memungkinkan hal ini, dan di bagian kode mana kontraknya ditulis?

Konsep yang memungkinkan hal ini adalah abstraction karena form hanya mengetahui fungsi method backend tanpa perlu mengetahui cara data disimpan. Kontraknya ditunjukkan melalui method publik seperti getAll(), getById(), search(), save(), dan delete() pada class Kategori.

(c) DBHelper.getConnection() membuka koneksi baru untuk setiap operasi. Sebutkan satu kelebihan dan satu kekurangan pendekatan ini.

Kelebihannya adalah pengelolaan koneksi lebih sederhana karena setiap operasi menggunakan koneksi sendiri yang otomatis ditutup melalui try-with-resources. Kekurangannya adalah proses membuka koneksi berulang kali membutuhkan waktu dan sumber daya lebih banyak dibandingkan menggunakan connection pool.