## 1. Persiapan

* Pindah ke branch main

`git switch main`

* Tarik semua perubahan terbaru dari server

`git pull origin main`

* Buat branch baru bernama 'integration-staging' dari main yang sudah terupdate

`git switch -c integration-staging`

***


## 2. Proses Penggabungan: Satu per Satu

Mari kita mulai dengan HalamanLogin sebagai contoh:

a. Update Branch Fitur dengan main Terbaru (Sangat Direkomendasikan)
Sebelum menggabungkan HalamanLogin ke integration-staging, ada baiknya HalamanLogin "diberi tahu" tentang semua perubahan yang sudah ada di main. Ini dilakukan dengan rebase.


* Pindah ke branch yang mau digabungkan

`git switch HalamanLogin`

* Terapkan perubahan dari 'main' ke branch ini

`git rebase main`

PENTING: Perintah git rebase main mungkin akan langsung memunculkan konflik. Jika ada konflik, Git akan ngasih tau. (Lihat cara menanganinya di bagian 3).

***


* Kembali ke branch integrasi

`git switch integration-staging`

* Gabungkan HalamanLogin. --no-ff membuat commit merge yang jelas dalam history

`git merge --no-ff HalamanLogin`

b. Uji Coba Aplikasi 
Setelah setiap merge berhasil, segera jalankan dan uji aplikasi. Pastikan halaman login dan fitur terkait masih berfungsi seperti seharusnya.

c. Ulangi untuk Semua Branch Lainnya
Lakukan langkah a, b, dan c untuk semua branch yang lain, satu per satu:

`git switch HalamanLoginDua -> git rebase main -> git switch integration-staging -> git merge --no-ff HalamanLoginDua` -> Uji Aplikasi.

`git switch Blade -> git rebase main -> git switch integration-staging -> git merge --no-ff Blade` -> Uji Aplikasi.

Dan seterusnya untuk ManajemenMeja, ManajemenReservasi, dan ManajemenMeja1.


## 3. Menangani Konflik (Merge Conflict)

`CONFLICT (content): Merge conflict in routes/web.php`
`Automatic merge failed; fix conflicts and then commit the result.`

Apa yang harus dilakukan:

Buka file yang konflik (misalnya routes/web.php)

Akan ada penanda seperti ini:

PHP
`<<<<<<< HEAD`
`Route::get('/dashboard', [DashboardController::class, 'index']);`
`=======`
`Route::get('/meja-manajemen', [TableController::class, 'manage']);`
`>>>>>>>`

Hapus penanda <<<<<<<, =======, >>>>>>> dan putuskan kode mana yang ingin disimpan. butuh keduanya, atau salah satunya, atau gabungan keduanya.
Contoh hasil perbaikan:

PHP
`Route::get('/dashboard', [DashboardController::class, 'index']);`
`Route::get('/meja-manajemen', [TableController::class, 'manage']);`

Simpan file tersebut.

Tandai bahwa konflik telah diselesaikan:

Bash

`git add <nama_file_yang_konflik>`
Contoh: git add routes/web.php

Lanjutkan proses:

Jika konflik terjadi saat rebase, jalankan: `git rebase --continue`

Jika konflik terjadi saat merge, jalankan: `git commit` (Git sudah menyiapkan pesan commit, jadi tinggal simpan).