# J3 — Operator dan Ekspresi

Jalur Pendalaman JavaScript dalam QML · 1 Januari 2027

**Teruji** di sandbox pada Qt 6.4.2 (Ubuntu 24.04) dan Qt 6.12.1 (lewat PySide6)

<details>
  <summary>📃 Daftar Isi</summary>

## Daftar isi

- J3.1 Aritmetika dan penugasan
- J3.2 Perbandingan
- J3.3 Logika dan short-circuit
- J3.4 `??`, `?.`, dan ternary
- J3.5 Operator bit untuk flag Qt (TAMBAHAN)
- J3.6 Penugasan, efek samping, dan binding
- J3.7 Ekspresi binding dan dependency
- Latihan, cek pemahaman, jembatan ke J4

</details>

---


## Audit singkat sebelum memulai

Yang dibaca: entri «J3 — Operator dan ekspresi» di Kurikulum Edisi Revisi.

| # | Lokasi | Temuan | Tindakan |
| --- | --- | --- | --- |
| 1 | Butir 1, penugasan | Tidak disebut bahwa `+=` juga memutus binding | Dibahas di J3.6 |
| 2 | Butir 3, logika | Operator bit tidak disebut, padahal dipakai untuk flag Qt seperti alignment | Ditambahkan di J3.5 |
| 3 | Butir 4 | Penugasan logika (bentuk singkat `??` dan sejenisnya) tidak didukung engine | Diperingatkan di J3.4 |
| 4 | Butir 7, binding | Dependency ditentukan oleh properti yang benar-benar dibaca | Dibahas di J3.7 |

## Tujuan dan contoh minimal

**Tujuan:** memahami operasi untuk menghitung, membandingkan, menggabungkan, dan mengendalikan nilai. Tahap ini menyertai Fase 1.

```qml
import QtQuick

Item {
    property int lebar: 500
    property int tinggi: 300

    property bool lanskap: lebar > tinggi
    property string orientasi: lanskap ? "Lanskap" : "Potret"

    Component.onCompleted: {
        console.log(orientasi)   // Lanskap
        lebar = 200
        console.log(orientasi)   // Potret
        Qt.quit()
    }
}
```

Dua binding itu mengikuti perubahan `lebar` **\[uji\]**.

## J3.1 Aritmetika dan penugasan

```javascript
7 / 2                  // 3.5: tidak ada pembagian bulat
Math.floor(7 / 2)      // 3
Math.trunc(-7 / 2)     // -3
Math.floor(-7 / 2)     // -4
-7 % 3                 // -1: tanda mengikuti angka yang dibagi
((-1 % 5) + 5) % 5     // 4: indeks melingkar yang aman
2 ** -1                // 0.5

let i = 5
const x = i++          // x 5, i jadi 6
const y = ++i          // i jadi 7, y 7
```

Operator `+` menggabungkan string bila salah satu operand string, sedangkan `-` dan `*` selalu bekerja dengan angka:

```javascript
"3" + 4          // "34"
1 + 2 + "3"      // "33"
"5" - 2          // 3
"5" * "2"        // 10
true + 1         // 2
null + 1         // 1
undefined + 1    // NaN
```

**\[uji\]**

## J3.2 Perbandingan

`==` mengonversi tipe sebelum membandingkan; `===` tidak. Biasakan `===` dan `!==`.

```javascript
0 == ""               // true
0 === ""              // false
null == undefined     // true
null === undefined    // false
null == 0             // false
null >= 0             // true
undefined == 0        // false
[1] == [1]            // false: yang dibandingkan referensinya
({}) == ({})          // false
"10" < "9"            // true: dibandingkan per karakter
10 < "9"              // false: "9" diubah menjadi angka
```

**\[uji\]** Untuk membandingkan isi array sederhana, bandingkan elemen per elemen atau hasil `JSON.stringify`.

### Mengurutkan teks bergantung pada locale

`localeCompare` mengikuti `LANG` sistem tempat aplikasi berjalan **\[uji\]**:

| `LANG` | `"a".localeCompare("B")` | `["b","A","a","B"]` diurutkan |
| --- | --- | --- |
| `C` atau `C.UTF-8` | `31` (urutan kode karakter) | `ABab` |
| `en_US.UTF-8`, `id_ID.UTF-8` | `-1` (urutan bahasa) | `aAbB` |

Tanpa fungsi pembanding, `sort()` selalu menghasilkan `ABab`. Bila tes berjalan di CI dengan `LANG=C`, urutannya bisa berbeda dari komputer pengguna.

## J3.3 Logika dan short-circuit

`&&` berhenti pada nilai falsy pertama; `||` berhenti pada nilai truthy pertama. Keduanya mengembalikan salah satu operand, bukan boolean.

```javascript
function catat(nama, nilai) { console.log("dievaluasi:", nama); return nilai }

catat("a", false) && catat("b", true)   // hanya "a"
catat("c", true) || catat("d", false)   // hanya "c"

"a" && "b"        // "b"
0 || null         // null
!!"x"             // true
```

**\[uji\]**

Akibatnya, `&&` tidak menjamin hasilnya boolean. Dengan `property var info: ({})`:

```qml
property bool siap: info.siap                  // peringatan: Unable to assign [undefined] to bool
property bool lewatDan: info && info.siap      // peringatan yang sama
property bool aman: info.siap ?? false         // tanpa peringatan
```

**\[uji\]**

## J3.4 ??, ?., dan ternary

```javascript
const obj = null
obj?.nama ?? "tanpa nama"     // "tanpa nama"
```

