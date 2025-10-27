1. cara dari server hosting:
cpanel

`* * * * * cd /path/ke/proyek-laravel-anda && php artisan schedule:run >> /dev/null 2>&1`

`/usr/local/bin/php /home/username_cpanel_anda/public_html/artisan schedule:run >> /dev/null 2>&1`

keterangan:

`/usr/local/bin/php`: Ini adalah path ke PHP di server (mungkin berbeda, cek dokumentasi hosting).

`/home/username_cpanel_anda/public_html/`: Ini adalah path ke folder proyek Laravel di server.

`/dev/null 2>&1`: Ini  untuk membuang output agar tidak menumpuk.

2. cara dari task scheduler
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fdc3f4ff-280b-4ed8-964c-62f2d9bdb039" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/55fefbac-3ed8-40cb-9181-ca951aa5c22a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/49f2ec75-81e6-4090-a875-91c967fc7b42" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/eb897f54-2f54-4783-adf9-52198db6a171" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/add3ca79-1b06-4097-af40-85b151abf7e9" />

3. cara manual
`php artisan schedule:run`
