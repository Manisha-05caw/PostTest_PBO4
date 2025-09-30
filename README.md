# PostTest_PBO4

# Abstraction (interface / abstract class)

Interface Searchable (di penitipan_hewan/model/Searchable.java) mendefinisikan satu kontrak perilaku, yaitu method boolean cocok(String key). Kontrak ini mewajibkan setiap kelas yang “bisa dicari” untuk menentukan sendiri logika pencocokan kata kuncinya. Kelas-kelas model Hewan, Pemilik, dan Petugas mengimplementasikan interface tersebut dan menuliskan logika masing-masing—misalnya Hewan mencocokkan key terhadap nama dan jenis, sedangkan Pemilik mencocokkannya ke nama, alamat, noHp, dan bahkan nilai umur, dan Petugas mencocokkannya ke nama, jenisKelamin, serta umur. Karena kontraknya sama, CrudService bisa memanggil obj.cocok(key) pada objek-objek yang berbeda tanpa perlu tahu tipenya secara spesifik; inilah esensi abstraksi: menyembunyikan detail implementasi di balik antarmuka yang seragam.

<img width="724" height="255" alt="image" src="https://github.com/user-attachments/assets/d7d0f289-5346-4989-a2d5-3ab254d94a2c" />

Abstraction juga tampak pada kelas Orang yang kini dideklarasikan sebagai public abstract class Orang (di penitipan_hewan/model/Orang.java). Kelas ini memuat state dan perilaku umum—nama, umur, accessor (getter/setter), serta toString()—namun menambahkan satu method abstrak public abstract String getPeran(); yang tidak memiliki badan di kelas induk. Dengan cara ini, Orang tidak bisa di-instansiasi langsung dan memaksa setiap turunan untuk mendeskripsikan perannya sendiri. Dua kelas turunanmu, Pemilik dan Petugas, kemudian memenuhi kontrak ini dengan menyediakan implementasi konkret dari getPeran() yang masing-masing mengembalikan “Pemilik” dan “Petugas”. Kombinasi interface Searchable dan kelas abstrak Orang membuat hierarki modelmu bersih: hal-hal yang generik dan wajib ada ditaruh di level abstraksi yang tepat, sementara detail tiap entitas diturunkan ke kelas konkret.

<img width="1752" height="1104" alt="image" src="https://github.com/user-attachments/assets/ff17bd42-da25-4cc7-87a5-6e01a9e4aee3" />


# Overriding (polimorfisme lewat override method)

=> @Override

Memberi tahu compiler bahwa kita menimpa (override) method bawaan dari class Object. Semua class di Java otomatis turunan dari Object, dan Object punya method toString(). Dengan override, kita bisa menampilkan format sesuai keinginan.

=> public String toString()

Method ini akan dipanggil otomatis kalau objek dicetak dengan System.out.println(). Jadi kita tidak perlu memanggil secara manual.

<img width="1829" height="592" alt="image" src="https://github.com/user-attachments/assets/b5bc029f-97c3-49b2-bccd-7ad0909f80be" />

=> Program dimulai dari method main, yaitu sistem menyiapkan sebuah scanner untuk membaca input dari pengguna dan sebuah ArrayList untuk menyimpan daftar hewan yang dititipkan.

=> Selanjutnya program masuk ke dalam sebuah perulangan while yang berfungsi menampilkan menu utama berulang kali. Menu tersebut berisi beberapa pilihan, yaitu menambahkan hewan baru, melihat daftar hewan, mengubah data hewan, menghapus hewan, serta keluar dari program. Setelah menu ditampilkan, pengguna diminta memilih salah satu opsi dengan memasukkan angka. ka pengguna memilih opsi pertama, program akan meminta data hewan berupa nama, jenis, dan umur, kemudian membuat objek baru dari class Hewan dan menambahkannya ke dalam daftar. Jika pengguna memilih opsi kedua, program akan menampilkan seluruh data hewan yang ada di dalam ArrayList.

=>Jika pengguna memilih opsi ketiga, program akan menampilkan daftar hewan, meminta pengguna memilih hewan mana yang ingin diubah, lalu memperbarui data tersebut dengan input baru yang dimasukkan. Jika memilih opsi keempat, program akan menampilkan daftar hewan, lalu pengguna bisa memilih salah satu hewan untuk dihapus dari daftar. Sedangkan jika pengguna memilih opsi kelima, maka nilai variabel jalan akan diubah menjadi false sehingga perulangan berhenti dan program berakhir.

<img width="1696" height="877" alt="image" src="https://github.com/user-attachments/assets/1a02a31e-5cd6-4708-9c37-2aa9f7d94403" />

<img width="1762" height="795" alt="image" src="https://github.com/user-attachments/assets/f3d8d29a-f720-4dc9-b6f5-ab5f153b4c5c" />

<img width="1886" height="441" alt="image" src="https://github.com/user-attachments/assets/9a0f5f87-be32-4402-84d4-b82c1bc1e78c" />


# Overloading 

cariPetugas() membaca kata kunci, menurunkannya ke huruf kecil, lalu menelusuri daftarPetugas. Untuk setiap Petugas p, ia cek apakah p.getNama() atau p.getJenisKelamin() (keduanya diturunkan hurufnya) mengandung kata kunci. Jika cocok, objek dicetak dan flag ditemukan diubah menjadi true. Setelah loop, jika tidak ada yang cocok, muncul “Petugas tidak ditemukan.”

cariTransaksi() bekerja mirip, tetapi objek yang dicari Transaksi. Kata kunci dibandingkan ke tiga sisi: nama Pemilik, nama Hewan, atau nama Petugas di dalam transaksi. Jika salah satu mengandung kata kunci, transaksi dicetak; kalau tidak ada hasil, dicetak “Transaksi tidak ditemukan.”

readIntSafe() dan readDoubleSafe() adalah helper untuk validasi input numerik. Keduanya menjalankan while(true): baca satu baris, coba Integer.parseInt(...) atau Double.parseDouble(...) atas line.trim(). Jika parsing gagal (lempar Exception), tampilkan pesan “Input harus angka…” dan ulangi meminta input hingga valid. Ini mencegah NumberFormatException menghentikan program.

<img width="1566" height="666" alt="image" src="https://github.com/user-attachments/assets/2562c9d0-e60f-43ba-89a0-f12c70d52fca" />

Ada tiga versi method dengan nama yang sama tetapi parameter berbeda: cariHewan() tanpa parameter (mode interaktif yang membaca kata kunci dari pengguna), cariHewan(String nama) untuk pencarian berdasarkan nama secara presisi, dan cariHewan(int umur) untuk pencarian berdasarkan umur. Ketiganya dipilih oleh compiler berdasarkan tanda tangan (signature) saat pemanggilan. Artinya, walaupun namanya identik, perilaku yang dieksekusi bergantung pada jenis argumen yang diberikan—tanpa perlu mengubah nama method atau menambah flag tambahan. Overloading ini memperkaya antarmuka layanan pencarian agar fleksibel dipakai di berbagai konteks pemanggilan.

<img width="1907" height="1126" alt="image" src="https://github.com/user-attachments/assets/cbe605bd-04c0-4185-a471-5748ee63814d" />

