cpanel

`* * * * * cd /path/ke/proyek-laravel-anda && php artisan schedule:run >> /dev/null 2>&1`

`/usr/local/bin/php /home/username_cpanel_anda/public_html/artisan schedule:run >> /dev/null 2>&1`

keterangan:

`/usr/local/bin/php`: Ini adalah path ke PHP di server (mungkin berbeda, cek dokumentasi hosting).

`/home/username_cpanel_anda/public_html/`: Ini adalah path ke folder proyek Laravel di server.

`/dev/null 2>&1`: Ini  untuk membuang output agar tidak menumpuk.