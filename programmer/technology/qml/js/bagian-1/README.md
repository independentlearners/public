# Jalur Pendalaman JavaScript dalam QML — Materi Qt 6

Disusun dari Kurikulum Edisi Revisi · dimulai 31 Desember 2026 · terpisah dari dokumen materi Jalur Utama.

Satu tahap dikerjakan per giliran, lalu menunggu konfirmasi Anda. **\[uji\]** berarti saya jalankan di sandbox (Ubuntu 24.04, Qt 6.4.2; sebagian juga Qt 6.12.1 lewat PySide6). **\[dokumentasi\]** berarti bersumber dari dokumentasi resmi tanpa saya jalankan. Perintah khusus Arch belum diuji.

## Status tahap

<details>
  <summary>📃 Daftar Isi</summary>

---


| Tahap | Topik | Tingkat | Status |
| --- | --- | --- | --- |
| J0 | Orientasi JavaScript QML | Fondasi | selesai (dokumen ini) |
| J1 | Sintaks | Pemula | selesai (dokumen ini) |
| J2 | Variabel, tipe data, konversi | Pemula | menunggu konfirmasi |
| J3 | Operator dan ekspresi | Pemula | belum dibahas |
| J4 | Kondisi dan perulangan | Pemula | belum dibahas |
| J5 | Fungsi, anotasi tipe, this | Pemula–Menengah | belum dibahas |
| J6 | Array dan koleksi | Menengah | belum dibahas |
| J7 | Object dan manipulasi data | Menengah | belum dibahas |
| J8 | Scope, closure, resolusi nama | Menengah | belum dibahas |
| J9 | JavaScript di dalam dokumen QML | Menengah | belum dibahas |
| J10 | Global object dan API Qt | Menengah | rincian belum ada di kurikulum |
| J11 | Property binding | Menengah–Lanjut | rincian belum ada di kurikulum |
| J12 | Signal, handler, logika berbasis event | Menengah–Lanjut | rincian belum ada di kurikulum |
| J13 | JavaScript resource dan modularisasi | Lanjut | rincian belum ada di kurikulum |
| J14 | Tipe data QML dan konversi nilai | Lanjut | rincian belum ada di kurikulum |
| J15 | Asynchronous dan berbasis event | Lanjut | rincian belum ada di kurikulum |
| J16 | Integrasi dengan Qt dan C++ | Lanjut–Expert | rincian belum ada di kurikulum |
| J17 | Lifecycle objek dan memori | Expert | rincian belum ada di kurikulum |
| J18 | Debugging, analisis, optimasi | Expert | rincian belum ada di kurikulum |
| J19 | Arsitektur logika JavaScript QML | Expert | rincian belum ada di kurikulum |

</details>

## J0 — Orientasi JavaScript dalam lingkungan QML

### Daftar isi

- J0.1 Menjalankan contoh
- J0.2 Empat lapisan, dipisahkan
- J0.3 JavaScript inline dan resource
- J0.4 Deklaratif dan imperatif
- J0.5 Tempat ekspresi dan blok
- J0.6 Membaca, mengubah, memanggil
- J0.7 Beda dengan browser dan Node.js
- J0.8 Periksa mesin Anda (TAMBAHAN)
- Latihan, cek pemahaman, jembatan ke J1

### Audit singkat sebelum memulai

Yang dibaca: entri «J0 — Orientasi» di Kurikulum Edisi Revisi, pengantar jalur J, tabel tahap, dan Modul 2.1 yang bersinggungan.

| # | Lokasi | Temuan | Tindakan |
| --- | --- | --- | --- |
| 1 | Jalur J, J10–J19 | Judul menyebut J0–J19, tetapi rincian hanya J0–J9; J10–J19 hanya ada di tabel | Kirim teks J10–J19 versi Anda sebelum sampai ke sana, atau saya susun dari judul dan dokumentasi |
| 2 | J0 butir 4 (juga tabel J9) | Nilai properti disebut hanya menerima ekspresi; bentuk blok dengan return juga sah dan reaktif | Dibahas di J0.5 |
| 3 | Pengantar jalur J | Di Qt 6.4.2, `qml` dengan akar `QtObject` mencetak «Did not load any objects» walau kodenya jalan | Contoh memakai akar `Item` |
| 4 | Modul 2.1 | Pemisah angka `1_000_000` baru ada sejak Qt 6.8 | Cantumkan versinya di kurikulum |

