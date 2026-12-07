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

Koreksi untuk Modul 13.1: dua tautan di daftar referensi yang salah sebelumnya.
- Panduan validator Qt Quick yang benar adalah https://doc.qt.io/qt-6/qtquick-input-textinput.html (halaman "Qt Quick Text Input Handling and Validators"). Tautan `qtquick-modelviewsdata-validators.html` yang saya tulis tidak ada.
- Untuk contoh bubblewrap di Arch Wiki, bentuk URL yang saya temukan di hasil pencarian adalah https://wiki.archlinux.org/title/Bubblewrap_examples.

---

# Audit singkat sebelum materi

Pencocokkan teks kurikulum Modul 13.2 dengan Desktop Entry Specification 1.5, XDG Base Directory Specification 0.8, dokumentasi `QStandardPaths`, tray, portal, systemd user, dan catatan Wayland dari Qt dan KDE:

| # | Temuan | Status | Tindakan |
|---|---|---|---|
| 1 | Urutan dan prasyarat | Logis. Prasyaratnya: 10.6 (D-Bus), 12.3 (mode uji `QStandardPaths`), 13.1 (portal, sandbox, rahasia). Modul ini menyiapkan bahan untuk 13.3 (packaging). | Tidak ada perubahan |
| 2 | Tabel "Kebutuhan → Pendekatan" | Semua baris benar. `QStandardPaths` punya `StateLocation` sejak Qt 6.7, dan itu tempat yang tepat untuk riwayat dan keadaan. Setahu saya Qt tak menyertakan parser TOML. | Dilengkapi di 13.2.1 |
| 3 | `hello.desktop` pada contoh | Valid secara spesifikasi. Perbaikannya: nama berformat *reverse-DNS* (`org.example.HelloQt.desktop`), `Exec` yang pasti ditemukan (path absolut), ikon terpasang, `Terminal`, `Keywords`, validasi dengan `desktop-file-validate`, dan `setDesktopFileName` agar cocok di Wayland. | Diperkuat di 13.2.2 |
| 4 | "Ikon tray: StatusNotifierItem lewat D-Bus" | Benar. Dokumentasi Qt menyatakan `QSystemTrayIcon` berfungsi di semua lingkungan desktop Linux yang mengimplementasikan spesifikasi StatusNotifierItem D-Bus, termasuk KDE, GNOME, Xfce, LXQt, dan DDE. Tetapi sejak GNOME Shell 3.26 tidak semua alasan aktivasi didukung tanpa ekstensi shell. Untuk QML ada `Qt.labs.platform.SystemTrayIcon`, yang bersifat eksperimental. | **TAMBAHAN**: jalur QML, perilaku GNOME, degradasi anggun |
| 5 | "Notifikasi: D-Bus (Modul 10.6)" | Benar. Belum ada: tanda tangan `Notify`, semantik `expire_timeout`, `GetCapabilities`, dan risiko markup di isi notifikasi. | **TAMBAHAN** |
| 6 | Portal | Penjelasan ringkas tepat. Belum ada: cara Qt memakai portal (`QT_QPA_PLATFORMTHEME=xdgdesktopportal`), konfigurasi `portals.conf`, dan fakta bahwa sandbox buatan sendiri tidak otomatis menjadi "aplikasi tersandbox" bagi portal. | **TAMBAHAN** |
| 7 | Layanan systemd user | Benar, tetapi kurang: pengimporan environment untuk aplikasi GUI, `graphical-session.target`, XDG autostart, pengerasan, kredensial. | **TAMBAHAN** |
| 8 | Wayland vs X11 | Contoh posisi mutlak benar. Qt sendiri menyatakan bahwa pada XDG Shell pemanggilan untuk mengatur posisi jendela diabaikan. | Diperjelas dengan fakta Qt dan KDE |
| 9 | Hal yang belum terdaftar | Skema URL dan MIME, aktivasi D-Bus, autostart, aplikasi satu instans, identitas aplikasi yang konsisten. | **TAMBAHAN** di 13.2.2, 13.2.3, dan 13.2.5 |

Satu catatan lingkup: "Quickshell" pada baris terakhir tabel kurikulum dibahas di dokumen terpisah, jadi di sini hanya disebut sebagai penunjuk.

---

# Modul 13.2 — Integrasi Platform Desktop Linux

```
 13.1 Keamanan [selesai] ─▶ ► 13.2 Integrasi Desktop ◄ ─▶ 13.3 Packaging ─▶ 13.4 Rekayasa PL
                            (aplikasi menjadi "tetangga yang baik" di desktop)
```

## Daftar isi modul ini (`[+]` = tambahan di luar kurikulum)

- **A.** Deskripsi dan peran · **B.** Konsep dan filosofi · **C.** Persiapan lab
- **13.2.1** Direktori XDG dan `QStandardPaths` `[+ lima ember, QSaveFile, izin 0700, format konfigurasi]`
- **13.2.2** Berkas `.desktop` dan ikon `[+ penamaan reverse-DNS, kode Exec, app_id Wayland, skema URL dan MIME, aksi, autostart, aktivasi D-Bus]`
- **13.2.3** Notifikasi dan tray lewat D-Bus `[+ tanda tangan Notify, busctl, QML SystemTrayIcon, degradasi anggun, aplikasi satu instans]`
- **13.2.4** Portal `[+ platform theme Qt, portals.conf, diagnosis, xdg-dbus-proxy]`
- **13.2.5** Layanan systemd user `[+ environment GUI, graphical-session.target, pengerasan, kredensial, autostart XDG]`
- **13.2.6** Perbedaan Wayland dan X11 untuk aplikasi `[+ tabel dampak, pola posisi jendela, alat diagnosis]`
- **D.** Terminologi · **E.** Hubungan modul · **F.** Referensi · **G.** Tips · **H.** Kesalahan umum · **I.** Latihan dan cek pemahaman

---

## A. Deskripsi konkret dan peran dalam kurikulum

Modul ini mengajarkan cara membuat aplikasi Qt Quick bersikap seperti warga yang baik di desktop Linux:
- **Tahu di mana menaruh berkas** (direktori XDG).
- **Muncul dengan benar** di menu dan dock (berkas `.desktop`, ikon, `app_id`).
- **Berbicara dengan layanan desktop** (notifikasi, tray) lewat D-Bus.
- **Meminta akses lewat portal**, bukan mengambil sendiri.
- **Berjalan di latar** sebagai layanan systemd user.
- **Beradaptasi** dengan Wayland dan X11.

Modul ini jembatan antara 13.1 (aplikasi yang aman) dan 13.3 (paket): paket di 13.3 hanya memasang berkas yang Anda definisikan di sini, ke lokasi yang dibahas di sini.

## B. Konsep kunci dan filosofi

**1. Tetangga yang baik memakai fasilitas bersama.** XDG, D-Bus, dan portal adalah standar bersama. Dengan memakainya, aplikasi menghormati pilihan pengguna (tema, penyedia notifikasi, backend portal, sandbox) dan ikut mendapat perbaikan keamanan lintas-aplikasi.

**2. Satu identitas di semua tempat.** Satu ID berformat *reverse-DNS* menjadi nama berkas `.desktop`, nama ikon, `app_id` Wayland, nama D-Bus, dan nama unit atau ID Flatpak (13.3):

```
                     org.example.HelloQt   ◄── satu identitas
 ┌──────────────┬────────────┬──────────────┬──────────────┬─────────────────┐
 │ berkas       │ ikon tema  │ app_id       │ nama D-Bus   │ unit systemd /  │
 │ .desktop     │ (hicolor)  │ Wayland      │ (satu        │ ID Flatpak      │
 │              │            │              │  instans)    │                 │
 └──────────────┴────────────┴──────────────┴──────────────┴─────────────────┘
```

**3. Lima ember berkas.** Pisahkan menurut sifatnya, supaya pengguna bisa mencadangkan, membersihkan, atau memindahkannya dengan tepat:

```
 $XDG_CONFIG_HOME   ~/.config        pengaturan yang diubah pengguna
 $XDG_DATA_HOME     ~/.local/share   data pengguna yang berharga
 $XDG_STATE_HOME    ~/.local/state   riwayat, tata letak, keadaan yang bisa dipulihkan
 $XDG_CACHE_HOME    ~/.cache         bisa dibuat ulang, boleh dihapus kapan saja
 $XDG_RUNTIME_DIR   /run/user/UID    soket dan kunci, hilang saat logout
```

**4. Degradasi anggun.** Tray tak ada di GNOME polos, server notifikasi bisa tak berjalan, portal bisa tak terpasang, Wayland melarang hal tertentu. Fungsi **esensial** tak boleh bergantung pada integrasi opsional. Deteksi, lalu sediakan jalan lain.

**5. Integrasi adalah permukaan serangan** (kaitan ke 13.1). Argumen `Exec` (`%u`, `%f`), URL dari skema khusus, isi notifikasi, dan hasil portal semua adalah masukan dari pihak lain. Validasi seperti di 13.1.2.

**6. Izin berbasis niat pengguna.** Portal memberi akses karena pengguna **memilih sesuatu** di dialog, bukan karena aplikasi mengaku butuh seluruh `$HOME`.

**Untuk pembaca non-IT:** aplikasi yang baik seperti penyewa yang baik. Ia menaruh barang di rak yang disediakan (XDG), memasang namanya di papan penghuni dengan benar (`.desktop`), menitip pesan lewat resepsionis (D-Bus), meminta kunci kamar lain lewat penjaga (portal), dan tidak memaksa memindahkan perabot gedung (Wayland).

## C. Persiapan lab

Proyek baru `hello-qt` (contoh yang sama akan dipakai 13.3 untuk packaging):

```
hello-qt/
├── CMakeLists.txt
├── main.cpp
├── Main.qml
└── data/
    ├── org.example.HelloQt.desktop.in
    └── org.example.HelloQt.svg
```

`main.cpp`:

```cpp
#include <QGuiApplication>
#include <QQmlApplicationEngine>
#include <QStandardPaths>
#include <QTextStream>

int main(int argc, char *argv[])
{
    QGuiApplication app(argc, argv);
    QGuiApplication::setOrganizationName(QStringLiteral("example"));
    QGuiApplication::setApplicationName(QStringLiteral("hello-qt"));
    QGuiApplication::setDesktopFileName(QStringLiteral("org.example.HelloQt"));

    QTextStream out(stdout);
    const auto cetak = [&out](const char *nama, QStandardPaths::StandardLocation lok) {
        out << nama << QStandardPaths::writableLocation(lok) << '\n';
    };
    cetak("config : ", QStandardPaths::AppConfigLocation);
    cetak("data   : ", QStandardPaths::AppDataLocation);
    cetak("state  : ", QStandardPaths::StateLocation);
    cetak("cache  : ", QStandardPaths::CacheLocation);
    cetak("runtime: ", QStandardPaths::RuntimeLocation);
    out.flush();

    QQmlApplicationEngine engine;
    engine.loadFromModule("HelloQt", "Main");
    return app.exec();
}
```

`Main.qml`:

```qml
import QtQuick

Window {
    width: 420
    height: 200
    visible: true
    title: qsTr("Hello Qt")

    Text {
        anchors.centerIn: parent
        text: "platform: " + Qt.platform.pluginName
    }
}
```

`CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.21)
project(HelloQt VERSION 0.1.0 LANGUAGES CXX)

find_package(Qt6 6.8 REQUIRED COMPONENTS Quick)
qt_standard_project_setup(REQUIRES 6.8)

qt_add_executable(hello main.cpp)
qt_add_qml_module(hello URI HelloQt VERSION 1.0 QML_FILES Main.qml)
target_link_libraries(hello PRIVATE Qt6::Quick)

include(GNUInstallDirs)

configure_file(data/org.example.HelloQt.desktop.in
               ${CMAKE_BINARY_DIR}/org.example.HelloQt.desktop @ONLY)

install(TARGETS hello RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})
install(FILES ${CMAKE_BINARY_DIR}/org.example.HelloQt.desktop
        DESTINATION ${CMAKE_INSTALL_DATADIR}/applications)
install(FILES data/org.example.HelloQt.svg
        DESTINATION ${CMAKE_INSTALL_DATADIR}/icons/hicolor/scalable/apps)
```

`data/org.example.HelloQt.svg`:

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="128" height="128" viewBox="0 0 128 128">
  <rect width="128" height="128" rx="24" fill="#33bb88"/>
  <text x="64" y="86" font-size="72" text-anchor="middle" fill="white" font-family="sans-serif">Q</text>
</svg>
```

Isi `.desktop.in` dibuat di 13.2.2.

**Bedah kata per kata:**
- `setOrganizationName` dan `setApplicationName` memengaruhi lokasi `QStandardPaths` dan `QSettings` (13.2.1). Keduanya wajib diisi sebelum memakai `QSettings` bawaan.
- `setDesktopFileName` (tanpa akhiran `.desktop`) menetapkan identitas aplikasi untuk desktop. Di Wayland ia menjadi `app_id`.
- `include(GNUInstallDirs)` memberi variabel standar seperti `CMAKE_INSTALL_BINDIR` (`bin`), `CMAKE_INSTALL_DATADIR` (`share`).
- `configure_file(... @ONLY)` mengisi `@NAMA@` di berkas `.in` dengan nilai variabel CMake. Di sini untuk menyisipkan path absolut `Exec`.

**Bangun dan pasang ke prefix pengguna (tanpa root):**

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX="$HOME/.local"
cmake --build build
cmake --install build
sudo pacman -S --needed desktop-file-utils      # alat validasi
```

Prefix ditetapkan saat **konfigurasi** supaya `Exec` terisi path yang benar. Perintah terakhir memasang `desktop-file-validate` dan `update-desktop-database`.

---

## 13.2.1 Direktori XDG dan `QStandardPaths`

> *Rak yang tepat membuat rumah tetap rapi.*

**Konsep.** Spesifikasi XDG Base Directory (versi 0.8) menetapkan satu direktori dasar per jenis berkas. Aturan penting dari spesifikasi:

| Variabel | Bawaan bila tak diset | Untuk |
|---|---|---|
| `$XDG_CONFIG_HOME` | `~/.config` | Pengaturan pengguna |
| `$XDG_DATA_HOME` | `~/.local/share` | Data pengguna |
| `$XDG_STATE_HOME` | `~/.local/state` | Keadaan yang bertahan antar restart tapi tak cukup penting untuk disimpan di data (riwayat, tata letak, berkas terbuka, undo) |
| `$XDG_CACHE_HOME` | `~/.cache` | Data non-esensial yang bisa dibuat ulang |
| `$XDG_RUNTIME_DIR` | tak ada bawaan | Soket, pipa; harus milik pengguna, mode `0700`, hilang saat logout, jangan taruh berkas besar |
| `$XDG_DATA_DIRS` | `/usr/local/share:/usr/share` | Jalur pencarian data (setelah `DATA_HOME`) |
| `$XDG_CONFIG_DIRS` | `/etc/xdg` | Jalur pencarian konfigurasi |
| `~/.local/bin` | n/a | Executable pengguna (sebaiknya ada di `PATH`) |

Aturan lain dari spesifikasi:
- Semua path harus **absolut**. Path relatif dianggap tidak sah dan diabaikan.
- Bila direktori tujuan belum ada, buat dengan izin **`0700`**. Bila sudah ada, jangan ubah izinnya.
- Aplikasi harus siap bila berkas tak bisa ditulis atau dibaca, dan boleh menampilkan galat.

**Pemetaan ke `QStandardPaths`.** Nilai berikut untuk organisasi `example` dan aplikasi `hello-qt`; bentuk persisnya bisa Anda lihat dengan menjalankan lab.

| Kebutuhan | `QStandardPaths` | Contoh |
|---|---|---|
| Konfigurasi aplikasi | `AppConfigLocation` | `~/.config/example/hello-qt` |
| Data aplikasi | `AppDataLocation` | `~/.local/share/example/hello-qt` |
| Keadaan aplikasi | `StateLocation` (tersedia sejak Qt 6.7) | `~/.local/state/example/hello-qt` |
| Cache aplikasi | `CacheLocation` | `~/.cache/example/hello-qt` |
| Runtime | `RuntimeLocation` (generik) | `/run/user/1000` |

Jalankan lab:

```bash
./build/hello          # cetakan config/data/state/cache/runtime muncul di terminal
```