Bentuk singkat penugasan `??=`, `||=`, dan `&&=` adalah SyntaxError di engine ini **\[uji\]**. Tulis lengkap, misalnya `x = x ?? 1`. Mencampur `??` dengan `||` atau `&&` wajib memakai tanda kurung (lihat J1).

Ternary `kondisi ? a : b` cocok untuk dua pilihan. Untuk tiga atau lebih, binding berbentuk blok dengan `return` lebih mudah dibaca daripada ternary bersarang.

## J3.5 Operator bit untuk flag Qt (TAMBAHAN)

Banyak pengaturan Qt berupa *flag* yang digabung dengan operator bit OR (`|`) dan diperiksa dengan AND (`&`):

```javascript
const f = Qt.AlignLeft | Qt.AlignVCenter   // 1 | 128 = 129
(f & Qt.AlignLeft) !== 0                    // true
(f & Qt.AlignRight) !== 0                   // false
```

```qml
Layout.alignment: Qt.AlignLeft | Qt.AlignVCenter
```

Salah ketik yang berbahaya adalah `||`: `Qt.AlignLeft || Qt.AlignVCenter` menghasilkan `1`, sehingga hanya rata kiri yang berlaku **\[uji\]**.

## J3.6 Penugasan, efek samping, dan binding

Penugasan apa pun memutus binding, termasuk bentuk gabungan:

```qml
property int dasar: 2
property int ganda: dasar * 2

Component.onCompleted: {
    ganda += 1          // ganda jadi 5, binding putus
    dasar = 10
    console.log(ganda)  // tetap 5
}
```

Ekspresi binding yang mengubah nilai memicu peringatan **\[uji\]**:

```qml
property int n: 0
property int m: { n = n + 1; return n }   // Binding loop detected for property "m"
```

Penugasan di dalam kondisi juga lolos tanpa galat: `if (a = 5)` mengisi `a` dengan 5 dan selalu benar. `qmllint` 6.12.1 memperingatkannya, sedangkan 6.4.2 diam **\[uji\]**.

## J3.7 Ekspresi binding dan dependency

Binding dihitung ulang hanya bila properti yang dibaca pada evaluasi terakhir berubah.

```qml
property bool pakaiA: true
property int a: 1
property int b: 10
property int hasil: {
    console.log("evaluasi, pakaiA =", pakaiA)
    return pakaiA ? a : b
}
```

| Perubahan | Dievaluasi ulang | Sebab |
| --- | --- | --- |
| `b = 20` | Tidak | `b` belum dibaca |
| `pakaiA = false` | Ya | `pakaiA` dibaca; sekarang `b` ikut dibaca |
| `a = 2` | Tidak | `a` tidak lagi dibaca |
| `b = 30` | Ya | `b` kini dependency |

**\[uji\]** Ini perilaku yang benar. Bila sebuah binding tidak ikut berubah, periksa apakah nilai yang Anda harapkan memang dibaca dan punya signal perubahan (lihat Modul 3.1 dan J6).

## Latihan dari kurikulum, dengan kunci

Tulis lima ekspresi dengan hasil mengejutkan, prediksi hasilnya, lalu verifikasi. Tutup dua kolom kanan sebelum menebak.

| Ekspresi | Hasil **\[uji\]** | Sebab |
| --- | --- | --- |
| `[] + {}` | `"[object Object]"` | Keduanya diubah menjadi string |
| `"5" - 2` | `3` | `-` selalu bekerja dengan angka |
| `1 + 2 + "3"` | `"33"` | Dikerjakan dari kiri |
| `null >= 0` | `true` | Perbandingan urutan mengubah `null` menjadi 0 |
| `[1, 2] + 1` | `"1,21"` | Array menjadi `"1,2"` lalu digabung |

## Terminologi esensial

| Istilah | Arti |
| --- | --- |
| Operand | Nilai yang dikenai operator |
| Short-circuit | Operand kanan tidak dievaluasi bila hasil sudah pasti |
| Ternary | Operator kondisi dengan tiga operand |
| Efek samping | Perubahan keadaan saat ekspresi dievaluasi |
| Flag | Nilai bit yang bisa digabung |
| Binding loop | Binding yang memicu dirinya sendiri |

## Kesalahan umum

- Mengharapkan `"3" + 4` menjadi `7`.
- Menulis `=` di dalam kondisi.
- Ekspresi binding yang mengubah state.
- Menulis `||` untuk menggabungkan flag.
- Mengisi properti `bool` dengan hasil `&&` yang bisa `undefined`.

## Cek pemahaman, dengan jawaban

1. **Mengapa `0 == ""` benar sedangkan `0 === ""` salah?** `==` mengubah `""` menjadi angka 0 lebih dulu, sedangkan `===` langsung gagal karena tipenya berbeda.
2. **Apa hasil `Qt.AlignLeft || Qt.AlignVCenter`?** `1`, karena `||` mengembalikan operand truthy pertama.
3. **Mengapa mengubah `b` tidak menghitung ulang `hasil` saat `pakaiA` bernilai `true`?** `b` tidak dibaca pada evaluasi terakhir, jadi belum menjadi dependency.

## Jembatan ke J4

J4 membahas kondisi dan perulangan, termasuk guard clause dan mengapa perulangan besar membekukan antarmuka.

**Status:** J3 selesai.

> - **[⬆️ Ke Atas](#)**
> - **[➡️ Selanjutnya][selanjutnya]**
> - **[⬅️ Sebelumnya][sebelumnya]**
> - **[📚 Kurikulum][kurikulum]**
> - **[🏠 Home][domain]**

[domain]: ../../../../../../README.md
[kurikulum]: ../../../../README.md
[sebelumnya]: ../bagian-2/README.md
[selanjutnya]: ../bagian-4/README.md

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

