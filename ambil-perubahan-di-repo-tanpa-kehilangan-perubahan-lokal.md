cara 1:
- `git add .`
- `git commit -m "masukkan pesan commit`
- `git pull`

cara 2: katanya paling aman
- `git stash`
- `git pull`
- `git stash pop`

cara 3: katanya paling rapi
- `git add .`
- `git commit -m "masukkan pesan commit"`
- `git pull --rebase`

keterangan: 
* `git stash` Perintah ini "membersihkan" working directory dan menyimpan perubahan lokalnya di tempat aman
* `git pull`Sekarang lokalnya sudah update dengan kode terbaru
* `git stash pop` Ini akan menerapkan kembali perubahan yang tadi disimpan di atas kode baru. Jika ada konflik di sini, Git akan memberitahu Anda untuk menyelesaikannya
* `git pull --rebase` menjalankan perintah git stash, git fetch, git rebase