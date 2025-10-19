Tentu, selain `feat` (fitur baru) dan `fix` (perbaikan bug), ada banyak jenis awalan (prefix) lain yang umum digunakan dalam pesan commit. Standar ini dikenal sebagai Conventional Commits, yang membantu membuat riwayat Git lebih mudah dibaca dan dipahami.

Berikut adalah beberapa awalan yang paling sering digunakan:

## Awalan Umum Lainnya
`docs`: Perubahan yang hanya memengaruhi dokumentasi.

Contoh: docs: Menambahkan penjelasan untuk API login

`style`: Perubahan yang tidak memengaruhi logika kode, seperti merapikan format, spasi, atau titik koma.

Contoh: style: Merapikan format kode pada UserController

`refactor`: Perubahan kode yang tidak memperbaiki bug atau menambah fitur, tetapi meningkatkan struktur atau desain internal kode.

Contoh: refactor: Menyederhanakan logika pada fungsi kalkulasi harga

`test`: Menambah atau memperbaiki test yang sudah ada.

Contoh: test: Menambahkan unit test untuk validasi email

`chore`: Tugas-tugas rutin atau pemeliharaan yang tidak berhubungan dengan kode produksi, seperti meng-update library atau mengubah konfigurasi build.

Contoh: chore: Update versi Laravel ke 12.25.0

`perf`: Perubahan kode yang meningkatkan performa.

Contoh: perf: Mengoptimalkan query database untuk halaman produk

## Awalan Tambahan
`build`: Perubahan yang memengaruhi sistem build atau dependensi eksternal (contoh: npm install, composer update).

`ci`: Perubahan pada file dan skrip konfigurasi CI/CD (Continuous Integration/Continuous Deployment).

`revert`: Jika commit tersebut mengembalikan perubahan dari commit sebelumnya.