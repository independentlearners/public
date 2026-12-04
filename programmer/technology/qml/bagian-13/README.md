# Fase 12

---

# Audit singkat sebelum materi

Saya mencocokkan teks kurikulum Modul 12.1 dengan dokumentasi Qt 6.12.1 dan sumber resmi lain.

| # | Temuan | Status | Tindakan |
|---|---|---|---|
| 1 | Urutan 12.1 → 12.4 dan prasyaratnya (Fase 3, 7.3, 8.4, 10, 11.4–11.5) | Logis, tidak ada loncatan | Tidak ada perubahan |
| 2 | Klaim "hot reload bawaan di Qt 6.12" | Benar: hot reload kini tertanam di mesin QML pada Qt 6.12 LTS dan tersedia lewat Qt Creator maupun `qmlpreview` di command line. Syaratnya belum disebut: build dengan `QT_QML_DEBUG`, QML dari `qt_add_qml_module`, target `<exe>_qmlpreview`, variabel `QMLPREVIEW_HOTRELOAD`. | **TAMBAHAN** di 12.1.5 |
| 3 | `qmlpreview` disebut "pratinjau langsung" | Dokumentasi resmi menyatakan ia butuh infrastruktur debug, jadi ada konsekuensi keamanan | Dihubungkan ke 12.1.7 |
| 4 | 12.1.1 hanya menyebut `log/warn/error/assert/trace/time` | Dokumentasi juga memuat `debug`, `info`, `count`, `exception`, `profile/profileEnd`, dan kategori sebagai argumen pertama | **TAMBAHAN** |
| 5 | 12.1.3 belum rinci | Kurang `LoggingCategory` (QML), `QT_LOGGING_RULES`, `qtlogging.ini`, `QT_LOGGING_CONF`, `QT_LOGGING_DEBUG`, urutan evaluasi, `QT_MESSAGE_PATTERN` | **TAMBAHAN** |
| 6 | Alat penting yang belum ada | `QT_FATAL_WARNINGS`, `dumpItemTree()`, GammaRay, Qt Extension for VS Code, debuginfod dan `coredumpctl` (Arch), sanitizer | **TAMBAHAN** |
| 7 | 12.1.7 "hanya aktifkan di lingkungan aman" | Benar, tetapi terlalu ringkas | Diperdalam: loopback, tunnel SSH, verifikasi `ss`, uji build rilis |
| 8 | Contoh kurikulum | `onAChanged` valid untuk properti `a`. `console.assert` hanya mencetak pesan dan jejak, program tidak berhenti. | Dipertahankan dan dijelaskan |
| 9 | Versi paket di Arch | Saat saya memeriksa daftar paket, `qt6-declarative` 6.12.0 ada di `extra-testing`, sedangkan `extra` masih 6.11.1. Status ini cepat berubah. | Cek sendiri dengan `pacman -Si qt6-declarative` |

---

<details>
  <summary>📃 Daftar Isi</summary>

---

# Peta Fase 12

```
Fase 12 — Testing dan Kualitas
 │
 ├─ 12.1 Debugging QML ◄── kita di sini   (MELIHAT bug: temukan & pahami)
 ├─ 12.2 Analisis Statis & Format          (MENCEGAH bug sebelum program jalan)
 ├─ 12.3 Qt Quick Test                     (MENGUNCI bug agar tak kembali)
 └─ 12.4 Strategi Pengujian & Kualitas     (MENYUSUN semuanya jadi proses)
```

---

# Modul 12.1 — Debugging QML

## Daftar isi modul ini (`[+]` = tambahan di luar kurikulum)

- **A.** Deskripsi dan peran · **B.** Konsep dan filosofi · **C.** Persiapan lab (Arch)
- **12.1.1** API `console` `[+ debug/info/count/exception/profile, argumen kategori]`
- **12.1.2** Membaca peringatan runtime (binding loop, tipe) `[+ anatomi pesan, QT_FATAL_WARNINGS, dumpItemTree]`
- **12.1.3** Kategori logging `[+ LoggingCategory, rules/ini/conf, QT_MESSAGE_PATTERN]`
- **12.1.4** Debugger di Qt Creator `[+ attach lewat -qmljsdebugger, VS Code, GammaRay, alur CLI-first]`
- **12.1.5** Pratinjau dan hot reload `[+ reload vs hot reload, target _qmlpreview, syarat]`
- **12.1.6** Debugging sisi C++ dengan `gdb` `[+ debuginfod, coredumpctl, sanitizer]`
- **12.1.7** Keamanan infrastruktur debug `[+ loopback, tunnel SSH, verifikasi build rilis]`
- **D.** Terminologi · **E.** Hubungan modul · **F.** Referensi · **G.** Tips · **H.** Kesalahan umum · **I.** Latihan dan cek pemahaman

---

</details>

## A. Deskripsi konkret dan peran dalam kurikulum

Debugging QML adalah teknik menemukan penyebab perilaku yang salah di aplikasi QML, termasuk di perbatasannya dengan C++.

Bug di QML sering **tidak terlihat**. Binding bisa terputus diam-diam (Fase 3), objek bisa `null` karena `Loader` belum memuat (7.3), dan objek C++ bisa mati lebih dulu dari pemakainya (Fase 10). Modul ini membuat Anda bisa melihat kejadian-kejadian itu.

Modul ini adalah pintu masuk Fase 12. Bug yang belum bisa dilihat tidak bisa dicegah (12.2), tidak bisa dikunci dengan tes (12.3), dan tidak bisa dikelola sebagai proses (12.4).

## B. Konsep kunci dan filosofi

**1. Debugging adalah metode ilmiah.**

```
   ┌──────────┐   ┌────────────┐   ┌────────────┐   ┌───────────┐
   │ AMATI    │──▶│ HIPOTESIS  │──▶│ EKSPERIMEN │──▶│ SIMPULKAN │
   │ (log,    │   │ "binding   │   │ (aktifkan  │   │ (perbaiki,│
   │  jejak)  │   │  putus di  │   │  kategori  │   │  tulis    │
   │          │   │  onClicked"│   │  log)      │   │  tes)     │
   └──────────┘   └────────────┘   └─────┬──────┘   └───────────┘
        ▲                                │ hipotesis salah
        └────────────────────────────────┘
```

**2. Bug adalah selisih antara model mental dan kenyataan.** Komputer tidak "salah". Ia melakukan persis apa yang tertulis, dan tugas Anda adalah menemukan di mana pemahaman Anda berbeda dari yang tertulis.

**3. Observabilitas.** Sesuatu yang tidak bisa diamati tidak bisa di-debug. Pasang titik amat (kategori log) sebelum bug muncul.

**4. Heisenbug.** Mengamati bisa mengubah perilaku. `console.log` memperlambat jalur panas, breakpoint mengubah waktu, dan layanan debug `v4` menurut dokumentasi menonaktifkan JIT.

**5. Hak minimum untuk alat debug.** Setiap alat debug adalah pintu masuk ke proses Anda. Bukalah hanya selama diperlukan dan hanya untuk yang berhak.