### Tujuan dan peran dalam kurikulum

**Tujuan:** memahami di mana JavaScript berada, bagaimana ia dijalankan, dan apa hubungannya dengan QML. Tahap ini menyertai Fase 1 Jalur Utama, bersama J1–J3 dan J14.

| Arah | Modul | Hubungan |
| --- | --- | --- |
| Dari | Modul 0.4 | Menjalankan `qml` dan `qmllint` |
| Bersama | Fase 1 | Sintaks dokumen, properti, id |
| Ke | Modul 2.1–2.4 | Bahasa inti, ekspresi, library, batas eksekusi |
| Ke | Modul 3.1 | Binding secara mendalam |
| Ke | J1 | Sintaks JavaScript |

### Konsep kunci: empat lapisan

```text
Bahasa QML      deklarasi objek, properti, signal (berkas .qml)
      memuat ekspresi dan fungsi
Qt QML          engine QML: objek Qt, console, Component, binding
      berjalan di atas
Mesin JavaScript bawaan Qt (V4)
      mengimplementasikan
ECMAScript      standar bahasa: edisi ke-7 plus beberapa tambahan
```

### J0.1 Menjalankan contoh

```bash
# Arch Linux (belum diuji)
pacman -Ql qt6-declarative | grep 'bin/qml'
/usr/lib/qt6/bin/qml contoh.qml
```

Keluaran `console.log` muncul di stderr dengan awalan `qml:`. `Qt.quit()` menutup program. Bila akarnya `QtObject`, Qt 6.4.2 mencetak «Did not load any objects, exiting.» dan keluar dengan kode 2 meskipun kode di dalamnya sudah berjalan **\[uji\]**.

### J0.2 Empat lapisan, dipisahkan

`QJSEngine` adalah mesin JavaScript Qt tanpa QML. Anda belum perlu memahami C++-nya (Fase 10); cukup perhatikan keluarannya.

```cpp
#include <QCoreApplication>
#include <QJSEngine>
#include <QTextStream>

int main(int argc, char *argv[]) {
    QCoreApplication app(argc, argv);
    QJSEngine mesin;                       // mesin JavaScript tanpa QML
    QTextStream keluar(stdout);
    for (const char *kode : {"[1, 2, 3].map(x => x * 2).join()",
                             "typeof Math", "typeof console", "typeof Qt"})
        keluar << kode << "  ->  " << mesin.evaluate(kode).toString() << Qt::endl;
    mesin.installExtensions(QJSEngine::ConsoleExtension);
    keluar << "setelah ConsoleExtension, typeof console  ->  "
           << mesin.evaluate("typeof console").toString() << Qt::endl;
}
```

```cmake
cmake_minimum_required(VERSION 3.21)
project(lapisan LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 17)
find_package(Qt6 REQUIRED COMPONENTS Qml)
add_executable(lapisan main.cpp)
target_link_libraries(lapisan PRIVATE Qt6::Qml)
```

Keluaran **\[uji\]**:

```text
[1, 2, 3].map(x => x * 2).join()  ->  2,4,6
typeof Math  ->  object
typeof console  ->  undefined
typeof Qt  ->  undefined
setelah ConsoleExtension, typeof console  ->  object
```

Cara membaca: `Math` dan method array milik ECMAScript, sedangkan `console` dan `Qt` ditambahkan oleh lingkungan tempat kode berjalan.

### J0.3 JavaScript inline dan resource

*Inline* ditulis langsung di berkas `.qml`. *Resource* berada di berkas `.js` atau `.mjs` terpisah lalu diimpor.

```javascript
// logika.js
.pragma library
function salam(nama) { return "Halo, " + nama }
```

```javascript
// util.mjs
export function kuadrat(x) { return x * x }
```

```qml
import QtQuick
import "logika.js" as Logika
import "util.mjs" as Util

Item {
    Component.onCompleted: {
        console.log(Logika.salam("QML"), Util.kuadrat(7))   // Halo, QML 49
        Qt.quit()
    }
}
```

