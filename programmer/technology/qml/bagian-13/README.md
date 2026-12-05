# Fase 12

---

# Audit singkat sebelum materi

Pencocokkan teks kurikulum Modul 12.1 dengan dokumentasi Qt 6.12.1 dan sumber resmi lain telah selesai dengan hasil berikut:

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

---

# Audit singkat sebelum materi

Saya mencocokkan teks kurikulum Modul 12.2 dengan dokumentasi Qt 6.12 (`qmllint`, `qmlformat`, `qmlls`) dan dokumentasi alat C++ yang disebutnya.

| # | Temuan | Status | Tindakan |
|---|---|---|---|
| 1 | Urutan 12.1 → 12.2 dan prasyaratnya | Logis. Dasar linting sudah ada di Modul 8.4, informasi tipe di 8.1, compiler QML di 11.5. | 12.2 memperdalam dan mengotomatiskan, tidak mengulang dasar |
| 2 | Contoh kurikulum (`qmllint`, `--help`, `qmlformat -i`, `all_qmllint`) | Semua valid. `all_qmllint` dibuat otomatis oleh `qt_add_qml_module`. | Ditambah letak biner di Arch (tidak semuanya ada di PATH) |
| 3 | `qmlformat` | Daftar opsi 6.12 tidak punya mode "cek saja" (`--check`). Cara memeriksa format di CI belum dibahas. | **TAMBAHAN** di 12.2.3: teknik `diff`, `git diff --exit-code`, `// qmlformat off/on` |
| 4 | 12.2.2 "import tak terpakai" | Pada pengaturan bawaan `unused-imports` hanya tingkat *info* dan tidak memengaruhi exit code. | Diperjelas, plus cara menaikkan tingkatnya |
| 5 | Kategori `unqualified` | Mencakup tiga situasi (akses tanpa kualifikasi, scope attached/grouped tak dikenal, handler tanpa signal) dan handler implisit di `Connections` yang usang. | Diperjelas di 12.2.2 |
| 6 | 12.2.4 `qmlls` | Butuh lokasi build dir. Sejak Qt 6.10 `QT_QML_GENERATE_QMLLS_INI` usang tanpa pengganti, dan entri `buildDir`/`docDir`/`importPaths` di `.qmlls.ini` tak lagi wajib. `qmlls` juga bisa memicu `cmake` otomatis. | **TAMBAHAN**, plus catatan keamanan |
| 7 | 12.2.5 C++ | `-Wall -Wextra` dan `clang-tidy` benar. Belum ada clazy dan makro deprecation Qt (`QT_DISABLE_DEPRECATED_BEFORE` usang sejak 6.5, gantinya `QT_DISABLE_DEPRECATED_UP_TO`). | **TAMBAHAN** |
| 8 | 12.2.6 hook dan build | Belum ada `--json`, `--max-warnings`, `.qmllint.ini`, `--fix`/`--dry-run`, `// qmllint disable`, `@Deprecated`, `.contextProperties.ini`, dan peringatan sandbox dari dokumentasi. | **TAMBAHAN** |

Catatan sumber untuk baris 2 dan 7: modul yang punya berkas `.qml` otomatis mendapat target lint bernama `<target>_qmllint`, dan `all_qmllint` menaungi semuanya. Clazy adalah plugin compiler clang yang memahami semantik Qt dan memberi lebih dari 50 peringatan terkait Qt. Qt menyediakan makro untuk menyingkirkan API usang sampai versi tertentu dan makro lain untuk membatasi peringatan usang sampai versi tertentu. Makro `QT_DISABLE_DEPRECATED_BEFORE` sendiri sudah usang sejak 6.5.

---

# Modul 12.2 — Analisis Statis dan Pemformatan

```
 12.1 Debugging [selesai] ──▶ ► 12.2 Analisis Statis & Format ◄ ──▶ 12.3 Qt Quick Test ──▶ 12.4 Strategi
   (MELIHAT bug)                  (MENCEGAH bug sebelum program jalan)
```

## Daftar isi modul ini (`[+]` = tambahan di luar kurikulum)

- **A.** Deskripsi dan peran · **B.** Konsep dan filosofi · **C.** Persiapan lab (Arch)
- **12.2.1** `qmllint` dan kategori peringatan `[+ level dan exit code, .qmllint.ini, --fix, direktif inline, @Deprecated, --json, sandbox]`
- **12.2.2** Peringatan paling sering `[+ peta kategori, tiga wajah unqualified, required property]`
- **12.2.3** `qmlformat` `[+ .qmlformat.ini, normalize vs group, cek format di CI, off/on]`
- **12.2.4** `qmlls` di editor `[+ build dir, Neovim/Helix, keamanan CMake otomatis]`
- **12.2.5** Analisis statis C++ `[+ clazy, makro deprecation, pilihan alat]`
- **12.2.6** Integrasi ke build dan hook git `[+ satu pintu masuk, CI, pre-commit framework, blame-ignore]`
- **D.** Terminologi · **E.** Hubungan modul · **F.** Referensi · **G.** Tips · **H.** Kesalahan umum · **I.** Latihan dan cek pemahaman

---

## A. Deskripsi konkret dan peran dalam kurikulum

Modul ini mengajarkan empat alat yang memeriksa kode **tanpa menjalankannya**:

- **`qmllint`**: linter QML.
- **`qmlformat`**: penyeragam gaya penulisan.
- **`qmlls`**: language server yang membawa keduanya ke editor.
- **Peringatan compiler dan alat C++**: `-Wall -Wextra`, `clang-tidy`, clazy.

Di 12.1 Anda belajar *melihat* bug yang sudah terjadi. Di sini Anda belajar menolaknya **sebelum program berjalan**. Banyak pesan yang Anda baca di 12.1.2 (`Unable to assign`, `Cannot assign to non-existent property`, handler tanpa signal) ternyata bisa ditangkap lebih awal oleh `qmllint`.

## B. Konsep kunci dan filosofi

**1. Geser ke kiri (*shift-left*).** Makin awal bug ditemukan, makin murah memperbaikinya.

```
 BIAYA MEMPERBAIKI BUG   rendah ─────────────────────────────────────▶ tinggi

 [1] saat mengetik   [2] saat simpan   [3] saat commit   [4] di CI     [5] di tangan pengguna
  qmlls               qmlformat         hook qmllint      all_qmllint    debugging (12.1)
  detik               detik             detik–menit       menit          hari–minggu
```

**2. Empat peran yang berbeda.** Jangan tertukar:

| Alat | Analogi | Apa yang dikerjakan |
|---|---|---|
| Linter (`qmllint`) | Inspektur bangunan yang memeriksa denah | Mencari kesalahan dan praktik buruk |
| Formatter (`qmlformat`) | Penyunting naskah | Menyeragamkan huruf dan paragraf tanpa mengubah isi |
| Language server (`qmlls`) | Asisten yang berbisik saat Anda menulis | Membawa diagnostik, format, dan navigasi ke editor |
| Peringatan compiler/analyzer C++ | Tukang yang menolak memasang sambungan yang pasti bocor | Menangkap kesalahan di sisi C++ |

**3. Sinyal versus derau.** Satu peringatan yang dibiarkan membuat yang kedua terasa wajar, sampai peringatan penting tenggelam. Patokan yang sehat: **nol peringatan** sebagai kondisi bawaan, dan pengecualian hanya dengan alasan tertulis.

**4. Linter hanya sebaik informasi tipenya.** Dokumentasi menyatakan `qmllint` butuh informasi tipe dari modul QML di *import path*. Tanpa itu, ia buta dan memberi banyak peringatan palsu (*false positive*).

**5. Tidak ada alat yang sempurna.** Akan ada false positive (alarm palsu) dan false negative (bug lolos). Linter melengkapi tes (12.3) dan debugging (12.1), tidak menggantikannya.

**6. Alat analisis adalah pembaca kode asing.** Dokumentasi `qmllint` dan `qmlformat` menyarankan menjalankannya di sandbox atau kontainer bila memeriksa kode yang tidak tepercaya, misalnya di CI publik. Pembahasannya ada di 12.2.1 dan 12.2.4.

## C. Persiapan lab (Arch Linux)

Kita melanjutkan proyek `debug-lab` dari Modul 12.1.

```bash
cd debug-lab
pacman -Ql qt6-declarative | grep -E 'bin/(qmllint|qmlformat|qmlls)'
export QTBIN=/usr/lib/qt6/bin        # sesuaikan dengan keluaran perintah di atas
"$QTBIN/qmllint" --help | head -40
```

**Bedah:**
- `pacman -Ql qt6-declarative` mencantumkan semua berkas milik paket terpasang.
- `| grep -E 'bin/(...)'` menyaring baris yang memuat nama alat. `-E` mengaktifkan regex yang mendukung pilihan `(a|b|c)`.
- `export QTBIN=...` menyimpan folder alat Qt di variabel, supaya skrip tidak menuliskan path berulang. Pada Arch alat-alat ini biasanya di `/usr/lib/qt6/bin/`, tidak semuanya ada di PATH. Di `/usr/bin` hanya ada beberapa tautan seperti `qml6`, `qmlls6`, dan `qmlpreview6`.
- `"$QTBIN/qmllint" --help | head -40` memanggil `qmllint` dengan path lengkap dan menampilkan 40 baris pertama bantuannya. Tanda kutip melindungi dari spasi di path.

**Langkah 1: daftarkan berkas baru.** Ubah `qt_add_qml_module` di `CMakeLists.txt`:

```cmake
qt_add_qml_module(debuglab
    URI DebugLab
    VERSION 1.0
    QML_FILES Main.qml Panel.qml
)
```

`QML_FILES Main.qml Panel.qml` adalah daftar berkas QML modul. Setiap berkas di sini dikompilasi, dimasukkan ke resource, dan **di-lint** oleh target `debuglab_qmllint`.

**Langkah 2: buat `Panel.qml` (cacat disengaja):**

```qml
import QtQuick
import QtQuick.Controls

Item {
    id: root
    width: 200
    height: 100

    property int jumlah: 0

    Rectangle {
        anchors.fill: parent
        colour: "steelblue"

        Item {
            id: dalam
            property int total: jumlah * 2
            onKlikBaru: console.log("halo")
        }
    }

    function tambah() {
        if (jumlah = 5)
            return
        jumlah++
    }
}
```

**Bedah baris yang bermasalah:**
- `import QtQuick.Controls`: diimpor tetapi tidak ada satu pun tipenya yang dipakai.
- `colour:`: salah ketik, properti `Rectangle` yang benar adalah `color`.
- `property int total: jumlah * 2`: `jumlah` milik `root`, tetapi ditulis dari dalam `Item` lain **tanpa menyebut `root`**.
- `onKlikBaru:`: handler memakai pola `on` + nama signal berawalan kapital, tetapi tidak ada signal `klikBaru`.
- `if (jumlah = 5)`: satu tanda `=` berarti **memberi nilai**, bukan membandingkan (itu `===`).

**Langkah 3: buat `Scratch.qml`** (tidak didaftarkan ke CMake, hanya untuk uji lepas):

```qml
import QtQuick
import QtQuick.Kontrol

Item {
    Gambar { }
}
```

Modul `QtQuick.Kontrol` dan tipe `Gambar` tidak ada. Berkas ini akan kita pakai di 12.2.1 dan 12.2.2.

Bangun dulu supaya informasi modul tersedia:

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
```

Build mungkin mencetak peringatan dari compiler QML (Modul 11.5). Itu wajar untuk berkas yang sengaja cacat.

---

## 12.2.1 `qmllint` dan kategori peringatan

> *Inspektur terbaik tak pernah lelah dan tak pernah sungkan.*

**Konsep.** `qmllint` membaca berkas QML, memahami strukturnya, mencocokkannya dengan informasi tipe dari modul di import path, lalu memeriksanya per kategori.

```
 Panel.qml ─▶ [parser: sintaks] ─▶ [resolusi tipe: import path -I, qmldir, *.qmltypes]
                                            │
                                            ▼
                               [pemeriksa per kategori]
              unqualified · unused-imports · missing-property · ...
                                            │
                       tingkat: info │ warning │ error │ disable
                       (CLI menimpa .qmllint.ini, yang menimpa bawaan)
                                            ▼
                         teks ke layar / --json  +  exit code
```

**Menjalankan dan membaca keluaran:**

```bash
"$QTBIN/qmllint" Panel.qml
echo "exit=$?"
```

Bentuk keluarannya kurang lebih seperti ini (kata-kata persisnya bisa berbeda antar versi):

```
Info:    Panel.qml:2:1:   ... [unused-imports]
Warning: Panel.qml:13:9:  ... "colour" ... [missing-property]
Warning: Panel.qml:17:30: ... [unqualified]
Warning: Panel.qml:18:13: ... "onKlikBaru" ... [unqualified]
Warning: Panel.qml:23:13: ... [assignment-in-condition]
```

**Bedah per bagian:**
- `Info:` / `Warning:` / `Error:` adalah tingkat keparahan.
- `Panel.qml:13:9:` adalah berkas, baris, dan kolom.
- `[missing-property]` di ujung adalah **label kategori**, kunci untuk mematikan atau mengubah tingkat peringatan itu.
- `echo "exit=$?"` mencetak exit code perintah terakhir. `0` berarti lolos.

**Tingkat dan exit code.** Ada empat tingkat: `info`, `warning`, `error`, dan `disable`. Menurut dokumentasi 6.12:
- Peringatan `info` (misalnya import tak terpakai) tidak pernah memengaruhi exit code.
- Exit code menjadi non-nol bila jumlah peringatan melebihi batas `--max-warnings`.
- Untuk CI yang ketat, tetapkan `--max-warnings 0` secara eksplisit, lalu buktikan perilakunya di mesin Anda dengan `echo $?`.

**Mengubah tingkat lewat baris perintah:**

```bash
"$QTBIN/qmllint" --unused-imports=error --deprecated=disable Panel.qml
```

- `--unused-imports=error` menaikkan import tak terpakai dari *info* menjadi *error*.
- `--deprecated=disable` mematikan peringatan penggunaan API usang.
- Nama opsi sama dengan label kategori. `qmllint --help` mendaftarkan semuanya.

**Mengubah tingkat secara permanen: `.qmllint.ini`.** `qmllint` mencari berkas ini di folder berkas yang di-lint, lalu naik ke folder induk. Opsi baris perintah mengalahkan isinya, dan `--ignore-settings` mengabaikannya. Contoh profil ketat untuk proyek lab:

```ini
[General]
MaxWarnings=0

[Warnings]
UnqualifiedAccess=error
UnusedImports=warning
MissingProperty=error
UnresolvedType=error
AssignmentInCondition=error
```

**Bedah:**
- `[General]` memuat pengaturan umum. `MaxWarnings=0` artinya nol toleransi.
- `[Warnings]` memuat tingkat tiap kategori. Nilai yang sah: `info`, `warning`, `error`, `disable`.
- Nama kunci di berkas ini **tidak selalu sama** dengan label di pesan. Contohnya label `[unqualified]` menjadi kunci `UnqualifiedAccess`. Sumber kebenarannya adalah hasil `qmllint --write-defaults`, yang menulis berkas lengkap berisi semua kategori. Anggap perintah itu menimpa berkas lama, jadi cadangkan dulu.

**Perbaikan otomatis (*fix-it*).** Sebagian peringatan datang dengan saran perbaikan yang bisa diterapkan:

```bash
git status                     # pastikan pohon kerja bersih
"$QTBIN/qmllint" --only-explicit-categories --ignore-settings \
    --unqualified=warning --fix --dry-run Panel.qml
```

**Bedah:**
- `--only-explicit-categories` hanya mengaktifkan kategori yang disebut eksplisit.
- `--ignore-settings` mengabaikan `.qmllint.ini`.
- `--unqualified=warning` adalah satu-satunya kategori yang kita minta.
- `--fix` menerapkan perbaikan, dan `--dry-run` hanya memperlihatkan hasilnya tanpa mengubah berkas.
- Buang `--dry-run` setelah yakin. Dokumentasi menyarankan memecah perubahan besar per kategori atau per sekelompok berkas.

**Mematikan peringatan di tempat, dengan alasan:**

```qml
Item {
    property string foo
    Item {
        // Disengaja: nilai dibaca dari scope luar (kompatibilitas lama).
        property string bar: foo // qmllint disable unqualified
    }
}
```

- `// qmllint disable unqualified` di akhir baris mematikan satu kategori untuk satu baris.
- Blok: baris `// qmllint disable <kategori>` lalu `// qmllint enable <kategori>`.
- **Selalu sebut kategorinya.** Dokumentasi menyarankan itu dibanding mematikan semua peringatan.
- Semua komentar satu baris yang diawali `qmllint` dianggap direktif, jadi jangan memulai komentar biasa dengan kata itu. Direktif yang salah ejaan dilaporkan oleh kategori `invalid-lint-directive`.

**Menandai komponen atau properti usang sendiri:**

```qml
@Deprecated { reason: "Gunakan NewCustomText" }
Text {
    @Deprecated { reason: "Gunakan newProperty" }
    property int oldProperty
    property int newProperty
}
```

Setiap pemakai tipe atau properti itu akan dapat peringatan `[deprecated]` beserta alasannya. Ini cara resmi memensiunkan API internal tanpa merusak pemakai.

**Keluaran mesin: `--json`.**

```bash
"$QTBIN/qmllint" --json - Panel.qml | jq .
```

- `--json -` menulis JSON ke stdout. Nama berkas biasa menulis ke berkas itu.
- `| jq .` mencetak JSON dengan rapi. `jq` adalah pengolah JSON baris perintah (`sudo pacman -S jq`).
- Dokumentasi hanya menyebut isinya mencakup pesan, lokasi, dan tingkat keparahan. **Skema persisnya tidak dirinci**, jadi periksa dulu dengan `jq .` sebelum membuat skrip yang bergantung pada nama kuncinya.

**Pengecualian terarah untuk context property: `.contextProperties.ini`** (di folder sumber proyek):

```ini
[General]
disableUnqualifiedAccess = "myContextProperty1,myContextProperty2"
warnOnUsage = "myContextProperty3"
disableHeuristic = false
```

- `disableUnqualifiedAccess` mematikan peringatan akses tanpa kualifikasi **hanya** untuk nama-nama itu, lebih halus daripada mematikan `unqualified` seluruhnya.
- `warnOnUsage` malah memberi peringatan setiap kali nama itu dipakai (cocok untuk memburu sisa context property lama).

**Kategori compiler.** Kategori `compiler` (kunci `CompilerWarnings`) memperingatkan kode yang tidak bisa dikompilasi oleh `qmlsc` (Modul 11.5). Kategori ini **mati secara bawaan**. Nyalakan dengan `--compiler warning` atau lewat berkas pengaturan.

**Informasi tipe: `-I`.** Direktori kerja dan import path bawaan Qt sudah dipakai otomatis. Bila proyek Anda punya tipe C++ terdaftar, tambahkan folder build-nya:

```bash
"$QTBIN/qmllint" -I build Main.qml
```

Karena itulah target CMake `all_qmllint` lebih praktis: ia mengisi import path yang benar untuk Anda.

**Linting kode asing dalam sandbox** (pola dasar dengan bubblewrap; sesuaikan bila ada pustaka yang tak ditemukan):

```bash
sudo pacman -S --needed bubblewrap
bwrap --ro-bind /usr /usr --symlink usr/lib /lib --symlink usr/lib /lib64 \
      --symlink usr/bin /bin --proc /proc --dev /dev --tmpfs /tmp \
      --unshare-all --die-with-parent \
      --ro-bind "$PWD" /work --chdir /work \
      /usr/lib/qt6/bin/qmllint Scratch.qml
```

**Bedah:**
- `--ro-bind /usr /usr` memasang `/usr` **hanya-baca** di dalam sandbox.
- `--symlink ...` membuat tautan `/lib`, `/lib64`, `/bin` seperti pada Arch.
- `--proc`, `--dev`, `--tmpfs /tmp` memberi `/proc`, `/dev`, dan `/tmp` minimal.
- `--unshare-all` memutus namespace (termasuk jaringan), dan `--die-with-parent` mematikan sandbox bila induknya mati.
- `--ro-bind "$PWD" /work --chdir /work` memberi kode yang diperiksa **hanya-baca** di `/work`.

**Pilihan lain untuk tujuan yang sama:**

| Opsi | Tujuan |
|---|---|
| `qmllint berkas.qml` | Pemeriksaan cepat satu berkas |
| `cmake --build build --target all_qmllint` | Seluruh proyek dengan import path yang benar |
| `qmllint --json - ...` | Integrasi skrip dan CI |
| `qmllint --fix --dry-run ...` | Pratinjau perbaikan otomatis |
| `qmlls` (12.2.4) | Umpan balik waktu nyata di editor |

---

## 12.2.2 Peringatan paling sering

> *Mengenal kesalahan umum berarti mengenal peta ranjau.*

**Peta kategori (dipilih dari katalog resmi):**

| Kelompok | Label contoh | Arti ringkas |
|---|---|---|
| Tipe dan impor | `import`, `unresolved-type`, `missing-type`, `unused-imports`, `duplicate-import` | Modul tak ditemukan, tipe tak dikenal, import berlebih |
| Properti dan binding | `missing-property`, `read-only-property`, `required`, `duplicate-property-binding`, `incompatible-type`, `alias-cycle`, `stale-property-read` | Salah ketik, menulis properti read-only, `required` belum diisi, tipe tak cocok |
| Lingkup dan sinyal | `unqualified`, `signal-handler-parameters`, `signal-handler-name-clash`, `access-singleton-via-object`, `context-properties`, `shadow`, `id-shadows-member` | Dari mana nama berasal, kecocokan handler |
| Kualitas JavaScript | `assignment-in-condition`, `equality-type-coercion`, `with`, `eval`, `unreachable-code`, `var-used-before-declaration`, `unterminated-case`, `use-proper-function` | Jebakan bahasa |
| Deprecation | `deprecated` | API yang ditandai usang |
| Plugin Qt Quick | berawalan `Quick.` | Aturan khusus Qt Quick (anchors, layout, warna, dan seterusnya) |
| Compiler | `compiler` | Kode yang tak bisa dikompilasi `qmlsc` (mati bawaan) |

Daftar lengkap dengan halaman penjelasan tiap kategori ada di katalog resmi (lihat Referensi).

**Perbaikan untuk berkas lab, satu per satu:**

**(a) `[unused-imports]`.** Hapus `import QtQuick.Controls`. Bawaannya hanya info. Naikkan ke warning atau error di `.qmllint.ini` bila ingin ditegakkan.

**(b) `[missing-property]`.** Ganti `colour` menjadi `color`. Kegagalan seperti ini di runtime hanya muncul sebagai pesan `Cannot assign to non-existent property` saat objek dibuat (12.1.2). Linter menangkapnya tanpa menjalankan apa pun.

**(c) `[assignment-in-condition]`.** Ganti ke perbandingan:

```qml
function tambah() {
    if (jumlah === 5)       // === membandingkan nilai DAN tipe
        return
    jumlah++
}
```

`=` memberi nilai (hasil kondisi selalu "benar" untuk angka bukan nol), `==` membandingkan dengan konversi tipe diam-diam, `===` membandingkan tegas. Gunakan `===` kecuali Anda punya alasan kuat.

**(d) `[unqualified]` pada binding.** Ini kategori yang paling sering muncul. Dokumentasi menyebut alasannya: kode jadi lebih sulit dibaca dan **menghambat performa**. Ada tiga cara memperbaikinya:

```qml
// Cara A: sebut id pemiliknya
Item {
    id: dalam
    property int total: root.jumlah * 2
}
```

```qml
// Cara B: jadikan kebutuhan itu eksplisit lewat required property
// Counter.qml
import QtQuick
Item {
    required property int jumlah          // pemakai WAJIB mengisi
    property int total: jumlah * 2        // milik sendiri: aman
}
// pemakaian di Panel.qml
Counter { jumlah: root.jumlah }
```

