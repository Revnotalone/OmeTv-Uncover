# OmeTV Uncover PRO v5.0

Dashboard JavaScript untuk menampilkan informasi jaringan dan perkiraan geolokasi dari alamat IP yang terdeteksi melalui koneksi WebRTC pada halaman yang sedang dibuka.

> **Penting — privasi dan penggunaan yang bertanggung jawab**
>
> Informasi IP dan perkiraan lokasi dapat termasuk data pribadi. Gunakan script ini hanya pada sesi, sistem, dan data yang memang Anda miliki atau telah mendapat izin untuk analisis. Jangan menggunakan hasilnya untuk mengidentifikasi, melacak, mengganggu, atau menyebarkan informasi tentang orang lain tanpa persetujuan mereka. Geolokasi IP bukan alamat rumah dan tidak boleh dianggap sebagai lokasi seseorang secara tepat.

---

## Daftar Isi

- [Gambaran Umum](#gambaran-umum)
- [Fitur](#fitur)
- [Cara Kerja](#cara-kerja)
- [Informasi yang Ditampilkan](#informasi-yang-ditampilkan)
- [Persyaratan](#persyaratan)
- [Konfigurasi API](#konfigurasi-api)
- [Sistem Lisensi](#sistem-lisensi)
- [Penggunaan](#penggunaan)
- [Struktur dan Komponen Kode](#struktur-dan-komponen-kode)
- [Batasan Teknis](#batasan-teknis)
- [Privasi dan Keamanan](#privasi-dan-keamanan)
- [Pemecahan Masalah](#pemecahan-masalah)
- [Catatan Pengembangan](#catatan-pengembangan)
- [Kredit](#kredit)

## Gambaran Umum

**OmeTV Uncover PRO v5.0** adalah script JavaScript sisi browser yang membuat panel dashboard melayang pada halaman web. Script memantau kandidat ICE dari `RTCPeerConnection`, lalu memproses alamat IPv4 yang terdeteksi sebagai kandidat bertipe `srflx`.

Jika lisensi dinyatakan valid, alamat IP tersebut dikirim ke layanan **ipgeolocation.io** untuk memperoleh data IP, jaringan, zona waktu, dan informasi keamanan yang tersedia dari API.

Dashboard memiliki empat tab:

1. **Info** — ringkasan IP dan informasi koneksi.
2. **Geo** — informasi geografis dan tautan peta.
3. **Security** — indikator proxy, VPN, Tor, dan data keamanan lain jika disediakan API.
4. **Network** — informasi ISP, ASN, organisasi, dan jaringan.

Script juga menyediakan panel yang dapat dipindahkan, diperkecil, dan ditutup.

## Fitur

| Fitur | Keterangan |
|---|---|
| Dashboard mengambang | Panel gelap dengan tampilan glassmorphism |
| Sistem lisensi | Memeriksa key melalui daftar lisensi jarak jauh |
| Pemantauan WebRTC | Memeriksa kandidat ICE saat `addIceCandidate()` dipanggil |
| IP lookup | Mengirim IP yang terdeteksi ke ipgeolocation.io |
| Informasi geografis | Negara, wilayah, kota, koordinat, dan zona waktu jika tersedia |
| Informasi jaringan | ISP, organisasi, ASN, route, dan tipe jaringan jika tersedia |
| Indikator keamanan | Status proxy, VPN, Tor, dan risk score jika tersedia |
| Peta | Membuka koordinat pada Google Maps |
| Snapshot video | Mengambil gambar dari elemen video yang ditemukan pada halaman |
| Tab dashboard | Empat bagian informasi yang dapat dipilih |
| Panel interaktif | Dapat digeser, diminimalkan, dan ditutup |
| Objek kontrol global | Mengekspos beberapa fungsi melalui `window.__omeTV` |

Ketersediaan data bergantung pada browser, konfigurasi jaringan, halaman yang digunakan, dan paket/kemampuan API.

## Cara Kerja

Alur utama berdasarkan implementasi kode:

1. Script membuat elemen panel `#omePanel` dan menambahkannya ke `document.body`.
2. Script menambahkan stylesheet untuk animasi, tab, badge, dan tampilan dashboard.
3. `LicenseManager` mengambil daftar lisensi dari URL yang ditentukan pada `LICENSE_URL`.
4. Pengguna memasukkan license key. Fitur pengambilan data hanya dilanjutkan setelah validasi lisensi berhasil.
5. Script membungkus `window.RTCPeerConnection` dan mengganti metode `addIceCandidate()` dengan wrapper.
6. Wrapper memeriksa kandidat ICE yang memiliki nilai `candidate`, membaca alamat dan tipe kandidat, lalu hanya memproses kandidat IPv4 bertipe `srflx`.
7. Jika lisensi aktif, script menyimpan IP sebagai `currentIp` dan memanggil `getLocation(ip)`.
8. `getLocation()` meminta data dari endpoint ipgeolocation.io, lalu mengisi empat tab dashboard.
9. Script mencoba menemukan elemen video pada halaman dan, jika siap, membuat snapshot berbentuk persegi.

**Catatan:** Script tidak membuat koneksi WebRTC sendiri. Ia memantau pemanggilan `addIceCandidate()` pada koneksi yang dibuat oleh halaman. Karena itu, hasil sangat bergantung pada implementasi WebRTC halaman dan browser.

## Informasi yang Ditampilkan

### 1. Tab Info

Kode mencoba menampilkan:

- IP Address
- Country dan country flag
- Region/state
- City
- ISP
- Organization
- Latitude dan longitude
- Timezone
- UTC offset
- Local time
- Languages
- Currency
- Indikator proxy
- ASN
- Waktu pengambilan data
- Tautan Google Maps

### 2. Tab Geo

Kode mencoba menampilkan:

- Continent
- Country
- State/region
- City
- Postal code
- Latitude
- Longitude
- Timezone
- UTC offset
- Local time
- Tautan koordinat ke Google Maps

### 3. Tab Security

Jika field terkait tersedia pada respons API, tab ini menampilkan:

- Status proxy
- Status VPN
- Status Tor
- Risk score
- Indikator akurasi geolokasi
- ASN
- ASN name
- ASN route
- Ringkasan status keamanan

Nilai yang tidak diberikan API akan ditampilkan sebagai `N/A` atau nilai pengganti yang ditentukan kode.

### 4. Tab Network

Kode mencoba menampilkan:

- Network/ASN type
- ASN
- ISP
- Organization
- ASN route
- Status koneksi berdasarkan indikator proxy
- Ringkasan IP, ISP, dan ASN

Label `Encryption: Active` pada antarmuka merupakan teks statis di kode, bukan hasil pemeriksaan enkripsi koneksi secara menyeluruh.

## Persyaratan

Berdasarkan kode yang tersedia:

- Browser modern yang mendukung JavaScript.
- Halaman web dengan `document.body` dan elemen DOM.
- Dukungan `RTCPeerConnection` jika fitur pemantauan WebRTC ingin bekerja.
- Koneksi internet untuk mengakses daftar lisensi dan API geolokasi.
- API key ipgeolocation.io yang valid.
- License key yang tercantum pada sumber lisensi jarak jauh.

Tidak ada proses instalasi paket Node.js atau dependensi npm yang terlihat pada script ini. Script berjalan di lingkungan browser.

## Konfigurasi API

Di bagian awal script terdapat:

```js
let apiKey = "yourapi"; // Insert your ipgeolocation.io API key here
```

Ganti placeholder tersebut dengan API key milik Anda dari ipgeolocation.io sebelum menjalankan script pada lingkungan pengujian yang sah.

Permintaan API dibuat menggunakan pola:

```text
https://api.ipgeolocation.io/ipgeo?apiKey=API_KEY&ip=IP_ADDRESS
```

Parameter yang digunakan:

| Parameter | Fungsi |
|---|---|
| `apiKey` | Kunci akses layanan ipgeolocation.io |
| `ip` | Alamat IP yang ingin dicari informasinya |

Jangan membagikan API key di repositori publik, screenshot, atau file yang dapat diakses orang lain. Karena key berada di JavaScript sisi browser, siapa pun yang dapat membaca script berpotensi melihatnya. Untuk aplikasi produksi, pindahkan permintaan API ke backend dan simpan secret di sisi server.

## Sistem Lisensi

Sistem lisensi diimplementasikan melalui class `LicenseManager`.

URL daftar lisensi ditentukan oleh konstanta:

```js
const LICENSE_URL = "https://gist.githubusercontent.com/SmSystems01/8a4a5b0700713685407b61b75acccf49/raw/fa4077459e8ce43d34ebae10c8aef8b82c825aa2/license.txt";
```

Format baris yang didukung:

```text
LICENSE_KEY:EXPIRY:USERNAME
```

Kode juga menerima baris yang hanya berisi license key. Dalam kasus tersebut, nilai default yang digunakan adalah:

- Expiry: `lifetime`
- User: `Pro User`

Validasi dilakukan dengan mengambil teks dari URL, memisahkan setiap baris, lalu mencocokkan key yang dimasukkan.

### Keterbatasan sistem lisensi

Implementasi ini merupakan pemeriksaan sisi klien, bukan sistem lisensi yang kuat secara keamanan:

- Daftar lisensi dapat dibaca oleh browser.
- Pemeriksaan dilakukan di JavaScript yang dapat diperiksa atau dimodifikasi pengguna.
- Field expiry disimpan sebagai teks dan tidak dibandingkan dengan tanggal saat ini.
- Tidak terlihat mekanisme tanda tangan digital, autentikasi server, atau pengikatan lisensi ke perangkat.
- Jika pengambilan daftar lisensi gagal, validasi mengembalikan `false`.

Jangan mengandalkan mekanisme ini untuk melindungi layanan atau aset bernilai tinggi tanpa validasi server-side.

## Penggunaan

README ini menjelaskan fungsi dan konfigurasi kode, bukan panduan untuk mengambil atau mengidentifikasi data jaringan pengguna lain.

Untuk pengujian yang sah:

1. Siapkan API key ipgeolocation.io milik sendiri.
2. Pastikan penggunaan dilakukan pada halaman dan sesi yang memang Anda berwenang uji.
3. Periksa konfigurasi `apiKey` dan `LICENSE_URL`.
4. Pastikan daftar lisensi dapat diakses dan key pengujian tercantum di sana.
5. Jalankan script hanya di lingkungan pengujian yang telah mendapat izin.
6. Periksa Console browser untuk pesan status atau error.

## Struktur dan Komponen Kode

Script yang diberikan berupa satu file JavaScript. Komponen utamanya:

| Komponen | Tanggung jawab |
|---|---|
| `LicenseManager` | Mengambil dan memvalidasi daftar lisensi |
| `panel` | Membuat elemen dashboard utama |
| `style` | Menambahkan CSS, animasi, dan kelas UI |
| `activateBtn` handler | Memproses aktivasi lisensi |
| Tab handler | Berpindah di antara Info, Geo, Security, dan Network |
| `minBtn` handler | Memperkecil atau mengembalikan panel |
| `closeBtn` handler | Menghapus panel setelah konfirmasi |
| Drag handler | Memungkinkan panel dipindahkan |
| `RTCPeerConnection` wrapper | Memantau kandidat ICE pada `addIceCandidate()` |
| `getLocation(ip)` | Memanggil API geolokasi dan mengisi dashboard |
| `getRemoteVideo()` | Mencari elemen video pada halaman |
| `takeSnapshot()` | Mengambil gambar persegi dari video yang ditemukan |
| `window.__omeTV` | Mengekspos panel, data, status lisensi, dan kontrol tab |

### Objek global `window.__omeTV`

Script mengekspos objek berikut untuk inspeksi dan kontrol pada halaman yang sama:

| Properti | Kegunaan |
|---|---|
| `panel` | Referensi elemen panel |
| `getLocation` | Fungsi pengambilan data IP |
| `takeSnapshot` | Fungsi snapshot video |
| `getRemoteVideo` | Fungsi pencarian elemen video |
| `data()` | Mengembalikan data yang dikumpulkan |
| `geoData()` | Mengembalikan data geolokasi |
| `ip()` | Mengembalikan IP terakhir yang disimpan |
| `license.status()` | Mengembalikan status lisensi |
| `license.isValid()` | Mengembalikan status validasi lisensi |
| `tabs.switch(tab)` | Mengganti tab dashboard |

Objek tersebut hanya tersedia pada halaman dan konteks JavaScript tempat script dijalankan.

## Batasan Teknis

Hal-hal berikut perlu diperhatikan ketika membaca hasil atau mengembangkan script:

1. **WebRTC tidak selalu mengungkap IP publik.** Browser dan konfigurasi jaringan modern dapat menyembunyikan alamat tertentu, menggunakan mDNS, atau hanya memberikan kandidat relay.
2. **Kandidat `srflx` bukan jaminan identitas pengguna.** Kandidat tersebut merupakan informasi konektivitas jaringan dan tidak membuktikan siapa pemilik perangkat atau koneksi.
3. **Geolokasi IP bersifat perkiraan.** Hasil dapat menunjuk lokasi ISP, gateway, pusat jaringan, atau wilayah umum, bukan lokasi fisik seseorang.
4. **Field API dapat kosong.** Respons berbeda berdasarkan IP, database penyedia, dan paket layanan.
5. **Snapshot bukan face detection.** Implementasi hanya memotong bagian tengah video menjadi gambar persegi dan mengubahnya menjadi JPEG.
6. **Pemilihan video bersifat heuristik.** `getRemoteVideo()` mencoba beberapa selector; pada halaman yang memiliki banyak video, elemen yang terpilih belum tentu video yang dimaksud.
7. **Snapshot dapat gagal.** Browser dapat membatasi pengambilan gambar dari video lintas-origin atau video yang belum siap.
8. **Pemeriksaan expiry belum diterapkan.** Walaupun format lisensi memiliki kolom expiry, kode tidak mengevaluasi tanggal kedaluwarsa.
9. **Status jaringan tertentu bersifat sederhana.** Misalnya, ringkasan `Direct`/`Proxy` menggunakan field `security.is_proxy`; itu bukan analisis lengkap seluruh jalur jaringan.
10. **Tidak ada jaminan kompatibilitas universal.** Perubahan browser atau struktur halaman dapat membuat pemantauan WebRTC maupun pencarian elemen video tidak lagi bekerja.

## Privasi dan Keamanan

Script ini berinteraksi dengan beberapa sumber data:

- **Halaman tempat script berjalan:** script membaca kandidat ICE dan mencari elemen video.
- **ipgeolocation.io:** script mengirim API key dan IP yang diproses ke endpoint geolokasi.
- **GitHub Gist:** script mengambil daftar lisensi dari URL `LICENSE_URL`.
- **Google Maps:** tautan peta dapat dibuka oleh pengguna untuk melihat koordinat hasil API.

Pertimbangkan hal berikut:

- Beri tahu pihak terkait dan dapatkan izin sebelum melakukan analisis jaringan.
- Jangan menyimpan atau menyebarkan IP, koordinat, snapshot, atau data lain tanpa dasar yang sah.
- Jangan menganggap data geolokasi sebagai lokasi pasti.
- Lindungi API key dan jangan menaruh key pribadi dalam repositori publik.
- Tinjau sumber script sebelum menjalankannya karena script browser dapat membaca dan mengubah halaman tempat ia dijalankan.
- Periksa kebijakan privasi dan ketentuan layanan penyedia API yang digunakan.

## Pemecahan Masalah

| Gejala | Kemungkinan penyebab |
|---|---|
| Lisensi tidak dapat diaktifkan | Key tidak ada di daftar, URL lisensi tidak dapat diakses, atau koneksi gagal |
| Status tetap `Waiting` | Belum ada kandidat ICE `srflx` IPv4 yang cocok terdeteksi |
| Muncul `License required` | IP terdeteksi ketika lisensi belum aktif |
| Data geolokasi gagal dimuat | API key salah, kuota habis, jaringan bermasalah, atau respons API gagal |
| Banyak field tampil `N/A` | Field tidak tersedia pada respons API |
| Snapshot tidak muncul | Video belum siap, selector tidak menemukan video yang sesuai, atau browser membatasi canvas |
| Data tidak berubah | Tidak ada kandidat baru yang diproses atau halaman tidak menghasilkan pemanggilan yang dipantau |

Untuk diagnosis, periksa pesan error pada Console browser dan respons API. Jangan membagikan API key, license key, IP pribadi, atau data sesi ketika meminta bantuan.

## Catatan Pengembangan

Sebelum digunakan lebih luas, beberapa peningkatan teknis yang disarankan:

- Pindahkan API key ke backend agar tidak terekspos pada browser.
- Terapkan validasi lisensi di server, termasuk pemeriksaan expiry.
- Tambahkan penanganan HTTP status dan validasi bentuk respons API.
- Hindari menyisipkan data API langsung ke `innerHTML`; gunakan `textContent` atau sanitasi yang sesuai untuk mencegah HTML injection.
- Pulihkan `RTCPeerConnection` dengan aman bila script memiliki mekanisme penghentian.
- Tambahkan tombol untuk menghentikan pemantauan dan membersihkan timer/listener.
- Buat pemilihan elemen video lebih eksplisit dan tangani kegagalan snapshot.
- Dokumentasikan field API berdasarkan respons aktual, bukan asumsi ketersediaan semua field.

## Kredit

Informasi kredit yang tercantum di dalam source:

- Developer: `@redXunits`
- Enhancement credit pada UI: `@Anonyme0001s_bot`
- Footer UI: `@redXunits`

Nama dan atribusi di atas disalin dari teks source yang diberikan. Pastikan izin penggunaan, atribusi, dan lisensi distribusi proyek telah dikonfirmasi kepada pemilik yang berhak.

---

**Versi dokumentasi:** 1.0  
**Versi aplikasi yang didokumentasikan:** OmeTV Uncover PRO v5.0  
**Basis dokumentasi:** analisis source JavaScript yang diberikan.
