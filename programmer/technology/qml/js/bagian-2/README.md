# J2 — Variabel, Tipe Data, dan Konversi Nilai

Jalur Pendalaman JavaScript dalam QML · 1 Januari 2027

**Teruji** di sandbox pada Qt 6.4.2 (Ubuntu 24.04) dan Qt 6.12.1 (lewat PySide6)

## Daftar isi

<details>
  <summary>📃 Daftar Isi</summary>

- J2.1 `var`, `let`, dan `const`
- J2.2 Tipe primitif, `typeof`, dan `instanceof`
- J2.3 Number
- J2.4 String
- J2.5 Truthy, falsy, dan nilai kosong dari QML
- J2.6 `null`, `undefined`, `??`, dan `?.`
- J2.7 Konversi eksplisit dan implisit
- J2.8 Menulis ke properti bertipe (pendahuluan J14)
- J2.9 Angka format Indonesia dan uang (TAMBAHAN)
- Latihan, cek pemahaman, jembatan ke J3

</details>

---

## Audit singkat sebelum memulai

Yang dibaca: entri «J2 — Variabel, tipe data, dan konversi nilai» di Kurikulum Edisi Revisi.

| # | Lokasi | Temuan | Tindakan |
| --- | --- | --- | --- |
| 1 | Butir 5, truthy/falsy | Tidak menyebut bahwa `url`, `date`, dan `list` yang kosong dari QML bernilai truthy | Dibahas di J2.5 |
| 2 | Butir 8, konversi ke properti | Dirujuk ke J14, padahal jebakan `NaN` dan `"false"` sudah mengenai pemula | Ringkasan di J2.8, rincian tetap di J14 |
| 3 | Butir 4, string | `replaceAll` dan `at` tidak tersedia, layak diperingatkan | Dibahas di J2.4 |
| 4 | Contoh minimal | Akar `QtObject` (lihat temuan J0) | Memakai akar `Item` |

## Tujuan dan contoh minimal

**Tujuan:** memahami bagaimana JavaScript menyimpan dan memperlakukan nilai saat bekerja dengan properti QML. Tahap ini menyertai Fase 1.

```qml
import QtQuick

Item {
    Component.onCompleted: {
        console.log(0.1 + 0.2 === 0.3, Math.abs(0.1 + 0.2 - 0.3) < 1e-9)
        console.log("5" * 2, "5" + 2, Number("abc"), parseInt("42px"))
        console.log(0 || 10, 0 ?? 10, null?.x, typeof null, typeof undefined)
        Qt.quit()
    }
}
```

Keluarannya **\[uji\]**:

```text
false true
10 52 NaN 42
10 0 undefined object undefined
```

## J2.1 var, let, dan const

| Kata kunci | Scope | Dibaca sebelum deklarasi | Ditugaskan ulang |
| --- | --- | --- | --- |
| `var` | Fungsi | `undefined` | Boleh |
| `let` | Blok | `ReferenceError` | Boleh |
| `const` | Blok | `ReferenceError` | `TypeError` |

Tiap baris berikut diuji terpisah **\[uji\]**:

```javascript
console.log(a); var a = 1          // undefined (hoisting)
b; let b = 2                       // ReferenceError: b is not defined (temporal dead zone)
const c = 1; c = 2                 // TypeError (pesannya kosong)
const o = { n: 1 }; o.n = 2        // boleh: isi object berubah
const beku = Object.freeze({ n: 1 }); beku.n = 2   // diabaikan tanpa galat, tetap 1
```

Engine juga memberi peringatan kompilasi `Variable "a" is used before its declaration` **\[uji\]**. Biasakan `const`, pakai `let` bila nilainya memang berubah.

Di badan objek QML, `let` dan `const` tidak boleh ditulis. `Item { let x = 1 }` ditolak dengan galat sintaks **\[uji\]**; yang dipakai di sana adalah `property` atau `readonly property`.

## J2.2 Tipe primitif, typeof, dan instanceof

