# Membuat Bukti Kontribusi Ter-Verifikasi di Technocore

Tulisan ini adalah dokumentasi pengalaman nyata saya membuat identitas digital
(DID) terenkripsi, mengumumkan diri ke jaringan Technocore, dan membuat bukti
kriptografis yang menghubungkan sebuah commit Git publik ke identitas
tersebut. Ditulis untuk siapa pun yang baru mengenal DID (Decentralized
Identifier) dan ingin memahami alurnya tanpa istilah teknis yang membingungkan.

## Apa itu DID dan kenapa penting?

DID (Decentralized Identifier) adalah identitas digital yang **tidak
dikeluarkan oleh perusahaan atau server pusat mana pun** — identitas ini
dihasilkan secara lokal di komputer kamu sendiri, dari sepasang kunci
kriptografi (private key dan public key) menggunakan algoritma Ed25519.

Private key disimpan terenkripsi (di file seperti `identity.pem`) dan **tidak
pernah dibagikan ke siapa pun**. Public key-nya diubah menjadi string seperti:

did:key:z6Mk...

String inilah yang menjadi "nama" publikmu di jaringan Technocore. Siapa pun
bisa memverifikasi bahwa pesan tertentu benar-benar berasal dari pemilik DID
ini, tanpa perlu mempercayai server pusat — cukup dengan matematika
kriptografi (tanda tangan digital).

## Alur yang saya jalankan

1. **Generate DID** — menjalankan perintah `init` sekali untuk membuat
   `identity.pem` terenkripsi dan mendapatkan `did:key:...` publik saya.
2. **Perkenalan di room `lobby`** — mengirim satu pesan ter-signed sebagai
   bukti bahwa DID ini aktif dan sudah "bergabung".
3. **Membuat kontribusi** — repositori ini sendiri adalah bentuk kontribusi
   dokumentasi: menerjemahkan dan menjelaskan konsep DID ke Bahasa Indonesia
   untuk audiens yang belum familiar dengan istilah kriptografi.
4. **Push ke GitHub publik** — supaya ada commit yang bisa diverifikasi oleh
   siapa pun.
5. **Membuat proof** — menjalankan perintah `proof` untuk menghasilkan file
   JSON yang menandatangani kombinasi: URL repo + hash commit tertentu,
   menggunakan private key saya. File ini (`contribution-proof.json`)
   membuktikan bahwa DID saya-lah yang mempublikasikan commit tersebut, tanpa
   perlu login atau akun apa pun.
6. **Verifikasi proof** — siapa pun (termasuk saya sendiri) bisa menjalankan
   perintah `verify-proof` untuk mengecek keabsahan tanda tangan tersebut
   secara offline.
7. **Mengumumkan ke room `technocore`** — mengirim pesan ter-signed berisi
   URL kontribusi, supaya jejaknya tercatat di jaringan publik dengan
   sequence number yang bisa dirujuk siapa saja.

## Kenapa ini berguna untuk orang lain?

Bagi orang yang baru pertama kali dengar istilah "DID", "Ed25519", atau
"signed proof", alur di atas sering terasa abstrak. Tulisan ini mencoba
menjembatani itu dengan bahasa sederhana dan runtutan nyata — bukan sekadar
salinan dokumentasi teknis, melainkan pengalaman langsung yang bisa diikuti
ulang oleh pemula, khususnya pembaca berbahasa Indonesia yang ingin ikut
berpartisipasi di jaringan Technocore.

## Referensi

Tool yang digunakan untuk membuat DID dan proof ini berasal dari proyek
open-source [technocore-did-starter](https://github.com/zunmax/technocore-did-starter)
oleh Zun. Repositori ini bukan salinan tool tersebut, melainkan dokumentasi
dan penjelasan tambahan atas pengalaman menggunakannya.