Nilai yang dicetak adalah bukti, bukan klaim saya. Bila `organizationName` diisi, Qt menyisipkannya sebagai folder tambahan sebelum nama aplikasi. Konsistenkan nama ini sejak awal, karena mengubahnya nanti memindahkan seluruh lokasi data pengguna.

Untuk membaca berkas bawaan sistem ditambah pengguna, pakai `QStandardPaths::locate()` atau `locateAll()`. `standardLocations()` mengembalikan jalur yang dapat ditulis lebih dulu (bila diketahui), diikuti lokasi tambahan seperti cadangan tingkat pengguna dan sistem. Penulisan selalu ke `writableLocation()`.

**Menyiapkan folder dengan izin aman dan menulis secara atomik:**

```cpp
#include <QDir>
#include <QFile>
#include <QSaveFile>
#include <QStandardPaths>

bool siapkanDir(const QString &jalur)
{
    if (!QDir().mkpath(jalur))
        return false;
    return QFile::setPermissions(jalur, QFile::ReadOwner | QFile::WriteOwner | QFile::ExeOwner);  // 0700
}

bool simpanBerkas(const QString &nama, const QByteArray &isi)
{
    const QString dir = QStandardPaths::writableLocation(QStandardPaths::AppConfigLocation);
    if (!siapkanDir(dir))
        return false;
    QSaveFile f(dir + QLatin1Char('/') + nama);
    if (!f.open(QIODevice::WriteOnly))
        return false;
    f.write(isi);
    return f.commit();           // mengganti berkas lama secara atomik
}
```

**Bedah:**
- `QDir().mkpath()` membuat seluruh rantai folder.
- `setPermissions(... ReadOwner | WriteOwner | ExeOwner)` memberi izin `rwx` hanya untuk pemilik (0700).
- `QSaveFile` menulis ke berkas sementara, lalu `commit()` menggantinya secara atomik. Bila program mati di tengah, berkas lama tetap utuh, jadi tak ada konfigurasi setengah tertulis.

**Format konfigurasi dan tujuannya:**

| Opsi | Cocok untuk | Catatan |
|---|---|---|
| `QSettings` | Preferensi sederhana | Berkas INI di `~/.config/<org>/<app>.conf`. **Jangan** untuk rahasia (13.1.5). |
| QML `Settings` (`import QtCore`, Qt 6.5+) | Pengaturan terikat properti QML | Memakai `QSettings`, jadi perlu nama organisasi dan aplikasi |
| JSON (`QJsonDocument`) | Konfigurasi terstruktur kecil | Tulis dengan `QSaveFile`. Validasi saat membaca |
| TOML | Konfigurasi yang diedit manusia | Pustaka pihak ketiga (Qt tak menyertakan parser) |
| SQLite (`QtSql`) | Data banyak atau berelasi | Taruh di `AppDataLocation`, bukan `/tmp` |

**Keamanan dan keandalan:**
- Jangan menulis ke `/tmp` dengan nama yang bisa ditebak. Pakai `QTemporaryFile` atau `QTemporaryDir` (nama acak, izin ketat).
- Soket dan kunci ke `$XDG_RUNTIME_DIR`, bukan `$HOME`.
- Mode uji: `QStandardPaths::setTestModeEnabled(true)` (Modul 12.3) agar tes tak menyentuh data asli.

**Perintah untuk memeriksa:**

| Perintah | Tujuan |
|---|---|
| `echo "$XDG_CONFIG_HOME"` | Apakah diset (kosong berarti pakai bawaan) |
| `systemd-path user-configuration` | Direktori konfigurasi pengguna menurut systemd (tanpa argumen mencetak semua nama yang tersedia) |
| `xdg-user-dir DOWNLOAD` | Folder pengguna seperti Unduhan (paket `xdg-user-dirs`) |
| `ls -ld "$XDG_RUNTIME_DIR"` | Pastikan mode `drwx------` dan pemilik Anda |

---

## 13.2.2 Berkas `.desktop` dan ikon

> *Nama yang benar di papan penghuni membuat tamu menemukan Anda.*

**Konsep.** Berkas `.desktop` (Desktop Entry Specification 1.5) memberi tahu menu, dock, dan peluncur: nama, ikon, cara menjalankan, kategori, dan tipe berkas yang dibuka.

**Contoh kurikulum** (`hello.desktop`) valid:

```
[Desktop Entry]
Type=Application
Name=Hello Qt
Exec=hello
Icon=hello
Categories=Utility;
```

Hanya `Type` dan `Name` yang wajib (selain `Exec`, kecuali `DBusActivatable`). Kelemahannya: `Exec=hello` mengandalkan `PATH` milik peluncur, `Icon=hello` mengandalkan ikon yang belum tentu terpasang, dan namanya tidak berformat *reverse-DNS*.

**Penamaan.** Spesifikasi menyatakan bagian nama berkas sebelum `.desktop` sebaiknya merupakan nama *well-known* D-Bus yang sah, dengan konvensi *reverse DNS*: domain terbalik dalam huruf kecil, diikuti nama aplikasi bergaya CamelCase. Contoh: `org.example.FooViewer`. Tanda hubung dalam nama diperbolehkan tetapi tidak dianjurkan (tak diizinkan dalam sebagian penggunaan terkait seperti ID Flatpak). Bila domain mengandung tanda hubung, ganti dengan garis bawah.

**ID berkas desktop.** ID dihitung dari path relatif terhadap `$XDG_DATA_DIRS`, tanpa awalan `applications/`, dan `/` menjadi `-`. Bila ada beberapa berkas ber-ID sama, yang pertama dalam urutan prioritas menang. `~/.local/share/applications/` mengalahkan `/usr/share/applications/`, yang memungkinkan penimpaan per pengguna.

**Versi yang diperbaiki** (`data/org.example.HelloQt.desktop.in`; `@CMAKE_INSTALL_FULL_BINDIR@` diisi CMake):

```
[Desktop Entry]
Type=Application
Version=1.5
Name=Hello Qt
GenericName=Aplikasi contoh
Comment=Contoh integrasi desktop dengan Qt Quick
Exec=@CMAKE_INSTALL_FULL_BINDIR@/hello
Icon=org.example.HelloQt
Terminal=false
Categories=Utility;
Keywords=qt;qml;contoh;
StartupNotify=true
```

**Kunci penting** (dari spesifikasi):

| Kunci | Fungsi |
|---|---|
| `Type` (wajib) | `Application`, `Link`, atau `Directory` |
| `Name` (wajib) | Nama yang tampil. Bisa dilokalkan, mis. `Name[id]=...` |
| `Exec` | Perintah. Wajib kecuali `DBusActivatable=true` |
| `Icon` | Nama ikon tema (tanpa ekstensi) atau path absolut |
| `Terminal` | Menjalankan di jendela terminal |
| `Categories` | Kategori menu (Desktop Menu Specification) |
| `Keywords` | Kata kunci pencarian (tidak ditampilkan) |
| `MimeType` | Tipe MIME yang bisa dibuka aplikasi |
| `Actions` | Aksi tambahan (menu klik kanan) |
| `StartupNotify`, `StartupWMClass` | Umpan balik peluncuran, pencocokan jendela di X11 |
| `DBusActivatable` | Peluncuran lewat D-Bus (butuh nama D-Bus yang cocok) |
| `NoDisplay` | Ada tetapi tidak muncul di menu |
| `Hidden` | Setara berkas tidak ada |
| `OnlyShowIn`, `NotShowIn` | Tampil hanya di (atau tidak di) desktop tertentu menurut `$XDG_CURRENT_DESKTOP` |
| `TryExec` | Sembunyikan entri bila programnya tak terpasang |
| `SingleMainWindow` | Petunjuk: aplikasi satu jendela utama |
| `PrefersNonDefaultGPU` | Petunjuk: lebih suka GPU diskret |

**Kode `Exec`.** Kode medan diperluas oleh peluncur:

| Kode | Arti |
|---|---|
| `%f` / `%F` | Satu berkas / daftar berkas |
| `%u` / `%U` | Satu URL / daftar URL |
| `%i` | Menjadi dua argumen: `--icon` lalu nilai `Icon` |
| `%c` | Nama aplikasi yang diterjemahkan |
| `%k` | Lokasi berkas desktop |
| `%%` | Tanda persen literal |

Aturan: paling banyak satu dari `%f %F %u %U`, kode tak boleh dipakai di dalam argumen bertanda kutip, dan `%F`, `%U`, `%i` harus berdiri sendiri sebagai argumen.

**Dua jebakan nyata:**
1. **`%i` untuk aplikasi Qt.** Catatan porting KDE: pada Wayland argumen `--icon` hanya diterima `QGuiApplication` di platform XCB, sehingga `Exec=someapp %i %U` membuat aplikasi tak mau mulai di Wayland. Hindari `%i`, atau pakai `-qwindowicon`.
2. **`%u`, `%U`, `%f`, `%F` membawa masukan dari pihak lain** (peramban, pengelola berkas). Perlakukan sebagai tak tepercaya (13.1.2): periksa skema dan path.

**Identitas di Wayland dan X11.** Qt menetapkan `app_id` Wayland dari `QGuiApplication::desktopFileName()`, yang mengikuti konvensi reverse DNS, dan menurut xdg-shell `app_id` hanyalah nama tanpa akhiran `.desktop`. Catatan KDE menyatakan `setWindowIcon()` tidak lagi bekerja di Wayland (xdg-shell tak mengizinkan ikon per-jendela), sedangkan ikon aplikasi diambil dari berkas `.desktop` yang namanya harus berformat reverse domain. Karena itu `setDesktopFileName("org.example.HelloQt")` di lab wajib dan harus **persis sama** dengan nama berkas tanpa `.desktop`. Di X11, `StartupWMClass` mengaitkan jendela dengan entri.

**Ikon.** Spesifikasi tema ikon: nama tanpa ekstensi, dicari di `hicolor` dan tema aktif. Taruh SVG di `share/icons/hicolor/scalable/apps/<nama>.svg` (atau PNG per ukuran di `share/icons/hicolor/<N>x<N>/apps/`). Dari QML, `icon.name: "document-open"` memakai ikon tema, dan `icon.source` untuk ikon yang ikut dalam resource.

**Memasang dan memvalidasi (setelah `cmake --install` di C):**

```bash
desktop-file-validate ~/.local/share/applications/org.example.HelloQt.desktop
update-desktop-database ~/.local/share/applications
gio launch ~/.local/share/applications/org.example.HelloQt.desktop
```

**Bedah:**
- `desktop-file-validate` memeriksa kepatuhan terhadap spesifikasi (galat dan peringatan). **Selalu** jalankan.
- `update-desktop-database` memperbarui cache MIME (diperlukan bila ada `MimeType`).
- `gio launch` menjalankan entri seperti peluncur, sehingga menguji `Exec` dan ikon dari konteks desktop.

**Skema URL dan MIME [+ TAMBAHAN].** Untuk membuka tautan `hello://...`:

```
MimeType=x-scheme-handler/hello;
Exec=@CMAKE_INSTALL_FULL_BINDIR@/hello %u
```

```bash
xdg-mime default org.example.HelloQt.desktop x-scheme-handler/hello
update-desktop-database ~/.local/share/applications
xdg-open 'hello://halaman/beranda'
```

Aplikasi menerima URL itu sebagai argumen. Ingat 13.1.2: URL ini boleh dikirim siapa saja (halaman web mana pun), jadi gunakan **daftar putih kunci** dan jangan percaya isinya.

**Aksi, autostart, dan aktivasi D-Bus [+ TAMBAHAN]:**
- **Aksi** (`Actions=BukaBaru;` + grup `[Desktop Action BukaBaru]`): item tambahan di menu klik kanan.
- **Autostart:** salin entri ke `~/.config/autostart/` (Autostart Specification). `Hidden=true` menonaktifkan. Lihat 13.2.5 untuk integrasi dengan systemd.
- **Aktivasi D-Bus** (`DBusActivatable=true`): peluncur mengirim pesan D-Bus alih-alih menjalankan `Exec`, sehingga instans yang sudah berjalan dapat diaktifkan. Spesifikasi mengharuskan tetap menyertakan `Exec` demi kompatibilitas. Nama D-Bus aplikasi harus cocok dengan ID berkas desktop.

**Pilihan lain:**

| Opsi | Tujuan |
|---|---|
| `install(FILES ...)` di CMake (di atas) | Pemasangan yang direproduksi, untuk paket |
| `xdg-desktop-menu install --novendor berkas.desktop` | Memasang entri dari skrip |
| `xdg-icon-resource install --novendor --size 128 ikon.png org.example.HelloQt` | Memasang ikon dari skrip |
| Penulisan manual ke `~/.local/share/applications` | Uji cepat saja |

---

## 13.2.3 Notifikasi dan tray lewat D-Bus

> *Kabar yang baik datang lewat saluran yang tepat.*

**Notifikasi.** Spesifikasi menetapkan bahwa server notifikasi mengambil layanan `org.freedesktop.Notifications` di bus sesi, dan mengimplementasikan antarmuka dengan nama yang sama pada objek `/org/freedesktop/Notifications`.

Metode utama `Notify` bertanda tangan **`susssasa{sv}i`** (kembalian `u`, ID notifikasi):

| Argumen | Tipe | Arti |
|---|---|---|
| `app_name` | `s` | Nama aplikasi |
| `replaces_id` | `u` | ID notifikasi yang diganti (`0` = baru) |
| `app_icon` | `s` | Nama ikon tema atau path |
| `summary` | `s` | Judul satu baris |
| `body` | `s` | Isi |
| `actions` | `as` | Pasangan (kunci, label) tombol aksi |
| `hints` | `a{sv}` | Petunjuk: `urgency` (byte 0 rendah, 1 normal, 2 kritis), `desktop-entry`, `category`, `transient`, dan lain-lain |
| `expire_timeout` | `i` | ms. `0` = tak kedaluwarsa, bilangan negatif = bawaan server |

Metode lain: `GetCapabilities` (kemampuan server: `actions`, `body`, `body-markup`, `persistence`, dan lain-lain), `GetServerInformation`, `CloseNotification`. Sinyal: `ActionInvoked`, `NotificationClosed`.

**Dari terminal** (cara cepat menguji dan belajar):

```bash
notify-send -a hello-qt -i dialog-information -u normal -t 5000 "Halo" "Dikirim lewat notify-send"

busctl --user call org.freedesktop.Notifications /org/freedesktop/Notifications \
       org.freedesktop.Notifications GetServerInformation
busctl --user call org.freedesktop.Notifications /org/freedesktop/Notifications \
       org.freedesktop.Notifications Notify 'susssasa{sv}i' \
       "hello-qt" 0 "dialog-information" "Halo" "Dikirim lewat busctl" 0 0 5000
busctl --user monitor org.freedesktop.Notifications
```

**Bedah `busctl ... Notify`:**
- `call SERVICE OBJEK ANTARMUKA METODE TANDATANGAN ARGUMEN...` memanggil metode D-Bus.
- Argumen mengikuti tanda tangan satu per satu: `"hello-qt"` (s), `0` (u), `"dialog-information"` (s), judul (s), isi (s).
- Untuk larik, tulis **jumlah elemen** lalu elemennya. Karena `actions` (as) dan `hints` (a{sv}) kosong, keduanya ditulis `0`. Terakhir `5000` (i).
- Tanda tangan diberi tanda kutip tunggal agar kurung kurawalnya tak ditafsirkan shell.

**Dari Qt (C++, modul `Qt6::DBus`):**

```cpp
#include <QDBusConnection>
#include <QDBusMessage>
#include <QDBusReply>
#include <QVariantMap>

uint kirimNotifikasi(const QString &judul, const QString &isi)
{
    QDBusMessage pesan = QDBusMessage::createMethodCall(
        QStringLiteral("org.freedesktop.Notifications"),
        QStringLiteral("/org/freedesktop/Notifications"),
        QStringLiteral("org.freedesktop.Notifications"),
        QStringLiteral("Notify"));

    pesan << QStringLiteral("hello-qt")                  // app_name
          << uint(0)                                     // replaces_id
          << QStringLiteral("org.example.HelloQt")       // app_icon
          << judul.left(80)                              // summary
          << isi.left(400).toHtmlEscaped()               // body: lolos dari markup
          << QStringList()                               // actions
          << QVariantMap{ { QStringLiteral("desktop-entry"),
                            QStringLiteral("org.example.HelloQt") } }   // hints
          << int(5000);                                  // expire_timeout (ms)

    const QDBusReply<uint> jawab = QDBusConnection::sessionBus().call(pesan);
    return jawab.isValid() ? jawab.value() : 0;
}
```

