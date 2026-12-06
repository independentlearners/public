# **Fase 13 — Keamanan, Integrasi, dan Deployment**

---

# Audit singkat sebelum materi

Pencocokkan kurikulum Modul 13.1 dengan dokumentasi keamanan Qt 6.12 (*Security in Qt*, *Qt Shared Security Model*, *Handling Untrusted Data*), dokumentasi XHR dan pembuatan objek dinamis, Qt Network, bubblewrap, dan dokumentasi Arch telah selesai dengan hasil:

| # | Temuan | Status | Tindakan |
|---|---|---|---|
| 1 | Urutan Fase 13 (13.1 → 13.4) | Logis. Prasyaratnya ada: 7.4 (XHR dan jaringan), 10.x (C++, `QProcess`, kepemilikan objek), 10.6 (D-Bus), 12.1.7 (port debug), 12.4.6 (review). | Tidak ada perubahan |
| 2 | Contoh `Loader` | Niatnya benar, tetapi punya empat celah. (a) Awalan `qrc:/` terlalu longgar: semua resource lolos. (b) Fungsi penjaga tidak melindungi properti `source` yang tetap publik. (c) Nilai yang ditolak dicatat mentah ke log. (d) Pemeriksaan hanya berupa string. | Diperkuat di 13.1.2 dengan peta kunci → URL tetap, plus tes (Fase 12) |
| 3 | Tabel risiko | Semua baris valid dan sejalan dengan dokumentasi Qt. Belum ada: `QML_XHR_ALLOW_FILE_WRITE`, `QML_XHR_DUMP`, `Qt.openUrlExternally`, teks kaya dan gambar dari luar, *path traversal*, deserialisasi, `ignoreSslErrors`, `qt.conf`. | **TAMBAHAN** |
| 4 | Model tanggung jawab | Dokumentasi Qt menyatakan bahwa Qt Qml mengasumsikan seluruh kode QML dan JavaScript disediakan pengembang aplikasi, sehingga menjalankan QML tak tepercaya tidak didukung. Serangan yang membutuhkan lingkungan proses tak aman, seperti direktori tak tepercaya di `PATH` atau `QT_PLUGIN_PATH`, berada di luar tanggung jawab keamanan Qt. | Dijadikan prinsip dasar (bagian B) |
| 5 | "Injeksi lewat `QML_IMPORT_PATH`, `QT_PLUGIN_PATH`" | Benar, dengan nuansa: ancamannya nyata hanya bila ada **batas hak istimewa** yang dilewati (setuid, polkit, layanan sistem). Ada preseden: pada 2017 peneliti Google Project Zero menunjukkan bahwa `QT_QPA_PLATFORM_PLUGIN_PATH` membuat Qt memuat pustaka dari direktori sembarang pada biner VirtualBox yang setuid root. | Diperjelas di 13.1.3 |
| 6 | 13.1.5 Rahasia | Benar. Detailnya perlu: Qt tidak punya keyring bawaan, jadi dipakai QtKeychain + Secret Service. Rahasia juga bocor lewat log, argumen proses, environment, dan core dump. | **TAMBAHAN** |
| 7 | 13.1.7 Rantai pasok | Perlu SBOM Qt, `arch-audit`, penyematan dependensi, checksum, dan fakta bahwa alat build bukan batas keamanan. | **TAMBAHAN** |
| 8 | Pengerasan biner dan tes keamanan | Tidak ada di kurikulum. | **TAMBAHAN**: sub-bagian 13.1.8 |
| 9 | Latihan *threat model* | Valid, tetapi tanpa metode. | Dilengkapi kerangka OWASP + STRIDE + templat |

---

<details>
  <summary>📃 Daftar Isi</summary>

---

# Modul 13.1 — Keamanan Aplikasi Qt/QML

```
 12 Testing [selesai] ─▶ ► 13.1 Keamanan ◄ ─▶ 13.2 Integrasi Desktop ─▶ 13.3 Packaging ─▶ 13.4 Rekayasa PL
                          (membuat aplikasi AMAN sebelum disebarkan)
```

## Daftar isi modul ini (`[+]` = tambahan di luar kurikulum)

- **A.** Deskripsi dan peran · **B.** Konsep dan filosofi · **C.** Persiapan lab
- **13.1.1** Threat modeling sederhana `[+ kerangka empat pertanyaan OWASP, STRIDE, templat]`
- **13.1.2** Input tak tepercaya dan eksekusi kode `[+ peta kunci→URL, tes keamanan, QProcess, path traversal, teks dan gambar, deserialisasi]`
- **13.1.3** Debug, XHR, dan jalur import `[+ uji nyata XHR, penguncian jalur di main(), qt.conf]`
- **13.1.4** Jaringan dan TLS `[+ HSTS, redirect, dev CA, proxy dan privasi, uji kebocoran]`
- **13.1.5** Rahasia dan penyimpanan `[+ QtKeychain, secret-tool, kebocoran lewat log/env/core dump]`
- **13.1.6** Isolasi dan sandbox `[+ bubblewrap untuk aplikasi Wayland, Landlock, systemd]`
- **13.1.7** Rantai pasok dependensi `[+ SBOM Qt, arch-audit, penyematan, alat build]`
- **13.1.8** Pengerasan biner dan menguji keamanan `[+ TAMBAHAN BARU]`
- **D.** Terminologi · **E.** Hubungan modul · **F.** Referensi · **G.** Tips · **H.** Kesalahan umum · **I.** Latihan dan cek pemahaman

</details>

---

## A. Deskripsi konkret dan peran dalam kurikulum

Modul ini mengajarkan cara berpikir dan teknik untuk membuat aplikasi Qt/QML sulit disalahgunakan. Isinya: memodelkan ancaman, memperlakukan data luar sebagai tak tepercaya, mengunci pintu yang jarang disadari (port debug, XHR file, jalur plugin), mengamankan jaringan dan rahasia, mengisolasi proses, dan menjaga rantai pasok.

Ini fase pertama dari Fase 13 karena keamanan yang ditambahkan di akhir hampir selalu rapuh. Semua yang Anda bangun di 13.2 (integrasi desktop) dan 13.3 (packaging) harus berdiri di atas dasar ini.

## B. Konsep kunci dan filosofi

**1. Keamanan adalah soal prioritas, bukan kesempurnaan.** Kunci pintu yang benar-benar dipakai penyusup. Mulailah dari pertanyaan: apa yang berharga, siapa yang menginginkannya, dan lewat mana mereka bisa masuk?

**2. Tanggung jawab bersama.** Qt menyediakan kerangka yang aman secara bawaan. Aplikasi bertanggung jawab atas cara memakainya dan atas penanganan data. Operator atau perangkat bertanggung jawab atas lingkungan. Dokumentasi Qt menyebut model ini secara eksplisit (*Qt Shared Security Model*).

**3. QML bukan batas keamanan.** Dokumentasi Qt menyatakan QML pada dasarnya bahasa yang aman memori, tetapi tidak mengenal domain privasi terpisah: kode apa pun, dimuat dari jauh atau lokal, dapat mengakses semua data dalam cakupannya. Akibatnya, **keputusan kepercayaan dan rahasia ditaruh di C++**, dan QML hanya menampilkan.

**4. Daftar putih, bukan daftar hitam.** Izinkan yang secara eksplisit dikenal baik. Menolak "yang terlihat berbahaya" selalu ketinggalan satu trik.

**5. Hak minimum dan pertahanan berlapis.** Setiap komponen hanya memegang hak yang ia butuhkan. Jika satu lapis jebol, lapis berikutnya masih menahan.

```
 serangan ─▶ [validasi & daftar putih] ─▶ [hak minimum] ─▶ [isolasi/sandbox] ─▶ [deteksi & log aman]
                 lapis 1                     lapis 2           lapis 3               lapis 4
```

**6. Aman secara bawaan.** Dokumentasi Qt menasihati agar saat mengubah default Qt, Anda tidak mematikan fitur keamanan secara tak sengaja: misalnya jangan mematikan validasi sertifikat TLS tanpa alasan sangat kuat, dan pastikan setiap jalur pencarian yang diubah lewat `qt.conf` tepercaya.

**7. Privasi sebagai bagian keamanan.** Setiap permintaan keluar membocorkan sesuatu (alamat IP, versi, waktu). Kurangi yang tak perlu.

**Untuk pembaca non-IT:** bayangkan rumah. Anda tak perlu menggembok setiap laci. Anda memetakan pintu yang mungkin dipakai pencuri, menguncinya, memasang sekat di dalam (kalau satu ruangan dibobol, ruangan lain aman), dan membuat daftar siapa yang pegang kunci.