**Untuk pembaca non-IT:** bayangkan bangunan dengan CCTV (log), tombol jeda film (breakpoint), kanal radio dengan tombol volume (kategori logging), dan pintu servis di dinding brankas (port debug). Pintu servis itu berguna bagi teknisi, tetapi harus terkunci saat brankas dibuka untuk umum.

## C. Persiapan lab (Arch Linux)

```bash
sudo pacman -S --needed qt6-base qt6-declarative cmake ninja gdb
pacman -Q qt6-declarative                       # versi terpasang (hot reload butuh >= 6.12)
pacman -Ql qt6-declarative | grep -E 'bin/qml'  # nama executable di sistem Anda
```

Pada daftar berkas paket yang saya periksa, `/usr/bin` hanya berisi tautan berakhiran 6 seperti `qml6`, `qmlls6`, dan `qmlpreview6`. Alat lain seperti `qmllint` dan `qmlformat` ada di `/usr/lib/qt6/bin/`. Karena itu perintah `pacman -Ql` di atas penting: ia menunjukkan nama yang benar di mesin Anda.

Kita membuat proyek lab kecil dengan satu bug yang sengaja ditanam.

```
debug-lab/
├── CMakeLists.txt
├── main.cpp
└── Main.qml
```

**`CMakeLists.txt`**

```cmake
cmake_minimum_required(VERSION 3.21)
project(DebugLab LANGUAGES CXX)

find_package(Qt6 6.8 REQUIRED COMPONENTS Quick)
qt_standard_project_setup(REQUIRES 6.8)

qt_add_executable(debuglab main.cpp)

qt_add_qml_module(debuglab
    URI DebugLab
    VERSION 1.0
    QML_FILES Main.qml
)

target_link_libraries(debuglab PRIVATE Qt6::Quick)

# Infrastruktur debug HANYA di konfigurasi pengembangan
target_compile_definitions(debuglab PRIVATE
    $<$<CONFIG:Debug,RelWithDebInfo>:QT_QML_DEBUG>)
```

**Bedah kata per kata:**
- `cmake_minimum_required(VERSION 3.21)` menetapkan versi CMake minimum. Daftar konfigurasi di `$<CONFIG:...>` butuh CMake 3.19 ke atas.
- `project(DebugLab LANGUAGES CXX)` memberi nama proyek dan menyatakan bahasanya C++.
- `find_package(Qt6 6.8 REQUIRED COMPONENTS Quick)` mencari Qt 6 versi 6.8 atau lebih baru dengan modul Quick. `REQUIRED` membuat konfigurasi gagal jika tidak ditemukan.
- `qt_standard_project_setup(REQUIRES 6.8)` menyalakan pengaturan modern Qt (misalnya AUTOMOC) dan memastikan versi minimum.
- `qt_add_executable(debuglab main.cpp)` membuat target executable bernama `debuglab`.
- `qt_add_qml_module(...)` mendaftarkan modul QML. `URI DebugLab` adalah nama untuk `import` dan `loadFromModule`. `QML_FILES` menyertakan berkas ke resource, sehingga di runtime path-nya berbentuk `qrc:/qt/qml/DebugLab/Main.qml`. **Syarat hot reload (12.1.5) bergantung pada langkah ini.**
- `target_link_libraries(... Qt6::Quick)` menautkan pustaka Qt Quick.
- `target_compile_definitions(... PRIVATE ...)` menambah `#define` saat kompilasi, hanya untuk target ini.
- `$<$<CONFIG:Debug,RelWithDebInfo>:QT_QML_DEBUG>` adalah *generator expression*. Bagian dalam bernilai 1 bila konfigurasi build adalah Debug atau RelWithDebInfo, lalu seluruhnya mengembang menjadi `QT_QML_DEBUG`. Pada build Release ia mengembang menjadi kosong. Inilah **pagar keamanan** kita.

**`main.cpp`**

```cpp
#include <QGuiApplication>
#include <QQmlApplicationEngine>

int main(int argc, char *argv[])
{
    QGuiApplication app(argc, argv);
    QQmlApplicationEngine engine;

    QObject::connect(&engine, &QQmlApplicationEngine::objectCreationFailed,
                     &app, [] { QCoreApplication::exit(-1); },
                     Qt::QueuedConnection);

    engine.loadFromModule("DebugLab", "Main");
    return app.exec();
}
```

**Bedah:**
- `QGuiApplication app(argc, argv)` membuat objek aplikasi GUI dan event loop. Ia juga mem-parse argumen Qt, termasuk `-qmljsdebugger`.
- `QQmlApplicationEngine engine` adalah mesin yang memuat dan menjalankan QML.
- `QObject::connect(&engine, &...::objectCreationFailed, &app, lambda, Qt::QueuedConnection)` menghubungkan sinyal "gagal membuat objek root" ke lambda `QCoreApplication::exit(-1)`. Hasilnya, aplikasi keluar dengan kode -1 jika QML bermasalah, tidak diam-diam menampilkan jendela kosong. `Qt::QueuedConnection` menjadwalkan pemanggilan di event loop.
- `engine.loadFromModule("DebugLab", "Main")` memuat tipe `Main` dari modul ber-URI `DebugLab` (tersedia sejak Qt 6.5).
- `return app.exec()` menjalankan event loop sampai aplikasi ditutup.

**`Main.qml`**

```qml
import QtQuick

Window {
    id: root
    width: 480
    height: 320
    visible: true
    title: "Debug Lab"

    property int hitung: 0
    onHitungChanged: console.trace()

    Rectangle {
        id: kotak
        objectName: "kotak"
        width: 100
        height: width * 2          // binding: tinggi selalu 2x lebar
        color: "steelblue"

        MouseArea {
            anchors.fill: parent
            onClicked: {
                kotak.height = 150  // BUG DISENGAJA: assignment memutus binding
                root.hitung++
            }
        }
    }

    Text {
        anchors.centerIn: parent
        text: "Hitung: " + root.hitung
    }

    Component.onCompleted: {
        console.log("siap, ukuran =", width, "x", height)
        console.assert(root.hitung === 0, "hitung harus 0 di awal")
    }
}
```

**Bedah:**
- `import QtQuick` mengimpor tipe dasar. Sejak Qt 6, `Window` ikut tersedia lewat impor ini.
- `Window { ... }` adalah jendela utama. `id: root` memberi nama acuan di dalam berkas. `visible: true` menampilkannya.
- `property int hitung: 0` mendeklarasikan properti bertipe integer. QML otomatis membuat sinyal `hitungChanged`.
- `onHitungChanged: console.trace()` adalah *signal handler*. Nama handler dibentuk dari `on` + nama properti dengan huruf awal kapital + `Changed`. Setiap `hitung` berubah, jejak pemanggilan dicetak.
- `height: width * 2` adalah *binding*, yaitu hubungan yang dijaga mesin QML. Binding inilah yang akan "dibunuh" oleh bug.
- `objectName` memberi nama yang terbaca manusia untuk alat inspeksi.
- `MouseArea { anchors.fill: parent }` adalah area klik seukuran induknya.
- `onClicked: { ... }` dijalankan saat klik. `kotak.height = 150` adalah **assignment imperatif**: nilai statis menggantikan binding.
- `root.hitung++` menaikkan hitungan dan memicu `onHitungChanged`.
- `Component.onCompleted` berjalan sekali ketika objek selesai dibuat.
- `console.log(a, b, c)` mencetak argumen dipisah spasi.
- `console.assert(kondisi, pesan)` mencetak pesan dan jejak hanya jika kondisi salah.