```qml
// Cara C: terima nilai lewat properti biasa lalu ikat dari luar
Item {
    property int jumlahLuar: 0
    property int total: jumlahLuar * 2
}
// pemakaian
Item { jumlahLuar: root.jumlah }
```

Panduan penulisan Qt menyatakan `required property` lebih baik daripada akses tanpa kualifikasi karena lebih cepat dan memungkinkan manusia maupun alat menalar tipe properti dari luar.

**(e) `[unqualified]` pada handler yang tak punya signal.** Hapus `onKlikBaru` atau deklarasikan signalnya:

```qml
Item {
    id: dalam
    signal klikBaru
    onKlikBaru: console.log("halo")
}
```

Aturan nama: `onHelloWorld` menangani signal `helloWorld`.

**(f) Variasi ketiga `[unqualified]`: scope attached/grouped tak dikenal.** Contohnya `Item.helloAttached: 44`. Tipe attached atau grouped yang tak ditemukan dapat membuat komponen tak terbentuk (menjadi `null`) di runtime. Penyebabnya biasanya salah ketik atau modul tak terpasang.

**(g) Variasi keempat: handler implisit di `Connections` (usang).**

```qml
// Usang
Connections {
    target: root
    onMyIntChanged: console.log("baru", myInt)
}
// Dianjurkan
Connections {
    target: root
    function onMyIntChanged() { console.log("baru", myInt) }
}
```

**(h) Tipe tidak dikenal dan import gagal (`Scratch.qml`).**

```bash
"$QTBIN/qmllint" Scratch.qml
```

Anda akan melihat label `[import]` (modul tidak ditemukan) dan `[unresolved-type]` (tipe tak dikenal). Penyebab dan solusinya:

| Penyebab | Solusi |
|---|---|
| Salah ketik nama modul atau tipe | Perbaiki ejaan |
| Modul belum terpasang | Pasang paket Qt yang sesuai (Arch: `pacman -Ss qt6-`) |
| Modul proyek sendiri belum dibangun | `cmake --build build` dulu |
| Import path tak diketahui alat | Tambahkan `-I <folder>` |

Satu kesalahan import dapat memicu banyak peringatan turunan. Perbaiki **yang pertama** dulu, lalu jalankan ulang.

---

## 12.2.3 `qmlformat`

> *Gaya yang seragam membebaskan pikiran untuk hal yang penting.*

**Konsep.** `qmlformat` menulis ulang berkas QML sesuai konvensi penulisan QML. Hasilnya diff yang lebih kecil, review yang berfokus pada logika, dan tidak ada perdebatan soal spasi.

**Perilaku dasar:**
- Tanpa opsi, hasil dicetak ke **stdout** dan berkas asli tidak disentuh.
- Dengan `-i` (`--inplace`) berkas ditimpa.

**Contoh berkas berantakan `Messy.qml`:**

```qml
import QtQuick
Item{
id:root; width:100
    property int a:1
        Rectangle{color:"red";width:10;height:10}
function f(){return a+1}
}
```

```bash
"$QTBIN/qmlformat" Messy.qml
```

Hasilnya kurang lebih (spasi dan baris kosong bisa sedikit berbeda antar versi):

```qml
import QtQuick

Item {
    id: root
    width: 100
    property int a: 1
    Rectangle {
        color: "red"
        width: 10
        height: 10
    }
    function f() {
        return a + 1;
    }
}
```

**Yang berubah:** spasi di sekitar `{` dan `:`, satu pengikatan per baris, indentasi seragam, dan titik koma pada pernyataan JavaScript (bawaannya `always`). **Urutan atribut tetap**, kecuali Anda meminta pengurutan.

**Opsi penting** (dari daftar resmi):

| Opsi | Kunci di `.qmlformat.ini` | Bawaan | Tujuan |
|---|---|---|---|
| `-i`, `--inplace` | n/a | mati | Tulis ke berkas, bukan stdout |
| `-F <berkas>` | n/a | n/a | Format semua berkas yang tercantum dalam daftar |
| `-w`, `--indent-width` | `IndentWidth` | 4 | Lebar indentasi |
| `-t`, `--tabs` | `UseTabs` | mati | Pakai tab |
| `-W`, `--column-width` | `MaxColumnWidth` | -1 (tanpa pemotongan) | Potong baris panjang |
| `-n`, `--normalize` | `NormalizeOrder` | mati | Urutkan atribut sesuai pedoman |
| `--group-attributes-together` | `GroupAttributesTogether` | mati | Kelompokkan atribut tanpa mengurutkan nama |
| `--objects-spacing`, `--functions-spacing` | `ObjectsSpacing`, `FunctionsSpacing` | mati | Baris kosong antar objek dan fungsi (butuh `-n` atau `--group-attributes-together`) |
| `-S`, `--sort-imports` | `SortImports` | mati | Urutkan import (bisa mengubah makna bila satu nama ada di beberapa modul) |
| `--semicolon-rule` | `SemicolonRule` | `always` | `always` atau `essential` (buang titik koma yang tak perlu) |
| `--write-defaults` | n/a | n/a | Tulis `.qmlformat.ini` default (**menimpa** yang lama) |
| `--output-options` | n/a | n/a | Cetak semua opsi, nilai bawaan, dan petunjuk nilainya |
| `--ignore-settings` | n/a | n/a | Abaikan berkas pengaturan |

**Urutan "normalize" mengikuti pedoman.** Pedoman Qt menyusun atribut objek dalam urutan: `id`, deklarasi properti, deklarasi signal, fungsi JavaScript, properti objek, lalu objek anak. Opsi `-n` menyusun berkas Anda ke pola itu dan mengurutkan properti, signal, dan fungsi menurut nama. Urutan objek anak di dalam sebuah objek tidak berubah (penting karena memengaruhi urutan tumpuk `z`). Opsi `--group-attributes-together` hanya mengelompokkan tanpa mengurutkan, dan mengalahkan `-n` bila keduanya dipakai.

**Berkas pengaturan.** Taruh `.qmlformat.ini` di proyek atau folder induknya. Hasilkan contoh dengan `--write-defaults`. Kunci-kuncinya sama dengan kolom di tabel di atas. Bentuk yang saya perkirakan (verifikasi dengan `--write-defaults`):

```ini
[General]
IndentWidth=4
GroupAttributesTogether=true
ObjectsSpacing=true
FunctionsSpacing=true
SemicolonRule=essential
```

**Memformat banyak berkas:**

```bash
git ls-files -z -- '*.qml' | xargs -0 "$QTBIN/qmlformat" -i
```

**Bedah:**
- `git ls-files -z -- '*.qml'` mendaftar berkas QML yang dilacak git, dipisah karakter NUL (`-z`) supaya nama berspasi aman.
- `| xargs -0` membaca daftar NUL itu dan memanggil `qmlformat -i` dengan berkas-berkas tersebut.

Alternatif: simpan daftar nama di `FileList.txt` lalu jalankan `qmlformat -F FileList.txt`. Opsi `-F` memformat **di tempat** dan mengabaikan argumen posisi. Entri yang tak valid dilaporkan, sisanya tetap diproses.

**Memeriksa format tanpa mengubah (karena tidak ada `--check`):**

```bash
# Cara 1: bandingkan keluaran dengan berkas aslinya
"$QTBIN/qmlformat" Main.qml | diff -u Main.qml - && echo rapi || echo "perlu diformat"

# Cara 2: format di tempat lalu cek apakah git melihat perubahan
git ls-files -z -- '*.qml' | xargs -0 "$QTBIN/qmlformat" -i
git diff --exit-code    # exit 0 = sudah rapi, 1 = ada yang berubah
```

- `diff -u A -` membandingkan berkas A dengan stdin (`-`). Hasil `0` berarti identik.
- Cara 2 lebih ringkas di CI, tetapi memodifikasi pohon kerja (jalankan di salinan bersih).

**Melindungi bagian yang sengaja disusun tangan:**

```qml
// qmlformat off
property var matriks: [
    1, 0, 0,
    0, 1, 0,
    0, 0, 1
]
// qmlformat on
```

- Direktif harus berdiri sendiri di satu baris, dan tidak boleh bersarang.
- Direktif **diabaikan** pada mode normalisasi, saat `sortImports` aktif, atau saat opsi lain yang menyusun ulang dokumen dipakai. Dalam kasus itu format selalu diterapkan.

**Jebakan tim: diff raksasa saat pertama kali memformat.** Lakukan sekali dalam commit tersendiri yang hanya berisi format, lalu catat hash-nya agar `git blame` tidak menyalahkan commit format:

```bash
git commit -am "format: qmlformat seluruh proyek"
git rev-parse HEAD >> .git-blame-ignore-revs
git config blame.ignoreRevsFile .git-blame-ignore-revs
```

**Pilihan lain untuk tujuan yang sama:**

| Opsi | Tujuan |
|---|---|
| `qmlformat berkas.qml` | Pratinjau di stdout |
| `qmlformat -i ...` | Terapkan format |
| `qmlformat -n ...` | Standardisasi urutan atribut (ubahan besar) |
| `qmlformat --group-attributes-together ...` | Urutan lebih ringan, tanpa pengurutan nama |
| Format-on-save lewat `qmlls` (12.2.4) | Otomatis di editor |

---

## 12.2.4 `qmlls` di editor

> *Masukan instan adalah guru yang paling sabar.*

**Konsep.** *Language Server Protocol* (LSP) adalah bahasa bersama antara editor dan server bahasa. Anda mengonfigurasi `qmlls` sekali, lalu editor apa pun yang mendukung LSP mendapat kemampuan yang sama.

```
 Editor (nvim / helix / ...) ◄── LSP (JSON-RPC) ──► qmlls ──┬─ qmllint   (diagnostik)
                                                            ├─ qmlformat (format)
                                                            ├─ info tipe dari build dir
                                                            └─ [opsional] memicu cmake bila tipe C++ berubah
```

**Kemampuan** (daftar resmi): melengkapi kode otomatis, menampilkan peringatan qmllint, lompat ke definisi, mencari pemakaian, mengganti nama variabel dan objek, memformat berkas, dan menampilkan petunjuk dokumentasi Qt.

**Lokasi biner di Arch:** `qmlls6` (lihat 12.2.C).

**Memberi tahu `qmlls` letak build dir.** `qmlls` memakai informasi build untuk menemukan modul QML proyek Anda. Pilihan, dari prioritas tertinggi ke terendah:
1. Notifikasi LSP `$/addBuildDirs` (dipakai klien yang mendukungnya).
2. Opsi `--build-dir <folder>`.
3. Variabel lingkungan `QMLLS_BUILD_DIRS`.
4. Berkas `.qmlls.ini` di root proyek.

Catatan versi: `QT_QML_GENERATE_QMLLS_INI` (yang membuat `.qmlls.ini` otomatis di folder sumber) dinyatakan usang sejak Qt 6.10 tanpa pengganti, dan entri `buildDir`, `docDir`, `importPaths` di `.qmlls.ini` tak lagi wajib sejak 6.10. Untuk Qt di bawah 6.10, berkas yang dihasilkan itu valid hanya untuk konfigurasi saat ini dan sebaiknya diabaikan git:

```
# .gitignore
**/.qmlls.ini
```

Pola `**/` perlu karena berkas itu dibuat di setiap subfolder yang mendefinisikan modul QML.

**Neovim (0.11 ke atas, API `vim.lsp.config`):**

```lua
vim.lsp.config('qmlls', {
  cmd = { 'qmlls6' },
  filetypes = { 'qml', 'qmljs' },
  root_markers = { '.qmlls.ini', 'CMakeLists.txt', '.git' },
})
vim.lsp.enable('qmlls')
```

**Bedah:**
- `vim.lsp.config('qmlls', {...})` mendefinisikan konfigurasi server bernama `qmlls`.
- `cmd` adalah perintah yang dijalankan. Di Arch namanya `qmlls6`.
- `filetypes` adalah jenis berkas tempat server aktif.
- `root_markers` adalah berkas penanda akar proyek (folder pertama yang memuat salah satunya).
- `vim.lsp.enable('qmlls')` mengaktifkannya.

Untuk build dir, cara paling bersih bagi pengguna terminal adalah variabel lingkungan per proyek, misalnya lewat `direnv`:

```bash
# .envrc  (lalu: direnv allow)
export QMLLS_BUILD_DIRS="$PWD/build"
```

Verifikasi: buka `Panel.qml`, lalu `:checkhealth vim.lsp`. Peringatan di editor harus sama dengan keluaran `qmllint`. Bila memakai `nvim-lspconfig` versi lama, konfigurasi setara tersedia lewat `lspconfig.qmlls.setup({ cmd = { 'qmlls6' } })`.

**Helix** (`~/.config/helix/languages.toml`):

```toml
[language-server.qmlls]
command = "qmlls6"

[[language]]
name = "qml"
language-servers = ["qmlls"]
```

Periksa dengan `hx --health qml`.

**Editor lain:** Qt Creator (memakai `qmlls` bawaan), VS Code (ekstensi Qt), Emacs (eglot atau lsp-mode), Kate. Semuanya hanya perlu tahu perintahnya dan lokasi build dir.

**Pemicu CMake otomatis dan keamanan.** Dokumentasi menyatakan `qmlls` mencoba membangun ulang modul QML lewat CMake bila kode C++ yang mendefinisikan tipe QML berubah. Matikan dengan:
- opsi `--no-cmake-calls`,
- variabel `QMLLS_NO_CMAKE_CALLS`,
- atau `no-cmake-calls=true` di `.qmlls.ini`.

Pengaturan jumlah proses: `--cmake-jobs N` atau `QMLLS_CMAKE_JOBS`.

**Analisis saya:** CMake dapat menjalankan perintah apa pun yang tertulis di `CMakeLists.txt`. Membuka repositori yang tidak Anda percayai di editor yang `qmlls`-nya boleh memicu CMake sama berisikonya dengan membangun repositori itu. Untuk kode asing, jalankan dengan `--no-cmake-calls`, atau lakukan dalam sandbox (bagian 12.2.1).

**Keterbatasan yang dinyatakan dokumentasi:** `qmlls` masih dalam pengembangan. Ia belum melengkapi kode pada berkas QML yang sedang tidak valid dan belum melengkapi context property. Ia juga dapat memberi peringatan palsu pada proyek qmake atau registrasi tipe imperatif, proyek yang belum dibangun, dan modul yang tak mengikuti pedoman modul QML modern.

**Pilihan lain:**

| Opsi | Tujuan |
|---|---|
| Qt Creator | Integrasi paling lengkap, GUI |
| Neovim atau Helix + `qmlls6` | Alur terminal murni |
| `QMLLS_BUILD_DIRS` per proyek | Mengganti build dir tanpa menyentuh konfigurasi editor |
| `--no-cmake-calls` | Mode aman untuk kode asing |

---

## 12.2.5 Analisis statis C++

> *Compiler yang cerewet adalah sahabat yang jujur.*

**Konsep.** Sisi C++ proyek Qt (Fase 10) punya tiga lapis penjaga: peringatan compiler, `clang-tidy`, dan clazy yang paham Qt.

```
 kode C++ ─▶ compiler (-Wall -Wextra ...)   ─▶ peringatan seketika saat build
          ─▶ clang-tidy (compile_commands)   ─▶ bug, performa, modernisasi
          ─▶ clazy (compile_commands/plugin) ─▶ aturan khusus Qt (connect, QString, container)
```

**Lapis 1: peringatan compiler.** Tambahkan ke `CMakeLists.txt`:

```cmake
target_compile_options(debuglab PRIVATE
    $<$<CXX_COMPILER_ID:GNU,Clang>:-Wall -Wextra -Wpedantic -Wshadow>)

target_compile_definitions(debuglab PRIVATE
    QT_DISABLE_DEPRECATED_UP_TO=0x060800)
```

**Bedah:**
- `$<$<CXX_COMPILER_ID:GNU,Clang>:...>` menerapkan opsi hanya bila compiler adalah GCC atau Clang.
- `-Wall` dan `-Wextra` menyalakan kumpulan peringatan umum. `-Wpedantic` menegakkan standar bahasa. `-Wshadow` memperingatkan variabel yang menutupi variabel lain.
- `QT_DISABLE_DEPRECATED_UP_TO=0x060800` menyingkirkan API Qt yang usang sampai 6.8 dari build Anda. Formatnya heksadesimal `0xMMmmpp`, artinya 6.8.0. Akibatnya siapa pun yang menambah pemakaian API usang langsung tahu lewat error kompilasi. Dokumentasi memperingatkan tingkat deprecation harus **konsisten di seluruh biner** supaya tidak ada galat linker.
- Makro pendamping: `QT_WARN_DEPRECATED_UP_TO` membatasi peringatan usang hanya sampai versi tertentu, berguna saat Anda belum siap menangani semua peringatan sekaligus. `QT_NO_DEPRECATED_WARNINGS` menekan peringatannya.

Opsional lain (periksa dulu efeknya pada kode Anda): `QT_NO_CAST_FROM_ASCII`, `QT_NO_CAST_TO_ASCII` (konversi `QString` implisit jadi galat), `QT_NO_KEYWORDS` (wajib `Q_SIGNALS`/`Q_SLOTS`/`Q_EMIT`), dan `QT_NO_FOREACH`. Semuanya mengubah *cara menulis* kode, jadi aktifkan satu per satu.

**Uji coba.** Tambahkan sementara ke `main.cpp`:

```cpp
#include <QTimer>
// ...
    int tidakDipakai = 42;                                                  // -Wunused-variable
    QTimer timer;
    QObject::connect(&timer, SIGNAL(timeout()), &app, SLOT(quit()));        // gaya lama
```

Bangun ulang: compiler mencetak peringatan `unused variable`. Sisi `connect` string-based akan jadi sasaran clazy di bawah.

**Lapis 2: `clang-tidy` lewat compilation database.**

```bash
sudo pacman -S --needed clang
cmake -S . -B build -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
cmake --build build
clang-tidy -p build main.cpp --extra-arg=-Wno-unknown-warning-option
```

**Bedah:**
- `CMAKE_EXPORT_COMPILE_COMMANDS=ON` membuat `build/compile_commands.json`, daftar perintah kompilasi setiap berkas. Format ini adalah *JSON compilation database* standar alat Clang.
- Bangun dulu, karena berkas hasil moc dan autogen harus sudah ada agar `#include` terselesaikan.
- `clang-tidy -p build main.cpp` menganalisis `main.cpp` memakai opsi dari database di folder `build`.
- `--extra-arg=-Wno-unknown-warning-option` menenangkan Clang jika database memuat flag GCC yang tidak dikenalnya.

Konfigurasi `.clang-tidy` di akar proyek:

```yaml
Checks: >
  -*,
  bugprone-*,
  performance-*,
  modernize-use-override,
  -bugprone-easily-swappable-parameters
WarningsAsErrors: ''
```

- `-*` mematikan semua pemeriksaan, lalu yang sesudahnya dinyalakan.
- `bugprone-*` dan `performance-*` menyalakan kelompoknya. Awalan `-` pada `-bugprone-easily-swappable-parameters` mematikan satu pemeriksaan yang berisik.
- `WarningsAsErrors: ''` berarti tidak ada yang menggagalkan build. Ubah ke `'*'` bila ingin ketat.
- Cek apakah paket Anda membawa `clang-tidy`: `pacman -Ql clang | grep clang-tidy`.

Opsi integrasi: `-DCMAKE_CXX_CLANG_TIDY=clang-tidy` menjalankannya otomatis pada setiap kompilasi (lebih lambat), atau `run-clang-tidy` (skrip paralel dari paket Clang).

**Lapis 3: clazy (khusus Qt).**

```bash
sudo pacman -S --needed clazy      # verifikasi: pacman -Si clazy
clazy-standalone -checks=level1 -p build main.cpp
```

- `clazy-standalone` berjalan di atas `compile_commands.json` seperti `clang-tidy`, tanpa membangun aplikasi.
- Pemeriksaan clazy dibagi dalam level: level0 sangat stabil dan hampir tanpa alarm palsu, level1 adalah bawaan dengan sedikit lebih banyak alarm palsu. Tanpa konfigurasi, level0 dan level1 dijalankan.
- Pilih pemeriksaan lewat `-checks=...` atau variabel `CLAZY_CHECKS`, contohnya `export CLAZY_CHECKS="level0,no-qenums"`.
- Pada kode uji di atas, clazy menyorot `SIGNAL`/`SLOT` berbasis string (pemeriksaan `old-style-connect`). Perbaikannya:

```cpp
QObject::connect(&timer, &QTimer::timeout, &app, &QCoreApplication::quit);
```

Bentuk ini diperiksa **saat kompilasi**: salah nama signal langsung jadi galat, bukan peringatan di runtime.

- Clazy juga bisa dipakai sebagai plugin untuk `clang-tidy`, dengan pemeriksaan yang diawali `clazy-` (misalnya `-checks=clazy-qdatetime-utc`).
- `export-fixes` menulis saran perbaikan ke berkas YAML untuk diterapkan alat lain.

**Pilihan alat dan tujuannya:**

| Alat | Tujuan | Catatan |
|---|---|---|
| `-Wall -Wextra -Wpedantic -Wshadow` | Umpan balik instan saat build | Gratis, selalu nyalakan |
| `-Werror` | Gagalkan build pada peringatan | Pakai di CI, bukan saat belajar |
| `clang-tidy` | Bug, performa, modernisasi umum | Butuh `compile_commands.json` |
| `clazy-standalone` | Aturan khusus Qt | Mulai dari level0 dan level1 |
| ASan/UBSan (12.1.6) | Bug runtime memori dan UB | Analisis dinamis, melengkapi statis |
| `cppcheck` | Analisis lain, tanpa Clang | Pilihan tambahan |
| `gcc -fanalyzer` | Analisis jalur GCC | Dukungan C++ masih terbatas pada banyak versi |

---

## 12.2.6 Integrasi ke build dan hook git

> *Disiplin yang diotomatiskan menjadi kebiasaan tanpa usaha.*

**Konsep.** Aturan yang bergantung pada ingatan manusia akan dilanggar. Satu skrip pemeriksa dijalankan dari tiga tempat: tangan Anda, hook git, dan CI.

```
        ┌───────────────┐
 tangan │               │
 hook ──┼─▶ tools/check.sh ─▶ qmlformat (cek)  ─▶ gagal bila ada diff
 CI ────┤               │     all_qmllint      ─▶ gagal bila ada peringatan
        └───────────────┘
```

**Skrip pemeriksa `tools/check.sh`:**

```bash
#!/usr/bin/env bash
# Satu pintu masuk untuk lokal, hook git, dan CI
set -euo pipefail

QTBIN="${QTBIN:-/usr/lib/qt6/bin}"   # sesuaikan bila Qt Anda di tempat lain
BUILD="${BUILD:-build}"

cd "$(git rev-parse --show-toplevel)"
rc=0

echo "==> qmlformat (pemeriksaan)"
while IFS= read -r -d '' f; do
    if ! "$QTBIN/qmlformat" "$f" | diff -u --label "$f" --label "$f (rapi)" "$f" -; then
        rc=1
    fi
done < <(git ls-files -z -- '*.qml')

echo "==> qmllint (seluruh modul)"
cmake --build "$BUILD" --target all_qmllint || rc=1

exit "$rc"
```