## C. Persiapan lab

Kita melanjutkan `test-lab` dari Fase 12. Tiga berkas komponen dan satu tes:

`appkit/Beranda.qml`:

```qml
import QtQuick
Rectangle { color: "#cde8c8" }
```

`appkit/Pengaturan.qml`:

```qml
import QtQuick
Rectangle { color: "#c8d6e8" }
```

`appkit/GerbangMuat.qml` dan `tests/component/tst_gerbangmuat.qml` dibuat di 13.1.2. Alat yang dibutuhkan:

```bash
sudo pacman -S --needed bubblewrap binutils strace arch-audit libsecret qtkeychain-qt6
```

---

## 13.1.1 Threat modeling sederhana

> *Yang tak dipetakan tak bisa dilindungi.*

**Konsep.** Menurut OWASP, *threat model* adalah representasi terstruktur dari semua informasi yang memengaruhi keamanan aplikasi: pandangan terhadap aplikasi dan lingkungannya lewat kacamata keamanan. Isinya biasanya: deskripsi subjek, **asumsi** yang bisa diperiksa dan ditantang, ancaman yang mungkin, tindakan mitigasi tiap ancaman, serta cara memvalidasi model dan keberhasilan tindakan itu.

**Kerangka empat pertanyaan** (OWASP):

```
 1. Apa yang sedang kita bangun?       → cakupan, diagram aliran data
 2. Apa yang bisa salah?               → ancaman (STRIDE, pohon serangan, brainstorm)
 3. Apa yang akan kita lakukan?        → mitigasi / terima / pindahkan / hindari risiko
 4. Apakah kita cukup baik?            → verifikasi: tes, tinjauan, bukti
```

**Diagram aliran data (DFD) dengan batas kepercayaan** untuk aplikasi Qt/QML umumnya:

```
 ┌─────── TIDAK TEPERCAYA ───────┐   ┌──────── SEMI-TEPERCAYA ────────┐
 │ server jauh · konten · berkas │   │ proses lain milik pengguna ·   │
 │ asing · masukan pengguna      │   │ environment · D-Bus            │
 └──────────────┬────────────────┘   └───────────────┬────────────────┘
       TLS ║ masukan                       env/berkas/D-Bus ║
 ══════════╬═══════════ BATAS KEPERCAYAAN 1 ══════════════╬═════════════
           ▼                                               ▼
 ┌───────────────────────── PROSES APLIKASI ──────────────────────────┐
 │  QML  (presentasi; BUKAN batas keamanan)                           │
 │    │ API sempit: properti dan slot yang tervalidasi                │
 │  C++  (validasi, kebijakan, rahasia, QProcess, QFile)              │
 └──────────────┬───────────────────────────────┬─────────────────────┘
 ═══════ BATAS KEPERCAYAAN 2 (sandbox, izin, hak minimum) ═════════════
                ▼                               ▼
        keyring · berkas XDG            jaringan · proses anak · D-Bus
```

**STRIDE** (alat bantu mengingat jenis ancaman):

| Huruf | Ancaman | Contoh di aplikasi Qt/QML | Mitigasi umum |
|---|---|---|---|
| **S**poofing | Menyamar jadi pihak lain | Server palsu atau MITM | TLS dengan verifikasi, sematan sertifikat |
| **T**ampering | Mengubah data atau kode | QML di disk diubah, respons dimodifikasi | QML dalam resource terkompilasi, izin berkas, integritas data |
| **R**epudiation | Menyangkal tindakan | Tak ada jejak audit | Log audit tanpa rahasia |
| **I**nformation disclosure | Kebocoran | Token di log, gambar jauh sebagai pelacak | Keyring, redaksi log, batasi permintaan keluar |
| **D**enial of service | Membuat layanan macet | Gambar raksasa, JSON sangat dalam | Batas ukuran, `sourceSize`, timeout |
| **E**levation of privilege | Naik hak | Injeksi kode, plugin jahat, setuid | Daftar putih, hak minimum, isolasi |

**Templat satu halaman** (`docs/THREAT-MODEL.md`):

```markdown
# Threat Model — <aplikasi>  (versi · tanggal · pemilik)

## 1. Cakupan dan diagram aliran data
## 2. Aset (apa yang berharga?)
## 3. Aktor (siapa yang menginginkannya? kemampuan dan motivasi)
## 4. Batas kepercayaan (di mana data pindah tingkat kepercayaan?)
## 5. Asumsi (yang bisa diperiksa dan ditantang)
## 6. Ancaman (STRIDE): id · deskripsi · dampak · kemungkinan · prioritas
## 7. Mitigasi dan bukti (kode · tes · konfigurasi)
## 8. Risiko sisa (diterima/dipindah/dihindari) · pemilik · tanggal tinjau
## 9. Pemicu pembaruan (fitur baru · insiden · perubahan arsitektur)
```

OWASP menyarankan memperbarui model setelah rilis fitur baru, insiden keamanan, atau perubahan arsitektur dan infrastruktur. Threat model adalah dokumen hidup, bukan formulir sekali isi.

---

## 13.1.2 Input tak tepercaya dan eksekusi kode

> *Data adalah tamu, bukan tuan rumah. Jangan beri ia kunci.*

**Konsep.** Kerentanan paling berbahaya di aplikasi UI adalah **menjalankan data sebagai kode**. Di QML itu mudah terjadi, karena string QML adalah kode JavaScript. Dokumentasi Qt memperingatkan bahwa objek tidak boleh dibuat secara dinamis dari sumber tak tepercaya, dan batasan untuk sumber QML statis berlaku sama untuk pembuatan objek dinamis.

**Serangan nyata (sekadar peragaan, tidak merusak).**

```qml
// RENTAN: judul berasal dari server atau pengguna
function tampilkanJudul(judul) {
    Qt.createQmlObject('import QtQuick; Text { text: "' + judul + '" }', parent, "judul")
}
```

Jika `judul` berisi:

```
x"; Component.onCompleted: console.warn("INJEKSI BERHASIL"); objectName: "y
```

string QML yang dikompilasi menjadi `Text { text: "x"; Component.onCompleted: console.warn("INJEKSI BERHASIL"); objectName: "y" }`. Penyerang memperoleh **eksekusi JavaScript sembarang**. Konteks pembuatannya adalah konteks objek induk yang Anda berikan, sehingga kodenya dapat membaca id dan properti dalam cakupan itu, memanggil objek C++ yang diekspos, mengirim data lewat XHR, atau memanggil `Qt.quit()`. Sebagai pembanding, perintah bernilai tinggi seperti menjalankan program hanya berbahaya bila Anda sendiri mengeksposnya ke QML.

**Perbaikan: data masuk sebagai properti, bukan sebagai kode.** Dokumentasi Qt juga menyarankan menyimpan komponen sebagai berkas terpisah dan menyesuaikannya lewat properti dan metode, ketimbang membuat komponen lewat manipulasi string.

```qml
Component {
    id: judulComp
    Text { property string judul; text: judul; textFormat: Text.PlainText }
}
function tampilkanJudul(judul) {
    judulComp.createObject(parent, { judul: judul })
}
```

**Memperkuat contoh `Loader` kurikulum: `GerbangMuat.qml`.** Prinsipnya: **jangan terima URL sama sekali**. Terima *kunci simbolis*, dan petakan ke URL tetap yang Anda tentukan.

```qml
import QtQuick

Item {
    id: root

    // Daftar putih: kunci simbolis → URL tetap milik aplikasi
    readonly property var halaman: ({
        "beranda":    Qt.resolvedUrl("Beranda.qml"),
        "pengaturan": Qt.resolvedUrl("Pengaturan.qml")
    })

    property string aktif: ""                          // kunci, BUKAN url
    readonly property bool berhasil: loader.status === Loader.Ready
    signal ditolak(string kunci)

    function buka(kunci) {
        if (!Object.prototype.hasOwnProperty.call(halaman, kunci)) {
            ditolak(String(kunci).slice(0, 32))        // jangan menggaungkan masukan mentah
            return false
        }
        aktif = kunci
        return true
    }

    Loader {
        id: loader
        anchors.fill: parent
        source: root.aktif === "" ? "" : root.halaman[root.aktif]
    }
}
```