**Build dan jalankan:**

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
./build/debuglab
```

Berurutan: `-S .` adalah sumber, `-B build` adalah folder build, `-G Ninja` memilih generator Ninja, dan `-DCMAKE_BUILD_TYPE=Debug` memilih konfigurasi Debug. Saat dijalankan Anda akan melihat `qml: siap, ukuran = 480 x 320`. Awalan `qml:` adalah nama kategori pesan.

---

## 12.1.1 API `console`

> *Setiap detektif hebat memulai dari satu catatan kecil.*

**Konsep.** `console` adalah objek global di QML dan JavaScript untuk mengirim pesan ke sistem logging Qt. Menurut dokumentasi, keluarannya dibuat lewat `qCDebug/qCWarning/qCCritical` di C++ dengan kategori `qml` atau `js`, tergantung jenis berkas pemanggil.

| Metode | Tingkat | Fungsi |
|---|---|---|
| `console.log(...)`, `console.debug(...)` | debug | Cetak argumen dipisah spasi |
| `console.info(...)` | info | Informasi |
| `console.warn(...)` | warning | Peringatan |
| `console.error(...)` | critical | Kesalahan |
| `console.exception(msg)` | critical | Seperti `error`, wajib ≥1 argumen, plus jejak tumpukan |
| `console.assert(kondisi, msg)` | warning | Jika salah: cetak pesan dan jejak. **Program tetap lanjut.** |
| `console.time(l)` / `timeEnd(l)` | debug | Ukur milidetik antara dua panggilan berlabel sama |
| `console.count(l)` | debug | Cetak berapa kali baris itu dijalankan |
| `console.trace()` | debug | Jejak tumpukan JS, **maksimal 10 frame** |
| `console.profile()` / `profileEnd()` | n/a | Hidupkan dan matikan profiler QML. Tidak bisa bersarang, dan klien profiling harus terpasang. |

Kategori logging boleh dipasang sebagai **argumen pertama** pada semua metode ini.

**Contoh implementasi** (ganti isi `Component.onCompleted` di lab, atau simpan sebagai `Demo.qml`):

```qml
import QtQuick
import QtQml

Item {
    LoggingCategory {
        id: lcLab
        name: "lab.demo"
        defaultLogLevel: LoggingCategory.Warning
    }

    function jumlah(x, y) {
        console.count("jumlah dipanggil")
        console.log("x =", x, "y =", y)
        return x + y
    }

    Component.onCompleted: {
        console.time("hitung")
        jumlah(1, 2)
        console.timeEnd("hitung")
        console.log(lcLab, "tersaring (level debug < warning)")
        console.warn(lcLab, "tampil (level warning)")
        console.exception("sesuatu gawat")
    }
}
```

**Bedah:**
- `import QtQml` dibutuhkan karena `LoggingCategory` hidup di modul `QtQml`.
- `LoggingCategory { name: ...; defaultLogLevel: ... }` mendefinisikan kategori. `name: "lab.demo"` memakai titik untuk hierarki. `defaultLogLevel: LoggingCategory.Warning` berarti hanya level warning ke atas yang lolos secara default. Dokumentasi menegaskan keduanya **hanya boleh diatur saat deklarasi**, tidak bisa diubah kemudian.
- `function jumlah(x, y) { ... }` mendefinisikan fungsi JavaScript di dalam objek QML.
- `console.count("jumlah dipanggil")` mencetak `jumlah dipanggil: 1`, lalu `: 2`, dan seterusnya.
- `console.time("hitung")` dan `console.timeEnd("hitung")` mengukur selang waktu. Labelnya harus sama.
- `console.log(lcLab, "...")` memakai kategori sebagai argumen pertama. Pesan ini dibuang karena levelnya debug, di bawah ambang warning.
- `console.warn(lcLab, "...")` lolos filter.
- `console.exception("...")` mencetak pesan error plus jejak tumpukan.

**Opsi lain untuk logika yang sama:**

| Opsi | Kapan dipakai | Catatan |
|---|---|---|
| A. `console.log` polos | Investigasi cepat | Tak bisa disaring per area |
| B. `LoggingCategory` per berkas | Modul kecil | Objek mahal bila banyak |
| C. `LoggingCategory` di **Singleton** | Aplikasi besar (disarankan dokumentasi) | Satu definisi, dipakai di mana saja |
| D. Log kondisional via `Qt.application.arguments` | Mode `--verbose` tanpa env var | Perlu parsing sederhana |
| E. `qCDebug(lc)` di C++ | Logika di sisi C++ | Kategori dan aturan sama dengan QML |

Contoh opsi C (`Log.qml`, didaftarkan sebagai singleton lewat `set_source_files_properties(Log.qml PROPERTIES QT_QML_SINGLETON_TYPE TRUE)` sebelum `qt_add_qml_module`, lihat Fase 5.3 dan 8.1):

```qml
pragma Singleton
import QtQml

QtObject {
    readonly property LoggingCategory ui: LoggingCategory {
        name: "app.ui"
        defaultLogLevel: LoggingCategory.Warning   // diam secara default
    }
}
```

Pemakaian: `console.log(Log.ui, "tombol ditekan")`. Untuk menyalakan saat perlu: `QT_LOGGING_RULES='app.ui.debug=true'` (dibahas di 12.1.3).

**Mencetak objek.** `console.log(obj)` pada objek biasa sering hanya menampilkan `[object Object]`. Gunakan `console.log(JSON.stringify(obj))` untuk data murni. Untuk item visual, beri `objectName` dan gunakan `dumpItemTree()` (12.1.2).

**Pesan hilang dari rilis?** Tidak otomatis. `console.log` di QML tetap berjalan di build rilis. Matikan lewat aturan: `QT_LOGGING_RULES='qml.debug=false;js.debug=false'`.

---

## 12.1.2 Membaca peringatan runtime (binding loop, tipe)

> *Peringatan itu surat dari masa depan. Baca sebelum terlambat.*

**Anatomi sebuah pesan:**

```
qrc:/qt/qml/DebugLab/Main.qml:14:9: QML Rectangle: Binding loop detected for property "width"
└──────────── berkas ───────────┘ └l┘└k┘ └─tipe─┘ └──────────────── pesan ──────────────────┘
                                  baris kolom
