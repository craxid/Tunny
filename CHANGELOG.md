# Changelog Tunny

Catatan perubahan tiap versi. Saat rilis nanti berkas ini dan
`update.json` tinggal di root repo rilis `craxid/tunny`; kolom
`notes` di `update.json` adalah changelog kumulatif yang sama,
entri terbaru paling atas, format `#<versionCode> Versi <nama>: ...`,
antarentri dipisah baris kosong. Aplikasi menampilkan entri teratas
di dialog pembaruan dan dialog "Baru di Tunny X" sesudah update.

## 1.0.2

- #3 fix update dialog and About version

## 1.0.1

- #2 add UDP Custom mode

## 1.0.0

- #1 initial release


## 0.0.32 (versionCode 39)

- Banner iklan juga tampil di halaman Statistik dan Profil Xray,
  di bawah kartu utama.
- Hapus akun gratis juga menghapus akunnya di server, jadi slot
  akun aktif langsung bebas lagi.
- Sesi Google sesudah hapus data diperbaiki: token segar bisa
  diambil lewat pemilih akun, status tidak lagi turun jadi tamu.

## 0.0.31 (versionCode 38)

- Banner iklan Unity distabilkan: instance baru tiap muat ulang
  dengan jeda bertahap, refresh tidak menghilangkan banner yang
  sudah tampil, dan muat ulang ditunda saat aplikasi di latar
  belakang.

## 0.0.30 (versionCode 37)

- Wildcard host/SNI diperbaiki: wildcard hanya dikembangkan di SNI,
  header Host tetap alamat server supaya routing tidak putus.
- UDP panggilan (mis. video call WhatsApp) diperbaiki dengan mux +
  XUDP untuk VMess/VLESS dan MTU TUN 1280 di semua rute Xray.
- Burger menu dan avatar kanan atas sejajar simetris di header.
- Banner iklan di bawah tombol WARP/Xray dan DNS bawaan
  Google/Cloudflare (Control D tetap ada di Pengaturan).

## 0.0.29 (versionCode 36)

- Update otomatis + changelog siap untuk rilis: cek versi baru,
  dialog pembaruan berisi changelog, sakelar aktif/nonaktif di
  Pengaturan (repo rilis `craxid/tunny` belum dibuat).
- Dialog izin awal gaya klasik, tombol tidak lagi terlalu naik.
- Avatar kanan atas dikecilkan lagi supaya seimbang dengan ping
  dan judul.

## 0.0.28 (versionCode 35)

- Latar gelombang PSP beranimasi di kartu profil Akun.
- Ping titik + teks di samping avatar kanan atas, aktif saat VPN hidup.
- Notifikasi persisten selama tersambung, tombol matikan optimasi
  baterai, dan alur izin saat pertama kali aplikasi dibuka.
- Impor config dari berkas (izin baca penyimpanan).
- Avatar kanan atas lebih kecil, teks status akun gratis dipersingkat.
- Persiapan update otomatis + changelog untuk rilis (repo rilis
  `craxid/tunny` belum dibuat; pengecekan gagal diam-diam sampai
  `update.json` di repo itu terisi url APK rilis).

## 0.0.21 (versionCode 28)

- Slot akun gratis yang kedaluwarsa bebas dipakai membuat akun baru.
- Avatar foto profil Google tampil di kanan atas dan kartu Akun.
- Kartu status akun gratis dan centang biru di halaman Akun.
- Jam kedaluwarsa akun gratis ditampilkan dalam zona waktu perangkat.

## 0.0.19 (versionCode 26)

- Tombol power baru di atas Beranda, beranimasi saat tersambung.
- Login Google asli; batas akun gratis 1 kali/hari tanpa login,
  3 kali/hari dengan login, tambahan lewat 3 iklan (maks 2/hari).
- Masa aktif akun gratis 1 hari.
- RAM dirampingkan (log bawaan warning, WireGuard dimuat malas,
  batas heap inti Go).
- Tombol reset statistik, rombakan Profil Xray dan halaman Tentang.