Hasilnya `Halo, QML 49` **\[uji\]**. Rincian `.pragma library` dan modularisasi ada di Modul 2.3 dan J13.

### J0.4 Deklaratif dan imperatif

QML menyatakan hubungan; JavaScript di dalam fungsi atau handler menyatakan langkah.

```qml
import QtQuick

Item {
    property int a: 1
    property int b: a * 2                 // hubungan: binding

    Component.onCompleted: {
        console.log("awal: b =", b)       // 2
        a = 5
        console.log("a = 5: b =", b)      // 10
        b = 100                           // langkah: penugasan memutus binding
        a = 7
        console.log("b =", b)             // tetap 100
        Qt.quit()
    }
}
```

Hasilnya 2, 10, lalu 100 **\[uji\]**. Setelah `b = 100`, `b` tidak lagi mengikuti `a`. Cara memasang binding kembali (`Qt.binding`) dibahas di Modul 3.1.

### J0.5 Tempat ekspresi dan blok

| Tempat | Yang diterima | Contoh |
| --- | --- | --- |
| Nilai properti | Satu ekspresi | `width: height * 2` |
| Nilai properti berbentuk blok | Beberapa statement yang mengembalikan nilai | `status: { ... return ... }` |
| Badan `function` | Statement | `function tambah() { counter += 1 }` |
| Signal handler | Ekspresi atau blok | `onClicked: toggle()` |
| `Component.onCompleted` | Ekspresi atau blok | `Component.onCompleted: { ... }` |

Binding berbentuk blok tetap reaktif:

```qml
property int nilai: 90

property string status: {
    if (nilai >= 80) return "Tinggi"
    if (nilai >= 40) return "Sedang"
    return "Rendah"
}
```

Saat `nilai` diubah menjadi 50 lalu 10, `status` berubah menjadi «Sedang» lalu «Rendah» **\[uji\]**. Pakai blok hanya bila ekspresi tunggal sulit dibaca, dan jangan mengubah properti lain di dalamnya.

### J0.6 Membaca, mengubah, memanggil

Contoh minimal dari kurikulum, ditambah `Qt.quit()`:

```qml
import QtQuick

Item {
    id: root

    property int counter: 0                 // deklarasi properti (QML)

    function increment() {                  // deklarasi fungsi (JavaScript)
        counter += 1                        // operasi JavaScript pada properti QML
    }

    Component.onCompleted: {                // signal handler (blok JavaScript)
        increment()
        console.log(counter)
        Qt.quit()
    }
}
```

Hasilnya `1` **\[uji\]**. Di dalam objek yang sama, `counter` cukup disebut namanya; dari objek lain, rujuk lewat `id`, yaitu `root.counter`.

### J0.7 Beda dengan browser dan Node.js

| Nama | Di QML | Penggantinya |
| --- | --- | --- |
| `window`, `document` | Tidak ada | Tipe QML |
| `localStorage` | Tidak ada | Modul QtQuick.LocalStorage atau Settings |
| `require` | Tidak ada | `import` di QML |
| `setTimeout`, `fetch` | Tidak ada | `Timer`, `XMLHttpRequest` |
| `XMLHttpRequest`, `Promise`, `console`, `Qt` | Tersedia | — |

Ketersediaan diperiksa di Qt 6.4.2 dan 6.12.1 **\[uji\]**; kolom pengganti adalah saran, belum diuji satu per satu.

**Global object bersifat konstan.** Menulis `hitung = 3` tanpa deklarasi ditolak dengan «Invalid write to global property “hitung”» **\[uji\]**. `qmllint` 6.4.2 tidak menandai baris semacam itu, sedangkan `qmllint` 6.12.1 memberi peringatan «Unqualified access» **\[uji\]**.

### J0.8 Periksa mesin Anda (TAMBAHAN)

Kode diuji lewat `eval`, sehingga sintaks yang tidak didukung hanya menggagalkan satu baris, bukan seluruh berkas.