```

Bentuk persis pesan dapat sedikit berbeda antar versi Qt. Polanya selalu *lokasi → tipe objek → penjelasan*. Awalan `qrc:/qt/qml/...` menandakan QML dimuat dari resource yang dikompilasi ke binari (ini penting untuk hot reload).

**Peta pesan → penyebab → tindakan:**

| Pesan (inti) | Penyebab umum | Tindakan |
|---|---|---|
| `Binding loop detected for property "x"` | Dua atau lebih binding saling bergantung | Putus siklus: tentukan satu sumber kebenaran, hitung dari sumber itu |
| `TypeError: Cannot read property 'p' of null/undefined` | Objek belum dibuat atau sudah hancur (`Loader`, model kosong) | Jaga dengan `obj && obj.p`, atau pastikan urutan pembuatan |
| `ReferenceError: nama is not defined` | Salah ketik atau di luar cakupan | Periksa `id` dan scope (Modul 3.4) |
| `Unable to assign [undefined] to int` | Binding menghasilkan `undefined` karena dependensi belum siap | Beri nilai bawaan: `(x ?? 0)` atau ekspresi kondisional |
| `Unable to assign QString to int` | Tipe tidak cocok | Konversi eksplisit (`Number(...)`) atau perbaiki sumbernya |
| `Cannot assign to non-existent property "foo"` | Properti belum dideklarasikan atau salah ketik | Deklarasikan `property ...` atau perbaiki nama |
| `"Foo" is not a type` / `module "X" is not installed` | Impor salah | Jalankan dengan `QML_IMPORT_TRACE=1` |
| `Cannot anchor to an item that isn't a parent or sibling` | Anchor ke item yang bukan induk atau saudara | Anchor ke induk atau saudara, atau ubah struktur |
| `Detected anchors on an item that is managed by a layout` | Anchor di dalam `Layout` | Gunakan properti `Layout.*` |

**Reproduksi binding loop** untuk latihan:

```qml
Rectangle { id: a; width: b.width + 1 }
Rectangle { id: b; width: a.width + 1 }
```

`a.width` bergantung pada `b.width` dan sebaliknya, jadi mesin QML mendeteksi siklus dan melaporkannya.

**Teknik menangkap peringatan di tempat kejadian.**

```bash
QT_FATAL_WARNINGS=1 gdb -ex run --args ./build/debuglab
```

Menurut dokumentasi `qWarning`, variabel `QT_FATAL_WARNINGS` berisi angka *n* membuat program berhenti pada peringatan ke-*n*. Nilai non-angka berarti 1. Di bawah `gdb`, program berhenti di titik peringatan dan Anda bisa memakai `bt`. Peringatan platform yang tak berhubungan bisa memicunya lebih dulu. Jika begitu, naikkan angkanya (`=3`) atau saring dengan aturan logging.

**Bedah:**
- `QT_FATAL_WARNINGS=1` menaruh variabel lingkungan hanya untuk perintah ini.
- `gdb` adalah debugger. `-ex run` menjalankan perintah `run` otomatis saat gdb mulai. `--args` menandakan bahwa sisanya adalah program beserta argumennya.
- `./build/debuglab` adalah program yang diperiksa.

**Membedah pohon item** (bila tata letak "aneh"):

```qml
Component.onCompleted: contentItem.dumpItemTree()
```

`contentItem` adalah item akar di dalam `Window`. `dumpItemTree()` adalah metode `Item` yang mencetak rincian pohon item. Beri `objectName` agar mudah dibaca.

**Opsi lain:**

| Perintah | Tujuan |
|---|---|
| `QML_IMPORT_TRACE=1 ./app` | Jejak proses pencarian modul QML |
| `QT_DEBUG_PLUGINS=1 ./app` | Jejak pemuatan plugin C++ (mis. platform plugin yang gagal) |
| `QT_FATAL_WARNINGS=1` | Berhenti pada peringatan pertama |
| `QT_FATAL_CRITICALS=1` | Berhenti pada pesan *critical* pertama |

---

## 12.1.3 Kategori logging

> *Atur volumenya, jangan matikan telinganya.*

**Konsep.** Setiap pesan punya **kategori** (area) dan **tingkat** (`debug`, `info`, `warning`, `critical`). Aturan (*rules*) menentukan kombinasi mana yang tampil.

```
 QML: console.warn(cat, "x")            C++: qCWarning(lc) << "x"
            │                                      │
            ▼                                      ▼
   ┌────────────────── filter QLoggingCategory ──────────────────┐
   │ cocok dengan rules (env / ini / setFilterRules)?            │
   │            tidak ──▶ dibuang   (sebelum pesan dibuat!)      │
   └───────────────────────────┬─────────────────────────────────┘
                               ▼ ya
                     format: QT_MESSAGE_PATTERN
                               ▼
                  message handler (bawaan / kustom)
                               ▼
                    stderr  |  journald  |  berkas
```

**Sintaks aturan** (dari dokumentasi): `<kategori>[.<tipe>] = true|false`. `*` boleh di awal, di akhir, atau di keduanya. Aturan dievaluasi dari atas ke bawah dan yang **terakhir menang**.

**Contoh pada lab (selaras latihan kurikulum):**

```bash
QT_LOGGING_RULES='qt.qml.binding.removal.info=true' ./build/debuglab
```

**Bedah kata per kata:**
- `QT_LOGGING_RULES` adalah variabel lingkungan berisi aturan.
- Tanda kutip tunggal membuat shell tidak menafsirkan `*` atau `;`.
- `qt.qml.binding.removal` adalah kategori yang aktif ketika binding terhapus oleh assignment. Awalan `qt.` dicadangkan untuk modul Qt.
- `.info` adalah tipe pesan yang diatur.
- `=true` mengaktifkan.
- Setelah spasi, `./build/debuglab` adalah program. Variabel hanya berlaku untuk proses ini.

Dokumentasi properti binding menyebut kategori ini sebagai alat bantu melacak binding yang hilang karena assignment imperatif. Saat Anda mengklik kotak biru di lab, muncul pesan yang menyebut properti yang ditimpa dan lokasi binding awalnya.

**Beberapa aturan sekaligus** (pisahkan dengan titik koma):

```bash
QT_LOGGING_RULES='*.debug=false;app.ui.debug=true;qt.qml.binding.removal.info=true' ./build/debuglab
```

Artinya: matikan semua debug, nyalakan hanya `app.ui`, dan nyalakan pelacak binding.

**Lima cara mengatur aturan** (urutan evaluasi dari dokumentasi, yang bawah menimpa yang atas):

```
 1. [DataPath]/qtlogging.ini
 2. ~/.config/QtProject/qtlogging.ini
 3. QLoggingCategory::setFilterRules()  (di kode C++)
 4. QT_LOGGING_CONF=/jalur/berkas.ini
 5. QT_LOGGING_RULES='...'              ◄ terakhir, paling kuat
```

| Cara | Tujuan | Contoh |
|---|---|---|
| Variabel `QT_LOGGING_RULES` | Percobaan sekali jalan | lihat di atas |
| `~/.config/QtProject/qtlogging.ini` | Konfigurasi tetap per pengguna | bagian `[Rules]` lalu `app.ui.debug=true` |
| `QT_LOGGING_CONF` | Profil per skenario | `QT_LOGGING_CONF=$PWD/dev.ini ./app` |
| `setFilterRules()` | Bawaan di dalam aplikasi | `QLoggingCategory::setFilterRules("app.*.debug=true")` |
| `installFilter()` | Kontrol penuh (aturan teks diabaikan) | untuk kebutuhan lanjutan |

Untuk melihat dari mana aturan dimuat, set `QT_LOGGING_DEBUG=1`.

**Memformat keluaran:**

```bash
QT_MESSAGE_PATTERN='[%{time process}] %{if-category}%{category}: %{endif}%{message}' ./build/debuglab
```