**Bedah kata per kata:**
- `#!/usr/bin/env bash` memilih interpreter bash.
- `set -euo pipefail`: `-e` berhenti saat ada perintah gagal, `-u` galat bila memakai variabel yang belum diset, `-o pipefail` menganggap pipa gagal jika salah satu bagiannya gagal.
- `${QTBIN:-/usr/lib/qt6/bin}` memakai nilai variabel, atau bawaan setelah `:-` bila kosong.
- `cd "$(git rev-parse --show-toplevel)"` pindah ke akar repo.
- Loop `while ... read -r -d ''` membaca nama berkas satu per satu dari daftar bertanda NUL, aman untuk nama aneh.
- Blok `if ! qmlformat ... | diff ...` menandai kegagalan bila format berbeda, sambil mencetak diff yang menunjukkan apa yang perlu diubah.
- `cmake --build ... --target all_qmllint || rc=1` menjalankan lint seluruh proyek dan menandai gagal bila perlu.
- `exit "$rc"` mengembalikan 0 (lolos) atau 1 (gagal).

Jadikan `.qmllint.ini` ketat dari 12.2.1 (`MaxWarnings=0`) agar target `all_qmllint` benar-benar menggagalkan pemeriksaan pada peringatan.

**Hook git** (disimpan di repo supaya seluruh tim memakainya):

```bash
mkdir -p .githooks
cat > .githooks/pre-commit <<'EOF'
#!/usr/bin/env bash
exec "$(git rev-parse --show-toplevel)/tools/check.sh"
EOF
chmod +x .githooks/pre-commit tools/check.sh
git config core.hooksPath .githooks
```

**Bedah:**
- `<<'EOF' ... EOF` adalah *here-document*. Tanda kutip tunggal di `'EOF'` mencegah shell menafsirkan isinya.
- `exec` menggantikan proses hook dengan skrip pemeriksa, sehingga exit code-nya langsung menjadi exit code hook.
- `chmod +x` membuat berkas dapat dijalankan.
- `git config core.hooksPath .githooks` memberi tahu git untuk memakai folder itu sebagai folder hook. Pengaturan ini lokal per klon, jadi setiap anggota tim menjalankannya sekali.

**Batasan jujur hook ini:** skrip memeriksa **pohon kerja**, bukan isi yang di-*stage*. Jika Anda mengubah berkas, men-stage sebagian, lalu commit, yang diperiksa bisa berbeda dari yang tercommit. Perbaikannya: jalankan `git stash --keep-index` sebelum dan `git stash pop` sesudah, atau gunakan kerangka seperti `pre-commit` yang menangani hal ini.

**Alternatif: kerangka `pre-commit`** (`.pre-commit-config.yaml`):

```yaml
repos:
  - repo: local
    hooks:
      - id: qmlformat
        name: qmlformat
        entry: /usr/lib/qt6/bin/qmlformat -i
        language: system
        files: '\.qml$'
      - id: qmllint
        name: qmllint
        entry: /usr/lib/qt6/bin/qmllint --max-warnings 0
        language: system
        files: '\.qml$'
```

Hook `qmlformat -i` yang mengubah berkas membuat commit gagal sekali supaya Anda meninjau dan menambahkan perubahannya.

**CI.** Pakai skrip yang sama:

```bash
BUILD=build ./tools/check.sh
```

Dua catatan keamanan untuk CI:
- Dokumentasi `qmlformat` secara khusus menyebut CI publik sebagai contoh yang perlu sandbox saat memproses kode tidak tepercaya. Untuk kontribusi dari fork, jalankan pemeriksaan di kontainer tanpa rahasia dan tanpa jaringan.
- Jangan beri akses token atau rahasia ke job yang menjalankan `qmllint`, `qmlformat`, atau build dari kode yang belum diulas.

**Pilihan integrasi dan tujuannya:**

| Opsi | Tujuan |
|---|---|
| `cmake --build build --target all_qmllint` | Lint seluruh proyek di build lokal |
| `tools/check.sh` | Satu definisi pemeriksaan untuk semua tempat |
| `.githooks/pre-commit` | Menolak commit yang tidak rapi sejak di mesin Anda |
| `pre-commit` (kerangka) | Hook yang menangani berkas ter-*stage* dengan benar |
| `--json` + `jq` | Laporan atau anotasi di CI |
| `.git-blame-ignore-revs` | Melindungi riwayat dari commit format massal |

---

## D. Terminologi esensial

| Istilah | Arti dan contoh |
|---|---|
| Analisis statis | Memeriksa kode tanpa menjalankannya. Contoh: `qmllint`. |
| Linter | Alat yang mencari kesalahan dan praktik buruk. |
| Formatter | Alat yang menyeragamkan tata letak tanpa mengubah makna. |
| Language server (LSP) | Proses yang menyediakan diagnostik dan navigasi ke editor lewat protokol standar. |
| Diagnostik | Pesan dari alat, di editor berupa garis bergelombang atau daftar masalah. |
| Info, warning, error | Tiga tingkat keparahan. Peringatan `info` tak memengaruhi exit code. |
| Label kategori | Teks `[unqualified]` di akhir pesan. Kunci untuk mengubah atau mematikan peringatan. |
| Fix-it | Saran perbaikan otomatis yang dapat diterapkan dengan `--fix`. |
| False positive / negative | Alarm palsu, dan bug yang lolos. |
| Akses tanpa kualifikasi | Memakai properti objek lain tanpa menyebut `id` pemiliknya. |
| Required property | Properti yang wajib diisi pemakai. Bila tidak, komponen gagal dibuat. |
| Import path | Folder tempat QML mencari modul. Dipakai `qmllint` untuk informasi tipe. |
| Compilation database | `compile_commands.json`, daftar perintah kompilasi setiap berkas. |
| Normalisasi | Menyusun ulang atribut sesuai pedoman (`qmlformat -n`). |
| Sandbox | Lingkungan terisolasi untuk menjalankan alat pada kode yang tak dipercaya. |
| Hook git | Skrip yang dijalankan git pada kejadian tertentu (mis. sebelum commit). |
| Exit code | Angka yang dikembalikan program: 0 sukses, selain itu gagal. |
| Baseline nol peringatan | Kebijakan: keadaan bersih adalah kondisi bawaan, bukan target. |

## E. Hubungan dengan modul lain

```
 Prasyarat                           Modul 12.2                 Lanjutan
 ─────────                           ──────────                 ────────
 8.1 Modul QML, URI, import    ─┐
 8.3 Struktur proyek & CMake   ─┤
 8.4 Konvensi & linting dasar  ─┼─▶  Analisis Statis &  ───────┬─▶ 12.3 Qt Quick Test
 10.x Interop C++ (target      ─┤    Pemformatan               │   (bug yang lolos jadi tes)
      clang-tidy dan clazy)    ─┤                              └─▶ 12.4 CI, headless, kualitas
 11.5 Kompilasi QML (qmlsc)    ─┤
 12.1 Debugging QML            ─┘
```

- **8.4** memperkenalkan konvensi dan linting dasar. Di sini dua-duanya diotomatiskan dan diperketat.
- **11.5**: kategori `compiler` dan alasan `unqualified` menghambat performa berakar di compiler QML.
- **12.1**: log menemukan bug yang *sudah terjadi*, lint mencegah yang *belum*.
- **12.3 dan 12.4**: lint tidak menggantikan tes. `tools/check.sh` menjadi satu langkah di pipeline CI yang dirancang di 12.4.

## F. Sumber referensi

**QML tooling (Qt 6.12)**
- qmllint: https://doc.qt.io/qt-6/qtqml-tooling-qmllint.html
- Katalog peringatan qmllint: https://doc.qt.io/qt-6/qmllint-warnings-and-errors.html
- Peringatan `unqualified`: https://doc.qt.io/qt-6/qmllint-warnings-and-errors-unqualified.html
- Peringatan `unused-imports`: https://doc.qt.io/qt-6/qmllint-warnings-and-errors-unused-imports.html
- Peringatan `missing-property`: https://doc.qt.io/qt-6/qmllint-warnings-and-errors-missing-property.html
- Peringatan `assignment-in-condition`: https://doc.qt.io/qt-6/qmllint-warnings-and-errors-assignment-in-condition.html
- Peringatan `unresolved-type`: https://doc.qt.io/qt-6/qmllint-warnings-and-errors-unresolved-type.html
- qmlformat: https://doc.qt.io/qt-6/qtqml-tooling-qmlformat.html
- QML Language Server: https://doc.qt.io/qt-6/qtqml-tooling-qmlls.html
- `QT_QML_GENERATE_QMLLS_INI`: https://doc.qt.io/qt-6/cmake-variable-qt-qml-generate-qmlls-ini.html
- `qt_add_qml_module` (termasuk bagian linting): https://doc.qt.io/qt-6/qt-add-qml-module.html
- QML Coding Conventions: https://doc.qt.io/qt-6/qml-codingconventions.html
- QML Script Compiler (`qmlsc`): https://doc.qt.io/qt-6/qtqml-qml-script-compiler.html
- Type Description Files: https://doc.qt.io/qt-6/qtqml-modules-qmldir.html#type-description-files

**C++ dan Qt**
- Qt Deprecation Macros: https://doc.qt.io/qt-6/qtdeprecationmarkers.html
- Makro global Qt (`QT_NO_KEYWORDS`, dll.): https://doc.qt.io/qt-6/qtglobal.html
- Clazy: https://github.com/KDE/clazy
- clang-tidy: https://clang.llvm.org/extra/clang-tidy/
- JSON Compilation Database: https://clang.llvm.org/docs/JSONCompilationDatabase.html
- `CMAKE_EXPORT_COMPILE_COMMANDS`: https://cmake.org/cmake/help/latest/variable/CMAKE_EXPORT_COMPILE_COMMANDS.html
- `CMAKE_<LANG>_CLANG_TIDY`: https://cmake.org/cmake/help/latest/variable/CMAKE_LANG_CLANG_TIDY.html
- Opsi peringatan GCC: https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html
- Referensi diagnostik Clang: https://clang.llvm.org/docs/DiagnosticsReference.html

**Editor, git, dan sandbox**
- Language Server Protocol: https://microsoft.github.io/language-server-protocol/
- Neovim LSP: https://neovim.io/doc/user/lsp.html
- Helix, konfigurasi bahasa: https://docs.helix-editor.com/languages.html
- githooks: https://git-scm.com/docs/githooks
- `git config` (`core.hooksPath`, `blame.ignoreRevsFile`): https://git-scm.com/docs/git-config
- pre-commit: https://pre-commit.com
- bubblewrap: https://github.com/containers/bubblewrap
- jq: https://github.com/jqlang/jq
- Arch Wiki, Qt: https://wiki.archlinux.org/title/Qt

Halaman dokumentasi Qt dan clazy di atas sudah saya buka dan periksa saat menyusun materi ini. Sisanya halaman resmi yang stabil. Beri tahu saya bila ada yang berubah atau tak terbuka.

## G. Tips dan praktik terbaik

1. **Satu sumber aturan.** Simpan `.qmllint.ini` dan `.qmlformat.ini` di repo. Jangan mengandalkan pengaturan editor tiap orang.
2. **Mulai ketat sejak awal.** Menaikkan aturan di proyek kosong murah. Di proyek besar, naikkan per kategori dan per folder.
3. **Perbaiki akar, bukan gejala.** Satu import yang gagal bisa memunculkan puluhan peringatan turunan.
4. **Direktif disable harus punya alasan** di komentar sebelahnya dan selalu menyebut kategori.
5. **Format dulu, ubah logika kemudian.** Jangan campur commit format dengan commit perilaku.
6. **Bangun sebelum melint.** Alat butuh informasi tipe modul proyek, jadi bangun dulu agar tidak banjir peringatan palsu.
7. **Tegakkan `required property`** untuk komponen yang bergantung pada data luar, bukan akses tanpa kualifikasi.
8. **Jaga kecepatan.** Pemeriksaan yang lambat akan dilewati. Hook cukup cepat bila hanya memeriksa yang berubah. Pemeriksaan penuh taruh di CI.
9. **Perlakukan alat sebagai pembaca kode asing.** Sandbox untuk kode dari luar, dan `--no-cmake-calls` untuk `qmlls` di repo yang tak dipercaya.

## H. Potensi kesalahan umum dan solusi

| Kesalahan | Gejala | Solusi |
|---|---|---|
| Memadamkan peringatan dengan menyembunyikannya (`disable` massal) | Bug sama muncul lagi di runtime | Perbaiki penyebabnya. Bila terpaksa, `// qmllint disable <kategori>` plus alasan |
| Tidak memperbaiki import sehingga alat tak mengenali tipe | Banjir `unresolved-type` | Perbaiki ejaan atau modul, bangun dulu, tambahkan `-I` |
| Menjalankan `qmllint` mentah pada proyek bermodul C++ | Peringatan palsu soal tipe sendiri | Gunakan `all_qmllint` atau `-I build` |
| Mengira `info` menggagalkan CI | CI tetap lolos meski ada import tak terpakai | Naikkan tingkatnya di `.qmllint.ini` |
| `--write-defaults` menimpa pengaturan | Konfigurasi hilang | Cadangkan dulu atau gunakan git |
| `--fix` pada pohon kerja kotor | Ubahan tercampur, sulit ditinjau | Bersihkan dulu, pakai `--dry-run`, per kategori |
| `qmlformat -n` pada proyek besar sekaligus | Diff raksasa | Satu commit format tersendiri + `.git-blame-ignore-revs` |
| `// qmlformat off` tak berefek | Format tetap diterapkan | Direktif diabaikan pada mode normalisasi dan opsi penyusun ulang |
| `qmlls` penuh peringatan palsu | Garis merah di mana-mana | Pastikan build dir diberikan dan proyek sudah dibangun |
| `qmlls` tidak aktif di editor | Tak ada diagnostik | Cek nama biner (`qmlls6` di Arch), jenis berkas, dan `:checkhealth vim.lsp` |
| `clang-tidy` gagal menemukan header | Galat `file not found` | Bangun dulu agar berkas moc ada, dan gunakan `-p build` |
| Membuka repo asing di editor ber-`qmlls` | CMake berjalan otomatis | `--no-cmake-calls`, atau sandbox |

## I. Latihan 15 menit dan cek pemahaman

**Latihan (dari kurikulum): jalankan `all_qmllint` pada proyek latihan dan perbaiki tiga peringatan teratas.**

1. Pastikan `Panel.qml` terdaftar dan proyek sudah dibangun (bagian C).
2. Jalankan:
   ```bash
   cmake --build build --target all_qmllint
   ```
   Anda akan melihat lima temuan seperti di 12.2.1 (satu *info*, empat *warning*).
3. Perbaiki **tiga yang paling atas** di keluaran Anda. Berikut kuncinya:

   | Temuan | Perbaikan |
   |---|---|
   | `[missing-property]` | `colour` → `color` |
   | `[unqualified]` (binding) | `jumlah * 2` → `root.jumlah * 2` |
   | `[unqualified]` (handler) | Hapus `onKlikBaru` atau deklarasikan `signal klikBaru` |
   | `[assignment-in-condition]` | `jumlah = 5` → `jumlah === 5` |
   | `[unused-imports]` | Hapus `import QtQuick.Controls` |

4. Ulangi langkah 2 sampai bersih.
5. **Bonus 1:** salin profil ketat 12.2.1 ke `.qmllint.ini`, lalu kembalikan satu kesalahan dan pastikan target gagal (`echo $?` setelah `cmake --build ... --target all_qmllint`).
6. **Bonus 2:** kembalikan `if (jumlah = 5)` dan coba `--fix --dry-run` pada kategori `unqualified` (12.2.1). Perhatikan bahwa `--fix` hanya bekerja untuk peringatan yang punya saran perbaikan.
7. **Bonus 3:** jalankan `tools/check.sh`, rusak format sebuah berkas, dan lihat ia gagal dengan diff.

**Cek pemahaman: mengapa akses tanpa kualifikasi dipermasalahkan oleh `qmllint`?**

Karena nama yang tidak disertai `id` harus dicari **secara dinamis** menyusuri lingkup di sekitarnya (objek itu sendiri, induk, akar berkas, context). Tiga akibatnya:
1. **Keterbacaan:** pembaca tidak tahu pemilik properti itu, dan memindahkan komponen atau menambah properti bernama sama di lingkup lain diam-diam mengubah maknanya.
2. **Alat tak bisa bernalar:** tipe dan asalnya tidak bisa dipastikan secara statis, sehingga lint, `qmlls`, dan compiler QML tak dapat memeriksa atau mengoptimalkannya. Itulah sebabnya dokumentasi menyebut akses ini menghambat performa.
3. **Kerapuhan:** satu perubahan lingkup bisa merusak binding tanpa peringatan.

Memakai `id.properti` atau `required property` membuat ketergantungan itu **tertulis eksplisit**.

---

Modul 12.2 selesai. **Berikutnya Modul 12.3 — Qt Quick Test** (`TestCase`, `compare`, `verify`, `tryCompare`, simulasi input, `SignalSpy`, `QUICK_TEST_MAIN`, `ctest`).

---

# Audit singkat sebelum materi

Pencocokkan teks kurikulum pada Modul 12.3 dengan dokumentasi Qt 6.12.1 (Qt Quick Test, `TestCase`, `SignalSpy`, Qt Test Overview) dengan hasil berikut:

| # | Temuan | Status | Tindakan |
|---|---|---|---|
| 1 | Urutan dan prasyarat | Logis. 12.3 butuh komponen `AppButton` (5.1), signal dan properti (Fase 3), `Timer` dan animasi, dan CMake (8.3). | Tidak ada perubahan |
| 2 | Contoh `tst_math.qml` | Valid (`import QtTest`, `TestCase`, `compare`, `verify`). Contoh di dokumentasi masih memakai impor berversi lama, tetapi `import QtTest` tanpa versi benar di Qt 6. | Dipertahankan |
| 3 | `qmltestrunner -input tst_math.qml` | Valid. Dokumentasi menyatakan tes Qt Quick selalu memunculkan jendela, kecuali dijalankan dengan `-platform offscreen`. Di Arch biner kemungkinan ada di `/usr/lib/qt6/bin`. | Ditambah `-platform offscreen` dan cara memeriksa lokasi biner |
| 4 | `QUICK_TEST_MAIN` + `add_test` + `Qt6::QuickTest` | Benar tetapi belum lengkap. Tanpa `QUICK_TEST_SOURCE_DIR`, harness memindai direktori kerja, bukan folder sumber tes. Perlu juga `enable_testing()` dan `-platform offscreen`. | **TAMBAHAN** di 12.3.6 |
| 5 | Daftar isi kurikulum | Tidak memuat `init/cleanup/initTestCase/cleanupTestCase`, tes data-driven (`_data`, `init_data`), `createTemporaryObject` (padahal "Kesalahan umum" kurikulum menyebutnya), `skip/expectFail`, `fuzzyCompare`, `ignoreWarning/failOnWarning` (Qt 6.3), `waitForPolish` (6.5), dan `benchmark_*`. | **TAMBAHAN** |
| 6 | Urutan eksekusi | Dokumentasi menyatakan fungsi tes diurutkan menaik menurut nama. Itu *bukan* izin untuk membuat tes saling bergantung. | Diperjelas |
| 7 | Pelaporan dan kontrol | Belum ada `-o berkas,format` (`junitxml`, `tap`, dan lain-lain), `-functions`, menjalankan satu fungsi, `QUICK_TEST_MAIN_WITH_SETUP`, `QTEST_FATAL_FAIL`. | **TAMBAHAN** di 12.3.6 |
| 8 | Latihan memakai `AppButton` dari 5.1 | Saya tidak memegang versi Anda. | Lab memakai `AppButton` mini. Sesuaikan nama properti dan signal dengan milik Anda. |
| 9 | Kompatibilitas | Dokumentasi menyatakan Qt Quick Test hanya menjamin kompatibilitas sumber, bukan biner. | Dicatat di Tips |

---

# Modul 12.3 — Qt Quick Test

```
 12.1 Debugging [selesai] ─▶ 12.2 Analisis Statis [selesai] ─▶ ► 12.3 Qt Quick Test ◄ ─▶ 12.4 Strategi
                                                              (MENGUNCI perilaku agar bug tak kembali)
```

## Daftar isi modul ini (`[+]` = tambahan di luar kurikulum)

- **A.** Deskripsi dan peran · **B.** Konsep dan filosofi · **C.** Persiapan lab (Arch)
- **12.3.1** `TestCase` dan penamaan fungsi `test_` `[+ siklus init/cleanup, name/when/windowShown, qmltestrunner]`
- **12.3.2** Assertion `[+ fuzzyCompare, skip, expectFail, ignoreWarning/failOnWarning, tes data-driven, tes regresi]`
- **12.3.3** `tryCompare` dan sifat asinkron `[+ tryVerify, wait vs sleep, SignalSpy.wait, waitForPolish]`
- **12.3.4** Simulasi input `[+ fokus dan jendela aktif, mouseDrag, touchEvent, objek sementara]`
- **12.3.5** `SignalSpy` `[+ pola target dinamis, jebakan valid, alternatif C++ QSignalSpy]`
- **12.3.6** `QUICK_TEST_MAIN` dan `ctest` `[+ QUICK_TEST_SOURCE_DIR, QUICK_TEST_MAIN_WITH_SETUP, format keluaran, opsi ctest, sandbox]`
- **D.** Terminologi · **E.** Hubungan modul · **F.** Referensi · **G.** Tips · **H.** Kesalahan umum · **I.** Latihan dan cek pemahaman

---

## A. Deskripsi konkret dan peran dalam kurikulum

Qt Quick Test adalah kerangka uji unit untuk QML. Anda menulis tes sebagai **fungsi JavaScript di dalam tipe `TestCase`**, lalu menjalankannya lewat `qmltestrunner` (cepat, tanpa build) atau lewat executable sendiri yang memakai `QUICK_TEST_MAIN` (terintegrasi dengan `ctest`).

Peran dalam Fase 12:
- 12.1 mengajarkan menemukan bug dan 12.2 mencegah sebagian di awal.
- 12.3 **mengunci** perilaku. Reproduksi minimal bug dari 12.1 menjadi **tes regresi** yang berjalan selamanya.
- Tes adalah jaring pengaman akrobat: Anda berani merefaktor karena ada yang menangkap saat jatuh.

## B. Konsep kunci dan filosofi

**1. Tes adalah spesifikasi yang bisa dieksekusi.** Pola Arrange–Act–Assert:

```
 ARRANGE (siapkan)            ACT (lakukan)              ASSERT (periksa)
 createTemporaryObject(...) ─▶ mouseClick / keyClick ─▶  compare / verify / spy.count
```

**2. Lima sifat tes yang baik (FIRST).**
- **F**ast: cepat.
- **I**ndependent: tidak bergantung pada tes lain.
- **R**epeatable: hasil sama di mesin mana pun.
- **S**elf-validating: lulus atau gagal tanpa dibaca manusia.
- **T**imely: ditulis bersama atau segera setelah kodenya.

**3. Determinisme.** Tes tidak boleh bergantung pada waktu tidur (`wait(500)`), urutan eksekusi, metrik font, jaringan, atau keadaan global. Setiap ketergantungan semacam itu adalah calon tes yang "kadang gagal" (*flaky*, dibahas di 12.4).

**4. Isolasi: ruang operasi steril.** Tiap tes membuat objeknya sendiri dan membuangnya sesudahnya (`createTemporaryObject`). Tes tidak mewarisi sisa tes sebelumnya.

**5. Uji perilaku publik, bukan jeroan.** Properti, signal, dan fungsi yang menjadi API komponen (Modul 5.1) adalah yang dijanjikan kepada pemakai. Itulah yang dikunci tes.

**6. Siklus merah-hijau untuk bug.**

```
 bug ditemukan (12.1) ─▶ tulis tes yang MEREPRODUKSI bug ─▶ tes MERAH
         ▲                                                      │
         │                                                      ▼
   tes tetap di suite ◄── tes HIJAU ◄── perbaiki kode ──────────┘
```

**7. Keamanan.** Tes menjalankan kode. Jalankan di mode `offscreen`, tanpa jaringan, tanpa rahasia, dan tanpa menyentuh konfigurasi asli Anda (`QStandardPaths::setTestModeEnabled`). Detailnya di 12.3.6.

