## 1. Buat Kunci SSH Baru 🔑
Buka terminal (Git Bash di Windows, atau Terminal di macOS/Linux) dan jalankan perintah berikut. Ganti "your_email@example.com" dengan email yang kamu gunakan untuk akun GitHub.

`ssh-keygen -t ed25519 -C "your_email@example.com"`
* ssh-keygen adalah perintah untuk membuat kunci.
* -t ed25519 menentukan algoritma enkripsi yang modern dan aman (ini yang direkomendasikan GitHub).
* -C "..." adalah komentar untuk memberi label pada kuncimu.# 

Setelah menjalankan perintah itu, kamu akan ditanya beberapa hal:

* Enter a file in which to save the key...: Tekan Enter saja untuk menerima lokasi default (~/.ssh/id_ed25519).

* Enter passphrase (empty for no passphrase):: Kamu bisa mengisi passphrase (kata sandi tambahan) untuk keamanan ekstra atau biarkan kosong dengan menekan Enter. Jika kamu mengisinya, tekan Enter lagi untuk konfirmasi.

* Tentu, ini cara membuat kunci SSH (SSH key) untuk GitHub. Prosesnya terdiri dari membuat kunci di komputermu, lalu menambahkan kunci publiknya ke akun GitHub.


## 2. Tambahkan Kunci SSH ke ssh-agent 💻 (bash)
ssh-agent adalah program di latar belakang yang menyimpan kunci privatmu.

Jalankan ssh-agent:

`eval "$(ssh-agent -s)"`
Tambahkan kunci SSH privatmu ke ssh-agent:

`ssh-add ~/.ssh/id_ed25519`

## 3. Tambahkan Kunci Publik ke Akun GitHub 🌐
Sekarang, kamu perlu menyalin kunci publik (.pub) dan menempelkannya di pengaturan GitHub.

Salin kunci publik ke clipboard.

Windows (Git Bash):
`clip < ~/.ssh/id_ed25519.pub`
macOS:
`pbcopy < ~/.ssh/id_ed25519.pub`
Linux:
`cat ~/.ssh/id_ed25519.pub | xclip -selection clipboard`

* Jika perintah di atas tidak ada, buka file ~/.ssh/id_ed25519.pub dengan teks editor dan salin isinya secara manual.

* Buka GitHub di browser:

* Klik gambar profilmu di pojok kanan atas, lalu pilih Settings.

* Di menu sebelah kiri, klik SSH and GPG keys.

* Klik tombol New SSH key atau Add SSH key.

* Di kolom Title, beri nama yang deskriptif untuk kuncimu (misalnya, "Laptop Kantor" atau "MacBook Pribadi").

* Di kolom Key, tempel (paste) kunci publik yang sudah kamu salin tadi.

* Klik Add SSH key. Kamu mungkin akan diminta memasukkan kata sandi GitHub untuk konfirmasi.

## 4. Uji Koneksi Kamu ✅
Terakhir, verifikasi apakah koneksinya sudah berfungsi dengan menjalankan perintah ini di terminal:


`ssh -T git@github.com`
* Kamu mungkin akan melihat peringatan tentang keaslian host. Ketik yes dan tekan Enter. Jika berhasil, kamu akan melihat pesan seperti ini:

`Hi username! You've successfully authenticated, but GitHub does not provide shell access.`