- `%{time process}` adalah detik sejak proses mulai. Kata `process` harfiah.
- `%{if-category} ... %{endif}` mencetak isi di dalamnya hanya jika kategorinya bukan bawaan.
- `%{message}` adalah isi pesan.

Menurut dokumentasi, `%{file}`, `%{line}`, `%{function}`, dan `%{category}` hanya direkam di build debug, atau bila `QT_MESSAGELOGCONTEXT` didefinisikan. Placeholder `%{backtrace depth=8}` tersedia di platform berbasis glibc (Arch termasuk).

Pola ini hanya berlaku untuk keluaran `stderr`. Jika aplikasi dijalankan dari unit systemd dan Qt memakai pencatatan terstruktur ke journal, dokumentasi menyatakan pesan dicatat apa adanya. Bacalah dengan `journalctl --user -b`.

**Teknik menemukan kategori yang ada:**

```bash
QT_LOGGING_RULES='*.debug=true' QT_MESSAGE_PATTERN='%{category}' \
  ./build/debuglab 2>&1 | sort | uniq -c | sort -rn | head -20
```

Perintah ini menyalakan semua debug, mencetak hanya nama kategori, lalu menghitung dan mengurutkannya. Nama `default` adalah kategori bawaan. Dari sini Anda menemukan kategori yang relevan, termasuk yang dipakai di Fase 11 seperti `qt.scenegraph.general` dan `qt.rhi.general`.

---

## 12.1.4 Debugger di Qt Creator

> *Hentikan waktu, lalu tatap kebenarannya.*

**Konsep.** Debugger interaktif menjeda program di titik tertentu (*breakpoint*) agar Anda bisa memeriksa nilai variabel dan memanggil ekspresi. Untuk QML, alat bicara ke aplikasi lewat infrastruktur debug yang dikompilasi ke dalam binari (lihat 12.1.7).

```
┌────────── Aplikasi (build dengan QT_QML_DEBUG) ───────────┐
│  QML engine ─ layanan debug (plugin qmltooling) ─ port    │
└──────────────────────────────┬────────────────────────────┘
                               │ -qmljsdebugger=port:3768,block
      ┌────────────┬───────────┴──────────┬──────────────────┐
  Qt Creator   Ekstensi VS Code      qmlpreview        QML Profiler
 (debugger,    (debug + profil)    (reload, 12.1.5)    (Fase 11.4)
  inspektur)
```

**Alur di Qt Creator** (sesuai dokumentasi resmi):
1. **Projects → Build Settings → QML debugging and profiling → Enable**.
2. **Run Settings → Debugger settings → Debug**: pilih *Automatic* atau *QML only*. Untuk C++ dan QML bersamaan, pilih *C++ and QML (separate engines)*.
3. **Rebuild**, lalu tekan **F5**.
4. Gunakan breakpoint, tampilan **Locals** (pohon item QML), **Expressions**, dan **View → Output → QML Debugger Console** (menjalankan ekspresi JavaScript saat program berhenti).
5. Mode **Select** memungkinkan Anda mengeklik item di aplikasi untuk melompat ke definisinya. Mengubah properti di Locals atau Console bersifat **sementara**, tidak mengubah berkas.

**Menempel ke aplikasi yang sudah dijalankan manual** (cocok dengan alur terminal):

```bash
./build/debuglab -qmljsdebugger=port:3768,host:127.0.0.1,block
```

**Bedah kata per kata:**
- `-qmljsdebugger=` adalah argumen yang dikenali Qt untuk menyalakan layanan debug.
- `port:3768` adalah port TCP. Angkanya bebas selama tidak dipakai.
- `host:127.0.0.1` membatasi ke loopback (hanya mesin ini).
- `block` menahan aplikasi sampai klien debug tersambung. Dokumentasi Qt Creator menyatakan breakpoint hanya dapat dipasang bila aplikasi dimulai dengan mode block.
- Setelah berjalan, aplikasi mencetak `QML Debugger: Waiting for connection on port 3768`. Lalu di Qt Creator pilih **Debug → Start Debugging → Attach to QML Port**.

Sintaks lengkap dari dokumentasi: `port:<dari>[,<sampai>][,host:<ip>][,block][,file:<soket lokal>][,services:<daftar>]`. Opsi `services` membatasi layanan yang aktif, dan layanan `v4 debug` menonaktifkan JIT.

**Alternatif alat:**

| Alat | Tujuan | Catatan |
|---|---|---|
| Qt Creator | Debugger QML paling lengkap (breakpoint, Locals, Console) | GUI |
| Qt Extension for VS Code | Debug JS dan profiling QML dari VS Code | Dokumentasi resmi ada di referensi |
| GammaRay (KDAB) | Inspeksi runtime: tab "Quick Scenes", tab "Problems" untuk binding loop dan objek di luar tampilan | Sumber terbuka. Panduan komunitas KDE menjelaskan tab-tabnya |
| Log, kategori, `dumpItemTree()`, `gdb` | Alur **CLI-first** tanpa GUI | Dibahas di 12.1.1–12.1.3 dan 12.1.6 |

Sepengetahuan saya belum ada klien debugger QML berbasis terminal yang matang. Karena itu strategi untuk pengguna yang mengutamakan CLI adalah **observabilitas**: kategori log terstruktur, jejak `console.trace`, dan `gdb` untuk sisi C++. Jika Anda mengetahui klien TUI yang layak, saya senang memasukkannya.

---

## 12.1.5 Pratinjau dan hot reload

> *Umpan balik yang cepat melahirkan penguasaan yang cepat.*

**Konsep.** Ada dua generasi cara melihat perubahan QML tanpa memulai ulang aplikasi.

```
  RELOAD (qmlpreview lama)             HOT RELOAD (Qt 6.12)
  ─────────────────────────            ─────────────────────────────
  simpan berkas                        simpan berkas
       ▼                                    ▼
  hapus semua objek                    bandingkan QML baru vs yang berjalan
  bersihkan singleton + cache               ▼
  buat ulang dari nol                  ubah HANYA bagian yang berbeda
       ▼                                    ▼
  state hilang                         objek & jendela tetap hidup,
  (Creator ≥ 19 memutar ulang          state terjaga
   input untuk memulihkan)             (sebagian besar kasus)
```

Menurut penjelasan penulisnya di blog Qt, mode lama menghapus semua objek yang dibuat, membersihkan singleton, membersihkan cache komponen, membuang cache pixmap, lalu membuat komponen lagi. Pada Qt 6.12, hot reload membandingkan hasil suntingan dengan yang sedang berjalan dan hanya memperbarui bagian yang berbeda, sehingga untuk perubahan seperti warna, ukuran, binding, atau isi fungsi tidak ada objek yang dibuat ulang.

**Cara memakainya.**

Di Qt Creator: **Build → QML Preview**.

Di terminal:

```bash
# 1) Bangun dengan infrastruktur debug pada build direktori BARU
cmake -S . -B build-dev -G Ninja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_FLAGS_INIT=-DQT_QML_DEBUG
cmake --build build-dev

# 2a) Jalankan alatnya langsung (nama di Arch: qmlpreview6)
qmlpreview6 ./build-dev/debuglab

# 2b) Atau lewat target yang dibuat Qt 6.12 secara otomatis
cmake --build build-dev --target debuglab_qmlpreview
```