```qml
import QtQuick

Item {
    function coba(kode) {
        try { eval(kode); return "ya" }
        catch (e) { return "tidak (" + e.name + ")" }
    }

    Component.onCompleted: {
        const fitur = {
            "?? dan ?.": "null?.x ?? 1",
            "class": "(class A {})",
            "Object.entries": "Object.entries({ a: 1 })",
            "padStart": "'7'.padStart(3, '0')",
            "Object.assign": "Object.assign({}, { a: 1 }, { b: 2 })",
            "1_000_000": "1_000_000",
            "spread object": "({ ...{ a: 1 } })",
            "async/await": "(async () => 1)",
            "BigInt 10n": "10n"
        }
        for (const nama in fitur) console.log(nama, "->", coba(fitur[nama]))
        Qt.quit()
    }
}
```

Hasil **\[uji\]**:

| Fitur | Qt 6.4.2 | Qt 6.12.1 |
| --- | --- | --- |
| `??` dan `?.` | ya | ya |
| `class` | ya | ya |
| `Object.entries`, `padStart`, `Object.assign` | ya | ya |
| `1_000_000` | tidak | ya |
| spread object `{ ...a }` | tidak | tidak |
| `async/await` | tidak | tidak |
| BigInt `10n` | tidak | tidak |

Untuk menggabungkan object, pakai `Object.assign({}, a, b)`.

### Terminologi esensial

| Istilah | Arti |
| --- | --- |
| ECMAScript | Standar bahasa JavaScript |
| Host environment | Objek dan aturan tambahan dari tempat kode berjalan |
| Item | Tipe objek visual dasar QML |
| id | Identitas objek dalam satu dokumen |
| Signal handler | Kode yang dijalankan saat sebuah kejadian terjadi |
| Binding | Hubungan yang dihitung ulang saat dependensinya berubah |
| console.log | Fungsi pencatat di lingkungan QML |

### Kesalahan umum

- Mengira semua yang ada di dalam kurung kurawal adalah JavaScript. Sebagian adalah deklarasi QML.
- Menulis variabel tanpa `let` atau `const`. QML menolaknya.
- Menugaskan nilai ke properti yang punya binding, lalu heran nilainya berhenti mengikuti.
- Memanggil `setTimeout`. Pakai `Timer`.

### Latihan dari kurikulum, dengan kunci

Beri label setiap baris contoh J0.6 sebagai QML atau JavaScript.

| Baris | Label |
| --- | --- |
| `import QtQuick` | QML: impor modul |
| `Item {` | QML: deklarasi objek |
| `id: root` | QML: pengenal objek |
| `property int counter: 0` | Deklarasi QML; nilai `0` adalah ekspresi JavaScript |
| `function increment() {` | Fungsi JavaScript sebagai anggota objek QML |
| `counter += 1` | JavaScript |
| `Component.onCompleted: {` | Handler QML yang berisi blok JavaScript |
| `increment()`, `console.log(counter)`, `Qt.quit()` | JavaScript |

### Cek pemahaman, dengan jawaban

1. **Di bagian mana ekspresi diterima, dan di mana blok statement?** Ekspresi diterima sebagai nilai properti. Blok statement diterima di badan fungsi dan signal handler, dan juga sebagai nilai properti bila blok itu mengembalikan nilai.
2. **Mengapa `b` tetap 100 setelah `a = 7` di J0.4?** Penugasan `b = 100` mengganti binding dengan nilai tetap.
3. **Mengapa `console` tidak ada di `QJSEngine` polos?** `console` bagian dari lingkungan, bukan dari standar ECMAScript.

### Jembatan ke J1

J1 membahas sintaks: statement dan expression, automatic semicolon insertion, literal, destructuring, dan spread. Hasil J0.8 bahwa spread object tidak didukung akan dipakai lagi di sana.

### Catatan versi

| Fitur | Sejak |
| --- | --- |
| `??` | Qt 5.15 |
| `?.` | Qt 6.2 |
| Anotasi tipe fungsi ditegakkan (J5) | Qt 6.7 |
| `1_000_000` | Qt 6.8 |

Sumber tabel: halaman JavaScript Host Environment **\[dokumentasi\]**.

### Referensi