**Siklus hidup sebuah `TestCase`:**

```
 initTestCase()                          ← sekali, sebelum semua tes
   │
   ├─ untuk setiap fungsi test_x (urut abjad):
   │     untuk setiap baris data (bila ada test_x_data):
   │        init() ─▶ test_x(data) ─▶ cleanup()   ← objek sementara dibuang setelah cleanup
   │
 cleanupTestCase()                       ← sekali, setelah semua tes
```

## C. Persiapan lab (Arch Linux)

```bash
pacman -Ql qt6-declarative | grep -E 'qmltestrunner|QuickTest'
export QTBIN=/usr/lib/qt6/bin        # sesuaikan dengan keluaran perintah di atas
qtt() { "$QTBIN/qmltestrunner" -platform offscreen "$@"; }
```

**Bedah:**
- `pacman -Ql ... | grep -E 'a|b'` memastikan `qmltestrunner` dan pustaka `QuickTest` ada di paket Anda.
- `qtt() { ...; }` mendefinisikan fungsi shell pendek. `"$@"` meneruskan semua argumen. `-platform offscreen` menjalankan tanpa memunculkan jendela.

Struktur lab (proyek baru `test-lab`):

```
test-lab/
├── appkit/
│   ├── AppButton.qml
│   ├── Counter.qml
│   └── Kotak.qml
└── tests/
    ├── tst_math.qml
    ├── tst_kotak.qml
    ├── tst_counter.qml
    ├── tst_input.qml
    └── tst_appbutton.qml
```

Tiga komponen yang akan diuji.

**`appkit/AppButton.qml`** (stand-in untuk komponen Modul 5.1; sesuaikan bila milik Anda berbeda):

```qml
import QtQuick

Rectangle {
    id: root

    property alias text: label.text
    signal clicked

    implicitWidth: label.implicitWidth + 24
    implicitHeight: label.implicitHeight + 12
    radius: 6
    color: area.pressed ? "#2a6" : "#3b8"
    opacity: enabled ? 1.0 : 0.4

    Text {
        id: label
        objectName: "label"
        anchors.centerIn: parent
        color: "white"
    }

    MouseArea {
        id: area
        anchors.fill: parent
        onClicked: root.clicked()
    }
}
```

**Bedah:**
- `property alias text: label.text` membuat `text` milik tombol menunjuk langsung ke teks label. Ini adalah API publik.
- `signal clicked` mendeklarasikan sinyal milik tombol. Dibedakan dari `clicked` milik `MouseArea` yang ada di dalam.
- `opacity: enabled ? 1.0 : 0.4` membuat tombol redup saat nonaktif. `enabled` adalah properti bawaan `Item`. Item nonaktif juga menonaktifkan anak-anaknya.
- `onClicked: root.clicked()` meneruskan klik `MouseArea` menjadi sinyal tombol.

**`appkit/Counter.qml`** (perilaku asinkron):

```qml
import QtQuick

Item {
    id: root

    property int count: 0
    property int batas: 3
    property int interval: 20
    readonly property bool running: timer.running
    signal finished(int total)

    function start() {
        count = 0
        timer.start()
    }

    Timer {
        id: timer
        interval: root.interval
        repeat: true
        onTriggered: {
            root.count++
            if (root.count >= root.batas) {
                stop()
                root.finished(root.count)
            }
        }
    }
}
```

**`appkit/Kotak.qml`** (versi *sudah diperbaiki* dari bug Modul 12.1):

```qml
import QtQuick

Rectangle {
    id: root

    property bool besar: false

    width: 100
    height: besar ? 150 : width * 2
    color: "steelblue"

    function toggle() {
        besar = !besar
    }
}
```

Bug 12.1 adalah `kotak.height = 150` yang memutus binding. Di sini perilaku dinyatakan sebagai data (`besar`), jadi binding `height` tetap hidup.

---

## 12.3.1 `TestCase` dan penamaan fungsi `test_`

> *Setiap tes yang hijau adalah janji yang ditepati.*

**Konsep.** `TestCase` mewarisi `Item`. Kerangka kerja menjalankan semua fungsi yang namanya diawali `test_`. Fungsi lain di dalamnya adalah pembantu biasa dan tidak dijalankan sebagai tes.

**`tests/tst_math.qml`** (contoh kurikulum):

```qml
import QtQuick
import QtTest

TestCase {
    name: "Matematika"

    function test_tambah() { compare(2 + 2, 4) }
    function test_panjang() { verify("qml".length === 3, "panjang harus 3") }
}
```

**Bedah kata per kata:**
- `import QtTest` mengimpor tipe `TestCase` dan `SignalSpy`.
- `TestCase { ... }` adalah satu kumpulan tes. Satu berkas boleh memuat beberapa, dan program keluar setelah semuanya selesai.
- `name: "Matematika"` adalah awalan nama di laporan (`Matematika::test_tambah()`).
- `function test_tambah() { ... }` adalah satu tes. Awalan `test_` yang menjadikannya tes.
- `compare(aktual, diharapkan, pesan?)` gagal bila nilainya berbeda.
- `verify(kondisi, pesan?)` gagal bila kondisi salah.

Jalankan:

```bash
qtt -input tests/tst_math.qml
```

Keluarannya kurang lebih:

```
********* Start testing of Matematika *********
PASS   : Matematika::initTestCase()
PASS   : Matematika::test_panjang()
PASS   : Matematika::test_tambah()
PASS   : Matematika::cleanupTestCase()
Totals: 4 passed, 0 failed, 0 skipped, 0 blacklisted, 5ms
********* Finished testing of Matematika *********
```

Perhatikan: `test_panjang` muncul sebelum `test_tambah`. Dokumentasi menyatakan fungsi **diurutkan menaik menurut nama**. Itu hanya urutan tampilan. **Jangan** menulis tes yang bergantung pada urutan ini.

Ubah `compare(2 + 2, 4)` jadi `compare(2 + 2, 5)` untuk melihat tes gagal (bentuk persisnya bisa sedikit berbeda):

```
FAIL!  : Matematika::test_tambah() Compared values are not the same
   Actual   (): 4
   Expected (): 5
   Loc: [.../tst_math.qml(7)]
```

**Siklus hidup (fungsi khusus).** Fungsi-fungsi ini dipanggil kerangka kerja bila Anda mendefinisikannya:

```qml
TestCase {
    name: "Siklus"
    function initTestCase()    { console.log("1) sekali, sebelum semua") }
    function init()            { console.log("2) sebelum tiap tes") }
    function test_a()          { console.log("   test_a") }
    function test_b()          { console.log("   test_b") }
    function cleanup()         { console.log("3) sesudah tiap tes") }
    function cleanupTestCase() { console.log("4) sekali, setelah semua") }
}
```

Urutannya: `1, (2, test_a, 3), (2, test_b, 3), 4`.
- `init()` dan `cleanup()` berjalan di sekitar **setiap tes**. Untuk tes data-driven, di sekitar tiap baris data.
- `initTestCase()` dan `cleanupTestCase()` berjalan **sekali**.

**Properti pengendali `TestCase`:**

| Properti | Fungsi |
|---|---|
| `name` | Nama di laporan (bawaan kosong) |
| `when` | Tes baru berjalan saat bernilai `true` (bawaan `true`) |
| `windowShown` | Menjadi `true` setelah jendela tampil. Dipakai sebagai `when: windowShown` untuk tes visual dan input. |
| `running`, `completed` | Status eksekusi (hanya baca) |

**Opsi lain untuk menjalankan tes dan tujuannya:**

| Perintah | Tujuan |
|---|---|
| `qtt -input tests/tst_math.qml` | Satu berkas, umpan balik secepat kilat |
| `qtt -input tests` | Semua `tst_*.qml` di folder, rekursif |
| `qtt -input tests/tst_math.qml -functions` | Daftar fungsi tes yang tersedia |
| `qtt -input tests/tst_math.qml Matematika::test_tambah` | Hanya satu fungsi (`NamaTestCase::fungsi`) |
| `qtt -import build -input ...` | Menambah folder import untuk modul QML Anda |
| Harness sendiri (`QUICK_TEST_MAIN`) | Integrasi `ctest` (12.3.6) |

Fungsi yang diawali `benchmark_` dijalankan berulang oleh kerangka kerja benchmark Qt dan dilaporkan sebagai rata-rata waktu. Awalan `benchmark_once_` menjalankannya sekali. Topiknya masuk wilayah profiling (11.4).

---

## 12.3.2 Assertion

> *Tes tanpa asersi hanyalah doa.*

**Konsep.** Asersi adalah pernyataan yang harus benar. Bila salah, tes gagal. Dalam Qt Quick Test, asersi yang gagal **menghentikan fungsi tes itu**. Fungsi tes berikutnya tetap berjalan, dan `cleanup()` tetap dipanggil.

| Fungsi | Padanan C++ | Gunakan untuk |
|---|---|---|
| `compare(a, b, pesan)` | `QCOMPARE` | Nilai harus persis sama |
| `verify(kondisi, pesan)` | `QVERIFY` / `QVERIFY2` | Kondisi boolean |
| `fuzzyCompare(a, b, delta, pesan)` | `qFuzzyCompare` + delta | Bilangan desimal dan warna (selisih ≤ delta) |
| `fail(pesan)` | `QFAIL` | Gagalkan tes secara eksplisit |
| `skip(pesan)` | `QSKIP` | Lewati tes (pada tes data-driven, hanya baris itu) |
| `expectFail(tag, pesan)` | `QEXPECT_FAIL(..., Abort)` | Kegagalan yang diketahui, hentikan tes |
| `expectFailContinue(tag, pesan)` | `QEXPECT_FAIL(..., Continue)` | Kegagalan diketahui, tes lanjut |
| `warn(pesan)` | `qWarning` | Cetak peringatan |
| `ignoreWarning(pesan)` | `QTest::ignoreMessage` | Peringatan **harus** muncul (tidak muncul = gagal) |
| `failOnWarning(pola)` (Qt 6.3+) | `QTest::failOnWarning` | Setiap peringatan yang cocok = kegagalan |
| `findChild(induk, objectName)` | n/a | Mengambil objek anak lewat `objectName` |
| `grabImage(item)` | n/a | Cuplikan gambar item (cek piksel) |

**Perluas `tests/tst_math.qml`:**

```qml
    // --- tes data-driven ---
    function test_kali_data() {
        return [
            { tag: "positif", a: 3,  b: 4, hasil: 12 },
            { tag: "nol",     a: 0,  b: 9, hasil: 0 },
            { tag: "negatif", a: -2, b: 5, hasil: -10 }
        ]
    }
    function test_kali(data) {
        compare(data.a * data.b, data.hasil)
    }

    // --- desimal ---
    function test_desimal() {
        fuzzyCompare(0.1 + 0.2, 0.3, 1e-9, "selisih harus sangat kecil")
    }

    // --- kegagalan yang diketahui ---
    function test_bug_diketahui() {
        expectFail("", "BUG-17: belum diperbaiki")
        compare(1 + 1, 3)
    }

    // --- lewati bersyarat ---
    function test_khusus_linux() {
        if (Qt.platform.os !== "linux")
            skip("hanya diuji di Linux")
        verify(true)
    }
```

**Bedah:**
- Fungsi `test_kali_data()` **mengembalikan array baris data**. Namanya = nama tes + `_data`. Fungsi `test_kali(data)` dijalankan **sekali per baris**, dengan baris itu sebagai parameter `data`.
- Kolom `tag` bersifat khusus: dicetak saat baris itu gagal, sehingga Anda tahu baris mana yang bermasalah. Kolom lain bebas.
- Dokumentasi juga menyediakan `init_data()` sebagai data bawaan untuk tes yang tak punya fungsi `_data` sendiri.
- `fuzzyCompare(a, b, delta)` memerlukan `delta` (batas selisih). Dua argumen pertama juga bisa berupa warna.
- `expectFail("", ...)`: argumen pertama adalah `tag`. Untuk tes yang bukan data-driven, harus string kosong. Seperti `QEXPECT_FAIL` di C++, kegagalan yang terjadi dihitung lulus (dilaporkan sebagai XFAIL), sedangkan bila tiba-tiba lulus dilaporkan sebagai XPASS dan dihitung gagal. Itu pengingat untuk menghapus tanda ketika bug sudah diperbaiki.
- `skip(pesan)` melewati tes. Di laporan tampil sebagai SKIP.

**Peringatan sebagai bagian dari kontrak.**

```qml
function test_peringatan_diharapkan() {
    ignoreWarning("peringatan yang diharapkan")
    console.warn("peringatan yang diharapkan")   // diserap. Bila TIDAK muncul, tes gagal.
}
```

```qml
function init() {
    failOnWarning(/.?/)    // Qt >= 6.3: setiap peringatan jadi kegagalan, di semua tes
}
```

- Pola `/.?/` hanya terlihat seperti RegExp JavaScript. Dokumentasi menyatakan polanya diteruskan ke `QRegularExpression`.
- `ignoreWarning` mengalahkan `failOnWarning` bila keduanya cocok.
- Pola `failOnWarning(/.?/)` di `init()` adalah cara paling murah untuk membuat tes **menangkap peringatan runtime** yang di 12.1.2 harus Anda baca manual. Peringatan seperti `Unable to assign` atau `Binding loop` berubah menjadi tes merah.

**`tests/tst_kotak.qml`: tes regresi untuk bug 12.1.**

```qml
import QtQuick
import QtTest
import "../appkit"

TestCase {
    id: testCase
    name: "Kotak"
    width: 300
    height: 300
    visible: true
    when: windowShown

    Component { id: kotakComp; Kotak { } }

    function test_tinggi_awal_dua_kali_lebar() {
        const k = createTemporaryObject(kotakComp, testCase)
        verify(k, "Kotak gagal dibuat")
        compare(k.height, k.width * 2)
    }

    // REGRESI bug 12.1: assignment imperatif dulu memutus binding height
    function test_binding_tetap_hidup_setelah_toggle() {
        const k = createTemporaryObject(kotakComp, testCase)
        k.toggle()
        compare(k.height, 150)
        k.toggle()
        compare(k.height, 200)
        k.width = 120
        compare(k.height, 240)          // gagal bila binding terputus
    }

    function test_lebar_data() {
        return [
            { tag: "kecil",  w: 10,  h: 20 },
            { tag: "sedang", w: 100, h: 200 },
            { tag: "besar",  w: 250, h: 500 }
        ]
    }
    function test_lebar(data) {
        const k = createTemporaryObject(kotakComp, testCase, { width: data.w })
        compare(k.height, data.h)
    }
}
```

**Bedah:**
- `import "../appkit"` adalah *import direktori*: mengimpor semua tipe QML di folder itu berdasarkan nama berkas (`Kotak`, `AppButton`, `Counter`).
- `Component { id: kotakComp; Kotak { } }` mendefinisikan *cetakan* objek tanpa membuatnya.
- `createTemporaryObject(komponen, induk, properti)` membuat objek dari cetakan dan **menjamin ia dihancurkan setelah `cleanup()` selesai**, sekalipun tes gagal. Jika gagal membuat, mengembalikan `null`, itulah mengapa ada `verify(k)`.
- `{ width: data.w }` adalah objek JavaScript yang menjadi nilai awal properti.

**Mutation check (uji bahwa tes bisa merah).** Ganti `toggle()` di `Kotak.qml` dengan versi yang bug:

```qml
function toggle() { height = 150 }
```

Jalankan lagi `qtt -input tests/tst_kotak.qml`: `test_binding_tetap_hidup_setelah_toggle` harus **merah**. Kembalikan setelah itu. Tes yang tak pernah bisa merah bukan tes.

**Pilihan lain untuk asersi:**

| Pendekatan | Gunakan bila |
|---|---|
| `compare` | Nilai pasti (integer, string, boolean) |
| `fuzzyCompare` | Desimal, warna, ukuran hasil layout |
| `verify(kondisi, pesan)` | Hubungan, bukan nilai (`a < b`, `obj !== null`) |
| `try { ... } catch (e) { ... }` | Tes bahwa sebuah fungsi **melempar** galat |
| `grabImage(item).pixel(x, y)` | Pemeriksaan visual. Rapuh antar GPU/font, pakai hemat dan hanya bila perlu. |

---

## 12.3.3 `tryCompare` dan sifat asinkron

> *Sabar bukan menunggu, melainkan memeriksa dengan cerdas.*

**Konsep.** Banyak hal di QML tidak terjadi seketika: timer, animasi, pemuatan gambar, jaringan, signal yang diantre. `compare` memeriksa **sekali, sekarang**. `tryCompare` memeriksa **berulang sambil memproses event** sampai nilainya cocok atau waktu habis (bawaan 5000 ms).

```
 tes: tryCompare(c, "count", 3)
      │
      ├─ cek: count=1 ≠ 3 ─▶ proses event ─▶ timer berdetak
      ├─ cek: count=2 ≠ 3 ─▶ proses event ─▶ timer berdetak
      ├─ cek: count=3 = 3 ✓  ─▶ LULUS (sebelum timeout)
      └─ bila tak pernah 3 dalam 5000 ms ─▶ GAGAL
```

**`tests/tst_counter.qml`:**

```qml
import QtQuick
import QtTest
import "../appkit"

TestCase {
    id: testCase
    name: "Counter"
    width: 100
    height: 100
    visible: true
    when: windowShown

    Component { id: counterComp; Counter { } }

    SignalSpy { id: finishedSpy; signalName: "finished" }

    function test_menghitung_sampai_batas() {
        const c = createTemporaryObject(counterComp, testCase, { batas: 3, interval: 10 })
        verify(c)
        compare(c.count, 0)
        c.start()
        tryCompare(c, "count", 3)
        compare(c.running, false)
    }

    function test_sinyal_finished_membawa_total() {
        const c = createTemporaryObject(counterComp, testCase, { batas: 2, interval: 10 })
        finishedSpy.target = c
        finishedSpy.clear()
        c.start()
        finishedSpy.wait(1000)
        compare(finishedSpy.count, 1)
        compare(finishedSpy.signalArguments[0][0], 2)
    }
}
```

**Bedah:**
- `c.start()` hanya menjadwalkan timer. Pada baris berikutnya `count` masih `0`. `compare(c.count, 3)` di sini akan gagal.
- `tryCompare(c, "count", 3)` memantau properti `count` pada objek `c` sampai bernilai `3`.
- `compare(c.running, false)` aman dipakai sesudahnya. Handler timer berjalan atomik: `count` naik, `stop()` dipanggil, lalu event berikutnya baru diproses.
- `finishedSpy.wait(1000)` menunggu sinyal `finished` sampai 1000 ms dan menggagalkan tes bila tak datang.
- `signalArguments[0][0]` adalah argumen pertama dari emisi pertama.

**Fungsi tunggu lain:**

| Fungsi | Perilaku | Gunakan untuk |
|---|---|---|
| `tryCompare(obj, "prop", nilai, timeout)` | Ulangi cek properti, proses event | Properti berubah secara asinkron |
| `tryVerify(function() { return ... }, timeout)` | Ulangi kondisi bebas | Kondisi majemuk |
| `spy.wait(timeout)` | Tunggu sebuah sinyal | Peristiwa yang ditandai sinyal |
| `wait(ms)` | Tunggu, **proses event** | Jeda singkat untuk efek yang tak bisa diamati. **Hindari.** |
| `sleep(ms)` | Tidur, **tanpa** proses event | Hampir tak pernah tepat |
| `waitForRendering(item, timeout)` | Tunggu item benar-benar dirender | Tes visual |
| `waitForPolish(item, timeout)` (6.5+) | Tunggu layout/polish selesai | Setelah mengubah properti yang memicu layout |
| `isPolishScheduled(item)` | Apakah polish masih tertunda | Mendiagnosis |

**Kapan `tryVerify`, bukan `tryCompare`.** Dokumentasi memberi contoh: `listView.currentItem` bisa `null` sebentar, jadi `tryCompare(listView.currentItem, "text", "Hello")` akan melempar galat. Pola yang benar:

```qml
tryVerify(function() { return listView.currentItem })
compare(listView.currentItem.text, "Hello")
```

**Jebakan `wait(ms)`:** dokumentasi mencatat bahwa `wait` memakai timer presisi, sedangkan `Timer` dan animasi di QML bisa memakai timer kasar dengan penyimpangan sekitar 5%. Tes yang menunggu "sedikit lebih lama dari timer" akan kadang gagal di mesin yang sibuk.

**Pilihan lain untuk logika yang sama (menunggu hitungan selesai):**

| Opsi | Kode | Catatan |
|---|---|---|
| A. `tryCompare` | `tryCompare(c, "count", 3)` | Ringkas, eksplisit, disarankan |
| B. `tryVerify` | `tryVerify(function() { return c.count === 3 })` | Untuk kondisi majemuk |
| C. `SignalSpy.wait` | `finishedSpy.wait(1000)` | Menunggu *peristiwa*, bukan nilai |
| D. `wait(300)` lalu `compare` | `wait(300); compare(c.count, 3)` | **Rapuh**: tergantung kecepatan mesin |

---

## 12.3.4 Simulasi input

> *Uji seperti pengguna, bukan seperti pemrogram.*

**Konsep.** Qt Quick Test dapat mengirim klik, gerakan, roda, sentuhan, dan tombol keyboard. Event dikirim **lewat jendela**, melewati proses *hit-testing* normal. Karena itu perilakunya sama dengan pengguna nyata. Jika item Anda tertutup item lain, event akan dikirim ke item yang menutupinya.

Syaratnya (dokumentasi): **event hanya dapat diantar setelah jendela utama tampil.** Karena itu pakai `when: windowShown`.

**Fungsi input:**

| Fungsi | Gunanya |
|---|---|
| `mouseClick(item, x, y, tombol, modifier, delay)` | Klik. Bila `x`,`y` tak diberikan: pusat item. |
| `mousePress` / `mouseRelease` / `mouseMove` | Langkah klik secara terpisah |
| `mouseDoubleClickSequence(...)` | Urutan lengkap klik ganda |
| `mouseDrag(item, x, y, dx, dy, ...)` | Seret |
| `mouseWheel(item, x, y, xDelta, yDelta, ...)` | Roda (delta dalam seperdelapan derajat) |
| `keyClick(tombol, modifier, delay)` | Ketik. Tombol berupa `Qt.Key_*` atau string 1 karakter |
| `keyPress` / `keyRelease` | Tekan atau lepas. Setiap `keyPress` harus dilepas. |
| `keySequence(urutan)` | Pintasan standar atau urutan hingga 4 tombol |
| `touchEvent(item)` | Mulai urutan sentuhan, lalu `.press()`, `.move()`, `.release()`, `.commit()` |

**`tests/tst_input.qml`:**

```qml
import QtQuick
import QtTest

TestCase {
    id: testCase
    name: "Input"
    width: 200
    height: 100
    visible: true
    when: windowShown

    Component { id: inputComp; TextInput { width: 100; height: 20 } }

    Component {
        id: dragComp
        Rectangle {
            id: box
            width: 40; height: 40; color: "tomato"
            MouseArea { anchors.fill: parent; drag.target: box }
        }
    }

    function test_ketik_teks() {
        const ti = createTemporaryObject(inputComp, testCase)
        verify(ti)
        ti.forceActiveFocus()
        keyClick("q")
        keyClick("m")
        keyClick("l")
        compare(ti.text, "qml")
        keyClick(Qt.Key_Backspace)
        compare(ti.text, "qm")
    }

    function test_seret_menggeser_kotak() {
        const box = createTemporaryObject(dragComp, testCase, { x: 10, y: 10 })
        mouseDrag(box, 20, 20, 30, 15)
        verify(box.x > 10, "kotak harus bergeser ke kanan")
        verify(box.y > 10, "kotak harus bergeser ke bawah")
    }
}
```