**Bedah:**
- `-DCMAKE_BUILD_TYPE=Debug` memilih konfigurasi Debug. Dengan pagar di `CMakeLists.txt` kita, define sudah aktif. Menambah `-DCMAKE_CXX_FLAGS_INIT=-DQT_QML_DEBUG` adalah cara resmi yang diberikan dokumentasi bila Anda tidak mengedit CMakeLists.
- `CMAKE_CXX_FLAGS_INIT` hanya berlaku saat **pertama kali** direktori build dikonfigurasi, jadi pakai direktori baru.
- `qmlpreview6 ./build-dev/debuglab` memulai alat dan meneruskan executable beserta argumennya. Opsi `--resource <qrc>` membantu alat memetakan path resource ke berkas disk.
- Target `debuglab_qmlpreview` dibuat otomatis untuk executable yang memiliki modul QML. Target ini memulai qmlpreview dengan argumen yang dibutuhkan, dan hanya bekerja jika Anda memakai `qt_add_qml_module`.

**Syarat dan batas (penting):**
- **Qt ≥ 6.12** untuk hot reload sejati. Hot reload menyala secara bawaan dan dapat dimatikan dengan mengisi `QMLPREVIEW_HOTRELOAD=0` di lingkungan.
- Aplikasi **harus dibangun dengan debug QML**. Dokumentasi `qmlpreview` menyatakan hal ini.
- Tidak semua suntingan bertahan, dan QML harus berasal dari modul yang dibuat dengan `qt_add_qml_module()`. Jika hot reload gagal, mulai ulang aplikasi lalu muat ulang pratinjau.
- Ini alat pengembangan, **bukan fitur rilis**. Alat ini membuka port debug (12.1.7).

**Opsi lain untuk umpan balik cepat:**

| Opsi | Tujuan |
|---|---|
| `qml Main.qml` (di Arch: `qml6`) | Menjalankan prototipe QML tanpa C++ |
| Qt Creator "QML Preview" | Pratinjau dalam IDE |
| `qmlpreview6` + hot reload | Pratinjau aplikasi nyata dengan state terjaga (Qt ≥ 6.12) |
| Reload manual (Qt < 6.12) | Panggil `engine.clearComponentCache()`, `engine.clearSingletons()`, lalu `loadFromModule()` lagi, dipicu pemantau berkas atau pintasan. Lihat dokumentasi `QQmlEngine`. |

---

## 12.1.6 Debugging sisi C++ dengan `gdb`

> *Turunlah ke ruang mesin. Di sana tak ada yang bisa bersembunyi.*

**Konsep.** Ketika aplikasi crash, atau bug ada di kode C++ yang diekspos ke QML (Fase 10), debugger JavaScript tidak cukup. `gdb` memeriksa **frame C++** (tumpukan pemanggilan), memori, dan variabel. Frame JavaScript tidak terbaca langsung. Padukan dengan `console.trace()` untuk memetakan.

**Persiapan simbol di Arch.** `gdb` bisa mengunduh simbol debug paket resmi lewat debuginfod. Menurut Arch Wiki, `libelf` (dependensi `gdb`) membawa skrip `/etc/profile.d/debuginfod.sh` yang mengisi `DEBUGINFOD_URLS` ke `https://debuginfod.archlinux.org`, jadi tak perlu paket tambahan. Saat pertama kali `gdb` akan menanyakan apakah debuginfod diaktifkan untuk sesi itu. Jawab `y`.

**Sesi dasar:**

```bash
QT_FATAL_WARNINGS=1 gdb --args ./build/debuglab
```

Di prompt `(gdb)`:

```
set pagination off        # jangan berhenti per halaman
set print pretty on       # struktur dicetak rapi
run                       # jalankan (singkatan: r)
bt                        # backtrace: tumpukan pemanggilan
bt full                   # sama, plus variabel lokal tiap frame
frame 3                   # pindah ke frame nomor 3 (singkatan: f 3)
info locals               # variabel lokal frame ini
up / down                 # naik atau turun satu frame
thread apply all bt       # backtrace SEMUA thread (Fase 10.7)
continue                  # lanjutkan (singkatan: c)
quit
```

Di Linux, Qt otomatis memakai `-nograb` saat dijalankan di bawah `gdb`, supaya tetikus dan keyboard tidak terkunci ketika program berhenti. Jika perlu, paksa dengan `-dograb`.

**Menganalisis crash setelah kejadian.** Arch memakai `systemd-coredump`. Daftar dan buka crash terakhir:

```bash
coredumpctl list
coredumpctl gdb debuglab        # buka dump terbaru program itu di gdb
```

**Opsi lain untuk bug C++ (dan tujuannya):**

| Alat | Tujuan |
|---|---|
| `gdb` + `bt` | Lokasi crash |
| `coredumpctl gdb` | Analisis pascakejadian tanpa mereproduksi |
| ASan/UBSan: `cmake -DCMAKE_CXX_FLAGS='-fsanitize=address,undefined -fno-omit-frame-pointer'` | Pelanggaran memori dan perilaku tak terdefinisi, cocok untuk masalah umur objek |
| `valgrind` | Pemeriksaan memori tanpa rebuild (lebih lambat) |
| `QT_FATAL_WARNINGS=1` | Hentikan pada peringatan pertama |

Penyebab klasik batas QML ↔ C++: objek C++ dihapus saat QML masih memegang acuannya, atau kepemilikan objek tidak jelas (Modul 10.4). Gejalanya biasanya crash di dalam `QV4::...`.

**Pretty-printer Qt:** Qt Creator punya "debugging helpers" sendiri. Dengan `gdb` murni, nilai `QString` dan sejenisnya mungkin tampil mentah. Anda bisa memeriksanya dengan memanggil fungsi (`print`) selama fungsinya tidak di-inline.

---

## 12.1.7 Keamanan infrastruktur debug

> *Alat yang tajam menuntut tangan yang disiplin.*

**Konsep.** Infrastruktur debug membuka **layanan** (soket TCP atau lokal) yang mengizinkan klien memeriksa dan menjalankan JavaScript di dalam proses Anda. Dokumentasi Qt menyatakan bahwa mengaktifkannya dapat membahayakan integritas aplikasi dan sistem, dan aplikasi akan menampilkan: `QML debugging is enabled. Only use this in a safe environment.` Dokumentasi Qt Creator menambahkan bahwa siapa pun yang dapat mencapai port itu bisa menjalankan fungsi JavaScript apa saja di aplikasi.

**Model ancaman sederhana:**

```
 PENYERANG ──▶ port debug terbuka ──▶ jalankan JS di proses Anda
                                     │
                                     ├─ baca berkas yang bisa dibaca aplikasi
                                     ├─ ubah perilaku UI / data
                                     └─ bocorkan rahasia (token, kunci)
 Akibatnya setara hak akses PROSES aplikasi itu sendiri.
```

**Lapisan pertahanan (berurutan):**

