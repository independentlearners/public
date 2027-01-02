# J4 — Kondisi dan Perulangan

Jalur Pendalaman JavaScript dalam QML · 1 Januari 2027 · tahap sebelumnya ada di [dokumen J3](https://claude.ai/artifact/BPQPTLBcfZcjut6TDrkdHk).

**\[uji\]** berarti saya jalankan di sandbox pada Qt 6.4.2 (Ubuntu 24.04) dan Qt 6.12.1 (lewat PySide6); hasilnya sama kecuali disebut lain.

#### Daftar isi

<details>
  <summary>📃 Daftar Isi</summary>

- J4.1 `if`, ternary, dan guard clause
- J4.2 `switch`
- J4.3 Perulangan
- J4.4 `break`, `continue`, `return`, dan `throw`
- J4.5 Mengubah koleksi sambil mengiterasinya
- J4.6 Perulangan berat dan antarmuka
- Latihan, cek pemahaman, jembatan ke J5


</details>

---

## Audit singkat sebelum memulai

Yang dibaca: entri «J4 — Kondisi dan perulangan» di Kurikulum Edisi Revisi.

| # | Lokasi | Temuan | Tindakan |
| --- | --- | --- | --- |
| 1 | Contoh minimal | Guard hanya menolak `undefined` dan `null`; `NaN` dan `"abc"` dinilai «Rendah» | Diperbaiki di J4.1 |
| 2 | Butir 2, `for...of` | Tidak berlaku untuk semua daftar QML | Dibahas di J4.3 |
| 3 | Butir 4, UI membeku | Belum ada caranya; `Timer` berulang berinterval 0 tidak terpicu | Pola bertahap di J4.6 |
| 4 | Referensi | J4 tidak punya butir referensi | Ditambahkan di akhir |

## Tujuan dan contoh minimal

**Tujuan:** menguasai alur eksekusi untuk memproses data dan menentukan perilaku UI.

```qml
import QtQuick

Item {
    function getStatus(value) {
        if (value === undefined || value === null) return "Tidak diketahui"
        if (value >= 80) return "Tinggi"
        if (value >= 40) return "Sedang"
        return "Rendah"
    }

    Component.onCompleted: {
        for (const v of [95, 55, 10]) console.log(v, getStatus(v))
        Qt.quit()
    }
}
```

Keluarannya `95 Tinggi`, `55 Sedang`, `10 Rendah` **\[uji\]**.

## J4.1 if, ternary, dan guard clause

`if / else if / else` untuk cabang berisi statement; ternary untuk memilih satu dari dua nilai. *Guard clause* menangani kasus tidak valid lebih dulu lalu keluar, sehingga kode utama tidak bersarang dalam.

Pada contoh di atas, `getStatus(NaN)` dan `getStatus("abc")` menghasilkan «Rendah», sedangkan `getStatus("90")` menghasilkan «Tinggi» **\[uji\]**. Guard yang lebih ketat:

```javascript
function getStatus(value) {
    if (!Number.isFinite(value)) return "Tidak diketahui"  // undefined, null, NaN, string
    if (value >= 80) return "Tinggi"
    if (value >= 40) return "Sedang"
    return "Rendah"
}
```

Untuk `[95, undefined, null, NaN, "90"]`, hanya `95` yang dinilai «Tinggi»; sisanya «Tidak diketahui» **\[uji\]**. Bila masukan berasal dari `TextField`, konversi dulu (lihat J2).

## J4.2 switch

```javascript
function jenis(x) {
    const hasil = []
    switch (x) {
    case 1: hasil.push("satu")          // tanpa break: jatuh ke case 2
    case 2: hasil.push("dua"); break
    case 3: { const y = "tiga"; hasil.push(y); break }   // blok untuk const
    default: hasil.push("lain")
    }
    return hasil.join("+")
}
```

| Panggilan | Hasil **\[uji\]** |
| --- | --- |
| `jenis(1)` | `"satu+dua"` |
| `jenis(2)` | `"dua"` |
| `jenis(3)` | `"tiga"` |
| `jenis("1")` | `"lain"`: `switch` membandingkan seperti `===` |

Dua `case` yang sama-sama menulis `let y` tanpa blok memicu «Identifier y has already been declared», dan seluruh komponen gagal dimuat **\[uji\]**.

`switch` dalam binding berbentuk blok tetap reaktif: `warna` berubah hijau, merah, lalu abu-abu mengikuti `status` **\[uji\]**.

```qml
property string status: "ok"
property string warna: {
    switch (status) {
    case "ok": return "green"
    case "gagal": return "red"
    default: return "gray"
    }
}
```

## J4.3 Perulangan

| Bentuk | Dipakai untuk |
| --- | --- |
| `for` | Hitungan atau indeks |
| `while` | Selama kondisi benar |
| `do...while` | Minimal satu kali jalan |
| `for...of` | Nilai dari sesuatu yang iterable |
| `for...in` | Kunci object |

### for...of pada data QML

| Sumber | Qt 6.4.2 **\[uji\]** | Qt 6.12.1 **\[uji\]** |
| --- | --- | --- |
| String, `Set`, `property list<int>` | Bisa | Bisa |
| `children` sebuah `Item` | `TypeError` | Bisa |
| `ListModel` | `TypeError` | `TypeError` |

Penggantinya:

```javascript
for (const c of Array.from(children)) console.log(c.objectName)

for (let i = 0; i < model.count; i++) console.log(model.get(i).nama)
```

### for...in

Pada array, kuncinya berupa string (`"0"`, `"1"`), dan properti yang ditambahkan ke `Array.prototype` ikut muncul. Pada objek QML, `for...in` mendaftar properti, signal, dan method: 87 kunci pada sebuah `Item` di 6.4.2 dan 91 di 6.12.1 **\[uji\]**. Berguna untuk memeriksa objek saat debugging, bukan untuk logika program.

## J4.4 break, continue, return, dan throw

```javascript
const ganjil = []
for (const v of [1, 2, 3, 4, 5]) {
    if (v % 2 === 0) continue
    ganjil.push(v)                       // 1, 3, 5
}

luar: for (let x = 0; x < 3; x++) {
    for (let y = 0; y < 3; y++) {
        if (x + y === 2) break luar      // keluar dari kedua perulangan
    }
}
```

**\[uji\]**

`forEach` bukan perulangan biasa. `break` di dalam callback-nya menggagalkan pemuatan komponen («Break outside of loop»), dan `return` hanya mengakhiri callback **\[uji\]**:

```javascript
const cari = xs => { xs.forEach(v => { if (v > 1) return v }); return "tidak ada" }
cari([1, 2, 3])               // "tidak ada"
;[1, 2, 3].find(v => v > 1)   // 2
```

Penghitung perulangan memakai `let`, bukan `const`: `for (const n = 0; n < 2; n++)` melempar `TypeError` saat `n++` **\[uji\]**.

`throw` yang tidak ditangkap menghentikan handler itu saja, sedangkan aplikasi tetap berjalan **\[uji\]**:

```qml
Component.onCompleted: {
    console.log("sebelum")
    throw new Error("data rusak")   // tercatat di log
    console.log("sesudah")          // tidak dijalankan
}
```

## J4.5 Mengubah koleksi sambil mengiterasinya

Menghapus elemen sambil maju membuat elemen berikutnya terlewat:

```javascript
const a = [2, 4, 5]
for (let i = 0; i < a.length; i++)
    if (a[i] % 2 === 0) a.splice(i, 1)      // hasil [4, 5]

const b = [2, 4, 5]
for (let i = b.length - 1; i >= 0; i--)
    if (b[i] % 2 === 0) b.splice(i, 1)      // hasil [5]
```

Pada `ListModel`, hapus juga dari belakang:

```javascript
for (let i = model.count - 1; i >= 0; i--)
    if (model.get(i).selesai) model.remove(i)
```

**\[uji\]** Untuk array biasa, `filter` yang membuat array baru lebih aman (J6).

## J4.6 Perulangan berat dan antarmuka

JavaScript di QML berjalan di thread antarmuka. Selama sebuah perulangan berjalan, timer tidak berdetak. Pengukuran 20 juta iterasi, dengan `Timer` 16 ms sebagai pengganti frame **\[uji\]**:

| Cara | Waktu total | Detak selama proses |
| --- | --- | --- |
| Satu perulangan penuh | 1,2–1,4 detik | 0 |
| Bertahap dengan `Qt.callLater` | 1,2–1,3 detik | 75–80 |
| Bertahap dengan `Timer` berinterval 1 | 1,3–1,4 detik | 80–88 |

Pola bertahap dengan jatah 8 ms per potongan:

```qml
property int jumlah: 20000000
property int posisi: 0
property double total: 0

function proses(i) { return Math.sqrt(i) % 7 }
function mulai() { posisi = 0; total = 0; Qt.callLater(potongan) }

function potongan() {
    const batas = Date.now() + 8          // jatah 8 ms, lalu beri giliran
    const n = jumlah
    let i = posisi, s = total             // variabel lokal di perulangan
    while (i < n && Date.now() < batas) {
        for (let k = 0; k < 1000 && i < n; k++, i++) s += proses(i)
    }
    posisi = i
    total = s
    if (i < n) Qt.callLater(potongan)
}
```

Karena `posisi` berubah tiap potongan, sebuah `ProgressBar` bisa mengikatnya: `value: posisi / jumlah`.

**Jebakan `Timer`.** `interval: 0` dengan `repeat: true` tidak terpicu sama sekali dalam 500 ms, sedangkan `interval: 1` terpicu lebih dari 400 kali. `Timer` sekali jalan berinterval 0 tetap terpicu **\[uji\]**.

**Properti di perulangan panas itu mahal.** Satu juta kali `++` memakan sekitar 37 ms pada variabel lokal dan 140 ms pada properti QML. Membaca properti `n` di setiap iterasi membuat perulangan 20 juta di atas sekitar 40% lebih lambat **\[uji\]**. Baca sekali ke variabel lokal.

Angka waktu bergantung pada mesin; yang penting perbandingannya. Untuk pekerjaan yang jauh lebih berat, pindahkan ke `WorkerScript` (J15) atau C++ (Fase 10).

## Latihan dari kurikulum, dengan kunci

Tulis fungsi yang memvalidasi object `{ nama, umur }` memakai guard clause, bukan `if` bersarang.

```javascript
function validasi(orang) {
    if (typeof orang !== "object" || orang === null) return "data bukan object"
    if (typeof orang.nama !== "string" || orang.nama.trim() === "") return "nama wajib diisi"
    if (!Number.isInteger(orang.umur) || orang.umur < 0) return "umur harus bilangan bulat, minimal 0"
    return "valid"
}
```

| Masukan | Hasil **\[uji\]** |
| --- | --- |
| `null`, `"x"` | data bukan object |
| `{}`, `{ nama: "  ", umur: 20 }` | nama wajib diisi |
| `{ nama: "Ana", umur: -1 }`, `umur: "20"` | umur harus bilangan bulat, minimal 0 |
| `{ nama: "Ana", umur: 20 }` | valid |

`orang === null` perlu ditulis karena `typeof null` adalah `"object"`.

## Terminologi esensial

| Istilah | Arti |
| --- | --- |
| Guard clause | Keluar lebih awal untuk kasus tidak valid |
| Fallthrough | `case` tanpa `break` yang berlanjut ke `case` berikutnya |
| Iterable | Nilai yang bisa dijalani `for...of` |
| Perulangan panas | Perulangan yang dijalankan sangat banyak kali |

## Kesalahan umum

- `switch` tanpa `break`.
- `for...in` pada array.
- Mengharapkan `return` di `forEach` mengakhiri fungsi luar.
- Menghapus elemen sambil mengiterasi maju.
- Perulangan berat langsung di handler.
- `Timer` berulang dengan `interval: 0`.

## Cek pemahaman, dengan jawaban

1. **Mengapa guard clause membuat fungsi lebih mudah dibaca?** Kasus tidak valid selesai di awal, sehingga jalur utama tetap datar dan tiap syarat dibaca satu kali.
2. **Mengapa `jenis("1")` menghasilkan `"lain"`?** `switch` tidak mengonversi tipe, sehingga string `"1"` tidak sama dengan angka `1`.
3. **Mengapa antarmuka membeku saat perulangan panjang?** Perulangan dan antarmuka memakai thread yang sama.

## Jembatan ke J5

J5 membahas fungsi, anotasi tipe, dan `this`, yang sudah muncul di contoh-contoh tahap ini.

## Referensi

- [JavaScript Expressions in QML Documents](https://doc.qt.io/qt-6/qtqml-javascript-expressions.html)
- [JavaScript objects and functions](https://doc.qt.io/qt-6/qtqml-javascript-functionlist.html)

**Status:** J4 selesai.

> - **[⬆️ Ke Atas](#)**
> - **[➡️ Selanjutnya][selanjutnya]**
> - **[⬅️ Sebelumnya][sebelumnya]**
> - **[📚 Kurikulum][kurikulum]**
> - **[🏠 Home][domain]**

[domain]: ../../../../../../README.md
[kurikulum]: ../../../../README.md
[sebelumnya]: ../bagian-3/README.md
[selanjutnya]: ../bagian-5/README.md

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