**Bedah:**
- `createMethodCall(layanan, objek, antarmuka, metode)` membuat pesan pemanggilan.
- `operator<<` menambah argumen secara berurutan. QtDBus memetakan `QString→s`, `uint→u`, `QStringList→as`, `QVariantMap→a{sv}`, `int→i`.
- `.left(80)` dan `.left(400)` membatasi panjang. `toHtmlEscaped()` melarikan `<`, `>`, `&` karena sebagian server merender markup terbatas di `body`. Isi dari sumber luar bisa dipakai menipu (13.1.2).
- Hint `desktop-entry` mengaitkan notifikasi dengan entri desktop Anda (ikon dan pengaturan per aplikasi).
- `sessionBus().call(pesan)` **memblokir** hingga ada jawaban (atau waktu habis). Untuk UI, pakai `asyncCall` dengan `QDBusPendingCallWatcher`.

Bungkus fungsi ini dalam kelas C++ dengan `QML_ELEMENT` dan satu metode `Q_INVOKABLE kirim(judul, isi)` (Fase 10). Jangan mengekspos D-Bus mentah ke QML.

**Tray: bagaimana cara kerjanya.** Tray modern di Linux memakai **StatusNotifierItem** (SNI): aplikasi mendaftarkan ikonnya ke layanan *watcher*, dan panel menggambarnya. Qt menanganinya untuk Anda. `QSystemTrayIcon` didukung di semua lingkungan desktop Linux yang mengimplementasikan SNI via D-Bus, termasuk KDE, GNOME, Xfce, LXQt, dan DDE. Namun sejak GNOME Shell 3.26, tidak semua alasan aktivasi didukung tanpa ekstensi shell yang terpasang. Jadi **jangan menjadikan tray satu-satunya jalan** untuk memunculkan jendela.

**Tray dari QML** (`Qt.labs.platform`):

```qml
import QtQuick
import Qt.labs.platform as Platform

Window {
    id: jendela
    width: 420
    height: 200
    visible: true

    function tampilkan() {
        jendela.show()
        jendela.raise()
        jendela.requestActivate()
    }

    Platform.SystemTrayIcon {
        id: tray
        visible: true
        icon.name: "org.example.HelloQt"
        tooltip: "Hello Qt"
        menu: Platform.Menu {
            Platform.MenuItem { text: qsTr("Tampilkan"); onTriggered: jendela.tampilkan() }
            Platform.MenuItem { text: qsTr("Keluar");    onTriggered: Qt.quit() }
        }
        onActivated: (reason) => {
            if (reason === Platform.SystemTrayIcon.Trigger)
                jendela.tampilkan()
        }
    }

    onClosing: (close) => {
        if (tray.available) {        // sembunyi ke tray HANYA bila tray ada
            close.accepted = false
            jendela.hide()
        }
    }
}
```

**Catatan wajib dari dokumentasi:** Modul Qt Labs Platform memakai Qt Widgets sebagai cadangan pada platform tanpa implementasi native, sehingga aplikasi yang memakainya harus menautkan QtWidgets dan memakai `QApplication`, bukan `QGuiApplication`. Modul ini juga bersifat eksperimental, dan tipe di modul Qt.labs tidak dijamin kompatibel di versi mendatang. Perubahan pada `main.cpp` dan CMake:

```cpp
#include <QApplication>
// ...
QApplication app(argc, argv);                    // ganti QGuiApplication
QApplication::setQuitOnLastWindowClosed(false);  // tutup jendela ≠ keluar (bila tray ada)
```

```cmake
find_package(Qt6 6.8 REQUIRED COMPONENTS Quick Widgets DBus)
target_link_libraries(hello PRIVATE Qt6::Quick Qt6::Widgets Qt6::DBus)
```

Cek ketersediaan modul di sistem Anda: `pacman -Ql qt6-declarative | grep labs/platform | head`.

**Pilihan lain untuk tray:**

| Opsi | Cocok untuk | Catatan |
|---|---|---|
| `Qt.labs.platform.SystemTrayIcon` (QML) | Aplikasi QML | Eksperimental, butuh `QApplication` |
| `QSystemTrayIcon` (C++ Widgets) | Aplikasi dengan Widgets | Stabil, API lengkap |
| Implementasi SNI sendiri lewat QtDBus | Kontrol penuh | Banyak pekerjaan |
| KStatusNotifierItem (KF6), libayatana-appindicator | Integrasi lebih dalam (terutama KDE atau GNOME) | Dependensi tambahan |

**Aplikasi satu instans [+ TAMBAHAN].** Pola umum: aplikasi meminta nama D-Bus yang sama dengan ID-nya (`org.example.HelloQt`). Bila `registerService()` gagal karena sudah ada pemilik, instans kedua meminta yang pertama menampilkan jendela (`org.freedesktop.Application.Activate`), lalu keluar. Pola ini cocok dengan `DBusActivatable=true` (13.2.2). Di ekosistem KDE ada `KDBusService` yang mengimplementasikannya. Untuk kasus sederhana tanpa D-Bus, `QLockFile` (berkas kunci di `RuntimeLocation`) juga cukup.

---

## 13.2.4 Portal

> *Minta izin pada penjaga, jangan ambil kunci sendiri.*

**Konsep.** Portal adalah antarmuka D-Bus yang dirancang untuk aplikasi tersandbox, menyediakan fasilitas seperti dialog buka berkas dan pengaturan desktop umum. Aplikasi tak mengakses sumber daya itu sendiri. Ia **meminta**, dan proses di luar sandbox (dengan persetujuan pengguna) yang melakukannya, lalu hanya menyerahkan hasil yang dipilih.

```
 aplikasi (di sandbox)                          di luar sandbox
 ┌──────────────┐  D-Bus   ┌────────────────────────┐  dialog  ┌──────────┐
 │ FileDialog   │ ───────▶ │ xdg-desktop-portal     │ ───────▶ │ pengguna │
 │ (QML/Qt)     │          │  + backend (gtk/kde/..)│ ◀─────── │ memilih  │
 │              │ ◀─────── │ hanya berkas terpilih  │          └──────────┘
 └──────────────┘  hasil   └────────────────────────┘
```

**Portal yang umum:** pemilih berkas (`FileChooser`), membuka URL (`OpenURI`), `Notification`, `Settings` (mis. skema warna), `Screenshot` dan `ScreenCast`, `Inhibit`, `Secret`, `GlobalShortcuts`, kamera, dan lokasi. Layanannya `org.freedesktop.portal.Desktop` di objek `/org/freedesktop/portal/desktop`.

**Qt dan portal.** Qt memakai portal lewat *platform theme* `xdgdesktopportal`. Tahu bahwa menetapkan `QT_QPA_PLATFORMTHEME=xdgdesktopportal` membuat dialog berkas aplikasi GUI memakai portal. Paket platform theme itu membuat Qt memakai dialog berkas native pada lingkungan Flatpak atau Snap. Periksa apakah pluginnya ada di sistem Anda: `pacman -Ql qt6-base | grep -i portal`.

Dari QML, `FileDialog` dari `QtQuick.Dialogs` otomatis memakai dialog native bila tersedia:

```qml
import QtQuick
import QtQuick.Dialogs

FileDialog {
    id: dialogBuka
    title: qsTr("Pilih berkas teks")
    fileMode: FileDialog.OpenFile
    nameFilters: [qsTr("Teks (*.txt *.md)")]
    onAccepted: console.log("dipilih:", selectedFile)
}
// pemanggilan: dialogBuka.open()
```

`selectedFile` adalah masukan: validasi seperti 13.1.2. Dalam Flatpak, jalurnya bisa berupa jalur dokumen virtual di bawah `/run/user/<uid>/doc/`.

**Memilih backend: `portals.conf`.** Sejak xdg-desktop-portal 1.18.0, konfigurasi langsung sistem portal dianjurkan, misalnya `~/.config/xdg-desktop-portal/portals.conf` dengan bagian `[preferred]`, `default=kde`, dan `org.freedesktop.impl.portal.FileChooser=kde`. Rujukan lengkap: `man portals.conf`.

**Diagnosis dan eksplorasi dari terminal:**

```bash
busctl --user introspect org.freedesktop.portal.Desktop /org/freedesktop/portal/desktop \
    | grep -E 'portal\.(FileChooser|OpenURI|Notification|Settings)'

busctl --user call org.freedesktop.portal.Desktop /org/freedesktop/portal/desktop \
       org.freedesktop.portal.Settings Read ss org.freedesktop.appearance color-scheme

/usr/lib/xdg-desktop-portal --replace --verbose
```

**Bedah:**
- Perintah pertama menampilkan antarmuka portal yang tersedia di sesi Anda.
- `Settings.Read` membaca kunci `color-scheme` dalam namespace `org.freedesktop.appearance` (umumnya 1 = gelap, 2 = terang, 0 = tak ada preferensi).
- Perintah terakhir (dokumentasi kitty: menjalankan `xdg-desktop-portal` dengan opsi ganti dan verbose menampilkan banyak informasi debug yang menunjukkan backend mana yang dipilih untuk setiap layanan). Hentikan (Ctrl+C) setelah selesai dan biarkan sistem menjalankannya kembali.

**Portal di dalam sandbox buatan sendiri (bubblewrap 13.1.6).** Dua hal penting:
1. **Jangan pernah meneruskan soket bus sesi mentah** ke dalam sandbox. Itu sama dengan memberi akses ke semua layanan Anda dan memungkinkan pelarian dari sandbox. Gunakan `xdg-dbus-proxy` yang menyaring. Kebijakan bawaannya: klien hanya boleh berbicara dengan bus itu sendiri dan ID unik miliknya, dan semua klien lain tak terlihat.

```bash
xdg-dbus-proxy "$DBUS_SESSION_BUS_ADDRESS" "$XDG_RUNTIME_DIR/hello-bus" \
    --filter --talk=org.freedesktop.Notifications \
    --call='org.freedesktop.portal.*=*' \
    --broadcast='org.freedesktop.portal.*=@/org/freedesktop/portal/*' &

# di perintah bwrap:
#   --ro-bind "$XDG_RUNTIME_DIR/hello-bus" "$XDG_RUNTIME_DIR/bus"
#   --setenv DBUS_SESSION_BUS_ADDRESS "unix:path=$XDG_RUNTIME_DIR/bus"
```

Aturan portal di atas mengikuti contoh pada manual `xdg-dbus-proxy`. Opsi `--call=NAMA=ATURAN` dan `--broadcast=NAMA=ATURAN` membatasi panggilan dan sinyal, dan `.*` di akhir nama mencakup turunannya.

2. **Portal membedakan aplikasi tersandbox lewat identitas yang dibuat Flatpak** (setahu saya, berkas `/.flatpak-info`). Sandbox buatan sendiri tak memilikinya, jadi portal memperlakukannya sebagai aplikasi biasa. Akibatnya, jalur berkas yang dikembalikan tak otomatis terjangkau dari dalam sandbox Anda. Untuk alur portal penuh, gunakan Flatpak (13.3.5).

**Pilihan lain:**

| Opsi | Cocok untuk | Catatan |
|---|---|---|
| `FileDialog` QML + platform theme portal | Dialog berkas konsisten | Pasang `QT_QPA_PLATFORMTHEME=xdgdesktopportal` bila perlu |
| Panggilan D-Bus langsung ke portal | Portal yang tak dibungkus Qt (screenshot, secret) | Alurnya asinkron (objek `Request` dan sinyal `Response`) |
| Flatpak | Aplikasi tersandbox dengan portal | 13.3.5 |
| Tanpa portal (dialog Qt biasa) | Aplikasi tak tersandbox | Dialog bisa berbeda gaya antar desktop |

---

## 13.2.5 Layanan systemd user

> *Pekerjaan latar yang baik berjalan tanpa diminta, dan berhenti tanpa meninggalkan jejak.*

**Konsep.** Setiap pengguna punya manajer systemd sendiri (`systemd --user`). Unit pengguna menjalankan proses latar tanpa hak root, dengan log di journal dan pemulihan otomatis. Lokasinya: `~/.config/systemd/user/` (milik pengguna), `/usr/lib/systemd/user/` (paket), `/etc/systemd/user/` (administrator).

**Layanan latar tanpa GUI** (`~/.config/systemd/user/hello-sync.service`):

```ini
[Unit]
Description=Hello Qt, sinkronisasi latar belakang

[Service]
Type=simple
ExecStart=%h/.local/bin/hello-sync
Restart=on-failure
RestartSec=5
StateDirectory=hello-qt
NoNewPrivileges=yes
PrivateTmp=yes
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
SystemCallFilter=@system-service

[Install]
WantedBy=default.target
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now hello-sync.service
systemctl --user status hello-sync.service
journalctl --user -u hello-sync.service -f
```

**Bedah kata per kata:**
- `%h` adalah *specifier* untuk direktori home pengguna.
- `Type=simple`: proses yang dijalankan adalah proses utama. (Qt tidak memanggil `sd_notify`, jadi `Type=notify` tidak cocok kecuali Anda menambahkannya.)
- `Restart=on-failure`: mulai ulang bila keluar dengan galat. `RestartSec=5` menunggu 5 detik.
- `StateDirectory=hello-qt`: systemd membuat direktori keadaan untuk layanan. Di manajer pengguna ia berada di bawah `$XDG_STATE_HOME` (setahu saya mulai systemd 254), selaras dengan `StateLocation` di 13.2.1.
- `NoNewPrivileges=yes` melarang proses menaikkan hak, `PrivateTmp=yes` memberi `/tmp` terpisah, `RestrictAddressFamilies` membatasi jenis soket, `SystemCallFilter=@system-service` hanya mengizinkan panggilan sistem layanan wajar.
- `WantedBy=default.target`: `enable` membuat tautan sehingga layanan ikut mulai saat manajer pengguna mulai.
- Manajer pengguna tidak punya target jaringan sistem seperti `network-online.target`. Jangan mengurutkan terhadapnya.

Pengerasan lebih jauh sama dengan 13.1.6. Beberapa direktif sandbox pada manajer pengguna bergantung pada *user namespace*, jadi uji efeknya dan nilai dengan `systemd-analyze --user security hello-sync.service` (periksa `man systemd-analyze`). Hati-hati dengan `MemoryDenyWriteExecute=yes`, yang dapat merusak program ber-JIT. Untuk rahasia, `LoadCredential=` atau `systemd-creds` lebih baik daripada environment (13.1.5).

**Aplikasi GUI sebagai layanan pengguna.** Aplikasi GUI butuh variabel sesi (`WAYLAND_DISPLAY`, `DISPLAY`, `XDG_CURRENT_DESKTOP`, ...) yang dimiliki sesi grafis, bukan manajer pengguna. Variabel diimpor ke lingkungan systemd dengan `systemctl --user import-environment` atau `dbus-update-activation-environment --systemd`, dan hanya memengaruhi unit yang dimulai setelahnya, bukan yang sudah berjalan. Kompositor biasanya melakukannya di awal sesi. Contohnya, labwc memberi tahu D-Bus dan systemd tentang `WAYLAND_DISPLAY`, `DISPLAY`, `XDG_CURRENT_DESKTOP`, `XDG_SESSION_TYPE`, dan beberapa variabel lain saat mulai. Cek di terminal Anda:

```bash
systemctl --user show-environment | grep -E 'WAYLAND_DISPLAY|DISPLAY|XDG_CURRENT_DESKTOP'
```

Unit GUI (`~/.config/systemd/user/hello.service`):

```ini
[Unit]
Description=Hello Qt (aplikasi GUI)
PartOf=graphical-session.target
After=graphical-session.target
ConditionEnvironment=|WAYLAND_DISPLAY
ConditionEnvironment=|DISPLAY

[Service]
Type=simple
ExecStart=%h/.local/bin/hello
Slice=app.slice
Restart=on-failure

[Install]
WantedBy=graphical-session.target
```

**Bedah:**
- `PartOf=graphical-session.target` membuat unit berhenti saat sesi grafis berhenti. `After=` mengatur urutan mulai.
- `ConditionEnvironment=|WAYLAND_DISPLAY` dan `|DISPLAY`: tanda `|` berarti "salah satu dari kondisi ini cukup". Unit tidak dijalankan bila tak ada layar.
- `Slice=app.slice` menaruhnya di *slice* aplikasi.
- Catatan: systemd melarang memulai `graphical-session.target` langsung dan menganjurkan target khusus lingkungan desktop yang mengikatnya (misal `sway-session.target`), jadi tergantung kompositor Anda, ada langkah yang menyalakan target tersebut. Bila tak ada, `enable` tidak otomatis menjalankan unit saat login.