1. **Pagar saat kompilasi.** Define hanya di Debug/RelWithDebInfo (sudah ada di `CMakeLists.txt` lab).
2. **Ikat ke loopback:** selalu tulis `host:127.0.0.1`.
3. **Verifikasi apa yang benar-benar mendengarkan:**
   ```bash
   ss -ltnp 'sport = :3768'
   ```
   `-l` hanya yang listening, `-t` TCP, `-n` numerik, `-p` tampilkan proses. Alamat harus `127.0.0.1:3768`, bukan `0.0.0.0` atau `*`.
4. **Debug jarak jauh lewat tunnel SSH**, jangan membuka port ke jaringan:
   ```bash
   ssh -L 3768:127.0.0.1:3768 pengguna@perangkat
   ```
   Port 3768 di mesin lokal diteruskan ke loopback perangkat.
5. **Batasi layanan** dengan opsi `services:` bila hanya butuh sebagian.
6. **Jangan sebarkan plugin `qmltooling`** ke perangkat produksi. Dokumentasi menyatakan plugin itu harus ada di perangkat agar debugging berjalan.
7. **Uji build rilis** secara otomatis (cocok untuk CI):
   ```bash
   cmake -S . -B build-rel -G Ninja -DCMAKE_BUILD_TYPE=Release && cmake --build build-rel
   QT_QPA_PLATFORM=offscreen timeout 3 ./build-rel/debuglab 2>&1 | grep -F 'QML debugging is enabled' \
     && echo "GAGAL: debug aktif di rilis" || echo "OK"
   ```
   `QT_QPA_PLATFORM=offscreen` menjalankan tanpa jendela nyata. `timeout 3` menghentikan program setelah 3 detik. `grep -F` mencari teks harfiah. Jika baris peringatan itu muncul, binari rilis Anda membawa infrastruktur debug.
8. **Disiplin log.** Jangan mencatat rahasia lewat `console.log`. Dokumentasi `qSetMessagePattern` juga memperingatkan bahwa pola dari sumber tak tepercaya memungkinkan pemalsuan log, karena karakter kontrol tidak disaring.

Hot reload dan `qmlpreview` memakai infrastruktur yang sama. Penulisnya sendiri mengingatkan bahwa fitur ini membuka port debug dan tidak untuk dirilis.

---

## D. Terminologi esensial

| Istilah | Arti dan contoh |
|---|---|
| Bug | Perilaku yang menyimpang dari yang dimaksud. Contoh: tinggi kotak tak lagi mengikuti lebar. |
| Breakpoint | Titik tempat program dijeda oleh debugger agar kondisinya bisa diperiksa. |
| Jejak tumpukan (*stack trace*) | Daftar pemanggilan fungsi dari yang terbaru ke yang pertama. `console.trace()` membatasinya 10 frame. |
| Kategori logging | Label area pesan, misalnya `qml`, `js`, `qt.qml.binding.removal`. |
| Aturan logging (*rule*) | Baris `<kategori>.<tipe>=true/false` yang menyalakan atau mematikan pesan. |
| Message pattern | Templat format baris log (`QT_MESSAGE_PATTERN`). |
| Binding | Ekspresi yang dijaga mesin QML agar properti selalu sesuai dependensinya. |
| Binding loop | Siklus ketergantungan antar binding. |
| Binding removal | Binding terhapus karena properti diberi nilai statis lewat JavaScript. |
| Infrastruktur debug QML | Layanan debug yang dikompilasi lewat `QT_QML_DEBUG`. |
| Plugin `qmltooling` | Plugin Qt yang menyediakan layanan debug dan profiling. |
| Mode `block` | Aplikasi menunggu klien debug sebelum berjalan. |
| Loopback (`127.0.0.1`) | Alamat yang hanya dapat dicapai dari mesin yang sama. |
| Reload vs hot reload | Membuat ulang seluruh scene vs memperbarui hanya yang berubah. |
| JIT | *Just-in-time compiler* yang mempercepat JavaScript. Layanan `v4 debug` menonaktifkannya. |
| Debuginfod | Layanan HTTP penyedia simbol debug. |
| Core dump | Salinan memori proses saat crash. |
| Heisenbug | Bug yang berubah atau hilang saat diamati. |
| Sanitizer (ASan/UBSan) | Instrumentasi kompiler yang mendeteksi pelanggaran memori dan perilaku tak terdefinisi. |

## E. Hubungan dengan modul lain

```
 Prasyarat                         Modul 12.1                 Lanjutan
 ─────────                         ──────────                 ────────
 3.1–3.2 Binding, reaktivitas ─┐
 3.4 Scope dan id             ─┤
 7.3 Loader (null/undefined)  ─┤                          ┌─▶ 12.2 qmllint mencegah
 8.4 Konvensi & linting       ─┼─▶  Debugging QML  ───────┼─▶ 12.3 reproduksi → tes
 10.2–10.4 QObject, kepemilikan┤                          └─▶ 12.4 headless, CI
 11.4 Profiling (console.profile)─┤
 11.5 Kompilasi QML           ─┘
```

Peringatan yang Anda baca di 12.1.2 adalah bahan baku 12.2, karena banyak di antaranya bisa dicegah sebelum program berjalan. Reproduksi bug dari 12.1 menjadi tes pertama di 12.3.

## F. Sumber referensi

**Qt, QML dan logging**
- Debugging QML Applications: https://doc.qt.io/qt-6/qtquick-debugging.html
- Prototyping, Debugging and Profiling: https://doc.qt.io/qt-6/qtqml-prototyping-debugging-profiling.html
- qmlpreview: https://doc.qt.io/qt-6/qtqml-tooling-qmlpreview.html
- Debugging Techniques (env var, `QT_FATAL_WARNINGS`, `dumpItemTree`): https://doc.qt.io/qt-6/debug.html
- QLoggingCategory (aturan, urutan evaluasi): https://doc.qt.io/qt-6/qloggingcategory.html
- LoggingCategory (tipe QML): https://doc.qt.io/qt-6/qml-qtqml-loggingcategory.html
- `<QtLogging>` (`QT_MESSAGE_PATTERN`, `qInstallMessageHandler`): https://doc.qt.io/qt-6/qtlogging.html
- Property Binding (binding removal): https://doc.qt.io/qt-6/qtqml-syntax-propertybinding.html
- QML Runtime Tool (`qml`): https://doc.qt.io/qt-6/qtquick-qml-runtime.html
- `qt_add_qml_module`: https://doc.qt.io/qt-6/qt-add-qml-module.html
- `qt_add_qml_preview` (snapshot): https://doc-snapshots.qt.io/qt6-dev/qt-add-qml-preview.html
- `QQmlEngine`: https://doc.qt.io/qt-6/qqmlengine.html · `QQmlApplicationEngine`: https://doc.qt.io/qt-6/qqmlapplicationengine.html

**Hot reload (Qt 6.12)**
- Blog "Hot Reload in Qt 6.12": https://www.qt.io/blog/hot-reload-in-qt-6.12
- Rilis Qt 6.12 LTS: https://www.qt.io/blog/qt-6.12-released

**IDE dan alat**
- Qt Creator, Debugging Qt Quick projects: https://doc.qt.io/qtcreator/creator-debugging-qml.html
- Qt Extension for VS Code, debug QML: https://doc.qt.io/vscodeext/vscodeext-how-debug-qml-apps.html
- GammaRay: https://github.com/KDAB/GammaRay · https://www.kdab.com/gammaray/

