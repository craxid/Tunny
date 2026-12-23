# Tunny

VPN untuk Android: WARP satu tombol, plus mode Xray untuk config
milikmu sendiri. Nama dari TUN + Tunnel.

Tunny masih dalam pengembangan (versi 0.0.32) dan belum dirilis
untuk umum. Repo ini adalah rumah rilisnya: `update.json` dan
`CHANGELOG.md` di sini yang dibaca aplikasi untuk memeriksa
pembaruan.

## Yang bisa dilakukan

- **WARP** — tunnel WireGuard ke Cloudflare WARP, akun didaftarkan
  otomatis dan kredensialnya disimpan lokal di perangkat. Kunci
  lisensi WARP+ bisa diterapkan dari Pengaturan.
- **Xray** — tempel config milikmu, formatnya dikenali otomatis:
  tautan `vmess://`, `vless://`, `trojan://`, `ss://`, `socks://`,
  `http://`, `wireguard://`, config JSON Xray, langganan base64,
  atau berkas `.conf` WireGuard. Profil bisa diedit lewat formulir
  biasa tanpa menyentuh JSON mentah.
- **Akun gratis** — buat akun VMess/VLESS/Trojan/Shadowsocks dari
  server Tunny langsung di aplikasi, TLS atau non-TLS, masa aktif
  1 hari. Batas pembuatan 1 kali per hari, atau 3 kali per hari
  bila masuk dengan akun Google; sesudah batas tercapai, menonton
  iklan membuka pembuatan tambahan dan memperpanjang masa aktif.
- **Tiga rute** untuk mode Xray: Langsung (perangkat → server Xray
  → internet), WARP duluan (perangkat → WARP → server Xray →
  internet), dan WARP belakangan (perangkat → server Xray → WARP →
  internet, keluar dengan IP Cloudflare).
- **Statistik** pemakaian harian dan bulanan, plus monitor CPU dan
  RAM langsung.
- **Log** inti Xray mentah secara realtime, dengan data sensitif
  disaring otomatis.
- Bahasa Indonesia dan English, pilihan DNS (Google, Cloudflare,
  Control D, AdGuard, atau custom), warna aksen, dan pembaruan
  otomatis yang bisa dimatikan di Pengaturan.

Selama tersambung, Tunny berjalan sebagai foreground service dengan
notifikasi persisten supaya tunnel tidak mati saat membuka aplikasi
lain.

## Privasi

Profil dan kredensial WARP tersimpan lokal di perangkat. Login
Google hanya dipakai untuk menaikkan batas pembuatan akun gratis;
server hanya menyimpan hash identitas akun, bukan nama atau email.
Config akun gratis tidak ditampilkan di aplikasi — yang terlihat
hanya nama, protokol, dan masa aktifnya.

## Kontak

- GitHub: [craxid](https://github.com/craxid)
- Telegram: [@clandare](https://t.me/clandare)
- Web: [hxa.my.id](https://hxa.my.id/)

Kebijakan privasi: https://hxa.my.id/privacy/