**Bedah kata per kata:**
- `readonly property var halaman: ({ ... })`: tanda kurung di sekeliling `{...}` memberi tahu JavaScript bahwa itu *objek literal*, bukan blok kode. `readonly` mencegah penimpaan dari luar.
- `Qt.resolvedUrl("Beranda.qml")` menghasilkan URL penuh relatif terhadap berkas ini. Daftar putih ini yang menjadi sumber kebenaran.
- `property string aktif`: yang disimpan hanya **kunci**. Pemanggil tidak pernah menyentuh URL.
- `Object.prototype.hasOwnProperty.call(halaman, kunci)`: hanya kunci yang benar-benar dimiliki objek yang lolos. Pemeriksaan `halaman[kunci]` atau `kunci in halaman` bisa dibobol oleh nama bawaan JavaScript seperti `"constructor"` atau `"toString"`.
- `ditolak(String(kunci).slice(0, 32))`: sinyal untuk UI, dengan **masukan dipotong** supaya log dan UI tidak digema mentah (risiko pemalsuan log seperti di 12.1.7).
- `source: root.aktif === "" ? "" : root.halaman[root.aktif]`: `source` Loader **hanya diturunkan dari daftar putih**, tidak diatur dari luar. `Loader` tak lagi diekspos sebagai bagian API publik `GerbangMuat`.

**Tes keamanan sebagai tes regresi** (Fase 12):

`tests/component/tst_gerbangmuat.qml`:

```qml
import QtQuick
import QtTest
import "../../appkit"

TestCase {
    id: testCase
    name: "GerbangMuat"
    width: 200; height: 100; visible: true
    when: windowShown

    Component { id: gerbangComp; GerbangMuat { width: 100; height: 100 } }
    SignalSpy { id: tolakSpy; signalName: "ditolak" }

    function test_kunci_sah_dibuka() {
        const g = createTemporaryObject(gerbangComp, testCase)
        tolakSpy.target = g
        verify(tolakSpy.valid)
        verify(g.buka("beranda"))
        compare(g.aktif, "beranda")
        tryCompare(g, "berhasil", true)
        compare(tolakSpy.count, 0)
    }

    function test_masukan_berbahaya_ditolak_data() {
        return [
            { tag: "url http",     k: "http://evil.example/x.qml" },
            { tag: "url file",     k: "file:///etc/passwd" },
            { tag: "traversal",    k: "../Rahasia" },
            { tag: "constructor",  k: "constructor" },
            { tag: "__proto__",    k: "__proto__" },
            { tag: "kosong",       k: "" },
            { tag: "bukan string", k: 42 }
        ]
    }
    function test_masukan_berbahaya_ditolak(data) {
        const g = createTemporaryObject(gerbangComp, testCase)
        tolakSpy.target = g
        verify(tolakSpy.valid)
        compare(g.buka(data.k), false)
        compare(g.aktif, "")                  // keadaan tak berubah
        compare(tolakSpy.count, 1)
    }
}
```

Jalankan: `qtt -input tests/component/tst_gerbangmuat.qml` (fungsi `qtt` dari 12.3). Tambahkan tes untuk setiap vektor serangan yang Anda temukan. Itulah **tes regresi keamanan**.

**Pilihan lain untuk membatasi apa yang boleh dimuat:**

| Opsi | Cocok untuk | Catatan |
|---|---|---|
| A. Peta kunci → URL tetap (di atas) | Navigasi halaman dinamis | **Direkomendasikan**, tak menerima URL |
| B. `sourceComponent` dengan `Component` yang sudah dideklarasikan | Daftar pilihan kecil | Tak ada URL sama sekali |
| C. `StackView`/`SwipeView` dengan halaman statis | Aplikasi dengan navigasi tetap | Paling sederhana |
| D. Pencegat URL tingkat engine (`QQmlAbstractUrlInterceptor`) | Lapis pertahanan tambahan | Lihat dokumentasinya untuk perilaku penolakan |

**Vektor lain dan penanganannya:**

| Vektor | Risiko | Penanganan |
|---|---|---|
| `eval()`, `new Function(...)` pada string luar | Eksekusi kode | Jangan. Gunakan `JSON.parse` untuk data |
| Teks luar di `Text` dengan format otomatis atau kaya | UI menipu, tautan berbahaya, kemungkinan pemuatan sumber daya | `textFormat: Text.PlainText` untuk teks asing. Bila perlu format, pilih subset terbatas dan **uji** perilakunya |
| `Image { source: urlDariLuar }` | Permintaan jaringan (bocor IP), dekode berkas berbahaya, memori besar | Dokumentasi Qt menyarankan membersihkan path, jenis, dan ekstensi gambar sebelum memuat, serta memastikan gambar besar atau format tak terduga tidak menjatuhkan aplikasi. Batasi ukuran dengan `sourceSize`, hanya izinkan sumber lokal atau HTTPS yang diizinkan |
| `Qt.openUrlExternally(url)` | Membuka skema atau penangan sembarang | Periksa skema (`https`), jangan buka `file:` atau skema asing dari data luar |
| Perintah dari masukan | Injeksi perintah | Lihat di bawah |
| Path berkas dari masukan | *Path traversal* | Lihat di bawah |
| Deserialisasi (`QDataStream`, format biner) | Dokumentasi Qt menyatakan data deserialisasi dari luar batas kepercayaan harus diperlakukan tak tepercaya, dengan pemeriksaan integritas seperti enkripsi atau hash. | Pakai format teks terstruktur (JSON) dan validasi skema. Batasi ukuran dan kedalaman |
| Validasi masukan UI | Data salah, tapi UI **bukan batas keamanan** | Pakai `validator`/`inputMask` untuk kenyamanan, dan validasi ulang di C++ |

**Eksekusi perintah dengan aman (C++).** Dokumentasi Qt menyarankan memisahkan teks dari kemungkinan perintah, memakai daftar putih perintah dengan verifikasi sisi klien dan server, dan memakai pustaka tepercaya alih-alih menjalankan skrip teks.

```cpp
QProcess p;
p.setProgram(QStringLiteral("/usr/bin/file"));          // path mutlak, bukan hasil pencarian PATH
p.setArguments({ QStringLiteral("--brief"), QStringLiteral("--"), berkas });   // "--" mengakhiri opsi
p.setProcessEnvironment(QProcessEnvironment());          // lingkungan kosong
p.start();
```

**Bedah:**
- `setProgram` dengan **path mutlak** mencegah pembajakan lewat `PATH`.
- `setArguments` dengan **daftar**, bukan string: tak ada shell yang menafsirkan `;`, `|`, atau `$()`. Hindari `QProcess::startCommand()` dan `sh -c` dengan teks pengguna.
- `"--"` mencegah nama berkas yang diawali `-` dibaca sebagai opsi (*argument injection*).
- `QProcessEnvironment()` kosong menghapus `LD_PRELOAD`, `PATH`, dan sejenisnya yang mungkin diwarisi.
- Ekspos ke QML hanya **fungsi sempit** (`jenisBerkas(path)`), bukan "jalankan perintah apa pun".

**Mencegah *path traversal*:**

```cpp
QString amanDiDalam(const QString &basis, const QString &relatif)
{
    const QString kanonBasis = QFileInfo(basis).canonicalFilePath();
    const QString kanon = QFileInfo(QDir(basis).filePath(relatif)).canonicalFilePath();
    if (kanonBasis.isEmpty() || kanon.isEmpty())
        return {};
    if (kanon != kanonBasis && !kanon.startsWith(kanonBasis + QLatin1Char('/')))
        return {};
    return kanon;
}
```

`canonicalFilePath()` menyelesaikan `..` dan *symlink*, hasilnya kosong bila berkas tak ada. Perbandingan awalan memakai `/` agar `/data/app` tidak cocok dengan `/data/app-rahasia`. Untuk keamanan penuh terhadap *race* (TOCTOU) buka berkas lalu periksa deskriptornya, atau gunakan sandbox (13.1.6).

---

## 13.1.3 Debug, XHR, dan jalur import

> *Pintu yang jarang dipakai pun harus terkunci.*

**1. Infrastruktur debug.** Sudah dibahas lengkap di 12.1.7: aktif hanya di build pengembangan, diikat ke `127.0.0.1`, plugin `qmltooling` tidak disebarkan, dan diuji otomatis pada build rilis.

