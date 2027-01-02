# J6 — Array dan Manipulasi Koleksi

Jalur Pendalaman JavaScript dalam QML · 1 Januari 2027 · tahap sebelumnya ada di [dokumen J5](https://claude.ai/artifact/MBw7fX6rMPtP4h85qrxVML).

**\[uji\]** berarti saya jalankan di sandbox pada Qt 6.4.2 (Ubuntu 24.04) dan Qt 6.12.1 (lewat PySide6); hasilnya sama kecuali disebut lain.

## Daftar isi

<details>
  <summary>📃 Daftar Isi</summary>

- J6.1 Membuat dan mengakses array
- J6.2 Mengubah atau membuat baru
- J6.3 Mencari, mengiterasi, dan mentransformasi
- J6.4 `list<T>` dan data dari C++
- J6.5 Notifikasi perubahan
- J6.6 Array atau ListModel untuk tampilan (TAMBAHAN)
- Latihan, cek pemahaman, jembatan ke J7

</details>

---

## Audit singkat sebelum memulai

Yang dibaca: entri «J6 — Array dan manipulasi koleksi» di Kurikulum Edisi Revisi.

| # | Lokasi | Temuan | Tindakan |
| --- | --- | --- | --- |
| 1 | Butir 7, notifikasi | «Menugaskan ulang» harus berupa array baru: `daftar = daftar` hanya bekerja di 6.4.2 | J6.5 |
| 2 | Butir 7, `list<T>` | `list<int>` dan `list<string>` memberi notifikasi walau diubah di tempat | J6.5 |
| 3 | Butir 3 dan 4 | Beberapa metode modern tidak tersedia | J6.3 |
| 4 | Butir 7, tampilan | Belum disebut bahwa array baru membuat ulang semua delegate | J6.6 |
| 5 | Referensi | J6 tidak punya butir referensi | Ditambahkan di akhir |

## Tujuan dan contoh minimal

**Tujuan:** memproses daftar data untuk model, menu, konfigurasi, dan informasi UI.

```qml
import QtQuick

Item {
    property var aplikasi: [
        { nama: "Terminal", berjalan: true },
        { nama: "Editor", berjalan: false },
        { nama: "Browser", berjalan: true }
    ]

    property var berjalan: aplikasi.filter(a => a.berjalan).map(a => a.nama)

    function tambah(a) {
        aplikasi = aplikasi.concat([a])      // tugaskan ulang agar binding ter-update
    }

    Component.onCompleted: {
        console.log(berjalan.join(","))      // Terminal,Browser
        tambah({ nama: "Kalender", berjalan: true })
        console.log(berjalan.join(","))      // Terminal,Browser,Kalender
        Qt.quit()
    }
}
```

**\[uji\]**

## J6.1 Membuat dan mengakses array

Indeks mulai dari 0. Indeks di luar batas, termasuk negatif, menghasilkan `undefined`.

```javascript
const b = [1, 2, 3, 4]
b[0]                 // 1
b[-1]                // undefined
b[b.length - 1]      // 4

const kuadrat = Array.from({ length: 3 }, (_, i) => i * i)   // [0, 1, 4]
```

Dua jebakan **\[uji\]**:

```javascript
const x = [1, 2]
delete x[0]          // length tetap 2, indeks 0 berlubang

const y = [1, 2, 3]
y.length = 1         // y menjadi [1]: dipotong di tempat
```

## J6.2 Mengubah atau membuat baru

| Mengubah array asli | Membuat hasil baru |
| --- | --- |
| `push`, `pop`, `shift`, `unshift` | `slice`, `concat`, `[...a]` |
| `splice` | `map`, `filter` |
| `sort`, `reverse` | `reduce` (satu nilai hasil) |

```javascript
const a = [1, 2, 3, 4]
const dibuang = a.splice(1, 2)            // a jadi [1, 4], dibuang [2, 3]

const c = [1, 2, 3]
const d = c.sort((x, y) => y - x)         // c jadi [3, 2, 1], dan d adalah c itu sendiri

const e = [1].concat([2], [[3]])          // [1, 2, [3]]: hanya satu tingkat yang dibuka
```

**\[uji\]**

## J6.3 Mencari, mengiterasi, dan mentransformasi

### Mencari dan memeriksa

| Ekspresi | Hasil **\[uji\]** |
| --- | --- |
| `[NaN].includes(NaN)` | `true` |
| `[NaN].indexOf(NaN)` | `-1` |
| `[{ n: 1 }].includes({ n: 1 })` | `false`: object dibandingkan referensinya |
| `[{ n: 1 }].some(x => x.n === 1)` | `true` |
| `[1, 2, 3].find(x => x > 1)` | `2` |
| `[1, 2, 3].findIndex(x => x > 5)` | `-1` |
| `[1, 2, 3].every(x => x > 0)` | `true` |

Untuk iterasi, pakai `for...of` bila butuh `break`, atau `forEach` untuk menjalankan aksi pada tiap elemen (lihat J4).

### Mengurutkan

```javascript
const sebagaiTeks = [10, 9, 1].sort()                    // [1, 10, 9]
const sebagaiAngka = [10, 9, 1].sort((a, b) => a - b)    // [1, 9, 10]
```

Untuk teks, pakai `(a, b) => a.localeCompare(b)`; hasilnya mengikuti locale sistem (J3).

### Menjumlah, menghapus duplikat, mengelompokkan

```javascript
const total = [1, 2, 3].reduce((t, x) => t + x, 0)       // 6
const unik = [...new Set([1, 1, 2, 3, 3])]               // [1, 2, 3]
const grup = ["apel", "anggur", "pisang"].reduce((g, s) => {
    (g[s[0]] = g[s[0]] || []).push(s)
    return g
}, {})                                                   // { a: [...], p: ["pisang"] }
```

Selalu beri nilai awal pada `reduce`: tanpa nilai awal, array kosong melempar `TypeError` **\[uji\]**.

### Metode yang tidak tersedia

| Tidak ada **\[uji\]** | Pengganti |
| --- | --- |
| `a.flat()` | `[].concat(...a)` (satu tingkat) |
| `a.flatMap(f)` | `[].concat(...a.map(f))` |
| `a.findLast(f)` | `a.slice().reverse().find(f)` |
| `a.toSorted(f)` | `a.slice().sort(f)` |
| `a.at(-1)` | `a[a.length - 1]` |
| `Object.groupBy` | `reduce` seperti contoh di atas |

## J6.4 list\<T> dan data dari C++

`property list<int>` bukan Array JavaScript: `Array.isArray` bernilai `false`. Method seperti `push`, `sort`, `splice`, dan `map` tetap berjalan, dan hasil `map` adalah Array asli **\[uji\]**.

| Asal data | `Array.isArray` **\[uji\]** |
| --- | --- |
| `Q_PROPERTY` bertipe `QVariantList`, `QStringList`, `QList<int>` (C++, 6.4.2) | `false` |
| Nilai balik `Q_INVOKABLE` bertipe `QVariantList` (C++, 6.4.2) | `true` |
| Property `QVariantList`, `QStringList` dari PySide6 (6.12.1) | `false` |
| Nilai balik `Slot` bertipe `QVariantList` dari PySide6 (6.12.1) | `false` |

Jangan bergantung pada `Array.isArray` untuk data dari luar. Bila butuh array asli, pakai `Array.from(x)` (diuji pada data dari C++).

## J6.5 Notifikasi perubahan

Binding pada properti `var` dihitung ulang bila properti itu diberi nilai baru. `push` mengubah isi array yang sama, sehingga tidak ada notifikasi.

```qml
property var daftar: ["a"]
property string tampil: daftar.join(",")
```

Dijalankan berurutan **\[uji\]**:

| Tindakan | `tampil` di 6.4.2 | `tampil` di 6.12.1 |
| --- | --- | --- |
| `daftar.push("b")` | `"a"` | `"a"` |
| `daftar = daftar` | `"a,b"` | `"a"` |
| `daftar.push("c"); daftarChanged()` | `"a,b,c"` | `"a,b,c"` |
| `daftar = daftar.concat("d")` | `"a,b,c,d"` | `"a,b,c,d"` |
| `daftar = [...daftar, "e"]` | `"a,b,c,d,e"` | `"a,b,c,d,e"` |

Pola yang aman di kedua versi **\[uji\]**:

```javascript
daftar = daftar.concat(x)                                 // tambah
daftar = daftar.filter((v, i) => i !== indeks)            // hapus
daftar = daftar.map((v, i) => i === indeks ? baru : v)    // ubah
```

Properti `list<int>` dan `list<string>` berbeda: `push`, penugasan lewat indeks, `sort`, dan `splice` pada `list<int>`, serta `push` pada `list<string>`, langsung memperbarui binding **\[uji\]**.

## J6.6 Array atau ListModel untuk tampilan (TAMBAHAN)

Dengan `Repeater` yang memakai array `var` sebagai model **\[uji\]**:

- `daftar.push(...)` tidak mengubah jumlah delegate.
- Menugaskan array baru menghancurkan semua delegate lama dan membuatnya ulang (3 dihapus, 5 dibuat), sehingga state di dalam delegate ikut hilang.
- `ListModel.append` hanya membuat satu delegate baru.

Array `var` cocok untuk daftar kecil atau jarang berubah. Untuk daftar yang berubah sedikit demi sedikit, pakai `ListModel` atau model C++.

## Latihan dari kurikulum, dengan kunci

Dari array objek aplikasi, hasilkan daftar nama yang berjalan, urut abjad, tanpa mengubah array asal.

```javascript
const nama = aplikasi
    .filter(a => a.berjalan)
    .map(a => a.nama)
    .sort((a, b) => a.localeCompare(b))
```

`filter` dan `map` membuat array baru, sehingga `sort` tidak menyentuh asalnya. Setelah `Kalender` ditambahkan, hasilnya `Browser, Kalender, Terminal`, sedangkan `aplikasi` tetap berurutan Terminal, Editor, Browser, Kalender **\[uji\]**.

## Terminologi esensial

| Istilah | Arti |
| --- | --- |
| Mutating | Mengubah array aslinya |
| Non-mutating | Membuat hasil baru, asal tetap |
| Array-like | Punya indeks dan `length`, tetapi bukan Array |
| Delegate | Objek tampilan yang dibuat untuk tiap item model |

## Kesalahan umum

- `push` pada properti `var` lalu menunggu UI berubah.
- Mengandalkan `daftar = daftar` untuk memicu pembaruan.
- `sort()` angka tanpa fungsi pembanding.
- Lupa bahwa `sort` dan `reverse` mengubah array asli.
- Menganggap data dari C++ pasti Array.

## Cek pemahaman, dengan jawaban

1. **Mengapa `daftar.push(x)` tidak memperbarui tampilan yang terikat pada `daftar`?** Properti `daftar` tidak diberi nilai baru; hanya isi array yang sama yang berubah, sehingga signal `daftarChanged` tidak dipancarkan.
2. **Bagaimana menambah satu item agar UI ikut berubah?** `daftar = daftar.concat(x)`.
3. **Apa yang terjadi pada delegate `Repeater` saat array baru ditugaskan?** Semuanya dibuat ulang.

## Jembatan ke J7

J7 membahas object dan JSON. Object di properti `var` punya masalah notifikasi yang serupa dengan array.

## Referensi

- [JavaScript objects and functions](https://doc.qt.io/qt-6/qtqml-javascript-functionlist.html)
- [Data type conversion between QML and C++](https://doc.qt.io/qt-6/qtqml-cppintegration-data.html)

**Status:** J6 selesai.

> - **[⬆️ Ke Atas](#)**
> - **[➡️ Selanjutnya][selanjutnya]**
> - **[⬅️ Sebelumnya][sebelumnya]**
> - **[📚 Kurikulum][kurikulum]**
> - **[🏠 Home][domain]**

[domain]: ../../../../../../README.md
[kurikulum]: ../../../../README.md
[sebelumnya]: ../bagian-5/README.md
[selanjutnya]: ../bagian-7/README.md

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