- [JavaScript Expressions in QML Documents](https://doc.qt.io/qt-6/qtqml-javascript-expressions.html)
- [JavaScript Host Environment](https://doc.qt.io/qt-6/qtqml-javascript-hostenvironment.html)

**Status:** J0 selesai. Menunggu konfirmasi Anda sebelum J1.

---

## J1 — Sintaks JavaScript yang berlaku dalam QML

### Daftar isi

- J1.1 Expression dan statement
- J1.2 Titik koma dan ASI
- J1.3 Blok, komentar, dan identifier
- J1.4 Literal dan jebakan kurung kurawal
- J1.5 Urutan operator
- J1.6 Destructuring, rest, dan spread
- J1.7 Template literal dan terjemahan (TAMBAHAN)
- Latihan, cek pemahaman, jembatan ke J2

### Audit singkat sebelum memulai

Yang dibaca: entri «J1 — Sintaks» di Kurikulum Edisi Revisi.

| # | Lokasi | Temuan | Tindakan |
| --- | --- | --- | --- |
| 1 | Butir 6, literal object | Belum memperingatkan bahwa `{ aktif: true }` pada properti `var` dibaca sebagai blok | Dibahas di J1.4; layak ditambahkan ke kurikulum |
| 2 | Butir 8, spread object | Hasil uji: tidak didukung, begitu juga object rest | Pakai `Object.assign` |
| 3 | Contoh minimal | Akar `QtObject` (lihat temuan J0) | Memakai akar `Item` |
| 4 | Referensi | J1 tidak punya butir referensi | Ditambahkan di akhir |

### Tujuan dan contoh minimal

**Tujuan:** membaca seluruh bentuk sintaks dasar JavaScript yang lazim di kode QML. Tahap ini menyertai Fase 1.

```qml
import QtQuick

Item {
    function salah() {
        return
        { nilai: 1 }          // ASI: fungsi ini mengembalikan undefined
    }

    Component.onCompleted: {
        const hasil = (10 + 5) * 2
        const pesan = `Total: ${hasil}`
        const pengaturan = { aktif: true, volume: 80 }
        const { aktif, volume } = pengaturan
        const [a, ...sisa] = [1, 2, 3]
        console.log(pesan, aktif, volume, a, sisa, salah())
        Qt.quit()
    }
}
```

Keluarannya `Total: 30 true 80 1 [2,3] undefined` di Qt 6.4.2 dan 6.12.1 **\[uji\]**.

### J1.1 Expression dan statement

| Expression (menghasilkan nilai) | Statement (menjalankan tindakan) |
| --- | --- |
| `1 + 2` | `const x = 1` |
| `a > 0 ? "ya" : "tidak"` | `if (a > 0) { ... }` |
| `salah()` | `for (...) { ... }`, `return` |

`a = 1 + 2` adalah expression yang dipakai sebagai statement. Sebagai nilai properti, QML bahkan menerima statement `if`, dan menerima blok tanpa `return` (nilai expression terakhir yang dipakai) **\[uji\]**:

```qml
property string h: if (siang) "terang"; else "gelap"   // sah dan reaktif
property int i: { const x = 2; x * 3 }                  // 6
```

Keduanya sah, tetapi ternary dan `return` yang eksplisit lebih mudah dibaca.

### J1.2 Titik koma dan ASI

*Automatic semicolon insertion* (ASI) membuat titik koma opsional: mesin menyisipkannya sendiri di sebagian akhir baris. Ada dua jebakan.

**Jebakan 1: baris baru setelah `return`.** ASI menyisipkan titik koma tepat setelah `return`.

```javascript
function salah() {
    return
    { nilai: 1 }       // tidak pernah dipakai; hasil: undefined
}

function benar() {
    return {
        nilai: 1
    }
}
```

`qmllint` 6.12.1 menandainya sebagai «Unreachable code», sedangkan 6.4.2 diam **\[uji\]**.

**Jebakan 2: baris berawalan `[` atau `(`.** Di sini ASI tidak menyisipkan apa pun, sehingga baris itu menyambung ke baris sebelumnya.

```javascript
const salinan = daftar
[1, 2, 3].forEach(v => console.log(v))   // dibaca daftar[1, 2, 3].forEach(...)

const lain = salam                       // salam berisi "hai"
(function () {})()                       // dibaca salam(function () {})
```

Galatnya, bila masing-masing dibungkus `try` **\[uji\]**:

```text
TypeError: Cannot call method 'forEach' of undefined
TypeError: hai is not a function
```

Baris berawalan `+` juga menyambung: `let y = 1` lalu `+2` di baris berikutnya menghasilkan `y = 3` **\[uji\]**. Cara aman: akhiri statement dengan titik koma, atau beri titik koma di depan baris yang diawali `[` atau `(`.

Di bagian deklarasi QML, titik koma baru diperlukan bila dua properti ditulis sebaris: `width: 10; height: 20`.

### J1.3 Blok, komentar, dan identifier

`let` dan `const` dibatasi blok, `var` tidak **\[uji\]**:

```javascript
{ let dalam = 1; var luar = 2 }
console.log(typeof dalam, typeof luar)    // undefined number
```

Komentar memakai `//` atau `/* */`. Identifier peka huruf besar-kecil, jadi `Nama` dan `nama` berbeda.

Reserved word seperti `class`, `default`, dan `new` tidak boleh menjadi nama. Di berkas `.qml`, galat sintaks menggagalkan seluruh komponen saat dimuat **\[uji\]**:

```text
file:///.../cadangan.qml:4:15: Expected token `identifier'
```

Aturan tambahan dari QML: nama properti tidak boleh diawali huruf besar (`property int Nilai` ditolak) **\[uji\]**.

### J1.4 Literal dan jebakan kurung kurawal

| Literal | Contoh |
| --- | --- |
| Angka | `255`, `0xFF`, `0b101`, `0o17`, `1.5e3` |
| String | `"qt"`, `'qml'` |
| Template literal | Teks di antara tanda backtick, boleh berisi `${...}` dan baris baru |
| Boolean dan kosong | `true`, `false`, `null` |
| Array | `[1, 2]` |
| Object | `({ aktif: true })` |
| Regular expression | `/\d+/` |

**Jebakan terpenting J1.** Kurung kurawal di awal nilai properti dibaca sebagai blok, bukan object. Pada `{ aktif: true }`, `aktif:` menjadi label dan nilai bloknya `true`.

| Ditulis sebagai nilai `property var` | Hasil |
| --- | --- |
| `{ aktif: true }` | `true`, bertipe boolean |
| `({ aktif: true })` | Object |
| `{ aktif: true, volume: 80 }` | Komponen gagal dimuat |
| `{ "aktif": true, "volume": 80 }` | Object (kunci berkutip) |
| `{}` | `undefined` |
| `({})` | Object kosong |

Hasil ini sama di Qt 6.4.2 dan 6.12.1. `qmllint` 6.12.1 hanya menandai `{}` kosong dan tidak menandai `{ aktif: true }` **\[uji\]**. Aturan praktis: selalu bungkus object literal dengan tanda kurung.

Arrow function punya jebakan yang sama **\[uji\]**:

```javascript
[1, 2].map(x => { nilai: x })      // [undefined, undefined]
[1, 2].map(x => ({ nilai: x }))    // [{ nilai: 1 }, { nilai: 2 }]
```

### J1.5 Urutan operator

*Precedence* menentukan operator mana yang dikerjakan lebih dulu; *associativity* menentukan arah bila setingkat **\[uji\]**.

| Expression | Hasil | Sebab |
| --- | --- | --- |
| `2 + 3 * 4` | 14 | Perkalian lebih dulu |
| `10 - 4 - 3` | 3 | Dari kiri |
| `2 ** 3 ** 2` | 512 | Pangkat dari kanan |
| `-2 ** 2` | SyntaxError | Tulis `-(2 ** 2)` atau `(-2) ** 2` |
| `1 + 2 + '3'` | `"33"` | Dari kiri, lalu digabung sebagai string |
| `'1' + 2 + 3` | `"123"` | Begitu ada string, sisanya digabung |

Mencampur `??` dengan `||` atau `&&` tanpa tanda kurung juga SyntaxError **\[uji\]**.

### J1.6 Destructuring, rest, dan spread

```javascript
const { aktif: nyala, volume = 50 } = { aktif: true }     // nyala true, volume 50

let p = 1, q = 2
;[p, q] = [q, p]                                           // p 2, q 1

function jarak({ x, y }) { return Math.sqrt(x * x + y * y) }         // jarak({ x: 3, y: 4 }) = 5
function jumlah(...angka) { return angka.reduce((a, b) => a + b, 0) } // jumlah(1, 2, 3) = 6

const { width, height } = akar     // dari objek QML: salinan nilai, bukan binding
Math.max(...[3, 9, 2])             // 9
```

Destructuring dari `undefined` melempar TypeError **\[uji\]**.

| Bentuk | Didukung |
| --- | --- |
| Spread array dan argumen fungsi | Ya |
| Rest parameter, rest array `[a, ...sisa]` | Ya |
| Object rest `const { a, ...lain } = obj` | Tidak (SyntaxError) |
| Object spread `{ ...a }` | Tidak (SyntaxError) |

Tabel ini diuji di Qt 6.4.2 dan 6.12.1 **\[uji\]**. Penggantinya:

```javascript
const gabung = Object.assign({}, a, b)    // pengganti { ...a, ...b }

const lain = Object.assign({}, obj)       // pengganti object rest
delete lain.a
```

### J1.7 Template literal dan terjemahan (TAMBAHAN)

Template literal cocok untuk log dan teks yang tidak diterjemahkan. Untuk teks antarmuka, pakai string biasa dengan `arg()`:

```qml
property string a: qsTr("Halo %1").arg(nama)   // ikut diterjemahkan
property string b: qsTr(`Halo ${nama}`)        // dilewati lupdate
```

`lupdate` hanya mengumpulkan `Halo %1` dan memberi peringatan untuk baris kedua **\[uji\]**:

```text
Qt 6.4.2 : qsTr() cannot be used with template literals. Ignoring
Qt 6.12.1: qsTr() template strings with arguments are not supported for translation.
```

### Latihan dari kurikulum, dengan contoh jawaban

Tulis ekspresi tujuh operator tanpa tanda kurung, lalu beri tanda kurung yang menunjukkan urutan evaluasinya.

```javascript
2 + 3 * 4 - 6 / 3 > 10 && !false
(((2 + (3 * 4)) - (6 / 3)) > 10) && (!false)
```

Keduanya bernilai `true` **\[uji\]**.

### Terminologi esensial

| Istilah | Arti |
| --- | --- |
| Literal | Nilai yang ditulis langsung |
| Identifier | Nama variabel, fungsi, atau properti |
| Block | Kumpulan statement di dalam `{}` |
| ASI | Penyisipan titik koma otomatis |
| Destructuring | Mengambil nilai dari array atau object ke variabel |
| Spread | Mengembangkan elemen iterable |
| Template literal | String dengan interpolasi ekspresi |

### Kesalahan umum

- Mengandalkan ASI di baris yang diawali `(` atau `[`.
- Menamai variabel dengan reserved word.
- Menulis object literal tanpa tanda kurung pada binding atau arrow function.
- Memakai `{ ...a }`, yang tidak didukung.

### Cek pemahaman, dengan jawaban

1. **Mengapa `return`, baris baru, lalu `{ ... }` mengembalikan `undefined`?** ASI menyisipkan titik koma setelah `return`, sehingga fungsi keluar sebelum blok itu dibaca.
2. **Mengapa `property var a: { aktif: true }` bernilai `true`?** Kurung kurawalnya dibaca sebagai blok berlabel, dan nilai blok adalah expression terakhir.
3. **Mengapa `qsTr` dengan `${...}` tidak diterjemahkan?** `lupdate` membaca source tanpa menjalankannya, sedangkan isi `${...}` baru diketahui saat program berjalan.

### Jembatan ke J2

J2 membahas `var`, `let`, `const`, tipe data, dan konversi nilai. Hasil `"33"` dan `"123"` di J1.5 dijelaskan lebih dalam di sana.

### Referensi

- [JavaScript Expressions in QML Documents](https://doc.qt.io/qt-6/qtqml-javascript-expressions.html)
- [JavaScript Host Environment](https://doc.qt.io/qt-6/qtqml-javascript-hostenvironment.html)

**Status:** J1 selesai.

> - **[⬆️ Ke Atas](#)**
> - **[➡️ Selanjutnya][selanjutnya]**
> - **[📚 Kurikulum][kurikulum]**
> - **[🏠 Home][domain]**

[domain]: ../../../../README.md
[kurikulum]: ../../README.md
[selanjutnya]: ../bagian-2/README.md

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