**2. XMLHttpRequest dan berkas lokal.** Secara bawaan XHR tidak dapat membaca berkas dari sistem berkas lokal, dan fitur itu dapat diaktifkan dengan menetapkan variabel lingkungan ke 1. Variabelnya `QML_XHR_ALLOW_FILE_READ` dan `QML_XHR_ALLOW_FILE_WRITE`, dan dokumentasi memperingatkan agar fitur ini hanya dipakai bila Anda yakin aplikasi menjalankan kode QML dan JavaScript yang tepercaya. Perlu diingat pula bahwa XHR di QML tidak menegakkan kebijakan *same-origin*. Jadi kode QML mana pun dapat meminta ke origin mana pun yang bisa dijangkau aplikasi.

Peragaan nyata (`xhr.qml`):

```qml
import QtQuick

Item {
    Component.onCompleted: {
        const x = new XMLHttpRequest()
        x.onreadystatechange = function() {
            if (x.readyState !== XMLHttpRequest.DONE)
                return
            console.log("panjang terbaca =", x.responseText.length)
            Qt.quit()
        }
        x.open("GET", "file:///etc/os-release")
        x.send()
    }
}
```

```bash
QT_QPA_PLATFORM=offscreen qml6 xhr.qml                              # bawaan: tidak terbaca
QT_QPA_PLATFORM=offscreen QML_XHR_ALLOW_FILE_READ=1 qml6 xhr.qml    # diaktifkan: terbaca
```

Bandingkan dua keluarannya (panjang 0 atau galat versus panjang lebih dari 0). Inilah mengapa variabel itu **tidak boleh** diset di lingkungan produksi, dan mengapa aplikasi yang menjalankan data pihak ketiga tak boleh mengaktifkannya.

**3. `QML_XHR_DUMP`.** Variabel `QML_XHR_DUMP=1` mencatat metode, URL, dan isi permintaan serta respons. Itu alat debug yang berguna, tetapi **mencetak rahasia ke log** (token di header atau isi). Jangan pernah aktif di produksi atau saat membagikan log.

**4. Jalur import dan plugin.** Variabel yang memperluas tempat kode dimuat:

| Variabel/berkas | Efek | Risiko |
|---|---|---|
| `QML_IMPORT_PATH`, `QML2_IMPORT_PATH` | Menambah jalur modul QML | Modul QML/plugin palsu dimuat |
| `QT_PLUGIN_PATH` | Menambah jalur plugin Qt | Plugin adalah pustaka bersama yang berjalan di proses aplikasi, jadi dapat mengeksekusi kode sembarang dengan hak aplikasi. |
| `QT_QPA_PLATFORM_PLUGIN_PATH` | Jalur plugin platform | Dipakai pada kasus VirtualBox |
| `qt.conf` | Mengubah jalur pustaka dan plugin | Harus benar dan tak dapat diubah pihak tak tepercaya |
| `QT_QTESTLIB_RUNNING` | Beberapa modul mengabaikan plugin produksi | Jangan diset di produksi |

**Kapan ini benar-benar ancaman?** Hanya bila **ada batas hak istimewa**: proses berjalan dengan hak lebih besar daripada pihak yang mengendalikan environment-nya (setuid, `pkexec`, layanan sistem yang environment-nya dipengaruhi pengguna, peluncur sandbox). Dokumentasi `QCoreApplication::setSetuidAllowed` sendiri menyatakan bahwa Qt bukan solusi yang cocok untuk program setuid karena permukaan serangannya besar. Bila penyerang sudah dapat mengatur environment proses pengguna yang sama, ia sudah punya kendali setara: itu bukan eskalasi.

Panduan keamanan Qt (contoh untuk modul Qt Positioning) menyarankan: pastikan folder instalasi Qt dan aplikasi tak dapat diubah pengguna tak tepercaya, isi `qt.conf` benar dan tak dapat diubah, dan pihak tak tepercaya tak dapat mengendalikan environment proses. Aplikasi juga dapat memanggil `QCoreApplication::setLibraryPaths()` saat start untuk menetapkan jalur secara eksplisit, dan jalur itu tetap harus dilindungi.

**Mengunci jalur di `main()` (hanya build rilis):**

```cpp
#include <QGuiApplication>
#include <QLibraryInfo>
#include <QQmlApplicationEngine>

int main(int argc, char *argv[])
{
#ifdef QT_NO_DEBUG
    qunsetenv("QML_IMPORT_PATH");
    qunsetenv("QML2_IMPORT_PATH");
    qunsetenv("QT_PLUGIN_PATH");
    qunsetenv("QT_QPA_PLATFORM_PLUGIN_PATH");
    QCoreApplication::setLibraryPaths({ QLibraryInfo::path(QLibraryInfo::PluginsPath) });
#endif

    QGuiApplication app(argc, argv);
    QQmlApplicationEngine engine;

#ifdef QT_NO_DEBUG
    const QString qmlImports = QLibraryInfo::path(QLibraryInfo::QmlImportsPath);
    QStringList aman;
    for (const QString &p : engine.importPathList())
        if (p.startsWith(u"qrc:/") || p == qmlImports)
            aman << p;
    engine.setImportPathList(aman);
#endif

    engine.loadFromModule("DebugLab", "Main");
    return app.exec();
}
```

**Bedah:**
- `#ifdef QT_NO_DEBUG` membatasi pengerasan pada build non-debug supaya alur pengembangan (Qt Creator yang mengisi variabel itu) tidak rusak.
- `qunsetenv` menghapus variabel dari proses sebelum Qt membacanya.
- `setLibraryPaths` **sebelum** objek aplikasi dibuat menetapkan jalur plugin resmi saja, lewat `QLibraryInfo` (nilai bawaan terkompilasi, bukan dari environment).
- Daftar import disaring: hanya resource terkompilasi (`qrc:/`) dan jalur modul Qt resmi yang dipertahankan. Jalur lain, termasuk yang masuk dari environment, dibuang.
- Untuk penerapan tetap (mis. paket sistem), Anda bisa menulis jalur mutlak. Untuk Flatpak atau AppImage, jalurnya berbeda, jadi pakai `QLibraryInfo`.

---

## 13.1.4 Jaringan dan TLS

> *Percaya, tetapi verifikasi.*

**Konsep.** TLS memberi tiga hal: kerahasiaan, keutuhan, dan **keaslian** (Anda berbicara dengan server yang benar). Mematikan verifikasi sertifikat menghilangkan yang ketiga dan menjadikan dua lainnya tak bermakna: penyerang di jaringan cukup menyamar jadi server.

**Qt 6 sudah lebih aman secara bawaan.** SSLv2 dan SSLv3 dihapus dari enumerator Qt Network di Qt 6, QNetworkAccessManager menolak dekompresi yang rasionya mencurigakan (perlindungan dari *archive bomb*), dan kebijakan redirect bawaan diubah menjadi `NoLessSafeRedirectPolicy`. Kebijakan itu melarang redirect dari `https` ke `http`. TLS 1.3 didukung lewat backend OpenSSL.

**Jangan pernah memanggil `ignoreSslErrors()` sembarangan.** Dokumentasinya menyatakan bahwa dipanggilnya fungsi itu membuat galat SSL terkait koneksi diabaikan, termasuk galat validasi sertifikat, dan memanggilnya tanpa memeriksa galat sebenarnya kemungkinan besar menimbulkan risiko keamanan. Alat analisis statis komersial bahkan memiliki aturan khusus untuk menandai pemanggilannya. Bila HSTS aktif pada `QNetworkAccessManager`, fungsi itu tidak berefek.

**Fabrik jaringan yang dikeraskan untuk QML.** Seluruh `XMLHttpRequest`, `Image` jarak jauh, dan `Loader` jaringan memakai `QNetworkAccessManager` engine, yang bisa Anda ganti:

```cpp
#include <QQmlNetworkAccessManagerFactory>
#include <QNetworkAccessManager>
#include <QNetworkReply>
#include <QSslError>

class FabrikJaringanAman : public QQmlNetworkAccessManagerFactory
{
public:
    QNetworkAccessManager *create(QObject *parent) override
    {
        auto *nam = new QNetworkAccessManager(parent);
        nam->setStrictTransportSecurityEnabled(true);                      // HSTS
        nam->setRedirectPolicy(QNetworkRequest::NoLessSafeRedirectPolicy); // eksplisit
        QObject::connect(nam, &QNetworkAccessManager::sslErrors, nam,
            [](QNetworkReply *reply, const QList<QSslError> &galat) {
                qWarning() << "TLS gagal untuk" << reply->url().host()
                           << "jumlah galat:" << galat.size();
                // SENGAJA tidak memanggil reply->ignoreSslErrors()
            });
        return nam;
    }
};

// di main(), sebelum memuat QML:
static FabrikJaringanAman fabrik;
engine.setNetworkAccessManagerFactory(&fabrik);
```

