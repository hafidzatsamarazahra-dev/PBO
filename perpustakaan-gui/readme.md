# Pengantar Konsep Pemrograman Berorientasi Objek

<h4>Nama : Hafidza Tsamara Z.<br>
NIM : 254107020034<br>
Kelas : TI-2G<br>
Repository [link] : https://github.com/hafidzatsamarazahra-dev/PBO.git <h4>

## jawaban pertanyaan
(a) Jelaskan perbedaan event source, listener, dan handler dengan contoh dari tombol Simpan. Mengapa blok initComponents() tidak boleh diedit?

Event source adalah komponen yang menghasilkan event, yaitu tombol btnSimpan. Listener adalah objek yang mendengarkan event dari tombol tersebut, sedangkan handler adalah method btnSimpanActionPerformed() yang menjalankan aksi penyimpanan. Blok initComponents() tidak boleh diedit karena dibuat dan dikelola otomatis oleh NetBeans Matisse sehingga perubahan sebaiknya dilakukan melalui tab Design atau method handler.

(b) Mengapa setelah save() kode memanggil tampilkanData() dan tidak menambah baris ke tabel secara langsung?

Karena backend merupakan sumber utama data, sedangkan JTable hanya berfungsi menampilkan data. Dengan memanggil tampilkanData(), tabel mengambil kembali data terbaru dari backend sehingga hasil tambah maupun ubah tetap sesuai dengan data yang tersimpan.

(c) Pertemuan berikutnya data diganti dari memori ke database. Bagian mana dari form yang perlu diubah, dan mengapa?

Idealnya, bagian form tidak perlu diubah karena form hanya memanggil method backend seperti getAll(), save(), delete(), dan search(). Perubahan penyimpanan dari memori ke database dilakukan pada implementasi backend, selama antarmuka method yang digunakan form tetap sama.