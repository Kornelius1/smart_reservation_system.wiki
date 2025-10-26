A. Buat Symlink Storage
File Anda di-upload ke storage/app/public/images/rooms. Folder ini tidak dapat diakses publik. Anda perlu membuat "symlink" (pintasan) dari public/storage ke storage/app/public.

Buka terminal Anda, masuk ke direktori root proyek Laravel Anda, dan jalankan perintah ini:
`php artisan storage:link`