**Bedah:**
- `QQmlNetworkAccessManagerFactory::create()` dipanggil engine untuk membuat manajer jaringan. Fabrik harus hidup selama engine hidup (makanya `static`).
- `setStrictTransportSecurityEnabled(true)` mengaktifkan HSTS: situs yang sudah menyatakan "hanya HTTPS" tak akan dihubungi dengan HTTP lagi.
- Penangan `sslErrors` hanya **mencatat** (tanpa mencetak isi sertifikat atau URL berparameter rahasia). Tak memanggil `ignoreSslErrors` berarti balasan akan dibatalkan, yang kita inginkan.
- Pencatatan memakai nama host saja, bukan URL penuh, karena URL bisa memuat token.

**Pengembangan lokal dengan sertifikat sendiri, tanpa mematikan verifikasi.**

| Opsi | Cara | Catatan |
|---|---|---|
| A. CA pengembangan di trust store sistem | `sudo trust anchor --store dev-ca.pem` (hapus: `sudo trust anchor --remove dev-ca.pem`) | Berlaku untuk **seluruh sistem**. Pakai CA khusus dev dan cabut setelah selesai |
| B. CA hanya di build debug | Lihat di bawah | Terbatas pada aplikasi Anda |

```cpp
#ifdef QT_DEBUG
    auto cfg = QSslConfiguration::defaultConfiguration();
    cfg.addCaCertificates(QStringLiteral("dev-ca.pem"));
    QSslConfiguration::setDefaultConfiguration(cfg);
#endif
```

**Sematan sertifikat (*pinning*).** Untuk server yang Anda kendalikan, bandingkan *digest* kunci publik sertifikat pada `QNetworkReply::encrypted` dan batalkan bila tak cocok. Kekuatannya besar (menolak CA yang disusupi), tetapi risiko operasionalnya juga (rotasi sertifikat dapat mengunci pengguna). Sertakan sematan cadangan dan mekanisme pembaruan.

**Privasi dan anonimitas.**
- Setiap permintaan keluar (gambar jauh, ikon, telemetri) membocorkan alamat IP dan waktu. Inventarisasi dan kurangi.
- Untuk lalu lintas via Tor atau proksi SOCKS: `QNetworkProxy::setApplicationProxy(QNetworkProxy(QNetworkProxy::Socks5Proxy, "127.0.0.1", 9050))`. Pastikan resolusi nama ikut lewat proksi, dan **uji kebocoran**:

```bash
strace -f -e trace=connect ./build/hello 2>&1 | grep -v AF_UNIX
```

Baris `connect(...)` yang menuju alamat selain proksi Anda adalah koneksi langsung (kebocoran). `AF_UNIX` (soket lokal) disaring karena itu bukan jaringan.
- Cara lain mengamati: `ss -tnp` (koneksi aktif) atau jalankan dengan `--unshare-net` (13.1.6) untuk memastikan aplikasi tak butuh jaringan.

**Opsi lain untuk menguji TLS:**

| Perintah | Tujuan |
|---|---|
| `QT_LOGGING_RULES='qt.network.ssl.debug=true' ./app` | Log TLS dari Qt (periksa nama kategori di versi Anda) |
| `QML_XHR_DUMP=1` | Mencetak permintaan XHR (**hanya dev, bocorkan rahasia**) |
| `openssl s_client -connect host:443 -servername host` | Memeriksa rantai sertifikat server dari terminal |

---

## 13.1.5 Rahasia dan penyimpanan

> *Rahasia yang ditulis di kertas terbuka bukan rahasia.*

**Konsep.** Rahasia (token API, kata sandi, kunci) harus disimpan di tempat yang **dikendalikan sistem** dengan kontrol akses, bukan di kode, git, `QSettings` (berkas teks biasa), atau argumen perintah.

**Jalur kebocoran umum:**

| Jalur | Mengapa bocor | Pencegahan |
|---|---|---|
| Kode atau git | Riwayat git abadi | Jangan commit. Periksa riwayat sebelum merilis |
| `QSettings`, berkas konfigurasi | Teks biasa di `~/.config` | Simpan di keyring |
| Argumen proses | Terlihat lewat `ps` dan `/proc/<pid>/cmdline` | Jangan pernah teruskan rahasia lewat argumen |
| Variabel lingkungan | Terlihat lewat `/proc/<pid>/environ` oleh proses pengguna yang sama | Hindari. Pakai deskriptor berkas atau kredensial layanan systemd (13.2.5) |
| Log | Dikirim ke journal atau berkas | Redaksi, jangan catat token. Hindari `QML_XHR_DUMP` |
| Core dump | Memori proses tersalin | Matikan core dump untuk proses sensitif |
| Memori QML | String JS tak bisa dihapus dengan aman | Simpan rahasia di C++, QML hanya menerima status |

**Keyring: QtKeychain.** Qt tak punya keyring bawaan. Arch menyediakan `qtkeychain-qt6` di repositori `extra` untuk penyimpanan kredensial yang aman. Di Linux ia membutuhkan backend Secret Service yang berjalan (GNOME Keyring atau KWallet), dan aplikasi yang tak memeriksa ketersediaannya bisa jatuh ke penyimpanan teks biasa. Jadi **jangan memberi cadangan ke teks biasa secara diam-diam**. Gagalkan dengan pesan jelas, atau minta pengguna memilih.

```cpp
#include <qt6keychain/keychain.h>
// CMake: find_package(Qt6Keychain REQUIRED); target_link_libraries(app PRIVATE Qt6Keychain::Qt6Keychain)

bool simpanToken(const QString &token)
{
    QKeychain::WritePasswordJob job(QStringLiteral("hello-qt"));
    job.setAutoDelete(false);
    job.setKey(QStringLiteral("token-api"));
    job.setTextData(token);

    QEventLoop loop;
    QObject::connect(&job, &QKeychain::Job::finished, &loop, &QEventLoop::quit);
    job.start();
    loop.exec();

    if (job.error() != QKeychain::NoError) {
        qWarning() << "keychain gagal:" << job.errorString();   // jangan mencatat tokennya
        return false;
    }
    return true;
}
```

Nama target dan header dapat berbeda antar versi paket. Periksa dengan `pacman -Ql qtkeychain-qt6`. Bungkus ini dalam kelas C++ dengan `QML_ELEMENT` yang mengekspos operasi sempit (`simpan()`, `adaAtauTidak()`), dan jangan mengembalikan token ke QML.

**Alat terminal untuk Secret Service** (`secret-tool` datang dari paket `libsecret`):

```bash
secret-tool store --label='Hello Qt token' service hello-qt user alice   # nilai dibaca dari stdin
secret-tool lookup service hello-qt user alice
secret-tool clear  service hello-qt user alice
```

Penyedia Secret Service yang umum: GNOME Keyring, KWallet, KeePassXC. Pilih yang sesuai model ancaman Anda (mis. KeePassXC bila ingin brankas yang dikendalikan sendiri).

**Matikan core dump untuk proses sensitif (Linux):**

```cpp
#include <sys/prctl.h>
prctl(PR_SET_DUMPABLE, 0);   // tak ada core dump, dan pembatasan pelampiran ptrace oleh proses lain
```

**Pilihan lain:**

| Opsi | Cocok untuk |
|---|---|
| QtKeychain + Secret Service | Aplikasi desktop berinteraksi dengan pengguna |
| `systemd-creds`, `LoadCredential=` | Layanan latar (13.2.5) |
| Enkripsi berkas dengan kunci dari keyring | Data besar. Kuncinya yang disimpan di keyring |
| Meminta kata sandi tiap sesi, tak menyimpan | Model ancaman ketat |

---

## 13.1.6 Isolasi dan sandbox

> *Batasi ledakan sebelum ia terjadi.*

**Konsep.** Sandbox membatasi apa yang dapat dilakukan proses **bahkan bila ia disusupi**. Ini pertahanan lapis terakhir, bukan pengganti validasi.

**Wayland versus X11.** Pada X11, klien dalam satu server dapat memantau input klien lain. Wayland memisahkan klien dengan lebih baik. Perhatikan nuansanya: aplikasi X11 yang berjalan lewat XWayland masih berbagi server X dengan klien X lain. Dan Arch Wiki memperingatkan bahwa meneruskan soket X11 ke dalam sandbox dapat menyebabkan pelarian dari sandbox. Karena itu pilih platform Wayland (`QT_QPA_PLATFORM=wayland`) untuk aplikasi yang disandbox.