**Bedah:**
- `keyClick` mengirim ke **item yang sedang fokus**, bukan ke item tertentu. Karena itu `ti.forceActiveFocus()` dipanggil dulu.
- `mouseDrag(box, 20, 20, 30, 15)` menyeret mulai dari titik (20, 20) *di dalam* `box` sejauh dx=30, dy=15.
- `drag.target: box` membuat `MouseArea` menggeser `box`.
- Asersi memakai `>`, bukan `==`, supaya tidak rapuh terhadap ambang drag atau pembulatan.

**Jendela lain mencuri fokus?** Bila tes Anda membuat jendela lain, pastikan jendela `TestCase` aktif, seperti saran dokumentasi:

```qml
testCase.Window.window.requestActivate()
tryCompare(testCase.Window.window, "active", true)
```

**Aturan praktis tes input:**
- **Set ukuran eksplisit** pada item yang diklik. Jangan bergantung pada ukuran implisit yang tergantung font: `{ text: "OK", width: 80, height: 30 }`. Tes yang lulus di mesin Anda tetapi gagal di CI karena font berbeda adalah kasus klasik.
- Gunakan `-eventdelay <ms>` pada baris perintah untuk memperlambat simulasi saat mendiagnosis. Opsi ini berasal dari Qt Test dan juga ada di `-keydelay`, `-mousedelay`.
- Untuk menguji *kabel* (klik terhubung ke sinyal), gunakan `mouseClick`. Memanggil `button.clicked()` langsung hanya menguji sinyalnya, tidak jalur input.

---

## 12.3.5 `SignalSpy`

> *Kadang yang penting bukan apa yang terjadi, melainkan apa yang dikabarkan.*

**Konsep.** `SignalSpy` adalah mata-mata yang memasang diri pada satu sinyal dan mencatat setiap kemunculannya.

| Anggota | Fungsi |
|---|---|
| `target` | Objek yang sinyalnya diamati (dapat diubah saat berjalan) |
| `signalName` | Nama sinyal |
| `count` | Berapa kali sinyal muncul sejak `clear()` terakhir (hanya baca) |
| `signalArguments` | Daftar argumen tiap emisi (hanya baca) |
| `valid` | `true` bila terhubung ke sinyal dengan sukses |
| `clear()` | Reset `count` dan `signalArguments`. Tidak mengubah `valid`. |
| `wait(timeout)` | Tunggu sinyal berikutnya. Bila sudah muncul sebelumnya, kembali segera. Bawaan 5000 ms. |

**`tests/tst_appbutton.qml`** (tes inti untuk latihan kurikulum):

```qml
import QtQuick
import QtTest
import "../appkit"

TestCase {
    id: testCase
    name: "AppButton"
    width: 200
    height: 100
    visible: true
    when: windowShown

    Component { id: buttonComp; AppButton { } }

    SignalSpy { id: clickedSpy; signalName: "clicked" }

    function init() {
        clickedSpy.clear()
    }

    function test_nilai_awal() {
        const btn = createTemporaryObject(buttonComp, testCase)
        verify(btn, "AppButton gagal dibuat")
        compare(btn.text, "")
        compare(btn.enabled, true)
    }

    function test_klik_memancarkan_clicked() {
        const btn = createTemporaryObject(buttonComp, testCase,
                                          { text: "OK", width: 80, height: 30 })
        verify(btn)
        clickedSpy.target = btn
        verify(clickedSpy.valid, "SignalSpy tidak terhubung ke 'clicked'")
        mouseClick(btn)
        compare(clickedSpy.count, 1)
    }

    function test_nonaktif_tidak_memancarkan_clicked() {
        const btn = createTemporaryObject(buttonComp, testCase,
                                          { text: "OK", width: 80, height: 30, enabled: false })
        clickedSpy.target = btn
        verify(clickedSpy.valid)
        mouseClick(btn)
        compare(clickedSpy.count, 0)
    }

    function test_klik_di_luar_area_diabaikan() {
        const btn = createTemporaryObject(buttonComp, testCase,
                                          { text: "OK", width: 80, height: 30 })
        clickedSpy.target = btn
        mouseClick(btn, 120, 10)          // x=120 berada di luar tombol (lebar 80)
        compare(clickedSpy.count, 0)
    }

    function test_banyak_klik_data() {
        return [
            { tag: "satu klik",  n: 1 },
            { tag: "lima klik",  n: 5 }
        ]
    }
    function test_banyak_klik(data) {
        const btn = createTemporaryObject(buttonComp, testCase,
                                          { text: "OK", width: 80, height: 30 })
        clickedSpy.target = btn
        for (let i = 0; i < data.n; ++i)
            mouseClick(btn)
        compare(clickedSpy.count, data.n)
    }

    function test_nonaktif_tampil_redup() {
        const btn = createTemporaryObject(buttonComp, testCase, { enabled: false })
        fuzzyCompare(btn.opacity, 0.4, 0.001)
    }
}
```

**Bedah kata per kata:**
- `SignalSpy { id: clickedSpy; signalName: "clicked" }` dibuat sekali. `target` diisi per tes karena objek tombol dibuat per tes.
- `init()` memanggil `clickedSpy.clear()` sebelum setiap tes agar hitungan selalu mulai dari nol.
- `clickedSpy.target = btn` memasang spy ke objek tombol yang baru dibuat.
- `verify(clickedSpy.valid, ...)` memastikan spy benar-benar terhubung. **Ini sangat penting**, lihat jebakan di bawah.
- `mouseClick(btn)` mengeklik pusat tombol lewat jalur input nyata.
- `mouseClick(btn, 120, 10)` mengeklik di koordinat (120, 10) relatif ke tombol, yaitu di luar tombol berukuran 80×30.
- `fuzzyCompare(btn.opacity, 0.4, 0.001)` membandingkan bilangan desimal dengan toleransi.

Jalankan:

```bash
qtt -input tests/tst_appbutton.qml
```

**Jebakan terbesar: spy yang buta.** Bila `signalName` salah ketik (misalnya `"clicke"`), `valid` bernilai `false` dan `count` selamanya `0`. Tes seperti `compare(spy.count, 0)` lalu lulus **secara semu**. Karena itu **selalu** `verify(spy.valid)` terutama pada tes negatif (yang mengharapkan nol). Tes `test_klik_di_luar_area_diabaikan` di atas sengaja memakai spy yang sama dengan tes positif. Pasangan itu yang membuktikan spy bekerja.

**Pilihan lain untuk logika yang sama (memeriksa bahwa klik memancarkan `clicked`):**

| Opsi | Kode | Catatan |
|---|---|---|
| A. `SignalSpy` | `clickedSpy.target = btn; mouseClick(btn); compare(clickedSpy.count, 1)` | Standar, ada `signalArguments` dan `wait` |
| B. `connect` manual | lihat di bawah | Tanpa tipe tambahan, cocok untuk sekali pakai |
| C. Memanggil sinyal langsung | `btn.clicked()` | Hanya menguji sinyal itu sendiri, **bukan** jalur input |
| D. C++ `QSignalSpy` | lihat di bawah | Untuk tes di sisi C++ |

Opsi B:

```qml
property int manual: 0

function test_connect_manual() {
    const btn = createTemporaryObject(buttonComp, testCase, { text: "OK", width: 80, height: 30 })
    const pencatat = () => manual++
    btn.clicked.connect(pencatat)
    mouseClick(btn)
    btn.clicked.disconnect(pencatat)
    compare(manual, 1)
}
```

Opsi D, tes Qt Test di C++ (executable terpisah yang ditautkan ke `Qt6::Test` dan `Qt6::Quick`):

```cpp
#include <QtTest>
#include <QQuickView>
#include <QQuickItem>

class TestAppButton : public QObject
{
    Q_OBJECT
private slots:
    void klik_memancarkan_clicked()
    {
        QQuickView view;
        view.setSource(QUrl::fromLocalFile(QStringLiteral(APPKIT_DIR "/AppButton.qml")));
        view.show();
        QVERIFY(QTest::qWaitForWindowExposed(&view));

        QQuickItem *btn = view.rootObject();
        QVERIFY(btn);
        QSignalSpy spy(btn, SIGNAL(clicked()));
        QVERIFY(spy.isValid());

        QTest::mouseClick(&view, Qt::LeftButton, Qt::NoModifier,
                          QPoint(btn->width() / 2, btn->height() / 2));
        QCOMPARE(spy.count(), 1);
    }
};

QTEST_MAIN(TestAppButton)
#include "tst_appbutton_cpp.moc"
```

- `APPKIT_DIR` adalah makro hasil `target_compile_definitions`. Nama `.moc` mengikuti nama berkas `.cpp`-nya.
- `SIGNAL(clicked())` berbasis string dipakai karena sinyal didefinisikan di QML dan tidak ada saat kompilasi. Clazy (12.2.5) mungkin memberi peringatan, dan di sini itu wajar.
- Pilih QML-nya untuk tes komponen. Pilih C++ untuk tes logika C++ murni atau integrasi.

---

## 12.3.6 `QUICK_TEST_MAIN` dan `ctest`

> *Disiplin yang bisa dijalankan siapa saja dengan satu perintah.*

**Konsep.** `qmltestrunner` bagus untuk iterasi cepat. Untuk proyek, Anda membuat **executable tes sendiri** yang memuat harness Qt Quick Test, lalu mendaftarkannya ke CTest.

```
   tst_*.qml ──▶ [ tst_appkit ] ◄── QUICK_TEST_MAIN ──▶ keluaran teks / JUnit XML / TAP
                       ▲                                     │
        ctest ─────────┘                                     ▼
   (daftar via add_test)                               kode keluar 0 = lulus
```

**`CMakeLists.txt` (akar):**

```cmake
cmake_minimum_required(VERSION 3.21)
project(TestLab LANGUAGES CXX)

find_package(Qt6 6.8 REQUIRED COMPONENTS Qml QuickTest)
qt_standard_project_setup(REQUIRES 6.8)

enable_testing()
add_subdirectory(tests)
```

**`tests/tst_main.cpp`:**

```cpp
#include <QtQuickTest>
QUICK_TEST_MAIN(appkit)
```

**`tests/CMakeLists.txt`:**

```cmake
qt_add_executable(tst_appkit tst_main.cpp)

target_compile_definitions(tst_appkit PRIVATE
    QUICK_TEST_SOURCE_DIR="${CMAKE_CURRENT_SOURCE_DIR}")

target_link_libraries(tst_appkit PRIVATE Qt6::QuickTest Qt6::Qml)

add_test(NAME tst_appkit
    COMMAND tst_appkit
        -o ${CMAKE_BINARY_DIR}/tst_appkit.junit.xml,junitxml
        -o -,txt)

set_tests_properties(tst_appkit PROPERTIES
    ENVIRONMENT "QT_QPA_PLATFORM=offscreen"
    TIMEOUT 120
    LABELS "qml;unit")
```

**Bedah kata per kata:**
- `enable_testing()` (di akar) mengaktifkan CTest. Tanpa ini, `add_test` tidak terdaftar.
- `find_package(Qt6 ... COMPONENTS Qml QuickTest)` mencari modul. Dokumentasi memakai keduanya.
- `QUICK_TEST_MAIN(appkit)` menghasilkan fungsi `main()` lengkap. `appkit` adalah pengenal unik kumpulan tes ini.
- `QUICK_TEST_SOURCE_DIR="..."` memberi tahu harness folder yang dipindai **rekursif** untuk berkas `tst_*.qml`. Tanpa definisi ini, harness memindai **direktori kerja** (biasanya folder tempat executable, yaitu folder build), dan tes Anda "tidak ditemukan".
- `target_link_libraries(... Qt6::QuickTest Qt6::Qml)` menautkan pustaka harness.
- `add_test(NAME ... COMMAND ...)` mendaftarkan executable sebagai tes. Nama target di `COMMAND` otomatis diganti dengan path hasil build-nya.
- `-o berkas,format` menulis hasil ke berkas dalam format tertentu. `-o -,txt` menulis teks ke stdout (`-` berarti stdout). Opsi pertama boleh diulang, tetapi hanya satu yang boleh ke stdout.
- `set_tests_properties(... ENVIRONMENT ...)` menetapkan variabel lingkungan hanya untuk tes ini. `TIMEOUT` membatasi detik. `LABELS` memberi label untuk memfilter.

**Bangun dan jalankan:**

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
```

- `ctest --test-dir build` menjalankan CTest di folder build (CMake ≥ 3.20).
- `--output-on-failure` mencetak keluaran tes hanya bila gagal.

**Menjalankan sebagian saja.** Executable tes menerima opsi Qt Test:

```bash
./build/tests/tst_appkit -platform offscreen -functions
./build/tests/tst_appkit -platform offscreen -input "$PWD/tests/tst_appbutton.qml"
./build/tests/tst_appkit -platform offscreen AppButton::test_klik_memancarkan_clicked
```

Untuk *shadow build* (folder build terpisah), dokumentasi meminta `-input` memakai **path absolut**.

**Opsi baris perintah executable tes** (dari dokumentasi Qt Test/Qt Quick Test):

| Opsi | Tujuan |
|---|---|
| `-platform offscreen` | Jalankan tanpa jendela di layar |
| `-input <folder atau berkas>` | Ganti sumber tes saat runtime |
| `-import <folder>` | Tambah folder import QML |
| `-functions` | Daftar fungsi tes |
| `NamaTestCase::fungsi` | Jalankan satu fungsi |
| `-o berkas,format` | Format: `txt`, `csv`, `junitxml`, `xml`, `lightxml`, `teamcity`, `tap` |
| `-silent`, `-v1`, `-v2`, `-vs` | Tingkat detail log |
| `-eventdelay`, `-keydelay`, `-mousedelay` | Jeda simulasi input (ms) |
| `-maxwarnings n` | Batas jumlah peringatan (0 = tak terbatas, bawaan 2000) |
| `-nocrashhandler` | Matikan penangan crash agar bisa di-debug |

**Variabel lingkungan:**

| Variabel | Fungsi |
|---|---|
| `QT_QPA_PLATFORM=offscreen` | Sama dengan `-platform offscreen` |
| `QTEST_FUNCTION_TIMEOUT=ms` | Batas waktu satu fungsi tes (bawaan 5 menit), lewat itu tes dihentikan seperti crash |
| `QTEST_FATAL_FAIL=1` | Kegagalan pertama menghentikan seluruh eksekusi (Qt 6.1+). Berguna untuk memasang `gdb` pada kegagalan sesekali (12.1.6). |
| `QTEST_DISABLE_CORE_DUMP`, `QTEST_DISABLE_STACK_DUMP` | Matikan core dump atau stack dump saat crash |

**Opsi `ctest` yang berguna:**

| Perintah | Tujuan |
|---|---|
| `ctest --test-dir build --output-on-failure` | Jalankan semua, tampilkan keluaran yang gagal |
| `ctest ... -R appkit` | Hanya tes yang namanya cocok regex |
| `ctest ... -L unit` | Hanya tes berlabel `unit` |
| `ctest ... -j4` | Paralel |
| `ctest ... --rerun-failed` | Ulangi hanya yang gagal tadi |
| `ctest ... --repeat until-fail:20` | Ulangi sampai gagal (mencari tes *flaky*, dibahas di 12.4) |
| `ctest ... --timeout 60` | Batas waktu bawaan per tes |

**`QUICK_TEST_MAIN_WITH_SETUP`: menjalankan C++ sebelum tes QML.** Ganti `tst_main.cpp`:

```cpp
#include <QtQuickTest>
#include <QQmlEngine>
#include <QStandardPaths>

class Setup : public QObject
{
    Q_OBJECT
public slots:
    void applicationAvailable()
    {
        // Jangan menyentuh konfigurasi/cache asli pengguna selama tes
        QStandardPaths::setTestModeEnabled(true);
    }

    void qmlEngineAvailable(QQmlEngine *engine)
    {
        Q_UNUSED(engine)   // di sini: addImportPath(), daftarkan tipe C++, context property
    }

    void cleanupTestCase() { }
};

QUICK_TEST_MAIN_WITH_SETUP(appkit, Setup)

#include "tst_main.moc"
```

**Bedah:**
- Kerangka kerja memanggil slot dengan **nama tetap**. `applicationAvailable()` dipanggil tepat setelah objek aplikasi dibuat dan sebelum mesin QML ada. `qmlEngineAvailable(QQmlEngine *)` dipanggil **sekali untuk setiap berkas tes QML**, jadi setiap berkas punya mesin QML sendiri. `cleanupTestCase()` dipanggil setelah eksekusi selesai.
- `QStandardPaths::setTestModeEnabled(true)` mengalihkan lokasi tulis standar ke area uji supaya tes tidak merusak data asli.
- `#include "tst_main.moc"`: karena `Q_OBJECT` didefinisikan di berkas `.cpp`, AUTOMOC menghasilkan `tst_main.moc` yang harus di-include. Nama mengikuti nama berkas.

**Pola resmi untuk proyek nyata: uji melalui modul.** Dokumentasi menyarankan memisahkan tes dari logika aplikasi dan membuat modul QML sebagai pustaka yang ditautkan ke tes:

```cmake
# appkit/CMakeLists.txt
qt_add_library(AppKit STATIC)
qt_add_qml_module(AppKit URI AppKit QML_FILES AppButton.qml Counter.qml Kotak.qml)

# tests/CMakeLists.txt
target_link_libraries(tst_appkit PRIVATE Qt6::QuickTest Qt6::Qml AppKit AppKitplugin)
```

Lalu tes memakai `import AppKit` sebagai ganti `import "../appkit"`. Keuntungannya: tes menjalankan kode yang sama dengan produksi (termasuk kompilasi QML). Lab ini memakai *import direktori* demi kesederhanaan dan umpan balik cepat dengan `qmltestrunner`.

**Menjalankan tes dalam sandbox** (pola dasar bubblewrap, seperti di 12.2.1; tanpa jaringan dan hanya-baca):

```bash
bwrap --ro-bind /usr /usr --symlink usr/lib /lib --symlink usr/lib /lib64 \
      --symlink usr/bin /bin --ro-bind /etc/fonts /etc/fonts \
      --proc /proc --dev /dev --tmpfs /tmp --unshare-all --die-with-parent \
      --ro-bind "$PWD" /work --chdir /work \
      ./build/tests/tst_appkit -platform offscreen -input /work/tests
```

- `--ro-bind /etc/fonts` memberi konfigurasi font. Tanpa font, ukuran teks bisa nol dan tes input gagal.
- `-input /work/tests` diperlukan karena path yang ditanam saat kompilasi (`QUICK_TEST_SOURCE_DIR`) tidak ada di dalam sandbox.
- Jalankan dulu tanpa sandbox untuk memastikan semuanya hijau. Sandbox sebaiknya dipakai untuk kode yang tidak Anda percayai.

**Sambungkan ke skrip pemeriksa 12.2.6.** Tambahkan ke `tools/check.sh`:

```bash
echo "==> uji (ctest, offscreen)"
ctest --test-dir "$BUILD" --output-on-failure || rc=1
```

---

## D. Terminologi esensial

| Istilah | Arti dan contoh |
|---|---|
| Tes unit | Pemeriksaan otomatis atas satu unit kecil dan terisolasi |
| Test case / test function | Kumpulan tes (`TestCase`) dan satu tes di dalamnya (`test_...`) |
| Asersi | Pernyataan yang harus benar: `compare`, `verify` |
| Fixture | Penyiapan dan pembersihan tes: `init`, `cleanup`, `initTestCase`, `cleanupTestCase` |
| Tes data-driven | Satu fungsi tes dijalankan untuk banyak baris data (`_data`) |
| Tag | Label baris data yang dicetak saat baris itu gagal |
| Tes regresi | Tes yang mencegah bug lama kembali |
| Asinkron | Hasil baru ada nanti, setelah event diproses |
| Event loop | Mekanisme yang memproses event. `tryCompare` dan `wait` memprosesnya, `sleep` tidak. |
| Polling | Memeriksa berulang sampai kondisi terpenuhi |
| SignalSpy | Pencatat kemunculan sinyal |
| Harness | Program pengelola yang menemukan dan menjalankan tes (`QUICK_TEST_MAIN`) |
| Test runner | Program yang menjalankan berkas tes (`qmltestrunner`) |
| Headless / offscreen | Menjalankan GUI tanpa layar nyata |
| XFAIL / XPASS | Gagal yang diharapkan (dihitung lulus) / lulus yang tak diharapkan (dihitung gagal) |
| SKIP | Tes dilewati |
| JUnit XML / TAP | Format laporan mesin yang dipahami banyak sistem CI |
| CTest | Pelari tes bawaan CMake |
| Flaky test | Tes yang kadang lulus kadang gagal tanpa perubahan kode |
| Mutation check | Merusak kode sengaja untuk memastikan tes menjadi merah |

## E. Hubungan dengan modul lain

```
 Prasyarat                            Modul 12.3                  Lanjutan
 ─────────                            ──────────                  ────────
 3.x Properti, binding, signal  ─┐
 5.1 Komponen sebagai API       ─┤
 6.x/7.x Animasi, Timer, Loader ─┼─▶  Qt Quick Test  ──────────┬─▶ 12.4 Piramida uji, headless, CI,
 8.3 CMake                      ─┤                             │        tes flaky, cakupan
 10.x Interop C++ (Setup/engine)─┤                             └─▶ pemeliharaan: tes jadi dokumentasi hidup
 12.1 Reproduksi bug            ─┤
 12.2 Lint tes dan skrip check  ─┘
```

- **12.1:** setiap bug yang direproduksi di debugging menjadi tes regresi.
- **12.2:** `qmllint` juga berlaku untuk berkas tes. `tools/check.sh` kini memanggil `ctest`.
- **12.4:** menaruh tes ini dalam strategi berlapis (piramida), menjalankannya headless di CI, dan menangani tes yang tidak stabil.

## F. Sumber referensi

**Qt Quick Test dan Qt Test (Qt 6.12)**
- Qt Quick Test: https://doc.qt.io/qt-6/qtquicktest-index.html
- Tipe QML Qt Quick Test: https://doc.qt.io/qt-6/qttest-qmlmodule.html
- `TestCase`: https://doc.qt.io/qt-6/qml-qttest-testcase.html
- `SignalSpy`: https://doc.qt.io/qt-6/qml-qttest-signalspy.html
- `TouchEventSequence`: https://doc.qt.io/qt-6/qml-qttest-toucheventsequence.html
- C++ API Qt Quick Test (`QUICK_TEST_MAIN`): https://doc.qt.io/qt-6/qtquicktest-module.html
- `QUICK_TEST_MAIN_WITH_SETUP`: https://doc.qt.io/qt-6/qquicktest.html#QUICK_TEST_MAIN_WITH_SETUP
- Qt Test Overview (opsi baris perintah, variabel lingkungan): https://doc.qt.io/qt-6/qtest-overview.html
- Qt Test Best Practices: https://doc.qt.io/qt-6/qttest-best-practices.html
- Qt Test Tutorial: https://doc.qt.io/qt-6/qtest-tutorial.html
- Membuat objek secara dinamis: https://doc.qt.io/qt-6/qtqml-javascript-dynamicobjectcreation.html
- `Component`: https://doc.qt.io/qt-6/qml-qtqml-component.html
- `QQmlEngine`: https://doc.qt.io/qt-6/qqmlengine.html
- `QStandardPaths` (mode uji): https://doc.qt.io/qt-6/qstandardpaths.html
- Build dengan CMake: https://doc.qt.io/qt-6/cmake-manual.html
- Qt Creator, membangun dan menjalankan tes: https://doc.qtcreator/creator-how-to-build-and-run-tests.html
- Format JUnit: https://junit.org/ · TAP: https://testanything.org

**CMake dan CTest**
- `ctest`: https://cmake.org/cmake/help/latest/manual/ctest.1.html
- `add_test`: https://cmake.org/cmake/help/latest/command/add_test.html
- `set_tests_properties`: https://cmake.org/cmake/help/latest/command/set_tests_properties.html
- `enable_testing`: https://cmake.org/cmake/help/latest/command/enable_testing.html