Periksa sintaks unit sebelum memakainya: `systemd-analyze --user verify ~/.config/systemd/user/hello.service`.

**Autostart XDG vs unit.** systemd membangkitkan unit dari berkas desktop di folder autostart lewat `systemd-xdg-autostart-generator`, yang dikumpulkan dalam `xdg-desktop-autostart.target`.

| Aspek | Autostart `.desktop` (`~/.config/autostart/`) | Unit pengguna |
|---|---|---|
| Kesederhanaan | Tinggi (satu berkas) | Menengah |
| Pemulihan otomatis | Tidak | `Restart=` |
| Log | Sesuai desktop | `journalctl --user` |
| Dependensi dan urutan | Terbatas | Penuh |
| Pengerasan | Tidak | Direktif sandbox |

**Pilihan terkait:**

| Opsi | Tujuan |
|---|---|
| `loginctl enable-linger "$USER"` | Menjalankan layanan pengguna tanpa login (hanya untuk layanan non-GUI) |
| `systemd-run --user --scope -- perintah` | Menjalankan sekali dengan pembatasan sumber daya |
| Aktivasi D-Bus (`~/.local/share/dbus-1/services/*.service`) | Memulai layanan **sesuai permintaan** saat ada yang memanggil nama D-Bus-nya |
| Mengikuti konvensi systemd untuk desktop (https://systemd.io/DESKTOP_ENVIRONMENTS/) | Penamaan unit aplikasi dan integrasi lebih dalam |

---

## 13.2.6 Perbedaan Wayland dan X11 untuk aplikasi

> *Hormati batas yang dipasang demi pengguna.*

**Konsep.** Wayland menggeser tanggung jawab dari aplikasi ke kompositor. Itu menutup kelas kebocoran (13.1.6), tetapi sejumlah kebiasaan era X11 tidak lagi berlaku bagi klien.

**Dampak bagi aplikasi:**

| Kebiasaan X11 | Wayland | Penyesuaian |
|---|---|---|
| Menaruh jendela di koordinat tertentu | Untuk kompositor desktop umum yang memakai XDG Shell, yang tidak mendukung penempatan manual, Qt mengabaikan panggilan untuk mengatur posisi jendela tingkat atas, dan saat ditanyakan posisinya selalu dikembalikan `QPoint(0, 0)`. Menurut pengembang KDE, pada Wayland memang diharapkan klien tak dapat mengendalikan penempatan pada tingkat protokol. | Jangan menyimpan dan memulihkan posisi. Simpan **ukuran** dan keadaan saja |
| Komponen desktop (panel, OSD, wallpaper) di posisi bebas | Perlu protokol *layer-shell* | Qt memakai xdg-shell secara bawaan, tetapi dapat memakai layer-shell lewat `layer-shell-qt`. Atau pakai toolkit shell seperti Quickshell (dokumen terpisah) |
| `QCursor::pos()` untuk menaruh menu | Di Wayland tak ada posisi kursor global; `QCursor::pos()` hanya bekerja dengan melacak event gerak tetikus, sehingga tidak boleh dipakai menaruh menu konteks | Gunakan posisi dari event yang memicu |
| `setWindowIcon()` per jendela | Tidak bekerja (lihat 13.2.2) | Ikon dari berkas `.desktop` |
| Menangkap layar, input global, `xdotool` | Klien tak boleh | Portal (`Screenshot`, `ScreenCast`, `GlobalShortcuts`) atau fitur kompositor |
| Aplikasi saling mengintip input | Terisolasi | Keuntungan keamanan (13.1.6) |

**Memilih dan mendeteksi platform:**

```bash
QT_QPA_PLATFORM=wayland ./build/hello      # paksa Wayland
QT_QPA_PLATFORM=xcb ./build/hello          # paksa X11 (XWayland di sesi Wayland)
./build/hello -platform wayland            # setara
```

Dari QML: `Qt.platform.pluginName` (di lab, teks "platform: ..." menampilkannya). Di C++: `QGuiApplication::platformName()`. Lingkungan sesi: `echo "$XDG_SESSION_TYPE $WAYLAND_DISPLAY $XDG_CURRENT_DESKTOP"`.

**Pola yang benar untuk memulihkan geometri jendela:**

```qml
import QtQuick
import QtCore

Window {
    id: win
    readonly property bool bisaPosisi: Qt.platform.pluginName !== "wayland"
    width: settings.lebar
    height: settings.tinggi
    visible: true

    Settings {
        id: settings
        category: "Jendela"
        property int lebar: 420
        property int tinggi: 200
        property int posX: 100
        property int posY: 100
    }

    Component.onCompleted: if (bisaPosisi) { x = settings.posX; y = settings.posY }

    onClosing: {
        settings.lebar = width
        settings.tinggi = height
        if (bisaPosisi) { settings.posX = x; settings.posY = y }
    }
}
```

**Bedah:**
- `Settings` (dari `import QtCore`, Qt 6.5+) menyimpan properti ke `QSettings` (perlu nama organisasi dan aplikasi dari `main.cpp`).
- `bisaPosisi` menjadi `false` di Wayland, jadi posisi tidak disentuh (karena akan selalu `0,0` dan percuma).
- Ukuran selalu disimpan dan dipulihkan, yang berlaku di semua platform.

**Alat diagnosis:**

| Alat | Tujuan |
|---|---|
| `WAYLAND_DEBUG=1 ./build/hello 2>&1 \| head -50` | Melihat pesan protokol Wayland antara aplikasi dan kompositor |
| `wayland-info` (paket `wayland-utils`) | Daftar protokol yang didukung kompositor Anda |
| Alat kompositor (`swaymsg -t get_tree`, `hyprctl clients`, dll.) | Memeriksa `app_id` dan geometri jendela |
| `QT_DEBUG_PLUGINS=1` | Mengapa plugin platform gagal dimuat |

**XWayland sebagai cadangan.** `QT_QPA_PLATFORM=xcb` menjalankan aplikasi lewat XWayland: kompatibel dengan perilaku lama (posisi mutlak), tetapi **kehilangan sebagian isolasi** Wayland. Gunakan hanya untuk aplikasi yang memang membutuhkannya, bukan sebagai bawaan.

---

## D. Terminologi esensial

| Istilah | Arti dan contoh |
|---|---|
| XDG | Kumpulan standar freedesktop.org (Base Directory, Desktop Entry, dan lain-lain) |
| `.desktop` | Berkas yang mendeskripsikan cara menjalankan dan menampilkan sebuah aplikasi |
| ID berkas desktop | Pengenal turunan dari nama berkas, mis. `org.example.HelloQt.desktop` |
| `app_id` | Pengenal aplikasi di Wayland, sama dengan nama berkas desktop tanpa `.desktop` |
| `hicolor` | Tema ikon cadangan standar |
| D-Bus | Sistem pesan antarproses. Bus sesi untuk layanan tingkat pengguna |
| Nama well-known | Nama layanan D-Bus yang dapat ditemukan, mis. `org.freedesktop.Notifications` |
| StatusNotifierItem (SNI) | Protokol D-Bus untuk ikon tray |
| Portal | Layanan D-Bus yang memediasi akses ke sumber daya dengan persetujuan pengguna |
| Backend portal | Implementasi portal per desktop (`-gtk`, `-kde`, `-gnome`, ...) |
| Unit pengguna | Unit systemd yang dijalankan manajer pengguna (`systemd --user`) |
| `graphical-session.target` | Target systemd yang aktif selama sesi grafis berjalan |
| Linger | Mengizinkan manajer pengguna tetap berjalan tanpa login |
| Kompositor | Server tampilan di Wayland yang menggambar dan mengatur jendela |
| XDG Shell / layer-shell | Protokol Wayland untuk jendela aplikasi biasa / untuk komponen shell |
| XWayland | Server X11 yang berjalan di dalam sesi Wayland |

## E. Hubungan dengan modul lain

```
 10.6 D-Bus (QtDBus) ─────┐
 12.3 setTestModeEnabled ─┤
 13.1 Keamanan ───────────┼─▶  13.2 Integrasi  ──┬─▶ 13.3 Packaging: memasang .desktop, ikon, unit, metainfo
   (portal, sandbox,      │    Desktop            │        ke lokasi yang benar; Flatpak memakai portal
    rahasia)              │                       └─▶ 13.4 Rekayasa: logging ke journal, kategori, versi,
 8.3 CMake install ───────┘                                catatan keputusan (mis. ADR memilih portal vs akses langsung)
```

## F. Sumber referensi

**Spesifikasi freedesktop.org**
- Desktop Entry Specification (1.5): https://specifications.freedesktop.org/desktop-entry/latest/
  - Penamaan berkas: https://specifications.freedesktop.org/desktop-entry/latest/file-naming.html
  - Kunci yang dikenali: https://specifications.freedesktop.org/desktop-entry/latest/recognized-keys.html
  - Kunci `Exec`: https://specifications.freedesktop.org/desktop-entry/latest/exec-variables.html
  - Aktivasi D-Bus: https://specifications.freedesktop.org/desktop-entry/latest/dbus.html
  - Registrasi MIME: https://specifications.freedesktop.org/desktop-entry/latest/mime-types.html
- XDG Base Directory Specification (0.8): https://specifications.freedesktop.org/basedir/latest/
- Icon Theme Specification: https://specifications.freedesktop.org/icon-theme-spec/latest/
- Desktop Menu Specification (kategori): https://specifications.freedesktop.org/menu-spec/latest/
- Desktop Application Autostart Specification: https://specifications.freedesktop.org/autostart-spec/latest/
- Desktop Notifications Specification: https://specifications.freedesktop.org/notification-spec/latest/
- StatusNotifierItem: https://www.freedesktop.org/wiki/Specifications/StatusNotifierItem/

**Qt**
- `QStandardPaths`: https://doc.qt.io/qt-6/qstandardpaths.html
- `QSaveFile`: https://doc.qt.io/qt-6/qsavefile.html · `QSettings`: https://doc.qt.io/qt-6/qsettings.html
- `QGuiApplication` (`desktopFileName`): https://doc.qt.io/qt-6/qguiapplication.html
- Qt D-Bus: https://doc.qt.io/qt-6/qtdbus-index.html
- `QSystemTrayIcon`: https://doc.qt.io/qt-6/qsystemtrayicon.html
- `SystemTrayIcon` (Qt.labs.platform): https://doc.qt.io/qt-6/qml-qt-labs-platform-systemtrayicon.html
- `FileDialog` (QtQuick.Dialogs): https://doc.qt.io/qt-6/qml-qtquick-dialogs-filedialog.html
- Window and Dialog Widgets (Wayland Peculiarities): https://doc.qt.io/qt-6/application-windows.html
- Qt Platform Abstraction: https://doc.qt.io/qt-6/qpa.html

**Portal, D-Bus, Wayland**
- XDG Desktop Portal: https://flatpak.github.io/xdg-desktop-portal/docs/
- `portals.conf(5)`: https://man.archlinux.org/man/portals.conf.5
- Arch Wiki, Uniform look for Qt and GTK applications (bagian portal): https://wiki.archlinux.org/title/Uniform_look_for_Qt_and_GTK_applications
- `xdg-dbus-proxy(1)`: https://man.archlinux.org/man/xdg-dbus-proxy.1
- `busctl(1)`: https://man.archlinux.org/man/busctl.1
- libnotify (`notify-send`): https://gitlab.gnome.org/GNOME/libnotify
- KDE, Wayland Porting Notes: https://community.kde.org/Wayland/Porting_Notes
- `layer-shell-qt`: https://invent.kde.org/plasma/layer-shell-qt
- Quickshell: https://quickshell.org/

**systemd**
- Arch Wiki, systemd/User: https://wiki.archlinux.org/title/Systemd/User
- Desktop Environments and systemd: https://systemd.io/DESKTOP_ENVIRONMENTS/
- `systemd.service(5)`: https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html
- `systemd.exec(5)` (pengerasan): https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html
- `systemd-xdg-autostart-generator(8)`: https://www.freedesktop.org/software/systemd/man/latest/systemd-xdg-autostart-generator.html

**Alat**
- desktop-file-utils: https://www.freedesktop.org/wiki/Software/desktop-file-utils/

Spesifikasi Desktop Entry (penamaan, kunci, `Exec`), XDG Base Directory, dan dokumentasi Qt (`QStandardPaths`, tray, catatan Wayland) yang saya kutip sudah saya buka dan periksa. Halaman Arch Wiki sempat menolak akses otomatis saya, jadi rujukan yang melaluinya saya periksa lewat salinan hasil pencarian. Tautan spesifikasi lain dan manual saya tuliskan dari struktur situs resminya yang stabil. Beri tahu saya bila ada yang tak terbuka.

## G. Tips dan praktik terbaik

1. **Satu ID reverse-DNS untuk semuanya**: berkas `.desktop`, ikon, `setDesktopFileName`, nama D-Bus, unit, dan (nanti) ID Flatpak.
2. **Selalu validasi** `.desktop` dengan `desktop-file-validate` dan uji dengan `gio launch`.
3. **Pisahkan data lima ember XDG**, dan tulis konfigurasi secara atomik dengan `QSaveFile`.
4. **Jangan mengandalkan integrasi opsional** (tray, notifikasi, portal). Deteksi dan sediakan cadangan.
5. **Perlakukan `%u`/`%U` dan URL skema khusus sebagai masukan tak tepercaya** (13.1.2).
6. **Jangan menyimpan atau memulihkan posisi jendela di Wayland.** Simpan ukuran.
7. **Pakai portal untuk akses yang memerlukan izin pengguna**, dan uji pada sesi Wayland maupun X11.
8. **Layanan latar sebagai unit pengguna** dengan `Restart=`, pengerasan, dan log di journal.
9. **Uji di sesi bersih** (pengguna baru atau kontainer) agar tak bergantung pada berkas yang kebetulan ada di home Anda.
10. **Catat keputusan integrasi** di ADR (13.4): mengapa portal, mengapa unit pengguna, dan sebagainya.

## H. Potensi kesalahan umum dan solusi

| Kesalahan | Gejala | Solusi |
|---|---|---|
| Menulis berkas ke `$HOME` langsung (`~/.hello`) | Home berantakan, sulit dicadangkan | Direktori XDG lewat `QStandardPaths` |
| Mengandalkan fitur X11 (posisi mutlak) di Wayland | Jendela selalu di tengah, posisi tak tersimpan | Simpan ukuran, ikuti kompositor, layer-shell untuk komponen shell |
| `setDesktopFileName` tak cocok dengan nama berkas | Ikon generik, jendela tak terkelompok di dock | Samakan persis (tanpa `.desktop`) |
| `Exec=hello` tanpa path dan `PATH` peluncur tak berisi `~/.local/bin` | Entri ada tetapi tak mau jalan | Path absolut (`CMAKE_INSTALL_FULL_BINDIR`) atau pasang ke `/usr/bin` lewat paket |
| `Exec` berisi `%i` pada aplikasi Qt di Wayland | Aplikasi tak mau mulai | Hapus `%i` atau pakai `-qwindowicon` |
| Lupa `update-desktop-database` setelah menambah `MimeType` | `xdg-open` tak menemukan aplikasi | Jalankan setelah memasang |
| Tray sebagai satu-satunya jalan ke jendela | Di GNOME polos aplikasi "hilang" | Cek `available`, sembunyikan hanya bila tray ada |
| `Qt.labs.platform` dengan `QGuiApplication` | Cadangan Widgets tak berfungsi | Gunakan `QApplication` dan tautkan `Qt6::Widgets` |
| Isi notifikasi dari sumber luar tanpa escape | Penipuan lewat markup | `toHtmlEscaped()`, batasi panjang |
| Meneruskan soket bus sesi mentah ke sandbox | Pelarian dari sandbox | `xdg-dbus-proxy --filter` |
| Unit GUI berjalan tanpa `WAYLAND_DISPLAY` | Galat "could not connect to display" | Impor environment sesi, `ConditionEnvironment=` |
| `After=network-online.target` di unit pengguna | Peringatan atau tak berfungsi | Manajer pengguna tak punya target sistem itu |
| Mengaktifkan linger untuk aplikasi GUI | Aplikasi berjalan tanpa sesi grafis | Linger hanya untuk layanan non-GUI |

## I. Latihan 15 menit dan cek pemahaman

**Latihan (dari kurikulum): pasang `hello.desktop` di `~/.local/share/applications` dan pastikan aplikasi muncul di peluncur Anda.**

1. Bangun lab (bagian C) dan pastikan `./build/hello` berjalan.
2. Tulis versi **minimal kurikulum** dengan path absolut (supaya pasti ketemu):
   ```bash
   cat > ~/.local/share/applications/hello.desktop <<EOF
   [Desktop Entry]
   Type=Application
   Name=Hello Qt
   Exec=$PWD/build/hello
   Icon=applications-utilities
   Categories=Utility;
   EOF
   desktop-file-validate ~/.local/share/applications/hello.desktop
   gio launch ~/.local/share/applications/hello.desktop
   ```
3. Buka peluncur Anda (mis. `rofi -show drun`, `fuzzel`, `wofi --show drun`, KRunner, atau menu GNOME) dan cari "Hello Qt". Bila tak muncul, jalankan `update-desktop-database ~/.local/share/applications` dan cek `desktop-file-validate`.
4. **Perbaiki ke versi reverse-DNS:** hapus `hello.desktop`, pasang versi lab (`cmake --install build`), jalankan validasi dan `gio launch` lagi. Bandingkan ikon dan pengelompokan jendela. Periksa `app_id` lewat alat kompositor Anda.
5. **Bonus 1:** jalankan lab dan tulis pada catatan lima jalur XDG yang dicetak. Ubah `XDG_CONFIG_HOME` sementara (`XDG_CONFIG_HOME=/tmp/x ./build/hello`) dan lihat pergeserannya.
6. **Bonus 2:** kirim notifikasi lewat `notify-send` dan `busctl` (13.2.3), dan amati dengan `busctl --user monitor`.
7. **Bonus 3:** tambahkan handler `x-scheme-handler/hello` (13.2.2) dan uji `xdg-open 'hello://halaman'`.
8. **Bonus 4:** pasang unit `hello-sync.service` (13.2.5) dengan skrip sederhana dan baca log lewat `journalctl --user -u hello-sync -f`.
9. **Bonus 5:** jalankan lab dengan `QT_QPA_PLATFORM=xcb` dan `wayland`, lalu bandingkan teks "platform: ..." dan perilaku posisi jendela.

**Cek pemahaman: apa fungsi portal bagi aplikasi yang disandbox?**

Portal adalah **perantara** antara aplikasi tersandbox dan sumber daya di luarnya (berkas, URL, notifikasi, tangkapan layar, pengaturan desktop). Aplikasi tak mengakses sumber daya itu sendiri. Ia mengirim permintaan lewat D-Bus, proses portal yang berjalan **di luar sandbox** menampilkan dialog kepada pengguna, dan hanya hasil yang **dipilih pengguna** (misalnya satu berkas) yang diserahkan kembali. Dengan begitu:
1. Izin berasal dari **niat pengguna**, bukan dari aplikasi yang minta akses seluruh `$HOME`.
2. Sandbox tetap ketat, sehingga bila aplikasi disusupi, kerusakannya terbatas pada yang sudah dipilih.
3. Pengalaman konsisten: dialog memakai gaya desktop pengguna, apa pun toolkit aplikasinya.

---

Dua koreksi kecil untuk Modul 13.2, sebelum lanjut:
- **Nomor sumber kutipan keliru di dua tempat** (isi klaimnya benar). Pernyataan bahwa systemd melarang memulai `graphical-session.target` langsung dan bahwa `systemd-xdg-autostart-generator` mengisi `xdg-desktop-autostart.target` bersumber dari README sway-systemd (https://github.com/yegorius/sway-systemd). Kebijakan bawaan `xdg-dbus-proxy` (hanya berbicara dengan bus dan ID uniknya sendiri) bersumber dari manualnya (https://manpages.ubuntu.com/manpages/lunar/man1/xdg-dbus-proxy.1.html).
- **`DBusActivatable`:** saya menulis spesifikasi "mengharuskan" tetap menyertakan `Exec`. Redaksi yang benar: aplikasi *sebaiknya* tetap menyertakannya demi kompatibilitas.

Modul 13.2 selesai, selanjutnya **Modul 13.3 — Packaging dan Deployment**.

---

# Audit singkat sebelum materi

Pencocokkan teks kurikulum Modul 13.3 dengan dokumentasi Qt 6.12 (skrip deploy, `qt_standard_project_setup`), panduan paket Arch, dokumentasi AppImage dan linuxdeploy, Flatpak/KDE, dan AppStream:

| # | Temuan | Status | Tindakan |
|---|---|---|---|
| 1 | Urutan dan prasyarat | Logis. Modul ini memasang berkas yang Anda definisikan di 13.2, dengan kebiasaan keamanan 13.1 dan tes Fase 12. | Tidak ada perubahan |
| 2 | Contoh `install()` | Valid. Memakai `bin` dan `share/applications` literal. Lebih baik memakai variabel `GNUInstallDirs`. Belum ada ikon, metainfo AppStream, dan penanganan `DESTDIR`. | Diperkuat di 13.3.1 |
| 3 | `PKGBUILD` memakai `-DCMAKE_BUILD_TYPE=Release` | Bisa jalan, tetapi tidak sesuai pedoman Arch. Pedoman CMake Arch menyatakan tipe build bawaan CMake adalah `None` yang tidak menambah flag apa pun, dan memakai `-DCMAKE_BUILD_TYPE=None` umumnya lebih baik daripada mengosongkannya. Tipe `Release` menambahkan `-O3`, yang menimpa flag bawaan Arch `-O2` dari konfigurasi makepkg. | Dikoreksi di 13.3.2 (dengan pengecualian dan catatan `NDEBUG`) |
| 4 | `PKGBUILD` minimal | Kurang: `url`, `check()`, instalasi berkas lisensi, `optdepends` (`qt6-wayland`), `.SRCINFO`, pengisian checksum nyata. `namcap` biasanya menandai lisensi kustom yang tak dipasang dan dependensi yang tak tercantum. | **TAMBAHAN** |
| 5 | `qt_generate_deploy_qml_app_script [≥6.3]` | Benar, diperkenalkan di Qt 6.3. Perlu nuansa: skrip ini untuk instalasi mandiri. Dengan Qt dari paket distro (di `/usr/lib`), pustaka sistem tidak disalin secara bawaan, dan paket cukup mendeklarasikan `depends`. | Diperjelas di 13.3.3 |
| 6 | AppImage | Hanya disebut. Perlu: alat (linuxdeploy + plugin Qt), `QML_SOURCES_PATHS`, plugin platform Wayland, FUSE, kompatibilitas glibc ("bangun di sistem lama"), tidak ada sandbox. | **TAMBAHAN** |
| 7 | Flatpak "dengan runtime KDE" | Benar. Perlu: manifest, versi runtime, `finish-args` (hak minimum), build dan bundle, debug. | **TAMBAHAN** |
| 8 | Metadata AppStream | Tidak ada di kurikulum, padahal dipakai pusat perangkat lunak dan Flathub. | **TAMBAHAN** di 13.3.1 |
| 9 | "Pembuatan build rilis dan pengujian paket" | Ada di daftar isi, tanpa daftar pemeriksaan. | Dibangun di 13.3.6: `namcap`, chroot bersih, smoke test, keutuhan |

---

# Modul 13.3 — Packaging dan Deployment

```
 13.1 Keamanan [selesai] ─▶ 13.2 Integrasi [selesai] ─▶ ► 13.3 Packaging ◄ ─▶ 13.4 Rekayasa PL
                                                      (aplikasi menjadi sesuatu yang bisa DIPASANG orang lain)
```

## Daftar isi modul ini (`[+]` = tambahan di luar kurikulum)

- **A.** Deskripsi dan peran · **B.** Konsep dan filosofi · **C.** Persiapan lab
- **13.3.1** Aturan `install` CMake `[+ GNUInstallDirs, DESTDIR, RPATH, metainfo AppStream, komponen]`
- **13.3.2** `PKGBUILD` dan `makepkg` `[+ build type None, check(), lisensi, namcap, chroot bersih, .SRCINFO, tanda tangan]`
- **13.3.3** Skrip deploy Qt `[+ kapan dipakai, perilaku di Linux, kelas "paket mandiri"]`
- **13.3.4** AppImage `[+ linuxdeploy, plugin Qt, FUSE, glibc, tanpa sandbox]`
- **13.3.5** Flatpak `[+ manifest KDE, hak minimum, build dan bundle, debug]`
- **13.3.6** Pembuatan build rilis dan pengujian paket `[+ daftar periksa, smoke test, keutuhan dan tanda tangan]`
- **D.** Terminologi · **E.** Hubungan modul · **F.** Referensi · **G.** Tips · **H.** Kesalahan umum · **I.** Latihan dan cek pemahaman

---

## A. Deskripsi konkret dan peran dalam kurikulum

Modul ini mengajarkan cara mengubah hasil build menjadi sesuatu yang **orang lain dapat memasang, memperbarui, dan mencopot dengan bersih**: paket distro (`PKGBUILD`), AppImage, Flatpak, dan skrip deploy Qt. Intinya adalah satu pertanyaan: *apa yang dikirim, ke mana, dan dengan jaminan apa?*

Ini penutup perjalanan kualitas Fase 12 sampai 13: tes (Fase 12), keamanan (13.1), integrasi desktop (13.2), lalu pengiriman. Tanpa pengemasan yang benar, semua yang sebelumnya hanya berjalan di mesin Anda.

## B. Konsep kunci dan filosofi

**1. Satu sumber kebenaran: aturan `install()`.** Format paket hanya berbeda dalam cara *membungkus*. Apa yang dipasang dan ke mana ditentukan satu kali di CMake, lalu semua pembungkus memakainya lewat `cmake --install` ke direktori sementara (`DESTDIR`).

```
                        ┌─▶ PKGBUILD  ──▶ paket pacman (.pkg.tar.zst)
 aturan install() ─▶ staging (DESTDIR) ─┼─▶ AppDir    ──▶ AppImage
   (CMake)                              ├─▶ manifest  ──▶ Flatpak
                                        └─▶ skrip deploy ─▶ tarball mandiri
```

**2. Pilih format menurut siapa yang memelihara dependensi.**

| Format | Siapa mengelola dependensi | Pembaruan | Sandbox | Cocok untuk |
|---|---|---|---|---|
| Paket distro (`PKGBUILD`) | Manajer paket distro (`depends`) | Lewat repositori | Tidak | Pengguna distro itu |
| AppImage | Anda (pustaka di dalam berkas) | Manual atau alat tambahan | **Tidak** | Berkas tunggal, tanpa instalasi |
| Flatpak | Runtime bersama (KDE) | Lewat repositori Flatpak | **Ya**, plus portal | Lintas distro, isolasi |
| Tarball + skrip deploy | Anda | Manual | Tidak | Distribusi internal, Qt dari installer |

**3. Paket adalah kontrak.** Pengguna mempercayakan sistem mereka kepada paket Anda. Kontraknya: ia memasang hanya ke tempat yang semestinya, mendeklarasikan dependensinya dengan benar, bisa dicopot bersih, dan keutuhannya dapat diperiksa.

**4. Build rilis berbeda dari build pengembangan.** Optimasi, tanpa infrastruktur debug (12.1.7), pengerasan biner (13.1.8), simbol debug dipisah, dan dites sebagai paket, bukan hanya sebagai kode.

**5. Reprodusibilitas dan keutuhan** (kaitan 13.1.7). Checksum nyata, sumber yang dapat diverifikasi, dan catatan lingkungan build memungkinkan pihak lain memeriksa bahwa paket benar berasal dari sumber itu.

**Untuk pembaca non-IT:** mengemas aplikasi seperti mengirim masakan: wadah yang sesuai (format), label bahan dan petunjuk (dependensi dan metadata), segel (keutuhan), dan uji coba di dapur orang lain, bukan hanya di dapur sendiri.

## C. Persiapan lab

Kita melanjutkan `hello-qt` dari 13.2. Tambahan:

```
hello-qt/
├── CMakeLists.txt                       (diperluas di 13.3.1)
├── LICENSE                              (teks lisensi MIT dengan nama Anda)
├── data/
│   ├── org.example.HelloQt.desktop.in
│   ├── org.example.HelloQt.svg
│   └── org.example.HelloQt.metainfo.xml (baru)
└── packaging/
    ├── arch/PKGBUILD                    (13.3.2)
    └── flatpak/org.example.HelloQt.yml  (13.3.5)
```

Alat yang dibutuhkan:

```bash
sudo pacman -S --needed base-devel cmake ninja qt6-base qt6-declarative \
     namcap pacman-contrib desktop-file-utils appstream devtools
```

Bedah singkat: `base-devel` memuat `makepkg` dan kompilator. `namcap` memeriksa paket dan `PKGBUILD`. `pacman-contrib` menyediakan `updpkgsums`. `desktop-file-utils` dan `appstream` memvalidasi metadata. `devtools` menyediakan build di chroot bersih.

---

## 13.3.1 Aturan `install` CMake

> *Tulis sekali, bungkus berkali-kali.*

**Konsep.** `install()` mendeskripsikan apa yang dikirim proyek dan di mana. Pakai variabel dari `GNUInstallDirs` (bukan `bin` atau `share/...` literal) agar tata letaknya mengikuti konvensi sistem. `qt_standard_project_setup()` otomatis menyertakan modul `GNUInstallDirs` dan menambahkan `$ORIGIN` dan `$ORIGIN/<reldir>` ke `CMAKE_INSTALL_RPATH` pada platform yang mendukung RPATH (selain Apple dan Windows).

| Variabel | Bawaan di Linux | Isi |
|---|---|---|
| `CMAKE_INSTALL_BINDIR` | `bin` | Executable |
| `CMAKE_INSTALL_LIBDIR` | `lib` (atau `lib64` pada sebagian distro) | Pustaka dan plugin |
| `CMAKE_INSTALL_DATADIR` | `share` | Data bebas arsitektur |
| `CMAKE_INSTALL_MANDIR` | `share/man` | Halaman manual |
| `CMAKE_INSTALL_DOCDIR` | `share/doc/<proyek>` | Dokumentasi |

Lokasi berkas integrasi desktop (dari 13.2) di bawah `share`: `applications/` (`.desktop`), `icons/hicolor/scalable/apps/` (ikon), `metainfo/` (AppStream). Lokasi lisensi (`share/licenses/<paket>`) khas Arch dan lebih baik dipasang oleh `PKGBUILD`.

**Aturan lengkap untuk `hello-qt`** (bagian akhir `CMakeLists.txt`):

```cmake
include(GNUInstallDirs)

configure_file(data/org.example.HelloQt.desktop.in
               ${CMAKE_BINARY_DIR}/org.example.HelloQt.desktop @ONLY)

install(TARGETS hello RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})
install(FILES ${CMAKE_BINARY_DIR}/org.example.HelloQt.desktop
        DESTINATION ${CMAKE_INSTALL_DATADIR}/applications)
install(FILES data/org.example.HelloQt.svg
        DESTINATION ${CMAKE_INSTALL_DATADIR}/icons/hicolor/scalable/apps)
install(FILES data/org.example.HelloQt.metainfo.xml
        DESTINATION ${CMAKE_INSTALL_DATADIR}/metainfo)
```

**Metadata AppStream** (`data/org.example.HelloQt.metainfo.xml`) untuk pusat perangkat lunak dan Flathub:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<component type="desktop-application">
  <id>org.example.HelloQt</id>
  <metadata_license>CC0-1.0</metadata_license>
  <project_license>MIT</project_license>
  <name>Hello Qt</name>
  <summary>Example Qt Quick desktop integration app</summary>
  <summary xml:lang="id">Aplikasi contoh integrasi desktop dengan Qt Quick</summary>
  <description>
    <p>An example application for learning to package Qt Quick apps on Linux.</p>
  </description>
  <launchable type="desktop-id">org.example.HelloQt.desktop</launchable>
  <url type="homepage">https://example.org/hello-qt</url>
  <provides>
    <binary>hello</binary>
  </provides>
  <releases>
    <release version="0.1.0" date="2026-12-07"/>
  </releases>
  <content_rating type="oars-1.1"/>
</component>
```

**Bedah:**
- `<component type="desktop-application">`: tipe ini menandai dokumen sebagai deskripsi aplikasi, dan tag yang wajib ada adalah `<id/>`, `<name/>`, `<summary/>`, `<description/>`, dan `<metadata_license/>`.
- `<id>` mengikuti pola *reverse-DNS* dan harus sama dengan nama `.desktop` (tanpa akhiran). Contohnya, bila berkas desktop bernama `org.example.FooBar.desktop` maka ID komponennya `org.example.FooBar`.
- `<metadata_license>` adalah lisensi **berkas metadata itu sendiri**, bukan lisensi proyek (`<project_license>`). Untuk lisensi metadata yang paling sederhana, FSFAP disarankan. CC0-1.0 juga lazim.
- `<launchable type="desktop-id">` mengaitkan metainfo dengan berkas desktop.
- `<summary xml:lang="id">` adalah terjemahan. Teks tanpa `xml:lang` adalah teks bawaan (Inggris).
- Metainfo aplikasi dipasang sebagai `/usr/share/metainfo/<id>.metainfo.xml`.

**Memasang ke direktori sementara dan memeriksa isinya:**

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=None -DCMAKE_INSTALL_PREFIX=/usr
cmake --build build
DESTDIR="$PWD/stage" cmake --install build
find stage -type f | sort
desktop-file-validate stage/usr/share/applications/org.example.HelloQt.desktop
appstreamcli validate --pedantic stage/usr/share/metainfo/org.example.HelloQt.metainfo.xml
```

**Bedah:**
- `-DCMAKE_INSTALL_PREFIX=/usr` menetapkan prefiks paket sistem. `DESTDIR` menempatkan semuanya di bawah `stage/` tanpa menyentuh sistem Anda. Dengan begitu `cmake --install` menghasilkan pohon seperti isi paket.
- `find stage -type f` harus menunjukkan keempat berkas di bawah `stage/usr/...`: `bin/hello`, `share/applications/...desktop`, `share/icons/hicolor/scalable/apps/...svg`, `share/metainfo/...xml`.
- `appstreamcli validate --pedantic` memeriksa metainfo, termasuk catatan gaya. Peringatan seperti ketiadaan tangkapan layar wajar untuk contoh ini.

**RPATH dan paket sistem.** `qt_standard_project_setup` membuat biner terpasang punya RPATH `$ORIGIN`-relatif supaya mudah dipindahkan (berguna untuk paket mandiri). Untuk paket distro yang hanya memakai pustaka di `/usr/lib` itu tak diperlukan. Periksa dengan `readelf -d stage/usr/bin/hello | grep -E 'RPATH|RUNPATH'`. Bila Anda tak ingin RPATH di paket sistem, tambahkan `-DCMAKE_SKIP_INSTALL_RPATH=ON` saat konfigurasi, dan lihat laporan `namcap` (13.3.2).

**Pilihan lain untuk bentuk `install()` dan tujuannya:**

| Perintah | Tujuan |
|---|---|
| `install(TARGETS ... RUNTIME/LIBRARY/ARCHIVE DESTINATION ...)` | Executable dan pustaka |
| `install(FILES ...)` | Berkas tunggal (desktop, ikon, metainfo) |
| `install(DIRECTORY ...)` | Pohon berkas (mis. data atau terjemahan) |
| `install(SCRIPT ...)` | Skrip saat instalasi (skrip deploy Qt, 13.3.3) |
| `COMPONENT runtime` + `cmake --install build --component runtime` | Memecah paket (mis. runtime vs dev) |

---

## 13.3.2 `PKGBUILD` dan `makepkg`

> *Resep yang ditulis baik bisa dimasak siapa saja, di mana saja.*

**Konsep.** `PKGBUILD` adalah skrip Bash yang mendeskripsikan sumber, dependensi, dan cara membangun serta mengemas. `makepkg` menjalankannya dan menghasilkan arsip `.pkg.tar.zst`. Menurut pedoman Arch, saat membangun `makepkg` otomatis memeriksa apakah dependensi paket dan `makedepends` terpasang, dan seterusnya melalui alur yang standar.

```
 PKGBUILD ─▶ makepkg ─▶ ambil & ekstrak sumber ($srcdir) ─▶ build() ─▶ check() ─▶ package() ($pkgdir)
                                                                                   │
        .pkg.tar.zst  ◄── arsip: berkas + .PKGINFO + .BUILDINFO + .MTREE ◄─────────┘
```

**Tiga aturan etiket Arch yang relevan:** paket tidak boleh dipasang ke `/usr/local/`, pasang ke `/usr` lewat `-DCMAKE_INSTALL_PREFIX=/usr`; `pkgrel` adalah nomor rilis khusus paket Arch, dimulai dari 1 dan naik bila paket dirilis ulang dengan perbaikan.

**`PKGBUILD` yang diperkuat** (`packaging/arch/PKGBUILD`):

```bash
# Maintainer: Nama Anda <surel@example.org>
pkgname=hello-qt
pkgver=0.1.0
pkgrel=1
pkgdesc='Aplikasi contoh Qt Quick'
arch=('x86_64')
url='https://example.org/hello-qt'
license=('MIT')
depends=('qt6-base' 'qt6-declarative')
optdepends=('qt6-wayland: dukungan Wayland native')
makedepends=('cmake' 'ninja')
checkdepends=('desktop-file-utils' 'appstream')
source=("$pkgname-$pkgver.tar.gz")
sha256sums=('SKIP')   # HANYA untuk arsip lokal; isi nilai nyata dengan: updpkgsums

build() {
  cmake -S "$pkgname-$pkgver" -B build -G Ninja \
    -DCMAKE_BUILD_TYPE=None \
    -DCMAKE_INSTALL_PREFIX=/usr
  cmake --build build
}

check() {
  desktop-file-validate build/org.example.HelloQt.desktop
  appstreamcli validate --no-net "$pkgname-$pkgver/data/org.example.HelloQt.metainfo.xml"
}

package() {
  DESTDIR="$pkgdir" cmake --install build
  install -Dm644 "$pkgname-$pkgver/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
```

**Bedah kata per kata:**
- `pkgname`, `pkgver`, `pkgrel`: nama paket, versi upstream, dan nomor rilis paket. Nama arsip hasil: `hello-qt-0.1.0-1-x86_64.pkg.tar.zst`.
- `arch=('x86_64')`: arsitektur target (biner khusus arsitektur).
- `license=('MIT')`: pengenal lisensi (gunakan pengenal SPDX bila ada). Lisensi bebas non-umum butuh berkas lisensi dipasang (lihat `package()`).
- `depends`: paket yang dibutuhkan **saat berjalan**. `qt6-declarative` menyediakan QtQuick. `makedepends` untuk build saja. `checkdepends` untuk `check()` saja.
- `optdepends`: fitur opsional beserta alasannya. `qt6-wayland` menyediakan plugin platform Wayland. Tanpa itu Qt jatuh ke X11/XWayland.
- `source=("$pkgname-$pkgver.tar.gz")`: tanpa URL, berarti berkas ini harus ada di folder yang sama.
- `sha256sums=('SKIP')`: melewatkan verifikasi. Wajar hanya untuk arsip lokal buatan sendiri. Untuk rilis, isi checksum nyata (`updpkgsums`).
- `build()`: `-S` sumber, `-B` folder build. `-DCMAKE_BUILD_TYPE=None` mengikuti pedoman Arch. Dengan `None`, flag dari `/etc/makepkg.conf` (`CFLAGS`, `CXXFLAGS`, `LDFLAGS`) dipakai apa adanya. Tipe `None` memakai nilai `CMAKE_C(XX)_FLAGS` yang diambil dari variabel lingkungan `C(XX)FLAGS`.
- `check()`: berjalan dengan `makepkg` (kecuali `--nocheck`). Di sini memvalidasi metadata. Bila proyek punya tes, gunakan `QT_QPA_PLATFORM=offscreen ctest --test-dir build --output-on-failure` (Fase 12).
- `package()`: `DESTDIR="$pkgdir" cmake --install build` memasang ke direktori paket. `install -Dm644` memasang `LICENSE` ke `usr/share/licenses/<paket>/` dengan izin 644.

**Catatan penting:**
- **Pengecualian `Release`:** `Release` boleh dipakai bila proyek men-hardcode `-O2` untuk tipe itu. Tetapi bila proyek menetapkan flag wajib untuk `Release` (mis. `CMAKE_CXX_FLAGS_RELEASE`), `None` bisa kehilangannya. Pedoman Arch menyebut kasus ini harus dianalisis satu per satu.
- **`NDEBUG`:** Pedoman Arch mengingatkan peringatan makepkg `Package contains reference to $srcdir`, yang disebabkan oleh tidak adanya definisi `NDEBUG` pada tipe build `None`. Bila muncul, tambahkan `-DNDEBUG` lewat `CXXFLAGS`.
- **Qt:** pada tipe bukan-Debug, target Qt biasanya mendefinisikan `QT_NO_DEBUG`. Buktikan dengan `grep -c QT_NO_DEBUG build/build.ninja`. Ini yang membuat pagar `#ifdef QT_NO_DEBUG` dari 13.1.3 aktif.
- **`lib64`:** Bila proyek memasang pustaka ke `/usr/lib64`, paksa ke `/usr/lib` dengan `-DCMAKE_INSTALL_LIBDIR=lib`.

**Menyiapkan arsip sumber lokal, membangun, dan memeriksa:**

```bash
# dari akar proyek (repositori git)
mkdir -p packaging/arch
git archive --format=tar.gz --prefix=hello-qt-0.1.0/ \
    -o packaging/arch/hello-qt-0.1.0.tar.gz HEAD

cd packaging/arch
updpkgsums                          # isi sha256sums nyata
makepkg -f -s                       # -f timpa hasil lama, -s pasang makedepends
namcap PKGBUILD hello-qt-0.1.0-1-x86_64.pkg.tar.zst
makepkg --printsrcinfo > .SRCINFO   # metadata mesin (dibutuhkan AUR)
```

Bila proyek belum berupa repositori git, buat arsip dengan `tar`: `tar --exclude=build --exclude=packaging --transform 's,^\./,hello-qt-0.1.0/,' -czf packaging/arch/hello-qt-0.1.0.tar.gz .` (dijalankan dari akar proyek). Pastikan folder dalam arsip bernama `hello-qt-0.1.0`.

**Bedah:**
- `git archive --prefix=hello-qt-0.1.0/` menaruh semua berkas di dalam folder bernama `$pkgname-$pkgver`, sesuai yang diharapkan `build()`.
- `updpkgsums` menghitung ulang checksum dan menuliskannya ke `PKGBUILD`.
- `makepkg -f -s`: `-s` memasang `makedepends` dengan `pacman` (memerlukan `sudo`).
- `namcap` menganalisis `PKGBUILD` dan paket jadi. Contoh temuan dari praktik nyata: peringatan bahwa biner tak memakai *full RELRO* (periksa `LDFLAGS`), galat direktori lisensi kustom tak ada (`usr/share/licenses/<paket>`), dan galat dependensi yang terdeteksi lewat tautan pustaka tetapi tidak tercantum (mis. `gcc-libs`). Karena itulah `depends` Anda diverifikasi mesin, bukan perasaan.
- `makepkg --printsrcinfo > .SRCINFO` menghasilkan metadata yang dibaca mesin (diperlukan bila diunggah ke AUR).

**Pasang, jalankan, copot:**

```bash
sudo pacman -U hello-qt-0.1.0-1-x86_64.pkg.tar.zst
pacman -Ql hello-qt
gio launch /usr/share/applications/org.example.HelloQt.desktop
sudo pacman -Rns hello-qt
```

`pacman -U` memasang paket lokal dan menyelesaikan dependensi dari repositori. `pacman -Ql` mendaftar berkas milik paket (periksa tak ada yang di luar `/usr`). `-Rns` mencopot paket, konfigurasi, dan dependensi yang tak dipakai lagi.

**Bangun di lingkungan bersih (chroot) dengan `devtools`.** Membangun di chroot bersih mencegah dependensi yang hilang dalam paket, baik karena penautan yang tak diinginkan maupun karena paket belum masuk array `depends`. Cara praktis: jalankan `pkgctl build` di folder `PKGBUILD`.

```bash
cd packaging/arch
pkgctl build                 # membangun di chroot bersih; otomatis memilih skrip yang tepat
pkgctl build -c              # buat ulang chroot dari awal
pkgctl build --nocheck       # lewati check() (hanya untuk diagnosis)
```

`pkgctl build` membangun paket di dalam chroot bersih; opsi `-c` membuat ulang chroot, `--nocheck` melewatkan `check()`, dan `-i` memasang hasilnya ke host untuk memverifikasi paket bekerja. Cara klasik yang setara: `extra-x86_64-build`, atau `makechrootpkg -c -r $CHROOT`.

**Keutuhan dan tanda tangan [+ TAMBAHAN]:**

| Praktik | Cara |
|---|---|
| Checksum nyata | `updpkgsums` (jangan `SKIP` untuk rilis publik) |
| Sumber bertanda tangan | `source=("...tar.gz"{,.sig})`, `validpgpkeys=('SIDIK-JARI')`, `sha256sums=('...' 'SKIP')` (berkas `.sig` tak perlu checksum) |
| Menandatangani paket | `makepkg --sign` menghasilkan berkas `.sig` di samping paket |
| Catatan lingkungan build | Paket memuat `.BUILDINFO`. Lihat dengan `bsdtar -xOf hello-qt-*.pkg.tar.zst .BUILDINFO` |

**Pilihan lain untuk `makepkg` dan tujuannya:**

| Perintah | Tujuan |
|---|---|
| `makepkg -f -s` | Bangun ulang, pasang makedepends |
| `makepkg -si` | Bangun lalu pasang |
| `makepkg --nocheck` | Lewati `check()` (hanya diagnosis) |
| `makepkg -C` | Bersihkan `$srcdir` sebelum membangun |
| `makepkg --sign` | Tandatangani paket |
| `pkgctl build` | Bangun di chroot bersih |

---

## 13.3.3 Skrip deploy Qt

> *Bawa bekal sendiri hanya bila tempat tujuan tak punya dapur.*

**Konsep.** Skrip deploy Qt mengumpulkan pustaka, plugin, dan modul QML yang dibutuhkan aplikasi ke dalam pohon instalasi, sehingga aplikasi bisa dibawa ke mesin tanpa Qt. Ini untuk **paket mandiri**: tarball, instalasi di `/opt`, atau Qt dari installer di folder sendiri. Untuk paket distro, `depends` sudah cukup dan skrip ini tidak diperlukan.

**Perintahnya** (diperkenalkan di Qt 6.3):

```cmake
find_package(Qt6 REQUIRED COMPONENTS Qml)

install(TARGETS hello RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})

qt_generate_deploy_qml_app_script(
    TARGET hello
    OUTPUT_SCRIPT deploy_qml_script
    NO_UNSUPPORTED_PLATFORM_ERROR
    DEPLOY_USER_QML_MODULES_ON_UNSUPPORTED_PLATFORM
)
install(SCRIPT ${deploy_qml_script})
```

**Bedah kata per kata:**
- `TARGET hello`: target yang dideploy. `OUTPUT_SCRIPT`: nama variabel penampung path skrip hasil. Skrip hanya ditulis saat *generate*, dan dijalankan saat `install`.
- `install(SCRIPT ...)` harus datang **setelah** `install(TARGETS ...)`.
- `NO_UNSUPPORTED_PLATFORM_ERROR`: tanpa ini, memanggil perintah di platform yang tidak didukung `qt_deploy_runtime_dependencies` berakhir galat fatal. Dengan opsi ini kedua langkah dilewati, dan `DEPLOY_USER_QML_MODULES_ON_UNSUPPORTED_PLATFORM` memastikan modul QML buatan proyek tetap dipasang.
- Dokumentasi menyatakan perintah ini mengharapkan tata letak instalasi mengikuti `GNUInstallDirs`. Modul QML dipasang ke subfolder `qml` di bawah lokasi instalasi dasar.
- Terjemahan Qt otomatis dideploy pada platform selain macOS (`NO_TRANSLATIONS` untuk menonaktifkan). Sejak Qt 6.10 ada `NO_PLUGINS`, `INCLUDE_PLUGINS`, `EXCLUDE_PLUGINS`, `INCLUDE_PLUGIN_TYPES`, dan `EXCLUDE_PLUGIN_TYPES` untuk memilih plugin Qt.

**Perilaku di Linux (hati-hati, ini sering salah dipahami):**
- Dokumentasi `qt_generate_deploy_qml_app_script` menyebut skrip ini memanggil `qt_deploy_qml_imports()`, dan **untuk bundle macOS serta target Windows** juga `qt_deploy_runtime_dependencies()`.
- `qt_deploy_runtime_dependencies()` sendiri mendukung Linux, berbasis perintah CMake `file(GET_RUNTIME_DEPENDENCIES)`. Pustaka yang berada di direktori pustaka sistem tidak disalin secara bawaan. Dengan Qt dari paket distro di `/usr/lib`, hampir tak ada yang disalin. Perintah ini bermakna bila Qt Anda berada di folder sendiri (mis. dari installer Qt di `~/Qt/...`).
- Untuk penyesuaian di Linux, buat skrip sendiri dengan `qt_generate_deploy_script` dan panggil `qt_deploy_runtime_dependencies` di dalamnya (dokumentasi `qt_deploy_runtime_dependencies` memberi contohnya). `GENERATE_QT_CONF` menulis `qt.conf` di samping executable (hati-hati: `qt.conf` mengubah jalur plugin, jadi ia harus tepercaya, 13.1.3).

**Mencoba hasilnya tanpa menyentuh sistem:**

```bash
cmake -S . -B build-deploy -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build-deploy
cmake --install build-deploy --prefix "$PWD/stage-deploy"
find stage-deploy -maxdepth 3 | sort | head -30
readelf -d stage-deploy/bin/hello | grep -E 'RPATH|RUNPATH|NEEDED' | head
env -i HOME=/tmp PATH=/usr/bin QT_QPA_PLATFORM=offscreen timeout 5 stage-deploy/bin/hello; echo "exit=$?"
```

**Bedah:** `--prefix` menimpa lokasi instalasi saat `install`. `env -i` menjalankan dengan lingkungan kosong (hanya variabel yang Anda sebut), jadi bila aplikasi masih jalan, ia tak bergantung pada variabel pengembangan Anda. Kode keluar `124` dari `timeout` berarti aplikasi tetap berjalan sampai batas 5 detik (artinya berhasil mulai). Angka lain menunjukkan crash atau keluar dini.

**Pilihan lain:**

| Opsi | Cocok untuk | Catatan |
|---|---|---|
| Paket distro (`depends`) | Distro tertentu | Pembaruan Qt lewat distro |
| Skrip deploy Qt + tarball | Distribusi internal, Qt dari installer | Anda yang memantau kerentanan pustaka (13.1.7) |
| AppImage | Berkas tunggal lintas distro | 13.3.4 |
| Flatpak | Lintas distro dengan sandbox | 13.3.5 |

---

## 13.3.4 AppImage

> *Satu berkas, banyak rumah, tetapi tanpa pagar.*

**Konsep.** AppImage membungkus aplikasi beserta pustaka yang dibutuhkan menjadi satu berkas yang dapat dijalankan, tanpa instalasi. Ia berjalan dengan pustaka yang ia bawa, bukan pustaka sistem. Strukturnya: direktori `AppDir` (pohon seperti `/usr` yang Anda bangun dengan `DESTDIR`) lalu diubah menjadi berkas AppImage.

**Alat.** `linuxdeploy-plugin-qt` adalah plugin untuk linuxdeploy yang membundel semua plugin Qt dan sumber daya seperti berkas QML atau terjemahan. Alat lama `linuxdeployqt` sudah dinyatakan usang oleh penulisnya, dan penggantinya adalah `linuxdeploy` (tanpa akhiran `qt`) dengan plugin. Unduh dari halaman rilis resmi (https://github.com/linuxdeploy/linuxdeploy/releases dan https://github.com/linuxdeploy/linuxdeploy-plugin-qt/releases). Alat build mengeksekusi kode, jadi periksa checksum atau tanda tangannya dan jalankan di lingkungan terisolasi (13.1.7).

**Langkah:**

```bash
cmake -S . -B build-appimage -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr
cmake --build build-appimage
rm -rf AppDir && DESTDIR="$PWD/AppDir" cmake --install build-appimage

ls /usr/lib/qt6/plugins/platforms/           # lihat nama plugin Wayland di sistem Anda

export QMAKE=/usr/bin/qmake6
export QML_SOURCES_PATHS="$PWD"
export EXTRA_PLATFORM_PLUGINS="libqwayland.so"    # sesuaikan dengan keluaran `ls` di atas
export OUTPUT="HelloQt-0.1.0-x86_64.AppImage"

./linuxdeploy-x86_64.AppImage --appdir AppDir \
    --desktop-file AppDir/usr/share/applications/org.example.HelloQt.desktop \
    --icon-file    AppDir/usr/share/icons/hicolor/scalable/apps/org.example.HelloQt.svg \
    --plugin qt --output appimage
```

**Bedah kata per kata:**
- `DESTDIR="$PWD/AppDir" cmake --install ...` menaruh hasil instalasi ke `AppDir/usr/...`.
- `QMAKE=/usr/bin/qmake6`: plugin Qt memakai `qmake` untuk menemukan lokasi plugin dan sumber daya Qt. Di Arch namanya `qmake6`.
- `QML_SOURCES_PATHS`: folder berisi berkas QML aplikasi. Ini berguna atau diperlukan bila berkas QML "dibakar" ke dalam biner, dan plugin akan mencari semua modul QML yang diimpor lalu menyertakannya.
- `EXTRA_PLATFORM_PLUGINS`: plugin platform yang ingin disertakan selain `libqxcb.so`, dan harus tersedia di folder `platforms` plugin Qt. Tanpa ini AppImage Anda hanya membawa X11 dan di sesi Wayland murni berjalan lewat XWayland. Nama berkas plugin Wayland berbeda antar versi Qt, karena itu periksa dengan `ls` dulu.
- `--appdir`, `--desktop-file`, `--icon-file`: input wajib (berkas desktop dan ikon dari 13.2). `--plugin qt` memanggil plugin Qt. `--output appimage` membuat berkas AppImage. Plugin Qt mencari pustaka Qt di `usr/lib/` dalam AppDir: ia mengembalikan galat bila belum ada pustaka Qt yang terdeploy, karena tak tahu plugin mana yang perlu disertakan. Karena itu linuxdeploy menyalin pustaka lebih dulu lalu memanggil plugin.

**Menjalankan dan membuka isinya:**

```bash
chmod +x HelloQt-0.1.0-x86_64.AppImage
./HelloQt-0.1.0-x86_64.AppImage
./HelloQt-0.1.0-x86_64.AppImage --appimage-extract-and-run     # bila FUSE tak tersedia
./HelloQt-0.1.0-x86_64.AppImage --appimage-extract             # ekstrak ke squashfs-root/
```

Tanpa FUSE, AppImage gagal memuat `libfuse.so.2`. Solusinya mengekstrak isinya atau memakai opsi `--appimage-extract-and-run`. Di lingkungan CI tanpa FUSE, variabel `APPIMAGE_EXTRACT_AND_RUN=1` adalah jalan keluar yang terdokumentasi saat linuxdeploy sendiri (yang juga AppImage) dijalankan.

**Dua jebakan besar:**
1. **Kompatibilitas glibc.** Dokumentasi AppImage menyebut prinsip *build on old systems, run on newer systems*. AppImage yang dibangun di Arch (glibc sangat baru) dapat gagal di distro lama dengan galat versi `GLIBC_...` tidak ditemukan. Periksa glibc tertinggi yang dibutuhkan biner Anda:
   ```bash
   objdump -T build-appimage/hello | grep -o 'GLIBC_[0-9.]*' | sort -V | tail -1
   ```
   Untuk dukungan luas, bangun di kontainer berbasis distro lebih tua (Debian atau Ubuntu LTS), dengan Qt dari distro itu atau installer.
2. **Tidak ada sandbox dan pustaka basi.** AppImage berjalan dengan hak penuh pengguna, dan pustaka yang Anda bundel tidak diperbarui oleh sistem: kerentanan di dalamnya menjadi tanggung jawab Anda (13.1.7). Pengguna yang berhati-hati dapat menjalankannya di bubblewrap (13.1.6). Verifikasi sumber (checksum atau tanda tangan) sebelum menjalankan AppImage orang lain.

**Lisensi.** Menyertakan Qt dalam paket Anda membawa kewajiban lisensi (LGPL/GPL): sertakan teks lisensi dan pemberitahuan, dan jaga agar pengguna dapat mengganti pustaka Qt. Rujukan: https://www.qt.io/licensing/open-source-lgpl-obligations.

**Pilihan lain:**

| Opsi | Tujuan |
|---|---|
| `linuxdeploy` + plugin Qt | Jalur utama saat ini |
| Skrip deploy Qt + `appimagetool` | Kontrol penuh atas isi AppDir |
| Flatpak | Sandbox dan pembaruan terkelola |
| Tarball | Paling sederhana, tanpa integrasi |

---

## 13.3.5 Flatpak

> *Bawa aplikasi, bukan seluruh dapur, dan kuncilah pintunya.*

**Konsep.** Flatpak menjalankan aplikasi di dalam sandbox dengan runtime bersama. Untuk aplikasi berbasis Qt tersedia runtime `org.kde.Platform` (dan SDK-nya `org.kde.Sdk`) yang menyediakan sebagian besar modul Qt dan KDE Frameworks. Izin diberikan lewat `finish-args` (hak minimum, 13.1.6) dan akses ke berkas lewat portal (13.2.4).

**Manifest** (`packaging/flatpak/org.example.HelloQt.yml`):

```yaml
id: org.example.HelloQt
runtime: org.kde.Platform
runtime-version: '6.10'          # ganti dengan versi KDE runtime terbaru yang tersedia
sdk: org.kde.Sdk
command: hello
finish-args:
  - --share=ipc
  - --socket=wayland
  - --socket=fallback-x11
  - --device=dri
modules:
  - name: hello-qt
    buildsystem: cmake-ninja
    config-opts:
      - -DCMAKE_BUILD_TYPE=RelWithDebInfo
    sources:
      - type: dir
        path: ../..
```

**Bedah kata per kata:**
- `id`: ID aplikasi (reverse-DNS), harus sama dengan nama `.desktop` dan ID AppStream (13.2.2, 13.3.1).
- `runtime`, `runtime-version`, `sdk`: runtime tempat aplikasi berjalan dan SDK untuk membangun. Karena runtime diberi versi, Anda perlu memilih yang terbaru yang tersedia, dan Flatpak akan menanyakan versi saat memasang. Contoh manifest nyata memakai `6.8`, `6.10`, hingga `6.11`. Cek yang tersedia: `flatpak remote-ls --runtime flathub | grep org.kde.Platform`.
- `command`: executable yang dijalankan (nama berkas di `bin`).
- `finish-args` adalah **izin sandbox**. `--share=ipc` memberi akses memori bersama, `--socket=wayland` mengizinkan aplikasi dikendalikan kompositor Wayland, dan `--socket=fallback-x11` mengizinkan akses ke server X hanya saat sesi berupa X11, sehingga di sesi Wayland aplikasi tidak memegang izin X11 yang tak perlu. `--device=dri` memberi akses GPU. Aplikasi ini tak butuh jaringan, jadi tak ada `--share=network`.
- `buildsystem: cmake-ninja`: Flatpak membangun dengan CMake dan Ninja di dalam SDK. `config-opts` meneruskan opsi. `sources`: `type: dir` memakai folder lokal (`../..` dari folder manifest ke akar proyek). Untuk rilis gunakan `type: archive` dengan `sha256`, atau `type: git` dengan `commit`.

**Bangun, jalankan, dan periksa izin:**

```bash
flatpak install --user flathub org.kde.Platform//6.10 org.kde.Sdk//6.10
cd packaging/flatpak
flatpak-builder --user --install --force-clean build-dir org.example.HelloQt.yml
flatpak run org.example.HelloQt
flatpak info --show-permissions org.example.HelloQt
```

**Bedah:** `flatpak-builder ... --install` membangun dan langsung memasang untuk pengguna ini. `--force-clean` mengosongkan folder build. `flatpak info --show-permissions` menampilkan izin aktual, periksa bahwa isinya sama dengan yang Anda maksudkan. Untuk berkas tunggal yang dapat dibagikan:

```bash
flatpak-builder --repo=repo --force-clean build-dir org.example.HelloQt.yml
flatpak build-bundle repo hello-qt.flatpak org.example.HelloQt
```

**Debug di dalam sandbox:** `flatpak run --command=sh org.example.HelloQt` membuka shell dalam sandbox yang sama. `flatpak-coredumpctl org.example.HelloQt` menganalisis crash aplikasi Flatpak (padanan `coredumpctl`, 12.1.6). Praktik pengembang KDE untuk mencoba perubahan: `flatpak-builder --run app manifest.json <program>`.

**Izin dengan prinsip hak minimum** (kaitan 13.1.6):

| Izin | Kapan | Catatan |
|---|---|---|
| `--socket=wayland` + `--socket=fallback-x11` | Hampir semua aplikasi GUI | Hindari `--socket=x11` |
| `--device=dri` | Akselerasi GPU | Tanpa ini render perangkat lunak |
| `--share=network` | Butuh jaringan | Jangan tambahkan "jaga-jaga" |
| `--talk-name=org.kde.StatusNotifierWatcher` | Ikon tray (13.2.3) | Izin akses ke layanan D-Bus tertentu |
| `--filesystem=...` | Hanya bila portal tak cukup | Hindari `--filesystem=host` dan `--device=all`, gunakan portal (13.2.4) |

Di manifest nyata, `--device=all` pun dipertanyakan: pengelolanya menulis bahwa ia baru akan ditambah kembali bila terbukti perlu terhadap runtime tersebut. Itu sikap yang benar: tambahkan izin berdasarkan bukti, bukan warisan.

**Aplikasi yang memakai Qt WebEngine.** WebEngine tidak termasuk runtime KDE. Contoh manifest nyata memakai *base app* `io.qt.qtwebengine.BaseApp` dengan `base` dan `base-version` yang sesuai versi Qt. Itu cara resmi bagi aplikasi yang membutuhkannya, dan paket aplikasi menjadi lebih besar.

**Flathub.** Untuk menerbitkan di Flathub, metainfo AppStream harus valid (13.3.1), ID harus sesuai kepemilikan domain Anda, dan ada persyaratan lisensi dan konten. Baca persyaratan terbaru di https://docs.flathub.org/.

**Pilihan lain:**

| Opsi | Kelebihan | Catatan |
|---|---|---|
| Flatpak (KDE runtime) | Sandbox, portal, pembaruan | Butuh runtime. Ukuran lebih besar |
| `.flatpak` bundle | Dibagikan sebagai berkas | Tanpa pembaruan otomatis |
| Repositori Flatpak sendiri (`--repo`) | Pembaruan terkendali | Kelola sendiri infrastrukturnya |

---

## 13.3.6 Pembuatan build rilis dan pengujian paket

> *Yang belum dicoba di rumah orang lain belum selesai.*

**Konsep.** Paket yang "jalan di laptop saya" menyembunyikan dua jenis cacat: (1) dependensi yang kebetulan ada di mesin Anda, dan (2) berkas atau konfigurasi yang bergantung pada keadaan Anda. Karena itu pengujian dilakukan terhadap **paket jadi di lingkungan bersih**.

```
 sumber ─▶ build rilis ─▶ tes (check) ─▶ paket ─▶ lint paket ─▶ pasang di lingkungan BERSIH ─▶ smoke test
   │          │ None/Release,             │         namcap,        │   chroot / kontainer / VM        │
   │          │ tanpa debug,              │         metadata       │                                  ▼
   │          │ pengerasan (13.1.8)       │                        └─▶ copot bersih ─▶ checksum + tanda tangan ─▶ rilis
```

**Daftar periksa build rilis:**

| Pemeriksaan | Perintah | Hasil yang diharapkan |
|---|---|---|
| Tipe build dan flag | `grep -E 'CMAKE_BUILD_TYPE\|CMAKE_CXX_FLAGS' build/CMakeCache.txt` | `None` untuk paket Arch |
| `QT_NO_DEBUG` terdefinisi | `grep -c QT_NO_DEBUG build/build.ninja` | Lebih dari 0 |
| Tanpa infrastruktur debug QML | Uji 12.1.7 (`timeout 3 ... \| grep -F 'QML debugging is enabled'`) | Tidak ada keluaran |
| Pengerasan biner | `readelf` (13.1.8) dan laporan `namcap` | PIE, RELRO penuh, canary |
| Metadata valid | `desktop-file-validate`, `appstreamcli validate --pedantic` | Tanpa galat |

**Daftar periksa paket (Arch):**

```bash
pkg=hello-qt-0.1.0-1-x86_64.pkg.tar.zst

namcap "$pkg"                                   # dependensi, lisensi, RELRO, dll.
pacman -Qlp "$pkg"                              # isi paket
pacman -Qip "$pkg"                              # metadata paket
bsdtar -tf "$pkg" | grep -v '^usr/' | grep -v '^\.'     # berkas di luar /usr: harus kosong
bsdtar -xOf "$pkg" .BUILDINFO | head -20        # lingkungan build tercatat
```

**Bedah:**
- `namcap "$pkg"` menjalankan pemeriksaan pada arsip: dependensi hilang atau berlebih, lisensi, RELRO, dan lainnya.
- `pacman -Qlp` dan `-Qip` membaca berkas dan metadata dari arsip tanpa memasang.
- `bsdtar -tf` mendaftar isi arsip. `grep -v '^usr/'` menyaring berkas di `/usr`, dan `grep -v '^\.'` membuang berkas metadata pacman (`.PKGINFO`, `.MTREE`, dan sebagainya). Sisa keluaran harus kosong. Berkas di tempat lain (mis. `/usr/local`, `/etc`, `/opt`) harus punya alasan jelas.
- `.BUILDINFO` mencatat versi alat dan paket yang dipakai saat membangun, bahan untuk memeriksa reprodusibilitas. Untuk mencoba membangun ulang dari catatan itu, lihat alat `makerepropkg` di `devtools` (periksa `pacman -Ql devtools | grep repro`).

**Smoke test di lingkungan bersih** (kontainer baru, paket dipasang dengan dependensinya dari repositori):

```bash
podman run --rm -v "$PWD":/pkg:Z docker.io/library/archlinux:latest bash -c '
  pacman -Syu --noconfirm --needed desktop-file-utils ttf-dejavu >/dev/null &&
  pacman -U --noconfirm /pkg/hello-qt-0.1.0-1-x86_64.pkg.tar.zst >/dev/null &&
  echo "--- pustaka hilang:" && (ldd /usr/bin/hello | grep "not found" || echo "tidak ada") &&
  desktop-file-validate /usr/share/applications/org.example.HelloQt.desktop && echo "desktop OK" &&
  QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software timeout 5 hello; echo "exit=$?"
'
```

**Bedah:**
- Citra `archlinux:latest` bersih: hanya paket dasar. Bila `depends` Anda kurang, `hello` gagal mulai atau `ldd` menunjukkan pustaka hilang.
- `pacman -U` menyelesaikan dependensi dari repositori, sehingga `depends` benar-benar diuji.
- `ldd ... | grep "not found"`: tidak boleh ada keluaran. (Catatan keamanan: `ldd` dapat mengeksekusi biner. Untuk biner yang tak dipercaya pakai `readelf -d ... | grep NEEDED`.)
- `timeout 5 hello` dengan `exit=124` berarti aplikasi berhasil mulai dan tetap berjalan sampai batas waktu. Kode lain berarti masalah (mis. 134 = crash).
- Bila `pacman` di dalam kontainer menolak karena fitur sandbox unduhannya, lihat opsi sandbox pada `pacman.conf(5)` (seperti di 12.4.3).

**Uji copot:** `sudo pacman -Rns hello-qt` lalu pastikan `pacman -Qk` bersih dan tak ada berkas yatim (`find /usr -name '*HelloQt*'`).

**Keutuhan rilis:**

```bash
sha256sum hello-qt-0.1.0-1-x86_64.pkg.tar.zst > SHA256SUMS
gpg --detach-sign --armor SHA256SUMS         # atau: makepkg --sign
git tag -s v0.1.0 -m "Hello Qt 0.1.0"        # tag bertanda tangan
```

**Pilihan alur pengujian:**

| Opsi | Kelebihan | Catatan |
|---|---|---|
| `pkgctl build` (chroot) | Menangkap dependensi hilang saat build | Tidak menguji berjalan di desktop |
| Kontainer bersih + smoke test | Menguji pemasangan dan startup | Tanpa layar sungguhan (offscreen) |
| VM atau mesin bersih | Paling realistis (peluncur, ikon, portal) | Paling lambat |
| CI | Otomatis tiap rilis | 12.4: gerbang kualitas |

---

## D. Terminologi esensial

| Istilah | Arti dan contoh |
|---|---|
| Paket | Arsip berisi berkas dan metadata untuk dipasang manajer paket |
| `PKGBUILD` | Skrip resep pembuatan paket Arch |
| `makepkg` | Alat yang menjalankan `PKGBUILD` |
| `depends` / `makedepends` / `optdepends` / `checkdepends` | Dependensi runtime, build, opsional, dan untuk tes |
| `pkgver` / `pkgrel` | Versi upstream / nomor rilis paket |
| `$srcdir` / `$pkgdir` | Folder sumber / folder tempat berkas paket disusun |
| `DESTDIR` | Awalan sementara untuk instalasi tiruan |
| Chroot bersih | Lingkungan build minimal agar dependensi tersembunyi ketahuan |
| `namcap` | Pemeriksa kualitas paket dan `PKGBUILD` |
| `.SRCINFO` | Metadata `PKGBUILD` yang dibaca mesin (AUR) |
| AppDir | Pohon direktori yang menjadi isi AppImage |
| FUSE | Mekanisme sistem berkas pengguna yang dipakai AppImage untuk dipasang saat dijalankan |
| Runtime Flatpak | Kumpulan pustaka bersama tempat aplikasi Flatpak berjalan |
| `finish-args` | Izin sandbox dalam manifest Flatpak |
| AppStream | Standar metadata aplikasi untuk pusat perangkat lunak |
| RPATH / RUNPATH | Jalur pencarian pustaka yang tertanam di biner |
| Reproducible build | Build yang menghasilkan keluaran identik dari sumber dan lingkungan yang sama |

## E. Hubungan dengan modul lain

```
 12.4 CI & gerbang  ─────┐
 13.1 Keamanan ──────────┤   (checksum, flag pengerasan, sandbox, SBOM, kerentanan)
 13.2 Integrasi desktop ─┼─▶  13.3 Packaging  ──▶ 13.4 Rekayasa PL: versi semantik, changelog, rilis,
   (.desktop, ikon,      │      PKGBUILD / AppImage / Flatpak          kebijakan dependensi, CI
    metainfo, unit)      │
 8.3 CMake install ──────┘
```

## F. Sumber referensi

**CMake dan Qt**
- `qt_generate_deploy_qml_app_script`: https://doc.qt.io/qt-6/qt-generate-deploy-qml-app-script.html
- `qt_deploy_runtime_dependencies`: https://doc.qt.io/qt-6/qt-deploy-runtime-dependencies.html
- `qt_standard_project_setup`: https://doc.qt.io/qt-6/qt-standard-project-setup.html
- `qt_generate_deploy_script`: https://doc.qt.io/qt-6/qt-generate-deploy-script.html
- `qt_deploy_qml_imports`: https://doc.qt.io/qt-6/qt-deploy-qml-imports.html
- `GNUInstallDirs`: https://cmake.org/cmake/help/latest/module/GNUInstallDirs.html
- `install()`: https://cmake.org/cmake/help/latest/command/install.html
- Lisensi Qt (kewajiban LGPL): https://www.qt.io/licensing/open-source-lgpl-obligations

**Arch**
- Creating packages: https://wiki.archlinux.org/title/Creating_packages
- PKGBUILD: https://wiki.archlinux.org/title/PKGBUILD
- Arch package guidelines: https://wiki.archlinux.org/title/Arch_package_guidelines
- CMake package guidelines: https://wiki.archlinux.org/title/CMake_package_guidelines
- Building in a clean chroot: https://wiki.archlinux.org/title/DeveloperWiki:Building_in_a_clean_chroot
- `pkgctl-build(1)`: https://man.archlinux.org/man/pkgctl-build.1
- `makepkg(8)`: https://man.archlinux.org/man/makepkg.8 · `PKGBUILD(5)`: https://man.archlinux.org/man/PKGBUILD.5
- `namcap`: https://wiki.archlinux.org/title/Namcap

**AppImage**
- AppImage docs: https://docs.appimage.org/
- Konsep "build on old systems": https://docs.appimage.org/introduction/concepts.html
- linuxdeploy: https://github.com/linuxdeploy/linuxdeploy
- linuxdeploy-plugin-qt: https://github.com/linuxdeploy/linuxdeploy-plugin-qt

**Flatpak dan AppStream**
- Flatpak docs, Qt: https://docs.flatpak.org/en/latest/qt.html
- Flatpak docs: https://docs.flatpak.org/
- KDE, packaging dengan Flatpak: https://develop.kde.org/docs/packaging/flatpak/
- Persyaratan Flathub: https://docs.flathub.org/docs/for-app-authors/requirements
- AppStream, metainfo aplikasi desktop: https://freedesktop.org/software/appstream/docs/sect-Metadata-Application.html
- AppStream Quickstart: https://www.freedesktop.org/software/appstream/docs/chap-Quickstart.html

Dokumentasi Qt (skrip deploy dan `qt_standard_project_setup`) saya buka dan periksa langsung. Pedoman Arch, `pkgctl`, linuxdeploy, Flatpak/KDE, dan AppStream saya cocokkan lewat hasil pencarian; halaman Arch Wiki sempat menolak akses otomatis, jadi rujukannya lewat salinan hasil pencarian. Sisanya tautan resmi yang stabil. Beri tahu saya bila ada yang tak terbuka.

## G. Tips dan praktik terbaik

1. **Satu `install()` untuk semua format.** Pembungkus hanya memanggil `cmake --install` dengan `DESTDIR`.
2. **`-DCMAKE_BUILD_TYPE=None` dan `-DCMAKE_INSTALL_PREFIX=/usr` untuk paket Arch**, kecuali ada alasan jelas memakai `Release`.
3. **Checksum nyata dan sumber yang dapat diverifikasi** untuk rilis. `SKIP` hanya untuk arsip lokal.
4. **Jalankan `namcap` pada `PKGBUILD` dan paket**, dan perbaiki setiap temuan.
5. **Bangun di chroot bersih** (`pkgctl build`) sebelum mempublikasikan.
6. **Uji paket di lingkungan bersih** dengan smoke test (`exit=124` di bawah offscreen).
7. **Hak minimum di Flatpak**: izin berdasarkan bukti, bukan "jaga-jaga".
8. **AppImage: bangun di sistem lama** dan sertakan plugin Wayland bila perlu.
9. **Catat `.BUILDINFO` dan tanda tangani rilis** (`makepkg --sign`, `git tag -s`).
10. **Pantau kerentanan dependensi yang Anda bundel** (13.1.7). Pustaka di dalam AppImage atau Flatpak tidak diperbarui sistem.

## H. Potensi kesalahan umum dan solusi

| Kesalahan | Gejala | Solusi |
|---|---|---|
| Checksum `SKIP` untuk rilis publik | Sumber dapat diganti tanpa terdeteksi | `updpkgsums`, atau `validpgpkeys` + `.sig` |
| Lupa dependensi runtime di `depends` | Aplikasi gagal mulai di mesin lain | `namcap`, `ldd` di lingkungan bersih, chroot |
| Tidak menguji di lingkungan bersih | "Jalan di laptop saya" | Chroot, kontainer, VM, smoke test |
| `-DCMAKE_BUILD_TYPE=Release` pada paket Arch | Flag `-O3` menimpa flag distro | `None`, kecuali upstream mengunci `-O2` |
| Peringatan `Package contains reference to $srcdir` | Jalur sumber tertanam di biner | `-DNDEBUG` lewat `CXXFLAGS` |
| Lisensi tak dipasang | `namcap`: direktori lisensi kustom hilang | `install -Dm644 LICENSE ...` |
| Memasang ke `/usr/local` | Pelanggaran aturan Arch | `-DCMAKE_INSTALL_PREFIX=/usr` |
| Nama arsip sumber tak cocok dengan `$pkgname-$pkgver` | `build()` gagal masuk folder | `--prefix` pada `git archive` |
| Skrip deploy diharapkan menyalin Qt sistem | Tak ada pustaka disalin | Pustaka di direktori sistem dilewati. Pakai `depends` atau Qt dari installer |
| AppImage dibangun di Arch, gagal di distro lama | `GLIBC_...` tidak ditemukan | Bangun di kontainer distro lama, periksa dengan `objdump -T` |
| AppImage tanpa plugin Wayland | Selalu lewat XWayland | `EXTRA_PLATFORM_PLUGINS` |
| FUSE tak ada | `libfuse.so.2` gagal dimuat | `--appimage-extract-and-run` atau pasang FUSE |
| `--filesystem=host` atau `--socket=x11` di Flatpak | Sandbox bolong | `fallback-x11`, portal, izin minimal |
| Runtime Flatpak versinya tak ada | Build gagal | `flatpak remote-ls --runtime flathub` untuk versi yang tersedia |

## I. Latihan 15 menit dan cek pemahaman

**Latihan (dari kurikulum): bangun paket dengan `makepkg` dari sumber lokal, pasang, dan jalankan dari peluncur.**

1. Tambahkan `data/org.example.HelloQt.metainfo.xml` dan `LICENSE`, dan perbarui `CMakeLists.txt` (13.3.1). Uji instalasi sementara:
   ```bash
   cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=None -DCMAKE_INSTALL_PREFIX=/usr
   cmake --build build
   DESTDIR="$PWD/stage" cmake --install build && find stage -type f | sort
   ```
2. Buat arsip sumber dan `PKGBUILD` (13.3.2):
   ```bash
   mkdir -p packaging/arch
   git archive --format=tar.gz --prefix=hello-qt-0.1.0/ -o packaging/arch/hello-qt-0.1.0.tar.gz HEAD
   ```
   Simpan `PKGBUILD` di `packaging/arch/`.
3. Bangun dan periksa:
   ```bash
   cd packaging/arch
   updpkgsums && makepkg -f -s
   namcap PKGBUILD hello-qt-0.1.0-1-x86_64.pkg.tar.zst
   ```
   Perbaiki setiap temuan `namcap` (mis. dependensi).
4. Pasang dan jalankan dari peluncur:
   ```bash
   sudo pacman -U hello-qt-0.1.0-1-x86_64.pkg.tar.zst
   gio launch /usr/share/applications/org.example.HelloQt.desktop
   ```
   Cari "Hello Qt" di peluncur Anda. Pastikan ikon dan nama tampil, dan teks "platform: ..." menunjukkan platform yang dipakai.
5. Copot: `sudo pacman -Rns hello-qt`.
6. **Bonus 1:** ulangi dengan `pkgctl build` (chroot bersih), dan bandingkan hasilnya.
7. **Bonus 2:** jalankan smoke test kontainer bersih (13.3.6).
8. **Bonus 3:** bangun AppImage (13.3.4), periksa glibc tertinggi dengan `objdump -T`, dan jalankan dengan `--appimage-extract-and-run`.
9. **Bonus 4:** tulis manifest Flatpak (13.3.5), bangun, lalu lihat `flatpak info --show-permissions`. Hapus satu izin dan lihat dampaknya.
10. **Bonus 5:** verifikasi pengerasan paket dengan `readelf` (13.1.8) dan bandingkan dengan laporan `namcap`.

**Cek pemahaman: mengapa paket harus diuji di lingkungan bersih?**

Karena mesin pengembangan Anda penuh hal yang **kebetulan ada**: pustaka yang terpasang, variabel lingkungan, berkas konfigurasi, alat build. Semuanya menyembunyikan dua kelas kesalahan:
1. **Dependensi yang tidak dideklarasikan** (`depends` kurang): aplikasi berjalan di mesin Anda karena pustaka itu kebetulan terpasang, tetapi gagal di mesin pengguna.
2. **Ketergantungan pada keadaan lokal**: aplikasi diam-diam memakai berkas, `PATH`, atau variabel yang hanya ada di lingkungan Anda.

Lingkungan bersih (chroot, kontainer, VM) hanya berisi yang Anda **deklarasikan**, sehingga kekurangan itu langsung ketahuan sebelum pengguna yang menemukannya. Ia juga memaksa paket memasang hanya ke tempat yang semestinya dan bisa dicopot bersih, serta membuat hasil build dapat diulang.

---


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