**Bubblewrap untuk aplikasi Qt di Wayland** (pola dasar; sesuaikan):

```bash
bwrap \
  --unshare-all --new-session --die-with-parent --clearenv \
  --ro-bind /usr /usr --symlink usr/lib /lib --symlink usr/lib /lib64 --symlink usr/bin /bin \
  --ro-bind /etc/fonts /etc/fonts \
  --proc /proc --dev /dev --tmpfs /tmp \
  --dir "$XDG_RUNTIME_DIR" \
  --ro-bind "$XDG_RUNTIME_DIR/$WAYLAND_DISPLAY" "$XDG_RUNTIME_DIR/$WAYLAND_DISPLAY" \
  --setenv XDG_RUNTIME_DIR "$XDG_RUNTIME_DIR" --setenv WAYLAND_DISPLAY "$WAYLAND_DISPLAY" \
  --setenv QT_QPA_PLATFORM wayland --setenv QT_QUICK_BACKEND software \
  --setenv HOME /tmp --setenv PATH /usr/bin \
  --ro-bind "$PWD/build/hello" /app/hello \
  /app/hello
```

**Bedah kata per kata:**
- `--unshare-all`: membuat namespace baru untuk user, ipc, pid, net, uts, dan cgroup (bila mungkin). Jaringan **terputus**. Tambahkan `--share-net` hanya bila aplikasi butuh jaringan (dan bind `/etc/resolv.conf`, `/etc/ssl`, `/etc/ca-certificates`).
- `--new-session`: membuat sesi terminal baru dan memutus dari terminal pengendali, sehingga misalnya sandbox tak dapat menyuntikkan input ke terminal.
- `--die-with-parent`: sandbox mati bila `bwrap` induknya mati.
- `--clearenv` lalu `--setenv`: lingkungan bersih, hanya yang diteruskan sengaja.
- `--ro-bind /usr /usr`: sistem hanya-baca. Tautan simbolik meniru tata letak Arch. `--ro-bind /etc/fonts` agar teks tampil.
- `--proc`, `--dev`, `--tmpfs /tmp`: sistem pseudo minimal dan `/tmp` sementara.
- `--dir "$XDG_RUNTIME_DIR"` lalu `--ro-bind "$XDG_RUNTIME_DIR/$WAYLAND_DISPLAY" ...`: hanya **soket Wayland** yang diteruskan, bukan seluruh direktori runtime.
- `QT_QUICK_BACKEND=software`: tanpa akses GPU (`/dev/dri` tak di-bind), karena antarmuka GPU memperbesar permukaan serangan. Bila butuh akselerasi, tambahkan `--dev-bind /dev/dri/renderD128 ...` dan `--ro-bind /sys/dev/char ...` seperti pada contoh Arch Wiki, dengan kesadaran akan konsekuensinya.
- `--setenv HOME /tmp`: aplikasi tidak melihat home asli Anda.

**Catatan keamanan:** bubblewrap bukan sandbox lengkap dengan sendirinya. Karena bubblewrap dapat memakai seccomp, filter yang membatasi sebaiknya ditambahkan. Bubblewrap hanyalah mekanisme. Kebijakan (apa yang dibuka) tetap tanggung jawab Anda.

**Pilihan isolasi dan tujuannya:**

| Opsi | Kelebihan | Catatan |
|---|---|---|
| `bubblewrap` | Ringan, tanpa daemon, mudah diskrip | Anda yang menulis kebijakan |
| Flatpak | Kebijakan deklaratif, portal, distribusi | Dibahas di 13.3.5 |
| Landlock (kernel Linux, dipanggil dari aplikasi sendiri) | Aplikasi membatasi aksesnya tanpa alat luar | Perlu kode (syscall) |
| Pengerasan layanan systemd (`ProtectSystem=`, `NoNewPrivileges=`, `PrivateTmp=`, `RestrictAddressFamilies=`) | Untuk layanan latar | `systemd-analyze security` menilai paparan. Hati-hati dengan `MemoryDenyWriteExecute=`: dapat merusak JIT |
| Firejail | Profil siap pakai | Memakai biner setuid root, yang sendirinya menambah permukaan serangan |
| Kontainer rootless (Podman) | Isolasi proses dan berkas | Seperti 12.4.3 |
| Mesin virtual / Qubes | Isolasi terkuat | Lebih berat |

**Izin Qt (`QPermission`, Qt 6.5+).** Qt memiliki API izin lintas platform untuk data pribadi dan perangkat keras (kamera, mikrofon, kalender, kontak). Di desktop Linux penegakan izin sesungguhnya umumnya datang dari **sandbox dan portal**, bukan dari API ini (13.2.4).

---

## 13.1.7 Rantai pasok dependensi

> *Kekuatan rantai ada pada mata rantai terlemahnya.*

**Konsep.** Aplikasi Anda berisi kode yang tidak Anda tulis: Qt, pustaka sistem, modul QML pihak ketiga (yang dapat membawa **plugin C++**), dan alat build. Serangan rantai pasok menyusup lewat salah satunya.

**Qt sendiri.**
- Dapatkan Qt dari sumber tepercaya. Di Arch, paket ditandatangani dan diverifikasi `pacman`. Periksa integritas berkas terpasang dengan `pacman -Qkk qt6-base`.
- Sejak Qt 6.8, sistem build Qt dapat menghasilkan dokumen SBOM dalam format SPDX 2.3, dan sejak Qt 6.11 proses build juga dapat membuat dokumen CycloneDX v1.6. Dokumen ini ditempatkan di folder `sbom` pada instalasi Qt dari installer resmi. Pakai untuk pelacakan kerentanan dan kepatuhan lisensi. Pada paket distro, bergantung pada paketnya.
- Qt mencatat kerentanan terkonfirmasi sebagai CVE dan mengumumkannya ke milis `announce`. Pantau daftar kerentanan Qt resmi dan perbarui Qt.

**Memantau paket di Arch:**

```bash
arch-audit                       # paket terpasang yang terkena kerentanan
arch-audit -u -c                 # hanya yang sudah ada perbaikan, tampilkan nomor CVE
arch-audit --json | jq .         # keluaran mesin
arch-audit --proxy socks5://127.0.0.1:9050   # lewat Tor
```

`arch-audit` memakai data Arch Security Tracker, dapat menampilkan nomor CVE (`-c`), hanya yang sudah diperbaiki (`-u`), keluaran JSON, dan bekerja lewat proksi. Pasang ke rutinitas pembaruan dan ke CI.

**Dependensi proyek:**

| Praktik | Cara |
|---|---|
| Sematkan versi | CMake `FetchContent_Declare(... GIT_TAG <hash-commit>)` atau `URL_HASH SHA256=...`, bukan nama cabang |
| Vendoring | Salin sumber ke repo bila perlu, dengan lisensinya |
| Checksum paket | `PKGBUILD` dengan `sha256sums` nyata, bukan `SKIP` (13.3) |
| Tinjau modul QML pihak ketiga | Ia memuat kode QML dan mungkin plugin C++ yang berjalan dengan hak penuh |
| Minimalkan | Kurangi dependensi. Setiap dependensi adalah kepercayaan baru |
| Lisensi | LGPL/GPL Qt, lisensi dependensi, pemeriksaan otomatis |

**Alat build bukan batas keamanan.** Dokumentasi Qt menyatakan `moc`, `rcc`, dan berbagai generator kode dan aset memperlakukan proyek yang diprosesnya sebagai masukan tepercaya, sehingga membangun proyek yang tak Anda percayai dapat menyebabkan eksekusi kode di mesin build Anda. Karena itu bangun kode asing di sandbox atau kontainer tanpa jaringan dan tanpa rahasia (12.4.3, 13.1.6). Hal yang sama berlaku untuk CMake dan `qmlls` (12.2.4).

---

## 13.1.8 Pengerasan biner dan menguji keamanan `[+ TAMBAHAN]`

> *Percayalah pada pagar yang sudah Anda uji.*

**Konsep.** Mitigasi tingkat kompilator membuat bug memori sulit dieksploitasi, dan pengujian keamanan membuktikan mitigasi itu bekerja.

**Opsi kompilasi dan tautan (build rilis, x86_64):**

```cmake
include(CheckPIESupported)
check_pie_supported()
set_property(TARGET hello PROPERTY POSITION_INDEPENDENT_CODE TRUE)

target_compile_options(hello PRIVATE
    -fstack-protector-strong -fstack-clash-protection -fcf-protection
    $<$<NOT:$<CONFIG:Debug>>:-D_FORTIFY_SOURCE=3>)
target_link_options(hello PRIVATE -Wl,-z,relro -Wl,-z,now)
```