**gdb, Arch, sistem**
- GDB: https://sourceware.org/gdb/documentation/
- Arch Wiki, Debuginfod: https://wiki.archlinux.org/title/Debuginfod
- Arch Wiki, Debugging/Getting traces: https://wiki.archlinux.org/title/Debugging/Getting_traces
- `coredumpctl`: https://www.freedesktop.org/software/systemd/man/latest/coredumpctl.html
- `ss(8)`: https://man.archlinux.org/man/ss.8
- CMake generator expressions: https://cmake.org/cmake/help/latest/manual/cmake-generator-expressions.7.html

Halaman dokumentasi Qt, Qt Creator, dan Arch Wiki di atas sudah saya buka dan periksa saat menyusun materi ini. Sisanya halaman resmi yang stabil. Jika ada yang berubah, beri tahu saya.

## G. Tips dan praktik terbaik

1. Pakai **kategori per area** (`app.ui`, `app.net`) sejak awal. Menambahkannya setelah bug muncul jauh lebih mahal.
2. Biarkan kategori diam secara default (`defaultLogLevel: Warning`), lalu nyalakan lewat aturan saat investigasi.
3. Selalu jalankan dengan `QT_QML_DEBUG` hanya di konfigurasi pengembangan, dan **buktikan** dengan uji build rilis (12.1.7 langkah 7).
4. Gunakan `objectName` pada item yang sering diperiksa. Alat inspeksi jadi terbaca.
5. Satu hipotesis per percobaan. Ubah satu hal, amati, catat.
6. Tulis ulang bug menjadi **reproduksi minimal** (lab kecil seperti di atas). Reproduksi itu nanti menjadi tes di 12.3.
7. Biasakan membaca peringatan pertama sebelum yang lain. Peringatan berikutnya sering hanya akibat.
8. Catat versi: `pacman -Q qt6-declarative`. Perilaku hot reload dan pesan bergantung pada versi.

## H. Potensi kesalahan umum dan solusi

| Kesalahan | Gejala | Solusi |
|---|---|---|
| `console.log` di jalur panas (`onPositionChanged`, delegate, animasi) | UI patah-patah | Pindahkan ke kategori yang bisa dimatikan, atau log per N kejadian dengan `console.count` |
| Menebak tanpa log | Perbaikan berulang tidak berhasil | Tulis hipotesis lalu pasang satu titik amat untuk mengujinya |
| Debug port aktif di build rilis | Pintu masuk bagi penyerang | Pagar `$<CONFIG:...>` dan uji CI 12.1.7 |
| `console.log(obj)` mencetak `[object Object]` | Isi tak terlihat | `JSON.stringify(obj)`, atau `objectName` dan `dumpItemTree()` |
| `QT_LOGGING_RULES` tak berpengaruh | Pesan tak muncul | Cek kutipan di shell, ejaan kategori, dan gunakan `QT_LOGGING_DEBUG=1`. Ingat variabel ini menimpa `setFilterRules`. |
| Breakpoint tidak pernah kena | Debugger tak berhenti | Mulai dengan mode `block`, pastikan build dengan `QT_QML_DEBUG`, dan cocokkan path berkas |
| Hot reload tidak bekerja | Perubahan tak tampak | Cek Qt ≥ 6.12, build debug QML, memakai `qt_add_qml_module`, dan `QMLPREVIEW_HOTRELOAD` tidak `0` |
| `CMAKE_CXX_FLAGS_INIT` diabaikan | Define tak masuk | Pakai direktori build baru |
| `QT_FATAL_WARNINGS=1` berhenti di peringatan tak relevan | Abort saat startup | Naikkan angkanya atau saring dengan aturan logging |
| Mengira `console.assert` menghentikan program | Program terus berjalan | Ia hanya mencetak. Pakai kondisi dan `return`, atau `QT_FATAL_WARNINGS`. |

## I. Latihan 15 menit dan cek pemahaman

**Latihan (dari kurikulum): sebabkan binding terputus karena assignment, lalu temukan kejadiannya dengan `QT_LOGGING_RULES`.**

1. Bangun lab (bagian C). Jalankan tanpa aturan:
   ```bash
   ./build/debuglab
   ```
   Klik kotak biru. Tinggi berubah ke 150 dan `console.trace` mencetak jejak, tetapi tidak ada petunjuk bahwa binding terputus.
2. Jalankan dengan aturan:
   ```bash
   QT_LOGGING_RULES='qt.qml.binding.removal.info=true' ./build/debuglab
   ```
   Klik kotak. Kini ada pesan yang menunjuk properti `height` dan lokasi binding awal (`height: width * 2`). Itulah **bukti**.
3. Perbaiki sesuai maksud Anda. Tiga opsi:
   - **A.** Jadikan keadaan sebagai data: `property bool besar: false`, lalu `height: besar ? 150 : width * 2`, dan di `onClicked` cukup `kotak.besar = true`.
   - **B.** Pasang binding baru secara imperatif: `kotak.height = Qt.binding(function() { return kotak.width * 3 })`.
   - **C.** Jika memang ingin tinggi statis, biarkan. Pesan itu hanyalah alat bantu diagnosis, bukan bukti kesalahan.
4. Ulangi langkah 2 dan pastikan pesan hilang pada opsi A atau B.

**Bonus 1:** reproduksi *binding loop* (12.1.2), lalu temukan dengan `QT_FATAL_WARNINGS=1` di bawah `gdb`.
**Bonus 2 (Qt ≥ 6.12):** jalankan `qmlpreview6 ./build-dev/debuglab`, ubah `color` di `Main.qml`, simpan, dan lihat perubahan tanpa kehilangan nilai `hitung`.

**Cek pemahaman: mengapa debug port QML tidak boleh aktif di build rilis?**

Karena port itu adalah saluran yang memungkinkan klien memeriksa dan **menjalankan JavaScript di dalam proses** dengan hak akses aplikasi. Siapa pun yang mencapai port itu dapat membaca data, mengubah perilaku, atau membocorkan rahasia. Layanan `v4 debug` juga menonaktifkan JIT sehingga performa turun. Dokumentasi Qt sendiri menyebut infrastruktur ini hanya untuk lingkungan terkendali. Karena itu ia dibatasi saat kompilasi (`QT_QML_DEBUG` hanya di konfigurasi pengembangan) dan diverifikasi dengan uji otomatis.

---

Modul 12.1 selesai. Berikutnya **lanjut ke Modul 12.2 — Analisis Statis dan Pemformatan** (`qmllint`, `qmlformat`, `qmlls`, peringatan C++)

> - **[⬆️ Ke Atas](#)**
> - **[➡️ Selanjutnya][selanjutnya]**
> - **[⬅️ Sebelumnya][sebelumnya]**
> - **[📚 Kurikulum][kurikulum]**
> - **[🏠 Home][domain]**

[domain]: ../../../../../../README.md
[kurikulum]: ../qml.md
[sebelumnya]: ../bagian-12/README.md
[selanjutnya]: ../bagian-14/README.md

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

