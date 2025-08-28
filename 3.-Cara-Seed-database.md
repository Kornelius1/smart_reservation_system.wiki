cara ini mengirimkan/seed username,password,email,atau apapun yang didefenisikan di seeder tanpa menghapus data di database sebelumnya
* jalankan pgadmin4
* `php artisan db:seed --class=DatabaseSeeder `
nama class sesuai dengan nama seeder
* `php artisan ser`

# kalau dari awal belum pernah melakukan migrate, gunakan
`php artisan migrate:fresh --seed`