**Bedah:**
- PIE (*position independent executable*) memungkinkan ASLR untuk kode utama.
- `-fstack-protector-strong` menaruh *canary* di tumpukan. `-fstack-clash-protection` melindungi dari *stack clash*. `-fcf-protection` memakai CET/IBT pada CPU yang mendukung.
- `-D_FORTIFY_SOURCE=3` memperkuat fungsi libc tertentu. Hanya berlaku saat optimasi aktif, karena itu dibatasi ke non-Debug.
- `-Wl,-z,relro -Wl,-z,now` membuat tabel relokasi hanya-baca (*full RELRO*).
- Paket Arch yang dibangun lewat `makepkg` mewarisi pengaturan serupa dari `makepkg.conf` (13.3).

**Verifikasi tanpa alat tambahan:**

```bash
readelf -h build/hello | grep 'Type:'                      # DYN = PIE
readelf -lW build/hello | grep -E 'GNU_RELRO|GNU_STACK'    # RELRO ada, tumpukan tak bisa dieksekusi
readelf -dW build/hello | grep -E 'BIND_NOW|FLAGS'         # BIND_NOW = full RELRO
readelf -sW build/hello | grep -c __stack_chk_fail         # lebih dari 0: canary dipakai
```

**Menguji keamanan:**

| Teknik | Tujuan | Rujukan |
|---|---|---|
| Sanitizer (ASan, UBSan, TSan) di tes | Bug memori dan race | 12.1.6 |
| Fuzzing parser (libFuzzer, AFL++) | Masukan tak terduga ke dekoder buatan sendiri | di bawah |
| Analisis statis (`clang-tidy`, clazy, cppcheck) | Pola berbahaya | 12.2.5 |
| Tes regresi keamanan (`tst_gerbangmuat.qml`) | Mengunci serangan yang pernah diketahui | 12.3 |
| `QT_FATAL_WARNINGS=1` | Peringatan jadi kegagalan | 12.1.2 |

Fuzzing sebuah parser (pola):

```cpp
// fuzz_notifikasi.cpp
// bangun: clang++ -g -O1 -fsanitize=fuzzer,address fuzz_notifikasi.cpp notifikasi.cpp $(pkg-config --cflags --libs Qt6Core)
#include <QByteArray>
#include <cstdint>
#include "notifikasi.h"          // parseNotifikasi(const QByteArray &) milik Anda

extern "C" int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)
{
    parseNotifikasi(QByteArray(reinterpret_cast<const char *>(data), int(size)));
    return 0;
}
```

Jalankan di sandbox tanpa jaringan, simpan korpus dan kasus yang menyebabkan crash menjadi tes regresi.

---

## D. Terminologi esensial

| Istilah | Arti dan contoh |
|---|---|
| Threat model | Representasi terstruktur ancaman dan mitigasi sebuah sistem |
| Aset, aktor | Yang berharga, dan pihak yang menginginkannya |
| Trust boundary | Garis tempat data berpindah tingkat kepercayaan |
| STRIDE | Spoofing, Tampering, Repudiation, Information disclosure, DoS, Elevation of privilege |
| Least privilege | Setiap bagian hanya memegang hak yang dibutuhkannya |
| Defense in depth | Banyak lapis pertahanan, bukan satu |
| Daftar putih (allowlist) | Hanya yang diizinkan eksplisit yang lolos |
| Injeksi | Data dieksekusi sebagai kode atau perintah |
| Path traversal | Memakai `..` atau symlink untuk keluar dari folder yang diizinkan |
| Sandbox | Lingkungan terbatas bagi proses |
| Secret Service | API D-Bus standar untuk penyimpanan rahasia (`org.freedesktop.secrets`) |
| HSTS | Server menyatakan "hanya HTTPS" dan klien mematuhinya |
| Certificate pinning | Menyematkan sertifikat atau kunci yang diharapkan |
| SBOM | Daftar komponen perangkat lunak (SPDX, CycloneDX) |
| CVE | Pengenal publik untuk kerentanan |
| Supply chain | Rantai dependensi dan alat yang membentuk produk akhir |
| PIE/RELRO/canary | Mitigasi tingkat biner terhadap eksploitasi memori |
| Fuzzing | Mengirim masukan acak atau bermutasi untuk menemukan crash |

## E. Hubungan dengan modul lain

```
 7.4 Jaringan/XHR ──────┐
 10.x C++ (QProcess,    │
      kepemilikan) ─────┤
 12.1.7 Port debug ─────┼─▶  13.1 Keamanan  ──┬─▶ 13.2 Integrasi: portal, sandbox, layanan systemd, D-Bus aman
 12.3/12.4 Tes, CI ─────┤                     ├─▶ 13.3 Packaging: checksum, flag hardening, dependensi runtime
 12.2 Lint, 12.1 sanitizer┘                    └─▶ 13.4 Rekayasa: kebijakan dependensi, rilis, log aman
```

## F. Sumber referensi

**Keamanan di dokumentasi Qt 6.12**
- Security in Qt: https://doc.qt.io/qt-6/security.html
- Qt Shared Security Model: https://doc.qt.io/qt-6/shared-security-model.html
- Handling Untrusted Data: https://doc.qt.io/qt-6/untrusteddata.html
- Using Qt's Developer Tools Securely: https://doc.qt.io/qt-6/qt-tools-security.html
- Software Bill of Materials: https://doc.qt.io/qt-6/sbom.html
- Application Permissions: https://doc.qt.io/qt-6/permissions.html
- Qt Positioning Security Considerations (pola keamanan plugin): https://doc.qt.io/qt-6/qtpositioning-security.html
- Daftar kerentanan Qt: https://wiki.qt.io/List_of_known_vulnerabilities_in_Qt_products

**QML dan Qt Quick**
- Dynamic QML Object Creation: https://doc.qt.io/qt-6/qtqml-javascript-dynamicobjectcreation.html
- `XMLHttpRequest`: https://doc.qt.io/qt-6/qml-qtqml-xmlhttprequest.html
- Qt Quick Validators: https://doc.qt.io/qt-6/qtquick-modelviewsdata-validators.html
- `Loader`: https://doc.qt.io/qt-6/qml-qtquick-loader.html

**Qt Network dan TLS**
- Changes to Qt Network (Qt 6): https://doc.qt.io/qt-6/network-changes-qt6.html
- `QNetworkReply`: https://doc.qt.io/qt-6/qnetworkreply.html
- `QNetworkAccessManager`: https://doc.qt.io/qt-6/qnetworkaccessmanager.html
- `QQmlNetworkAccessManagerFactory`: https://doc.qt.io/qt-6/qqmlnetworkaccessmanagerfactory.html
- Secure Sockets Layer (SSL) Classes: https://doc.qt.io/qt-6/ssl.html
- `QProcess`: https://doc.qt.io/qt-6/qprocess.html
- `QCoreApplication::setLibraryPaths` / `setSetuidAllowed`: https://doc.qt.io/qt-6/qcoreapplication.html

**Ancaman, praktik, Arch**
- OWASP Threat Modeling: https://owasp.org/www-community/Threat_Modeling
- OWASP Secure Coding Practices: https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/
- Threat Modeling Manifesto: https://www.threatmodelingmanifesto.org/
- Arch Wiki, Security: https://wiki.archlinux.org/title/Security
- Arch Wiki, Bubblewrap: https://wiki.archlinux.org/title/Bubblewrap
- Arch Wiki, Bubblewrap/Examples: https://wiki.archlinux.org/title/Bubblewrap/Examples
- `bwrap(1)`: https://man.archlinux.org/man/bwrap.1
- QtKeychain: https://github.com/frankosterfeld/qtkeychain
- Paket `qtkeychain-qt6` (Arch): https://archlinux.org/packages/extra/x86_64/qtkeychain-qt6/
- `arch-audit(1)`: https://man.archlinux.org/man/arch-audit.1
- Arch Security Tracker: https://security.archlinux.org
- Project Zero, VirtualBox dan `QT_QPA_PLATFORM_PLUGIN_PATH`: https://www.exploit-db.com/exploits/41905
- LibFuzzer: https://llvm.org/docs/LibFuzzer.html
- SPDX: https://spdx.dev/learn/overview/ · CycloneDX: https://cyclonedx.org/specification/overview/