Halaman dokumentasi Qt di atas yang bagian dasarnya (Qt Quick Test, `TestCase`, `SignalSpy`, Qt Test Overview) sudah saya buka dan periksa saat menyusun materi ini. Sisanya adalah halaman resmi yang stabil, dan satu tautan Qt Creator di atas mungkin perlu Anda periksa ulang ejaannya di dokumentasi Qt Creator (`https://doc.qt.io/qtcreator/creator-how-to-build-and-run-tests.html`). Beri tahu saya bila ada yang berubah atau tak terbuka.

## G. Tips dan praktik terbaik

1. **Satu tes, satu alasan gagal.** Nama deskriptif: `test_klik_memancarkan_clicked`, bukan `test1`.
2. **Selalu pakai `createTemporaryObject`.** Objek dibuang bahkan saat tes gagal.
3. **Tes regresi lebih dulu.** Tulis tes yang merah untuk bug, lalu perbaiki.
4. **Lakukan *mutation check*.** Rusak kode dengan sengaja sekali-sekali untuk memastikan tes benar-benar bisa merah.
5. **Gunakan `tryCompare` dan `SignalSpy.wait`, bukan `wait(ms)`.**
6. **Set ukuran eksplisit** pada item yang diuji input. Jangan bergantung pada font.
7. **Jadikan peringatan sebagai kegagalan** dengan `failOnWarning(/.?/)` di `init()` (Qt 6.3+).
8. **Cepat dan lokal:** `qtt -input tests/xxx.qml` selagi menulis, `ctest` penuh sebelum commit dan di CI.
9. **Lint berkas tes juga** (`qmllint tests/*.qml`).
10. **Kunci versi alat.** Dokumentasi menyatakan tidak ada jaminan kompatibilitas biner untuk Qt Quick Test, jadi tes Anda dibangun untuk versi Qt yang Anda pakai.
11. **Isolasi sisi sistem:** `-platform offscreen`, mode uji `QStandardPaths`, tanpa jaringan, tanpa rahasia dalam data tes.

## H. Potensi kesalahan umum dan solusi

| Kesalahan | Gejala | Solusi |
|---|---|---|
| Tes yang bergantung pada waktu (`wait(500)`) | Kadang lulus kadang gagal | `tryCompare`, `tryVerify`, `SignalSpy.wait` |
| Tes yang berbagi keadaan | Tes lulus sendiri tetapi gagal bersama | Objek baru per tes (`createTemporaryObject`), reset di `init()` |
| Tidak membuat objek sementara | Objek tersisa bila tes gagal, memblokir event tes berikutnya | `createTemporaryObject` / `createTemporaryQmlObject` |
| Lupa `when: windowShown` pada tes input | Event tidak diantar, tes gagal tanpa alasan jelas | Tambahkan `when: windowShown` |
| `SignalSpy` salah nama sinyal | `count == 0` lolos semu | `verify(spy.valid)` pada semua tes spy |
| Menguji jeroan (`findChild`, id internal) | Tes patah saat refaktor | Uji API publik: properti, sinyal, fungsi |
| Bergantung pada ukuran implisit/font | Lulus di laptop, gagal di CI | Ukuran eksplisit di properti awal |
| Fungsi pembantu diawali `test_` | Pembantu ikut dijalankan sebagai tes | Ganti nama (mis. `buatTombol()`) |
| Mengandalkan urutan abjad | Tes pecah saat nama diubah | Setiap tes mandiri |
| Membandingkan desimal dengan `compare` | Gagal karena presisi | `fuzzyCompare(a, b, delta)` |
| `QUICK_TEST_SOURCE_DIR` tidak diset | "Tidak ada tes" atau tes dari folder yang salah | Definisikan ke folder tes (12.3.6) |
| `-input` relatif pada shadow build | File tes tidak ditemukan | Pakai path absolut |
| Jendela tes muncul dan mencuri fokus | Mengganggu desktop, tes input tak stabil | `-platform offscreen` |
| Tes menyentuh konfigurasi asli | Pengaturan Anda berubah | `QStandardPaths::setTestModeEnabled(true)` |
| Tes yang tak pernah merah | Rasa aman palsu | *Mutation check* dan asersi yang tidak lemah |

## I. Latihan 15 menit dan cek pemahaman

**Latihan (dari kurikulum): tulis uji untuk `AppButton` (Modul 5.1) yang memeriksa bahwa signal `clicked` dipancarkan saat tap disimulasikan.**

1. Buat folder `test-lab` dan tiga berkas di `appkit/` (bagian C). Sesuaikan `AppButton` dengan versi Modul 5.1 Anda bila berbeda.
2. Buat `tests/tst_appbutton.qml` **tanpa melihat** bagian 12.3.5 dulu. Kerangka:
   ```qml
   import QtQuick
   import QtTest
   import "../appkit"

   TestCase {
       id: testCase
       name: "AppButton"
       width: 200; height: 100; visible: true
       when: windowShown

       Component { id: buttonComp; AppButton { } }
       SignalSpy { id: spy; signalName: "clicked" }

       // 1) klik memancarkan clicked tepat sekali
       // 2) tombol nonaktif tidak memancarkan clicked
       // 3) klik di luar area tidak memancarkan clicked
   }
   ```
3. Jalankan: `qtt -input tests/tst_appbutton.qml`. Semua harus hijau.
4. **Mutation check:** di `AppButton.qml`, kosongkan `onClicked: root.clicked()`. Skenario 1 harus **merah**. Kembalikan.
5. Bandingkan dengan jawaban kunci di bagian 12.3.5. Perhatikan `verify(spy.valid)`.
6. Jalankan lewat `ctest`: bangun proyek dan jalankan `ctest --test-dir build --output-on-failure`.
7. **Bonus 1:** jalankan `tst_kotak.qml`, lakukan mutation check dengan `toggle() { height = 150 }`, lalu baca keluaran gagalnya.
8. **Bonus 2:** tambahkan `function init() { failOnWarning(/.?/) }` ke `tst_appbutton.qml`. Sengaja munculkan peringatan dengan `console.warn("x")` di sebuah tes dan pastikan tes menjadi merah.
9. **Bonus 3:** pakai `-functions` untuk mendaftar fungsi tes, lalu jalankan satu fungsi saja.

**Cek pemahaman: kapan memakai `tryCompare` alih-alih `compare`?**

Gunakan `tryCompare` bila nilai yang diperiksa **berubah akibat peristiwa asinkron**: timer, animasi, pemuatan gambar, jaringan, atau sinyal yang diantre. Nilainya belum final saat baris tes dijalankan.
- `compare` memeriksa **sekali dan seketika**, jadi akan gagal pada saat yang salah.
- `tryCompare` memeriksa **berulang sambil memproses event** sampai nilainya cocok atau waktu habis (bawaan 5000 ms).
- Untuk perubahan **sinkron**, `compare` tetap yang tepat dan lebih sederhana.
- Bila objek yang diperiksa bisa `null` sementara (misalnya `listView.currentItem`), gunakan `tryVerify` dulu untuk menunggu objek ada, baru `compare`.

---

Modul 12.3 selesai. Berikutnya **Modul 12.4 — Strategi Pengujian dan Kualitas** (piramida uji, mock dan data uji, uji headless dengan `offscreen`, menangani tes yang tidak stabil, cakupan kode, dan review kode serta definisi selesai).

Dua catatan sebelum mulai. Pertama, **koreksi untuk Modul 12.3**: di daftar referensi, tautan Qt Creator ditulis salah (`doc.qtcreator/...`), dan catatan sesudahnya yang menyuruh Anda memeriksa ejaan tidak perlu. Tautan yang benar adalah https://doc.qt.io/qtcreator/creator-how-to-build-and-run-tests.html. Kedua, ini **modul terakhir Fase 12**: Modul 12.4 — Strategi Pengujian dan Kualitas.

---

# Audit singkat sebelum materi

Hasil pencocokan teks kurikulum Modul 12.4 dengan dokumentasi Qt 6.12, manual CTest (CMake 4.5), dokumentasi gcovr dan Coco, serta bacaan acuan tentang tes dan flakiness.

| # | Temuan | Status | Tindakan |
|---|---|---|---|
| 1 | Urutan dan prasyarat | 12.4 menyatukan 12.1–12.3 dan bersandar pada Fase 8 (CMake), 9.4 (aksesibilitas), dan 10 (C++). Tidak ada loncatan. | Tidak ada perubahan |
| 2 | Contoh `QT_QPA_PLATFORM=offscreen ctest --test-dir build --output-on-failure` | Valid (`--test-dir` butuh CMake ≥ 3.20). Dokumentasi Qt Test menyebut dukungan penuh plugin offscreen saat ini pada X11, dan di mesin tanpa GL perlu juga `QT_QUICK_BACKEND=software`. | **TAMBAHAN** di 12.4.3 |
| 3 | Tabel lapisan | Benar. "Uji end-to-end terskrip" tidak punya alat bawaan Qt open-source (Squish bersifat komersial). "Manual terarah (Orca)" di Linux sering butuh `QT_LINUX_ACCESSIBILITY_ALWAYS_ON=1`. | **TAMBAHAN** di 12.4.1 |
| 4 | 12.4.2 Mock dan data uji | QML punya beberapa teknik tiruan: injeksi properti, tipe tiruan, file selector `+mock`, registrasi dari C++. Belum ada data builder dan kontrol waktu. | **TAMBAHAN** |
| 5 | 12.4.4 Tes tidak stabil | Alat deteksinya belum ada: `ctest --repeat`, `--schedule-random`, label karantina, `QTEST_FATAL_FAIL`. | **TAMBAHAN** |
| 6 | 12.4.5 Cakupan | Untuk C++ ada alat gratis (gcov, gcovr, lcov, llvm-cov). Untuk QML, alat yang saya temukan hanyalah Qt Coco, yang komersial. | **TAMBAHAN**, dengan matriks skenario sebagai alternatif |
| 7 | 12.4.6 Review dan definisi selesai | Hanya berupa judul tanpa isi. | Dibangun: checklist, template PR, alur review di terminal |
| 8 | Latihan "tandai satu uji paling lambat" | CTest hanya melihat per-*registrasi*, bukan per fungsi QML. | **TAMBAHAN**: cara mengukur per fungsi lewat JUnit Qt |
| 9 | "Tes yang bergantung pada urutan eksekusi" | Benar, dan bisa dibuktikan secara mekanis dengan urutan acak. | Dihubungkan ke 12.4.4 |

---

# Modul 12.4 — Strategi Pengujian dan Kualitas

```
 12.1 Debugging [selesai] ─▶ 12.2 Statis [selesai] ─▶ 12.3 Qt Quick Test [selesai] ─▶ ► 12.4 Strategi & Kualitas ◄
                                                      (MENYUSUN semuanya jadi proses yang berulang)
```

## Daftar isi modul ini (`[+]` = tambahan di luar kurikulum)

- **A.** Deskripsi dan peran · **B.** Konsep dan filosofi · **C.** Persiapan lab
- **12.4.1** Piramida uji `[+ pemetaan ke alat Qt, label CTest, aksesibilitas manual, anti-pola]`
- **12.4.2** Mock dan data uji `[+ empat teknik tiruan, data builder, kontrol waktu, file selector]`
- **12.4.3** Uji headless dengan `offscreen` `[+ backend software, font, kontainer tanpa jaringan, Xvfb]`
- **12.4.4** Menangani tes yang tidak stabil `[+ taksonomi penyebab, resep deteksi, karantina]`
- **12.4.5** Cakupan kode `[+ gcov/gcovr, alternatif LLVM dan lcov, QML tanpa alat, mutation check]`
- **12.4.6** Review kode dan definisi selesai `[+ DoD, checklist peninjau, alur terminal]`
- **D.** Terminologi · **E.** Hubungan modul · **F.** Referensi · **G.** Tips · **H.** Kesalahan umum · **I.** Latihan dan cek pemahaman

---

## A. Deskripsi konkret dan peran dalam kurikulum

Tiga modul sebelumnya memberi *alat*: debugger dan log (12.1), linter dan formatter (12.2), serta kerangka tes (12.3). Modul ini mengubah alat menjadi **proses**:
- lapisan uji yang seimbang,
- tiruan dan data yang terkendali,
- eksekusi tanpa layar yang bisa diulang di mesin mana pun,
- penanganan tes yang tidak stabil,
- cakupan sebagai diagnostik,
- dan kesepakatan manusia: review serta definisi "selesai".

Kualitas bukan hasil upaya heroik menjelang rilis, melainkan hasil kebiasaan kecil yang dijalankan otomatis dan terus-menerus.

## B. Konsep kunci dan filosofi

**1. Umpan balik berlapis.** Semakin cepat bug ketahuan, semakin murah perbaikannya.

```
 detik       menit              puluhan menit        hari
  │           │                    │                  │
 qmlls ─▶ unit+lint ─▶ komponen ─▶ integrasi/CI ─▶ pengguna nyata
 (12.2)    (hook)      (12.3)     (12.4)            (produksi)
  murah ◄──────────────── biaya & keterlambatan ──────────────▶ mahal
```

**2. Portofolio, bukan satu jenis tes.** Setiap lapisan membeli jenis keyakinan yang berbeda dengan harga berbeda. Tidak ada satu lapisan yang cukup.

**3. Determinisme dan hermetik.** Tes yang baik tidak bergantung pada jaringan, waktu, urutan, font, atau mesin. Dengan input sama, hasilnya sama.

**4. Tiruan hanya di perbatasan.** Gantilah hal yang lambat atau tak terkendali (jaringan, jam, berkas, perangkat keras, acak), bukan logika Anda sendiri.

**5. Cakupan adalah diagnostik, bukan target.** Angka cakupan menjawab "baris mana yang belum pernah dijalankan", bukan "apakah perilakunya benar".

**6. Kualitas adalah kesepakatan sosial.** Alat menegakkan yang bisa diotomatiskan. Manusia memeriksa desain, risiko, dan kejelasan.

**7. Keamanan rantai kualitas.** Pipeline menjalankan kode. Jalankan di lingkungan terisolasi, tanpa jaringan dan rahasia, terutama untuk kontribusi dari luar.

**Untuk pembaca non-IT:** bayangkan pabrik mobil. Ada pemeriksaan tiap baut (unit), tiap rakitan (komponen), uji jalan beberapa unit (integrasi), dan uji tabrak beberapa mobil saja (E2E), karena uji tabrak mahal dan lambat. Pemeriksa manusia melihat hal yang tak bisa diukur mesin: kenyamanan dan keselamatan nyata.

## C. Persiapan lab

Kita melanjutkan `test-lab` dari Modul 12.3 dan mengatur ulang tes per lapisan:

```bash
cd test-lab
mkdir -p tests/unit tests/component tests/mocks
mv tests/tst_math.qml tests/unit/
mv tests/tst_kotak.qml tests/tst_appbutton.qml tests/tst_counter.qml tests/tst_input.qml tests/component/
sed -i 's#"\.\./appkit"#"../../appkit"#' tests/component/tst_*.qml
```

**Bedah:**
- `mkdir -p` membuat folder bertingkat sekaligus.
- `mv` memindahkan berkas ke folder lapisannya: `tst_math.qml` ke `unit/` (logika murni), sisanya ke `component/`.
- `sed -i 's#A#B#' berkas` mengganti teks `A` menjadi `B` di tempat. Tanda `#` dipakai sebagai pemisah supaya garis miring tidak perlu di-escape. `\.` adalah titik harfiah.
- Perubahan itu menyesuaikan jalur import karena berkas turun satu tingkat folder.

Di akar `CMakeLists.txt`, tambahkan komponen `Test` (akan dipakai untuk tes C++ di 12.4.5):

```cmake
find_package(Qt6 6.8 REQUIRED COMPONENTS Qml QuickTest Test)
```

---

## 12.4.1 Piramida uji

> *Bangunan kokoh berdiri di atas fondasi yang lebar.*

**Konsep.** Piramida uji adalah metafora tentang kelompok tes menurut granularitasnya. Intinya, sebaiknya ada jauh lebih banyak tes unit tingkat rendah daripada tes lingkup luas yang berjalan lewat GUI. Alasannya: tes end-to-end lewat UI cenderung rapuh, mahal ditulis, dan memakan waktu, serta lebih rentan terhadap nondeterminisme yang merusak kepercayaan terhadapnya.

```
              ╱╲
             ╱E2E╲            sedikit: aplikasi utuh, lambat, rapuh
            ╱──────╲
           ╱Integrasi╲        beberapa: backend nyata + UI bersama
          ╱───────────╲
         ╱  Komponen   ╲      cukup: satu komponen QML + input simulasi
        ╱───────────────╲
       ╱  Unit (C++, JS) ╲    banyak: logika murni, ms per tes
      ╱───────────────────╲
     [ Statis: qmllint · qmlformat · -Wall · clazy ]   ← fondasi paling lebar dan murah
     [ Manual terarah: aksesibilitas, lintas platform ] ← atap kecil yang tak bisa diotomatiskan
```

**Pemetaan ke proyek Qt:**

| Lapisan | Contoh di lab | Alat | Label CTest |
|---|---|---|---|
| Statis | Semua berkas | `qmllint`, `qmlformat`, `-Wall`, clazy (12.2) | n/a |
| Unit | `hitungDiskon` (C++), fungsi JS murni (`tst_math.qml`) | Qt Test, `qmltestrunner` | `unit` |
| Komponen | `AppButton`, `Kotak`, `Counter`, `PesanView` + tiruan | Qt Quick Test (12.3) | `component` |
| Integrasi | Backend nyata + view bersama | Qt Quick Test dengan setup C++ | `integration` |
| E2E | Memuat `Main.qml` utuh dan menjalankan alur penting | Qt Test + `QQmlApplicationEngine`, atau Squish (komersial) | `e2e` |
| Manual terarah | Aksesibilitas, tampilan lintas platform | Daftar periksa, Orca | n/a |

**Aturan praktis: uji di lapisan terendah yang bisa menangkap bug itu.** Bug logika diskon tidak perlu E2E. Cukup satu tes unit. Bug "tombol tak merespons klik" butuh lapisan komponen, bukan unit.

**Perbandingan kasar** seperti 70/20/10 hanyalah titik awal, bukan hukum. Yang penting arahnya: lebar di bawah, sempit di atas.

**Anti-pola:**
- **Kerucut es krim:** banyak tes manual dan E2E, sedikit unit. Lambat, rapuh, mahal.
- **Jam pasir:** unit dan E2E ada, tetapi lapisan komponen kosong. Bug antarmuka baru ketahuan di E2E yang lambat.

**Mendaftarkan lapisan ke CTest.** Ganti blok `add_test` dan `set_tests_properties` dari Modul 12.3.6 di `tests/CMakeLists.txt` dengan ini:

```cmake
qt_add_executable(tst_appkit tst_main.cpp)

target_compile_definitions(tst_appkit PRIVATE
    QUICK_TEST_SOURCE_DIR="${CMAKE_CURRENT_SOURCE_DIR}")

target_link_libraries(tst_appkit PRIVATE Qt6::QuickTest Qt6::Qml)

function(add_qml_suite name subdir label)
    add_test(NAME ${name}
        COMMAND tst_appkit -input ${CMAKE_CURRENT_SOURCE_DIR}/${subdir})
    set_tests_properties(${name} PROPERTIES
        ENVIRONMENT "QT_QPA_PLATFORM=offscreen;QT_QUICK_BACKEND=software"
        TIMEOUT 120
        LABELS "${label}")
endfunction()

add_qml_suite(qml_unit      unit      unit)
add_qml_suite(qml_component component component)
```

**Bedah kata per kata:**
- `function(add_qml_suite name subdir label) ... endfunction()` mendefinisikan fungsi CMake dengan tiga parameter. `${name}` dan seterusnya adalah nilai parameternya.
- `COMMAND tst_appkit -input <folder>` menjalankan **executable yang sama** tetapi dengan folder tes berbeda. Opsi `-input` menimpa folder bawaan.
- `ENVIRONMENT "A=1;B=2"` menetapkan beberapa variabel lingkungan untuk tes itu. Arti kedua variabel itu dibahas di 12.4.3.
- `LABELS "${label}"` memberi label agar tes bisa disaring.
- Baris `add_qml_suite(...)` mendaftarkan satu suite per lapisan. Saat proyek Anda punya backend nyata, tambahkan satu baris `add_qml_suite(qml_integration integration integration)`.

**Menjalankan per lapisan:**

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build -N                 # daftar tes tanpa menjalankan
ctest --test-dir build --print-labels     # daftar label
ctest --test-dir build -L unit --output-on-failure
ctest --test-dir build -L component --output-on-failure
ctest --test-dir build -LE e2e            # semua kecuali label e2e
```

**Bedah:** `-N` hanya mendaftar. `-L <regex>` menyertakan tes yang labelnya cocok. `-LE <regex>` mengecualikan. Dua opsi terakhir berguna: tes cepat dijalankan terus-menerus, tes lambat di CI saja.

**Lapisan manual terarah: aksesibilitas dengan Orca.** Otomatisasi tak bisa menggantikan telinga manusia. Cara cepat di Linux:
1. Pastikan aplikasi tampil pada daftar aplikasi aksesibel (`orca -l`). Qt mengaktifkan jembatan AT-SPI berdasarkan status bus aksesibilitas, dan jika tidak terdeteksi, variabel `QT_LINUX_ACCESSIBILITY_ALWAYS_ON=1` memaksanya. Dalam satu laporan bug Debian, mengekspor variabel itu sebelum menjalankan aplikasi membuat aplikasi tersebut muncul pada keluaran `orca -l`.
2. Hati-hati: pengelola Qt dan Debian membahas bahwa menyalakannya selalu membawa dampak performa yang besar, sehingga tidak dianjurkan sebagai pengaturan global. Pakai hanya saat menguji.
3. Panduan lama menyebut `QT_ACCESSIBILITY=1`. Komentar di pelacak bug Gentoo menyatakan variabel itu sudah dihapus sejak 2011.
4. Gunakan daftar periksa: urutan Tab masuk akal, setiap kontrol punya `Accessible.name` dan peran, kontras cukup, semua fungsi bisa dijalankan dari keyboard (Modul 9.4 dan 6.3).

**Pilihan alat untuk lapisan E2E:**

| Opsi | Catatan |
|---|---|
| Qt Test + `QQmlApplicationEngine` memuat `Main.qml`, mencari item lewat `objectName` | Gratis, kontrol penuh, butuh disiplin `objectName` |
| Qt Quick Test dengan `Component` yang memuat halaman utama | Lebih ringan, cocok untuk alur satu halaman |
| Squish (komersial) | Perekaman dan skrip lintas toolkit |
| Pengujian aksesibilitas via AT-SPI (Python `pyatspi`/dogtail) | Menjalankan aplikasi seperti pembaca layar |

---

## 12.4.2 Mock dan data uji

> *Yang terkendali bisa diuji. Yang diuji bisa dipercaya.*

**Konsep.** Sebuah komponen jarang berdiri sendiri: ia memanggil backend, jam, jaringan, atau berkas. Untuk mengujinya secara deterministik, ketergantungan itu diganti dengan **test double** (pengganti uji):

| Jenis | Fungsi | Contoh |
|---|---|---|
| Dummy | Mengisi parameter, tak dipakai | Objek kosong |
| Stub | Mengembalikan jawaban tetap | Backend yang selalu memberi 3 pesan |
| Fake | Implementasi sederhana yang bekerja | Penyimpanan dalam memori |
| Spy | Stub yang juga mencatat pemanggilan | `dipanggil++` |
| Mock | Menegaskan *interaksi* yang diharapkan | "muat() dipanggil tepat sekali" |

Dua gaya verifikasi: **keadaan** (apa hasilnya) dan **interaksi** (apa yang dipanggil). Utamakan keadaan, dan pakai interaksi bila efek sampingnya *adalah* hasilnya. Bacaan klasik: *Mocks Aren't Stubs* (Fowler).

**Aturan emas:** tiruan hanya di perbatasan yang tak deterministik atau mahal, dan jangan menirukan tipe yang bukan milik Anda. Google menulis panduan singkat tentang itu: *Testing on the Toilet: Don't Mock Types You Don't Own*.

**Teknik 1 dan 2: injeksi lewat properti dan tipe tiruan.** Komponen menerima backend dari luar, jadi tes bisa menyuntikkan tiruan.

`appkit/PesanView.qml`:

```qml
import QtQuick