| Ekspresi | Hasil **\[uji\]** |
| --- | --- |
| `typeof 1` | `"number"` |
| `typeof "a"` | `"string"` |
| `typeof true` | `"boolean"` |
| `typeof undefined` | `"undefined"` |
| `typeof null` | `"object"` (anomali bahasa) |
| `typeof Symbol("s")` | `"symbol"` |
| `typeof []`, `typeof {}` | `"object"` |
| `typeof function(){}` | `"function"` |
| `typeof BigInt` | `"undefined"`: BigInt tidak ada |

`instanceof` memeriksa jenis object, termasuk tipe QML. Dengan `id: akar` pada sebuah `Item`, `akar instanceof Item` dan `akar instanceof QtObject` bernilai `true`. `[] instanceof Array` juga `true`, tetapi `"a" instanceof String` bernilai `false` **\[uji\]**.

## J2.3 Number

Bilangan bulat dan pecahan memakai satu tipe floating-point.

```javascript
0.1 + 0.2                      // 0.30000000000000004
(1.005).toFixed(2)             // "1.00", bukan "1.01"
Math.round(2.5)                // 3
Math.round(-2.5)               // -2
Math.trunc(-2.7)               // -2
Math.floor(-2.7)               // -3
1 / 0                          // Infinity
0 / 0                          // NaN
NaN === NaN                    // false
isNaN("abc")                   // true  (mengonversi dulu)
Number.isNaN("abc")            // false (tanpa konversi)
Number.isInteger(5.0)          // true
Number.isFinite("5")           // false
9007199254740992 + 1           // 9007199254740992: di atas batas aman
```

Semua hasil di atas **\[uji\]**. Bandingkan pecahan dengan toleransi, misalnya `Math.abs(x - y) < 1e-9`, dan periksa `NaN` dengan `Number.isNaN`.

## J2.4 String

```javascript
const t = "  Qt Quick, Qt QML  ".trim()   // "Qt Quick, Qt QML"
t.length                 // 16
t[0]                     // "Q"
t.includes("Quick")      // true
t.startsWith("Qt")       // true
t.endsWith("QML")        // true
t.indexOf("Qt", 1)       // 10
t.slice(-3)              // "QML"
t.substring(3, 8)        // "Quick"
t.split(", ").length      // 2
t.toUpperCase()          // "QT QUICK, QT QML"
t.replace("Qt", "QT")    // hanya yang pertama: "QT Quick, Qt QML"
t.replace(/Qt/g, "QT")   // semua: "QT Quick, QT QML"
"😀".length              // 2
```

`replaceAll` dan `at` tidak tersedia di kedua versi: pemanggilannya melempar `TypeError ... is not a function` **\[uji\]**. Pakai `replace` dengan flag `g` atau `split(...).join(...)`.

## J2.5 Truthy, falsy, dan nilai kosong dari QML

Nilai falsy hanya `false`, `0`, `""`, `null`, `undefined`, dan `NaN`. String `"0"` dan `"false"`, array kosong, serta object kosong semuanya truthy.

Jebakan khas QML: beberapa properti yang tampak kosong tetap truthy **\[uji\]**.

| Properti tanpa nilai awal | `Boolean()` | Cara memeriksa yang benar |
| --- | --- | --- |
| `property url alamat` | `true` | `alamat.toString() === ""` |
| `property date tanggal` | `true` | `isNaN(tanggal.getTime())` |
| `property list<int> angka` | `true` | `angka.length === 0` |
| `property point titik` | `true` | Periksa `titik.x` dan `titik.y` |
| `property var apa` | `false` | `apa === undefined` |
| `property string nama` | `false` | `nama === ""` |

`list<int>` juga bukan Array JavaScript: `Array.isArray(angka)` bernilai `false` **\[uji\]**.

## J2.6 null, undefined, ??, dan ?.

`null` berarti sengaja kosong; `undefined` berarti belum ada nilai. `??` memberi nilai bawaan hanya untuk kedua nilai itu, sedangkan `||` memberi nilai bawaan untuk semua nilai falsy.