Halaman *Security in Qt*, OWASP Threat Modeling, serta bagian dokumentasi XHR, pembuatan objek dinamis, *Handling Untrusted Data*, Qt Shared Security Model, dan Qt Network yang saya kutip sudah saya buka dan periksa. Halaman Arch Wiki sempat menolak akses otomatis saya, jadi rujukan bubblewrap saya periksa lewat salinan hasil pencarian dan halaman manual. Beri tahu saya bila ada tautan yang tak terbuka.

## G. Tips dan praktik terbaik

1. **Mulai dari threat model satu halaman**, lalu perbarui saat fitur atau arsitektur berubah.
2. **Kunci kepercayaan di C++.** QML menampilkan, C++ memutuskan dan memegang rahasia.
3. **Tak menerima URL dan perintah dari luar.** Terima *kunci* dan petakan ke nilai tetap.
4. **Data sebagai properti, bukan sebagai kode.** Jangan pernah membuat QML dari gabungan string.
5. **TLS selalu menyala.** Tak ada `ignoreSslErrors`, tak ada pengecualian "sementara".
6. **Rahasia di keyring**, tak di git, log, argumen, atau environment.
7. **Setiap vektor serangan yang diketahui menjadi tes regresi.**
8. **Sandbox untuk kode atau data yang tak Anda percayai**, dan untuk build kode asing.
9. **Pantau paket dan Qt**: `arch-audit` rutin, ikuti pengumuman keamanan Qt.
10. **Kurangi permukaan serangan:** dependensi, permintaan jaringan, hak akses, variabel lingkungan yang dihormati.

## H. Potensi kesalahan umum dan solusi

| Kesalahan | Gejala/Risiko | Solusi |
|---|---|---|
| Menganggap aplikasi desktop lokal tak perlu validasi input | Injeksi lewat berkas, URL, atau data server | Semua yang dari luar proses diperlakukan tak tepercaya |
| Membiarkan opsi debug | Port debug atau `QML_XHR_DUMP` aktif di produksi | Pagar kompilasi, uji build rilis (12.1.7), larangan variabel dev |
| Mematikan verifikasi TLS demi kemudahan uji | MITM membaca dan mengubah lalu lintas | CA pengembangan, bukan `ignoreSslErrors` |
| `Qt.createQmlObject` dengan string gabungan | Eksekusi kode sembarang | `createObject` dengan peta properti |
| Mengecek awalan URL (`startsWith`) sebagai pengaman | Bypass lewat variasi (skema, normalisasi) atau akses resource lain | Peta kunci → URL tetap |
| `kunci in objek` atau `objek[kunci]` untuk daftar putih | `"constructor"`, `"toString"` lolos | `Object.prototype.hasOwnProperty.call` atau `Map` |
| Menjalankan perintah dari string shell | Injeksi perintah | `QProcess` dengan daftar argumen, path mutlak, `--` |
| Menyimpan token di `QSettings` atau git | Pencurian dari disk dan riwayat | Keyring, ganti token yang pernah bocor |
| Fallback diam-diam ke teks biasa saat keyring tak ada | Rahasia terbuka tanpa disadari | Gagal dengan jelas |
| Mempercayai environment dalam proses berhak tinggi | Pemuatan kode jahat | Jangan gunakan setuid dengan Qt. Bersihkan environment, jalur eksplisit |
| Menganggap sandbox = aman penuh | Pelarian lewat soket atau perangkat yang dibuka | Buka seminim mungkin, tambahkan seccomp, tak meneruskan soket X11 |
| Tak ada pembaruan Qt | Kerentanan yang sudah diperbaiki masih ada | `arch-audit`, jadwal pembaruan, rencana rilis |

## I. Latihan 15 menit dan cek pemahaman

**Latihan (dari kurikulum): gambar threat model satu halaman untuk proyek latihan Anda: aset, aktor, batas kepercayaan, tiga ancaman teratas, dan mitigasinya.**

1. Salin templat 13.1.1 ke `docs/THREAT-MODEL.md`.
2. Pilih subjek: aplikasi latihan Anda yang punya komponen jaringan atau data luar (mis. "PesanApp": `PesanView` dari 12.4 yang memuat pesan dari server, menampilkan judul, membuka tautan, dan menyimpan token).
3. **Aset:** token API, isi pesan pribadi, integritas UI, privasi (alamat IP, kebiasaan).
4. **Aktor:** penyerang jaringan (MITM), server atau konten berbahaya, proses lain milik pengguna, malware tingkat pengguna, pengguna yang ceroboh.
5. **Diagram aliran data** dan **batas kepercayaan** (gambar ASCII seperti di 13.1.1).
6. Telaah tiap elemen dengan STRIDE. Pilih **tiga ancaman teratas** berdasarkan dampak dan kemungkinan.
7. Contoh jawaban:

   | # | Ancaman | Kategori | Mitigasi | Bukti |
   |---|---|---|---|---|
   | 1 | Konten server berisi markup atau URL yang menipu atau memicu pemuatan | S, I, E | `Text.PlainText`, `GerbangMuat` (peta kunci), `Qt.openUrlExternally` hanya `https` | `tst_gerbangmuat.qml` hijau, tes untuk skema berbahaya |
   | 2 | Token bocor lewat log, `QSettings`, dump XHR, core dump | I | QtKeychain, redaksi log, larangan `QML_XHR_DUMP`, `PR_SET_DUMPABLE=0` | Pemeriksaan `grep` di log uji, uji build rilis |
   | 3 | MITM atau downgrade ke HTTP | S, T, I | TLS dengan verifikasi, HSTS, `NoLessSafeRedirectPolicy`, tanpa `ignoreSslErrors` | Review kode (`grep ignoreSslErrors` kosong), tes dengan server berdsertifikat salah |

8. Catat **asumsi** (mis. "pengguna tak menjalankan aplikasi dengan hak lebih tinggi") dan **pemicu pembaruan**.
9. **Bonus 1:** jalankan `tst_gerbangmuat.qml` dan tambahkan dua vektor baru versi Anda.
10. **Bonus 2:** jalankan peragaan XHR (13.1.3) dengan dan tanpa `QML_XHR_ALLOW_FILE_READ=1`.
11. **Bonus 3:** jalankan salah satu aplikasi lab di dalam `bwrap` tanpa jaringan dan pastikan masih tampil.
12. **Bonus 4:** `arch-audit -u -c` pada sistem Anda dan catat apakah ada paket Qt yang terdampak.

**Cek pemahaman: mengapa `Qt.createQmlObject` dengan string dari pengguna berbahaya?**

Karena string itu **dikompilasi dan dijalankan sebagai kode** (QML dan JavaScript) di dalam konteks objek induk yang Anda berikan. Pengguna atau server yang mengendalikan string dapat keluar dari literal teks (misalnya dengan menyisipkan tanda kutip), menambahkan penangan seperti `Component.onCompleted`, lalu menjalankan JavaScript sembarang dengan akses ke seluruh data dan objek dalam cakupan itu: membaca properti, memanggil C++ yang diekspos, mengirim data lewat XHR, atau menutup aplikasi. Ini sama dengan injeksi SQL atau `eval` pada string luar. Qt sendiri menyatakan objek tak boleh dibuat dari sumber tak tepercaya dan bahwa QML mengasumsikan semua kodenya berasal dari pengembang. Perbaikannya: komponen yang sudah dideklarasikan, dengan data dilewatkan sebagai **properti** (`createObject(parent, { judul: judul })`), sehingga data tidak pernah diperlakukan sebagai kode.

---

Modul 13.1 selesai. Berikutnya **Modul 13.2 — Integrasi Platform Desktop Linux** (direktori XDG dan `QStandardPaths`, berkas `.desktop`, notifikasi dan tray lewat D-Bus, portal, layanan systemd user, perbedaan Wayland dan X11).

> - **[⬆️ Ke Atas](#)**
> - **[➡️ Selanjutnya][selanjutnya]**
> - **[⬅️ Sebelumnya][sebelumnya]**
> - **[📚 Kurikulum][kurikulum]**
> - **[🏠 Home][domain]**

[domain]: ../../../../../../README.md
[kurikulum]: ../qml.md
[sebelumnya]: ../bagian-13/README.md
[selanjutnya]: ../bagian-15/README.md

<!----------------------------------------------------->

[0]: ./README.md
[1]: ./
[2]: ./
[3]: ./
[4]: ./
[5]: ./
[6]: ./
[7]: ./
[8]: ./
[9]: ./
[10]: ./
[11]: ./
[12]: ./
[13]: ./
[14]: ./
[15]: ./
[16]: ./
[17]: ./
[18]: ./