Item {
    id: root

    // Kontrak backend: properti `daftar` (array) dan fungsi `muat()`
    required property var backend

    implicitWidth: 200
    implicitHeight: 40

    Text {
        id: info
        objectName: "info"
        text: "Pesan: " + root.backend.daftar.length
    }

    AppButton {
        objectName: "tombolMuat"
        anchors.right: parent.right
        width: 60
        height: 30
        text: "Muat"
        onClicked: root.backend.muat()
    }
}
```

`tests/mocks/PesanSumberTiruan.qml`:

```qml
import QtQuick

QtObject {
    property var daftar: []          // keadaan yang dibaca view
    property var hasil: []           // data deterministik yang "dimuat"
    property int dipanggil: 0        // spy: berapa kali muat() dipanggil
    signal gagal(string alasan)

    function muat() {
        dipanggil++
        daftar = hasil
    }
}
```

`tests/fixtures.js` (data builder):

```js
.pragma library

function pesan(override) {
    return Object.assign({ id: 1, judul: "Halo", dibaca: false }, override || {})
}

function daftarPesan(n) {
    const hasil = []
    for (let i = 1; i <= n; ++i)
        hasil.push(pesan({ id: i, judul: "Pesan " + i }))
    return hasil
}
```

`tests/component/tst_pesanview.qml`:

```qml
import QtQuick
import QtTest
import "../../appkit"
import "../mocks"
import "../fixtures.js" as Fx

TestCase {
    id: testCase
    name: "PesanView"
    width: 300
    height: 100
    visible: true
    when: windowShown

    Component { id: tiruanComp; PesanSumberTiruan { } }
    Component { id: viewComp; PesanView { } }

    function buatView(hasil) {
        const tiruan = createTemporaryObject(tiruanComp, testCase, { hasil: hasil })
        const view = createTemporaryObject(viewComp, testCase, { backend: tiruan })
        verify(tiruan && view, "gagal membuat tiruan atau view")
        return { tiruan: tiruan, view: view }
    }

    function test_awalnya_kosong() {
        const s = buatView(Fx.daftarPesan(3))
        compare(findChild(s.view, "info").text, "Pesan: 0")
        compare(s.tiruan.dipanggil, 0)
    }

    function test_muat_memanggil_backend_dan_memperbarui_teks() {
        const s = buatView(Fx.daftarPesan(3))
        mouseClick(findChild(s.view, "tombolMuat"))
        compare(s.tiruan.dipanggil, 1)                        // verifikasi interaksi
        compare(findChild(s.view, "info").text, "Pesan: 3")   // verifikasi keadaan
    }

    function test_muat_data_kosong() {
        const s = buatView([])
        mouseClick(findChild(s.view, "tombolMuat"))
        compare(findChild(s.view, "info").text, "Pesan: 0")
    }
}
```

**Bedah kata per kata:**
- `required property var backend` memaksa pemakai `PesanView` menyebut backend-nya. Komentar di atasnya mendokumentasikan **kontrak** (properti `daftar`, fungsi `muat()`). Pada tipe `var` kontraknya tidak dijaga kompiler, jadi dokumentasi dan tes yang menjaganya.
- `PesanSumberTiruan` adalah spy sekaligus stub. `hasil` menyimpan data deterministik, `dipanggil` mencatat interaksi, dan `muat()` meniru backend nyata tanpa jaringan.
- `.pragma library` membuat `fixtures.js` pustaka tanpa keadaan yang dipakai bersama. `Object.assign(dasar, override)` menyalin nilai bawaan lalu menimpanya dengan `override`. Itulah pola **builder** untuk data uji.
- `import "../fixtures.js" as Fx` mengimpor JavaScript dengan nama `Fx`. Tes memakai `Fx.daftarPesan(3)`.
- `buatView(...)` bukan tes (tidak diawali `test_`), melainkan **pembantu**.
- `findChild(induk, "info")` mengambil anak lewat `objectName`. Pakai hemat. Ia mengikat tes pada struktur internal.
- `required property` di `Component { PesanView { } }` aman karena nilainya diberikan lewat peta properti awal pada `createTemporaryObject`.
- Tes memeriksa **dua hal**: interaksi (`dipanggil == 1`) dan keadaan (teks berubah).

**Mutation check:** kosongkan `onClicked: root.backend.muat()` di `PesanView.qml`. Dua tes terakhir harus merah.

**Teknik 3: file selector `+mock`.** Mengganti berkas nyata dengan tiruan tanpa mengubah kode pemakai. `QQmlFileSelector` menerapkan `QFileSelector` pada pemuatan berkas QML: dengan `main.qml`, `Component.qml`, dan `+unix/Component.qml`, versi `+unix` dipakai saat selector `unix` aktif. Folder pemilihan harus diawali `+`.

```
appkit/
├── PesanSumber.qml           ← implementasi nyata (mis. jaringan)
└── +mock/
    └── PesanSumber.qml       ← tiruan; dipakai bila selector "mock" aktif
```

Aktifkan di `Setup` (12.3.6):

```cpp
#include <QQmlFileSelector>
// ...
void qmlEngineAvailable(QQmlEngine *engine)
{
    auto *selector = new QQmlFileSelector(engine);       // engine memilikinya
    selector->setExtraSelectors({ QStringLiteral("mock") });
}
```

Kekurangannya: penggantian berlaku untuk **seluruh mesin** itu. Suite yang memerlukan versi nyata harus berjalan terpisah.

**Teknik 4: dari C++.** Daftarkan tiruan C++ sebagai tipe atau singleton (`qmlRegisterSingletonInstance`, `QML_ELEMENT`) di `qmlEngineAvailable` (Modul 10.3 dan 10.4). Cocok bila kontrak backend sudah berupa antarmuka C++.

| Teknik | Cocok untuk | Catatan |
|---|---|---|
| 1. Injeksi properti | Komponen yang menerima backend | Paling sederhana, paling jelas |
| 2. Tipe tiruan QML | Hampir semua tes komponen | Dilengkapi spy |
| 3. File selector `+mock` | Komponen yang memuat backend sendiri | Global per mesin |
| 4. Registrasi C++ | Kontrak sudah di C++ | Butuh `QUICK_TEST_MAIN_WITH_SETUP` |

**Data uji dan determinisme:**
- **Letakkan data kecil di kode tes** (builder, literal). Membaca berkas lokal lewat XHR butuh pengaturan khusus (Modul 7.4) dan menambah ketergantungan lingkungan.
- **Kendalikan waktu.** Jangan memanggil `new Date()` di logika yang diuji. Suntikkan jam: `property var sekarang: () => new Date()`. Tes memberi fungsi yang mengembalikan waktu tetap.
- **Kendalikan acak.** Biji tetap (*seed*) atau suntikkan generatornya.
- **Kendalikan lingkungan.** `TZ=UTC` dan `LC_ALL=C.UTF-8` menjaga format tanggal dan angka identik di mana-mana.

---

## 12.4.3 Uji headless dengan `offscreen`

> *Mesin tak punya layar, tetapi tetap bisa melihat.*

**Konsep.** Server CI umumnya tidak punya layar. Tes GUI tetap harus berjalan di sana, tanpa memunculkan jendela di desktop Anda dan tanpa mencuri fokus. Qt menyediakan plugin platform `offscreen`, yang merender ke memori. Lingkungan CI juga perlu dibayangkan sebagai mesin yang bisa sedang berbeban berat, dengan beragam sistem desktop dan penyiapan grafis yang biasanya hanya lapisan OpenGL di mesin virtual.

**Dua variabel kunci:**

| Variabel | Fungsi |
|---|---|
| `QT_QPA_PLATFORM=offscreen` (atau `-platform offscreen`) | Tidak memakai server tampilan sama sekali |
| `QT_QUICK_BACKEND=software` | Merender Qt Quick dengan CPU, tanpa GL |

Di Qt 6, aplikasi Qt Quick pada platform seperti vnc, linuxfb, atau minimal perlu memilih backend software secara eksplisit lewat `QT_QUICK_BACKEND` atau `QQuickWindow::setGraphicsApi()`. Untuk offscreen, seorang pengguna melaporkan di forum Qt bahwa pada Linux ia harus menetapkan kedua hal itu bersamaan. Pengetahuan ini bergantung pada lingkungan, jadi bila tes Anda macet di mesin CI tanpa GL, coba tambahkan keduanya.

**Batasan penting:**
- Qt Quick 3D tidak mendukung backend software. `ShaderEffect` juga tidak (Modul 11.2). Tes yang butuh fitur itu perlu suite terpisah dengan GPU atau GL nyata.
- Dokumentasi Qt Test mencatat bahwa plugin offscreen saat ini dinyatakan sepenuhnya didukung pada X11. Di Linux ia tidak butuh server tampilan, tetapi uji di mesin Anda sendiri.
- Offscreen tidak menguji perilaku compositor sungguhan (mis. aktivasi jendela Wayland). Itu ranah uji manual atau suite khusus.

**Bukti bahwa tes tidak butuh layar:**

```bash
env -u DISPLAY -u WAYLAND_DISPLAY \
    QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software \
    ctest --test-dir build --output-on-failure
```

**Bedah:** `env -u VAR` menghapus variabel `VAR` dari lingkungan perintah. Menghapus `DISPLAY` dan `WAYLAND_DISPLAY` membuktikan tes tidak diam-diam memakai desktop Anda. Setelah itu `NAMA=nilai` menetapkan variabel baru, lalu perintahnya.

**Determinisme tampilan.** Teks bergantung pada font, DPI, dan locale:
- Pasang font tetap di mesin CI (Arch: `ttf-dejavu`).
- Tetapkan `QT_SCALE_FACTOR=1` dan locale tetap.
- Beri **ukuran eksplisit** pada item yang diuji (12.3.4).

**Lingkungan yang bisa diulang: kontainer Arch tanpa jaringan.**

`Containerfile`:

```dockerfile
FROM docker.io/library/archlinux:latest
RUN pacman -Syu --noconfirm --needed git gcc cmake ninja qt6-base qt6-declarative ttf-dejavu \
 && pacman -Scc --noconfirm
WORKDIR /src
ENV QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software TZ=UTC LC_ALL=C.UTF-8
```

`tools/ci.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
BUILD="${BUILD:-build-ci}"

cmake -S . -B "$BUILD" -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build "$BUILD"
ctest --test-dir "$BUILD" --output-on-failure --no-tests=error \
      --output-junit "$PWD/$BUILD/junit.xml"
```

Jalankan:

```bash
sudo pacman -S --needed podman
podman build -t qml-ci -f Containerfile .
podman run --rm --network=none --cap-drop=all --security-opt=no-new-privileges \
    -v "$PWD":/src:Z -w /src qml-ci ./tools/ci.sh
```

**Bedah kata per kata:**
- `FROM docker.io/library/archlinux:latest` memulai dari citra resmi Arch.
- `pacman -Syu --noconfirm --needed ...` memperbarui sistem dan memasang paket tanpa bertanya. `pacman -Scc` membersihkan cache supaya citra kecil.
- `ENV` menetapkan variabel untuk semua proses di dalam kontainer: platform offscreen, backend software, zona waktu UTC, locale tetap.
- `--no-tests=error` membuat CTest **gagal bila tidak ada tes yang dijalankan** (bawaannya dianggap normal). Itu pagar terhadap konfigurasi yang rusak diam-diam.
- `--output-junit <berkas>` menulis hasil sebagai JUnit XML (CMake ≥ 3.21), yang dipahami sebagian besar sistem CI. Ini per registrasi tes, bukan per fungsi.
- `podman run --rm` menghapus kontainer setelah selesai. `--network=none` memutus jaringan, jadi tes **tidak mungkin** diam-diam memakai internet. `--cap-drop=all` melepas semua kapabilitas Linux. `--security-opt=no-new-privileges` mencegah kenaikan hak.
- `-v "$PWD":/src:Z` memasang folder proyek ke `/src`. `:Z` memberi label SELinux (tidak berefek bila SELinux tak aktif).
- Pada Podman tanpa-root, pengguna `root` dalam kontainer dipetakan ke pengguna Anda, sehingga berkas hasil build tetap milik Anda.
- Bila `pacman` gagal di dalam kontainer karena fitur sandbox unduhannya, lihat opsi sandbox pada `pacman.conf(5)`.

**Pilihan lain untuk menjalankan tanpa layar:**

| Opsi | Kelebihan | Kekurangan |
|---|---|---|
| `QT_QPA_PLATFORM=offscreen` | Paling sederhana, tanpa server tampilan | Tak menguji integrasi windowing |
| `xvfb-run -a ctest ...` (paket `xorg-server-xvfb`) | Platform `xcb` sungguhan | Lebih berat, perlu pustaka X11 |
| Compositor Wayland headless (mis. weston dengan backend headless) | Menguji perilaku Wayland | Konfigurasi lebih rumit |
| Mesin atau VM dengan layar virtual | Paling mendekati pengguna nyata | Mahal dan lambat |

**Mengukur waktu (untuk latihan):**

```bash
time env -u DISPLAY -u WAYLAND_DISPLAY ctest --test-dir build --output-on-failure
```

CTest juga mencetak `Total Test time (real)` di akhir.

---

## 12.4.4 Menangani tes yang tidak stabil

> *Kepercayaan lambat dibangun dan cepat runtuh. Jagalah.*

**Konsep.** Google mendefinisikan hasil tes "flaky" sebagai tes yang menunjukkan hasil lulus dan gagal pada kode yang sama, dan melaporkan sekitar 1,5% dari seluruh eksekusi tes mereka berstatus flaky. Bahaya sesungguhnya adalah erosi kepercayaan: begitu tim terbiasa menekan "ulangi", tes merah berhenti berarti sesuatu. Dan bila akar masalahnya nondeterminisme di kode produksi, mengabaikan tes berarti mengabaikan bug produksi.

Analisis Google menunjukkan unit kecil dan sistem sederhana jauh lebih jarang flaky, dan praktik tes hermetik dapat menghilangkan flakiness. Mereka juga menemukan korelasi kuat antara ukuran biner serta memori yang dipakai dengan kemungkinan sebuah tes flaky. Moral praktisnya: tes yang lebih besar dan lebih banyak bagian bergerak lebih sering rapuh.

**Taksonomi penyebab di proyek QML:**

| Penyebab | Gejala | Perbaikan |
|---|---|---|
| Waktu: `wait(ms)`, animasi, `Timer` | Lulus di laptop, gagal di CI yang lambat | `tryCompare`, `tryVerify`, `SignalSpy.wait` (12.3.3) |
| Urutan dan keadaan bersama | Lulus sendiri, gagal bersama | `createTemporaryObject`, reset di `init()`, buktikan dengan `--schedule-random` |
| Fokus, jendela, kursor | Event input hilang kadang-kadang | `offscreen`, `requestActivate`. Qt mengingatkan agar tes tidak membuat jendela tak terkait yang bertumpuk dan saling mengganggu. |
| Lingkungan: font, DPI, locale, zona waktu | Gagal hanya di satu mesin | Lingkungan tetap (12.4.3), ukuran eksplisit |
| Sumber daya bersama: port, berkas, DB | Tabrakan saat paralel | Nama unik, folder sementara, `RESOURCE_LOCK` atau `RUN_SERIAL` (properti tes CMake) |
| Beban mesin dan paralel | Timeout acak | `--test-load`, `TIMEOUT` realistis, kurangi `-j` |
| Acak dan jam sistem | Hasil berubah per hari atau per jalan | Biji tetap, jam yang disuntikkan |
| Race di kode produksi (threading) | Gagal sangat jarang | Perbaiki akar. Gunakan ThreadSanitizer (`-fsanitize=thread`) |

**Resep deteksi:**

```bash
# 1) ulangi sampai gagal
ctest --test-dir build -R qml_component --repeat until-fail:50 --output-on-failure

# 2) urutan acak, bisa direproduksi dengan seed (CMake ≥ 4.1)
ctest --test-dir build --schedule-random --schedule-random-seed 1234

# 3) tambah tekanan: paralel dan satu inti
ctest --test-dir build -j8 --repeat until-fail:20
taskset -c 0 ctest --test-dir build -j4

# 4) satu fungsi tes saja, berulang-ulang
for i in $(seq 100); do
    ./build/tests/tst_appkit -platform offscreen \
        -input "$PWD/tests/component/tst_counter.qml" \
        Counter::test_sinyal_finished_membawa_total >/dev/null || { echo "gagal di putaran $i"; break; }
done
```

**Bedah kata per kata:**
- `--repeat until-fail:50` mewajibkan setiap tes lulus 50 kali berturut-turut agar dianggap lulus. Cocok untuk memburu kegagalan sporadis.
- `--schedule-random` mengacak urutan tes (untuk menemukan ketergantungan tersembunyi). `--schedule-random-seed N` membuat urutan yang gagal bisa direproduksi.
- `-j8` menjalankan 8 tes bersamaan (menambah tekanan CPU). `taskset -c 0` memaksa proses ke inti pertama saja sehingga kontensi meningkat.
- Loop `for ... || { ...; break; }` menjalankan satu fungsi tes 100 kali dan berhenti pada kegagalan pertama.

**Menangkap kegagalan langka di debugger (kembali ke 12.1.6).** `QTEST_FATAL_FAIL=1` membuat kegagalan pertama menghentikan seluruh eksekusi, sehingga `gdb` berhenti persis di titik kegagalan:

```bash
QTEST_FATAL_FAIL=1 gdb --args ./build/tests/tst_appkit -platform offscreen -input "$PWD/tests/component"
```

**Alur diagnosis:**

```
 tes gagal sesekali
   │
   ▼
 reproduksi dengan --repeat until-fail:N  ──tidak bisa──▶ tambah tekanan (-j, taskset, urutan acak)
   │ bisa                                                      │
   ▼                                                           ▼
 -v2, log kategori (12.1.3), QTEST_FATAL_FAIL + gdb        tetap tak bisa? catat lingkungan CI dan log
   │
   ▼
 klasifikasi (tabel) ─▶ perbaiki AKAR ─▶ buktikan: --repeat until-fail:200 hijau
```

**Kebijakan karantina (bila tak bisa langsung diperbaiki):**
1. Pindahkan ke suite berlabel `flaky` (mis. folder `tests/flaky/`, `add_qml_suite(qml_flaky flaky flaky)`) dan keluarkan dari gerbang utama: `ctest -LE flaky`.
2. Jalankan suite itu terpisah (malam hari) agar data kegagalannya tetap terkumpul.
3. Setiap tes karantina punya **pemilik, tiket, dan batas waktu**. Karantina tanpa batas waktu = menghapus tes.
4. Jangan pakai `--repeat until-pass:3` sebagai obat. Itu hanya menyembunyikan gejala. Bila dipakai sebagai mitigasi sementara, catat setiap pengulangan.
5. Qt Test mengenal konsep tes "blacklisted" (opsi `-skipblacklisted`) yang dipakai CI Qt sendiri. Untuk proyek Anda, label CTest sudah cukup.

**Pilihan lain:**

| Opsi | Tujuan |
|---|---|
| `--repeat until-fail:N` | Mencari tes yang kadang gagal |
| `--repeat until-pass:N` | Menoleransi (hati-hati: menyembunyikan) |
| `--repeat after-timeout:N` | Menoleransi timeout di mesin sibuk |
| `--schedule-random` | Menemukan ketergantungan urutan |
| `--test-load N` | Tak memulai tes bila beban CPU di atas N |
| `-LE flaky` | Menjaga gerbang utama hijau yang bisa dipercaya |

---

## 12.4.5 Cakupan kode

> *Angka hanyalah cermin. Yang penting wajah di baliknya.*

**Konsep.** Cakupan (*coverage*) mengukur bagian kode yang **dijalankan** oleh tes: baris, cabang, atau fungsi. Ia **tidak** mengukur apakah hasilnya benar. Tes tanpa asersi bisa menghasilkan cakupan tinggi. Karena itu cakupan adalah **diagnostik**: gunakan laporan untuk menemukan bagian yang *belum pernah disentuh*, lalu putuskan dengan pertimbangan apakah perlu diuji. Mengejar angka adalah bentuk hukum Goodhart: begitu angka jadi target, ia berhenti jadi ukuran yang baik. Bacaan: *Code Coverage Best Practices* (Google Testing Blog).

**Praktik yang sehat:**
- Pantau cakupan *perubahan baru* (patch), jangan menetapkan angka global yang dipaksakan.
- Perhatikan cakupan kode yang sering berubah dan berisiko.
- Gabungkan dengan *mutation check* (12.3): bila baris tercakup tetapi merusaknya tak membuat tes merah, asersinya lemah.

**Contoh C++ untuk lapisan unit.**

`src/diskon.h`:

```cpp
#pragma once
double hitungDiskon(double harga, int persen);
```

`src/diskon.cpp`:

```cpp
#include "diskon.h"

double hitungDiskon(double harga, int persen)
{
    if (harga < 0.0)
        return 0.0;                      // harga tak sah
    if (persen < 0)
        persen = 0;
    if (persen > 100)
        persen = 100;
    return harga * (100 - persen) / 100.0;
}
```

`tests/unit/tst_diskon.cpp`:

```cpp
#include <QtTest>
#include "diskon.h"

class TstDiskon : public QObject
{
    Q_OBJECT
private slots:
    void normal_data()
    {
        QTest::addColumn<double>("harga");
        QTest::addColumn<int>("persen");
        QTest::addColumn<double>("hasil");
        QTest::newRow("tanpa diskon")   << 100.0 << 0   << 100.0;
        QTest::newRow("sepuluh persen") << 200.0 << 10  << 180.0;
        QTest::newRow("gratis")         << 50.0  << 100 << 0.0;
    }
    void normal()
    {
        QFETCH(double, harga);
        QFETCH(int, persen);
        QFETCH(double, hasil);
        QCOMPARE(hitungDiskon(harga, persen), hasil);
    }

    void persen_dijepit()
    {
        QCOMPARE(hitungDiskon(100.0, -5), 100.0);   // dijepit ke 0%
        QCOMPARE(hitungDiskon(100.0, 150), 0.0);    // dijepit ke 100%
    }
    // sengaja BELUM menguji harga negatif → akan tampak belum tercakup
};