```javascript
0 || 10            // 10
0 ?? 10            // 0
"" || "x"          // "x"
"" ?? "x"          // ""

const cfg = null
cfg?.a             // undefined
cfg?.["a"]         // undefined
cfg?.fungsi?.()    // undefined
```

**\[uji\]**

## J2.7 Konversi eksplisit dan implisit

### Eksplisit

| Ekspresi | Hasil **\[uji\]** |
| --- | --- |
| `Number("")`, `Number("  ")` | `0` |
| `Number("12px")` | `NaN` |
| `Number("12,5")` | `NaN` |
| `Number("0x10")` | `16` |
| `Number("1e3")` | `1000` |
| `Number(null)` | `0` |
| `Number(undefined)` | `NaN` |
| `parseInt("")` | `NaN` |
| `parseInt("12.9px", 10)` | `12` |
| `parseFloat("12.9px")` | `12.9` |
| `String(null)` | `"null"` |
| `String({})` | `"[object Object]"` |

### Implisit

```javascript
"5" * 2              // 10
"5" + 2              // "52"
"5" == 5             // true
0 == ""              // true
"0" == false         // true
null == undefined    // true
"10" < "9"           // true: string dibandingkan per karakter
10 < 9               // false
```

**\[uji\]** Pakai `===` dan lakukan konversi secara eksplisit.

### Nilai QML yang bukan string

```javascript
// property url alamat: "file:///tmp/a.txt"
alamat === "file:///tmp/a.txt"              // false: url bukan string
alamat.toString() === "file:///tmp/a.txt"   // true

// property color warna: "red"
warna == "red"                  // false
warna == "#ff0000"              // true
Qt.colorEqual(warna, "red")     // true
```

**\[uji\]**

## J2.8 Menulis ke properti bertipe (pendahuluan J14)

| Penugasan dari JavaScript | Hasil **\[uji\]** |
| --- | --- |
| `int` diberi `3.7` | `3`: dipotong, bukan dibulatkan |
| `int` diberi `-2.5` | `-2` |
| `int` diberi `"12"` | `12` |
| `int` diberi `"abc"`, `undefined`, atau `null` | Galat `Cannot assign ... to int` |
| `int` diberi `NaN` | Tanpa galat: `-2147483648` (6.4.2) atau `0` (6.12.1) |
| `real` diberi `"1.5"` | `1.5` |
| `string` diberi `5` | `"5"` |
| `string` diberi `null` | `""` |
| `string` diberi `undefined` | Galat |
| `bool` diberi `"false"` | `true` |
| `bool` diberi `0` | `false` |
| `bool` diberi `undefined` | Galat |

Binding mengonversi serupa: dengan `sumber` bernilai 7, `property int a: sumber / 2` menjadi `3`. `property int c: Number("abc")` menjadi `0`, dan `property bool d: "fal" + "se"` menjadi `true` **\[uji\]**.

Aturan praktis: validasi dulu, baru tulis ke properti. Bila ingin dibulatkan, panggil `Math.round` sendiri.

## J2.9 Angka format Indonesia dan uang (TAMBAHAN)

`Number("12,5")` menghasilkan `NaN`. Untuk input pengguna berformat Indonesia, pakai konversi locale dari Qt:

```qml
function keAngkaLokal(teks) {
    const bersih = String(teks).trim()
    if (bersih === "") return null
    try { return Number.fromLocaleString(Qt.locale("id_ID"), bersih) }
    catch (e) { return null }
}
```

| Input | Hasil **\[uji\]** |
| --- | --- |
| `"12"` | `12` |
| `"12,5"` | `12.5` |
| `"1.234,5"` | `1234.5` |
| `"12.5"`, `"1.2.3"`, `"12px"`, `""` | `null` |

Pemeriksaan string kosong diperlukan: tanpa itu, `""` menjadi `NaN` tanpa galat **\[uji\]**.

Untuk menampilkan:

```javascript
const id = Qt.locale("id_ID")
;(1234.5).toLocaleString(id, "f", 2)     // "1.234,50"
;(15000).toLocaleCurrencyString(id)      // "Rp15.000,00" (6.4.2), "Rp15.000" (6.12.1)
```

Hasil format bergantung pada versi Qt, jadi jangan membandingkan teksnya secara harfiah di tes.

Simpan uang sebagai bilangan bulat satuan terkecil, lalu bagi hanya saat ditampilkan:

```javascript
const sen = 1999 * 3       // 5997
;(sen / 100).toFixed(2)    // "59.97"
```

## Latihan dari kurikulum, dengan kunci

Buat tabel nilai → truthy atau falsy untuk sepuluh nilai, lalu verifikasi dengan `Boolean()`.

| Nilai | `Boolean()` **\[uji\]** |
| --- | --- |
| `false` | `false` |
| `0` | `false` |
| `""` | `false` |
| `null` | `false` |
| `undefined` | `false` |
| `NaN` | `false` |
| `"0"` | `true` |
| `"false"` | `true` |
| `[]` | `true` |
| `{}` | `true` |

**Tantangan tambahan:** buat fungsi yang menerima teks dan mengembalikan number valid atau `null`.

```javascript
function keAngka(teks) {
    const bersih = String(teks).trim()
    if (bersih === "") return null
    const n = Number(bersih)
    return Number.isFinite(n) ? n : null
}
```

Hasilnya: `"12"` → 12, `"12.5"` → 12.5, `"1e3"` → 1000, `"0x10"` → 16; sedangkan `"12px"`, `""`, `" "`, dan `"Infinity"` → `null` **\[uji\]**.

## Terminologi esensial

| Istilah | Arti |
| --- | --- |
| Hoisting | Deklarasi `var` diangkat ke awal fungsi |
| Temporal dead zone | Rentang sebelum deklarasi `let` atau `const`, saat namanya belum boleh dibaca |
| Primitif | Nilai dasar yang bukan object |
| Koersi | Konversi tipe secara otomatis |
| Truthy, falsy | Dianggap `true` atau `false` di dalam kondisi |
| Value type | Nilai Qt seperti `url`, `color`, dan `point` |

## Kesalahan umum

- Memakai `||` untuk nilai bawaan padahal `0` atau string kosong valid.
- Membandingkan pecahan dengan `===`.
- Mengira `const` membuat isi object tidak bisa berubah.
- Menulis `if (alamat)` untuk memeriksa URL kosong.
- Menulis hasil `Number(...)` ke properti `int` tanpa memeriksa `NaN`.

## Cek pemahaman, dengan jawaban

1. **Apa bedanya `x || 10` dan `x ?? 10` bila `x` bernilai `0`?** Yang pertama menghasilkan `10`, yang kedua `0`.
2. **Mengapa `if (alamat)` tidak menyaring URL kosong?** `url` adalah value type QML yang selalu truthy. Periksa `alamat.toString()`.
3. **Berapa nilai properti `int` setelah diberi `3.7`?** `3`, karena pecahannya dipotong.

## Jembatan ke J3

J3 membahas operator dan ekspresi, termasuk `+` pada string, `===`, dan short-circuit yang sudah disentuh di J2.7.

## Referensi

- [Data type conversion between QML and C++](https://doc.qt.io/qt-6/qtqml-cppintegration-data.html)
- [JavaScript objects and functions](https://doc.qt.io/qt-6/qtqml-javascript-functionlist.html)

**Status:** J2 selesai.

> - **[⬆️ Ke Atas](#)**
> - **[➡️ Selanjutnya][selanjutnya]**
> - **[⬅️ Sebelumnya][sebelumnya]**
> - **[📚 Kurikulum][kurikulum]**
> - **[🏠 Home][domain]**

[domain]: ../../../../../../README.md
[kurikulum]: ../../../../README.md
[sebelumnya]: ../bagian-1/README.md
[selanjutnya]: ../bagian-3/README.md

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

