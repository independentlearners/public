# J5 — Fungsi, Anotasi Tipe, dan this

Jalur Pendalaman JavaScript dalam QML · 1 Januari 2027 · tahap sebelumnya ada di [dokumen J4](https://claude.ai/artifact/QafNYELVV6oDaWDrHVrMdS).

**\[uji\]** berarti saya jalankan di sandbox pada Qt 6.4.2 (Ubuntu 24.04) dan Qt 6.12.1 (lewat PySide6). Bila hasilnya berbeda, kedua versi disebut.

## Daftar isi

<details>
  <summary>📃 Daftar Isi</summary>

- J5.1 Bentuk fungsi, parameter, dan `return`
- J5.2 Fungsi murni, callback, dan higher-order
- J5.3 Anotasi tipe
- J5.4 `this`
- J5.5 Memanggil fungsi QML dari C++
- Latihan, cek pemahaman, jembatan ke J6

</details>

---

## Audit singkat sebelum memulai

Yang dibaca: entri «J5 — Fungsi JavaScript, anotasi tipe, dan this» di Kurikulum Edisi Revisi.

| # | Lokasi | Temuan | Tindakan |
| --- | --- | --- | --- |
| 1 | Contoh minimal | `Item` tanpa ukuran membuat `MouseArea` 0×0 sehingga klik tidak ditangkap | Ditambah `width` dan `height` |
| 2 | Butir 5, anotasi tipe | «Ditegakkan» berarti nilai dikonversi diam-diam, bukan ditolak | J5.3 |
| 3 | Butir 6, `this` | Di callback biasa, `this` bukan `undefined` melainkan global object | J5.4 |
| 4 | Butir 7, C++ | Fungsi QML juga terdaftar di meta-object dan bisa dipanggil dari C++ | J5.5 |
| 5 | Latihan | `qmllint` tidak memberi peringatan untuk argumen bertipe salah | Dicatat di kunci latihan |
| 6 | Referensi | J5 tidak punya butir referensi | Ditambahkan di akhir |

## Tujuan dan contoh minimal

**Tujuan:** memahami fungsi sebagai unit utama logika dan komunikasi antarbagian kode.

```qml
import QtQuick

Item {
    id: root
    width: 200; height: 120          // tanpa ukuran, MouseArea berukuran 0×0
    property int volume: 50

    function setVolume(value: int): void {
        volume = Math.max(0, Math.min(value, 100))
    }

    MouseArea {
        anchors.fill: parent
        onClicked: (mouse) => root.setVolume(volume + 10)
    }

    Component.onCompleted: setVolume(75)
}
```

Dengan ukuran, satu klik menaikkan volume dari 75 ke 85. Tanpa `width` dan `height`, jendela dan `MouseArea` berukuran 0×0 dan klik tidak melakukan apa-apa (diuji di Qt 6.4.2 pada layar virtual tanpa window manager) **\[uji\]**.

## J5.1 Bentuk fungsi, parameter, dan return

```javascript
function luas(p, l) { return p * l }             // deklarasi
const kali = function (a, b) { return a * b }    // ekspresi fungsi
const ganda = x => x * 2                         // arrow function

function bawaan(a, b = 1) { return a + b }       // bawaan(1) → 2
function sisa(pertama, ...lain) { return pertama + "|" + lain.join(",") }   // sisa(1, 2, 3) → "1|2,3"
```

Fungsi tanpa `return` mengembalikan `undefined`. Di dalam objek QML ada dua batasan **\[uji\]**:

- Tidak ada overloading. Dua `function f` dalam satu objek ditolak dengan «Duplicate method name».
- Nama fungsi tidak boleh diawali huruf besar.

## J5.2 Fungsi murni, callback, dan higher-order

*Fungsi murni* hanya bergantung pada inputnya dan tidak mengubah apa pun, sehingga mudah diuji. Fungsi yang membaca properti, `Date.now()`, atau `Math.random()` tidak murni.

*Callback* adalah fungsi yang diberikan ke fungsi lain; *higher-order* menerima atau mengembalikan fungsi.

```qml
function berdasarkan(kunci) {                 // mengembalikan fungsi pembanding
    return (a, b) => a[kunci].localeCompare(b[kunci])
}
function catat(pesan) { console.log(pesan) }

Component.onCompleted: {
    const apps = [{ nama: "terminal" }, { nama: "Editor" }, { nama: "browser" }]
    const urut = apps.slice().sort(berdasarkan("nama"))   // salinan, asli tetap
    console.log(urut.map(x => x.nama).join(", "))         // browser, Editor, terminal
    Qt.callLater(catat, "dipanggil belakangan")           // callback dengan argumen
}
```

**\[uji\]** Urutan `localeCompare` mengikuti locale sistem (lihat J3).

Fungsi yang dipanggil dari binding juga dilacak dependency-nya. Dengan `property int dariBinding: kuadratA()`, di mana `kuadratA()` mengembalikan `a * a`, mengubah `a` dari 2 ke 5 memperbarui nilainya dari 4 ke 25 **\[uji\]**.

## J5.3 Anotasi tipe

```qml
function tambah(a: int, b: int): int { return a + b }
```

Sejak Qt 6.7 anotasi ditegakkan saat fungsi dipanggil **\[dokumentasi\]**. Yang terjadi adalah konversi, bukan penolakan **\[uji\]**:

| Panggilan | Qt 6.4.2 | Qt 6.12.1 |
| --- | --- | --- |
| `tambah(2, 3)` | `5` | `5` |
| `tambah("2", "3")` | `"23"` | `5` |
| `tambah(2.7, 1)` | `3.7` | `3` |
| `tambah("abc", 1)` | `"abc1"` | `1` |
| `tambah(undefined, 1)` | `NaN` | `1` |
| Parameter `bool` diberi `"false"` | tetap string `"false"` | `true` |
| Return `int` berisi `"12abc"` | `"12abc"` | `0` |
| Parameter `Item` diberi `QtObject` | objek diteruskan apa adanya | `null` |

Jadi di versi baru, masukan yang salah tidak menimbulkan galat, tetapi menjadi `0`, `true`, atau `null`. Validasi masukan dari luar tetap tugas Anda (J4).

Dua batasan lain **\[uji\]**:

- Parameter bawaan tidak boleh diberi anotasi: `function f(a: int, b: int = 1)` gagal dimuat di kedua versi.
- `pragma FunctionSignatureBehavior: Ignored` mengembalikan perilaku lama di 6.12.1 (`tambah("2", "3")` menjadi `"23"`), tetapi di 6.4.2 berkasnya gagal dimuat dengan «Unknown pragma».

## J5.4 this

| Tempat | `this` merujuk ke **\[uji\]** |
| --- | --- |
| Binding, signal handler, fungsi QML | Objek pemiliknya |
| Arrow function di dalamnya | Sama dengan fungsi luarnya |
| `function` biasa sebagai callback (`forEach`, `Qt.callLater`) | Global object |
| Fungsi yang disimpan ke variabel lalu dipanggil | Global object |
| `fn.call(lain)` | `lain` |
| Fungsi di berkas `.js` | Sebuah object yang bukan objek QML pemanggil |

Membaca properti lewat namanya tetap berhasil di fungsi yang sudah dilepas ke variabel, karena pencarian nama mengikuti tempat fungsi ditulis, bukan `this`. Aturan praktis: rujuk objek lewat `id`, jangan `this`.

## J5.5 Memanggil fungsi QML dari C++

Fungsi QML terdaftar di sistem meta-object. Anotasi menentukan tanda tangannya:

```qml
function setVolume(value: int): void { ... }   // terdaftar sebagai setVolume(int)
function sapa(nama) { ... }                    // terdaftar sebagai sapa(QVariant)
```

```cpp
QVariant hasil;
QMetaObject::invokeMethod(obj, "sapa", Q_RETURN_ARG(QVariant, hasil), Q_ARG(QVariant, "C++"));
QMetaObject::invokeMethod(obj, "setVolume", Q_ARG(int, 80));        // berhasil
QMetaObject::invokeMethod(obj, "setVolume", Q_ARG(QVariant, 90));   // gagal: No such method
```

Menambahkan anotasi pada fungsi lama bisa memutus pemanggil C++ yang mengirim `QVariant`. Diuji dari C++ di 6.4.2 dan lewat PySide6 di 6.12.1 **\[uji\]**. Integrasi C++ dibahas di J16 dan Fase 10.

## Latihan dari kurikulum, dengan kunci

Tulis tiga fungsi murni dengan anotasi tipe, jalankan `qmllint`, lalu panggil dengan tipe yang salah.

```qml
function luas(p: real, l: real): real { return p * l }
function sapa(nama: string): string { return `Halo ${nama}` }
function genap(n: int): bool { return n % 2 === 0 }
```

| Panggilan salah tipe | Qt 6.4.2 | Qt 6.12.1 |
| --- | --- | --- |
| `luas("2", 3)` | `6` | `6` |
| `sapa(5)` | `"Halo 5"` | `"Halo 5"` |
| `genap("x")` | `false` | `true` |

`qmllint` di kedua versi tidak memberi peringatan apa pun untuk panggilan ini **\[uji\]**, walau ia menangkap masalah lain seperti nama yang tidak dikenal. `genap("x")` bernilai `true` di 6.12.1 karena `"x"` dikonversi menjadi `0`.

## Terminologi esensial

| Istilah | Arti |
| --- | --- |
| Arrow function | Bentuk ringkas fungsi tanpa `this` sendiri |
| Fungsi murni | Hasil hanya bergantung pada input, tanpa efek samping |
| Callback | Fungsi yang diberikan ke fungsi lain |
| Higher-order | Fungsi yang menerima atau mengembalikan fungsi |
| Scope object | Objek QML tempat sebuah ekspresi dievaluasi |

## Kesalahan umum

- Mengandalkan `this` di callback.
- Mengira anotasi tipe menolak masukan yang salah.
- Membuat `MouseArea` di dalam `Item` tanpa ukuran.
- Fungsi yang melakukan terlalu banyak hal, atau nilai return yang diabaikan.

## Cek pemahaman, dengan jawaban

1. **Mengapa `id` lebih jelas daripada `this`?** `id` selalu menunjuk objek yang sama, sedangkan `this` berubah mengikuti cara fungsi dipanggil.
2. **Apa hasil `tambah("abc", 1)` di Qt 6.12.1?** `1`: `"abc"` dikonversi menjadi `0` tanpa galat.
3. **Mengapa klik pada contoh tanpa ukuran tidak bereaksi?** `MouseArea` berukuran 0×0.

## Jembatan ke J6

J6 membahas array dan koleksi, termasuk `map`, `filter`, `sort`, dan mengapa `push` pada properti `var` tidak memperbarui tampilan.

## Referensi

- [JavaScript Expressions in QML Documents](https://doc.qt.io/qt-6/qtqml-javascript-expressions.html)
- [JavaScript Host Environment](https://doc.qt.io/qt-6/qtqml-javascript-hostenvironment.html)

**Status:** J5 selesai.

> - **[⬆️ Ke Atas](#)**
> - **[➡️ Selanjutnya][selanjutnya]**
> - **[⬅️ Sebelumnya][sebelumnya]**
> - **[📚 Kurikulum][kurikulum]**
> - **[🏠 Home][domain]**

[domain]: ../../../../../../README.md
[kurikulum]: ../../../../README.md
[sebelumnya]: ../bagian-4/README.md
[selanjutnya]: ../bagian-6/README.md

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