QTEST_APPLESS_MAIN(TstDiskon)
#include "tst_diskon.moc"
```

Tambahkan ke `tests/CMakeLists.txt`:

```cmake
qt_add_executable(tst_diskon unit/tst_diskon.cpp ../src/diskon.cpp)
target_include_directories(tst_diskon PRIVATE ../src)
target_link_libraries(tst_diskon PRIVATE Qt6::Test)
add_test(NAME cpp_diskon COMMAND tst_diskon)
set_tests_properties(cpp_diskon PROPERTIES LABELS "unit")
```

Dan di akar `CMakeLists.txt`, sebelum `add_subdirectory(tests)`:

```cmake
option(ENABLE_COVERAGE "Ukur cakupan C++ (gcov)" OFF)
if(ENABLE_COVERAGE AND CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    add_compile_options(--coverage -O0 -g)
    add_link_options(--coverage)
endif()
```

**Bedah kata per kata:**
- `QTest::addColumn` / `QTest::newRow` mendefinisikan tabel data tes C++. `QFETCH` mengambil kolom per baris, padanan `test_x_data()` di QML.
- `QCOMPARE` membandingkan, `QTEST_APPLESS_MAIN` membuat `main()` untuk tes tanpa GUI.
- `#include "tst_diskon.moc"` diperlukan karena `Q_OBJECT` ada di berkas `.cpp` (AUTOMOC).
- `--coverage` meminta compiler menyisipkan penghitung baris dan menghasilkan berkas `.gcno`/`.gcda`. Dipakai di sisi kompilasi **dan** tautan.
- `-O0 -g` mematikan optimasi agar pemetaan baris akurat.

**Mengukur dan melaporkan (GCC + gcovr):**

```bash
sudo pacman -S --needed gcovr         # verifikasi: pacman -Si gcovr lcov
cmake -S . -B build-cov -G Ninja -DCMAKE_BUILD_TYPE=Debug -DENABLE_COVERAGE=ON
cmake --build build-cov
find build-cov -name '*.gcda' -delete          # buang data lama
ctest --test-dir build-cov -L unit --output-on-failure
mkdir -p build-cov/coverage
gcovr --root . --filter 'src/' --print-summary \
      --html-details -o build-cov/coverage/index.html build-cov
```

**Bedah:**
- `find ... -name '*.gcda' -delete` menghapus data cakupan lama sebelum menjalankan tes lagi, agar laporan tidak tercampur.
- `gcovr --root .` menetapkan akar sumber. `--filter 'src/'` hanya melaporkan berkas di `src/` (bukan header Qt atau kode tes). `--print-summary` mencetak ringkasan persen di terminal. `--html-details -o ...` membuat laporan HTML beranotasi per berkas. `build-cov` di ujung adalah direktori tempat data cakupan dicari.
- Buka `build-cov/coverage/index.html` di peramban. Baris `return 0.0;` untuk harga negatif tampil **belum tercakup**.
- Tutup celahnya dengan tes (latihan di bagian I), lalu ulangi.

Menjadikannya gerbang: gcovr dapat keluar dengan status 2 bila cakupan baris total di bawah ambang yang Anda tetapkan lewat `--fail-under-line`. Contoh: `gcovr ... --fail-under-line 80`. Gunakan untuk *mencegah turunnya* cakupan, bukan untuk mengejar angka.

**Pilihan alat cakupan C++:**

| Alat | Kelebihan | Catatan |
|---|---|---|
| gcov + gcovr | Sederhana, laporan HTML/XML/JSON | Standar untuk GCC |
| gcov + lcov (`lcov --capture`, `genhtml`) | Ekosistem lama, banyak integrasi | Dua langkah |
| Clang: `-fprofile-instr-generate -fcoverage-mapping` + `llvm-profdata`, `llvm-cov` | Akurat, berbasis sumber | Butuh Clang dan LLVM. CTest ≥ 4.4 bisa mengatur `LLVM_PROFILE_FILE` otomatis |
| Qt Coco (komersial) | C++ **dan QML**, metrik lanjut | Berlisensi |

**Cakupan QML: kejujuran tentang alatnya.** gcov hanya melihat C++. Untuk QML, Coco memiliki add-on yang mendukung cakupan QML: program `cocoqmlscanner` menyisipkan kode ke sumber QML, dan plugin pencatat mengumpulkan data saat berjalan. Add-on CocoQML diunduh terpisah dari akun Qt Anda. Alat open-source yang resmi dari Qt untuk QML tidak saya temukan. Jika Anda tahu satu yang matang, saya senang memasukkannya.

**Alternatif tanpa alat: matriks skenario.** Untuk QML, jadikan *perilaku publik* sebagai satuan hitung, bukan baris:

| Perilaku publik `AppButton` | Tes |
|---|---|
| Klik memancarkan `clicked` | `test_klik_memancarkan_clicked` |
| Nonaktif tidak memancarkan | `test_nonaktif_tidak_memancarkan_clicked` |
| Klik di luar area diabaikan | `test_klik_di_luar_area_diabaikan` |
| Nilai awal `text` dan `enabled` | `test_nilai_awal` |
| Tampilan redup saat nonaktif | `test_nonaktif_tampil_redup` |

Setiap baris tanpa tes adalah celah yang terlihat. Ini juga dokumentasi hidup.

---

## 12.4.6 Review kode dan definisi selesai

> *Mutu dibangun bersama, bukan diperiksa sendirian.*

**Konsep.** Otomatisasi menangkap yang bisa diukur. Review manusia menangkap sisanya: apakah desainnya masuk akal, apakah ada risiko yang tak terlihat alat, apakah kode ini bisa dipahami enam bulan lagi. **Definisi selesai (DoD)** adalah kesepakatan tertulis tentang kapan sebuah perubahan boleh disebut selesai.

```
 commit ─▶ [hook: format+lint]  ─▶ push ─▶ [CI: build ─▶ unit ─▶ komponen ─▶ (cakupan)]
                                                   │ hijau
                                                   ▼
                              [review manusia] ─▶ merge ─▶ [malam: flaky, E2E, sanitizer]
                                                   │
                                                   ▼
                                       rilis ─▶ [manual terarah: aksesibilitas, lintas platform]
```

**Pembagian peran:**
- **Mesin menegakkan:** format, lint, tes, cakupan perubahan baru, pemeriksaan build rilis (12.1.7).
- **Manusia menimbang:** nama, desain API, kejelasan, risiko, keamanan, dan pertanyaan "apakah ini masalah yang tepat untuk dipecahkan?"

**Berkas `docs/DEFINISI-SELESAI.md`** (disesuaikan tim):

```markdown
# Definisi Selesai

Sebuah perubahan SELESAI bila:

## Kode
- [ ] Perilaku sesuai kebutuhan dan kasus tepi sudah dipikirkan
- [ ] Tidak ada `console.log` sisa, kode mati, atau TODO tanpa tiket
- [ ] API publik minimal: `required property`, tanpa akses tanpa kualifikasi
- [ ] Tidak ada binding loop dan tidak ada assignment yang memutus binding

## Tes
- [ ] Perilaku baru/diubah punya tes; bug punya tes regresi yang merah sebelum perbaikan
- [ ] Tes lulus lokal dan di CI (`tools/ci.sh`), tanpa `wait(ms)`
- [ ] Mutation check dilakukan pada tes baru

## Kualitas otomatis
- [ ] `qmlformat` dan `qmllint` bersih (nol peringatan), peringatan compiler C++ bersih
- [ ] Cakupan perubahan baru tidak menurun tanpa alasan tertulis

## Keamanan dan operasional
- [ ] Tidak ada rahasia di kode/log; masukan pengguna divalidasi
- [ ] Build rilis tidak membawa infrastruktur debug (uji 12.1.7)
- [ ] Ketergantungan baru diperiksa lisensi dan versinya

## Pengguna
- [ ] Aksesibilitas (`Accessible.*`, fokus keyboard) dan teks `qsTr` diperiksa
- [ ] Catatan perubahan/dokumentasi diperbarui bila perilaku terlihat berubah
```

**Checklist peninjau QML dan Qt (ringkas):**

| Area | Pertanyaan |
|---|---|
| Reaktivitas | Adakah assignment imperatif yang memutus binding? Adakah risiko binding loop? |
| Cakupan nama | Adakah akses tanpa kualifikasi? Pakai `id.properti` atau `required property`? |
| Asinkron | Adakah asumsi urutan yang tak dijamin? Penanganan `null` saat `Loader` belum siap? |
| Performa | Binding berat di delegate? Log atau pekerjaan berat di jalur panas? (Fase 11) |
| Kepemilikan objek | C++ ↔ QML: siapa yang menghapus objek? (Modul 10.4) |
| Tes | Apakah tes menegakkan perilaku, bukan implementasi? Bisa merah? Deterministik? |
| Keamanan | Masukan tak tepercaya, akses berkas atau jaringan, debug port, rahasia di log |
| Pengguna | Aksesibilitas, internasionalisasi, DPI (Modul 9.4) |

**Alur review di terminal:**

```bash
git diff --stat main...HEAD            # ukuran dan sebaran perubahan
git diff --check main...HEAD           # galat spasi (trailing whitespace dll.)
git log -p main..HEAD                  # baca per commit
git range-diff main v1 v2              # bandingkan dua iterasi sebuah rangkaian commit
git blame --ignore-revs-file .git-blame-ignore-revs berkas.qml
```

**Bedah:** `main...HEAD` (tiga titik) membandingkan perubahan di cabang Anda sejak titik cabang dari `main`. `git diff --check` memperingatkan masalah spasi. `git range-diff` membandingkan dua versi rangkaian commit, berguna saat penulis memperbarui PR. `--ignore-revs-file` melewati commit format massal (12.2.3).

**Template yang membantu disiplin:**
- Template PR/MR (`.github/PULL_REQUEST_TEMPLATE.md` atau `.gitlab/merge_request_templates/Default.md`) berisi tautan ke DoD dan pertanyaan: *apa, mengapa, bagaimana diuji, risiko*.
- `git config commit.template .gitmessage` menyiapkan kerangka pesan commit.
- Untuk rilis, tanda tangani commit dan tag (`git commit -S`, `git tag -s`).

**Kebiasaan review yang sehat:**
- **PR kecil.** Perubahan kecil direview lebih teliti dan lebih cepat.
- **Kritik kode, bukan orangnya.** Beri alasan dan saran, bedakan "wajib" dari "preferensi".
- **Penulis menjelaskan "mengapa"** di deskripsi, bukan hanya "apa".
- **Waktu tanggap yang wajar.** PR yang menggantung adalah biaya tersembunyi.
- **Otomatiskan yang bisa**, supaya review tidak membuang tenaga pada spasi dan titik koma.

**Pilihan alur review:**

| Alur | Cocok untuk |
|---|---|
| Pull/merge request di platform git (`gh pr`, `glab mr` di terminal) | Tim dengan hosting git |
| `git format-patch` + `git send-email` (review lewat surel) | Proyek bergaya milis, alur murni terminal |
| Pair/mob programming | Perubahan besar atau berisiko |
| Review desain tertulis sebelum kode | Perubahan arsitektur |

---

## D. Terminologi esensial

| Istilah | Arti dan contoh |
|---|---|
| Piramida uji | Gambaran proporsi tes: banyak unit, sedikit E2E |
| Test double | Pengganti ketergantungan saat uji (dummy, stub, fake, spy, mock) |
| Injeksi ketergantungan | Memberi komponen ketergantungannya dari luar (`required property`) |
| Hermetik | Tes yang tak bergantung pada hal di luar kendalinya (jaringan, jam, mesin) |
| Headless / offscreen | Menjalankan GUI tanpa layar nyata (plugin platform `offscreen`) |
| QPA | *Qt Platform Abstraction*, lapisan yang memilih sistem windowing |
| Backend software | Render Qt Quick dengan CPU (`QT_QUICK_BACKEND=software`) |
| Flaky | Tes yang kadang lulus kadang gagal pada kode yang sama |
| Karantina | Memisahkan tes flaky dari gerbang utama dengan pemilik dan batas waktu |
| Cakupan (coverage) | Persentase kode yang dijalankan tes (baris, cabang, fungsi) |
| Mutation check | Merusak kode sengaja untuk memastikan tes menjadi merah |
| Gerbang (gate) | Pemeriksaan yang harus lulus sebelum perubahan boleh masuk |
| CI | *Continuous Integration*: build dan tes otomatis tiap perubahan |
| JUnit XML | Format laporan tes yang dipahami banyak sistem CI |
| Definisi selesai (DoD) | Kesepakatan tertulis tentang kapan pekerjaan dianggap selesai |
| Regresi | Perilaku yang dulu benar lalu rusak kembali |

## E. Hubungan dengan modul lain

```
 12.1 Debugging  ──▶ reproduksi bug jadi tes regresi
 12.2 Statis     ──▶ lint + format jadi gerbang pertama (hook dan CI)
 12.3 Qt Quick Test ─▶ lapisan komponen (dan unit untuk JS)
 8.3 CMake       ──▶ add_test, label, properti tes
 9.4 Aksesibilitas ─▶ lapisan manual terarah
 10.x C++        ──▶ lapisan unit C++ (Qt Test), tiruan dari C++, sanitizer
 11.x Performa   ──▶ tes anggaran performa, backend software dan batasnya
                │
                ▼
         12.4 Strategi & Kualitas  ──▶  pagar bagi semua perubahan di fase berikutnya
```

## F. Sumber referensi

**Qt**
- Qt Test Overview: https://doc.qt.io/qt-6/qtest-overview.html
- Qt Test Best Practices: https://doc.qt.io/qt-6/qttest-best-practices.html
- Qt Quick Test: https://doc.qt.io/qt-6/qtquicktest-index.html
- `TestCase`: https://doc.qt.io/qt-6/qml-qttest-testcase.html
- `SignalSpy`: https://doc.qt.io/qt-6/qml-qttest-signalspy.html
- `QQmlFileSelector`: https://doc.qt.io/qt-6/qqmlfileselector.html
- `QFileSelector`: https://doc.qt.io/qt-6/qfileselector.html
- `QStandardPaths` (mode uji): https://doc.qt.io/qt-6/qstandardpaths.html
- Software adaptation Qt Quick: https://doc.qt.io/qt-6/qtquick-visualcanvas-adaptations-software.html
- `QAccessible` (aksesibilitas, variabel Linux): https://doc.qt.io/qt-6/qaccessible.html
- Qt Wiki, Writing good tests: https://wiki.qt.io/Writing_good_tests
- Qt Coco: https://doc.qt.io/coco/ · QML coverage: https://doc.qt.io/coco/qml-coverage.html
- Squish: https://www.qt.io/product/quality-assurance/squish

**CMake dan CTest**
- `ctest`: https://cmake.org/cmake/help/latest/manual/ctest.1.html
- Properti tes `LABELS`: https://cmake.org/cmake/help/latest/prop_test/LABELS.html
- `ENVIRONMENT`: https://cmake.org/cmake/help/latest/prop_test/ENVIRONMENT.html
- `TIMEOUT`: https://cmake.org/cmake/help/latest/prop_test/TIMEOUT.html
- `RESOURCE_LOCK`: https://cmake.org/cmake/help/latest/prop_test/RESOURCE_LOCK.html
- `RUN_SERIAL`: https://cmake.org/cmake/help/latest/prop_test/RUN_SERIAL.html

**Cakupan dan compiler**
- gcovr: https://gcovr.com/en/stable/
- gcov (GCC): https://gcc.gnu.org/onlinedocs/gcc/Gcov.html
- lcov: https://github.com/linux-test-project/lcov
- Clang Source-based Code Coverage: https://clang.llvm.org/docs/SourceBasedCodeCoverage.html

**Strategi tes, tiruan, flakiness**
- Fowler, Test Pyramid: https://martinfowler.com/bliki/TestPyramid.html
- Vocke, The Practical Test Pyramid: https://martinfowler.com/articles/practical-test-pyramid.html
- Fowler, Eradicating Non-Determinism in Tests: https://martinfowler.com/articles/nonDeterminism.html
- Fowler, Mocks Aren't Stubs: https://martinfowler.com/articles/mocksArentStubs.html
- Google Testing Blog, Flaky Tests at Google and How We Mitigate Them: https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html
- Google Testing Blog, Where do our flaky tests come from? (April 2017): https://testing.googleblog.com/2017/04/
- Google Testing Blog, Just Say No to More End-to-End Tests: https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html
- Google Testing Blog, Code Coverage Best Practices: https://testing.googleblog.com/2020/08/code-coverage-best-practices.html
- Google Testing Blog, Don't Mock Types You Don't Own (Juli 2020): https://testing.googleblog.com/2020/

**Kontainer, headless, review**
- Podman (Arch Wiki): https://wiki.archlinux.org/title/Podman
- Xvfb (Arch Wiki): https://wiki.archlinux.org/title/Xvfb
- Aksesibilitas di Linux, termasuk Orca (Arch Wiki): https://wiki.archlinux.org/title/Accessibility
- `git range-diff`: https://git-scm.com/docs/git-range-diff
- `git config` (`commit.template`): https://git-scm.com/docs/git-config
- Google Engineering Practices, Code Review: https://google.github.io/eng-practices/review/
- Scrum Guide (definisi selesai): https://scrumguides.org/

Halaman Qt Test, Qt Quick Test, `TestCase`, `SignalSpy`, dan manual CTest sudah saya buka dan periksa. Tautan di blog Google, Fowler, dan sumber lain saya cocokkan dengan hasil pencarian atau judul postingannya. Sisanya halaman resmi yang stabil. Jika ada yang tak terbuka, beri tahu saya.

## G. Tips dan praktik terbaik

1. **Dorong tes ke bawah.** Tulis di lapisan terendah yang menangkap bug itu.
2. **Satu perintah untuk semuanya** (`tools/ci.sh`) dan jalankan di tempat yang sama dengan CI (kontainer).
3. **Gerbang cepat dulu.** Format dan lint (detik), unit, komponen, lalu yang lambat. Jangan memulai dengan yang paling lambat.
4. **Tes harus bisa merah.** Lakukan *mutation check* pada tes baru.
5. **Tiruan hanya di perbatasan.** Dan uji kontrak tiruan itu sesekali terhadap yang nyata.
6. **Jaga tes tetap kecil dan cepat.** Tes yang lambat akan dilewati.
7. **Pantau, jangan kejar, cakupan.** Perhatikan celah di kode berisiko.
8. **Karantina dengan batas waktu**, jangan pernah dengan `--repeat until-pass` sebagai kebiasaan.
9. **Isolasi pipeline.** Tanpa jaringan dan rahasia untuk kontribusi dari luar. Catat versi Qt dan alat yang dipakai.
10. **Tulis DoD dan review checklist** sekali, lalu perbarui saat belajar dari insiden.

## H. Potensi kesalahan umum dan solusi

| Kesalahan | Gejala | Solusi |
|---|---|---|
| Hanya uji manual | Regresi lolos terus, rilis menegangkan | Mulai dari tes regresi untuk setiap bug, bangun lapisan komponen |
| Tes bergantung pada urutan eksekusi | Lulus sendiri, gagal bersama | `ctest --schedule-random`, setiap tes membuat objek sendiri |
| Mengejar angka cakupan alih-alih perilaku penting | Tes tanpa asersi, cakupan tinggi | Gunakan laporan sebagai peta celah, lakukan mutation check, matriks skenario |
| Kerucut es krim (terlalu banyak E2E) | Pipeline lambat dan rapuh | Turunkan tes ke komponen dan unit |
| Mock berlebihan | Tes lulus tetapi aplikasi rusak | Tiruan hanya di perbatasan, tambahkan uji integrasi sedikit |
| Lupa `--no-tests=error` | CI hijau padahal tidak ada tes yang jalan | Pasang di perintah CTest |
| Offscreen tanpa font | Ukuran teks nol, klik meleset | Pasang font di citra CI, ukuran eksplisit |
| Memakai backend software untuk tes shader/3D | Tes gagal atau kosong | Suite terpisah dengan GL nyata |
| Tes bergantung jaringan | Gagal acak, berbahaya | `--network=none`, tiruan |
| Mengulang sampai hijau | Flakiness menumpuk | Reproduksi, perbaiki akar, karantina berbatas waktu |
| Cakupan `gcda` basi | Laporan tak masuk akal | Hapus `*.gcda` sebelum menjalankan |
| Review tanpa DoD | Standar berbeda tiap peninjau | Tulis DoD dan checklist, otomatiskan yang bisa |
| Build image kontainer gagal pada `pacman` | Galat sandbox/Landlock | Periksa opsi sandbox di `pacman.conf(5)` atau bangun di host yang kernelnya mendukung |

## I. Latihan 15 menit dan cek pemahaman

**Latihan (dari kurikulum): jalankan seluruh uji dengan `offscreen`, catat berapa lama waktunya, dan tandai satu uji yang paling lambat.**

1. Atur ulang folder dan CMake (bagian C dan 12.4.1), lalu bangun:
   ```bash
   cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
   cmake --build build
   ```
2. Jalankan seluruh uji dengan `offscreen` dan ukur waktunya:
   ```bash
   time env -u DISPLAY -u WAYLAND_DISPLAY QT_QPA_PLATFORM=offscreen \
       ctest --test-dir build --output-on-failure
   ```
   Catat dua angka: waktu `real` dari `time`, dan `Total Test time (real)` dari CTest.
3. **Cari yang paling lambat per fungsi.** CTest hanya melihat per suite. Untuk detail per fungsi, minta laporan JUnit dari Qt:
   ```bash
   ./build/tests/tst_appkit -platform offscreen -input "$PWD/tests/component" \
       -o build/komponen.junit.xml,junitxml -o -,txt
   python3 - <<'EOF'
   import xml.etree.ElementTree as ET
   r = ET.parse("build/komponen.junit.xml").getroot()
   rows = sorted(((float(t.get("time", 0)), t.get("name")) for t in r.iter("testcase")), reverse=True)
   for s, n in rows[:5]:
       print(f"{s:8.3f}s  {n}")
   EOF
   ```
   Skrip itu bergantung pada atribut `time` per `testcase`. Bila tak ada di versi Anda, jalankan tiap berkas dengan `time` secara terpisah. Kandidat umum: tes yang memakai `Timer` atau menunggu jendela, seperti `Counter`.
4. **Tandai** tes itu: pindahkan ke `tests/slow/`, daftarkan `add_qml_suite(qml_slow slow slow)`, dan jalankan gerbang cepat dengan `ctest -LE slow`.
5. **Bonus 1:** `ctest --test-dir build -R qml_component --repeat until-fail:30` dan `ctest ... --schedule-random`.
6. **Bonus 2 (cakupan):** ikuti 12.4.5, lihat baris harga negatif merah, tambahkan tes untuk `hitungDiskon(-1.0, 10) == 0.0`, ulangi, dan pastikan baris itu hijau.
7. **Bonus 3 (kontainer):** jalankan `tools/ci.sh` di Podman dengan `--network=none`.
8. **Bonus 4:** buat `docs/DEFINISI-SELESAI.md` untuk proyek Anda sendiri.

**Cek pemahaman: mengapa uji antarmuka sebaiknya sedikit dibanding uji unit?**

Karena uji antarmuka (E2E) memiliki biaya dan risiko yang jauh lebih besar per tes:
1. **Lambat.** Harus memulai aplikasi, jendela, dan loop event.
2. **Rapuh.** Bergantung pada tata letak, font, waktu, fokus, dan GPU. Tes end-to-end lewat UI cenderung rapuh, mahal ditulis, dan memakan waktu.
3. **Diagnosis kasar.** Gagalnya sebuah alur panjang tidak memberi tahu *di mana* masalahnya, sedangkan tes unit menunjuk persis.
4. **Rentan flakiness.** Banyak bagian bergerak berarti banyak sumber nondeterminisme.

Tes unit cepat, tepat, dan stabil, sehingga umpan balik datang dalam detik. Tes antarmuka tetap berharga untuk beberapa alur kritis dan kabel antar-bagian, tetapi sebagian besar keyakinan sebaiknya datang dari lapisan bawah.

---

## Ringkasan Fase 12

Setelah empat modul ini Anda dapat:
- **Melihat bug** dengan `console`, kategori logging, debugger, `gdb`, dan hot reload, serta mengunci port debug di produksi (12.1).
- **Mencegah bug** dengan `qmllint`, `qmlformat`, `qmlls`, peringatan compiler C++, `clang-tidy`, dan clazy, dengan hook dan CI (12.2).
- **Mengunci perilaku** dengan Qt Quick Test, `SignalSpy`, simulasi input, dan `ctest` (12.3).
- **Menyusun semuanya jadi proses**: piramida, tiruan dan data uji, eksekusi headless yang terisolasi, penanganan flakiness, cakupan sebagai diagnostik, serta review dan definisi selesai (12.4).

**Fase 12 selesai.**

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

