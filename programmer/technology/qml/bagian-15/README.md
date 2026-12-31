# Fase 14 — Mastery · Materi Qt 6 QML

*Disusun bertahap: satu modul per giliran, lalu menunggu konfirmasi Anda. Dokumen ini hidup — modul berikutnya ditambahkan di bagian bawah.*

**Cara verifikasi.** Seluruh contoh C++/QML Modul 14.1 saya kompilasi dan jalankan di sandbox (Ubuntu 24.04, **Qt 6.4.2**, CMake + Ninja, `QT_QPA_PLATFORM=offscreen`) lewat skrip uji otomatis berisi puluhan pemeriksaan. Label yang dipakai: **\[uji\]** = perilaku yang saya amati langsung; **\[dok\]** = dinyatakan dokumentasi resmi Qt (versi 6.12); **\[belum diuji lokal\]** = butuh Qt ≥ 6.5, sintaksnya diambil dari dokumentasi. Di Arch Linux Anda kemungkinan memakai Qt lebih baru daripada sandbox ini — cek dengan `pacman -Q qt6-declarative`.

## Status Fase 14

<details>
  <summary>📃 Daftar Isi</summary>


| Modul | Judul | Status |
| --- | --- | --- |
| 14.1 | Tipe Kustom Tingkat Lanjut | selesai (dokumen ini) |
| 14.2 | QQuickItem Kustom dan Scene Graph | selesai (dokumen ini) |
| 14.3 | Plugin dan Arsitektur Modular | selesai (dokumen ini) |
| 14.4 | Membangun Pustaka UI dan Design System | selesai (dokumen ini) |
| 14.5 | Membaca dan Belajar dari Source Qt | selesai (dokumen ini) |
| 14.6 | Menambah Fitur pada Proyek Asing (baru) | selesai (dokumen ini) |
| 14.7 | Peta Keputusan Modul Qt (baru) | selesai (dokumen ini) |

</details>

## Audit singkat sebelum memulai

Yang dibaca: seluruh teks Fase 14 yang Anda kirim, dicocokkan dengan urutan fase yang sudah dibahas (Fase 0–13). Kesimpulan: **Modul 14.1 siap dikerjakan**. Tidak ada loncatan yang menghalangi, karena prasyaratnya (Modul 10.2, 10.3, 10.4) sudah dibahas. Temuan di bawah hanya perbaikan kecil.

| # | Lokasi | Temuan | Tindakan |
| --- | --- | --- | --- |
| 1 | 14.1, Contoh minimal | Kode `Penghitung` dan value type benar (dikompilasi dan dijalankan) **\[uji\]** | Dipakai apa adanya, lalu dikembangkan |
| 2 | 14.1, Kesalahan umum | Kalimat «lupa `NOTIFY` atau `BINDABLE` sehingga binding tak terpicu» kurang presisi: **salah satunya sudah cukup** agar binding QML ikut berubah **\[uji\]**. Yang rusak adalah jika *keduanya* tidak ada (QML memberi peringatan *depends on non-NOTIFYable properties*) | Usulan teks: «lupa `NOTIFY` **dan** `BINDABLE`». Dibahas di 14.1.7 |
| 3 | 14.1, Daftar isi | Beberapa hal yang dibutuhkan agar materi tidak melompat belum tercantum: semantik referensi value type, `Q_FLAG`/`Q_ENUM_NS`, `DefaultProperty`, `QObjectBindableProperty`, `QObjectComputedProperty`, grup pembaruan, property value source | Ditambahkan sebagai **TAMBAHAN** (daftar di bawah) |
| 4 | 14.2, Kesalahan umum | Kalimat «mengakses objek GUI dari `updatePaintNode` selain di fase sinkronisasi» ambigu, karena `updatePaintNode` *sendiri* berjalan di fase sinkronisasi | Usulan: «menyentuh `QQuickItem`/`QObject` dari kode thread render (mis. `QSGNode::preprocess` atau metode `QSGMaterialShader`); salin data yang dibutuhkan saat `updatePaintNode`». Dituntaskan di 14.2 |
| 5 | 14.5, Contoh minimal | `rg -n 'class QQuickRectangle' src/quick` tidak menemukan deklarasi sebenarnya. Di header tertulis `class Q_QUICK_EXPORT QQuickRectangle : public QQuickItem`, sehingga pola hanya cocok pada baris `friend class …` dan deklarasi maju **\[uji pada header cabang dev\]** | Usulan: `rg -n 'class .*\bQQuickRectangle\b *:' src/quick`. Nama folder di `src` (mis. `quickcontrols`) dapat berbeda antar versi; periksa dengan `ls src` pada tag Qt Anda |

### Pembaruan daftar kurikulum Modul 14.1 (TAMBAHAN)

Butir 14.1.1–14.1.7 tetap dan urutannya tidak diubah. Yang ditambahkan:

- **14.1.0 Lab dan prasyarat** — kerangka proyek yang dipakai semua contoh (jembatan dari Modul 8.3 dan 10.3).
- Di **14.1.1**: semantik referensi value type di JavaScript; `QML_CONSTRUCTIBLE_VALUE` dan `QML_STRUCTURED_VALUE` (Qt ≥ 6.5); enum milik value type.
- Di **14.1.2**: `Q_FLAG`, `Q_ENUM_NS`, `enum class` dan `RegisterEnumClassesUnscoped`, enum yang dideklarasikan di QML.
- Di **14.1.3**: membaca attached object dari C++ (`qmlAttachedPropertiesObject`) dan batas `QML_FOREIGN` untuk attached.
- Di **14.1.4**: `QML_EXTENDED_NAMESPACE` dan batas resmi extended/foreign.
- Di **14.1.5**: `DefaultProperty`/`ParentProperty`, pemilikan objek, alternatif `QList<T*>`.
- Di **14.1.6**: pola menunda sejak `classBegin()`, urutan terhadap setter dan `Component.onCompleted`.
- Di **14.1.7**: `QObjectBindableProperty`, `QObjectComputedProperty`, aturan getter/setter, grup pembaruan.
- **14.1.8 Property value source** (opsional) dan **14.1.9 Peta keputusan tipe kustom** (sintesis).

Baris siap-tempel untuk README Anda:

```text
14.1.0 Lab dan prasyarat (baru) · 14.1.1 Value type dengan Q_GADGET · 14.1.2 Enum di QML (Q_ENUM, Q_FLAG, Q_ENUM_NS) · 14.1.3 Attached type · 14.1.4 Extended dan foreign type · 14.1.5 QQmlListProperty · 14.1.6 QQmlParserStatus · 14.1.7 Properti bindable (QProperty, QObjectBindableProperty, QObjectComputedProperty) · 14.1.8 Property value source (baru, opsional) · 14.1.9 Peta keputusan tipe kustom (baru)
```

---

## Modul 14.1 — Tipe Kustom Tingkat Lanjut

### Daftar isi modul

1. **14.1.0** Lab: kerangka proyek dan alat verifikasi *(TAMBAHAN)*
2. **14.1.1** Value type dengan `Q_GADGET` — tipe nilai berhuruf kecil, jebakan semantik referensi, enum milik value type
3. **14.1.2** Enum di QML (`Q_ENUM`, `Q_FLAG`, `Q_ENUM_NS`) — akses berlingkup, enum class, enum di QML
4. **14.1.3** Attached type — `QML_ATTACHED`, `qmlAttachedProperties`, membaca dari C++
5. **14.1.4** Extended dan foreign type — menambah dan meminjam tipe yang tak boleh diubah
6. **14.1.5** `QQmlListProperty` — properti daftar, default property, pemilikan objek
7. **14.1.6** `QQmlParserStatus` — `classBegin()`, `componentComplete()`, urutan inisialisasi
8. **14.1.7** Properti bindable — `QProperty`, `QObjectBindableProperty`, `QObjectComputedProperty`, grup pembaruan
9. **14.1.8** Property value source *(TAMBAHAN, opsional)*
10. **14.1.9** Peta keputusan tipe kustom *(TAMBAHAN)*
11. **Penutup**: terminologi esensial, latihan 15 menit, cek pemahaman, referensi

### Deskripsi konkret dan peran dalam kurikulum

Modul ini menjawab satu pertanyaan: bagaimana menambah **kosakata baru** ke QML dari C++, melampaui «kelas biasa dengan `QML_ELEMENT`» yang sudah Anda kuasai di Modul 10.3. Setelah modul ini Anda bisa (1) merancang tipe yang terasa seperti bawaan Qt (`font`, `Keys`, `ListView`, `Text.AlignRight`), (2) memperluas tipe yang tidak boleh Anda ubah, dan (3) memakai sistem binding Qt 6 dari sisi C++.

Peran dalam kurikulum: fondasi teknis Fase 14. Modul 14.2 (item visual kustom), 14.3 (plugin), 14.4 (pustaka UI), dan 14.6 (menambah fitur pada proyek asing) memakai alat-alat di sini.

### Konsep kunci dan filosofi

QML adalah bahasa kecil yang **dapat Anda perluas**. Setiap tipe C++ yang Anda daftarkan menjadi «kata baru». Qt menyediakan tujuh jenis kata, dan memilih jenis yang tepat adalah separuh keahlian:

```text
  +--------------+----------------------+--------------------------------------+
  | Jenis        | Analogi (non-IT)     | Contoh bawaan Qt                     |
  +--------------+----------------------+--------------------------------------+
  | object type  | orang / rekening     | Rectangle, Timer                     |
  | value type   | uang kertas          | point, size, font                    |
  | enum         | daftar pilihan       | Text.AlignRight                      |
  | attached     | stiker tempel        | Keys.onPressed, ListView.isCurrentItem |
  | extended     | adaptor tambahan     | (tipe milik Anda yang diperluas)     |
  | foreign      | colokan untuk barang | (kelas pustaka pihak ketiga)         |
  |              | impor                |                                      |
  | list         | rak buku             | Item.children, Item.data             |
  +--------------+----------------------+--------------------------------------+
```

Tiga prinsip yang menjadi benang merah modul ini:

1. **Identitas atau nilai?** Orang punya identitas (dua orang kembar tetap dua orang); uang kertas Rp10.000 yang satu setara dengan yang lain. Pilihan ini menentukan object type atau value type.
2. **Kontrak sempit, kuasa besar.** Setiap properti, metode, dan enum yang Anda ekspos ke QML adalah kontrak API sekaligus **permukaan serangan**: kode QML (apalagi yang dimuat dari luar) dapat menulis semua properti dan memanggil semua `Q_INVOKABLE`. Ekspos seperlunya, tandai `FINAL`, validasi di setter, gunakan `QML_UNCREATABLE` bila tipe tak boleh dibuat dari QML. Lihat Modul 13.1.
3. **Satu sumber kebenaran.** Makro `QML_*` di kelas C++ adalah satu-satunya tempat Anda mendeklarasikan tipe. Dari situ `qmltyperegistrar` menghasilkan registrasi untuk mesin QML **dan** deskripsi tipe untuk `qmllint`/`qmlls`.

Peta besar dari kode C++ sampai ke QML:

```text
 KODE C++                 BUILD (qt_add_qml_module)                  RUNTIME / TOOLING
+-------------------+ moc +--------------------+ qmltyperegistrar +---------------------------+
| Q_OBJECT/Q_GADGET |---->| *_metatypes.json   |----------------->| *_qmltyperegistrations.cpp|--> QQmlEngine
| Q_PROPERTY, ...   |     | (info meta-objek)  |                  | lab14.qmltypes            |--> qmllint, qmlls
| QML_* (makro)     |     +--------------------+                  | qmldir                    |
+-------------------+                                             +---------------------------+
        ^                                                                     |
        +------------- Anda hanya menulis sisi kiri ------------------------+
```

### Hubungan dengan modul lain

| Arah | Modul | Hubungan |
| --- | --- | --- |
| Prasyarat | 10.2 | `Q_OBJECT`, `Q_PROPERTY`, signal/slot, meta-objek |
| Prasyarat | 10.3 | `QML_ELEMENT`, `qt_add_qml_module`, singleton dan uncreatable |
| Prasyarat | 10.4 | Pemilikan objek C++ dan QML, `QObject*` ke JavaScript |
| Prasyarat | 8.1, 8.3 | URI modul dan CMake lanjutan |
| Prasyarat | Fase 3 | Binding dan reaktivitas, dasar konsep 14.1.7 |
| Pendukung | 7.3 | `createObject` dan parent, relevan untuk pemilikan di 14.1.5 |
| Pendukung | 8.4, 12.2 | `qmllint` dan `qmlformat` |
| Pendukung | 13.1 | Permukaan serangan dan prinsip keamanan |
| Penerus | 14.2 | `QQuickItem` kustom memakai makro, properti bindable, dan `componentComplete()` |
| Penerus | 14.3 | Plugin modul QML mendaftarkan tipe-tipe ini |
| Penerus | 14.4 | API komponen: attached untuk tema, enum, properti wajib |
| Penerus | 14.5 | Membaca source Qt: `Keys` (attached), `Item::data` (list property), `QQuickItem` (parser status) |
| Penerus | 14.6 | Extended dan foreign adalah alat «operasi sekecil mungkin» pada proyek asing |

### 14.1.0 Lab: kerangka proyek dan alat verifikasi *(TAMBAHAN)*

*Satu proyek kecil yang sama dipakai oleh semua contoh. Jika Anda sudah punya, lewati ke 14.1.1.*

**Apa dan mengapa.** Agar setiap contoh bisa dijalankan dan diuji, kita butuh satu modul QML `Lab14` yang dibangun CMake. Setiap kelas C++ baru cukup ditambahkan ke daftar `SOURCES`.

**Persiapan di Arch Linux:**

```bash
sudo pacman -S --needed qt6-base qt6-declarative cmake ninja
pacman -Ql qt6-declarative | rg '/bin/'     # lihat nama biner qmllint, qmlformat, qmlls di sistem Anda
```

**CMakeLists.txt**

```cmake
cmake_minimum_required(VERSION 3.21)
project(lab14 VERSION 0.1 LANGUAGES CXX)

find_package(Qt6 6.5 REQUIRED COMPONENTS Quick)
qt_standard_project_setup()

qt_add_executable(lab14 main.cpp)

qt_add_qml_module(lab14
    URI Lab14
    VERSION 1.0
    QML_FILES
        Main.qml
    SOURCES
        src/titik.h          # tiap subbagian menambah satu header di sini
)

target_include_directories(lab14 PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src)
target_link_libraries(lab14 PRIVATE Qt6::Quick)
```

**Bedah kode CMake, kata per kata:**

- `cmake_minimum_required(VERSION 3.21)` — versi CMake terendah yang boleh membangun proyek ini.
- `project(lab14 ... LANGUAGES CXX)` — nama proyek dan bahasa (C++).
- `find_package(Qt6 6.5 REQUIRED COMPONENTS Quick)` — cari Qt 6 versi ≥ 6.5 beserta komponen Quick; `REQUIRED` menghentikan konfigurasi bila tidak ada.
- `qt_standard_project_setup()` — pengaturan baku Qt: menyalakan AUTOMOC (moc otomatis) dan konvensi lain.
- `qt_add_executable(lab14 main.cpp)` — membuat target program.
- `qt_add_qml_module(lab14 ...)` — mengubah target menjadi **modul QML**. `URI Lab14` adalah nama yang Anda `import`; `VERSION 1.0` versi modul; `QML_FILES` berkas QML; `SOURCES` header/sumber C++ yang akan dipindai moc dan `qmltyperegistrar`.
- `target_include_directories(... src)` — **penting**: `qmltyperegistrar` menulis `#include <nama_header.h>` tanpa folder, sehingga header di subfolder tidak ditemukan bila folder itu tidak ada di include path **\[uji\]**.
- `target_link_libraries(... Qt6::Quick)` — tautkan pustaka Qt Quick (sudah membawa Qt Qml dan Qt Gui).

**main.cpp**

```cpp
#include <QGuiApplication>
#include <QQmlApplicationEngine>

int main(int argc, char *argv[])
{
    QGuiApplication app(argc, argv);
    QQmlApplicationEngine engine;
    QObject::connect(&engine, &QQmlApplicationEngine::objectCreationFailed,
                     &app, [] { QCoreApplication::exit(-1); }, Qt::QueuedConnection);
    engine.loadFromModule("Lab14", "Main");   // Qt >= 6.5
    return app.exec();
}
```

**Bedah kode:** `QGuiApplication` — objek aplikasi dengan event loop (wajib bagi Qt Quick). `QQmlApplicationEngine` — mesin QML sekaligus pemuat berkas. `objectCreationFailed` — sinyal bila objek akar gagal dibuat; kita keluar dengan kode `-1` agar kegagalan terlihat di skrip/CI. `Qt::QueuedConnection` — `exit` dijalankan setelah event loop aktif. `loadFromModule("Lab14", "Main")` — muat tipe `Main` dari modul `Lab14` tanpa menulis path resource. `app.exec()` — mulai event loop sampai aplikasi keluar.

**Alur kerja terminal:**

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
QT_QPA_PLATFORM=offscreen ./build/lab14          # tanpa jendela: cocok untuk uji dan CI
cmake --build build --target lab14_qmllint       # lint QML dengan info tipe C++ Anda
```

**Opsi lain untuk memuat dan mendaftarkan** (logika sama, pilihan berbeda):

| Pilihan | Contoh | Kapan dipakai | Catatan |
| --- | --- | --- | --- |
| Deklaratif (disarankan) | `QML_ELEMENT` + `qt_add_qml_module` | Proyek baru | `qmllint` dan `qmlls` memahami tipe Anda |
| Imperatif | `qmlRegisterType<T>("Lab14", 1, 0, "T")` | Kode warisan | `qmlls` dapat memberi peringatan palsu **\[dok\]** |
| Context property | `engine.rootContext()->setContextProperty(...)` | Hindari | Tanpa tipe; `qmllint` butuh pengecualian khusus **\[dok\]** |
| Muat dari path (Qt < 6.5) | `engine.load(QUrl(u"qrc:/Lab14/Main.qml"_qs))` | Qt 6.4 ke bawah | Dipakai di sandbox saya **\[uji\]**; prefix resource berbeda antar versi, itulah alasan `loadFromModule` lebih baik |

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| `fatal error: xxx.h: No such file or directory` di `*_qmltyperegistrations.cpp` | Header di subfolder tidak ada di include path | `target_include_directories(... src)` **\[uji\]** |
| `module "QtQuick" is not installed` saat dijalankan | Modul runtime QML tidak terpasang | Arch: paket `qt6-declarative`; Ubuntu: `qml6-module-qtquick` **\[uji\]** |
| `QQmlApplicationEngine failed to load component` | Berkas atau URI salah | Baca baris pesan berikutnya; `objectCreationFailed` memberi exit code `-1` |

**Referensi:** [qt\_add\_qml\_module](https://doc.qt.io/qt-6/qt-add-qml-module.html) · [Overview — QML and C++ Integration](https://doc.qt.io/qt-6/qtqml-cppintegration-overview.html) · [qmltyperegistrar](https://doc.qt.io/qt-6/qtqml-tooling-qmltyperegistrar.html) · [qmllint](https://doc.qt.io/qt-6/qtqml-tooling-qmllint.html) · [QML Language Server](https://doc.qt.io/qt-6/qtqml-tooling-qmlls.html)

**Tips:** untuk editor terminal (Neovim/Helix), aktifkan `QT_QML_GENERATE_QMLLS_INI` di CMake agar `qmlls` menemukan build directory Anda **\[dok\]**. Jangan menjalankan `qmllint` pada kode yang tak tepercaya di mesin utama; dokumentasi menganjurkan sandbox atau container **\[dok\]**.

### 14.1.1 Value type dengan `Q_GADGET`

*Mulailah dari yang kecil: satu tipe nilai yang rapi mengubah cara orang menulis kode.*

**Apa dan mengapa.** Value type adalah tipe *nilai*: disalin, dibandingkan menurut isi, tanpa identitas, tanpa signal sendiri. Bawaan Qt: `point`, `size`, `rect`, `color`, `font`. Di C++ ia dibuat dengan `Q_GADGET`, bukan `QObject`. Pakai untuk data kecil yang maknanya ada pada isinya: koordinat, rentang, ukuran fisik, warna kustom. Ia juga contoh pertama bahwa **memilih jenis tipe adalah keputusan desain** (peta lengkap di 14.1.9).

**Konsep dan filosofi.** Uang kertas Rp10.000 yang satu setara dengan yang lain; rekening bank punya identitas. Value type adalah uang kertas, object type adalah rekening.

| Aspek | Object type (`QObject`) | Value type (`Q_GADGET`) |
| --- | --- | --- |
| Identitas | Ada: dua objek berisi sama tetap dua objek | Tidak ada: isi sama berarti sama |
| Disalin di C++ | Tidak bisa disalin; yang dibagi adalah pointer | Disalin penuh |
| Signal dan slot | Ada | Tidak ada (hanya properti dan `Q_INVOKABLE`) |
| Biaya | Alokasi heap, parent, meta-objek per instans | Ringan, seperti struct biasa |
| Nama di QML | Berawalan huruf besar (`Kapal`) | Berawalan **huruf kecil** (`titik`) |
| Syarat resmi **\[dok\]** | Tidak ada syarat khusus | Harus default-constructible dan copy-constructible; tidak bisa singleton; tidak bisa menyediakan attached property; jangan menaruh `QProperty` di dalamnya |

**Sintaks inti** — `src/titik.h` (tambahkan ke `SOURCES`):

```cpp
#pragma once
#include <QObject>
#include <QtMath>
#include <QtQml/qqmlregistration.h>

struct Titik
{
    Q_GADGET
    QML_VALUE_TYPE(titik)
    Q_PROPERTY(double x MEMBER x)
    Q_PROPERTY(double y MEMBER y)
    Q_PROPERTY(double panjang READ panjang)
public:
    double x = 0;
    double y = 0;

    double panjang() const { return qSqrt(x * x + y * y); }
    Q_INVOKABLE Titik geser(double dx, double dy) const { return Titik{x + dx, y + dy}; }
    friend bool operator==(const Titik &a, const Titik &b) { return a.x == b.x && a.y == b.y; }
};

class Kapal : public QObject
{
    Q_OBJECT
    QML_ELEMENT
    Q_PROPERTY(Titik posisi READ posisi WRITE setPosisi NOTIFY posisiChanged FINAL)
public:
    explicit Kapal(QObject *parent = nullptr) : QObject(parent) {}

    Titik posisi() const { return m_posisi; }
    void setPosisi(const Titik &p)
    {
        if (m_posisi == p)
            return;
        m_posisi = p;
        emit posisiChanged();
    }

signals:
    void posisiChanged();

private:
    Titik m_posisi;
};
```

**Bedah kode, kata per kata:**

- `#pragma once` — cegah header terbaca dua kali. `#include <QObject>` — membawa makro `Q_GADGET`, `Q_PROPERTY`, `Q_INVOKABLE`. `<QtMath>` — fungsi `qSqrt`. `<QtQml/qqmlregistration.h>` — makro `QML_*`.
- `struct Titik` — `struct` adalah kelas yang anggotanya publik secara default.
- `Q_GADGET` — memberi kelas meta-objek statis **tanpa** mewarisi `QObject`. Efek samping: sesudah makro ini akses kembali `private`, karena itu ada `public:` di bawahnya.
- `QML_VALUE_TYPE(titik)` — daftarkan sebagai value type bernama `titik` (huruf kecil wajib).
- `Q_PROPERTY(double x MEMBER x)` — properti `x` langsung memakai variabel anggota `x`; moc membuat akses baca-tulis tanpa getter/setter.
- `Q_PROPERTY(double panjang READ panjang)` — properti baca-saja yang dihitung. Tanpa `NOTIFY`, karena value type tidak punya signal.
- `double x = 0;` — nilai awal; sekaligus memenuhi syarat default-constructible.
- `Q_INVOKABLE Titik geser(...) const` — metode yang dapat dipanggil dari QML; mengembalikan nilai **baru** alih-alih mengubah diri (gaya *immutable*).
- `friend bool operator==` — perbandingan menurut isi; dipakai setter agar tidak memancarkan signal sia-sia.
- `class Kapal : public QObject` — object type pemilik. `QML_ELEMENT` memberi nama QML yang sama dengan nama kelas.
- `Q_PROPERTY(Titik posisi READ posisi WRITE setPosisi NOTIFY posisiChanged FINAL)` — `READ` pembaca, `WRITE` penulis, `NOTIFY` signal perubahan, `FINAL` berarti properti tidak akan di-override sehingga mesin boleh mengoptimalkan.
- `setPosisi(const Titik &p)` — menerima rujukan konstan (tanpa salinan). `if (m_posisi == p) return;` — tidak berubah, tidak ada signal. `emit posisiChanged();` — beri tahu pendengar dan binding.

**Pemakaian di QML** (`Main.qml`):

```qml
import QtQml
import Lab14

QtObject {
    property Kapal kapal: Kapal { posisi.x: 3; posisi.y: 4 }   // sintaks grouped property
    property real px: kapal.posisi.x                            // binding ke sub-properti

    Component.onCompleted: {
        console.log(kapal.posisi.panjang)        // 5
        kapal.posisi.x = 10                      // baca, ubah salinan, tulis balik: setPosisi dipanggil sekali
        console.log(px)                          // 10, binding ikut berubah
        kapal.posisi = kapal.posisi.geser(1, 1)  // hasil metode adalah nilai baru: (11, 5)
    }
}
```

**\[uji\]** Semua baris di atas berperilaku seperti komentarnya. Menulis `kapal.posisi.x = 10` memanggil `setPosisi` tepat satu kali: QML membaca seluruh nilai, mengubah salinannya, lalu menulis balik seluruh nilai.

**Jebakan #1: di JavaScript, value type berperilaku seperti referensi.**

```qml
Component.onCompleted: {
    var s = kapal.posisi         // tampak seperti salinan, ternyata REFERENSI
    s.x = 99
    console.log(kapal.posisi.x)  // 99, bukan nilai lama   [uji, Qt 6.4.2]
}
```

```text
  C++ (semantik nilai)                    JavaScript di QML (semantik referensi)
  Titik a{1, 2};                          var s = kapal.posisi;
  Titik b = a;      // salinan penuh      s.x = 99;         --> menulis ke properti asli
  b.x = 9;          // a tetap 1          kapal.posisi.x    --> 99
```

Dokumentasi resmi menyatakan hal yang sama: value type dan sequence umumnya diperlakukan sebagai referensi, perilaku ini tidak intuitif, dan **jangan mengandalkannya**. Opsi `pragma ValueTypeBehavior` (`Copy`/`Reference`) berstatus eksperimental dan tidak dianjurkan **\[dok\]**. Cara aman: tulis ulang seluruh nilai (`kapal.posisi = kapal.posisi.geser(dx, dy)`), baca ulang properti setelah efek samping, dan jangan menyimpan value type di variabel JavaScript berumur panjang.

**Enum milik value type (trik resmi).** Nama value type berhuruf kecil, sehingga tidak bisa dipakai sebagai «konteks» untuk enum-nya. Dokumentasi menyarankan namespace berhuruf besar yang meminjam enum dari gadget turunan **\[dok\]**; tambahkan ke `titik.h`:

```cpp
struct Titik {
    // ... isi sebelumnya ...
    enum Kuadran { Satu = 1, Dua, Tiga, Empat };
    Q_ENUM(Kuadran)
    Q_INVOKABLE Kuadran kuadran() const
    {
        if (x >= 0) return y >= 0 ? Satu : Empat;
        return y >= 0 ? Dua : Tiga;
    }
};

class TitikTurunan : public Titik { Q_GADGET };       // hanya perantara agar enum terbawa

namespace TitikForeign {
Q_NAMESPACE
QML_NAMED_ELEMENT(Titik)                             // di QML: namespace bernama Titik
QML_FOREIGN_NAMESPACE(TitikTurunan)                  // isi namespace diambil dari TitikTurunan
}
```

Di QML: `Titik.Dua` bernilai 2, dan `kapal.posisi.kuadran() === Titik.Satu` bernilai benar **\[uji\]**.

**Opsi lain untuk logika yang sama:**

| Opsi | Kode kunci | Kapan | Catatan |
| --- | --- | --- | --- |
| Tipe bawaan | `property point p: Qt.point(1, 2)` | 2D sederhana | Tanpa C++ sama sekali |
| Object type kecil | `class Titik : public QObject` | Perlu signal atau identitas | Lebih berat: heap, parent, GC |
| Structured value | `QML_STRUCTURED_VALUE` lalu `property titik p: ({x: 1, y: 2})` | Ingin literal objek JS | Properti harus dapat ditulis; Qt ≥ 6.5 **\[belum diuji lokal\]** |
| Constructible value | `QML_CONSTRUCTIBLE_VALUE` + `Q_INVOKABLE Titik(double r)` lalu `property titik p: 5.4` | Konversi dari satu angka | Konstruktor berargumen tunggal; Qt ≥ 6.5 **\[belum diuji lokal\]** |
| Anonim | `QML_ANONYMOUS` | Hanya dikembalikan dari C++ | Tidak bisa dideklarasikan di QML |
| Objek JS atau `var` | `{x: 1, y: 2}` | Prototipe cepat | Tanpa tipe; `qmllint` tak bisa membantu |

**Praktik terbaik:**

- Jaga value type sebagai **data murni**: anggota sederhana; jangan simpan `QObject*` atau pointer mentah; jangan pakai `QProperty` di dalamnya **\[dok\]**.
- Selalu sediakan `operator==` dan bandingkan sebelum `emit`.
- Properti bertipe value type: `READ` + `WRITE` + `NOTIFY` + `FINAL`.
- Keamanan: `MEMBER` membiarkan QML menulis nilai apa pun, termasuk `NaN` atau tak hingga. Bila ada invarian, validasi di `setPosisi` (mis. `std::isfinite`) atau gunakan `READ`/`WRITE` pada properti gadget.
- Beri nama huruf kecil yang singkat dan jelas, karena nama itu menjadi kosakata permanen.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Peringatan `qt.qml.typeregistration: Invalid QML element name "Titik"; value type names should begin with a lowercase letter` saat start | `QML_VALUE_TYPE(Titik)` berhuruf besar | `QML_VALUE_TYPE(titik)` **\[uji\]** |
| `x` dan `y` tak bisa diakses dari kode C++ lain | Lupa `public:` setelah `Q_GADGET` | Tulis `public:` sebelum anggota data |
| `var s = obj.prop; s.x = ...` mengubah properti asli | Semantik referensi | Lihat jebakan #1 **\[uji\]** |
| Registrasi gagal atau aneh | Tak ada konstruktor default atau salin | Pastikan default- dan copy-constructible **\[dok\]** |
| Enum milik value type tak terlihat di QML | Nama value type berhuruf kecil | Trik namespace asing di atas **\[dok\]** |

**Referensi:** [Defining QML Types from C++](https://doc.qt.io/qt-6/qtqml-cppintegration-definetypes.html) (bagian *Registering Value Types*) · [QML Value Types](https://doc.qt.io/qt-6/qtqml-typesystem-valuetypes.html) · [qqmlintegration.h: QML\_VALUE\_TYPE, QML\_STRUCTURED\_VALUE, QML\_CONSTRUCTIBLE\_VALUE](https://doc.qt.io/qt-6/qqmlintegration-h.html) · [Struktur dokumen QML (pragma ValueTypeBehavior)](https://doc.qt.io/qt-6/qtqml-documents-structure.html) · [Q\_GADGET](https://doc.qt.io/qt-6/qobject.html#Q_GADGET)

---

### 14.1.2 Enum di QML (`Q_ENUM`, `Q_FLAG`, `Q_ENUM_NS`)

*Nama yang baik adalah antarmuka paling murah, dan paling awet.*

**Apa dan mengapa.** Enum memberi nama pada pilihan terbatas (`Mati`, `Siaga`, `Aktif`) sehingga kode QML terbaca seperti kalimat dan salah ketik tertangkap lebih awal. Agar QML mengenalnya, enum harus terdaftar di sistem meta-objek: `Q_ENUM` di dalam kelas, `Q_ENUM_NS` di dalam namespace, `Q_FLAG` untuk kombinasi bit.

**Konsep dan filosofi.** Seperti menu restoran: pelanggan memilih dari daftar tertulis, bukan menyebut angka. Aturan akses yang berlaku:

- Nama nilai enum **harus berawalan huruf kapital** **\[dok\]**.
- Enum biasa (`enum Mode`): diakses `Mesin.Aktif`. Bentuk `Mesin.Mode.Aktif` **tidak tersedia** di Qt 6.4.2 **\[uji\]**.
- `enum class`: bentuk berlingkup `Mesin.Level.Tinggi` **dan** bentuk tanpa lingkup `Mesin.Tinggi` sama-sama tersedia **\[uji, dok\]**. Bentuk tanpa lingkup dapat dimatikan dengan `Q_CLASSINFO("RegisterEnumClassesUnscoped", "false")` **\[dok\]**.

**Sintaks inti** — `src/mesin.h` (tambahkan ke `SOURCES`):

```cpp
#pragma once
#include <QObject>
#include <QFlags>
#include <QMetaEnum>
#include <QtQml/qqmlregistration.h>

class Mesin : public QObject
{
    Q_OBJECT
    QML_ELEMENT
    Q_PROPERTY(Mode mode READ mode WRITE setMode NOTIFY modeChanged FINAL)
    Q_PROPERTY(Level level READ level WRITE setLevel NOTIFY levelChanged FINAL)
    Q_PROPERTY(IzinFlags izin READ izin WRITE setIzin NOTIFY izinChanged FINAL)
public:
    enum Mode { Mati, Siaga, Aktif };
    Q_ENUM(Mode)

    enum class Level : quint8 { Rendah = 1, Sedang = 2, Tinggi = 3 };
    Q_ENUM(Level)

    enum Izin { Baca = 0x1, Tulis = 0x2, Eksekusi = 0x4 };
    Q_DECLARE_FLAGS(IzinFlags, Izin)
    Q_FLAG(IzinFlags)

    explicit Mesin(QObject *parent = nullptr) : QObject(parent) {}

    Mode mode() const { return m_mode; }
    void setMode(Mode m)
    {
        if (!QMetaEnum::fromType<Mode>().valueToKey(m))   // tolak angka di luar daftar
            return;
        if (m_mode == m)
            return;
        m_mode = m;
        emit modeChanged();
    }
    Level level() const { return m_level; }
    void setLevel(Level l) { if (m_level == l) return; m_level = l; emit levelChanged(); }
    IzinFlags izin() const { return m_izin; }
    void setIzin(IzinFlags i) { if (m_izin == i) return; m_izin = i; emit izinChanged(); }

    Q_INVOKABLE QString namaMode() const
    {
        return QString::fromLatin1(QMetaEnum::fromType<Mode>().valueToKey(m_mode));
    }

signals:
    void modeChanged();
    void levelChanged();
    void izinChanged();

private:
    Mode m_mode = Mati;
    Level m_level = Level::Rendah;
    IzinFlags m_izin;
};
Q_DECLARE_OPERATORS_FOR_FLAGS(Mesin::IzinFlags)

namespace Tema {
Q_NAMESPACE
QML_ELEMENT
enum class Warna { Terang, Gelap, Sistem };
Q_ENUM_NS(Warna)
}
```

**Bedah kode, kata per kata:**

- `enum Mode { Mati, Siaga, Aktif };` — enum C++ biasa; nilai otomatis 0, 1, 2. `Q_ENUM(Mode)` — daftarkan ke meta-objek; **harus** ditulis sesudah deklarasi enum dan di kelas yang sama.
- `enum class Level : quint8 {...}` — enum *berlingkup* bertipe dasar 8-bit; nilai eksplisit 1 sampai 3.
- `enum Izin { Baca = 0x1, Tulis = 0x2, Eksekusi = 0x4 }` — setiap nilai satu bit (1, 2, 4) agar bisa digabung. `Q_DECLARE_FLAGS(IzinFlags, Izin)` membuat tipe himpunan `IzinFlags`; `Q_FLAG(IzinFlags)` mendaftarkannya; `Q_DECLARE_OPERATORS_FOR_FLAGS` (di luar kelas) memberi operator `|`, `&` pada nilai `Izin`.
- `Q_PROPERTY(Mode mode ...)` — tipe enum langsung dipakai sebagai tipe properti.
- `QMetaEnum::fromType<Mode>()` — mengambil deskriptor enum dari meta-objek; `valueToKey(m)` mengembalikan nama nilai, atau `nullptr` bila angkanya tidak ada dalam daftar. Itulah alat validasi kita.
- `namespace Tema { Q_NAMESPACE QML_ELEMENT ... Q_ENUM_NS(Warna) }` — enum tanpa kelas pembungkus: `Q_NAMESPACE` memberi namespace meta-objek, `QML_ELEMENT` mengekspos ke QML, `Q_ENUM_NS` mendaftarkan enum di dalamnya.

**Pemakaian di QML:**

```qml
import QtQml
import Lab14

QtObject {
    property Mesin mesin: Mesin {}
    Component.onCompleted: {
        console.log(Mesin.Aktif)             // 2   (enum biasa)
        console.log(Mesin.Level.Tinggi)      // 3   (enum class, berlingkup)
        console.log(Mesin.Tinggi)            // 3   (enum class, tanpa lingkup)
        mesin.mode = Mesin.Siaga
        console.log(mesin.namaMode())        // Siaga
        mesin.izin = Mesin.Baca | Mesin.Eksekusi
        console.log(mesin.izin)              // 5   (1 + 4)
        console.log(Tema.Warna.Gelap)        // 1
    }
}
```

**Enum yang dideklarasikan di QML** (tanpa C++), berkas `Status.qml`; daftarkan di `QML_FILES`:

```qml
import QtQuick

Item {
    enum Fase { Awal, Proses, Selesai }
    property int fase: Status.Awal
}
```

Dari luar: `Status.Proses` bernilai 1 dan `Status.Fase.Selesai` bernilai 2 **\[uji\]**. Dokumentasi Qt 6.10 ke atas juga mencantumkan fungsi bantu `Qt.enumStringToValue()`, `Qt.enumValueToString()`, dan `Qt.enumValueToStrings()` **\[dok, belum diuji lokal\]**.

```text
  C++                                   QML
  enum Mode {Mati,Siaga,Aktif}          Mesin.Aktif                       (hanya tanpa lingkup)
  enum class Level {...}                Mesin.Level.Tinggi  /  Mesin.Tinggi
  Q_FLAG(IzinFlags)                     Mesin.Baca | Mesin.Tulis          (gabung bit, hasil: angka)
  namespace Tema { Q_ENUM_NS(Warna) }   Tema.Warna.Gelap
  Status.qml { enum Fase {...} }        Status.Proses  /  Status.Fase.Proses
```

**Satu fakta keamanan \[uji\]:** QML dapat menulis angka sembarang ke properti enum. `mesin.mode = 99` diterima dan `mesin.mode` menjadi 99, padahal tidak ada nilai 99 (`namaMode()` jadi kosong). String juga dikonversi: `mesin.mode = 'Aktif'` menghasilkan 2. Karena itu setter di atas memeriksa `valueToKey` sebelum menyimpan.

**Opsi lain untuk logika yang sama:**

| Opsi | Contoh | Catatan |
| --- | --- | --- |
| Enum biasa dalam kelas | `Mesin.Aktif` | Paling sederhana; nama bisa bentrok di lingkup yang sama |
| `enum class` dalam kelas | `Mesin.Level.Tinggi` | Aman dari bentrok; matikan bentuk tanpa lingkup dengan `RegisterEnumClassesUnscoped` bila perlu |
| Enum dalam namespace | `Q_NAMESPACE` + `Q_ENUM_NS` + `QML_ELEMENT` | Enum berdiri sendiri; dipakai bersama banyak kelas |
| Enum di berkas QML | `enum Fase {...}` | Untuk komponen QML murni tanpa C++ |
| Konstanta `int` | `readonly property int aktif: 2` | Tanpa jaminan tipe; hindari di API publik |
| Pilihan berupa string | `property string mode: 'aktif'` | Rawan salah ketik; `qmllint` tak bisa membantu |

**Praktik terbaik:**

- Beri nilai eksplisit bila nilainya masuk protokol, berkas, atau basis data, dan jangan ubah setelah dirilis.
- Jadikan nilai nol sebagai **default paling aman** (mis. `Mati`; untuk flag, nol berarti tanpa izin).
- Validasi di setter: tipe enum bukan pelindung rentang (lihat fakta keamanan di atas).
- Untuk flag, setiap nilai harus tepat satu bit.
- Pilih `enum class` untuk enum baru agar tak bentrok nama.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| `TypeError: Cannot read property 'Aktif' of undefined` pada `Mesin.Mode.Aktif` | Enum biasa tidak punya bentuk berlingkup di Qt 6.4.2 | Pakai `Mesin.Aktif`, atau jadikan `enum class` **\[uji\]** |
| Enum tidak dikenal QML | Lupa `Q_ENUM`, atau `Q_ENUM` ditulis sebelum enum | Tulis `Q_ENUM(Nama)` tepat sesudah deklarasi enum |
| `Q_ENUMS` tidak dikenali | Makro lama dari Qt 5 | Ganti dengan `Q_ENUM` |
| Nilai enum di luar daftar lolos masuk | QML menulis angka bebas | Periksa dengan `QMetaEnum::valueToKey` di setter **\[uji\]** |
| Nilai enum berawalan huruf kecil tak terbaca | Aturan QML | Awali dengan huruf kapital **\[dok\]** |

**Referensi:** [QML Enumerations](https://doc.qt.io/qt-6/qtqml-typesystem-enumerations.html) · [Q\_ENUM](https://doc.qt.io/qt-6/qobject.html#Q_ENUM) · [Q\_NAMESPACE dan Q\_ENUM\_NS](https://doc.qt.io/qt-6/qobject.html#Q_NAMESPACE) · [Defining QML Types from C++](https://doc.qt.io/qt-6/qtqml-cppintegration-definetypes.html) · [The Meta-Object System](https://doc.qt.io/qt-6/metaobjects.html)

---

### 14.1.3 Attached type

*Menempelkan kemampuan tanpa mengubah pemiliknya: itulah seni ekstensi.*

**Apa dan mengapa.** Attached type memungkinkan sebuah tipe menempelkan properti dan signal ke objek **lain** yang bukan miliknya. Contoh bawaan: `Keys.onPressed`, `Layout.fillWidth`, `ListView.isCurrentItem`, `Component.onCompleted`. Di C++ ada dua kelas: *attaching type* (nama yang Anda tulis di QML, mis. `Tag`) dan *attached object type* (instans yang menyimpan data per objek, mis. `TagAttached`). Pakai untuk metadata atau perilaku per objek yang tak layak menjadi properti kelas: tema, prioritas, label, hak akses.

**Konsep dan filosofi.** Seperti stiker di kemasan: barangnya tidak berubah, tetapi kini membawa label. Istilah resmi: objek yang ditempeli disebut *attachee*. Aturan penting **\[dok\]**:

- Attaching type menyediakan `static T *qmlAttachedProperties(QObject *attachee)` dan dideklarasikan dengan `QML_ATTACHED(T)`.
- Mesin memanggil fungsi itu **paling banyak sekali** per attachee dan menyimpan pointernya (cache). Objek attached tidak boleh dihapus sebelum attachee hancur.
- Lazim, walau tidak diwajibkan, memberi attachee sebagai *parent* agar tidak bocor.
- `QML_ATTACHED` tidak bisa dialihkan lewat `QML_FOREIGN`; ia harus ditulis di tipe yang benar-benar punya `qmlAttachedProperties`.

**Sintaks inti** — `src/tag.h` (tambahkan ke `SOURCES`):

```cpp
#pragma once
#include <QObject>
#include <QtQml/qqml.h>
#include <QtQml/qqmlregistration.h>

class TagAttached : public QObject                 // attached object type: data per objek
{
    Q_OBJECT
    Q_PROPERTY(QString nama READ nama WRITE setNama NOTIFY namaChanged FINAL)
    Q_PROPERTY(int prioritas READ prioritas WRITE setPrioritas NOTIFY prioritasChanged FINAL)
public:
    explicit TagAttached(QObject *parent = nullptr) : QObject(parent) {}

    QString nama() const { return m_nama; }
    void setNama(const QString &n)
    {
        if (m_nama == n) return;
        m_nama = n;
        emit namaChanged();
    }
    int prioritas() const { return m_prioritas; }
    void setPrioritas(int p)
    {
        p = qBound(0, p, 10);                      // validasi: paksa ke rentang 0..10
        if (m_prioritas == p) return;
        m_prioritas = p;
        emit prioritasChanged();
    }

signals:
    void namaChanged();
    void prioritasChanged();

private:
    QString m_nama;
    int m_prioritas = 0;
};

class Tag : public QObject                         // attaching type: pintu depan di QML
{
    Q_OBJECT
    QML_ELEMENT
    QML_UNCREATABLE("Tag hanya dipakai sebagai attached property")
    QML_ATTACHED(TagAttached)
public:
    static TagAttached *qmlAttachedProperties(QObject *attachee)
    {
        return new TagAttached(attachee);          // parent = attachee, agar ikut hancur
    }
    static TagAttached *dari(const QObject *obj, bool buat = false)
    {
        return qobject_cast<TagAttached *>(qmlAttachedPropertiesObject<Tag>(obj, buat));
    }
};

class Pemindai : public QObject                    // contoh pembaca attached dari sisi C++
{
    Q_OBJECT
    QML_ELEMENT
public:
    explicit Pemindai(QObject *parent = nullptr) : QObject(parent) {}
    Q_INVOKABLE int prioritasDari(QObject *obj) const
    {
        auto *t = Tag::dari(obj);                  // tidak membuat attached object baru
        return t ? t->prioritas() : -1;
    }
};
```

**Bedah kode, kata per kata:**

- `TagAttached` — `QObject` biasa yang memegang data per objek. Tidak perlu `QML_ELEMENT`; cukup dikenal lewat `QML_ATTACHED`.
- `qBound(0, p, 10)` — membatasi nilai ke 0 sampai 10. Validasi ada di setter karena QML dapat menulis nilai apa pun.
- `class Tag` — attaching type. `QML_ELEMENT` memberi nama QML `Tag`. `QML_UNCREATABLE("...")` melarang `Tag {}` dibuat dari QML; teksnya muncul sebagai pesan galat **\[uji\]**. `QML_ATTACHED(TagAttached)` menyatakan: «Tag menempelkan TagAttached».
- `static TagAttached *qmlAttachedProperties(QObject *attachee)` — nama, `static`, dan tanda tangan harus persis begini. `new TagAttached(attachee)` memberi parent sehingga objek hancur bersama attachee.
- `qmlAttachedPropertiesObject<Tag>(obj, buat)` — mengambil attached object dari sisi C++. Dengan `buat = false` hasilnya `nullptr` bila belum pernah ditempel, **tanpa** membuat objek baru; membaca tidak boleh mengubah dunia.
- `qobject_cast<TagAttached *>(...)` — fungsi di atas mengembalikan `QObject *`, jadi dikonversi aman ke tipe sebenarnya.
- `Q_INVOKABLE int prioritasDari(QObject *obj)` — metode yang bisa dipanggil QML dan menerima objek apa pun.

**Pemakaian di QML:**

```qml
import QtQuick
import Lab14

Item {
    id: kartu
    property int sinyal: 0
    property Pemindai pemindai: Pemindai {}

    Tag.nama: 'kartu'                               // attached property
    Tag.prioritas: 7
    Tag.onPrioritasChanged: kartu.sinyal++          // attached signal handler

    Component.onCompleted: {
        console.log(pemindai.prioritasDari(kartu))  // 7, dibaca dari C++
        kartu.Tag.prioritas = 99                    // dipaksa menjadi 10 oleh setter
        console.log(kartu.Tag.nama)                 // kartu (dibaca dari luar lewat id)
    }
}
```

**\[uji\]** Semua berperilaku seperti komentar: attached terbaca dari C++ (7); item tanpa attached memberi `-1`; handler `Tag.onPrioritasChanged` terpanggil saat nilai berubah; `99` menjadi `10`; attached juga bisa ditempel ke objek non-Item (`Kapal { Tag.prioritas: 3 }`). Menulis `Tag {}` menghasilkan galat berisi teks `Tag hanya dipakai sebagai attached property`.

```text
  QML                           Mesin QML                          C++
  Item { Tag.prioritas: 7 }  -> pertama kali diakses ------------> Tag::qmlAttachedProperties(item)
                                                                  return new TagAttached(item)   (parent = item)
                             <- pointer disimpan (cache) --------- dipanggil paling banyak sekali per item
  item.Tag.prioritas = 9     -> setPrioritas(9) -> emit prioritasChanged -> Tag.onPrioritasChanged
  C++: qmlAttachedPropertiesObject<Tag>(item, false)  ->  TagAttached* atau nullptr (tanpa membuat)
```

**Opsi lain untuk logika yang sama:**

| Opsi | Contoh | Kapan | Catatan |
| --- | --- | --- | --- |
| Properti biasa pada kelas sendiri | `Q_PROPERTY(int prioritas ...)` | Tipe milik Anda | Paling sederhana; tak bisa ditempel ke tipe orang lain |
| Attached type | `Tag.prioritas: 7` | Metadata per objek lintas tipe | Dibuat malas; berlaku untuk Item maupun `QObject` non-Item |
| Extended type (14.1.4) | `QML_EXTENDED` | Menambah anggota pada **satu** tipe tertentu | Anggota tampak sebagai milik tipe itu |
| Properti `var` di QML | `property var meta: ({prioritas: 7})` | Prototipe cepat | Tanpa tipe, `qmllint` tak bisa membantu |
| Grouped property | `font.pixelSize: 12` | Sifat yang dikelompokkan dalam satu objek | Bukan attached: itu sub-objek milik properti |
| Propagasi | subclass `QQuickAttachedPropertyPropagator` | Nilai yang mengalir dari induk ke anak (seperti `font` dan `palette`) | Mendukung item, popup, dan window **\[dok\]** |

**Praktik terbaik:**

- Selalu beri parent = attachee di `qmlAttachedProperties`.
- Baca dari C++ dengan `buat = false` kecuali memang ingin membuat.
- Jaga attached object tetap kecil: satu instans lahir untuk setiap objek yang ditempeli.
- Validasi di setter (di sini `qBound`); beri pesan jelas pada `QML_UNCREATABLE`.
- Keamanan: kode QML mana pun dapat menempelkan attached property ke objek mana pun. Jangan menyimpan keputusan keamanan atau data sensitif di attached property yang bisa ditulis QML tak tepercaya.
- Beri attaching type nama kata benda yang singkat; nama itu menjadi kosakata permanen.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Attached property tak muncul di QML | `qmlAttachedProperties` bukan `static`, atau namanya/tanda tangannya berbeda, atau `QML_ATTACHED` hilang | Tulis persis `static T *qmlAttachedProperties(QObject *)` **\[dok\]** |
| Kebocoran memori | Objek attached tanpa parent | `new TagAttached(attachee)` **\[dok\]** |
| Membaca dari C++ ikut membuat objek | `create` bernilai `true` secara bawaan | `qmlAttachedPropertiesObject<Tag>(obj, false)` **\[uji\]** |
| `Tag {}` memunculkan galat | `QML_UNCREATABLE` memang melarangnya | Pakai sebagai `Tag.nama: ...` pada objek lain **\[uji\]** |
| `QML_ATTACHED` pada struct `QML_FOREIGN` tak bekerja | Attached tak bisa dialihkan | Letakkan `QML_ATTACHED` di tipe yang punya `qmlAttachedProperties` **\[dok\]** |

**Referensi:** [Defining QML Types from C++ — Providing Attached Properties](https://doc.qt.io/qt-6/qtqml-cppintegration-definetypes.html) · [qmlAttachedPropertiesObject](https://doc.qt.io/qt-6/qqml-h.html#qmlAttachedPropertiesObject) · [Attached properties dan attached signal handlers](https://doc.qt.io/qt-6/qtqml-syntax-objectattributes.html#attached-properties-and-attached-signal-handlers) · [QQuickAttachedPropertyPropagator](https://doc.qt.io/qt-6/qquickattachedpropertypropagator.html) · [qqmlintegration.h: QML\_ATTACHED](https://doc.qt.io/qt-6/qqmlintegration-h.html)

---

### 14.1.4 Extended dan foreign type

*Batas bukan penghalang; batas adalah tempat Anda menambah kekuatan.*

**Apa dan mengapa.** Dua alat untuk tipe yang **tak boleh atau tak bisa Anda ubah**, misalnya kelas pustaka pihak ketiga:

- **Foreign type** (`QML_FOREIGN`): mendaftarkan kelas milik pihak lain sebagai tipe QML tanpa menyentuh sumbernya.
- **Extended type** (`QML_EXTENDED`): menempelkan properti dan metode tambahan lewat *objek ekstensi*; di QML anggotanya tampak seperti milik tipe aslinya.

Bagi Modul 14.6 inilah alat «operasi sekecil mungkin» pada proyek asing: Anda menambah kemampuan tanpa memodifikasi basis kode orang lain.

**Konsep dan filosofi.** Foreign adalah *colokan adaptor*: barang impor jadi muat di stopkontak QML. Extended adalah *aksesori* yang menempel pada barang itu. Aturan resmi **\[dok\]**:

- Objek ekstensi adalah `QObject` biasa dengan konstruktor yang menerima `QObject *`. Ia **dibuat malas**, saat anggota ekstensi pertama kali diakses, dan objek yang diperluas diberikan sebagai *parent*. Anggotanya digabung secara transparan; bila namanya sama dengan anggota asli, anggota ekstensi yang dipakai.
- Dokumentasi menyarankan **memodifikasi kelas asli bila mungkin**; ekstensi hanya untuk tipe yang Anda kendalikan tanpa modifikasi langsung. **Memperluas tipe milik Qt sendiri tidak didukung.**
- Anggota `EXTENDED_TYPE` otomatis dianggap `FINAL`.
- Struct pembungkus `QML_FOREIGN` tetap harus punya meta-objek (`Q_GADGET` atau `Q_OBJECT`).
- `QML_EXTENDED_NAMESPACE(ns)` memperluas tipe hanya dengan enumerasi di dalam `ns`.
- Untuk value type, API ekstensi tidak publik dan dapat berubah.

**Sintaks inti** — dua berkas. Berkas pertama menirukan pustaka pihak ketiga (`src/termometer3p.h`, **tidak boleh Anda ubah**):

```cpp
#pragma once
#include <QObject>

class Termometer : public QObject                  // tanpa satu pun makro QML_*
{
    Q_OBJECT
    Q_PROPERTY(double kelvin READ kelvin WRITE setKelvin NOTIFY kelvinChanged)
public:
    explicit Termometer(QObject *parent = nullptr) : QObject(parent) {}
    double kelvin() const { return m_k; }
    void setKelvin(double k) { if (m_k == k) return; m_k = k; emit kelvinChanged(); }
signals:
    void kelvinChanged();
private:
    double m_k = 273.15;
};
```

Berkas kedua milik Anda (`src/termometer_qml.h`, tambahkan ke `SOURCES`):

```cpp
#pragma once
#include <QtQml/qqmlregistration.h>
#include "termometer3p.h"

class TermometerEkstensi : public QObject          // objek ekstensi
{
    Q_OBJECT
    Q_PROPERTY(double celsius READ celsius WRITE setCelsius NOTIFY celsiusChanged FINAL)
public:
    explicit TermometerEkstensi(QObject *parent)
        : QObject(parent), m_basis(qobject_cast<Termometer *>(parent))
    {
        if (m_basis)
            connect(m_basis, &Termometer::kelvinChanged, this, &TermometerEkstensi::celsiusChanged);
    }
    double celsius() const { return m_basis ? m_basis->kelvin() - 273.15 : 0.0; }
    void setCelsius(double c) { if (m_basis) m_basis->setKelvin(c + 273.15); }
signals:
    void celsiusChanged();
private:
    Termometer *m_basis;                           // tak dimiliki; basis adalah parent kita
};

struct TermometerForeign                           // struct pembungkus: isinya hanya makro registrasi
{
    Q_GADGET
    QML_FOREIGN(Termometer)
    QML_NAMED_ELEMENT(Termometer)
    QML_EXTENDED(TermometerEkstensi)
};
```

**Bedah kode, kata per kata:**

- `class Termometer` — kelas «pustaka». Hanya `Q_OBJECT` dan `Q_PROPERTY`; properti itulah yang membuat QML bisa melihat `kelvin`.
- `struct TermometerForeign` — pembungkus yang isinya hanya makro. `Q_GADGET` wajib agar ia punya meta-objek.
- `QML_FOREIGN(Termometer)` — semua makro `QML_*` di bawahnya berlaku untuk `Termometer`, bukan untuk struct ini.
- `QML_NAMED_ELEMENT(Termometer)` — nama QML yang eksplisit; dokumentasi memakai bentuk bernama untuk tipe foreign.
- `QML_EXTENDED(TermometerEkstensi)` — gabungkan anggota kelas ekstensi ke tipe ini.
- `explicit TermometerEkstensi(QObject *parent)` — konstruktor yang menerima `QObject *`; mesin memberi objek yang diperluas sebagai parent. `qobject_cast<Termometer *>(parent)` mengembalikan tipe aslinya (atau `nullptr` bila keliru).
- `connect(m_basis, &Termometer::kelvinChanged, this, &TermometerEkstensi::celsiusChanged)` — ekstensi tidak tahu kapan basis berubah, jadi signal basis diteruskan agar binding ke `celsius` tetap hidup.
- `celsius()`/`setCelsius()` — konversi Celsius dan Kelvin; pengaman `m_basis ?` mencegah dereferensi null pada build rilis.
- `Termometer *m_basis` — pointer tanpa kepemilikan; aman karena ekstensi adalah **anak** dari basis dan tak pernah hidup lebih lama.

**Pemakaian di QML:**

```qml
import QtQml
import Lab14

QtObject {
    property Termometer termo: Termometer { celsius: 25 }   // celsius berasal dari ekstensi
    property real fahrenheit: termo.celsius * 9 / 5 + 32

    Component.onCompleted: {
        console.log(termo.kelvin)    // 298.15, properti asli pustaka
        termo.kelvin = 300           // fahrenheit ikut berubah lewat celsiusChanged
    }
}
```

**\[uji\]** `kelvin` bernilai 298.15 dan binding `fahrenheit` ikut berubah ketika `kelvin` diubah.

```text
  QML melihat SATU tipe:   Termometer { kelvin, celsius }
                                 |
         +-----------------------+------------------------+
         | properti asli                                  | properti ekstensi
  Termometer (pustaka, tak boleh diubah)        TermometerEkstensi (milik Anda)
  didaftarkan lewat struct TermometerForeign    dibuat malas saat 'celsius' pertama diakses;
  QML_FOREIGN(Termometer)                       parent-nya = objek Termometer
```

**Opsi lain untuk logika yang sama:**

| Opsi | Kapan | Kelemahan |
| --- | --- | --- |
| Ubah sumber langsung (tambah `QML_ELEMENT` dan properti) | Kode milik Anda atau boleh dimodifikasi | Satu-satunya yang dianjurkan dokumentasi bila memungkinkan |
| Turunkan kelas (`class TermometerQml : public Termometer`) | Kelas tidak `final` dan objek dibuat oleh QML | Objek yang dibuat di C++ oleh pustaka bertipe dasar tak punya anggota turunan |
| Bungkus (adapter `QObject` berisi `Termometer`) | Pustaka tak bisa diturunkan | Harus meneruskan setiap anggota; kode lebih banyak |
| Foreign saja | Properti pustaka sudah cukup | Tak bisa menambah anggota |
| Foreign + Extended | Perlu tambahan tanpa menyentuh sumber | Tak untuk tipe milik Qt; anggota ekstensi bersifat `FINAL` |
| `QML_EXTENDED_NAMESPACE` | Hanya perlu enum tambahan | Hanya enumerasi yang diekspos |

**Praktik terbaik:**

- Pilih urutan: **ubah sumber** → turunkan → bungkus → foreign + extended. Foreign dan extended untuk kasus yang benar-benar terkunci.
- Jaga objek ekstensi sebagai adaptor tipis; jangan menaruh logika bisnis di sana.
- Teruskan signal basis agar binding pada anggota ekstensi tetap hidup.
- Keamanan: `QML_FOREIGN` mengekspos **seluruh** `Q_PROPERTY`, `Q_INVOKABLE`, dan slot milik kelas pustaka ke QML. Audit dulu apa yang terbuka (mis. slot yang membuka berkas atau menjalankan perintah) sebelum mendaftarkannya.
- Jangan memperluas tipe milik Qt.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Anggota pustaka tak terlihat di QML | Bukan `Q_PROPERTY`, `Q_INVOKABLE`, atau slot | Tambahkan akses lewat objek ekstensi (memakai getter/setter publik) |
| Binding ke properti ekstensi tak berubah | Signal basis tidak diteruskan | `connect` signal basis ke signal ekstensi |
| Registrasi mengeluh struct pembungkus tak punya meta-objek | Lupa `Q_GADGET` | Tambahkan `Q_GADGET` **\[dok\]** |
| Mencoba memperluas kelas Qt (mis. `QStringListModel`) | Tidak didukung | Bungkus atau turunkan di kelas milik Anda **\[dok\]** |
| Memakai `QML_FOREIGN` untuk kelas yang sebenarnya bisa diubah | Jalan pintas yang menambah lapisan | Ubah sumbernya (kesalahan umum dari kurikulum) |

**Referensi:** [Defining QML Types from C++ — Registering Extension Objects dan Foreign Types](https://doc.qt.io/qt-6/qtqml-cppintegration-definetypes.html) · [qqmlintegration.h: QML\_FOREIGN, QML\_EXTENDED, QML\_EXTENDED\_NAMESPACE](https://doc.qt.io/qt-6/qqmlintegration-h.html) · [Writing advanced QML Extensions with C++ — Foreign objects integration](https://doc.qt.io/qt-6/qtqml-tutorials-extending-qml-advanced-example.html) · [Overview — QML and C++ Integration](https://doc.qt.io/qt-6/qtqml-cppintegration-overview.html)

---

### 14.1.5 `QQmlListProperty`

*Kumpulan yang tertata lahir dari kepemilikan yang jelas.*

**Apa dan mengapa.** `QQmlListProperty<T>` memperlihatkan daftar objek C++ ke QML sebagai properti bertipe `list<T>`, persis seperti `Item.children` dan `Item.data`. Bersama *default property*, anak-anak dapat ditulis langsung di dalam kurung kurawal: `Rak { Buku {} Buku {} }`. Pakai untuk komposisi deklaratif: daftar anak, butir menu, sumber data kecil.

**Konsep dan filosofi.** Bayangkan rak buku: QML hanya diberi «tangan» untuk menambah, menghitung, mengambil, dan mengosongkan; isi rak tetap diurus C++. Semua operasi lewat *callback* yang Anda tulis, sehingga **Anda** yang menentukan validasi, notifikasi, dan, yang terpenting, **kepemilikan**: siapa yang menghancurkan buku itu?

Konstruktor `QQmlListProperty<T>` di Qt 6 **\[dok, header\]**:

| Bentuk | Kegunaan |
| --- | --- |
| `(owner, QList<T*> *list)` | Paling ringkas; tanpa notifikasi otomatis |
| `(owner, data, Append, Count, At, Clear)` | Empat callback; bentuk yang kita pakai |
| `(owner, data, Append, Count, At, Clear, Replace, RemoveLast)` | Menambah dua callback opsional untuk operasi yang lebih efisien |
| `(owner, data, Count, At)` | Daftar hanya-baca |

**Sintaks inti** — `src/rak.h` (tambahkan ke `SOURCES`):

```cpp
#pragma once
#include <QObject>
#include <QList>
#include <QQmlListProperty>
#include <QtQml/qqmlregistration.h>

class Buku : public QObject
{
    Q_OBJECT
    QML_ELEMENT
    Q_PROPERTY(QString judul READ judul WRITE setJudul NOTIFY judulChanged FINAL)
public:
    explicit Buku(QObject *parent = nullptr) : QObject(parent) {}
    QString judul() const { return m_judul; }
    void setJudul(const QString &j) { if (m_judul == j) return; m_judul = j; emit judulChanged(); }
signals:
    void judulChanged();
private:
    QString m_judul;
};

class Rak : public QObject
{
    Q_OBJECT
    QML_ELEMENT
    Q_CLASSINFO("DefaultProperty", "buku")           // anak langsung masuk ke properti ini
    Q_PROPERTY(QQmlListProperty<Buku> buku READ buku NOTIFY bukuChanged FINAL)
    Q_PROPERTY(int jumlah READ jumlah NOTIFY bukuChanged FINAL)
public:
    explicit Rak(QObject *parent = nullptr) : QObject(parent) {}

    QQmlListProperty<Buku> buku()
    {
        return QQmlListProperty<Buku>(this, this, &Rak::tambah, &Rak::hitung,
                                      &Rak::ambil, &Rak::kosongkan);
    }
    int jumlah() const { return int(m_buku.size()); }

signals:
    void bukuChanged();

private:
    static Rak *rak(QQmlListProperty<Buku> *p) { return static_cast<Rak *>(p->data); }

    static void tambah(QQmlListProperty<Buku> *p, Buku *b)
    {
        if (!b) return;
        Rak *r = rak(p);
        r->m_buku.append(b);
        connect(b, &QObject::destroyed, r, [r, b] {        // objek hilang di tempat lain:
            if (r->m_buku.removeOne(b))                    // keluarkan dari daftar
                emit r->bukuChanged();
        });
        emit r->bukuChanged();
    }
    static qsizetype hitung(QQmlListProperty<Buku> *p) { return rak(p)->m_buku.size(); }
    static Buku *ambil(QQmlListProperty<Buku> *p, qsizetype i)
    {
        const auto &d = rak(p)->m_buku;
        return (i >= 0 && i < d.size()) ? d.at(i) : nullptr;   // selalu cek batas
    }
    static void kosongkan(QQmlListProperty<Buku> *p)
    {
        Rak *r = rak(p);
        for (Buku *b : std::as_const(r->m_buku))
            disconnect(b, &QObject::destroyed, r, nullptr);
        r->m_buku.clear();
        emit r->bukuChanged();
    }

    QList<Buku *> m_buku;
};
```

**Bedah kode, kata per kata:**

- `Q_CLASSINFO("DefaultProperty", "buku")` — metadata kelas: anak yang ditulis langsung di dalam `Rak { }` otomatis dimasukkan ke properti `buku` **\[dok\]**.
- `Q_PROPERTY(QQmlListProperty<Buku> buku READ buku NOTIFY bukuChanged FINAL)` — properti bertipe daftar; **tanpa `WRITE`**: penugasan array (`rak.buku = [...]`) tetap bisa karena engine memakai callback `clear` lalu `append`.
- `QQmlListProperty<Buku>(this, this, ...)` — argumen 1: *owner* (objek pemilik properti); argumen 2: `data` (pointer bebas yang diteruskan ke setiap callback, di sini `this`); sisanya empat pointer fungsi.
- `static ... tambah(p, b)` — *append*: dipanggil saat anak ditulis di QML, `push`, atau penugasan array. `p->data` mengembalikan `data` tadi, kita `static_cast` ke `Rak *`.
- `connect(b, &QObject::destroyed, r, [r, b] {...})` — bila `b` dihancurkan di mana pun, keluarkan dari `m_buku`. Pointer `b` di sini hanya dibandingkan, tidak diakses, jadi aman. Tanpa ini daftar akan memegang **pointer menggantung**.
- `hitung(p)` — *count*; mengembalikan `qsizetype` (Qt 6 memakai `qsizetype`, bukan `int`).
- `ambil(p, i)` — *at*; **cek batas** dan kembalikan `nullptr` bila di luar daftar.
- `kosongkan(p)` — *clear*; putuskan sambungan `destroyed` dulu agar tak ada pemanggilan sisa, lalu kosongkan dan beri tahu.
- `std::as_const(...)` — mencegah detach (salinan) tak sengaja saat iterasi `for`.

**Pemakaian di QML:**

```qml
import QtQml
import Lab14

QtObject {
    property Component fabrikBuku: Component { Buku { judul: 'Dinamis' } }
    property Rak rak: Rak { Buku { judul: 'A' } Buku { judul: 'B' } }   // anak masuk ke default property

    Component.onCompleted: {
        console.log(rak.jumlah, rak.buku.length)         // 2 2
        console.log(rak.buku[1].judul)                   // B
        rak.buku.push(fabrikBuku.createObject(rak))      // memanggil tambah()
        rak.buku = [fabrikBuku.createObject(rak, {judul: 'X'})]   // clear lalu append
    }
}
```

**Hasil uji \[uji, Qt 6.4.2\]:**

- `length`, akses indeks, dan `push` bekerja; `length = 0` mengosongkan daftar.
- `pop`, `map`, `indexOf`, `splice`, `Array.from(...)`, dan spread `[...rak.buku]` **tidak tersedia** (`TypeError`). `qmllint` menandai hal itu lebih awal (*Type is a list. You cannot access "pop" from here*). Dokumentasi Qt terbaru memperlakukan `QQmlListProperty` sebagai sequential container, jadi versi lebih baru mungkin mendukung lebih banyak metode array; uji di versi Anda dan, bila ragu, iterasi dengan indeks `for`.
- Menugaskan array tiga elemen memicu `bukuChanged` **4 kali** (1 `clear` + 3 `append`). Bila notifikasi mahal, gabungkan dengan bendera «kotor» dan satu emit di akhir.
- Objek yang di-`destroy()` keluar dari daftar dan `jumlah` turun (berkat pola `destroyed`).
- Overload sederhana `QQmlListProperty<Buku>(this, &m_buku)` bekerja, tetapi **tanpa notifikasi**: setelah penugasan array, `length` berubah menjadi 1 sementara binding ke `rs.buku.length` tetap 2.

```text
 QML                                      QQmlListProperty<Buku>                 C++ (Rak)
 Rak { Buku{} Buku{} }   --append(b)-->   p->data = Rak*   --- tambah(p,b) ----> m_buku.append(b); emit bukuChanged
 rak.buku.length         --count------>                   --- hitung(p) ------> m_buku.size()
 rak.buku[1]             --at(1)------>                   --- ambil(p,1) -----> m_buku.at(1)  (cek batas)
 rak.buku = [a, b, c]    --clear, append x3-->            --- kosongkan, tambah x3
 b.destroy()  (di luar daftar)  ---------------------- destroyed(b) -------> m_buku.removeOne(b); emit
```

**Kepemilikan objek (inti kehati-hatian).** Daftar C++ hanya *menunjuk* ke objek; ia tidak otomatis memilikinya.

| Cara objek lahir | Siapa yang memiliki | Akibat untuk daftar Anda |
| --- | --- | --- |
| Dibuat dengan parent (`createObject(rak, ...)`) | Parent (`rak`) | Hancur bersama parent |
| Dibuat dari JavaScript tanpa parent | JavaScript (GC) | Waktu hancur bergantung GC; pola `destroyed` menjaga daftar tetap valid |
| Dibuat di C++ lalu diberi `QQmlEngine::setObjectOwnership(obj, CppOwnership)` | C++ | Anda yang wajib `delete` |

Karena itu setiap `append` di atas memasang pengaman `destroyed`; alternatifnya menyimpan `QPointer<Buku>` dan membuang yang null.

**`ParentProperty` (opsional) \[dok, belum diuji lokal\].** Mirip `DefaultProperty`, Anda dapat memberi tahu engine properti mana yang menyatakan *induk* dalam hierarki QML dengan `Q_CLASSINFO("ParentProperty", "rak")` di kelas anak; engine mengisinya otomatis.

**Opsi lain untuk logika yang sama:**

| Opsi | Kode kunci | Kapan | Catatan |
| --- | --- | --- | --- |
| `QQmlListProperty` dengan callback | di atas | Perlu notifikasi, validasi, pemilikan | Paling fleksibel |
| Overload `(owner, QList<T*>*)` | `QQmlListProperty<Buku>(this, &m_buku)` | Daftar sederhana | Tanpa notifikasi otomatis **\[uji\]** |
| Overload hanya-baca | `(owner, data, Count, At)` | Daftar tidak boleh diubah QML | Dua callback |
| Overload 8 argumen | tambah `Replace` dan `RemoveLast` | Operasi per-elemen yang efisien | Opsional |
| Properti `QList<Buku*>` | `Q_PROPERTY(QList<Buku*> buku READ buku WRITE setBuku NOTIFY bukuChanged)` | Gaya «ganti seluruhnya» | `push` pada hasil bacaan tidak mengubah properti **\[uji\]**; tulis ulang seluruh array |
| `QVariantList` atau `var` | `Q_PROPERTY(QVariantList ...)` | Data campuran | Tanpa tipe |
| Model `QAbstractListModel` (Modul 10.5) | `ListView { model: ... }` | Data besar atau dinamis yang ditampilkan view | Pilihan tepat untuk tampilan |
| Metode imperatif | `Q_INVOKABLE void tambah(Buku *b)` | API perintah | Tak bisa ditulis deklaratif |

**Praktik terbaik:**

- Selalu cek batas di `at` dan tolak `nullptr` di `append`.
- Tentukan kepemilikan **sebelum** menulis kode: parent, JavaScript, atau C++.
- Pasang `destroyed` (atau `QPointer`) untuk setiap pointer mentah yang disimpan.
- Emit satu notifikasi per perubahan nyata; pertimbangkan penggabungan untuk penugasan massal.
- Untuk data besar yang ditampilkan di view, pakai model, bukan list property.
- Keamanan: QML dapat memasukkan objek apa pun bertipe `T` (termasuk subkelas) ke daftar Anda. Jangan mengasumsikan semua elemen berasal dari kode tepercaya.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Aplikasi crash setelah objek dihancurkan | Daftar memegang pointer menggantung | Pola `destroyed` atau `QPointer` |
| Tampilan tidak berubah saat daftar berubah | Tidak ada `emit bukuChanged()` di callback | Emit di `append` dan `clear` **\[uji\]** |
| `TypeError: ... is not a function` pada `pop`/`map`/`splice` | Wrapper list bukan array penuh di Qt 6.4.2 | Iterasi dengan indeks; periksa dukungan di versi Anda **\[uji\]** |
| `rakDaftar.buku.push(x)` tak berefek | Properti `QList<T*>` dibaca sebagai salinan | Tulis ulang: `rak.buku = rak.buku.concat(x)` **\[uji\]** |
| Anak di `Rak { }` tidak masuk daftar | Lupa `DefaultProperty` | Tambahkan `Q_CLASSINFO("DefaultProperty", ...)` **\[dok\]** |
| Indeks di luar batas | `at` tanpa cek | Kembalikan `nullptr` |

**Referensi:** [QQmlListProperty](https://doc.qt.io/qt-6/qqmllistproperty.html) · [Defining QML Types from C++ — Default dan Parent Property](https://doc.qt.io/qt-6/qtqml-cppintegration-definetypes.html) · [qqmlintegration.h: QML\_SEQUENTIAL\_CONTAINER](https://doc.qt.io/qt-6/qqmlintegration-h.html) · [QQmlEngine::ObjectOwnership](https://doc.qt.io/qt-6/qqmlengine.html)

---

### 14.1.6 `QQmlParserStatus`

*Sabar sampai semuanya siap — itu juga kecepatan.*

**Apa dan mengapa.** Saat mesin membuat objek dari QML ia (1) membuat objeknya, (2) mengisi properti satu per satu, lalu (3) mengevaluasi binding awal. Objek C++ Anda melihat setiap setter dipanggil di tengah proses itu, dalam urutan yang tak bisa diandalkan. `QQmlParserStatus` memberi dua titik pegang: `classBegin()` (objek baru dibuat, belum ada properti terisi) dan `componentComplete()` (semua nilai statis dan binding awal sudah ditetapkan). Pakai untuk menunda kerja yang mahal atau bergantung pada banyak properti sampai **satu kali** di akhir.

**Konsep dan filosofi.** Serah terima kunci rumah: rumah selesai dibangun dulu, baru ditinggali. Fakta yang saya amati **\[uji\]**:

- Urutan: `classBegin` → setter-setter → `componentComplete` → `Component.onCompleted`.
- Urutan setter **bukan** urutan penulisan. Di QML tertulis `lebar: 3; tinggi: 4`, tetapi `setTinggi(4)` dipanggil **sebelum** `setLebar(3)`. Jangan pernah bergantung pada urutan setter.
- Menurut dokumentasi, metode `QQmlParserStatus` hanya dipanggil bila kelas dibuat oleh `QQmlEngine`; objek yang dibuat langsung dari C++ tidak memanggilnya. Karena itu dokumentasi menyarankan **mulai menunda dari `classBegin()`**, bukan dari konstruktor **\[dok\]**.

**Sintaks inti** — `src/sensor.h` (tambahkan ke `SOURCES`):

```cpp
#pragma once
#include <QObject>
#include <QQmlParserStatus>
#include <QtQml/qqmlregistration.h>

class Sensor : public QObject, public QQmlParserStatus
{
    Q_OBJECT
    Q_INTERFACES(QQmlParserStatus)
    QML_ELEMENT
    Q_PROPERTY(int lebar READ lebar WRITE setLebar NOTIFY lebarChanged FINAL)
    Q_PROPERTY(int tinggi READ tinggi WRITE setTinggi NOTIFY tinggiChanged FINAL)
    Q_PROPERTY(int luas READ luas NOTIFY luasChanged FINAL)
public:
    explicit Sensor(QObject *parent = nullptr) : QObject(parent) {}

    void classBegin() override { m_menunda = true; }        // mulai menunda DI SINI, bukan di konstruktor
    void componentComplete() override
    {
        m_menunda = false;
        hitung();                                            // satu kali, setelah semua properti awal terisi
    }

    int lebar() const { return m_lebar; }
    void setLebar(int v) { if (m_lebar == v) return; m_lebar = v; emit lebarChanged(); hitung(); }
    int tinggi() const { return m_tinggi; }
    void setTinggi(int v) { if (m_tinggi == v) return; m_tinggi = v; emit tinggiChanged(); hitung(); }
    int luas() const { return m_luas; }

signals:
    void lebarChanged();
    void tinggiChanged();
    void luasChanged();

private:
    void hitung()
    {
        if (m_menunda) return;                               // sedang dibuat engine: tunda
        const int baru = m_lebar * m_tinggi;
        if (baru == m_luas) return;
        m_luas = baru;
        emit luasChanged();
    }
    int m_lebar = 0, m_tinggi = 0, m_luas = 0;
    bool m_menunda = false;
};
```

**Bedah kode, kata per kata:**

- `class Sensor : public QObject, public QQmlParserStatus` — pewarisan ganda; `QObject` harus basis **pertama** (aturan moc), antarmuka di belakangnya.
- `Q_INTERFACES(QQmlParserStatus)` — mendaftarkan antarmuka ke meta-objek agar mesin dapat meng-`qobject_cast` kelas ini ke `QQmlParserStatus`; tanpanya `classBegin`/`componentComplete` tak dipanggil.
- `classBegin()` — dipanggil segera setelah objek dibuat, **sebelum** properti apa pun diisi. Kita mengangkat bendera `m_menunda`.
- `componentComplete()` — dipanggil setelah semua nilai statis dan binding awal ditetapkan. Bendera diturunkan, lalu `hitung()` berjalan **sekali**.
- Setter — tetap menyimpan nilai dan memberi signal (data selalu benar), tetapi pekerjaan turunan (`hitung()`) menahan diri selama `m_menunda`.
- `hitung()` — pekerjaan yang bergantung pada beberapa properti; menunda mencegah penghitungan berulang dan **keadaan setengah jadi** (lebar sudah terisi, tinggi belum).
- Bendera mulai `false`: objek yang dibuat langsung dari C++ (`Sensor s; s.setLebar(3); s.setTinggi(4);`) langsung menghitung dan `luas` menjadi 12 **\[uji\]**. Bila bendera diawali `true` di konstruktor, objek C++ tak akan pernah menghitung.

**Pemakaian di QML:**

```qml
import QtQml
import Lab14

QtObject {
    property Sensor sensor: Sensor { id: sen; lebar: 3; tinggi: 4 }
    Component.onCompleted: console.log(sen.luas)     // 12
}
```

Log yang saya rekam dengan versi berinstrumen **\[uji\]**: `classBegin, setTinggi(4), setLebar(3), componentComplete, hitung()->12, Component.onCompleted`. Tambahkan `qInfo()` di tiap metode untuk melihat urutan di sistem Anda.

```text
 waktu --->
 engine : [buat objek] > classBegin() > setTinggi(4) > setLebar(3) > [binding awal] > componentComplete() > Component.onCompleted
 Sensor :               m_menunda=true   hitung() ditahan  hitung() ditahan                m_menunda=false; hitung() sekali
 (urutan setter tidak dijamin sama dengan urutan penulisan di QML)
```

**Opsi lain untuk logika yang sama:**

| Opsi | Contoh | Kapan | Catatan |
| --- | --- | --- | --- |
| `QQmlParserStatus` | seperti di atas | Tipe C++ non-Item butuh inisialisasi lengkap | Hanya dipanggil bila dibuat oleh engine **\[dok\]** |
| Override `QQuickItem::componentComplete()` | `void componentComplete() override { QQuickItem::componentComplete(); ... }` | Item visual kustom (Modul 14.2) | `QQuickItem` sudah mengimplementasikan antarmuka; panggil versi dasar lebih dulu |
| `Component.onCompleted` di QML | `Component.onCompleted: init()` | Logika boleh berada di sisi QML | Tempatnya di QML, bukan C++ |
| Metode eksplisit | `Q_INVOKABLE void init()` | Kontrol penuh oleh pemakai | Pemakai bisa lupa memanggil |
| Antrian event loop | `QMetaObject::invokeMethod(this, &Sensor::hitung, Qt::QueuedConnection)` | Menggabungkan banyak perubahan jadi satu | Berjalan setelah event loop, bukan tepat di `componentComplete` |
| Bindable dan grup pembaruan (14.1.7) | properti turunan otomatis | Nilai turunan murni | Sebagian kasus tak butuh parser status sama sekali |

**Praktik terbaik:**

- Mulai menunda di `classBegin()`, selesaikan di `componentComplete()` **\[dok\]**.
- Tetap simpan nilai di setter; tunda hanya kerja turunan.
- Jangan mengandalkan urutan setter **\[uji\]**.
- Jangan melakukan I/O berat yang memblokir di `componentComplete()`; jadwalkan secara asinkron agar UI tidak tertahan.
- Keamanan: jangan membuka berkas atau jaringan di `componentComplete()` hanya berdasarkan properti dari QML yang tak tepercaya; validasi dulu.
- Untuk `QQuickItem` panggil `QQuickItem::componentComplete()` lebih dulu.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| `componentComplete()` tak pernah terpanggil | Lupa `Q_INTERFACES`, atau `QObject` bukan basis pertama, atau objek dibuat langsung dari C++ | Tambahkan `Q_INTERFACES`; untuk objek C++ panggil inisialisasi sendiri **\[dok\]** |
| Objek buatan C++ tak pernah menghitung | Bendera tunda diawali `true` | Awali `false`, ubah di `classBegin()` **\[uji\]** |
| Hasil berbeda bergantung urutan penulisan properti | Urutan setter tak dijamin | Tunda ke `componentComplete()` **\[uji\]** |
| Penghitungan berulang saat start | Setiap setter memicu kerja berat | Pola menunda di atas |
| Item kustom kehilangan perilaku dasar | Override tanpa memanggil `QQuickItem::componentComplete()` | Panggil versi dasar lebih dulu |

**Referensi:** [QQmlParserStatus](https://doc.qt.io/qt-6/qqmlparserstatus.html) · [Defining QML Types from C++ — Receiving Notifications for Object Initialization](https://doc.qt.io/qt-6/qtqml-cppintegration-definetypes.html) · [QQuickItem](https://doc.qt.io/qt-6/qquickitem.html)

---

### 14.1.7 Properti bindable (`QProperty` dan keluarganya)

*Biarkan perubahan mengalir sendiri; Anda cukup mendefinisikan hubungannya.*

**Apa dan mengapa.** Qt 6 membawa sistem *property binding* ke C++: seperti sel spreadsheet, `b = a * 2` menjadi hubungan yang hidup. Keluarganya:

| Kelas atau makro | Peran |
| --- | --- |
| `QProperty<T>` | Properti mandiri (tidak harus di dalam `QObject`) |
| `Q_OBJECT_BINDABLE_PROPERTY` (`QObjectBindableProperty`) | Properti bindable di dalam `QObject`; terhubung ke signal `NOTIFY` |
| `Q_OBJECT_COMPUTED_PROPERTY` (`QObjectComputedProperty`) | Properti **terhitung** (tidak menyimpan nilai), baca-saja |
| `QBindable<T>` | Antarmuka terhapus-tipe yang dikembalikan fungsi `BINDABLE`; dipakai mesin QML untuk memasang binding |
| `Qt::beginPropertyUpdateGroup()` / `QScopedPropertyUpdateGroup` | Mengelompokkan perubahan agar pengamat hanya melihat keadaan akhir |

**Konsep dan filosofi.** Tiga gagasan: **nilai**, **binding** (ekspresi yang menghitung nilai dan dipantau dependensinya), dan **pengamat** (notifier). Aturan yang sama dengan QML: **menulis nilai langsung menghapus binding** milik properti itu.

Fakta penting dari dokumentasi **\[dok\]**:

- Setiap jalur kode di setter harus menulis ke objek properti, meskipun nilainya tidak berubah. Alasannya: penulisan itulah yang melepas binding lama secara konsisten.
- Dependensi hanya terlacak untuk properti **bindable**. Membaca properti biasa di dalam binding **tidak** memicu pembaruan dan **tanpa peringatan**.
- Sistem ini tidak thread-safe.
- Binding tidak boleh membaca properti yang sedang ia ikat (membentuk siklus).

Fakta yang saya amati **\[uji, Qt 6.4.2\]** pada `QProperty` mandiri:

- `setBinding` mengevaluasi ekspresi segera. Saat dependensi berubah, binding **dievaluasi ulang segera** (jumlah evaluasi naik dari 1 ke 2 sebelum nilainya dibaca), bukan ditunda.
- `onValueChanged` terpanggil sekali per perubahan nilai.
- Hasil `onValueChanged`/`subscribe` **harus disimpan**; bila dibuang, sambungan langsung terputus dan kompiler memberi peringatan `nodiscard`.
- Menugaskan nilai menghapus binding: `hasBinding()` berubah dari `true` ke `false`.
- Grup pembaruan: mengubah dua dependensi tanpa grup memicu **2** notifikasi; di dalam grup hanya **1**, dan pengamat hanya melihat nilai akhir. `QScopedPropertyUpdateGroup` baru ada sejak Qt 6.6; sebelumnya pakai `Qt::beginPropertyUpdateGroup()`/`endPropertyUpdateGroup()` (sejak 6.2) **\[dok\]**.
- Siklus dependensi (p1 bergantung p2, p2 bergantung p1) tidak memunculkan peringatan pada `QProperty` polos; hasilnya bilangan tak bermakna (3 pada uji saya).

**Bagian A — `QProperty` mandiri (tanpa QObject):**

```cpp
#include <QProperty>
#include <QDebug>

QProperty<int> a{1};
QProperty<int> b;
b.setBinding([&] { return a * 2; });            // b = a * 2
a = 5;                                           // b otomatis menjadi 10

auto h = b.onValueChanged([] { qInfo() << "b berubah"; });   // SIMPAN h, jangan dibuang
a = 6;                                           // mencetak: b berubah

Qt::beginPropertyUpdateGroup();                  // Qt 6.2+; Qt 6.6+: QScopedPropertyUpdateGroup g;
a = 100;
Qt::endPropertyUpdateGroup();                    // pengamat dipanggil sekali, melihat nilai akhir
```

**Bedah kode, kata per kata:** `QProperty<int> a{1}` — properti bertipe `int` bernilai awal 1. `b.setBinding([&] { return a * 2; })` — pasang ekspresi; membaca `a` di dalamnya mendaftarkan dependensi (konversi implisit memanggil `value()`). `a = 5` — menulis nilai; semua binding yang bergantung pada `a` dievaluasi ulang. `onValueChanged(f)` — daftarkan fungsi yang dipanggil tiap nilai berubah dan **kembalikan objek penyambung**; objek itulah yang memutus sambungan saat dihancurkan. `Qt::beginPropertyUpdateGroup()`/`endPropertyUpdateGroup()` — buka dan tutup grup; selama grup terbuka, notifikasi ditahan sampai semua nilai terbarui.

**Bagian B — bindable di dalam `QObject`** (kode dari kurikulum, dikembangkan). `src/penghitung.h` (tambahkan ke `SOURCES`):

```cpp
#pragma once
#include <QObject>
#include <QProperty>
#include <QBindable>
#include <QtQml/qqmlregistration.h>

class Penghitung : public QObject
{
    Q_OBJECT
    QML_ELEMENT
    Q_PROPERTY(int nilai READ nilai WRITE setNilai NOTIFY nilaiChanged BINDABLE bindableNilai FINAL)
    Q_PROPERTY(int langkah READ langkah WRITE setLangkah NOTIFY langkahChanged BINDABLE bindableLangkah FINAL)
    Q_PROPERTY(int ganda READ ganda NOTIFY gandaChanged BINDABLE bindableGanda FINAL)
    Q_PROPERTY(int kuadrat READ kuadrat NOTIFY kuadratChanged BINDABLE bindableKuadrat FINAL)

public:
    explicit Penghitung(QObject *parent = nullptr) : QObject(parent)
    {
        // turunan: binding internal, tanpa setter publik
        m_ganda.setBinding([this] { return m_nilai.value() * 2; });
        // terhitung: Qt tak tahu kapan dependensinya berubah, jadi kita memberi tahu
        connect(this, &Penghitung::nilaiChanged, this, [this] {
            m_kuadrat.notify();
            emit kuadratChanged();
        });
    }

    int nilai() const { return m_nilai; }
    void setNilai(int v) { m_nilai = v; }                       // selalu menulis; tanpa emit manual
    QBindable<int> bindableNilai() { return &m_nilai; }

    int langkah() const { return m_langkah; }
    void setLangkah(int v) { m_langkah = v; }
    QBindable<int> bindableLangkah() { return &m_langkah; }

    int ganda() const { return m_ganda; }
    QBindable<int> bindableGanda() { return &m_ganda; }

    int kuadrat() const { return m_kuadrat; }
    QBindable<int> bindableKuadrat() const { return &m_kuadrat; }

    Q_INVOKABLE void tambah() { m_nilai = m_nilai + m_langkah; }

signals:
    void nilaiChanged();
    void langkahChanged();
    void gandaChanged();
    void kuadratChanged();

private:
    int hitungKuadrat() const { return m_nilai * m_nilai; }

    Q_OBJECT_BINDABLE_PROPERTY(Penghitung, int, m_nilai, &Penghitung::nilaiChanged)
    Q_OBJECT_BINDABLE_PROPERTY_WITH_ARGS(Penghitung, int, m_langkah, 1, &Penghitung::langkahChanged)
    Q_OBJECT_BINDABLE_PROPERTY(Penghitung, int, m_ganda, &Penghitung::gandaChanged)
    Q_OBJECT_COMPUTED_PROPERTY(Penghitung, int, m_kuadrat, &Penghitung::hitungKuadrat)
};
```

**Bedah kode, kata per kata:**

- `#include <QProperty>` membawa `QProperty` dan makro `Q_OBJECT_*_PROPERTY`; `<QBindable>` membawa `QBindable<T>`.
- `Q_PROPERTY(... BINDABLE bindableNilai ...)` — `BINDABLE` menyebut fungsi yang mengembalikan `QBindable`, pintu bagi mesin QML dan sistem binding untuk memasang binding pada properti ini.
- `int nilai() const { return m_nilai; }` — konversi implisit memanggil `value()`; pembacaan inilah yang **mendaftarkan dependensi** bila terjadi di dalam sebuah binding.
- `void setNilai(int v) { m_nilai = v; }` — selalu menulis; menghapus binding lama; bila nilai berubah, `nilaiChanged` dipancarkan **otomatis** oleh makro. Jangan menambah `emit` manual, atau signal terpancar dua kali.
- `QBindable<int> bindableNilai() { return &m_nilai; }` — membungkus `m_nilai` sebagai `QBindable`.
- `Q_OBJECT_BINDABLE_PROPERTY(Penghitung, int, m_nilai, &Penghitung::nilaiChanged)` — deklarasi anggota: kelas pemilik, tipe, nama, dan pointer ke signal yang dipancarkan saat nilai berubah.
- `Q_OBJECT_BINDABLE_PROPERTY_WITH_ARGS(..., m_langkah, 1, ...)` — sama, dengan nilai awal `1`.
- `m_ganda.setBinding([this] { return m_nilai.value() * 2; })` — properti **turunan**: nilainya dihitung ekspresi dan dilacak; tak ada setter publik, jadi bagi QML ia baca-saja. `gandaChanged` terpancar otomatis **\[uji\]**.
- `Q_OBJECT_COMPUTED_PROPERTY(Penghitung, int, m_kuadrat, &Penghitung::hitungKuadrat)` — properti **terhitung**: tidak menyimpan apa pun; tiap pembacaan memanggil `hitungKuadrat()`. Karena Qt tak tahu kapan `m_nilai` memengaruhinya, kita memanggil `m_kuadrat.notify()` (memberi tahu binding dan pengamat) **dan** `emit kuadratChanged()`; makro ini tidak memancarkan signal sendiri **\[uji\]**.
- `tambah()` — `m_nilai = m_nilai + m_langkah;` membaca dua properti lalu menulis satu.

**Pemakaian di QML:**

```qml
import QtQml
import Lab14

QtObject {
    property Penghitung a: Penghitung { nilai: 5 }
    property Penghitung b: Penghitung { nilai: a.nilai + 1 }   // binding QML antar properti bindable C++
    property int gandaTerikat: a.ganda

    Component.onCompleted: {
        a.nilai = 6            // a.ganda = 12, a.kuadrat = 36, b.nilai = 7
        a.tambah()             // nilai += langkah (1): a.nilai = 7, b.nilai = 8
        b.nilai = 500          // penugasan memutus binding QML milik b
        a.nilai = 30           // b tetap 500
    }
}
```

**\[uji\]** Semua komentar di atas terbukti: `ganda` dan `kuadrat` ikut berubah, `langkah` bernilai awal 1, binding QML `a.nilai + 1` bekerja, dan `b.nilai = 500` memutus binding itu.

```text
 nilai --------> ganda       binding C++ internal   : otomatis, signal otomatis
   |
   +-----------> kuadrat     computed               : Anda memanggil notify() dan emit
 a.nilai -----> b.nilai      binding QML (a.nilai + 1)
 b.nilai = 500  -->  memutus binding di atas (seperti di QML)
```

**Matriks NOTIFY dan BINDABLE bagi binding QML \[uji\]:**

| Properti | `NOTIFY`? | `BINDABLE`? | Binding QML ikut berubah? |
| --- | --- | --- | --- |
| `polos` | tidak | tidak | **Tidak**; muncul peringatan `QQmlExpression: Expression ... depends on non-NOTIFYable properties: UjiNotify::polos` |
| `denganNotify` | ya | tidak | Ya |
| `hanyaBindable` | tidak | ya | Ya |

Jadi salah satunya sudah cukup bagi QML. Tetap sediakan **keduanya**: `NOTIFY` dibutuhkan konsumen berbasis signal (`connect`, `Connections`, `onXChanged`).

**Opsi lain untuk logika yang sama:**

| Opsi | Kode kunci | Kapan | Catatan |
| --- | --- | --- | --- |
| Cara klasik | `void setNilai(int v) { if (m_nilai == v) return; m_nilai = v; emit nilaiChanged(); }` | Proyek sederhana atau kompatibel Qt 5 | Dependensi tak terlacak otomatis; Anda wajib `emit` |
| `QProperty<T>` mandiri | `QProperty<int> a;` | Kelas non-`QObject` | Tanpa signal; pakai `onValueChanged` atau `subscribe` |
| `Q_OBJECT_BINDABLE_PROPERTY` | seperti di atas | Standar untuk properti `QObject` | Signal otomatis; terintegrasi dengan QML **\[uji\]** |
| Binding internal pada bindable | `m_ganda.setBinding(...)` | Turunan sederhana | Otomatis dan signal otomatis **\[uji\]** |
| `Q_OBJECT_COMPUTED_PROPERTY` | `... &Penghitung::hitungKuadrat` | Turunan murni tanpa penyimpanan | `notify()` dan `emit` manual **\[uji\]** |
| Turunan di QML | `readonly property int ganda: nilai * 2` | Cukup di sisi QML | Tak tersedia bagi kode C++ |
| Grup pembaruan | `Qt::beginPropertyUpdateGroup()` atau `QScopedPropertyUpdateGroup` | Ubah beberapa properti sekaligus | Satu notifikasi **\[uji\]** |

**Praktik terbaik:**

- Getter dan setter sesederhana mungkin; setter **selalu** menulis ke properti **\[dok\]**.
- Jangan `emit` manual untuk `Q_OBJECT_BINDABLE_PROPERTY`; makro sudah melakukannya.
- Jaga lambda binding tetap murni (tanpa efek samping) dan jangan membaca properti yang sedang diikat.
- Hanya properti bindable yang terlacak di dalam binding **\[dok\]**; bila perlu membaca properti biasa, bungkus menjadi bindable atau hubungkan lewat signal.
- Bungkus perubahan beruntun dalam grup pembaruan agar pengamat tidak melihat keadaan setengah jadi.
- Keamanan dan memori: lambda binding yang menangkap pointer atau referensi ke objek lain bisa menggantung bila objek itu mati. Tangkap `this` saja, atau gunakan `QPointer`. Sistem ini tidak thread-safe **\[dok\]**.
- Selalu sediakan `NOTIFY` selain `BINDABLE` (lihat matriks di atas).

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| `onValueChanged` tak pernah terpanggil | Hasilnya tidak disimpan sehingga langsung terputus | `auto h = x.onValueChanged(...)`; simpan selama dibutuhkan **\[uji\]** |
| Binding QML tidak terpicu | Properti tanpa `NOTIFY` **dan** tanpa `BINDABLE` | Tambahkan salah satunya, idealnya keduanya **\[uji\]** |
| Signal terpancar dua kali | `emit` manual padahal makro sudah memancarkan | Hapus `emit` manual |
| `onKuadratChanged` tak pernah jalan | `Q_OBJECT_COMPUTED_PROPERTY` tak memancarkan signal | `notify()` dan `emit` manual **\[uji\]** |
| Binding C++ hilang setelah `setNilai` | Penugasan menghapus binding | Memang begitu aturannya; pasang ulang binding bila perlu |
| Nilai aneh tanpa pesan galat | Siklus dependensi | Putuskan siklus **\[uji\]** |
| `QScopedPropertyUpdateGroup` tak dikenal | Qt lebih lama dari 6.6 | Pakai `Qt::beginPropertyUpdateGroup()` dan `endPropertyUpdateGroup()` **\[uji\]** |
| Binding tak menanggapi perubahan | Membaca properti non-bindable di dalam binding | Jadikan bindable atau hubungkan lewat signal **\[dok\]** |

**Referensi:** [Qt Bindable Properties](https://doc.qt.io/qt-6/bindableproperties.html) · [QProperty](https://doc.qt.io/qt-6/qproperty.html) · [QObjectBindableProperty](https://doc.qt.io/qt-6/qobjectbindableproperty.html) · [QObjectComputedProperty](https://doc.qt.io/qt-6/qobjectcomputedproperty.html) · [QBindable](https://doc.qt.io/qt-6/qbindable.html) · [The Property System](https://doc.qt.io/qt-6/properties.html) · [Contoh: Bindable Properties](https://doc.qt.io/qt-6/qtcore-bindableproperties-example.html)

---

### 14.1.8 Property value source *(TAMBAHAN, opsional)*

*Kekuatan terbesar sering bersembunyi di sintaks yang jarang disentuh.*

**Apa dan mengapa.** Sintaks `Tipe on properti { }` di QML (mis. `NumberAnimation on x { ... }`, Modul 6.2) memasang sebuah objek sebagai **sumber nilai**: objek itulah yang terus menulis nilai ke properti target. Di C++ Anda bisa membuat sumber nilai sendiri dengan `QQmlPropertyValueSource`. Pihak ketiga **belum** dapat mendaftarkan *interceptor* penulisan (seperti `Behavior`) **\[dok\]**. Pakai untuk sumber yang menggerakkan properti: denyut, jam, sensor. Bagian ini opsional karena jarang dibutuhkan, tetapi ia menjelaskan cara kerja animasi bawaan Qt.

**Sintaks inti** — `src/denyut.h` (tambahkan ke `SOURCES`):

```cpp
#pragma once
#include <QObject>
#include <QTimer>
#include <QQmlProperty>
#include <QQmlPropertyValueSource>
#include <QtQml/qqmlregistration.h>

class Denyut : public QObject, public QQmlPropertyValueSource
{
    Q_OBJECT
    Q_INTERFACES(QQmlPropertyValueSource)
    QML_ELEMENT
    Q_PROPERTY(int selang READ selang WRITE setSelang NOTIFY selangChanged FINAL)
public:
    explicit Denyut(QObject *parent = nullptr) : QObject(parent)
    {
        m_timer.setInterval(m_selang);
        connect(&m_timer, &QTimer::timeout, this, &Denyut::ketuk);
    }
    void setTarget(const QQmlProperty &p) override { m_target = p; m_timer.start(); }

    int selang() const { return m_selang; }
    void setSelang(int ms)
    {
        if (ms <= 0 || ms == m_selang) return;               // validasi: selang harus positif
        m_selang = ms;
        m_timer.setInterval(ms);
        emit selangChanged();
    }

signals:
    void selangChanged();

private slots:
    void ketuk() { if (m_target.isValid()) m_target.write(m_target.read().toInt() + 1); }

private:
    QQmlProperty m_target;
    QTimer m_timer;
    int m_selang = 10;
};
```

**Bedah kode, kata per kata:** `Q_INTERFACES(QQmlPropertyValueSource)` — daftarkan antarmuka. `setTarget(const QQmlProperty &p)` — engine memanggilnya dengan properti yang menjadi target (di bawah: `nilai`); kita simpan dan mulai timer. `QQmlProperty` — pembungkus properti QML dengan `read()`, `write()`, dan `isValid()`. `ketuk()` — tiap tik membaca nilai target lalu menulis nilai + 1. Validasi `selang > 0` mencegah timer berhenti atau berputar liar.

Di QML:

```qml
Penghitung { Denyut on nilai { selang: 5 } }     // Denyut menjadi sumber nilai bagi properti nilai
```

**\[uji\]** Pada `Penghitung` yang diberi `Denyut on nilai`, nilainya terus bertambah (sekitar 60 setelah ±300 ms dengan `selang: 5`; angka pastinya bergantung waktu).

**Opsi lain untuk logika yang sama:**

| Opsi | Contoh | Catatan |
| --- | --- | --- |
| `Timer` di QML | `Timer { running: true; repeat: true; interval: 5; onTriggered: p.nilai++ }` | Cukup di QML; tidak dapat dipakai ulang dengan sintaks `on` |
| Animasi bawaan | `NumberAnimation on nilai { ... }` | Bila yang dibutuhkan memang animasi |
| Timer di C++ plus properti bindable | `QTimer` dalam kelas sendiri | Logika di dalam kelas, tanpa objek terpisah |
| `Connections` | `Connections { target: sumber; onNilaiBaru: p.nilai = ... }` | Bila sumbernya berupa signal |

**Praktik terbaik dan keamanan:** periksa tipe properti target sebelum menulis (sumber nilai dapat dipasang pada properti apa pun); hentikan timer bila `isValid()` salah; beri batas bawah pada selang agar event loop tidak dibanjiri; validasi setiap nilai yang ditulis.

**Kesalahan umum:** lupa `Q_INTERFACES(QQmlPropertyValueSource)` (engine tak mengenali kelas sebagai sumber nilai); menulis ke target tanpa memeriksa `isValid()`; mencoba mendaftarkan interceptor penulisan sendiri (belum publik **\[dok\]**).

**Referensi:** [Defining QML Types from C++ — Property Value Sources](https://doc.qt.io/qt-6/qtqml-cppintegration-definetypes.html) · [QQmlProperty](https://doc.qt.io/qt-6/qqmlproperty.html)

---

### 14.1.9 Peta keputusan tipe kustom *(TAMBAHAN)*

*Memilih alat yang tepat adalah separuh keahlian.*

**Apa dan mengapa.** Bagian ini merangkum seluruh modul menjadi satu alur keputusan. Ia dipakai lagi di Modul 14.6 (menambah fitur pada proyek asing) dan 14.7 (peta keputusan modul Qt).

```text
 Apa yang ingin Anda tambahkan ke QML?
 |
 +-- Data kecil, maknanya ada pada ISI, disalin, tanpa signal? ----------> VALUE TYPE      Q_GADGET + QML_VALUE_TYPE   [14.1.1]
 |
 +-- Pilihan terbatas yang bernama? --------------------------------------> ENUM            Q_ENUM / Q_FLAG / Q_ENUM_NS [14.1.2]
 |
 +-- Metadata atau perilaku per objek, ditempel ke objek LAIN? ----------> ATTACHED        QML_ATTACHED                [14.1.3]
 |
 +-- Tipe milik pihak lain yang tak boleh diubah?
 |      +-- cukup dipakai apa adanya ------------------------------------> FOREIGN         QML_FOREIGN                 [14.1.4]
 |      +-- perlu tambahan properti atau metode -------------------------> FOREIGN+EXTENDED (bukan tipe Qt!)               [14.1.4]
 |
 +-- Kumpulan anak atau elemen milik sebuah objek? ----------------------> LIST PROPERTY   QQmlListProperty             [14.1.5]
 |      +-- datanya besar dan ditampilkan di view? ----------------------> MODEL           QAbstractListModel (Modul 10.5)
 |
 +-- Harus menunggu semua properti awal terisi? -------------------------> PARSER STATUS   QQmlParserStatus            [14.1.6]
 |
 +-- Nilai turunan yang harus ikut berubah otomatis? --------------------> BINDABLE        QProperty / BINDABLE        [14.1.7]
 |
 +-- Objek yang menggerakkan properti lain (Tipe on properti)? ----------> VALUE SOURCE    QQmlPropertyValueSource     [14.1.8]
 |
 +-- Punya identitas, signal, dan daur hidup sendiri? -------------------> OBJECT TYPE     QObject + QML_ELEMENT       [Modul 10.3]
```

**Risiko dan pertahanan tiap jenis** (kebiasaan seorang insinyur keamanan: setiap yang diekspos adalah permukaan serangan):

| Jenis | Risiko utama | Pertahanan |
| --- | --- | --- |
| Value type | Perilaku referensi di JS; nilai aneh (`NaN`) lewat `MEMBER` | Tulis ulang seluruh nilai; validasi di setter pemilik |
| Enum | QML dapat menulis angka bebas | `QMetaEnum::valueToKey` di setter |
| Attached | Dapat ditempel siapa saja ke objek apa saja | Validasi di setter; jangan simpan data sensitif |
| Foreign dan extended | Seluruh API pustaka terbuka ke QML | Audit `Q_PROPERTY`, `Q_INVOKABLE`, dan slot sebelum mendaftar |
| List property | Pointer menggantung; kepemilikan tak jelas | `destroyed` atau `QPointer`; cek batas; tolak `nullptr` |
| Parser status | Efek samping saat inisialisasi dari input tak tepercaya | Tunda, lalu validasi sebelum bertindak |
| Bindable | Siklus, lambda menggantung, akses lintas thread | Binding murni, `QPointer`, satu thread |
| Value source | Menulis ke properti target apa pun | Periksa tipe target dan `isValid()`; batasi frekuensi |

---

## Penutup Modul 14.1

### Terminologi esensial

| Istilah | Arti singkat |
| --- | --- |
| Value type | Tipe nilai: disalin, tanpa identitas dan signal; di QML berhuruf kecil (`titik`) |
| Gadget (`Q_GADGET`) | Kelas ber-meta-objek yang bukan `QObject`; dasar value type |
| Object type | Tipe berbasis `QObject`: punya identitas, signal, parent |
| Meta-objek | Tabel deskripsi kelas (properti, metode, enum) buatan moc yang dibaca mesin QML |
| `qmltyperegistrar` | Alat build yang membuat registrasi tipe dan `.qmltypes` dari makro `QML_*` |
| `QML_ELEMENT`, `QML_NAMED_ELEMENT` | Menjadikan kelas tipe QML, dengan nama kelas atau nama eksplisit |
| `QML_VALUE_TYPE(nama)` | Mendaftarkan gadget sebagai value type bernama huruf kecil |
| Grouped property | Sintaks sub-properti seperti `posisi.x: 3` |
| Semantik referensi | Di JS, value type hasil bacaan tetap terikat pada properti asalnya |
| `Q_ENUM`, `Q_ENUM_NS`, `Q_FLAG` | Mendaftarkan enum (dalam kelas, dalam namespace) atau himpunan bit |
| Scoped, unscoped enum | Akses `Tipe.Enum.Nilai` dan `Tipe.Nilai` |
| Attaching type | Tipe yang namanya dipakai untuk menempel (`Tag`) |
| Attached object type | Kelas yang menyimpan data per objek (`TagAttached`) |
| Attachee | Objek yang ditempeli |
| `QML_ATTACHED(T)` | Menyatakan tipe ini menempelkan objek `T` |
| Foreign type (`QML_FOREIGN`) | Kelas milik pihak lain yang didaftarkan lewat struct pembungkus |
| Extended type (`QML_EXTENDED`) | Tipe yang anggotanya digabung dengan kelas ekstensi |
| Extension object | `QObject` ekstensi; dibuat malas dengan objek yang diperluas sebagai parent |
| `QQmlListProperty<T>` | Properti daftar objek yang dikelola lewat callback append, count, at, clear |
| Default property | Properti penerima anak yang ditulis langsung di dalam `{ }` |
| Callback | Fungsi yang Anda serahkan agar dipanggil pihak lain pada saat tertentu |
| `QQmlParserStatus` | Antarmuka notifikasi `classBegin()` dan `componentComplete()` |
| Binding | Ekspresi yang dihitung ulang saat dependensinya berubah |
| Bindable property | Properti `BINDABLE` yang dapat memasang dan dipasangi binding |
| `QProperty<T>` | Properti bindable mandiri |
| `QBindable<T>` | Antarmuka terhapus-tipe untuk properti bindable |
| Computed property | Properti yang dihitung setiap dibaca; Anda yang memanggil `notify()` |
| Property update group | Kelompok perubahan dengan notifikasi ditunda sampai selesai |
| Property value source | Objek yang menulis nilai ke properti target (`Tipe on properti`) |
| `FINAL`, `NOTIFY`, `MEMBER`, `BINDABLE` | Atribut `Q_PROPERTY`: tak di-override, signal perubahan, variabel anggota langsung, pintu ke binding |
| Permukaan serangan | Semua yang dapat disentuh pihak luar; di sini, API yang diekspos ke QML |

### Latihan 15 menit (dari kurikulum)

**Tugas.** Tambahkan `Penghitung` ke modul Anda dan ikat nilainya ke `Text` di QML.

1. Salin `src/penghitung.h` dan daftarkan di `SOURCES`.
2. Ganti isi `Main.qml` dengan kode di bawah (kode ini saya jalankan; pada satu panggilan `tambah()` dengan `langkah: 2` hasilnya `nilai=2 ganda=4 kuadrat=4` **\[uji\]**):

```qml
import QtQuick
import Lab14

Window {
    width: 320; height: 120; visible: true; title: 'Penghitung'

    Penghitung { id: hitung; langkah: 2 }

    Column {
        anchors.centerIn: parent
        spacing: 8
        Text { text: 'nilai: ' + hitung.nilai + '   ganda: ' + hitung.ganda }
        Text { text: 'kuadrat: ' + hitung.kuadrat }
        Rectangle {
            width: 120; height: 28; color: 'steelblue'
            MouseArea { anchors.fill: parent; onClicked: hitung.tambah() }
        }
    }
}
```

3. Bangun dan jalankan: `cmake --build build && ./build/lab14`. Klik persegi biru: `nilai` bertambah 2 dan `ganda`/`kuadrat` ikut berubah tanpa satu pun `connect` buatan Anda.
4. Verifikasi: `cmake --build build --target lab14_qmllint` tidak boleh memberi peringatan baru.

**Tantangan opsional:**

- (Qt ≥ 6.5) Tambahkan `QML_STRUCTURED_VALUE` ke `Titik` lalu isi dengan `({x: 1, y: 2})`.
- Tulis `Pemindai::totalPrioritas(QQuickItem *root)` yang menjumlahkan prioritas semua anak memakai `Tag::dari(anak)`.
- Ubah `Rak` agar menolak `append` ke-11 dan tulis ujinya dengan Qt Quick Test (Modul 12.3).

### Cek pemahaman, dengan jawaban

1. **Apa kelebihan `QProperty` dibanding properti biasa dengan `emit` manual?** Dependensi terlacak otomatis sehingga nilai turunan ikut berubah tanpa `connect`; signal dipancarkan otomatis (tak ada yang lupa atau ganda); binding C++ dan QML saling terhubung (penugasan memutus binding, seperti di QML); grup pembaruan membuat pengamat hanya melihat keadaan akhir. Harganya: disiplin setter, tidak thread-safe, dan siklus dependensi harus Anda jaga sendiri.
2. **Mengapa nama value type harus berhuruf kecil?** Di QML huruf besar menandai object type atau namespace; value type diberi huruf kecil. Nama berhuruf besar menghasilkan peringatan registrasi **\[uji\]**, dan karena itu enum milik value type diekspos lewat namespace berhuruf besar.
3. **Mengapa `var s = kapal.posisi; s.x = 99` mengubah `kapal.posisi.x`?** Di JavaScript value type diperlakukan sebagai referensi ke properti asalnya **\[uji, dok\]**. Tulis ulang seluruh nilai atau baca ulang properti setelah efek samping.
4. **Kapan memilih `QQmlParserStatus` dan bukan sekadar setter?** Saat kerja turunan bergantung pada beberapa properti awal atau mahal: urutan setter tak dijamin **\[uji\]**, jadi tunda sejak `classBegin()` dan selesaikan sekali di `componentComplete()`.
5. **Apa akibatnya bila `qmlAttachedProperties` tidak memberi parent pada objek attached?** Objek bocor, karena tak ada yang menghancurkannya saat attachee mati **\[dok\]**.
6. **Mengapa `QML_EXTENDED` tidak dipakai untuk tipe milik Qt?** Dokumentasi menyatakan memperluas tipe Qt sendiri tidak didukung; ekstensi hanya untuk tipe yang Anda kendalikan tanpa modifikasi langsung **\[dok\]**.
7. **Mengapa setter enum harus memeriksa `valueToKey`?** Karena QML dapat menulis angka sembarang ke properti enum **\[uji\]**.

### Jembatan ke modul berikutnya

- **14.2:** `QQuickItem` kustom memakai `QML_ELEMENT`, properti bindable, dan `componentComplete()` dari 14.1.6.
- **14.3:** plugin modul QML mendaftarkan tipe-tipe ini ke aplikasi lewat modul terpisah.
- **14.4:** API pustaka UI memakai attached untuk tema, enum untuk varian, dan properti wajib.
- **14.6:** extended dan foreign adalah alat «operasi sekecil mungkin» pada proyek asing.

### Catatan versi

| Fitur | Versi minimum | Sumber |
| --- | --- | --- |
| `QML_STRUCTURED_VALUE`, `QML_CONSTRUCTIBLE_VALUE` | Qt 6.5 | **\[dok\]** |
| `QQmlApplicationEngine::loadFromModule` | Qt 6.5 | **\[dok\]** |
| `Qt::beginPropertyUpdateGroup()` dan `endPropertyUpdateGroup()` | Qt 6.2 | **\[dok\]** |
| `QScopedPropertyUpdateGroup` | Qt 6.6 | **\[dok\]** |
| `Qt.enumStringToValue()` dan kawan-kawan | Tercantum di dokumentasi Qt 6.10 ke atas | **\[dok\]** |
| Semua contoh lainnya | Diuji di Qt 6.4.2 | **\[uji\]** |

### Referensi utama modul

[Defining QML Types from C++](https://doc.qt.io/qt-6/qtqml-cppintegration-definetypes.html) · [qqmlintegration.h](https://doc.qt.io/qt-6/qqmlintegration-h.html) · [QML Value Types](https://doc.qt.io/qt-6/qtqml-typesystem-valuetypes.html) · [QML Enumerations](https://doc.qt.io/qt-6/qtqml-typesystem-enumerations.html) · [QQmlListProperty](https://doc.qt.io/qt-6/qqmllistproperty.html) · [QQmlParserStatus](https://doc.qt.io/qt-6/qqmlparserstatus.html) · [Qt Bindable Properties](https://doc.qt.io/qt-6/bindableproperties.html) · [qmllint](https://doc.qt.io/qt-6/qtqml-tooling-qmllint.html)

---

*Anda baru saja menambah kosakata baru ke bahasa QML. Teruslah berevolusi.*

**Status:** Modul 14.1 selesai. Modul berikutnya: **Modul 14.2 — QQuickItem Kustom dan Scene Graph**.

---

## Modul 14.2 — QQuickItem Kustom dan Scene Graph

**Cara verifikasi modul ini.** Selain kompilasi dan skrip uji seperti 14.1, kali ini item visual benar-benar **dirender** dan pikselnya diperiksa: Qt 6.4.2 dengan backend RHI OpenGL (Mesa llvmpipe) di bawah Xvfb, plus backend *basic loop* dan *software* sebagai pembanding. Label sama: **\[uji\]**, **\[dok\]** (dokumentasi Qt 6.12), **\[belum diuji lokal\]**.

### Daftar isi modul

1. **14.2.0** Lab: menguji item visual tanpa layar *(TAMBAHAN)*
2. **14.2.1** Subclass `QQuickItem` — kerangka, flag, hook (`componentComplete`, `itemChange`, `geometryChange`), ukuran implisit
3. **14.2.2** `QQuickPaintedItem` dan batasannya
4. **14.2.3** `updatePaintNode` dan node (`QSGGeometryNode`, material) — lingkaran dari triangle strip, jebakan `DrawTriangleFan`
5. **14.2.4** Properti dan `update()` — dirty flag, penggabungan pembaruan, `updatePolish`
6. **14.2.5** Aturan thread render — apa berjalan di thread mana
7. **14.2.6** Input pada item kustom — hit-test, mouse, hover, keyboard
8. **14.2.7** Peta keputusan item visual *(TAMBAHAN)*
9. **Penutup**: terminologi, latihan, cek pemahaman, referensi

### Audit singkat sebelum memulai

| # | Lokasi | Temuan | Tindakan |
| --- | --- | --- | --- |
| 1 | Contoh minimal | Kode `Lingkaran` benar dan tergambar **\[uji\]**, tetapi pena bawaan `QPainter` menggambar garis tepi hitam: piksel tepi atas bernilai `#233e56` (gelap) pada versi kurikulum, `#4a84b5` pada versi `setPen(Qt::NoPen)` | Dipakai, dengan `setPen(Qt::NoPen)` agar tanpa tepi |
| 2 | Kesalahan umum 1 | Kalimat «mengakses objek GUI dari `updatePaintNode` selain di fase sinkronisasi» ambigu. Dokumentasi: `updatePaintNode` justru **aman** membaca state item karena GUI thread terblokir; yang berbahaya adalah membuat `QObject`, memancarkan signal, atau memulai timer di sana (afinitas thread render), serta menyentuh item dari callback render lain **\[dok\]** | Usulan rumusan di daftar pembaruan di bawah |
| 3 | Daftar isi | Belum ada: `DrawTriangleFan` **tidak didukung** di Qt 6 **\[dok, uji\]**, `updatePolish`/`releaseResources`, `contains()` untuk hit-test, dan keterbatasan backend software **\[uji\]** | Ditambahkan ke subbagian terkait dan sebagai **TAMBAHAN** |
| 4 | 14.2.3 «material» | Material kustom (shader `.qsb`) adalah bahan Modul 11.3; di sini hanya material bawaan (`QSGFlatColorMaterial`, `QSGVertexColorMaterial`) | Rujukan silang, tanpa mengulang 11.3 |

### Pembaruan daftar kurikulum Modul 14.2 (TAMBAHAN)

Butir 14.2.1–14.2.6 tetap. Yang ditambahkan: **14.2.0** (lab uji tanpa layar) dan **14.2.7** (peta keputusan), serta isi tambahan di dalam 14.2.1–14.2.6 (hook `itemChange`, `updatePolish`, `contains()`, `DrawTriangleFan`, backend software). Usulan rumusan *Kesalahan umum* pertama: «membuat `QObject`, memancarkan signal, atau memulai timer di `updatePaintNode`/`paint()` (berafinitas thread render); menyentuh item dari callback thread render lain (mis. `QSGNode::preprocess`)».

```text
14.2.0 Lab: uji tanpa layar (baru) · 14.2.1 Subclass QQuickItem (flag, hook, ukuran implisit) · 14.2.2 QQuickPaintedItem dan batasannya · 14.2.3 updatePaintNode dan node (QSGGeometryNode, material; DrawTriangleFan tak didukung) · 14.2.4 Properti, update(), updatePolish · 14.2.5 Aturan thread render · 14.2.6 Input pada item kustom (contains, hover, keyboard) · 14.2.7 Peta keputusan item visual (baru)
```

### Deskripsi konkret dan peran dalam kurikulum

Modul ini mengajarkan cara membuat **item visual sendiri** di C++: dari `QQuickPaintedItem` yang mudah, sampai menyusun node scene graph langsung lewat `updatePaintNode`. Modul 11.1 sampai 11.3 menjelaskan *bagaimana* scene graph dan render loop bekerja; di sini Anda **menulis kode yang berdiri di atasnya**. Hasilnya dipakai di 14.3 (plugin berisi item kustom), 14.4 (pustaka UI), dan dibaca ulang di 14.5 (membaca implementasi `Rectangle`).

### Konsep kunci dan filosofi

`QQuickPaintedItem` adalah melukis dengan kuas di kanvas lalu menempelkan kanvas itu ke panggung: mudah, tetapi dua langkah (rasterisasi, lalu unggah). `updatePaintNode` adalah menyusun properti panggung langsung: lebih rumit, tetapi paling efisien. **Item adalah sutradara, node adalah panggung**: scene graph bersifat *retained* (tersimpan antar frame), jadi item hanya perlu memberi instruksi **ketika ada yang berubah**, dan hanya pada satu titik temu: fase sinkronisasi.

```text
 GUI thread                                   Render thread
 ----------                                   -------------
 item.update() ---- event ------------------> mulai frame
 updatePolish()                               minta GUI thread berhenti sebentar
 [GUI DIBLOKIR] =========== sinkronisasi ==> updatePaintNode()  <-- satu-satunya titik temu
 [GUI dilepas] <==============================  state item disalin ke node
 proses event, animasi                        preprocess() -> render -> swap buffer
```

Ketiga prinsip modul 14.1 tetap berlaku di sini. Satu tambahan khas insinyur keamanan dan performa: **jangan percaya bahwa kode Anda berjalan di thread GUI**. Dokumentasi menyuruh menulis kode seolah-olah render loop-nya *threaded*, bahkan ketika yang dipakai *basic* **\[dok\]**.

### Hubungan dengan modul lain

| Arah | Modul | Hubungan |
| --- | --- | --- |
| Prasyarat | 11.1, 11.2 | Render loop, fase sinkronisasi, backend RHI dan renderer software |
| Prasyarat | 11.3 | Shader dan material kustom (`.qsb`); di sini hanya material bawaan |
| Prasyarat | 10.2, 10.3 | `Q_PROPERTY`, `QML_ELEMENT` |
| Prasyarat | 14.1 | Properti dengan `NOTIFY`, `componentComplete()`, properti bindable |
| Pendukung | 11.4, 12.3 | Profiling dan Qt Quick Test |
| Penerus | 14.3 | Plugin yang membawa item kustom |
| Penerus | 14.4 | Komponen pustaka UI berbasis item kustom |
| Penerus | 14.5 | Membaca implementasi `Rectangle` sampai node scene graph |

---

### 14.2.0 Lab: menguji item visual tanpa layar *(TAMBAHAN)*

**Apa dan mengapa.** Item visual hanya terbukti benar bila **terlihat benar**. Kita memakai Xvfb (layar maya) dan Mesa llvmpipe (OpenGL perangkat lunak) agar bisa merender, menangkap jendela, memeriksa piksel, dan mengirim klik, semuanya dari terminal dan CI.

**Persiapan di Arch Linux:**

```bash
sudo pacman -S --needed xorg-server-xvfb mesa
pacman -Ql xorg-server-xvfb | rg 'bin/'      # pastikan xvfb-run ada di sistem Anda
```

Tambahkan `Qt6::Test` di CMake (`find_package(Qt6 6.5 REQUIRED COMPONENTS Quick Test)` dan `target_link_libraries(lab14 PRIVATE Qt6::Quick Qt6::Test)`). Di `main.cpp`, sebelum membuat engine, sisipkan pintu masuk uji:

```cpp
int jalankanUji142(QGuiApplication &app);            // didefinisikan di uji142.cpp
// ... di dalam main(), setelah QGuiApplication dibuat:
if (qEnvironmentVariableIsSet("LAB_TEST142"))
    return jalankanUji142(app);
```

Kerangka fungsi uji (`uji142.cpp`):

```cpp
QQuickView view;
view.setSource(QUrl(QStringLiteral("qrc:/Lab14/Uji142.qml")));   // atau loadFromModule via QML
view.resize(400, 300);
view.show();
QTest::qWaitForWindowExposed(&view);
QTest::qWait(400);                                   // beri waktu beberapa frame

QImage img = view.grabWindow();                      // tangkap isi jendela
bool ok = img.pixelColor(300, 60) == QColor("tomato");       // periksa piksel
QTest::mouseClick(&view, Qt::LeftButton, Qt::NoModifier, QPoint(180, 180));   // simulasi klik
QTest::keyClick(&view, Qt::Key_Space);               // simulasi keyboard
```

**Bedah kode:** `QQuickView` — jendela yang menampung scene QML. `qWaitForWindowExposed` — tunggu jendela benar-benar tampil. `qWait(400)` — biarkan beberapa frame selesai (render thread berjalan asinkron). `grabWindow()` — mengambil gambar jendela sebagai `QImage`. `pixelColor(x, y)` — warna satu piksel. `QTest::mouseClick`/`keyClick` — mengirim event input ke jendela.

**Menjalankan** (variabel lingkungan mengubah backend tanpa mengubah kode):

```bash
xvfb-run -a -s "-screen 0 800x600x24" env QT_QPA_PLATFORM=xcb LIBGL_ALWAYS_SOFTWARE=1 QSG_INFO=1 LAB_TEST142=1 ./build/lab14
# variasi pembanding:
#   ... QSG_RENDER_LOOP=basic ...        render loop satu thread
#   ... QT_QUICK_BACKEND=software ...    adaptasi scene graph software
```

| Variabel | Fungsi |
| --- | --- |
| `QT_QPA_PLATFORM=xcb` | Pakai X11 (di sini Xvfb) agar ada konteks OpenGL |
| `LIBGL_ALWAYS_SOFTWARE=1` | Paksa Mesa llvmpipe |
| `QSG_INFO=1` | Cetak backend RHI dan render loop yang dipakai |
| `QSG_RENDER_LOOP=basic` atau `threaded` | Paksa render loop |
| `QT_QUICK_BACKEND=software` | Pakai adaptasi scene graph software |

**\[uji\]** Dengan `QSG_INFO=1` saya melihat `Using QRhi with backend OpenGL` dan `threaded render loop` di sandbox. Dokumentasi menyebut pilihan loop bawaan bergantung platform dan driver, jadi selalu cek log di mesin Anda **\[dok\]**.

**Kesalahan umum:** menguji tanpa memberi waktu frame (`qWait`) sehingga yang tertangkap masih kosong; mengira hasil di backend software berlaku untuk RHI (lihat 14.2.3); lupa bahwa `grabWindow()` mengembalikan piksel perangkat, bukan piksel logis, pada layar ber-DPI tinggi.

**Referensi:** [Qt Quick Scene Graph](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html) · [Scene Graph Adaptations](https://doc.qt.io/qt-6/qtquick-visualcanvas-adaptations.html) · [QQuickWindow](https://doc.qt.io/qt-6/qquickwindow.html)

---

### 14.2.1 Subclass `QQuickItem`

*Semua yang tampil di Qt Quick berawal dari satu kelas. Kenali akarnya.*

**Apa dan mengapa.** `QQuickItem` adalah basis semua tipe visual Qt Quick (`Item`, `Rectangle`, `Image`, dan seterusnya). Anda membuat subclass untuk dua keperluan: (1) item yang **berperilaku** tanpa menggambar (hit-test, input, tata letak), dan (2) item yang **menggambar**, lewat node scene graph (14.2.3) atau `QPainter` (14.2.2). Subclass minimal hanyalah konstruktor ditambah `QML_ELEMENT`; sisanya adalah *hook* opsional.

**Konsep dan filosofi.** Item adalah sutradara: ia tidak menggambar sendiri, ia memberi instruksi kepada panggung (scene graph). Karena itu item yang tidak punya isi visual tidak perlu menyalakan `ItemHasContents`, dan item seperti itu lebih murah.

Flag item **\[dok\]**:

| Flag | Arti |
| --- | --- |
| `ItemHasContents` | Item punya isi visual dan harus dirender scene graph (wajib untuk item berbasis node) |
| `ItemClipsChildrenToShape` | Anak dipotong sesuai batas item |
| `ItemAcceptsInputMethod` | Mendukung input method (mis. teks CJK) |
| `ItemIsFocusScope` | Item adalah focus scope |
| `ItemAcceptsDrops` | Menerima drag and drop |
| `ItemIsViewport`, `ItemObservesViewport` | Mendefinisikan atau mengamati viewport anak |

Hook yang paling sering dipakai:

| Hook | Kapan dipanggil | Catatan |
| --- | --- | --- |
| Konstruktor | Objek dibuat | Atur flag, ukuran implisit, penerimaan input |
| `componentComplete()` | Semua properti awal terisi (lihat 14.1.6) | Panggil basis lebih dulu **\[uji\]** |
| `itemChange(perubahan, data)` | Window, visibilitas, parent, dan lain-lain berubah | Panggil basis lebih dulu **\[uji\]** |
| `geometryChange(baru, lama)` | `x`, `y`, `width`, `height` berubah | Sejak Qt 6.0; **wajib** memanggil basis **\[dok\]** |
| `updatePolish()` | Di GUI thread, sebelum sinkronisasi, setelah `polish()` dipanggil | Tata letak akhir **\[dok\]** |
| `updatePaintNode()` | Fase sinkronisasi | Lihat 14.2.3 |
| `releaseResources()` | Item keluar dari scene, atau scene graph diinvalidasi | Lepaskan sumber GPU di luar node **\[dok\]** |
| `contains(titik)` | Hit-test | Lihat 14.2.6 |

**Sintaks inti** — kerangka hook dari `src/tombol_bulat.h` (bagian input ada di 14.2.6; berkasnya satu kelas yang sama):

```cpp
#pragma once
#include <QQuickItem>
#include <QStringList>
#include <QtQml/qqmlregistration.h>

class TombolBulat : public QQuickItem
{
    Q_OBJECT
    QML_ELEMENT
public:
    explicit TombolBulat(QQuickItem *parent = nullptr) : QQuickItem(parent)
    {
        setImplicitSize(48, 48);                 // ukuran bila QML tidak menetapkan width/height
        // setFlag(ItemHasContents, true);       // HANYA bila item menggambar sesuatu (14.2.3)
    }
    QStringList riwayat() const { return m_riwayat; }     // alat bantu belajar

protected:
    void componentComplete() override
    {
        QQuickItem::componentComplete();         // selalu panggil basis lebih dulu
        m_riwayat << QStringLiteral("componentComplete");
    }
    void itemChange(ItemChange perubahan, const ItemChangeData &data) override
    {
        QQuickItem::itemChange(perubahan, data); // selalu panggil basis
        if (perubahan == ItemSceneChange)
            m_riwayat << (data.window ? QStringLiteral("ItemSceneChange: masuk window")
                                      : QStringLiteral("ItemSceneChange: keluar window"));
        else if (perubahan == ItemVisibleHasChanged)
            m_riwayat << (data.boolValue ? QStringLiteral("visible=true")
                                         : QStringLiteral("visible=false"));
    }

private:
    QStringList m_riwayat;
};
```

**Bedah kode, kata per kata:**

- `QQuickItem(parent)` — `parent` di sini adalah **parent visual** (`QQuickItem *`), berbeda dari parent `QObject`. Di QML properti `parent` adalah parent visual.
- `setImplicitSize(48, 48)` — ukuran yang dipakai bila QML tidak menetapkan `width`/`height` **\[uji\]**.
- `setFlag(ItemHasContents, true)` — dikomentari: item ini tidak menggambar, jadi flag tidak perlu.
- `QQuickItem::componentComplete()` — basis menyelesaikan inisialisasi internal (mis. anchor dan state), sehingga harus dipanggil.
- `ItemChange perubahan, const ItemChangeData &data` — jenis perubahan dan datanya (`data.window`, `data.boolValue`, `data.item`, `data.realValue`).
- `ItemSceneChange` — item masuk atau keluar dari sebuah window; `ItemVisibleHasChanged` — visibilitas berubah.

**\[uji\]** Urutan yang terekam: `componentComplete`, `ItemSceneChange: masuk window`, lalu setelah `setVisible(false)` dan `setVisible(true)`: `visible=false`, `visible=true`. Instans tanpa `width`/`height` bernilai 48 × 48.

Hook geometri (dipakai penuh di 14.2.3):

```cpp
void geometryChange(const QRectF &baru, const QRectF &lama) override
{
    QQuickItem::geometryChange(baru, lama);      // WAJIB memanggil basis [dok]
    if (baru.size() != lama.size()) {
        // ukuran berubah: tandai data turunan (mis. geometri) sebagai kotor, lalu update()
    }
}
```

**Opsi lain untuk logika yang sama:**

| Opsi | Contoh | Kapan | Catatan |
| --- | --- | --- | --- |
| Komposisi QML murni | `Item { Rectangle {...} MouseArea {...} }` | Hampir semua kontrol biasa | Tanpa C++; mulai dari sini |
| Subclass `QQuickItem` | Kelas ini | Hit-test kustom, perilaku yang tak muat di QML | Anda mengelola hook sendiri |
| `QQuickPaintedItem` (14.2.2) | `paint(QPainter *)` | Porting gambar dari QPainter | Dua langkah render |
| Item berbasis node (14.2.3) | `updatePaintNode` | Performa terbaik | Kode lebih panjang |

**Praktik terbaik:**

- Nyalakan `ItemHasContents` **hanya** bila item menggambar.
- Panggil basis di semua hook yang Anda override.
- Jangan membaca `width()`/`height()` di konstruktor; nilainya belum ada. Pakai `componentComplete()` atau `geometryChange()`.
- Mulailah dari komposisi QML; turun ke C++ bila ada alasan terukur.
- Keamanan: area klik harus sama dengan yang terlihat. Area klik tak terlihat yang menutupi kontrol lain adalah celah *UI redressing*; samakan `contains()` dengan bentuk visual.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Anchor, state, atau tata letak aneh | Lupa memanggil basis di hook | Panggil `QQuickItem::...` pertama |
| `update()` tak berefek | Item tanpa `ItemHasContents`; build debug Qt mencetak peringatan *Update called for a item without content* | `setFlag(ItemHasContents)` **\[dok\]** |
| `width()` bernilai 0 di konstruktor | Nilai belum diisi QML | Pakai `componentComplete()` atau `geometryChange()` |
| Bingung antara `parent` visual dan `QObject` | Dua hierarki berbeda | `setParentItem()` untuk visual, `setParent()` untuk kepemilikan |

**Referensi:** [QQuickItem](https://doc.qt.io/qt-6/qquickitem.html) · [QQuickItem::updatePolish](https://doc.qt.io/qt-6/qquickitem.html#updatePolish) · [Visual Parent](https://doc.qt.io/qt-6/qtquick-visualcanvas-visualparent.html) · [Defining QML Types from C++](https://doc.qt.io/qt-6/qtqml-cppintegration-definetypes.html)

---

### 14.2.2 `QQuickPaintedItem` dan batasannya

*Kemudahan hari ini boleh dipakai, asal tahu harganya.*

**Apa dan mengapa.** `QQuickPaintedItem` memungkinkan memakai API `QPainter` di Qt Quick. Qt menaruh sebuah persegi bertekstur di scene graph, `QPainter` menggambar ke tekstur itu, dan Anda hanya menulis `paint()` **\[dok\]**. Cocok untuk porting kode `QPainter`, ikon, atau grafik kecil yang jarang berubah.

**Konsep dan filosofi.** Kuas dan kanvas: rasterisasi oleh CPU, lalu hasilnya diunggah ke GPU sebagai tekstur. Dokumentasi memperingatkan: *menggunakan API scene graph langsung selalu jauh lebih cepat* **\[dok\]**. Gambaran biayanya: item 1920 × 1080 berarti sekitar 8,3 MB piksel (dengan asumsi 4 byte per piksel) yang harus dirasterisasi dan diunggah **setiap kali** isinya berubah.

**Sintaks inti** — `src/lingkaran.h`. Versi kurikulum (`LingkaranAsli`) berjalan, tetapi menggambar tepi hitam. Versi yang dikembangkan memenuhi latihan kurikulum (properti `warna` dengan `NOTIFY` dan `update()`):

```cpp
#pragma once
#include <QQuickPaintedItem>
#include <QPainter>
#include <QColor>
#include <QtQml/qqmlregistration.h>

class Lingkaran : public QQuickPaintedItem
{
    Q_OBJECT
    QML_ELEMENT
    Q_PROPERTY(QColor warna READ warna WRITE setWarna NOTIFY warnaChanged FINAL)
public:
    explicit Lingkaran(QQuickItem *parent = nullptr) : QQuickPaintedItem(parent)
    {
        setAntialiasing(true);                    // antialiasing pada tekstur item
    }

    QColor warna() const { return m_warna; }
    void setWarna(const QColor &c)
    {
        if (m_warna == c)
            return;
        m_warna = c;
        emit warnaChanged();
        update();                                 // minta paint() dipanggil lagi
    }

    void paint(QPainter *painter) override
    {
        painter->setRenderHint(QPainter::Antialiasing);
        painter->setPen(Qt::NoPen);               // tanpa garis tepi
        painter->setBrush(m_warna);
        painter->drawEllipse(boundingRect());
    }

signals:
    void warnaChanged();

private:
    QColor m_warna = QColor(70, 130, 180);
};
```

**Bedah kode, kata per kata:**

- `QQuickPaintedItem` — turunan `QQuickItem` yang menyediakan tekstur untuk `QPainter`; satu-satunya fungsi virtual murninya adalah `paint()` **\[dok\]**.
- `setAntialiasing(true)` — menyalakan antialiasing pada item; dokumentasi menyebutnya cara mengaktifkan hasil halus **\[dok\]**.
- `Q_PROPERTY(QColor warna ... NOTIFY warnaChanged FINAL)` — properti warna yang dapat diikat di QML.
- `update()` — menjadwalkan `paint()` ulang; **tanpa ini gambar tidak berubah**.
- `paint(QPainter *painter)` — area lukis adalah 0,0 sampai `width()`,`height()`; dipanggil setelah item diisi `fillColor` **\[dok\]**.
- `setRenderHint(QPainter::Antialiasing)` — tepi halus untuk gambar vektor.
- `setPen(Qt::NoPen)` — pena bawaan `QPainter` berwarna hitam dan menggambar tepi; `NoPen` menghilangkannya.
- `setBrush(m_warna)` — pengisi bentuk. `drawEllipse(boundingRect())` — elips yang memenuhi persegi item (lingkaran bila item persegi).

Di QML:

```qml
Lingkaran { id: bulat; width: 100; height: 100; warna: 'steelblue' }
// bulat.warna = 'tomato'  ->  setWarna()  ->  update()  ->  paint() satu kali
```

**Hasil uji \[uji, Qt 6.4.2, RHI OpenGL\]:**

- Pusat lingkaran bernilai `steelblue`; sudut kotak (di luar lingkaran) putih.
- Piksel tepi atas: versi kurikulum `#233e56` (gelap karena pena hitam), versi `NoPen` `#4a84b5`.
- Satu perubahan warna memicu **satu** panggilan `paint()`; seratus kali `update()` beruntun juga hanya **satu** `paint()` (penggabungan).
- Di backend *software* item ini tetap tergambar benar.
- Di loop *threaded*, `paint()` berjalan di **thread render**, bukan thread GUI (lihat 14.2.5).

**Batasan `QQuickPaintedItem`:**

| Batasan | Penjelasan | Sumber |
| --- | --- | --- |
| Dua langkah | Rasterisasi, lalu unggah tekstur | **\[dok\]** |
| Biaya sebanding luas item | Item besar yang sering berubah mahal | **\[dok\]** |
| Render target | `Image` (bawaan, `QImage`); `FramebufferObject` baru berefek mulai Qt 6.9 dan hanya untuk OpenGL, sebelumnya diabaikan | **\[dok\]** |
| Thread | `paint()` dipanggil di thread render saat GUI terblokir; hati-hati membuat `QObject`, memancarkan signal, memulai timer | **\[dok, uji\]** |
| Ukuran tekstur | Ukuran item × devicePixelRatio, atau `textureSize` bila diatur | **\[dok\]** |
| Area pembaruan | `update(const QRect &)` untuk area tertentu | **\[dok\]** |

**Opsi lain untuk logika yang sama («gambar lingkaran berwarna»):**

| Opsi | Kode kunci | Kapan | Catatan |
| --- | --- | --- | --- |
| `Rectangle` bundar | `Rectangle { radius: width / 2; color: 'steelblue' }` | **Hampir selalu cukup** untuk lingkaran biasa | Memakai node bawaan Qt yang sudah dioptimalkan |
| `Shape` dan `ShapePath` | Modul Qt Quick Shapes | Jalur vektor, kurva | Tanpa C++ |
| `Canvas` | API mirip canvas HTML5 di JavaScript | Gambar prosedural di QML | Lebih lambat; tak ramah C++ |
| `QQuickPaintedItem` | Bagian ini | Porting `QPainter` | Biaya dua langkah |
| Item berbasis node | 14.2.3 | Performa dan kontrol penuh | Kode lebih panjang |
| `ShaderEffect` | Efek per piksel di QML | Efek visual | Lihat Modul 11.3 |

**Praktik terbaik:**

- Pakai `setPen(Qt::NoPen)` dan `setAntialiasing(true)` bila tidak menginginkan tepi bawaan dan ingin hasil halus.
- Panggil `update()` **hanya** saat nilai benar-benar berubah (bandingkan dulu di setter).
- Simpan sumber gambar mahal (`QPainterPath`, `QPixmap`) di item dan hanya **membacanya** di `paint()`.
- Jangan melakukan I/O, alokasi besar, atau membuat `QObject` di `paint()`.
- Hindari untuk item besar yang beranimasi; pindah ke node (14.2.3).

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Tepi hitam yang tak diinginkan | Pena bawaan `QPainter` | `setPen(Qt::NoPen)` **\[uji\]** |
| Gambar tak berubah saat properti berubah | Lupa `update()` | Panggil di setter |
| Gambar buram di layar HiDPI | Ukuran tekstur tak sesuai | Atur `textureSize` atau `contentsScale` **\[dok\]** |
| Lambat pada item besar | Unggah tekstur penuh setiap perubahan | Perkecil area, `update(QRect)`, atau pindah ke node |
| Perilaku aneh dari objek dibuat di `paint()` | Afinitas thread render | Jangan membuat `QObject`, signal, timer di sana **\[dok\]** |

**Referensi:** [QQuickPaintedItem](https://doc.qt.io/qt-6/qquickpainteditem.html) · [Qt Quick Scene Graph — Custom Items using QPainter](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html) · [QPainter](https://doc.qt.io/qt-6/qpainter.html) · [ShaderEffect](https://doc.qt.io/qt-6/qml-qtquick-shadereffect.html)

---

### 14.2.3 `updatePaintNode` dan node (`QSGGeometryNode`, material)

*Kendali penuh datang bersama tanggung jawab penuh. Itulah kekuatannya.*

**Apa dan mengapa.** `updatePaintNode` adalah titik tempat item menyusun node scene graph secara langsung. Node **tidak punya kode menggambar** dan tidak ada fungsi `paint()` virtual di dalamnya; node hanya data yang dibaca renderer **\[dok\]**. Dengan `QSGGeometryNode` Anda menentukan **geometri** (titik-titik bentuk) dan **material** (cara mengisi bentuk itu). Pakai untuk performa tertinggi, bentuk khusus (grafik, mesh), dan isi yang sering berubah.

**Konsep dan filosofi.** Anda menyusun *properti panggung*, renderer yang memainkannya. Scene graph bersifat *retained*: node bertahan antar frame, dan pada panggilan berikutnya Anda menerima node lama (`oldNode`) untuk diperbarui, bukan dibuat ulang. Aturan emas dari dokumentasi: **hanya gunakan kelas berawalan `QSG` di dalam `updatePaintNode`** **\[dok\]**. Item harus menyalakan `ItemHasContents` **\[dok\]**.

```text
 QQuickWindow
   +-- (akar scene graph)
         +-- node transform/opacity milik Qt untuk item Anda        (disederhanakan)
               +-- QSGGeometryNode        <-- node yang Anda kembalikan
                     +-- QSGGeometry              titik-titik (x, y)          [OwnsGeometry]
                     +-- QSGFlatColorMaterial     warna rata                  [OwnsMaterial]
```

Ide bentuk lingkaran: tumpukan **irisan horizontal**. Tiap irisan punya dua titik (kiri dan kanan); `DrawTriangleStrip` menyambung irisan berurutan menjadi pita segitiga, sehingga hanya perlu 2 × (N+1) titik dan tanpa buffer indeks:

```text
 irisan 0:         *            v0 = v1 (puncak)
                  / \
 irisan 1:       *---*          v2 (kiri)  v3 (kanan)
                /  |  \
 irisan 2:     *---+---*        v4         v5          segitiga strip: (v0 v1 v2) (v1 v2 v3) (v2 v3 v4) ...
               ...  sampai irisan N (dasar)
```

**Sintaks inti** — `src/lingkaran_geo.h` (tambahkan ke `SOURCES`):

```cpp
#pragma once
#include <QQuickItem>
#include <QSGGeometryNode>
#include <QSGGeometry>
#include <QSGFlatColorMaterial>
#include <QColor>
#include <cmath>
#include <QtQml/qqmlregistration.h>

class LingkaranGeo : public QQuickItem
{
    Q_OBJECT
    QML_ELEMENT
    Q_PROPERTY(QColor warna READ warna WRITE setWarna NOTIFY warnaChanged FINAL)
    Q_PROPERTY(int segmen READ segmen WRITE setSegmen NOTIFY segmenChanged FINAL)

public:
    explicit LingkaranGeo(QQuickItem *parent = nullptr) : QQuickItem(parent)
    {
        setFlag(ItemHasContents, true);               // WAJIB untuk item berbasis node
    }

    QColor warna() const { return m_warna; }
    void setWarna(const QColor &c)
    {
        if (m_warna == c) return;
        m_warna = c;
        m_warnaKotor = true;
        emit warnaChanged();
        update();
    }
    int segmen() const { return m_segmen; }
    void setSegmen(int n)
    {
        n = qBound(8, n, 256);                        // validasi: batasi beban dari QML
        if (m_segmen == n) return;
        m_segmen = n;
        m_geometriKotor = true;
        emit segmenChanged();
        update();
    }

signals:
    void warnaChanged();
    void segmenChanged();

protected:
    void geometryChange(const QRectF &baru, const QRectF &lama) override
    {
        QQuickItem::geometryChange(baru, lama);
        if (baru.size() != lama.size()) {
            m_geometriKotor = true;
            update();
        }
    }

    QSGNode *updatePaintNode(QSGNode *lama, UpdatePaintNodeData *) override
    {
        auto *node = static_cast<QSGGeometryNode *>(lama);
        if (!node) {                                  // panggilan pertama, atau node sudah dibuang
            node = new QSGGeometryNode;
            auto *geo = new QSGGeometry(QSGGeometry::defaultAttributes_Point2D(), 0);
            geo->setDrawingMode(QSGGeometry::DrawTriangleStrip);   // DrawTriangleFan tidak didukung di Qt 6
            node->setGeometry(geo);
            node->setFlag(QSGNode::OwnsGeometry);
            node->setMaterial(new QSGFlatColorMaterial);
            node->setFlag(QSGNode::OwnsMaterial);
            m_geometriKotor = m_warnaKotor = true;    // node baru: isi semuanya
        }
        if (m_geometriKotor) {
            isiGeometri(node->geometry());
            node->markDirty(QSGNode::DirtyGeometry);
            m_geometriKotor = false;
        }
        if (m_warnaKotor) {
            static_cast<QSGFlatColorMaterial *>(node->material())->setColor(m_warna);
            node->markDirty(QSGNode::DirtyMaterial);
            m_warnaKotor = false;
        }
        return node;
    }

private:
    void isiGeometri(QSGGeometry *geo) const
    {
        const int baris = m_segmen + 1;               // jumlah irisan horizontal
        geo->allocate(2 * baris);                     // 2 titik (kiri, kanan) per irisan
        QSGGeometry::Point2D *v = geo->vertexDataAsPoint2D();
        const qreal cx = width() / 2, cy = height() / 2;
        const qreal rx = width() / 2, ry = height() / 2;
        for (int k = 0; k < baris; ++k) {
            const qreal fi = M_PI * k / m_segmen;     // 0 sampai pi, dari atas ke bawah
            const qreal y = cy - ry * std::cos(fi);
            const qreal w = rx * std::sin(fi);
            v[2 * k].set(cx - w, y);
            v[2 * k + 1].set(cx + w, y);
        }
    }

    QColor m_warna = QColor(255, 99, 71);
    int m_segmen = 48;
    bool m_geometriKotor = true;
    bool m_warnaKotor = true;
};
```

**Bedah kode, kata per kata:**

- `setFlag(ItemHasContents, true)` — memberi tahu scene graph bahwa item ini punya isi; **tanpa ini `updatePaintNode` tidak pernah dipanggil**.
- `m_warnaKotor`, `m_geometriKotor` — penanda «bagian mana yang berubah». Ditulis di setter (GUI thread) dan dibaca di `updatePaintNode` (saat GUI terblokir), sehingga tidak butuh kunci.
- `qBound(8, n, 256)` — membatasi jumlah segmen; properti dari QML tak boleh memicu alokasi sembarang besar.
- `geometryChange(baru, lama)` — ukuran berubah berarti geometri harus dibangun ulang. Basis dipanggil dulu.
- `QSGNode *updatePaintNode(QSGNode *lama, UpdatePaintNodeData *)` — `lama` adalah node dari panggilan sebelumnya, atau `nullptr`. Nilai kembalian adalah akar subtree Anda.
- `static_cast<QSGGeometryNode *>(lama)` — aman karena kitalah yang membuat node itu.
- `new QSGGeometryNode` — node yang memegang geometri dan material.
- `new QSGGeometry(QSGGeometry::defaultAttributes_Point2D(), 0)` — geometri dengan atribut bawaan *titik 2D* (x dan y), awalnya 0 titik.
- `setDrawingMode(QSGGeometry::DrawTriangleStrip)` — cara titik dirangkai menjadi segitiga (pita).
- `node->setGeometry(geo)` dan `setFlag(QSGNode::OwnsGeometry)` — pasang geometri dan serahkan kepemilikan ke node; tanpa flag, memori bocor atau Anda yang harus menghapus. Hal yang sama untuk `setMaterial` dan `OwnsMaterial` **\[dok\]**.
- `QSGFlatColorMaterial` — material bawaan berwarna rata; warna lewat `setColor`.
- `geo->allocate(2 * baris)` — mengatur ulang jumlah titik; data titik lama tidak valid setelahnya.
- `vertexDataAsPoint2D()` — pointer ke larik `QSGGeometry::Point2D`; `.set(x, y)` mengisi satu titik.
- `markDirty(QSGNode::DirtyGeometry)` / `DirtyMaterial` — memberi tahu renderer bahwa geometri atau material berubah.
- `std::cos`, `std::sin` — titik pada kurva lingkaran (elips bila item tidak persegi).

**Pemakaian di QML:**

```qml
LingkaranGeo { width: 100; height: 100; warna: 'tomato'; segmen: 48 }
```

**Hasil uji \[uji, Qt 6.4.2, RHI OpenGL threaded\]:**

- Piksel pusat bernilai `#ff6347` (tomato) persis; sudut kotak putih.
- Tanpa `ItemHasContents` (kelas `TanpaFlag`): `updatePaintNode` dipanggil **0 kali** dan tidak ada yang tergambar.
- Satu perubahan warna: 1 panggilan `updatePaintNode` dan warna di layar menjadi hijau. Mengubah lebar 100 menjadi 60: 1 panggilan dan bentuk menyempit.
- Node dibuat **sekali** selama hidup, dan tetap sama setelah item disembunyikan lalu ditampilkan. Namun bila scene graph tak persisten (`setPersistentSceneGraph(false)` lalu jendela `hide()` dan `show()`), node dibuat **ulang** dan `lama` bernilai `nullptr` lagi: tangani `nullptr` pada setiap panggilan.
- Backend *software* (`QT_QUICK_BACKEND=software`): `updatePaintNode` tetap dipanggil, tetapi node geometri kustom **tidak tergambar** (pusat tetap putih). Item `QQuickPaintedItem` tetap tergambar. Uji item berbasis node di backend RHI.

**Jebakan besar: `DrawTriangleFan` tidak didukung di Qt 6.** Kode lingkaran gaya Qt 5 memakai kipas segitiga. Dokumentasi menyatakan mode itu tidak didukung lagi; pada uji saya dengan `DrawTriangleFan` **tidak ada yang tergambar dan tidak ada pesan galat** **\[dok, uji\]**. Pakai `DrawTriangleStrip` (di atas) atau `DrawTriangles` dengan buffer indeks.

**Opsi lain untuk logika yang sama:**

`DrawTriangles` dengan buffer indeks (diuji; hasil gambar sama persis):

```cpp
void isiGeometriIndeks(QSGGeometry *geo) const
{
    geo->setDrawingMode(QSGGeometry::DrawTriangles);
    geo->allocate(m_segmen + 1, 3 * m_segmen);      // titik: pusat + tepi; indeks: 3 per segitiga
    QSGGeometry::Point2D *v = geo->vertexDataAsPoint2D();
    quint16 *idx = geo->indexDataAsUShort();
    const qreal cx = width() / 2, cy = height() / 2;
    v[0].set(cx, cy);                               // titik 0 = pusat
    for (int k = 0; k < m_segmen; ++k) {
        const qreal a = 2 * M_PI * k / m_segmen;
        v[1 + k].set(cx + cx * std::cos(a), cy + cy * std::sin(a));
        idx[3 * k]     = 0;                         // segitiga: pusat,
        idx[3 * k + 1] = quint16(1 + k);            // titik tepi ke-k,
        idx[3 * k + 2] = quint16(1 + (k + 1) % m_segmen);   // titik tepi berikutnya
    }
}
```

Node konvenien untuk persegi berwarna (diuji, pusat merah):

```cpp
QSGNode *updatePaintNode(QSGNode *lama, UpdatePaintNodeData *) override
{
    auto *n = static_cast<QSGSimpleRectNode *>(lama);
    if (!n) {
        n = new QSGSimpleRectNode;
        n->setColor(Qt::red);
    }
    n->setRect(boundingRect());
    return n;
}
```

| Opsi | Kapan | Catatan |
| --- | --- | --- |
| Strip irisan (utama) | Bentuk simetris sederhana | Tanpa buffer indeks |
| `DrawTriangles` + indeks | Mesh umum | Diuji; lebih fleksibel |
| `DrawTriangleFan` | **Jangan dipakai** | Tidak didukung di Qt 6 **\[dok, uji\]** |
| `QSGSimpleRectNode` | Persegi berwarna | Node konvenien **\[uji\]** |
| `QSGSimpleTextureNode` | Gambar atau tekstur | **\[dok\]** |
| `QSGVertexColorMaterial` | Warna berbeda per titik (gradien) | **\[dok, belum diuji lokal\]** |
| `QSGMaterial` dan `QSGMaterialShader` | Efek khusus | Shader `.qsb`, bahan Modul 11.3 |
| `QSGRenderNode` | Perintah grafis langsung (QRhi, OpenGL, Vulkan, Metal) | Integrasi 3D **\[dok\]** |
| `ShaderEffect` | Efek per piksel tanpa C++ | **\[dok\]** |

**Praktik terbaik:**

- Tangani `lama == nullptr` pada **setiap** panggilan, bukan hanya yang pertama **\[uji\]**.
- Pisahkan **state item** (properti, dimiliki thread GUI) dari **state node**; di `updatePaintNode` hanya *salin* dari yang pertama ke yang kedua.
- Panggil `markDirty` yang sesuai untuk setiap perubahan; jangan mengandalkan perilaku kebetulan (lihat jebakan di bawah).
- Beri `OwnsGeometry` dan `OwnsMaterial`; jangan `delete` node yang Anda kembalikan, scene graph yang mengurusnya **\[dok\]**.
- Bangun ulang geometri hanya bila perlu (flag kotor); validasi jumlah titik yang ditentukan dari luar.
- Uji di backend RHI **dan** di render loop `basic` maupun `threaded` (14.2.5).

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| `updatePaintNode` tak pernah dipanggil, tak tergambar | Lupa `ItemHasContents` | `setFlag(ItemHasContents, true)` **\[uji\]** |
| Bentuk lama tetap tampil setelah geometri berubah | Lupa `markDirty(DirtyGeometry)` | Tandai kotor; catatan: perubahan warna tanpa `markDirty` kebetulan tampak berhasil, jadi bug ini tersembunyi **\[uji\]** |
| Tak ada yang tergambar, tanpa pesan galat | `DrawTriangleFan` | Pakai strip atau `DrawTriangles` + indeks **\[dok, uji\]** |
| Node kustom tak tampil di backend software | Adaptasi software tak mendukung node geometri kustom | Uji dan targetkan RHI **\[uji\]** |
| Bentuk tak mengikuti ukuran baru | Geometri tak dibangun ulang | `geometryChange` atau bandingkan ukuran terakhir **\[uji\]** |
| Crash saat `lama` bernilai `nullptr` | Mengasumsikan node selalu ada | Buat node bila `lama == nullptr` **\[uji\]** |
| Memori bocor | Lupa `OwnsGeometry`/`OwnsMaterial` | Set flag kepemilikan **\[dok\]** |

**Referensi:** [QQuickItem::updatePaintNode](https://doc.qt.io/qt-6/qquickitem.html#updatePaintNode) · [QSGGeometryNode](https://doc.qt.io/qt-6/qsggeometrynode.html) · [QSGGeometry](https://doc.qt.io/qt-6/qsggeometry.html) · [QSGNode](https://doc.qt.io/qt-6/qsgnode.html) · [QSGFlatColorMaterial](https://doc.qt.io/qt-6/qsgflatcolormaterial.html) · [QSGSimpleRectNode](https://doc.qt.io/qt-6/qsgsimplerectnode.html) · [Scene Graph - Custom Geometry](https://doc.qt.io/qt-6/qtquick-scenegraph-customgeometry-example.html) · [Scene Graph Adaptations](https://doc.qt.io/qt-6/qtquick-visualcanvas-adaptations.html)

---

### 14.2.4 Properti dan `update()`

*Perubahan yang dikelola rapi tidak terasa. Itulah kualitasnya.*

**Apa dan mengapa.** Properti hidup di sisi item (thread GUI); node hidup di sisi scene graph. `update()` adalah jembatan: ia **menjadwalkan** sinkronisasi pada frame berikutnya, bukan menggambar saat itu juga. Polanya: setter menyimpan nilai, menandai bagian yang kotor, memancarkan `NOTIFY`, lalu memanggil `update()`; renderer memanggil `updatePaintNode` **sekali** per frame.

**Konsep dan filosofi.** *Penggabungan* (coalescing): `update()` hanya mengangkat bendera, bukan perintah gambar. Seratus `update()` beruntun menghasilkan satu sinkronisasi **\[uji\]**. Karena itu aman memanggil `update()` di setiap setter; yang mahal adalah pekerjaan di `updatePaintNode`, bukan pemanggilan `update()`.

**Hasil uji \[uji, RHI OpenGL\]:** 1 perubahan warna → 1 `updatePaintNode`; 100 × `update()` → **1** `updatePaintNode`; `setWidth` → 1 `updatePaintNode`; `QQuickPaintedItem`: 100 × `update()` → 1 `paint()`.

| Perubahan | Di setter | Di `updatePaintNode` |
| --- | --- | --- |
| `warna` | `m_warnaKotor = true; update();` | `setColor(...)` + `markDirty(DirtyMaterial)` |
| `segmen` (bentuk) | `m_geometriKotor = true; update();` | bangun ulang + `markDirty(DirtyGeometry)` |
| Ukuran item | di `geometryChange`: kotor + `update()` | sama dengan di atas |
| `x`, `y`, `rotation`, `scale`, `opacity`, `visible` | tidak ada | tidak ada: ditangani Qt lewat node transform dan opacity di atas node Anda |

```text
 setWarna()/setSegmen()/resize --> tandai kotor + update()      (GUI thread; boleh berkali-kali)
                |
                v   frame berikutnya, fase sinkronisasi
 updatePaintNode(lama):
     node baru?       --> buat node, geometry, material
     geometri kotor?  --> isiGeometri() + markDirty(DirtyGeometry)
     warna kotor?     --> setColor()    + markDirty(DirtyMaterial)
     return node
```

**`updatePolish` (opsional) \[dok, belum diuji lokal\].** Bila Anda perlu menghitung sesuatu di **GUI thread tepat sebelum sinkronisasi** (mis. tata letak teks), panggil `polish()` di setter lalu override `updatePolish()`:

```cpp
void setTeks(const QString &t) { m_teks = t; polish(); }              // jadwalkan polish
void updatePolish() override { m_tataLetak = hitungTataLetak(); update(); }   // GUI thread, sebelum sinkronisasi
```

**Opsi lain untuk logika yang sama:**

| Pendekatan | Kode kunci | Kapan | Catatan |
| --- | --- | --- | --- |
| Flag kotor per jenis (di atas) | `m_warnaKotor`, `m_geometriKotor` | Geometri mahal dibangun | Presisi; sedikit kode tambahan |
| Bangun ulang semuanya tiap sinkronisasi | `isiGeometri()` tanpa flag | Geometri murah (puluhan titik) | Paling sederhana; boros bila besar |
| Bandingkan ukuran terakhir | simpan `m_ukuranTerakhir`, bangun ulang bila `size()` berubah | Tanpa override `geometryChange` | Bekerja karena Qt memanggil `updatePaintNode` setelah resize **\[uji\]** |
| Hubungkan `NOTIFY` ke `update()` | `connect(this, &X::warnaChanged, this, &QQuickItem::update)` | Banyak properti | **\[belum diuji lokal\]** |
| Properti bindable (14.1.7) | `Q_OBJECT_BINDABLE_PROPERTY` | Properti turunan otomatis | Signal terpancar otomatis |

**Praktik terbaik:**

- Satu setter, satu `update()`; bandingkan nilai lama dahulu agar tidak menjadwalkan sia-sia.
- Tandai kotor **granular** (warna terpisah dari geometri) agar pekerjaan mahal hanya berjalan bila perlu.
- Jangan memanggil `update()` dari dalam `updatePaintNode`: fungsi itu berjalan di thread render dan menjadwalkan frame lagi.
- Validasi di setter (di sini `qBound`).
- Untuk animasi, animasikan **properti** dan biarkan setter memanggil `update()`.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Tak berubah di layar | Lupa `update()` | Panggil di setter |
| Sebagian berubah (warna ya, bentuk tidak) | Flag atau `markDirty` tidak lengkap | Periksa setiap jalur **\[uji\]** |
| Bentuk lama setelah resize | Ukuran tak ditangani | `geometryChange` atau bandingkan ukuran **\[uji\]** |
| CPU tinggi tanpa alasan | `update()` dalam loop atau dari `updatePaintNode` | Hapus pemanggilan itu |
| Banyak alokasi tiap frame | Membuat node baru setiap kali | Pakai `lama` dan perbarui di tempat |

**Referensi:** [QQuickItem](https://doc.qt.io/qt-6/qquickitem.html) · [QQuickItem::updatePolish](https://doc.qt.io/qt-6/qquickitem.html#updatePolish) · [Qt Quick Scene Graph — render loop](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html) · [QSGNode](https://doc.qt.io/qt-6/qsgnode.html)

---

### 14.2.5 Aturan thread render

*Kode yang benar di semua thread adalah kode yang tahan lama.*

**Apa dan mengapa.** Pada render loop *threaded*, rendering berjalan di thread tersendiri sementara thread GUI menyiapkan frame berikutnya. Dua dunia itu hanya bertemu di **fase sinkronisasi**: GUI thread diblokir sementara `updatePaintNode` menyalin state item ke node **\[dok\]**. Memahami aturan ini mencegah crash yang hanya muncul di mesin tertentu.

**Konsep dan filosofi.** Anggap ada dua ruangan yang dipisah dinding; pintu hanya terbuka saat sinkronisasi. Dokumentasi menegaskan: *tulislah kode seolah-olah memakai renderer threaded, bahkan bila loop yang aktif adalah basic*, karena kode yang hanya benar di satu thread tidak portabel **\[dok\]**.

**Hasil uji: di thread mana kode saya berjalan? \[uji, Qt 6.4.2\]**

| Konfigurasi | `updatePaintNode` dan `paint()` | `QObject` yang dibuat di dalamnya |
| --- | --- | --- |
| RHI OpenGL, loop *threaded* | **Thread render** | Berafinitas thread render |
| RHI OpenGL, `QSG_RENDER_LOOP=basic` | Thread GUI | Berafinitas thread GUI |
| Backend *software* | Thread GUI | Berafinitas thread GUI |

Alat ukurnya (sementara, hapus setelah belajar):

```cpp
const bool diGui = (QThread::currentThread() == qApp->thread());
qInfo() << "updatePaintNode di thread GUI?" << diGui;
{ QObject probe; qInfo() << "afinitas QObject = GUI?" << (probe.thread() == qApp->thread()); }
```

Bukti bahwa pengujian di loop `basic` saja **menyesatkan**: semua baris di atas bernilai «GUI» di sana, sehingga bug thread tak terlihat.

```text
 GUI thread                                 Render thread
 ----------                                 -------------
 setWarna(), setSegmen(), properti          (tidak boleh disentuh dari sini)
 update()  -------------------------->     mulai frame
 updatePolish()
 [DIBLOKIR] ====== sinkronisasi ======>    updatePaintNode(): BACA state item, TULIS node QSG
 [dilepas]  <=============================
 event, animasi                             preprocess() -> render -> swap
```

**Aturan praktis:**

| Boleh | Tidak boleh |
| --- | --- |
| Membaca properti dan state item di `updatePaintNode` (GUI terblokir) **\[dok\]** | Membuat `QObject`, memancarkan signal, atau memulai timer di `updatePaintNode`/`paint()`: afinitasnya thread render **\[dok, uji\]** |
| Membuat dan mengubah node berawalan `QSG` di `updatePaintNode` **\[dok\]** | Memakai kelas yang hanya aman di thread GUI di dalam `updatePaintNode`/`paint()` |
| **Menyalin** data ke node, lalu node dipakai sendiri di thread render | Menyimpan pointer node di item lalu mengubahnya dari thread GUI (balapan data) |
| `QPainter` pada tekstur yang disediakan di `paint()` | Menyentuh item dari callback render lain, mis. `QSGNode::preprocess()` **\[dok\]** |
| Membaca state yang tidak berubah selama sinkronisasi | Memanggil `update()` dari `updatePaintNode` |

**Berbicara ke thread GUI dari thread render.** Gunakan sambungan *queued* (`Qt::QueuedConnection`) atau `QMetaObject::invokeMethod(..., Qt::QueuedConnection)`; untuk menjalankan kode di thread render dari sisi GUI, `QQuickWindow::scheduleRenderJob()` **\[dok, belum diuji lokal\]**. Sumber GPU yang tidak dikelola node dilepas di `releaseResources()` atau slot `invalidateSceneGraph()` (dipanggil di thread render saat GUI terblokir) **\[dok\]**.

**Opsi lain dan pengaman:**

| Praktik | Cara | Catatan |
| --- | --- | --- |
| Uji dua loop | `QSG_RENDER_LOOP=threaded` lalu `basic` | Bug thread hanya tampak di *threaded* |
| Cek loop yang aktif | `QSG_INFO=1` atau kategori `qt.scenegraph.general` | **\[dok, uji\]** |
| Deteksi balapan data | Bangun varian dengan ThreadSanitizer (`-fsanitize=thread`) di CI | **\[belum diuji lokal\]** |
| Data bersama sedikit | Salin ke struct sederhana, jangan bagi objek hidup | Mudah dipikirkan dan diuji |

**Praktik terbaik:**

- Satu arah: **item → node**, hanya di `updatePaintNode`.
- Jadikan data yang dibagi bernilai (struct sederhana, salinan), bukan pointer ke objek hidup.
- Jangan menaruh logika yang butuh thread GUI di `paint()` atau `updatePaintNode`.
- Uji di loop *threaded* dan *basic*.
- Keamanan: balapan data adalah *undefined behavior*; ia sering tampak «jarang crash» tetapi dapat dieksploitasi. Perlakukan aturan thread sebagai batas keamanan, bukan saran gaya.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Crash acak di mesin tertentu | Menyentuh item dari thread render | Salin dulu saat sinkronisasi |
| Timer atau signal «mati» | Dibuat di `paint()`/`updatePaintNode` (afinitas render) | Buat di thread GUI **\[dok, uji\]** |
| Bug hilang saat debug | Loop `basic` menyembunyikan masalah | Uji di *threaded* **\[uji\]** |
| Frame terus menerus tanpa henti | `update()` dari `updatePaintNode` | Hapus |

**Referensi:** [Qt Quick Scene Graph — Threaded Render Loop](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html) · [QQuickItem::updatePaintNode](https://doc.qt.io/qt-6/qquickitem.html#updatePaintNode) · [QQuickWindow](https://doc.qt.io/qt-6/qquickwindow.html) · [Scene Graph Default Renderer](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph-renderer.html)

---

### 14.2.6 Input pada item kustom

*Item yang terlihat bagus namun tak merespons baru separuh jadi.*

**Apa dan mengapa.** Item kustom tidak otomatis menerima input. Anda memilih tombol mouse yang diterima, bentuk area klik (`contains()`), serta event hover dan keyboard. Dengan begitu tombol **bundar** hanya bereaksi di dalam lingkaran, bukan di seluruh kotaknya.

**Konsep dan filosofi.** Input adalah percakapan tiga langkah: **terima** (flag dan `setAccepted...`), **putuskan** (`contains()` dan logika), **tanggapi** (`accept()` dan signal). Dua nilai bawaan yang sering menjebak: `QQuickItem` bawaan **tidak menerima tombol mouse apa pun**, dan hit-test bawaannya berbentuk **kotak**.

**Sintaks inti** — berkas lengkap `src/tombol_bulat.h` (bagian hook dari 14.2.1 digabung dengan input):

```cpp
#pragma once
#include <QQuickItem>
#include <QMouseEvent>
#include <QHoverEvent>
#include <QKeyEvent>
#include <QStringList>
#include <QtQml/qqmlregistration.h>

class TombolBulat : public QQuickItem
{
    Q_OBJECT
    QML_ELEMENT
    Q_PROPERTY(bool tertekan READ tertekan NOTIFY tertekanChanged FINAL)
    Q_PROPERTY(bool melayang READ melayang NOTIFY melayangChanged FINAL)

public:
    explicit TombolBulat(QQuickItem *parent = nullptr) : QQuickItem(parent)
    {
        setAcceptedMouseButtons(Qt::LeftButton);     // bawaan: TIDAK menerima tombol apa pun
        setAcceptHoverEvents(true);                  // agar hoverEnter/hoverLeave datang
        setActiveFocusOnTab(true);                   // bisa difokus dengan Tab
        setImplicitSize(48, 48);
    }

    bool tertekan() const { return m_tertekan; }
    bool melayang() const { return m_melayang; }
    QStringList riwayat() const { return m_riwayat; }

    bool contains(const QPointF &titik) const override       // hit-test berbentuk lingkaran
    {
        const QPointF pusat(width() / 2, height() / 2);
        const qreal r = qMin(width(), height()) / 2;
        const QPointF d = titik - pusat;
        return d.x() * d.x() + d.y() * d.y() <= r * r;
    }

signals:
    void diklik();
    void tertekanChanged();
    void melayangChanged();

protected:
    void componentComplete() override
    {
        QQuickItem::componentComplete();
        m_riwayat << QStringLiteral("componentComplete");
    }
    void itemChange(ItemChange perubahan, const ItemChangeData &data) override
    {
        QQuickItem::itemChange(perubahan, data);
        if (perubahan == ItemSceneChange)
            m_riwayat << (data.window ? QStringLiteral("ItemSceneChange: masuk window")
                                      : QStringLiteral("ItemSceneChange: keluar window"));
        else if (perubahan == ItemVisibleHasChanged)
            m_riwayat << (data.boolValue ? QStringLiteral("visible=true") : QStringLiteral("visible=false"));
    }

    void mousePressEvent(QMouseEvent *e) override { setTertekan(true); e->accept(); }
    void mouseReleaseEvent(QMouseEvent *e) override
    {
        const bool klik = m_tertekan && contains(e->position());   // lepas masih di dalam lingkaran?
        setTertekan(false);
        if (klik)
            emit diklik();
        e->accept();
    }
    void mouseUngrabEvent() override { setTertekan(false); }       // grab hilang: batalkan
    void hoverEnterEvent(QHoverEvent *) override { setMelayang(true); }
    void hoverLeaveEvent(QHoverEvent *) override { setMelayang(false); }
    void keyPressEvent(QKeyEvent *e) override
    {
        if (e->key() == Qt::Key_Space || e->key() == Qt::Key_Return) {
            emit diklik();
            e->accept();
        } else {
            QQuickItem::keyPressEvent(e);                          // biarkan yang lain lewat
        }
    }

private:
    void setTertekan(bool v) { if (m_tertekan == v) return; m_tertekan = v; emit tertekanChanged(); }
    void setMelayang(bool v) { if (m_melayang == v) return; m_melayang = v; emit melayangChanged(); }
    QStringList m_riwayat;
    bool m_tertekan = false;
    bool m_melayang = false;
};
```

**Bedah kode, kata per kata:**

- `setAcceptedMouseButtons(Qt::LeftButton)` — hanya tombol kiri yang diterima. Nilai bawaan `QQuickItem` adalah tidak ada, sehingga **tanpa baris ini tak satu klik pun datang** **\[uji\]**.
- `setAcceptHoverEvents(true)` — menyalakan event hover (tanpa menekan tombol).
- `setActiveFocusOnTab(true)` — item dapat menerima fokus lewat Tab.
- `contains(const QPointF &titik)` — menjawab «apakah titik ini milik saya?». Koordinat dalam sistem item. Rumus lingkaran: jarak kuadrat ke pusat ≤ jari-jari kuadrat.
- `mousePressEvent` / `mouseReleaseEvent` — tekan dan lepas. `e->position()` adalah posisi (`QPointF`) di Qt 6; `pos()` sudah usang. `e->accept()` berarti «saya yang menangani».
- Klik sah hanya bila tekan **dan** lepas terjadi di dalam lingkaran (`m_tertekan && contains(...)`).
- `mouseUngrabEvent()` — dipanggil bila item kehilangan grab mouse; batalkan keadaan «tertekan» agar tidak menggantung.
- `hoverEnterEvent` / `hoverLeaveEvent` — kursor masuk dan keluar.
- `keyPressEvent` — menangani Spasi dan Enter; tombol lain diteruskan ke basis agar bisa dipakai pihak lain. Item perlu fokus (`forceActiveFocus()` atau Tab).

**Hasil uji \[uji, RHI OpenGL, pakai `QTest`\]:**

- Klik di pusat lingkaran → `diklik` terpancar satu kali.
- Klik di **sudut kotak** (di dalam persegi, di luar lingkaran) → **tidak** terpancar, berkat `contains()`.
- Kelas `TombolLupa` (menyetel `setAcceptedMouseButtons(Qt::NoButton)`) → klik di pusat pun tak terdeteksi.
- `QTest::mouseMove` ke dalam lingkaran → `melayang` benar; ke luar → salah.
- `forceActiveFocus()` lalu `QTest::keyClick(Qt::Key_Space)` → `diklik` terpancar.

Event lain yang dapat Anda tangani dengan pola yang sama **\[dok\]**: `mouseMoveEvent`, `mouseDoubleClickEvent`, `hoverMoveEvent`, `touchEvent`, `wheelEvent`, `keyReleaseEvent`, `focusInEvent`/`focusOutEvent`, `dragEnterEvent`.

**Opsi lain untuk logika yang sama:**

| Opsi | Contoh | Kapan | Catatan |
| --- | --- | --- | --- |
| `MouseArea` di QML | `Rectangle { MouseArea { onClicked: ... } }` | Kebanyakan kasus | Hit-test berbentuk persegi |
| Pointer handler di QML | `TapHandler`, `HoverHandler`, `DragHandler` | Input modern dan multi-sentuh | Tanpa C++ |
| Subclass `QQuickItem` (bagian ini) | Event handler dan `contains()` di C++ | Hit-test bentuk khusus; logika input di C++ | Anda mengelola grab, `accept()`, fokus |
| Gabungan | Visual QML ditambah item C++ penampung input | Visual sederhana, input khusus | Pisahkan tanggung jawab |

**Praktik terbaik:**

- Setel `setAcceptedMouseButtons` dan flag hover/fokus **secara eksplisit** di konstruktor.
- Samakan `contains()` dengan bentuk visual. Area klik yang tak terlihat adalah celah *UI redressing* (klik dibajak).
- `accept()` hanya bila benar-benar menangani; `ignore()` (atau panggil basis) bila tidak, agar event sampai ke item lain.
- Batalkan state sementara di `mouseUngrabEvent`.
- Aksesibilitas: item kustom tidak otomatis aksesibel; beri `Accessible.role` dan `Accessible.name` di QML **\[dok, belum diuji lokal\]**.
- Uji input dengan `QTest` (lihat 14.2.0), termasuk klik di luar bentuk.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Tak ada klik sama sekali | `acceptedMouseButtons` bawaan kosong | `setAcceptedMouseButtons(Qt::LeftButton)` **\[uji\]** |
| Klik di sudut kotak tetap terdeteksi | `contains()` bawaan berbentuk kotak | Override `contains()` **\[uji\]** |
| Hover tak bekerja | Lupa `setAcceptHoverEvents(true)` | Aktifkan di konstruktor |
| Tombol keyboard tak datang | Item belum fokus | `forceActiveFocus()` atau `setActiveFocusOnTab(true)` **\[uji\]** |
| Status «tertekan» menggantung | Grab hilang tanpa penanganan | Override `mouseUngrabEvent` |
| Item di bawah tak menerima event | Selalu `accept()` | `ignore()` bila tak menangani |

**Referensi:** [QQuickItem](https://doc.qt.io/qt-6/qquickitem.html) · [QQuickWindow](https://doc.qt.io/qt-6/qquickwindow.html) · [Defining QML Types from C++](https://doc.qt.io/qt-6/qtqml-cppintegration-definetypes.html)

---

### 14.2.7 Peta keputusan item visual *(TAMBAHAN)*

*Pilih alat paling sederhana yang masih memenuhi kebutuhan.*

**Apa dan mengapa.** Sintesis modul ini: dari semua cara menampilkan sesuatu yang kustom, mana yang dipilih? Aturan emasnya: **mulai dari yang paling sederhana**, naik hanya bila ada alasan terukur. Peta ini dipakai lagi di Modul 14.7.

```text
 Perlu menampilkan sesuatu yang kustom?
 |
 +-- Bisa dengan item bawaan (Rectangle bundar, Shape, Image, Text)? ---> PAKAI ITU (tanpa C++)
 |
 +-- Cukup efek per piksel pada item atau gambar yang ada? ------------> ShaderEffect (QML)             [Modul 11.3]
 |
 +-- Porting kode QPainter, atau gambar kecil jarang berubah? ---------> QQuickPaintedItem               [14.2.2]
 |
 +-- Bentuk atau mesh sendiri, sering berubah, perlu performa? --------> QQuickItem + QSGGeometryNode     [14.2.3]
 |       +-- cukup persegi atau tekstur? --------------------------------> QSGSimpleRectNode / QSGSimpleTextureNode
 |       +-- butuh shader sendiri? --------------------------------------> QSGMaterial + shader .qsb         [Modul 11.3]
 |
 +-- Perlu perintah grafis langsung (QRhi, 3D) dalam urutan scene? ----> QSGRenderNode                     [dok]
 +-- Render 3D sendiri ke tekstur lalu ditempel? ----------------------> node tekstur (OpenGL: QQuickFramebufferObject) [dok]
 +-- Hanya perilaku atau input, tanpa gambar? -------------------------> QQuickItem tanpa ItemHasContents  [14.2.1, 14.2.6]
```

| Opsi | Performa | Terlihat di backend software? | Kompleksitas |
| --- | --- | --- | --- |
| Item bawaan | Baik (dioptimalkan Qt) | Ya | Rendah |
| `QQuickPaintedItem` | Sedang: rasterisasi lalu unggah **\[dok\]** | Ya **\[uji\]** | Rendah |
| `QSGGeometryNode` | Tinggi **\[dok\]** | **Tidak** untuk node kustom **\[uji\]** | Sedang sampai tinggi |
| `ShaderEffect`, `QSGRenderNode`, node tekstur | Bergantung implementasi | Belum diuji | Sedang sampai tinggi |

---

## Penutup Modul 14.2

### Terminologi esensial

| Istilah | Arti singkat |
| --- | --- |
| `QQuickItem` | Basis semua tipe visual Qt Quick; «sutradara» yang tidak menggambar sendiri |
| `QQuickPaintedItem` | Item yang menggambar lewat `QPainter` ke tekstur |
| Scene graph | Pohon node yang tersimpan antar frame dan dirender renderer |
| Node | Simpul scene graph; berisi data, tanpa kode menggambar |
| `QSGGeometryNode` | Node yang menggabungkan geometri dan material |
| Geometri (`QSGGeometry`) | Titik-titik (dan indeks) pembentuk bentuk |
| Material | Cara mengisi bentuk (warna rata, tekstur, shader) |
| Draw mode | Cara titik dirangkai: `DrawTriangles`, `DrawTriangleStrip`, `DrawLineStrip`, dan lain-lain |
| Buffer indeks | Daftar urutan titik untuk membentuk segitiga tanpa menggandakan titik |
| `markDirty` / dirty state | Penanda bagian node yang berubah agar renderer memperbaruinya |
| `oldNode` | Node hasil panggilan `updatePaintNode` sebelumnya, atau `nullptr` |
| `ItemHasContents` | Flag yang menyatakan item punya isi visual |
| Fase sinkronisasi | Saat GUI thread diblokir dan state item disalin ke scene graph |
| Render loop (*basic*, *threaded*) | Pola penjadwalan frame: satu thread atau thread render terpisah |
| Afinitas thread | Thread yang «memiliki» sebuah `QObject` (tempat signal-slot-nya diproses) |
| `update()` | Menjadwalkan sinkronisasi frame berikutnya (bukan menggambar langsung) |
| `updatePolish()` | Hook GUI thread sebelum sinkronisasi untuk tata letak akhir |
| Hit-test (`contains`) | Penentuan apakah suatu titik milik item |
| Grab mouse | Item yang menerima semua event mouse sampai tombol dilepas |
| RHI | Lapisan abstraksi grafis Qt (OpenGL, Vulkan, Metal, D3D) di bawah scene graph |
| Backend software | Adaptasi scene graph tanpa GPU; tidak mendukung node geometri kustom |

### Latihan 15 menit (dari kurikulum)

**Tugas.** Tambahkan properti `warna` ke `Lingkaran` dengan `NOTIFY` dan panggil `update()` saat berubah.

1. Salin `src/lingkaran.h` dari 14.2.2 (sudah memuat `warna`, `NOTIFY`, dan `update()`) dan daftarkan di `SOURCES`.
2. Ganti `Main.qml` dengan kode berikut:

```qml
import QtQuick
import Lab14

Window {
    width: 240; height: 160; visible: true
    property bool merah: false

    Lingkaran { id: bulat; x: 20; y: 20; width: 100; height: 100; warna: 'steelblue' }
    MouseArea {
        anchors.fill: parent
        onClicked: { merah = !merah; bulat.warna = merah ? 'tomato' : 'steelblue' }
    }
}
```

3. Jalankan: `cmake --build build && ./build/lab14`. Klik jendela: warna bergantian tanpa Anda memanggil `paint()` sendiri.
4. Verifikasi otomatis: uji piksel di 14.2.0 (pusat `steelblue`, lalu `tomato` setelah `setWarna`).

**Tantangan opsional:**

- Ubah `LingkaranGeo` agar warna per titik memakai `QSGVertexColorMaterial` dan `QSGGeometry::defaultAttributes_ColoredPoint2D()` (gradien dari pusat ke tepi).
- Tambahkan garis tepi dengan node anak berisi `DrawLineStrip`.
- Tulis uji piksel untuk kedua kelas dan jalankan di CI dengan Xvfb.

### Cek pemahaman, dengan jawaban

1. **Mengapa `QQuickPaintedItem` lebih lambat daripada node scene graph?** Ia dua langkah: CPU merasterisasi ke gambar (tekstur), lalu hasilnya diunggah ke GPU **setiap** perubahan, dengan biaya sebanding luas item. Node hanya mengirim data geometri kecil sekali, dan renderer menggambarnya langsung **\[dok\]**.
2. **Mengapa aman membaca properti item di `updatePaintNode`?** Karena GUI thread diblokir selama sinkronisasi **\[dok\]**. Yang tidak aman adalah membuat `QObject`, memancarkan signal, atau menyentuh item dari callback render lain.
3. **Apa akibat lupa `ItemHasContents`?** `updatePaintNode` tak pernah dipanggil dan tak ada yang tergambar; `update()` diabaikan **\[uji, dok\]**.
4. **Mengapa `DrawTriangleFan` tak boleh dipakai di Qt 6?** Tidak didukung lagi; hasilnya tidak ada gambar dan tidak ada galat **\[dok, uji\]**. Pakai strip atau `DrawTriangles` dengan indeks.
5. **Kapan `oldNode` bernilai `nullptr` selain panggilan pertama?** Saat scene graph dibuang dan dibuat ulang, mis. jendela disembunyikan dengan scene graph tak persisten **\[uji\]**.
6. **Mengapa klik di sudut kotak terdeteksi pada tombol bundar, dan solusinya?** Hit-test bawaan berbentuk kotak; override `contains()` **\[uji\]**.
7. **Mengapa menguji item berbasis node hanya di backend software menyesatkan?** Node geometri kustom tidak tergambar di sana **\[uji\]**; uji di RHI.
8. **Apa yang terjadi bila `update()` dipanggil 100 kali beruntun?** Digabung: satu sinkronisasi dan satu panggilan `updatePaintNode` **\[uji\]**.

### Jembatan ke modul berikutnya

- **14.3:** plugin membawa item kustom ini ke modul QML terpisah.
- **14.4:** komponen pustaka UI berbasis item kustom, lengkap dengan aksesibilitas dan tes.
- **14.5:** membaca implementasi `Rectangle` (node, material) dengan peta konsep dari modul ini.
- **14.6:** menambah item kustom pada proyek asing dengan perubahan sekecil mungkin.

### Catatan versi

| Fitur | Versi | Sumber |
| --- | --- | --- |
| `QQuickItem::geometryChange` | Qt 6.0 | **\[dok\]** |
| `DrawTriangleFan` | Tidak didukung di Qt 6 | **\[dok, uji\]** |
| `QQuickPaintedItem::FramebufferObject` berefek | Qt 6.9, hanya OpenGL | **\[dok\]** |
| API QRhi semi-publik | Qt 6.6 | **\[dok\]** |
| Semua contoh lainnya | Diuji di Qt 6.4.2 | **\[uji\]** |

### Referensi utama modul

[Qt Quick Scene Graph](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html) · [QQuickItem](https://doc.qt.io/qt-6/qquickitem.html) · [QQuickPaintedItem](https://doc.qt.io/qt-6/qquickpainteditem.html) · [QSGGeometryNode](https://doc.qt.io/qt-6/qsggeometrynode.html) · [QSGGeometry](https://doc.qt.io/qt-6/qsggeometry.html) · [QSGNode](https://doc.qt.io/qt-6/qsgnode.html) · [Scene Graph - Custom Geometry](https://doc.qt.io/qt-6/qtquick-scenegraph-customgeometry-example.html) · [Scene Graph - Custom QSGRenderNode](https://doc.qt.io/qt-6/qtquick-scenegraph-customrendernode-example.html)

---

*Anda kini bisa menulis item yang tampil dan merespons di atas scene graph. Terus berevolusi.*

**Status:** Modul 14.2 selesai. Modul berikutnya: **Modul 14.3 — Plugin dan Arsitektur Modular**.

---

## Modul 14.3 — Plugin dan Arsitektur Modular

**Cara verifikasi modul ini.** Saya membangun proyek lab terpisah (`lab143`) dan menjalankannya di Qt 6.4.2: tiga plugin C++ yang dimuat `QPluginLoader`, satu modul QML dinamis (pustaka bersama + plugin), satu modul QML statis, lalu serangkaian uji keamanan (metadata sebelum load, izin berkas, hash, variabel lingkungan, pembajakan jalur impor, sandbox `bubblewrap`). Label sama: **\[uji\]**, **\[dok\]** (dokumentasi Qt 6.12), **\[belum diuji lokal\]**.

### Daftar isi modul

1. **14.3.0** Lab: proyek dan alat pemeriksa plugin *(TAMBAHAN)*
2. **14.3.1** Plugin modul QML (dinamis vs statis) — `qmldir`, urutan jalur impor, `Q_IMPORT_QML_PLUGIN`
3. **14.3.2** Antarmuka plugin C++ — `Q_DECLARE_INTERFACE`, `Q_PLUGIN_METADATA`, `qt_add_plugin`
4. **14.3.3** `QPluginLoader` — metadata sebelum load, `instance()`, `unload()`, plugin statis
5. **14.3.4** Versi API dan kompatibilitas — IID, antarmuka bertingkat, metadata
6. **14.3.5** Keamanan plugin — jalur, izin, hash, lingkungan, proses terpisah
7. **14.3.6** Kapan tidak memakai plugin, dan peta keputusan
8. **Penutup**: terminologi, latihan, cek pemahaman, referensi

### Audit singkat sebelum memulai

| # | Lokasi | Temuan | Tindakan |
| --- | --- | --- | --- |
| 1 | Contoh minimal | Antarmuka `IModul` benar. Namun plugin yang menandai diri dengan `Q_PLUGIN_METADATA` juga butuh `Q_OBJECT`, basis `QObject`, `Q_INTERFACES`, berkas JSON metadata, dan `qt_add_plugin` di CMake. String IID sebaiknya satu `#define` agar dua makro tidak berbeda satu karakter (gaya contoh resmi Qt **\[dok\]**) | Dilengkapi di 14.3.2 |
| 2 | Kesalahan umum 1 | «Memuat plugin dari direktori yang bisa ditulis pengguna lain» benar, tetapi kurang lengkap: **variabel lingkungan** (`QT_PLUGIN_PATH`, `QML2_IMPORT_PATH`) ikut menggeser jalur pencarian dan terbukti dapat membajak modul QML **\[uji\]** | Tambahkan ke daftar kesalahan umum |
| 3 | 14.3.5 | Judul «kode tak tepercaya» menyiratkan Qt bisa memuatnya dengan aman. Dokumentasi menegaskan sebaliknya: Qt menganggap plugin tepercaya dan **tidak** menyediakan sandbox **\[dok\]** | Usulan rumusan: «plugin tak tepercaya tidak dimuat in-process; jalankan di proses terpisah dengan sandbox OS» |
| 4 | Daftar isi | Belum ada: plugin statis (`Q_IMPORT_PLUGIN`, `Q_IMPORT_QML_PLUGIN`), `qt_add_plugin`, plugin QML buatan sendiri, urutan jalur impor, pembacaan metadata sebelum load | Ditambahkan sebagai **TAMBAHAN** |
| 5 | Latihan | Latihan di atas kertas bagus; saya sertakan contoh jawaban lengkap | Di bagian Penutup |

### Pembaruan daftar kurikulum Modul 14.3 (TAMBAHAN)

```text
14.3.0 Lab: proyek dan alat pemeriksa plugin (baru) · 14.3.1 Plugin modul QML (dinamis vs statis, urutan jalur impor) · 14.3.2 Antarmuka plugin C++ (qt_add_plugin, metadata JSON) · 14.3.3 QPluginLoader (metadata sebelum load, plugin statis) · 14.3.4 Versi API dan kompatibilitas · 14.3.5 Keamanan plugin (jalur, izin, hash, lingkungan, proses terpisah) · 14.3.6 Kapan tidak memakai plugin (peta keputusan)
```

### Deskripsi konkret dan peran dalam kurikulum

Modul ini menjawab: bagaimana membuat aplikasi yang **dapat diperluas tanpa dibangun ulang**, dan **kapan itu layak** dilakukan. Ada dua jenis plugin dengan perangkat berbeda: plugin **modul QML** (dimuat mesin QML saat `import`) dan plugin **C++ aplikasi** (dimuat kode Anda lewat `QPluginLoader`). Modul 14.1 (tipe kustom) dan 14.2 (item kustom) menghasilkan tipe yang bisa dikemas ke plugin; 14.4 memakainya untuk pustaka UI; Modul 13.1 (keamanan) dan 13.3 (packaging) menjadi dasar pembahasan risiko dan penempatan berkas.

### Konsep kunci dan filosofi

Plugin adalah stopkontak tambahan di dinding aplikasi: siapa pun yang mencolokkan perangkat harus mengikuti bentuk stopkontaknya (antarmuka), dan perangkat itu **menjalankan kode apa saja di rumah Anda**. Karena itu seluruh modul ini berputar pada satu kalimat: *plugin adalah kode asing yang berjalan dengan hak penuh aplikasi*. Merancang plugin sama dengan merancang **batas kepercayaan**.

```text
                              APLIKASI (host)
                                    |
          +-------------------------+--------------------------+
          |                                                    |
  Plugin MODUL QML                                    Plugin C++ APLIKASI
  dimuat mesin QML saat `import`                      dimuat kode Anda lewat QPluginLoader
  qmldir -> libXplugin.so (opsional)                  antarmuka IEkspor (IID) <- libpluginjson.so
  mendaftarkan tipe QML                               objek C++ yang mengimplementasikan antarmuka
  dicari lewat IMPORT PATH                            dicari lewat jalur yang ANDA tentukan
          |                                                    |
          +----------------  keduanya = kode asing, hak penuh  +
```

### Hubungan dengan modul lain

| Arah | Modul | Hubungan |
| --- | --- | --- |
| Prasyarat | 8.1, 8.3 | URI modul, CMake lanjutan |
| Prasyarat | 10.3 | Registrasi tipe C++ ke QML |
| Prasyarat | 14.1, 14.2 | Tipe dan item yang dikemas ke plugin |
| Pendukung | 13.1 | Keamanan aplikasi Qt/QML: permukaan serangan, kepercayaan |
| Pendukung | 13.3 | Packaging: tempat plugin dipasang dan izinnya |
| Penerus | 14.4 | Pustaka UI sebagai modul QML yang dapat dipakai banyak aplikasi |
| Penerus | 14.6 | Menambah fitur pada proyek asing dengan jalur ekstensi yang ada |

---

### 14.3.0 Lab: proyek dan alat pemeriksa plugin *(TAMBAHAN)*

**Apa dan mengapa.** Satu proyek kecil (`lab143`) memuat semua yang dibahas: tiga plugin C++, satu modul QML dinamis, satu modul QML statis, dan program `host143` yang menguji semuanya. Anda dapat menjalankan seluruhnya dari terminal.

```text
 lab143/
 +-- CMakeLists.txt
 +-- include/iekspor.h                  antarmuka plugin C++ (IEkspor v1 dan IEkspor2 v2)
 +-- plugins/ pluginjson.{h,cpp,json}   plugin sah (implementasi v1 dan v2)
 |            plugincsv.{h,cpp,json}    plugin sah (hanya v1)
 |            pluginlama.{h,cpp,json}   plugin ber-IID lama (/0.9), untuk uji penolakan
 +-- modul/          pengekspor.h, Tombol.qml        modul QML "Ekspor" (dinamis)
 +-- modul_statis/   kartu.h                         modul QML "EksporStatis" (statis)
 +-- app/host143.cpp                    pemuat plugin dan penguji
```

Potongan `CMakeLists.txt` yang penting (bagian lain sama dengan lab14):

```cmake
qt_add_plugin(pluginjson SHARED)                         # plugin C++ aplikasi
target_sources(pluginjson PRIVATE plugins/pluginjson.h plugins/pluginjson.cpp)
target_include_directories(pluginjson PRIVATE include plugins)
target_link_libraries(pluginjson PRIVATE Qt6::Core)
set_target_properties(pluginjson PROPERTIES LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/plugins)

qt_add_library(ekspor SHARED)                            # modul QML dinamis
qt_add_qml_module(ekspor URI Ekspor VERSION 1.0
    QML_FILES modul/Tombol.qml
    SOURCES modul/pengekspor.h modul/pengekspor.cpp
    OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/qml/Ekspor)
target_include_directories(ekspor PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/modul)   # lihat catatan di bawah
target_link_libraries(ekspor PRIVATE Qt6::Quick)

qt_add_library(eksporstatis STATIC)                      # modul QML statis
qt_add_qml_module(eksporstatis URI EksporStatis VERSION 1.0
    SOURCES modul_statis/kartu.h modul_statis/kartu.cpp)
target_include_directories(eksporstatis PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/modul_statis)
target_link_libraries(eksporstatis PRIVATE Qt6::Quick)

qt_add_executable(host143 app/host143.cpp)
target_include_directories(host143 PRIVATE include)
target_link_libraries(host143 PRIVATE Qt6::Quick eksporstatisplugin)   # plugin statis ditautkan langsung
```

**Bedah kode, kata per kata:** `qt_add_plugin(nama SHARED)` — membuat plugin berupa pustaka bersama (gunakan `STATIC` untuk plugin statis **\[dok\]**). `LIBRARY_OUTPUT_DIRECTORY` — menaruh hasil build di satu folder `plugins/` agar mudah dipindahkan. `qt_add_library(ekspor SHARED)` lalu `qt_add_qml_module(ekspor ...)` — modul QML sebagai pustaka; CMake membuat **dua** target: `ekspor` (pustaka pendukung berisi tipe) dan `eksporplugin` (plugin yang dimuat mesin QML). `OUTPUT_DIRECTORY` — folder modul (`qmldir` dan plugin berada di sini). `target_include_directories(... modul)` — sama seperti 14.1.0: `qmltyperegistrar` menulis `#include` tanpa folder, sehingga header di subfolder harus ada di include path **\[uji, galat `pengekspor.h: No such file` bila lupa\]**. `target_link_libraries(host143 ... eksporstatisplugin)` — plugin **statis** ikut ditautkan ke aplikasi.

**Menjalankan** (plugin dipasang seperti pada sistem sungguhan: milik root, tidak bisa ditulis orang lain):

```bash
cmake -S . -B build -G Ninja && cmake --build build
sudo install -d -m 755 /opt/lab143/plugins
sudo install -m 644 build/plugins/*.so /opt/lab143/plugins/
QT_QPA_PLATFORM=offscreen ./build/host143 plugins /opt/lab143/plugins
HOST_QML_DIR=$PWD/build/qml QT_QPA_PLATFORM=offscreen ./build/host143 qml-dinamis
QT_QPA_PLATFORM=offscreen ./build/host143 qml-statis
```

Alat pemeriksa dari terminal:

| Perintah | Fungsi |
| --- | --- |
| `QT_DEBUG_PLUGINS=1 ./app` | Mencatat plugin Qt mana yang ditemukan, dibaca metadatanya, dimuat, dan dibongkar |
| `QML_IMPORT_TRACE=1 ./app` | Mencatat modul QML yang dicari dan `qmldir` mana yang dipakai |
| `readelf -d plugin.so` | Dependensi dan RPATH/RUNPATH plugin |
| `ldd plugin.so` | Pustaka yang akan ditautkan saat load |
| `sha256sum plugin.so` | Sidik jari untuk daftar izin |
| `strace -f -e trace=openat ./app` | Berkas apa yang benar-benar dibuka (termasuk plugin) **\[belum diuji lokal\]** |

---

### 14.3.1 Plugin modul QML (dinamis vs statis)

*Satu modul, tiga cara memasangnya. Pilih yang paling sedikit risikonya.*

**Apa dan mengapa.** Modul QML adalah sebuah folder berisi `qmldir`, berkas QML, dan (opsional) **plugin** native yang mendaftarkan tipe C++. Dengan `qt_add_qml_module`, CMake menghasilkan plugin dan `qmldir` secara otomatis; Anda hanya memilih **cara memasangnya**.

**Konsep dan filosofi.** Tiga bentuk:

|  | Dinamis | Statis | Tertanam di executable |
| --- | --- | --- | --- |
| Artefak | `libXplugin.so` + `qmldir` di jalur impor | Pustaka statis ditautkan + `Q_IMPORT_QML_PLUGIN` | Modul langsung di target aplikasi (seperti `lab14`) |
| Dicari lewat | **Jalur impor** saat `import` | Tidak dicari: terkunci saat link | Resource |
| Ubah tanpa build ulang | Ya | Tidak | Tidak |
| Risiko keamanan | Jalur impor harus tepercaya | Rendah | Rendah |
| Cocok untuk | Modul opsional atau dipakai banyak aplikasi | Aplikasi tunggal dengan deploy sederhana | Kebanyakan aplikasi |

Hasil build modul dinamis **\[uji\]**:

```text
 build/qml/Ekspor/
   qmldir                 daftar isi modul, dibuat otomatis oleh CMake
   libeksporplugin.so     plugin yang dimuat mesin QML saat import
   ekspor.qmltypes        deskripsi tipe untuk qmllint dan qmlls
   modul/Tombol.qml       berkas QML modul
```

`qmldir` yang dihasilkan CMake (apa adanya) **\[uji\]**:

```text
module Ekspor
linktarget eksporplugin
optional plugin eksporplugin
classname EksporPlugin
typeinfo ekspor.qmltypes
prefer :/Ekspor/
Tombol 1.0 modul/Tombol.qml
```

Arti baris-barisnya: `module` — nama modul; `plugin` — pustaka plugin (di sini bertanda `optional`); `classname` — nama kelas plugin C++, **wajib** bagi aplikasi yang ditautkan statis agar impor dapat diselesaikan **\[dok\]**; `typeinfo` — berkas `.qmltypes` untuk perkakas; `prefer :/Ekspor/` — jalur resource yang diutamakan **\[dok\]**; baris terakhir — tipe QML bernama `Tombol`. `linktarget` dan `optional` ditambahkan CMake dan tidak dijelaskan di halaman `qmldir` **\[dok\]**.

**Jalur impor: siapa dicari lebih dulu.** Dokumentasi menyatakan: *Qt menganggap semua berkas di jalur impor berasal dari sumber tepercaya*, dan urutan bawaannya adalah (1) jalur bundel platform, (2) **direktori biner aplikasi**, (3) `qrc:/qt-project.org/imports`, (4) `qrc:/qt/qml` (sejak Qt 6.5), (5) `QML2_IMPORT_PATH` (usang), (6) `QML_IMPORT_PATH`, (7) `QLibraryInfo::QmlImportsPath` **\[dok\]**. Urutan yang saya amati dengan `importPathList()` **\[uji\]**:

```text
 /tmp/lab143/build  |  qrc:/qt-project.org/imports  |  <isi QML2_IMPORT_PATH>  |  /usr/lib/x86_64-linux-gnu/qt6/qml
```

Perhatikan: jalur dari variabel lingkungan berada **sebelum** jalur sistem Qt. Konsekuensi keamanannya dibahas di 14.3.5. `QQmlEngine::addImportPath()` menaruh jalur Anda **di urutan pertama** **\[dok, uji\]**.

**Sintaks inti** — sisi aplikasi:

```cpp
#include <QtQml/qqmlextensionplugin.h>
Q_IMPORT_QML_PLUGIN(EksporStatisPlugin)          // plugin STATIS: wajib agar ikut terkait saat link

QQmlEngine engine;
engine.addImportPath(QStringLiteral("qrc:/"));   // Qt 6.4: modul statis ada di resource (Qt >= 6.5 sudah termasuk qrc:/qt/qml)
engine.addImportPath(direktoriModulDinamis);     // modul dinamis, harus direktori tepercaya

QQmlComponent c(&engine);
c.setData("import QtQml\nimport Ekspor 1.0\nQtObject { property var t: Tombol {}\n property var p: Pengekspor { format: 'json' } }", QUrl("file:///uji.qml"));
QObject *o = c.create();
```

**Bedah kode:** `Q_IMPORT_QML_PLUGIN(Kelas)` — makro yang memaksa plugin statis ikut di-link; nama kelas dibentuk dari URI modul ditambah `Plugin` (`EksporStatis` menjadi `EksporStatisPlugin`) **\[uji\]**. `addImportPath` — menambah jalur pencarian modul (boleh jalur resource `qrc:/`). `setData` — membuat komponen dari teks QML. `import Ekspor 1.0` — memicu mesin mencari modul di jalur impor, membaca `qmldir`, lalu memuat plugin.

**Hasil uji \[uji, Qt 6.4.2\]:**

- Dinamis dengan `addImportPath`: `Tombol` dan `Pengekspor` terbuat (`format = json`).
- Dinamis **tanpa** jalur impor: galat `module "Ekspor" is not installed`.
- Dinamis lewat variabel lingkungan `QML2_IMPORT_PATH=...` (tanpa `addImportPath`): berhasil.
- Statis lewat `Q_IMPORT_QML_PLUGIN` dan `addImportPath("qrc:/")`: `Kartu.nomor = 42`.
- Jejak `QML_IMPORT_TRACE=1`: `importExtension: ... loaded "/tmp/lab143/build/qml/Ekspor/qmldir"` lalu `resolveType: ... "Tombol" => qrc:/Ekspor/modul/Tombol.qml`.
- Jejak `QT_DEBUG_PLUGINS=1`: `Found metadata in lib .../libeksporplugin.so`, `loaded library`, lalu `unloaded library (faked)`.

**Plugin QML buatan sendiri (hanya bila perlu) \[dok, belum diuji lokal\].** Plugin dihasilkan otomatis; tulis sendiri hanya untuk kebutuhan khusus (mis. *image provider*), dengan opsi `NO_GENERATE_PLUGIN_SOURCE` pada `qt_add_qml_module`:

```cpp
#include <QQmlEngineExtensionPlugin>
class EksporPlugin : public QQmlEngineExtensionPlugin
{
    Q_OBJECT
    Q_PLUGIN_METADATA(IID QQmlEngineExtensionInterface_iid)
public:
    void initializeEngine(QQmlEngine *engine, const char *uri) override
    {
        Q_UNUSED(uri); /* mis. engine->addImageProvider(...) */
    }
};
```

Plugin pustaka sebaiknya **hanya mendaftarkan tipe**; mengubah konteks akar engine dapat bentrok dengan kode pemakai **\[dok\]**. Pada build statis, linker dapat membuang fungsi registrasi tipe; cegah dengan deklarasi `void qml_register_types_<URI>();` dan pointer `volatile` ke fungsi itu di kode yang berada di biner yang sama **\[dok\]**.

**Opsi lain untuk logika yang sama:**

| Opsi | Kapan | Catatan |
| --- | --- | --- |
| Modul dinamis di jalur impor | Modul opsional, dipakai banyak aplikasi | Jalur impor harus tepercaya (14.3.5) |
| Modul statis + `Q_IMPORT_QML_PLUGIN` | Aplikasi tunggal | Deploy paling sederhana; tak bisa ditambah tanpa build ulang **\[dok\]** |
| Modul tertanam di executable | Kebanyakan aplikasi | Tanpa plugin sama sekali |
| Modul QML murni (tanpa C++) | Komponen UI saja | Tetap kode yang dieksekusi (JavaScript) |
| `qmlRegisterType` imperatif | Warisan | `qmlls` dapat memberi peringatan palsu |

**Praktik terbaik:**

- Pilih bentuk paling sederhana yang cukup (tertanam → statis → dinamis).
- Untuk modul dinamis, daftarkan jalur impor **eksplisit dan tepercaya**; jangan mengandalkan lingkungan pengguna.
- Pakai `QML_IMPORT_PATH`, bukan `QML2_IMPORT_PATH` yang berstatus usang **\[dok\]**.
- Beri `VERSION` pada modul dan jaga kompatibilitasnya (14.3.4).
- Periksa dengan `QML_IMPORT_TRACE=1` modul mana yang sebenarnya terpakai.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| `module "Ekspor" is not installed` | Jalur impor tidak mencakup modul | `addImportPath` atau `QML_IMPORT_PATH` **\[uji\]** |
| `pengekspor.h: No such file` saat build | Header di subfolder tak ada di include path | `target_include_directories` **\[uji\]** |
| Impor statis gagal | `classname` tak ada di `qmldir`, atau `Q_IMPORT_QML_PLUGIN` terlupa | Gunakan `qt_add_qml_module` dan makro impor **\[dok\]** |
| Tipe tak terdaftar pada build statis | Linker membuang fungsi registrasi | Pointer `volatile` ke `qml_register_types_*` **\[dok\]** |
| Modul yang dimuat bukan yang diharapkan | Urutan jalur impor | Periksa `importPathList()` dan `QML_IMPORT_TRACE` **\[uji\]** |

**Referensi:** [Creating C++ Plugins for QML](https://doc.qt.io/qt-6/qtqml-modules-cppplugins.html) · [Module Definition qmldir Files](https://doc.qt.io/qt-6/qtqml-modules-qmldir.html) · [QML Import Path](https://doc.qt.io/qt-6/qtqml-syntax-imports.html) · [qt\_add\_qml\_module](https://doc.qt.io/qt-6/qt-add-qml-module.html) · [QQmlEngine](https://doc.qt.io/qt-6/qqmlengine.html) · [QQmlEngineExtensionPlugin](https://doc.qt.io/qt-6/qqmlengineextensionplugin.html)

---

### 14.3.2 Antarmuka plugin C++

*Antarmuka yang sempit adalah janji yang bisa ditepati.*

**Apa dan mengapa.** Plugin C++ aplikasi terdiri dari tiga bagian: **kontrak** (antarmuka), **implementasi** (plugin), dan **pemuat** (host). Dokumentasi menyebutnya *low-level API*: definisikan antarmuka (kelas berfungsi virtual murni), umumkan dengan `Q_DECLARE_INTERFACE`, muat dengan `QPluginLoader`, uji dengan `qobject_cast`; di sisi plugin, warisi `QObject` dan antarmuka, tulis `Q_INTERFACES`, dan ekspor dengan `Q_PLUGIN_METADATA` **\[dok\]**.

**Konsep dan filosofi.** Antarmuka adalah bentuk lubang stopkontak; **IID** adalah label tegangannya («Ekspor v1.0»); plugin adalah perangkat yang dicolok; host adalah dindingnya. Aturan merancang antarmuka yang tahan lama:

- Hanya fungsi **virtual murni** dan **destruktor virtual**; tanpa data anggota; tanpa `Q_OBJECT`.
- Tipe parameter dan nilai kembalian sederhana (`QString`, `QByteArray`, `QVariantMap`); hindari melempar eksepsi melintasi batas plugin.
- Satu IID per antarmuka, dan **satu sumber string** untuk IID (satu `#define`).
- Prinsip hak minimum: berikan plugin **objek konteks yang sempit** dari host, bukan akses global.

**Sintaks inti** — `include/iekspor.h`:

```cpp
#pragma once
#include <QByteArray>
#include <QString>
#include <QStringList>
#include <QtPlugin>

#define IEKSPOR_IID "id.contoh.IEkspor/1.0"      // SATU sumber string IID

class IEkspor
{
public:
    virtual ~IEkspor() = default;                   // destruktor virtual wajib
    virtual QString nama() const = 0;
    virtual QByteArray ekspor(const QStringList &baris) const = 0;
};
Q_DECLARE_INTERFACE(IEkspor, IEKSPOR_IID)
```

Plugin (`plugins/plugincsv.h`, ditambah `plugincsv.json`):

```cpp
#pragma once
#include <QObject>
#include "iekspor.h"

class PluginCsv : public QObject, public IEkspor        // QObject harus basis PERTAMA
{
    Q_OBJECT
    Q_PLUGIN_METADATA(IID IEKSPOR_IID FILE "plugincsv.json")
    Q_INTERFACES(IEkspor)
public:
    QString nama() const override { return QStringLiteral("CSV"); }
    QByteArray ekspor(const QStringList &baris) const override { return baris.join(',').toUtf8(); }
};
```

```text
{ "nama": "CSV", "apiMin": 1, "apiMax": 1, "versi": "1.0.0" }        <- plugincsv.json (isi bebas, Anda yang menentukan kuncinya)
```

**Bedah kode, kata per kata:**

- `#define IEKSPOR_IID "..."` — satu string IID yang dipakai dua makro; mencegah salah ketik satu karakter. Gaya yang sama dipakai contoh resmi Qt **\[dok\]**.
- `virtual ~IEkspor() = default;` — destruktor virtual agar menghapus lewat pointer antarmuka aman.
- `= 0` — virtual murni: kelas ini hanya kontrak, tak bisa dibuat.
- `Q_DECLARE_INTERFACE(IEkspor, IEKSPOR_IID)` — mendaftarkan antarmuka ke sistem meta-objek agar `qobject_cast<IEkspor *>` dapat bekerja.
- `class PluginCsv : public QObject, public IEkspor` — plugin adalah `QObject` **dan** implementasi antarmuka.
- `Q_PLUGIN_METADATA(IID ... FILE "...")` — menandai kelas sebagai akar plugin dan menanamkan IID serta berkas JSON ke dalam pustaka.
- `Q_INTERFACES(IEkspor)` — memberi tahu meta-objek bahwa kelas ini mengimplementasikan `IEkspor`. **Tanpa ini `qobject_cast` bernilai null** walau IID benar.
- `override` — pastikan tanda tangan sama persis dengan antarmuka.

Di CMake (lihat 14.3.0): `qt_add_plugin(plugincsv SHARED)` lalu `target_sources`, `target_include_directories`, dan `target_link_libraries(... Qt6::Core)`.

**Metadata yang tertanam, dibaca dengan `QPluginLoader::metaData()` \[uji\]:**

```text
{"IID":"id.contoh.IEkspor/1.0","MetaData":{"apiMax":2,"apiMin":1,"nama":"JSON","versi":"1.0.0"},"archlevel":1,"className":"PluginJson","debug":false,"version":394240}
```

`IID` berasal dari makro; `MetaData` adalah isi berkas JSON Anda; `className` nama kelas plugin; `debug` apakah dibangun mode debug; `version` versi Qt saat build (394240 = `0x60400`, yaitu Qt 6.4.0: yang dibandingkan hanya major dan minor); `archlevel` kolom internal Qt.

**Opsi lain untuk logika yang sama:**

| Pendekatan | Kapan | Catatan |
| --- | --- | --- |
| Antarmuka murni + `QPluginLoader` (ini) | Plugin untuk aplikasi Anda | Kontrak C++ yang kuat; kode berjalan in-process |
| Kelas dasar plugin Qt (`QStylePlugin`, `QImageIOPlugin`, ...) | Memperluas Qt itu sendiri | Direktori dan metadata ditentukan Qt **\[dok\]** |
| Plugin modul QML (14.3.1) | Menambah tipe QML | Dimuat mesin QML |
| Proses terpisah + IPC (JSON lewat stdin/stdout, `QLocalSocket`, D-Bus) | Isolasi, bahasa lain, kode tak tepercaya | Lebih lambat, jauh lebih aman (14.3.5) |
| Ekstensi skrip (QML/JS) | Logika ringan | Tetap kode yang dieksekusi |
| Plugin statis | Tanpa pemuatan runtime | `qt_add_plugin(... STATIC)` dan `Q_IMPORT_PLUGIN` **\[dok\]** |

**Praktik terbaik:**

- Pisahkan antarmuka ke header sendiri yang **dibekukan per versi** (`iekspor.h` tidak boleh berubah setelah dirilis).
- Taruh data yang dibutuhkan keputusan *sebelum load* (nama, `apiMin`, `apiMax`) di metadata JSON (14.3.3).
- Host hanya memberi plugin **kapabilitas** yang dibutuhkan (mis. `QIODevice *` keluaran), bukan pointer ke objek global.
- Plugin tidak boleh mengasumsikan urutan pemuatan atau jumlah instans.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| `qobject_cast` bernilai null padahal plugin termuat | Lupa `Q_INTERFACES`, atau string IID berbeda | Tulis `Q_INTERFACES`; satu `#define` untuk IID |
| Galat moc atau perilaku aneh | `QObject` bukan basis pertama | `class X : public QObject, public IAntarmuka` |
| Build gagal: berkas JSON tidak ditemukan | `FILE` salah lokasi | Taruh JSON di folder header atau include path |
| Plugin ditolak saat dimuat | Dibangun dengan Qt (major.minor) atau mode (debug/release) berbeda | Bangun dengan Qt dan mode yang sama dengan host **\[dok\]** |
| Crash saat memanggil fungsi plugin | Antarmuka berubah tanpa IID baru | Lihat 14.3.4 |

**Referensi:** [How to Create Qt Plugins](https://doc.qt.io/qt-6/plugins-howto.html) · [Q\_DECLARE\_INTERFACE](https://doc.qt.io/qt-6/qtplugin.html#Q_DECLARE_INTERFACE) · [Q\_PLUGIN\_METADATA](https://doc.qt.io/qt-6/qtplugin.html#Q_PLUGIN_METADATA) · [Q\_INTERFACES](https://doc.qt.io/qt-6/qobject.html#Q_INTERFACES) · [qt\_add\_plugin](https://doc.qt.io/qt-6/qt-add-plugin.html) · [Deploying Plugins](https://doc.qt.io/qt-6/deployment-plugins.html)

---

### 14.3.3 `QPluginLoader`

*Periksa dulu sebelum Anda percaya; percayalah hanya pada yang sudah diperiksa.*

**Apa dan mengapa.** `QPluginLoader` memuat plugin dari berkas dan memberi akses ke objek akarnya. Ia juga bisa **membaca metadata tanpa memuat kodenya**, dan perbedaan inilah yang menentukan keamanan pemuat yang baik.

**Konsep dan filosofi.** Memuat pustaka bersama berarti menjalankan **konstruktor statisnya**: kode plugin berjalan begitu `load()` atau `instance()` dipanggil. Maka alur yang benar: *baca metadata dulu, putuskan, baru muat*.

```text
 QPluginLoader loader(path)
      |
      +-- metaData() ---> baca metadata dari berkas, TANPA menjalankan kode plugin     [uji]
      |                  (cek IID, apiMin/apiMax, nama, versi DI SINI)
      |
      +-- instance() / load() ---> kode plugin BERJALAN (konstruktor statis, konstruktor kelas)
                    |
                    +-- qobject_cast<IEkspor *>(akar) ---> pakai antarmuka
      |
      +-- unload() ---> hapus objek akar; bongkar pustaka bila tak ada pemuat lain
```

Fakta dari dokumentasi `QPluginLoader` **\[dok\]**: `instance()` memuat plugin secara implisit; plugin bertahan di memori sampai semua `QPluginLoader` untuk berkas itu memanggil `unload()` atau aplikasi berakhir; **menghancurkan `QPluginLoader` tidak membongkar plugin** kecuali `unload()` dipanggil; nama berkas relatif dicari di `QCoreApplication::libraryPaths()`; `staticInstances()` memberi plugin yang ditautkan statis.

**Sintaks inti** — pola pemuatan (versi lengkap dengan pemeriksaan keamanan ada di 14.3.5):

```cpp
QPluginLoader loader(berkas);                          // belum ada kode plugin yang berjalan
const QJsonObject meta = loader.metaData();            // dibaca dari berkas, tanpa menjalankan kode plugin
if (meta.value(QLatin1String("IID")).toString() != QLatin1String(IEKSPOR_IID))
    return nullptr;                                    // tolak SEBELUM dimuat

QObject *akar = loader.instance();                     // DI SINI kode plugin berjalan
auto *plugin = qobject_cast<IEkspor *>(akar);          // apakah mengimplementasikan antarmuka kita?
if (!plugin)
    qWarning() << loader.errorString();                // alasan penolakan dari Qt

// ... pakai plugin->ekspor(...) ...
loader.unload();                                       // hapus akar dan bongkar pustaka bila memungkinkan
```

**Bedah kode, kata per kata:**

- `QPluginLoader loader(berkas)` — membuat pemuat untuk satu berkas; **tidak memuat**.
- `loader.metaData()` — mengembalikan `QJsonObject` berisi `IID`, `MetaData`, `className`, `version`, `debug`.
- Perbandingan `IID` — keputusan kompatibilitas dibuat dari metadata, yang disediakan plugin itu sendiri (lihat catatan keamanan di bawah).
- `loader.instance()` — memuat pustaka (jika belum) dan membuat objek akar plugin **sekali**; panggilan berikutnya mengembalikan objek yang sama.
- `qobject_cast<IEkspor *>(akar)` — aman terhadap tipe; bernilai `nullptr` bila plugin tidak mengimplementasikan antarmuka (atau lupa `Q_INTERFACES`).
- `loader.errorString()` — pesan galat dari Qt bila pemuatan gagal.
- `loader.unload()` — menghapus objek akar dan membongkar pustaka bila tidak ada pemuat lain yang memakainya.

**Hasil uji \[uji\]:**

- `metaData()` **tidak** menjalankan kode plugin: konstruktor statis plugin belum berjalan setelah metadata dibaca.
- Plugin ber-IID `/0.9` ditolak dari metadata (`IID tidak cocok: id.contoh.IEkspor/0.9`) dan kodenya **tidak pernah berjalan**.
- Sebagai kontras: memanggil `instance()` langsung pada plugin yang sama **menjalankan kodenya** walau `qobject_cast<IEkspor *>` akhirnya bernilai null.
- Plugin sah dimuat; `ekspor({"a","b"})` menghasilkan `["a","b"]` (JSON) dan `a,b` (CSV).
- `unload()` bernilai `true` dan `QPointer` ke objek akar menjadi null.

**Plugin statis** (dari dokumentasi): setelah `qt_add_plugin(... STATIC)` dan `Q_IMPORT_PLUGIN(...)`, semuanya dapat diambil tanpa jalur berkas:

```cpp
const QObjectList statis = QPluginLoader::staticInstances();
for (QObject *p : statis) {
    if (auto *e = qobject_cast<IEkspor *>(p)) daftarkan(e);
}
```

**Opsi lain untuk logika yang sama:**

| Opsi | Kapan | Catatan |
| --- | --- | --- |
| `QPluginLoader` | Plugin berformat Qt (metadata, IID, `qobject_cast`) | Pilihan standar |
| `QLibrary` | Memanggil fungsi C biasa dari pustaka | Tanpa metadata dan tanpa pemeriksaan versi Qt |
| Plugin statis (`staticInstances()`) | Tanpa pemuatan runtime | Tak bisa ditambah tanpa build ulang **\[dok\]** |
| Proses terpisah | Kode tak tepercaya | 14.3.5 |

**Praktik terbaik:**

- **Metadata dulu, muat kemudian.** Putuskan dari IID, `apiMin`/`apiMax`, dan nama sebelum `instance()`.
- Muat plugin **sekali saat start** lewat satu kelas manajer, bukan tersebar di kode.
- Simpan `QPluginLoader` selama plugin dipakai; panggil `unload()` hanya bila semua objek buatan plugin sudah dihapus.
- Catat alasan penolakan (`errorString()`) untuk diagnosis.
- Pemeriksaan di metadata adalah **cek kompatibilitas, bukan cek keamanan**: metadata ditulis plugin itu sendiri **\[dok\]**.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Plugin yang «ditolak» tetap menjalankan kodenya | Memanggil `instance()` sebelum memeriksa metadata | Periksa `metaData()` dulu **\[uji\]** |
| Pointer plugin menggantung | Memakai objek setelah `unload()` | Jangan simpan pointer lewat `unload()`; pakai `QPointer` |
| Plugin tak terbongkar | Menyangka destruktor `QPluginLoader` membongkar | Panggil `unload()` eksplisit **\[dok\]** |
| `Cannot load library` | Dependensi plugin tak ditemukan oleh pemuat dinamis OS | Periksa `ldd`, RPATH, dan `LD_LIBRARY_PATH` **\[dok\]** |
| Galat «tidak kompatibel» | Versi Qt atau mode build berbeda | Bangun ulang plugin dengan Qt yang sama |

**Referensi:** [QPluginLoader](https://doc.qt.io/qt-6/qpluginloader.html) · [QPluginLoader::staticInstances](https://doc.qt.io/qt-6/qpluginloader.html#staticInstances) · [How to Create Qt Plugins — Loading plugins](https://doc.qt.io/qt-6/plugins-howto.html) · [QLibrary](https://doc.qt.io/qt-6/qlibrary.html) · [Q\_IMPORT\_PLUGIN](https://doc.qt.io/qt-6/qtplugin.html#Q_IMPORT_PLUGIN)

---

### 14.3.4 Versi API dan kompatibilitas

*Kompatibilitas adalah janji kepada orang yang belum Anda temui.*

**Apa dan mengapa.** Plugin dibangun terpisah dan sering hidup lebih lama daripada satu rilis host. Bila antarmuka berubah diam-diam, hasilnya bukan galat yang jelas melainkan crash halus. Karena itu kompatibilitas dikelola pada **tiga lapis**.

**Konsep dan filosofi.**

| Lapis | Apa yang diperiksa | Siapa yang memeriksa | Bukti |
| --- | --- | --- | --- |
| 1. Versi Qt dan mode build | `version` (major.minor) dan `debug` di metadata | Qt, saat memuat | `394240 = 0x60400`, `debug:false` **\[uji\]**; plugin dari Qt berbeda ditolak **\[dok\]** |
| 2. Versi antarmuka | Sufiks IID (`/1.0`) | Anda, lewat metadata dan `qobject_cast` | IID `/0.9` ditolak **\[uji\]** |
| 3. Kemampuan | `apiMin`, `apiMax`, `versi` di metadata JSON | Anda, sebelum `instance()` | Dibaca tanpa load **\[uji\]** |

**Aturan menjaga antarmuka** (penalaran ABI: tata letak *vtable* ditentukan urutan fungsi virtual, jadi tidak diuji karena perilakunya tak terdefinisi):

| Perubahan | Dampak | Tindakan |
| --- | --- | --- |
| Menambah fungsi virtual | Ukuran vtable berubah; plugin lama tak punya entri itu | **Antarmuka baru** (`IEkspor2`, IID `/2.0`), bukan menyunting `IEkspor` |
| Menyisipkan, menghapus, atau mengurutkan ulang virtual | Seluruh indeks bergeser | Antarmuka baru |
| Mengubah tanda tangan fungsi | Simbol dan ABI berubah | Antarmuka baru |
| Menambah data anggota di antarmuka | Ukuran objek berubah | Dilarang: antarmuka tanpa data |
| Mengubah makna tanpa mengubah tanda tangan | Kompatibel biner, kontrak rusak | Naikkan IID atau `apiMin` |
| Menambah kunci baru di metadata JSON | Aman bila host mengabaikan kunci asing | Dokumentasikan |

**Sintaks inti** — antarmuka baru **tanpa** menyentuh yang lama (`include/iekspor.h`, tambahan):

```cpp
#define IEKSPOR2_IID "id.contoh.IEkspor/2.0"

class IEkspor2                                   // antarmuka BARU, bukan mengubah yang lama
{
public:
    virtual ~IEkspor2() = default;
    virtual QString nama() const = 0;
    virtual QByteArray ekspor(const QStringList &baris) const = 0;
    virtual QString jenisMime() const = 0;        // tambahan di v2
};
Q_DECLARE_INTERFACE(IEkspor2, IEKSPOR2_IID)
```

Plugin yang melayani **kedua** versi sekaligus:

```cpp
class PluginJson : public QObject, public IEkspor, public IEkspor2
{
    Q_OBJECT
    Q_PLUGIN_METADATA(IID IEKSPOR_IID FILE "pluginjson.json")
    Q_INTERFACES(IEkspor IEkspor2)
public:
    QString nama() const override { return QStringLiteral("JSON"); }
    QByteArray ekspor(const QStringList &baris) const override;
    QString jenisMime() const override { return QStringLiteral("application/json"); }
};
```

Host bernegosiasi: coba versi terbaru dulu, jatuh ke versi lama:

```cpp
if (auto *v2 = qobject_cast<IEkspor2 *>(akar))        // plugin baru
    pakaiV2(v2);
else if (auto *v1 = qobject_cast<IEkspor *>(akar))    // plugin lama
    pakaiV1(v1);
```

**Hasil uji \[uji\]:** plugin JSON (kedua antarmuka) menjawab `qobject_cast<IEkspor2 *>` dengan `jenisMime() == "application/json"`; plugin CSV (hanya v1) menjawab `nullptr` dan tetap dapat dipakai lewat `IEkspor`.

**Bedah kode:** `IEkspor2` — antarmuka terpisah dengan IID `/2.0`; `Q_INTERFACES(IEkspor IEkspor2)` — satu plugin boleh mengumumkan banyak antarmuka; `Q_PLUGIN_METADATA(IID IEKSPOR_IID ...)` — IID di metadata hanyalah antarmuka utama, jadi kemampuan lain diumumkan lewat kunci JSON sendiri (`apiMin`/`apiMax`); `qobject_cast` berurutan — negosiasi saat runtime.

**Versi modul QML.** `qt_add_qml_module(... VERSION 1.0)` menetapkan versi modul; di `qmldir` setiap tipe punya versi (`Tombol 1.0 ...`). Menambah tipe atau properti adalah perubahan kompatibel (tandai `QML_ADDED_IN_VERSION(1, 1)`, lihat 14.1); menghapus atau mengubah makna adalah perubahan *breaking* dan menuntut versi mayor baru ([Semantic Versioning](https://semver.org/)).

**Opsi lain untuk logika yang sama:**

| Strategi | Kelebihan | Kekurangan |
| --- | --- | --- |
| Antarmuka berversi (di atas) | Kuat secara tipe; kompatibel biner | Banyak kelas antarmuka |
| Antarmuka «pesan»: `QVariant panggil(const QString &perintah, const QVariantMap &arg)` | ABI tak pernah berubah; perintah baru ditambah kapan saja | Tipe lemah; validasi manual |
| Negosiasi kemampuan: `virtual QStringList kemampuan() const` | Menambah fitur tanpa IID baru | Perlu disiplin dokumentasi |
| Proses terpisah + protokol berversi | ABI tak relevan | Biaya IPC |

**Praktik terbaik:**

- **Jangan pernah menyunting antarmuka yang sudah dirilis.** Bekukan header per versi (`iekspor_v1.h`) dan tambahkan yang baru.
- Cantumkan `apiMin` dan `apiMax` di metadata; host menolak sebelum load bila di luar rentang.
- Uji **matriks kompatibilitas** di CI: plugin lama terhadap host baru dan sebaliknya.
- Bangun host dan plugin dengan toolchain, Qt, dan mode (debug/release) yang sama; hindari tipe STL melintasi batas bila toolchain bisa berbeda.
- Umumkan masa penghentian (deprecation) sebelum menghapus versi lama.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Crash halus atau perilaku acak | Antarmuka diubah tanpa IID baru (penalaran ABI) | Antarmuka baru + IID baru |
| Plugin lama tiba-tiba ditolak | IID dinaikkan tanpa jalur kompatibilitas | Dukung dua antarmuka selama masa transisi |
| Plugin ditolak oleh Qt | Qt atau mode build berbeda | Bangun ulang dengan Qt dan mode sama |
| Host mengabaikan `apiMin`/`apiMax` | Hanya mengandalkan IID | Periksa metadata sebelum load **\[uji\]** |
| Tipe STL rusak melintasi plugin | Kompiler atau pustaka standar berbeda | Pakai tipe Qt atau C sederhana di batas |

**Referensi:** [How to Create Qt Plugins](https://doc.qt.io/qt-6/plugins-howto.html) · [QPluginLoader](https://doc.qt.io/qt-6/qpluginloader.html) · [Semantic Versioning](https://semver.org/) · [qqmlintegration.h: QML\_ADDED\_IN\_VERSION](https://doc.qt.io/qt-6/qqmlintegration-h.html)

---

### 14.3.5 Keamanan plugin (kode tak tepercaya)

*Kepercayaan itu dirancang, bukan diasumsikan.*

**Apa dan mengapa.** Memuat plugin berarti **menjalankan kode orang lain dengan hak penuh aplikasi Anda**, tanpa isolasi. Dokumentasi `QPluginLoader` bagian *Security considerations* menyatakan: Qt memperlakukan plugin sebagai tepercaya; pengembang dan pihak yang memasang aplikasi wajib memastikan plugin berbahaya tidak bisa ditaruh di lokasi yang akan dimuat; nama berkas relatif dicari di `QCoreApplication::libraryPaths()` (yang mencakup isi `QT_PLUGIN_PATH`, direktori instalasi plugin, dan direktori executable); pustaka yang dibutuhkan plugin diselesaikan oleh pemuat dinamis OS (di Linux dipengaruhi `LD_LIBRARY_PATH`); dan Qt memang memeriksa berkas plugin sebelum memuat, tetapi itu **cek kompatibilitas, bukan cek keamanan**, karena metadata ditulis plugin itu sendiri **\[dok\]**. Validasi dan pemuatan juga **tidak atomik**: berkas, direktori, atau symlink dapat diganti di antara keduanya sehingga biner yang dimuat berbeda dari yang diperiksa **\[dok\]**. Untuk modul QML: *Qt menganggap semua berkas di jalur impor berasal dari sumber tepercaya* **\[dok\]**.

**Konsep dan filosofi.** Kedua dokumentasi itu mengatakan hal yang sama: **Qt tidak menyediakan sandbox**. Karena itu keamanan plugin adalah soal (1) **mengendalikan dari mana plugin dimuat**, (2) **memverifikasi apa yang dimuat**, dan (3) **membatasi apa yang bisa dilakukan** kode yang sudah dimuat. Poin ketiga hanya mungkin bila kode itu berada di **proses lain**.

**Model ancaman:**

| Vektor | Contoh | Kontrol |
| --- | --- | --- |
| Direktori atau berkas plugin dapat ditulis pihak lain | Pengguna lain menaruh atau menimpa `.so` | Kepemilikan root dan izin ketat; periksa saat start **\[uji\]** |
| Berkas diganti setelah diperiksa (TOCTOU) | Tukar berkas antara cek dan load | Direktori yang tak dapat ditulis penyerang **\[dok\]** |
| Variabel lingkungan menggeser jalur cari | `QT_PLUGIN_PATH`, `QML2_IMPORT_PATH` | Tetapkan seluruh daftar jalur sendiri **\[uji\]** |
| Plugin sah dimodifikasi | Berkas dipatch | Daftar izin hash atau tanda tangan **\[uji\]** |
| Metadata palsu | Plugin mengaku IID atau versi apa saja | Metadata bukan bukti keamanan **\[dok\]** |
| Modul QML dari jalur penyerang | Kode QML dan plugin di `qmldir` jahat | Jalur impor tepercaya saja **\[uji\]** |
| Dependensi plugin dibajak | `LD_LIBRARY_PATH`, RPATH | Lingkungan bersih; RPATH terkontrol **\[dok\]** |
| Kode pihak ketiga yang memang tak tepercaya | Plugin dari marketplace | Proses terpisah dalam sandbox OS **\[uji\]** |

**Hasil uji \[uji, Qt 6.4.2\]:**

- `metaData()` **tidak** menjalankan kode plugin; `instance()` **menjalankannya** walau plugin akhirnya ditolak (bukti: variabel yang diset konstruktor statis plugin hanya muncul setelah `instance()`).
- Direktori `QT_PLUGIN_PATH` yang **ada** ditaruh di **urutan pertama** `libraryPaths()`; direktori yang tidak ada diabaikan.
- Entri `QML2_IMPORT_PATH` berada **sebelum** jalur QML sistem Qt. Modul palsu di `/tmp/jahat` yang diletakkan lebih dulu **menang**, dan kode QML-nya berjalan.
- `addImportPath(jalurSah)` menaruh jalur Anda di urutan pertama sehingga modul sah menang walau env penyerang ada; `setImportPathList(daftarPutih)` membuat env penyerang diabaikan sepenuhnya.
- `QCoreApplication::setLibraryPaths(...)` yang dipanggil **sebelum** `QGuiApplication` dibuat menyingkirkan `QT_PLUGIN_PATH` penyerang; direktori executable ditambahkan kembali oleh Qt saat aplikasi dibuat.
- `Qt::AA_PluginApplication`: dokumentasi terbaru menyebut ia menghilangkan jalur dari lingkungan, tetapi di Qt 6.4.2 **tidak berefek** pada uji saya. Jangan jadikan satu-satunya pertahanan; uji di versi Anda.
- Izin: direktori `0777` dan berkas `0666` ditolak; berkas milik root `0644` di direktori `0755` diterima. Berkas yang diubah satu byte ditolak oleh daftar hash **sebelum** dimuat.

**Sintaks inti** — pemuat berlapis (Unix/Linux; `QFileInfo::ownerId()` dan `geteuid()`):

```cpp
#include <QCryptographicHash>
#include <QDir>
#include <QFile>
#include <QFileInfo>
#include <QJsonObject>
#include <QPluginLoader>
#include <QSet>
#include <unistd.h>                                   // geteuid()
#include "iekspor.h"

static bool izinAman(const QFileInfo &fi)             // untuk berkas maupun direktori
{
    if (fi.permissions() & (QFileDevice::WriteGroup | QFileDevice::WriteOther))
        return false;                                  // bisa ditulis grup atau lain: tolak
    const uint uid = fi.ownerId();
    return uid == 0 || uid == geteuid();               // pemilik root atau pengguna proses ini
}

static bool jalurAman(const QString &berkas)          // berkas dan SELURUH rantai direktori sampai /
{
    const QString kanonik = QFileInfo(berkas).canonicalFilePath();   // selesaikan symlink
    if (kanonik.isEmpty() || !izinAman(QFileInfo(kanonik)))
        return false;
    QDir d = QFileInfo(kanonik).absoluteDir();
    while (true) {
        if (!izinAman(QFileInfo(d.absolutePath())))
            return false;
        if (d.isRoot())
            break;
        d.cdUp();
    }
    return true;
}

static QByteArray sha256(const QString &path)
{
    QFile f(path);
    if (!f.open(QIODevice::ReadOnly))
        return {};
    return QCryptographicHash::hash(f.readAll(), QCryptographicHash::Sha256).toHex();
}

struct Hasil { IEkspor *plugin = nullptr; QString alasan; };

static Hasil muatAman(QPluginLoader &pl, const QString &berkas, const QSet<QByteArray> &izinHash)
{
    if (!jalurAman(berkas))                            // 1. lokasi dan izin
        return {nullptr, QStringLiteral("jalur tidak aman (izin atau pemilik)")};
    if (!izinHash.contains(sha256(berkas)))            // 2. sidik jari ada di daftar izin
        return {nullptr, QStringLiteral("hash tidak ada di daftar izin")};
    pl.setFileName(berkas);
    const QJsonObject meta = pl.metaData();            // 3. metadata: tanpa menjalankan kode plugin
    if (meta.value(QStringLiteral("IID")).toString() != QLatin1String(IEKSPOR_IID))
        return {nullptr, QStringLiteral("IID tidak cocok")};
    QObject *o = pl.instance();                        // 4. BARU di sini kode plugin berjalan
    auto *p = qobject_cast<IEkspor *>(o);
    if (!p)
        return {nullptr, pl.errorString()};
    return {p, {}};
}
```

**Bedah kode, kata per kata:**

- `izinAman` — menolak bila grup atau pihak lain boleh menulis (`WriteGroup`, `WriteOther`) dan bila pemilik bukan root atau pengguna proses ini (`ownerId()` dibandingkan `geteuid()`).
- `canonicalFilePath()` — mengurai symlink menjadi jalur sebenarnya agar pemeriksaan menyasar berkas yang benar-benar akan dimuat.
- Loop `cdUp()` — memeriksa **setiap direktori induk** sampai `/`: berkas root-only di dalam direktori yang bisa ditulis orang lain tetap dapat diganti.
- `QCryptographicHash::Sha256` — sidik jari isi berkas; dibandingkan dengan **daftar izin** yang dipasang bersama aplikasi (milik root, tak dapat ditulis).
- `pl.metaData()` — langkah 3 sengaja **sebelum** `instance()` agar plugin yang ditolak tidak sempat berjalan.
- `pl.instance()` — satu-satunya baris yang menjalankan kode plugin.
- Urutan 1→2→3→4 adalah urutan **dari yang paling murah dan paling aman**; tiap langkah menolak lebih awal.
- Celah yang tersisa: jeda antara hash dan `instance()` **\[dok\]**. Karena seluruh rantai direktori hanya dapat ditulis root, penyerang tanpa hak root tidak bisa memanfaatkannya.

**Mengeraskan lingkungan pencarian:**

```cpp
// SEBELUM QGuiApplication dibuat: tetapkan SELURUH daftar jalur plugin Qt
QCoreApplication::setLibraryPaths({ QLibraryInfo::path(QLibraryInfo::PluginsPath) });
QGuiApplication app(argc, argv);

QQmlEngine engine;
engine.setImportPathList({ direktoriTepercaya,
                           QStringLiteral("qrc:/qt-project.org/imports"),
                           QLibraryInfo::path(QLibraryInfo::QmlImportsPath) });   // abaikan lingkungan pengguna
```

**Bedah kode:** `setLibraryPaths(...)` — mengganti daftar jalur plugin Qt dengan daftar Anda; efektif bila dipanggil **sebelum** objek aplikasi dibuat **\[uji\]**. `setImportPathList(...)` — mengganti **seluruh** daftar jalur impor QML (bukan menambah), sehingga `QML2_IMPORT_PATH` dan `QML_IMPORT_PATH` tak berpengaruh **\[uji\]**. `qrc:/qt-project.org/imports` dipertahankan karena memuat modul bawaan yang disematkan Qt.

**Kode tak tepercaya: proses terpisah dan sandbox OS.** Bila plugin berasal dari pihak yang tidak Anda percayai, jangan muat in-process. Bagi menjadi dua proses: UI yang tidak memuat plugin, dan *plugin-host* kecil yang memuatnya di dalam sandbox, berkomunikasi lewat protokol sederhana.

```text
 +--------------------------+   stdin/stdout (satu JSON per baris)   +--------------------------------+
 | HOST (UI, hak pengguna)  | <------------------------------------> | plugin-host (proses anak)      |
 | TIDAK memuat plugin      |                                        | memuat plugin tak tepercaya    |
 | memvalidasi setiap balasan|                                       | di dalam SANDBOX OS            |
 +--------------------------+                                        +--------------------------------+
```

Sandbox dengan `bubblewrap` (bentuk ini saya jalankan di Ubuntu; **di dalam sandbox `/home` dan `/root` tidak ada**, jadi plugin tak bisa membaca berkas pengguna **\[uji\]**; `--unshare-all` juga membuat namespace jaringan baru **\[dok\]**):

```bash
bwrap --unshare-all --die-with-parent \
      --ro-bind /usr /usr \
      --symlink usr/lib /lib --symlink usr/lib /lib64 --symlink usr/bin /bin \
      --proc /proc --dev /dev --tmpfs /tmp \
      --ro-bind /opt/aplikasi/plugin-host /opt/aplikasi/plugin-host \
      --ro-bind /opt/aplikasi/plugins /opt/aplikasi/plugins \
      /opt/aplikasi/plugin-host --plugin /opt/aplikasi/plugins/libpluginjson.so
```

**Bedah kode:** `--unshare-all` — namespace baru untuk user, IPC, PID, jaringan, UTS, cgroup. `--die-with-parent` — sandbox mati bila host mati. `--ro-bind /usr /usr` — `/usr` terlihat tetapi hanya-baca. `--symlink usr/lib /lib` dan kawan-kawan — tata letak Arch (`/lib` dan `/lib64` menunjuk ke `usr/lib`; di Ubuntu `lib64` berada di `usr/lib64`) **\[dok: Arch Wiki\]**. `--proc`, `--dev`, `--tmpfs /tmp` — sistem berkas minimum. Dua `--ro-bind` terakhir — hanya program dan plugin itu yang terlihat, hanya-baca. Seluruh `/home` tidak di-*mount*, jadi tidak ada. Isi `plugin-host` (memuat satu plugin dan menjawab perintah JSON) **\[belum diuji lokal\]**.

Alternatif tanpa alat tambahan: opsi pengerasan systemd **\[dok: Arch Wiki Systemd/Sandboxing, belum diuji lokal\]**:

```bash
systemd-run --user --pty -p NoNewPrivileges=yes -p PrivateTmp=yes \
            -p ProtectSystem=strict -p ProtectHome=yes -p PrivateNetwork=yes \
            /opt/aplikasi/plugin-host --plugin /opt/aplikasi/plugins/libpluginjson.so
systemd-analyze security                  # skor pengerasan unit layanan
```

Catatan untuk **modul QML**: kode QML itu sendiri tidak dapat membaca atau menulis berkas lokal lewat `XMLHttpRequest` kecuali variabel `QML_XHR_ALLOW_FILE_READ` atau `QML_XHR_ALLOW_FILE_WRITE` bernilai 1 (galatnya menyebut variabel itu) **\[dok, sumber Qt\]**. Jangan menyalakannya untuk QML yang tidak Anda tulis sendiri.

**Lapisan pertahanan (kegunaan setiap lapis):**

| Lapisan | Mengatasi | Bukti |
| --- | --- | --- |
| Plugin di direktori milik root, tak dapat ditulis grup atau lain | Penimpaan berkas, TOCTOU | **\[uji, dok\]** |
| `setLibraryPaths` dan `setImportPathList` | Pembajakan lewat lingkungan | **\[uji\]** |
| Daftar izin hash atau tanda tangan | Plugin yang dimodifikasi | **\[uji\]** |
| Metadata dibaca sebelum load | Eksekusi kode plugin yang akan ditolak | **\[uji\]** |
| Muat saat start, bukan dari input pengguna | Pemuatan plugin sembarang | Praktik |
| Kurangi hak sebelum memuat | Dampak bila plugin jahat | Praktik |
| Proses terpisah + sandbox | Kode tak tepercaya | **\[uji\]** (isolasi berkas) |
| Audit: `QT_DEBUG_PLUGINS`, `strace -e openat` | Mendeteksi pemuatan tak terduga | **\[dok\]** |
| Rantai pasok: build dapat direproduksi, versi dipin, rilis bertanda tangan | Plugin tercemar di sumbernya | Praktik |

**Opsi lain untuk logika yang sama:**

| Pilihan | Kelebihan | Kekurangan |
| --- | --- | --- |
| Hash di daftar izin | Sederhana, tanpa infrastruktur | Perlu diperbarui tiap rilis plugin |
| Tanda tangan digital (mis. GnuPG atau minisign) | Plugin baru tanpa ubah daftar | Perlu manajemen kunci **\[belum diuji lokal\]** |
| Proses terpisah + IPC | Isolasi terkuat | Lebih lambat; desain protokol |
| Plugin statis | Tak ada pemuatan runtime | Tak bisa ditambah tanpa build ulang |
| Skrip dengan antarmuka sempit | Tak ada kode native | Tetap perlu sandbox bila tak tepercaya |

**Praktik terbaik:**

- Anggap **semua** plugin dinamis berbahaya sampai terbukti sebaliknya; rancang sistem agar kerusakannya terbatas.
- Muat plugin dari **satu direktori** yang Anda tetapkan, bukan dari `libraryPaths()` bawaan atau input pengguna.
- Jangan menghormati `QT_PLUGIN_PATH`, `QML2_IMPORT_PATH`, atau `LD_LIBRARY_PATH` pada aplikasi berhak tinggi.
- Periksa metadata **sebelum** `instance()`; jangan percaya metadata sebagai bukti keamanan.
- Catat setiap plugin yang dimuat (nama, hash, jalur) untuk audit.
- Bila plugin berasal dari luar, gunakan proses terpisah dan sandbox; jalankan sandbox dengan hak serendah mungkin.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Plugin tak tepercaya berjalan dengan hak penuh | Dimuat in-process | Proses terpisah + sandbox |
| Plugin ditolak tetapi sudah menjalankan kode | `instance()` dipanggil sebelum pemeriksaan | Metadata dan hash dulu **\[uji\]** |
| Modul QML palsu terpakai | Env `QML2_IMPORT_PATH` berada sebelum jalur sistem | `setImportPathList` **\[uji\]** |
| Plugin Qt dari direktori penyerang | `QT_PLUGIN_PATH` yang ada dipasang di depan | `setLibraryPaths` sebelum aplikasi dibuat **\[uji\]** |
| Memuat plugin dari direktori yang bisa ditulis pengguna lain | Izin longgar | Pemeriksaan `jalurAman` **\[uji\]** |
| Menyangka cek metadata adalah cek keamanan | Metadata ditulis plugin sendiri | Tambahkan hash atau tanda tangan **\[dok\]** |
| Mengandalkan `AA_PluginApplication` | Tak berefek di Qt 6.4.2 | Pertahanan eksplisit di atas **\[uji\]** |

**Referensi:** [QPluginLoader — Security considerations](https://doc.qt.io/qt-6/qpluginloader.html) · [QML Import Path](https://doc.qt.io/qt-6/qtqml-syntax-imports.html) · [QQmlEngine](https://doc.qt.io/qt-6/qqmlengine.html) · [QCoreApplication](https://doc.qt.io/qt-6/qcoreapplication.html) · [Deploying Plugins](https://doc.qt.io/qt-6/deployment-plugins.html) · [Bubblewrap (Arch Wiki)](https://wiki.archlinux.org/title/Bubblewrap) · [bwrap(1)](https://man.archlinux.org/man/extra/bubblewrap/bwrap.1.en) · [Systemd/Sandboxing (Arch Wiki)](https://wiki.archlinux.org/title/Systemd/Sandboxing) · [systemd.exec(5)](https://www.freedesktop.org/software/systemd/man/systemd.exec.html)

---

### 14.3.6 Kapan tidak memakai plugin

*Kearifan seorang insinyur: tahu kapan tidak menambah mekanisme.*

**Apa dan mengapa.** Plugin adalah **biaya**: ABI yang rapuh (14.3.4), penempatan dan izin berkas (Modul 13.3), risiko keamanan (14.3.5), debugging lintas modul, dan waktu start. Gunakan plugin hanya bila ada **manfaat terukur**. Kesalahan umum dari kurikulum, «plugin untuk hal yang cukup dengan modul statis», lahir dari melewatkan pertanyaan ini.

**Konsep dan filosofi.** Prinsip *monolitik, modular, abstrak, dan terkendali*: **satu biner dengan modul berantarmuka jelas** (*modular monolith*) memberi hampir semua manfaat modularitas tanpa biaya plugin. Ekstensibilitas runtime ditambahkan hanya pada titik yang benar-benar membutuhkannya.

Tiga pertanyaan penentu:

| Pertanyaan | Jika jawabannya «tidak» |
| --- | --- |
| 1. Adakah pihak yang harus menambah fitur **tanpa membangun ulang** aplikasi dan di luar jadwal rilis Anda? | Tak perlu plugin dinamis |
| 2. Perlukah **memisahkan** dependensi yang berat, opsional, atau berlisensi berbeda? | Tak perlu memisahkan ke pustaka dinamis |
| 3. Dapatkah Anda **menjamin saluran distribusi tepercaya** (izin, hash atau tanda tangan, 14.3.5)? | Jangan memuat plugin dinamis dari luar |

```text
 Perlu ekstensibilitas?
 |
 +-- Hanya tim Anda yang menambah fitur, ikut satu rilis? ----------------> MODUL STATIS: pustaka + antarmuka dalam satu build
 |
 +-- Pihak lain menambah fitur, kode TEPERCAYA, rilis berbeda? ----------> PLUGIN DINAMIS (QPluginLoader atau modul QML) + 14.3.5
 |
 +-- Pihak lain, kode TAK tepercaya? ------------------------------------> PROSES TERPISAH + sandbox + protokol (bukan plugin in-process)
 |
 +-- Hanya perilaku atau konfigurasi sederhana? -------------------------> DATA (JSON, TOML) atau skrip terbatas, bukan kode native
```

**Sintaks inti — modular monolith.** Modul-modul didaftarkan ke registri di dalam satu biner; kontraknya tetap `IEkspor` yang sama **\[belum diuji lokal\]**:

```cpp
#include <QHash>
#include <functional>
#include <memory>
#include "iekspor.h"

class RegistriEkspor
{
public:
    using Pabrik = std::function<std::unique_ptr<IEkspor>()>;
    static RegistriEkspor &instans() { static RegistriEkspor r; return r; }

    void daftar(const QString &nama, Pabrik pabrik) { m_pabrik.insert(nama, std::move(pabrik)); }
    std::unique_ptr<IEkspor> buat(const QString &nama) const
    {
        const auto it = m_pabrik.constFind(nama);
        return it == m_pabrik.constEnd() ? nullptr : it.value()();
    }

private:
    QHash<QString, Pabrik> m_pabrik;
};
```

**Bedah kode:** `Pabrik` — fungsi yang membuat implementasi baru. `instans()` — satu registri untuk seluruh aplikasi. `daftar` — modul mendaftarkan dirinya saat start (dari kode aplikasi, bukan dari berkas luar). `buat` — meminta objek berdasarkan nama; mengembalikan `nullptr` bila tak ada. `std::unique_ptr<IEkspor>` — kepemilikan jelas, destruktor virtual pada antarmuka membuat penghapusan aman.

**Opsi lain untuk logika yang sama:**

| Bentuk | Kelebihan | Kekurangan | Kapan |
| --- | --- | --- | --- |
| Modul atau pustaka statis + antarmuka | Tanpa ABI dinamis, aman, mudah di-debug | Tak bisa ditambah tanpa build ulang | **Default** |
| Plugin statis (`qt_add_plugin(... STATIC)`) | Mekanisme plugin Qt tanpa pemuatan runtime | Tetap perlu build ulang | Ingin pola plugin tanpa risiko runtime |
| Plugin dinamis | Dapat ditambah tanpa build ulang | ABI, deploy, dan risiko keamanan | Ekosistem pihak ketiga tepercaya |
| Proses terpisah | Isolasi kuat, bahasa bebas | Overhead IPC | Kode tak tepercaya |
| Skrip atau data | Aman dan mudah | Terbatas kemampuannya | Konfigurasi dan perilaku sederhana |

Catatan lisensi: bentuk penautan (statis atau dinamis) dapat memengaruhi kewajiban lisensi Qt di bawah LGPL. Periksa lisensi sebelum memutuskan (dibahas di Modul 14.7).

**Praktik terbaik:**

- Mulai dari modul statis; naik ke plugin dinamis hanya dengan alasan tertulis (siapa yang menambah, dan mengapa tanpa rebuild).
- Bila memakai plugin, tulis **kontrak, aturan versi, dan model kepercayaan** sebelum menulis kode pemuat.
- Pertahankan jalur *keluar*: rancang antarmuka sehingga implementasi bisa dipindah dari plugin ke modul statis atau ke proses terpisah tanpa mengubah pemakai.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Plugin hanya satu-satunya implementasi dan tak pernah ditambah pihak lain | Ekstensibilitas spekulatif | Jadikan modul statis |
| Deploy rumit dan sering rusak (jalur, versi Qt) | Plugin untuk hal yang tak perlu dipisah | Statiskan, atau paketkan sebagai satu kesatuan (Modul 13.3) |
| Kode pihak ketiga mengakses seluruh sistem | Plugin in-process untuk kode tak tepercaya | Proses terpisah dan sandbox (14.3.5) |

**Referensi:** [How to Create Qt Plugins — static plugins](https://doc.qt.io/qt-6/plugins-howto.html) · [qt\_import\_plugins](https://doc.qt.io/qt-6/qt-import-plugins.html) · [Deploying Plugins](https://doc.qt.io/qt-6/deployment-plugins.html)

---

## Penutup Modul 14.3

### Terminologi esensial

| Istilah | Arti singkat |
| --- | --- |
| Plugin | Kode yang dimuat saat runtime untuk memperluas aplikasi atau Qt |
| Plugin modul QML | Plugin yang dimuat mesin QML saat `import`, mendaftarkan tipe |
| Plugin C++ aplikasi | Plugin yang dimuat kode Anda lewat `QPluginLoader` |
| `QPluginLoader` | Kelas pemuat plugin berformat Qt; membaca metadata dan memberi objek akar |
| `Q_DECLARE_INTERFACE` | Mengumumkan antarmuka (dan IID-nya) ke sistem meta-objek |
| `Q_PLUGIN_METADATA` | Menandai kelas akar plugin dan menanamkan IID serta berkas JSON |
| `Q_INTERFACES` | Menyatakan kelas mengimplementasikan antarmuka tertentu |
| IID | Pengenal antarmuka berversi, mis. `id.contoh.IEkspor/1.0` |
| Metadata JSON | Data yang ditanam plugin dan dapat dibaca sebelum dimuat |
| Objek akar (root component) | Instans pertama yang dibuat dari plugin saat dimuat |
| Plugin statis | Plugin yang ditautkan ke biner; diambil lewat `Q_IMPORT_PLUGIN` atau `Q_IMPORT_QML_PLUGIN` |
| `qmldir` | Berkas daftar isi modul QML (nama, plugin, tipe, versi) |
| Jalur impor (import path) | Daftar direktori tempat mesin QML mencari modul |
| Library path | Daftar direktori tempat Qt mencari plugin |
| ABI | Kontrak biner: tata letak objek, vtable, konvensi pemanggilan |
| TOCTOU | Celah antara pemeriksaan dan pemakaian, tempat berkas dapat diganti |
| Daftar izin (allowlist) | Daftar hash atau identitas plugin yang boleh dimuat |
| Sandbox | Pembatasan hak sebuah proses oleh OS (namespace, seccomp, dan lain-lain) |
| Proses terpisah (out-of-process) | Menjalankan kode asing di proses lain dan berbicara lewat IPC |
| Hak minimum (least privilege) | Memberi hanya akses yang dibutuhkan |
| Permukaan serangan | Semua yang dapat disentuh pihak luar |

### Latihan 15 menit (dari kurikulum)

**Tugas.** Rancang (di atas kertas) antarmuka plugin untuk fitur ekspor di proyek Anda dan tentukan aturan versinya.

**Contoh jawaban:**

- **Antarmuka** `IEkspor` v1.0, IID `id.contoh.IEkspor/1.0`: `nama()` dan `ekspor(const QStringList &) const`. Tanpa data anggota, destruktor virtual.
- **Metadata JSON** tiap plugin: `nama`, `versi`, `apiMin`, `apiMax`.
- **Aturan versi:** (1) header antarmuka dibekukan per versi; perubahan apa pun pada fungsi virtual menghasilkan antarmuka baru (`IEkspor2`, IID `/2.0`); (2) `apiMin` dan `apiMax` menyatakan rentang API host yang didukung plugin, host menolak di luar rentang **sebelum** load; (3) fitur opsional baru ditambahkan lewat `kemampuan()` pada antarmuka berikutnya; (4) plugin dibangun dengan Qt dan mode build yang sama; (5) versi lama didukung sedikitnya dua rilis mayor setelah pengumuman penghentian.
- **Aturan keamanan:** direktori `/usr/lib/<app>/plugins` milik root `0755`, berkas `0644`; daftar hash di `/usr/share/<app>/plugins.allow` milik root; metadata dibaca sebelum `instance()`; plugin pihak ketiga hanya lewat proses terpisah di sandbox.
- **Uji cepat:** jalankan `lab143`, ubah satu byte pada salinan plugin lalu lihat penolakan hash; ubah IID lalu lihat penolakan sebelum kode berjalan.

**Tantangan opsional:** tambahkan `IEkspor2` ke plugin CSV dan buat host memilih versi tertinggi; tulis `plugin-host` kecil yang memuat satu plugin dan menjawab perintah JSON di stdin, lalu jalankan di bawah `bwrap`.

### Cek pemahaman, dengan jawaban

1. **Mengapa direktori plugin harus dilindungi dari penulisan oleh pihak lain?** Karena memuat plugin berarti menjalankan kodenya dengan hak aplikasi: siapa pun yang dapat menaruh atau menimpa `.so` di direktori yang dicari mendapat eksekusi kode. Qt hanya memeriksa kompatibilitas, bukan asal-usul, dan pemeriksaan dengan pemuatan tidak atomik **\[dok\]**. Pada uji, direktori `0777` dan berkas `0666` ditolak **\[uji\]**.
2. **Mengapa membaca `metaData()` sebelum `instance()`?** `instance()` menjalankan kode plugin (konstruktor statis) walau plugin akhirnya ditolak **\[uji\]**; `metaData()` tidak.
3. **Mengapa tidak boleh menambah fungsi virtual ke `IEkspor` yang sudah dirilis?** Tata letak vtable berubah sehingga plugin lama dan host baru tidak sepakat; buat antarmuka baru dengan IID baru (penalaran ABI).
4. **Apa risiko `QML2_IMPORT_PATH` dan `QT_PLUGIN_PATH` pada aplikasi berhak tinggi?** Keduanya menggeser pencarian: modul QML atau plugin penyerang dimuat lebih dulu **\[uji\]**. Tetapkan seluruh daftar dengan `setImportPathList` dan `setLibraryPaths`.
5. **Kapan plugin statis lebih tepat daripada dinamis?** Bila tak perlu menambah fitur tanpa build ulang: deploy lebih sederhana dan permukaan serangan lebih kecil **\[dok\]**.
6. **Mengapa kode plugin tak tepercaya harus berjalan di proses terpisah?** Qt tidak menyediakan sandbox; plugin in-process berhak penuh. Pembatasan hanya bisa diterapkan OS pada proses **\[dok, uji\]**.
7. **Apa beda cek metadata dan cek keamanan?** Metadata ditulis plugin itu sendiri sehingga hanya menjawab kompatibilitas; keamanan butuh asal-usul yang dapat diverifikasi (izin, hash, tanda tangan) **\[dok\]**.
8. **Kapan sebaiknya tidak memakai plugin?** Bila hanya tim Anda yang menambah fitur dalam satu rilis: pakai modul statis berantarmuka.

### Jembatan ke modul berikutnya

- **14.4:** pustaka UI dikemas sebagai modul QML (dinamis, statis, atau tertanam) dengan versi dan aturan kompatibilitas dari 14.3.4.
- **14.5:** latihan membaca source Qt: `qpluginloader.cpp` dan `qqmlimport.cpp` menjelaskan persis cara plugin dan jalur impor diproses.
- **14.6:** mengenali jalur ekstensi (plugin, modul, registrasi) yang sudah ada di proyek asing sebelum menambah mekanisme baru.

### Catatan versi

| Hal | Keterangan | Sumber |
| --- | --- | --- |
| `qrc:/qt/qml` dalam jalur impor bawaan | Sejak Qt 6.5 | **\[dok\]** |
| `QML2_IMPORT_PATH` | Usang; gunakan `QML_IMPORT_PATH` | **\[dok\]** |
| `Qt::AA_PluginApplication` menghilangkan jalur lingkungan | Tercantum di dokumentasi terbaru; tidak berefek di Qt 6.4.2 | **\[dok, uji\]** |
| `qt_add_plugin`, `Q_IMPORT_QML_PLUGIN`, `QPluginLoader`, `setImportPathList`, `setLibraryPaths` | Bekerja seperti dijelaskan di Qt 6.4.2 | **\[uji\]** |
| Seluruh uji | Qt 6.4.2, Linux (Ubuntu 24.04) | **\[uji\]** |

### Referensi utama modul

[How to Create Qt Plugins](https://doc.qt.io/qt-6/plugins-howto.html) · [QPluginLoader](https://doc.qt.io/qt-6/qpluginloader.html) · [Creating C++ Plugins for QML](https://doc.qt.io/qt-6/qtqml-modules-cppplugins.html) · [Module Definition qmldir Files](https://doc.qt.io/qt-6/qtqml-modules-qmldir.html) · [QML Import Path](https://doc.qt.io/qt-6/qtqml-syntax-imports.html) · [qt\_add\_plugin](https://doc.qt.io/qt-6/qt-add-plugin.html) · [qt\_add\_qml\_module](https://doc.qt.io/qt-6/qt-add-qml-module.html) · [Deploying Plugins](https://doc.qt.io/qt-6/deployment-plugins.html) · [Bubblewrap (Arch Wiki)](https://wiki.archlinux.org/title/Bubblewrap) · [Systemd/Sandboxing (Arch Wiki)](https://wiki.archlinux.org/title/Systemd/Sandboxing)

---

*Anda kini bisa membuat aplikasi yang dapat diperluas, dan tahu kapan sebaiknya tidak. Terus berevolusi.*

**Status:** Modul 14.3 selesai. Menunggu konfirmasi Anda untuk melanjutkan ke **Modul 14.4 — Membangun Pustaka UI dan Design System**.

---

## Modul 14.4 — Membangun Pustaka UI dan Design System

**Cara verifikasi modul ini.** Saya membangun proyek lab `lab144` (Qt 6.4.2): modul QML `Pustaka` berisi dua singleton token (`Palet`, `Tema`) dan tiga komponen (`Tombol`, `Kartu`, `Lencana`); **24 tes Qt Quick Test** (14 tes fungsi ditambah init dan cleanup bawaan) dijalankan dengan `qmltestrunner`; pemeriksaan aksesibilitas lewat `QAccessible` di C++; galeri dirender terang dan gelap lalu **gambarnya saya periksa**; `qmllint`, lint nilai mentah dengan `rg`, serta alat snapshot dan diff API berbasis `qmldom`. Label sama: **\[uji\]**, **\[dok\]** (dokumentasi Qt 6.12), **\[belum diuji lokal\]**.

### Daftar isi modul

1. **14.4.0** Lab: proyek pustaka dan alat pemeriksa *(TAMBAHAN)*
2. **14.4.1** Prinsip desain API — `required property`, default property, kebergantungan
3. **14.4.2** Modul pustaka dan token — tiga tingkat token, singleton, lint nilai mentah
4. **14.4.3** Aksesibilitas bawaan — keyboard, fokus, `Accessible`, kontras
5. **14.4.4** Tes per komponen — Qt Quick Test, tes token, tes visual
6. **14.4.5** Dokumentasi dan galeri contoh — halaman per komponen, galeri, API otomatis
7. **14.4.6** Versi dan pensiun fitur — semver, *breaking change*, `@Deprecated`, diff API
8. **14.4.7** Peta keputusan pustaka UI *(TAMBAHAN)*
9. **Penutup**: terminologi, latihan, cek pemahaman, referensi

### Audit singkat sebelum memulai

| # | Lokasi | Temuan | Tindakan |
| --- | --- | --- | --- |
| 1 | Tabel, baris Tema | «Token di singleton (Modul 5.3)» benar. Temuan uji: bila token dikelompokkan di dalam `QtObject` bersarang, `qmllint` memberi peringatan bahwa properti token tidak ditemukan pada tipe `QObject` (tipe statis hilang) **\[uji\]** | Pakai **dua singleton** (primitif dan semantik); dibahas di 14.4.2 |
| 2 | Tabel, baris Tes | «Satu berkas per komponen» baik. Belum ada tes untuk **token** (kontras warna) dan tes **visual** (piksel) | Ditambahkan di 14.4.4 |
| 3 | Tabel, baris Versi dan Cek pemahaman | Pertanyaan «apa itu *breaking change* pada komponen UI» belum punya definisi. Pada UI ada tiga jenis: API, perilaku, **visual** (ukuran implisit, warna token) | Didefinisikan di 14.4.6, lengkap dengan alat diff API otomatis |
| 4 | Daftar isi | Belum ada mekanisme pensiun fitur. `@Deprecated` ternyata didukung engine dan `qmllint` di Qt 6.4.2 **\[uji\]** | Dibahas di 14.4.6 |
| 5 | Kesalahan umum | Tiga butir benar. Tambahan dari uji: token disimpan di variabel JS, nilai mentah di komponen, kontras tak teruji, status «nonaktif» tak memakai `enabled` | Ditambahkan ke tabel kesalahan |
| 6 | Latihan | Baik; saya sertakan contoh jawaban lengkap | Di Penutup |

### Pembaruan daftar kurikulum Modul 14.4 (TAMBAHAN)

```text
14.4.0 Lab: proyek pustaka dan alat pemeriksa (baru) · 14.4.1 Prinsip desain API (required, default property, kebergantungan) · 14.4.2 Modul pustaka dan token (tiga tingkat token, singleton, lint nilai mentah) · 14.4.3 Aksesibilitas bawaan (Accessible, keyboard, kontras) · 14.4.4 Tes per komponen (Qt Quick Test, tes token, tes visual) · 14.4.5 Dokumentasi dan galeri contoh (halaman per komponen, galeri, API otomatis) · 14.4.6 Versi dan pensiun fitur (semver, breaking change, @Deprecated, diff API) · 14.4.7 Peta keputusan pustaka UI (baru)
```

### Deskripsi konkret dan peran dalam kurikulum

Modul ini mengubah komponen-komponen lepas menjadi **produk**: pustaka yang dipakai banyak aplikasi dengan API stabil, tema terpusat, aksesibilitas bawaan, tes, dokumentasi, dan aturan versi. Ia adalah sintesis: Modul 5.1 (komponen sebagai API) dan 5.3 (tema dan singleton) memberi bahan; 9.2 (style Controls) dan 9.4 (aksesibilitas) memberi syarat; 12.3 dan 12.4 memberi tes; 14.1 dan 14.3 memberi tipe berkualitas dan cara mengemasnya.

### Konsep kunci dan filosofi

Pustaka UI adalah toko perabot dengan katalog: pembeli (pengembang lain) memilih dari katalog dan tidak membongkar pabrik. Katalog yang berubah-ubah merugikan semua pembeli. Karena itu setiap keputusan di modul ini menjawab: *apa yang dijanjikan kepada pemakai, dan bagaimana janji itu dijaga otomatis?*

```text
 APLIKASI
    |  import Pustaka
    v
 KOMPONEN  (Tombol, Kartu, Lencana)   <- API STABIL: properti masuk, signal keluar
    |  memakai
    v
 TOKEN SEMANTIK  (Tema)               <- keputusan desain: latar, teks, aksen, jarak
    |  membaca
    v
 TOKEN PRIMITIF  (Palet)              <- nilai mentah: #2563eb, 8, 14

 Aturan: panah hanya ke bawah. Aplikasi tidak menyentuh primitif; komponen tidak memuat nilai mentah.
```

Prinsip keamanan dan kualitas yang sama dengan modul sebelumnya berlaku: *batas yang jelas, pemeriksaan otomatis, dan tidak ada keadaan tersembunyi*. Di sini artinya: tes dan lint menjaga janji, bukan kedisiplinan manusia.

### Hubungan dengan modul lain

| Arah | Modul | Hubungan |
| --- | --- | --- |
| Prasyarat | 5.1, 5.3 | Komponen sebagai API; tema dan singleton |
| Prasyarat | 6.3 | Input lanjut dan kendali keyboard (fokus dan tombol) |
| Prasyarat | 8.1, 8.3, 8.4 | Modul QML, CMake lanjutan, linting |
| Prasyarat | 9.2, 9.4 | Style Controls; aksesibilitas |
| Prasyarat | 12.2, 12.3, 12.4 | `qmllint`, Qt Quick Test, strategi pengujian |
| Prasyarat | 14.1, 14.3 | Tipe kustom bertipe kuat; pengemasan dan versi modul |
| Pendukung | 13.4 | Rekayasa perangkat lunak: git, changelog, rilis |
| Penerus | 14.5 | Membaca source Qt: bagaimana Controls memecah template dan style |
| Penerus | 14.6 | Memakai atau memperluas pustaka UI milik proyek lain |

---

### 14.4.0 Lab: proyek pustaka dan alat pemeriksa *(TAMBAHAN)*

**Apa dan mengapa.** Satu proyek (`lab144`) memuat pustaka, tes, galeri, dan alat pemeriksa. Semuanya berjalan dari terminal dan cocok untuk CI.

```text
 lab144/
 +-- CMakeLists.txt
 +-- pustaka/ Palet.qml Tema.qml          token primitif dan semantik (singleton)
 |            Tombol.qml Kartu.qml Lencana.qml    komponen
 +-- tests/   tst_Tombol.qml tst_Tema.qml tst_Kartu.qml tst_Visual.qml tst_Anotasi.qml
 +-- galeri/  Galeri.qml                  galeri contoh (juga bahan tes visual)
 +-- uji144.cpp                           pemeriksa aksesibilitas dan perender galeri
 +-- api-snapshot.sh api-diff.sh          snapshot dan diff API (14.4.6)
```

`CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.21)
project(lab144 VERSION 1.0.0 LANGUAGES CXX)
find_package(Qt6 REQUIRED COMPONENTS Quick Test)
qt_standard_project_setup()

# singleton WAJIB ditandai SEBELUM qt_add_qml_module agar masuk ke qmldir
set_source_files_properties(pustaka/Tema.qml pustaka/Palet.qml PROPERTIES QT_QML_SINGLETON_TYPE TRUE)

qt_add_library(pustaka SHARED)
qt_add_qml_module(pustaka
    URI Pustaka
    VERSION 1.0
    QML_FILES pustaka/Palet.qml pustaka/Tema.qml pustaka/Tombol.qml pustaka/Kartu.qml pustaka/Lencana.qml
    OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/qml/Pustaka)
target_link_libraries(pustaka PRIVATE Qt6::Quick)
```

**Bedah kode:** `project(lab144 VERSION 1.0.0 ...)` — versi proyek (satu sumber untuk rilis, 14.4.6). `QT_QML_SINGLETON_TYPE TRUE` — properti berkas yang membuat CMake menulis baris `singleton` di `qmldir`; tanpanya `pragma Singleton` di berkas QML tidak terdaftar sebagai singleton **\[uji\]**. `qt_add_library(pustaka SHARED)` lalu `qt_add_qml_module` — modul QML murni sebagai pustaka bersama (bentuk dinamis, 14.3.1). `OUTPUT_DIRECTORY` — folder modul yang dapat dimasukkan ke jalur impor.

`qmldir` yang dihasilkan **\[uji\]**:

```text
module Pustaka
linktarget pustakaplugin
optional plugin pustakaplugin
classname PustakaPlugin
typeinfo pustaka.qmltypes
prefer :/Pustaka/
singleton Palet 1.0 pustaka/Palet.qml
singleton Tema 1.0 pustaka/Tema.qml
Tombol 1.0 pustaka/Tombol.qml
Kartu 1.0 pustaka/Kartu.qml
Lencana 1.0 pustaka/Lencana.qml
```

**Menjalankan** (Arch: `sudo pacman -S --needed jq ripgrep`; periksa `qmltestrunner`, `qmllint`, `qmldom` dengan `pacman -Ql qt6-declarative | rg 'bin/'`):

```bash
cmake -S . -B build -G Ninja && cmake --build build
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software \
  qmltestrunner -import build/qml -input tests            # semua tes komponen
cmake --build build --target pustaka_qmllint               # lint dengan info tipe pustaka
bash cek-token.sh                                          # lint nilai mentah (14.4.2)
./api-snapshot.sh pustaka > api/Pustaka-1.0.txt            # snapshot API (14.4.6)
```

| Alat | Fungsi |
| --- | --- |
| `qmltestrunner -import <jalur> -input <tes>` | Menjalankan berkas Qt Quick Test terhadap modul di jalur impor |
| `QT_QPA_PLATFORM=offscreen` | Tanpa layar; cocok untuk CI |
| `QT_QUICK_BACKEND=software` | Renderer software agar `grabImage` tak butuh GPU (tes visual) |
| `qmllint -I build/qml` | Lint dengan pengetahuan tentang modul pustaka |
| `qmldom -d berkas.qml` | Mencetak model kode QML sebagai JSON (bahan API otomatis) |
| `rg` dan `jq` | Lint nilai mentah dan pengolah JSON |

---

### 14.4.1 Prinsip desain API

*API yang baik terasa seperti kalimat yang tak mungkin salah baca.*

**Apa dan mengapa.** API sebuah komponen adalah semua yang dapat disentuh pemakai: properti, signal, fungsi, default property, dan perilaku bawaannya. Setiap anggota publik adalah **janji**. Semakin sedikit dan semakin jelas, semakin mudah dijaga.

**Konsep dan filosofi.** Aliran data satu arah: **properti masuk, signal keluar**. Pemakai memasang keadaan lewat properti; komponen melaporkan peristiwa lewat signal dan tidak mengubah keadaan milik pemakai. Dokumentasi konvensi QML memberi dasar: urutan deklarasi *id → properti → signal → fungsi JavaScript → properti objek → anak*; `required property` lebih baik daripada akses tak terkualifikasi karena lebih cepat, memungkinkan manusia dan perkakas menalar tipe, dan menghapus asumsi tentang lingkungan **\[dok\]**.

| Prinsip | Praktik | Alasan |
| --- | --- | --- |
| Properti masuk, signal keluar | `teks`, `bahaya` masuk; `diklik()` keluar | Aliran data mudah dilacak |
| Yang wajib dibuat `required` | `required property string teks` | Gagal cepat dengan pesan jelas **\[uji\]** |
| Nilai bawaan yang aman | Semua properti opsional punya default | Pemakaian satu baris |
| Keadaan keluar `readonly` | `readonly property bool tertekan` | Pemakai tak bisa menulisnya |
| Slot lewat default property | `default property alias isi: badan.data` | Konten bebas tanpa membuka struktur dalam |
| Pakai properti standar bila ada | `enabled`, bukan `aktif` buatan sendiri | Teknologi bantu dan perkakas mengenalinya (14.4.3) |
| Tak bergantung pada aplikasi | Tanpa `parent.parent`, id luar, atau akses tak terkualifikasi | Komponen dapat dipakai di mana saja |
| Ukuran implisit | `implicitWidth` dan `implicitHeight` dari token dan konten | Dasar tata letak; pemakai boleh menimpa |
| Penamaan konsisten | Tanpa singkatan; signal bentuk lampau (`diklik`) | Tebakan pemakai benar |

**Sintaks inti** — `pustaka/Tombol.qml`:

```qml
import QtQuick
import Pustaka

Item {
    id: akar

    // ---- API publik: properti masuk, signal keluar ----
    required property string teks                  // wajib diisi pemakai
    property bool bahaya: false                    // varian visual
    signal diklik()

    // ---- keadaan baca-saja ----
    readonly property bool tertekan: area.pressed
    readonly property bool melayang: area.containsMouse

    implicitWidth: Math.max(Tema.tinggiKontrol * 2, label.implicitWidth + 2 * Tema.jarakL)
    implicitHeight: Tema.tinggiKontrol
    activeFocusOnTab: true
    opacity: enabled ? 1 : 0.5                     // nonaktif = properti bawaan enabled

    // ---- aksesibilitas bawaan (14.4.3) ----
    Accessible.role: Accessible.Button
    Accessible.name: teks
    Accessible.focusable: true
    Accessible.onPressAction: akar.klik()

    function klik() { if (enabled) diklik() }
    Keys.onSpacePressed: klik()
    Keys.onReturnPressed: klik()

    Rectangle {
        anchors.fill: parent
        radius: Tema.radius
        color: akar.tertekan ? Qt.darker(dasar, 1.2) : dasar
        readonly property color dasar: akar.bahaya ? Tema.bahaya : Tema.aksen
        border.width: akar.activeFocus ? Tema.tebalFokus : 0
        border.color: Tema.fokus
    }
    Text {
        id: label
        anchors.centerIn: parent
        text: akar.teks
        color: Tema.teksPadaAksen
        font.pixelSize: Tema.ukuranFontDasar
    }
    MouseArea {
        id: area
        anchors.fill: parent
        hoverEnabled: true
        onClicked: akar.klik()
    }
}
```

**Bedah kode, kata per kata:**

- `import Pustaka` — komponen mengimpor modulnya sendiri untuk memakai singleton `Tema`.
- `Item { id: akar` — akar komponen; `id` pertama sesuai konvensi, dan nama `akar` dipakai konsisten.
- `required property string teks` — properti wajib: membuat `Tombol {}` tanpa `teks` gagal dengan galat **\[uji\]**.
- `property bool bahaya: false` — varian dengan default aman. `signal diklik()` — peristiwa keluar.
- `readonly property bool tertekan: area.pressed` — keadaan keluar yang diturunkan dari `MouseArea`; pemakai hanya boleh membaca.
- `implicitWidth` / `implicitHeight` — ukuran bawaan dari token (`Tema.tinggiKontrol`) dan lebar teks; pemakai bebas menimpa `width` dan `height`.
- `activeFocusOnTab: true` — dapat difokus dengan Tab (14.4.3). `opacity: enabled ? 1 : 0.5` — tampilan nonaktif mengikuti properti **bawaan** `enabled`.
- `Accessible.*` — peran, nama, dan aksi untuk teknologi bantu (14.4.3).
- `function klik()` — satu jalur klik untuk mouse, keyboard, dan aksesibilitas; menjaga `enabled`.
- `Keys.onSpacePressed` / `onReturnPressed` — operasi dengan keyboard.
- Warna, jarak, radius, dan font semuanya `Tema.*`: **tidak ada nilai mentah** (14.4.2).

Komponen dengan slot (`pustaka/Kartu.qml`, potongan):

```qml
Rectangle {
    id: akar
    property string judul: ""
    default property alias isi: badan.data         // anak yang ditulis di dalam Kartu masuk ke sini
    // ...
    Column { id: isiKolom /* ... */
        Text { visible: akar.judul !== ""; text: akar.judul /* ... */ }
        Column { id: badan; spacing: Tema.jarakS; width: parent.width }
    }
}
```

Pemakaian: `Kartu { judul: 'Ringkasan'; Text { text: '...' } Tombol { teks: 'Buka' } }`. **Bedah:** `default property alias isi: badan.data` — properti bawaan komponen adalah alias ke daftar anak `badan`; semua objek yang ditulis langsung di dalam `Kartu { }` masuk ke `badan` tanpa pemakai mengenal struktur dalamnya.

**Hasil uji \[uji, Qt 6.4.2\]:**

- `Tombol {}` tanpa `teks` gagal dengan `qrc:/Pustaka/pustaka/Tombol.qml:8:5: Required property teks was not initialized`; `qmllint` juga menandai penggunaan itu saat lint, sebelum runtime.
- Tinggi implisit `Tombol` sama dengan `Tema.tinggiKontrol`; `Kartu` menampung dua anak lewat default property dan tingginya **tumbuh** saat isinya membesar.
- Perubahan posisi dan ukuran di dalam *positioner* (`Column`) dihitung saat **polish**, bukan seketika, sehingga tes harus menunggu (`tryVerify` atau `waitForPolish`) **\[uji, dok\]**.

**Opsi lain untuk logika yang sama:**

| Pola API | Contoh | Kapan | Catatan |
| --- | --- | --- | --- |
| Properti + signal (ini) | `teks`, `diklik()` | Hampir semua komponen | Paling mudah dilacak dan diuji |
| Properti bertipe `Component` | `property Component header` + `Loader` | Pemakai menyuplai tampilan sendiri | Fleksibel, API sedikit lebih rumit |
| Fungsi imperatif | `open()`, `close()` | Aksi dengan efek, bukan keadaan | Jangan untuk keadaan yang bisa dijadikan properti |
| Template Controls | `QtQuick.Templates` | Perilaku standar tanpa tampilan (Modul 9.2) | Lebih berat; mewarisi API Controls |
| Properti terlampir untuk konfigurasi lintas komponen | mis. tema per subpohon | Tema yang berlaku untuk satu bagian UI | Dipakai Controls (`Material.theme`) **\[dok\]** |
| Tipe C++ | Modul 14.1 | Logika berat atau butuh tipe kuat | Biaya build dan ABI |

**Praktik terbaik:**

- Setiap anggota publik adalah janji: tambahkan hanya bila perlu, hapus dengan prosedur (14.4.6).
- Buat yang wajib `required`; beri default aman pada yang lain.
- Pakai properti dan signal standar (`enabled`, `focus`, `clicked`) sebelum membuat sendiri.
- Jangan menyentuh `parent`, id luar, atau global aplikasi dari dalam komponen; terima apa yang dibutuhkan lewat properti **\[dok: conventions\]**.
- Ikuti urutan deklarasi konvensi QML agar tinjauan kode mudah.
- Jangan mengekspos struktur dalam (id anak); hanya alias yang disengaja.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Komponen rusak di aplikasi lain | Bergantung pada struktur atau id aplikasi tertentu | Terima semuanya lewat properti **\[dok\]** |
| Pemakai lupa mengisi properti penting | Dibiarkan opsional | `required property` **\[uji\]** |
| Pemakai menulis ke keadaan keluar | Properti dibuka | `readonly property` |
| Teknologi bantu tak tahu tombol nonaktif | Status buatan sendiri (`aktif`) | Pakai `enabled` bawaan (14.4.3) |
| Tes lolos-gagal acak soal ukuran | Membaca `implicitHeight` sebelum polish | `tryVerify` atau `waitForPolish` **\[uji\]** |
| API sulit diubah belakangan | Terlalu banyak anggota publik | Mulai kecil; tambah bila perlu |

**Referensi:** [QML Coding Conventions](https://doc.qt.io/qt-6/qml-codingconventions.html) · [QML Object Attributes: required properties](https://doc.qt.io/qt-6/qtqml-syntax-objectattributes.html) · [Best Practices for QML and Qt Quick](https://doc.qt.io/qt-6/qtquick-bestpractices.html) · [Customizing Qt Quick Controls](https://doc.qt.io/qt-6/qtquickcontrols-customize.html)

---

### 14.4.2 Modul pustaka dan token

*Satu keputusan desain, ditulis sekali, berlaku di mana-mana.*

**Apa dan mengapa.** *Design token* adalah nama untuk keputusan desain: warna, jarak, radius, tipografi, gerak. Komponen tidak menulis `#2563eb` atau `8`; ia menulis `Tema.aksen` dan `Tema.jarakS`. Dengan begitu mengganti merek, mode gelap, atau kerapatan cukup mengubah satu tempat. Token dikemas di modul QML yang sama dengan komponen (Modul 5.3 membahas dasar singleton; di sini kita mengaturnya sebagai sistem).

**Konsep dan filosofi.** Tiga tingkat token, masing-masing dengan siapa yang boleh memakainya:

| Tingkat | Contoh | Boleh dipakai oleh | Berubah ketika |
| --- | --- | --- | --- |
| Primitif (`Palet`) | `biru600 = #2563eb` | Hanya `Tema` | Merek atau palet berubah |
| Semantik (`Tema`) | `aksen`, `teks`, `latar`, `jarakM` | Semua komponen | Mode atau tema berubah |
| Komponen (lokal) | `dasar` di dalam `Tombol` | Komponen itu | Desain komponen berubah |

Nama token menyatakan **peran**, bukan nilai: `aksen`, bukan `biru`. Karena itu mode gelap hanya memetakan ulang peran ke primitif lain.

**Sintaks inti** — `pustaka/Palet.qml` (primitif) dan `pustaka/Tema.qml` (semantik), keduanya singleton:

```qml
// Palet.qml: token PRIMITIF. Hanya Tema.qml yang boleh membacanya.
pragma Singleton
import QtQuick

QtObject {
    readonly property color biru500: "#3b82f6"
    readonly property color biru600: "#2563eb"
    readonly property color biru700: "#1d4ed8"
    readonly property color abu50: "#f9fafb"
    readonly property color abu200: "#e5e7eb"
    readonly property color abu700: "#374151"
    readonly property color abu900: "#111827"
    readonly property color putih: "#ffffff"
    readonly property color merah600: "#dc2626"
    readonly property color merah700: "#b91c1c"
}
```

```qml
// Tema.qml: token SEMANTIK. Inilah yang dipakai komponen.
pragma Singleton
import QtQuick
import Pustaka

QtObject {
    property bool gelap: false

    readonly property color latar: gelap ? Palet.abu900 : Palet.putih
    readonly property color permukaan: gelap ? Palet.abu700 : Palet.abu50
    readonly property color teks: gelap ? Palet.abu50 : Palet.abu900
    readonly property color aksen: gelap ? Palet.biru700 : Palet.biru600
    readonly property color teksPadaAksen: Palet.putih
    readonly property color batas: gelap ? Palet.abu700 : Palet.abu200
    readonly property color bahaya: gelap ? Palet.merah700 : Palet.merah600
    readonly property color fokus: Palet.biru500

    readonly property int jarakXs: 4
    readonly property int jarakS: 8
    readonly property int jarakM: 12
    readonly property int jarakL: 16
    readonly property int radius: 6
    readonly property int tinggiKontrol: 36
    readonly property int tebalFokus: 2
    readonly property int ukuranFontDasar: 14
    readonly property int durasiCepat: 120
}
```

**Bedah kode, kata per kata:**

- `pragma Singleton` — satu instans bersama per engine; diakses sebagai `Tema.aksen` tanpa membuat objek. Berkasnya harus ditandai `QT_QML_SINGLETON_TYPE` di CMake (14.4.0).
- `QtObject` — akar tanpa visual; hanya menampung properti.
- `readonly property color latar: gelap ? Palet.abu900 : Palet.putih` — **token semantik**: nilainya mengikuti mode `gelap` lewat ekspresi (binding), sehingga semua komponen otomatis berubah saat `Tema.gelap` diganti.
- `readonly` — token tidak boleh ditulis dari luar; satu-satunya keadaan yang boleh diubah adalah `gelap`.
- `property bool gelap` — keadaan **global**: semua jendela dalam satu engine berbagi satu mode. Untuk tema per bagian UI dibutuhkan properti terlampir seperti pada Controls (`Material.theme`) **\[dok\]**.
- Skala `jarakXs` sampai `jarakL`, `radius`, `tinggiKontrol`, `durasiCepat` — ukuran dan gerak juga token, bukan angka lepas.

**Jebakan desain awal \[uji\].** Token yang dikelompokkan di `QtObject` bersarang tampak rapi, tetapi menghilangkan tipe statis:

```qml
QtObject {
    readonly property QtObject palet: QtObject { readonly property color abu900: "#111827" }
    readonly property color teks: palet.abu900      // qmllint: properti abu900 tidak ditemukan pada tipe QObject
}
```

`qmllint` memberi peringatan untuk **setiap** pemakaian token karena properti dari objek anonim tidak dikenal oleh tipe yang dideklarasikan (`QtObject`). Memisahkan primitif ke singleton sendiri (`Palet`) menghilangkan seluruh peringatan: modul lolos `qmllint` tanpa satu pun pesan **\[uji\]**.

**Lint nilai mentah dari terminal** — `cek-token.sh`:

```bash
#!/usr/bin/env bash
# Gagal bila komponen memuat nilai mentah (warna, jarak) atau membaca Palet langsung
! rg -n --glob '!Tema.qml' --glob '!Palet.qml' \
     -e '#[0-9a-fA-F]{3,8}\b' \
     -e '"(red|blue|green|white|black|gray)"' \
     -e '\b(spacing|margins|radius):\s*[0-9]+' \
     -e 'Palet\.' pustaka
```

**Bedah kode:** `rg -n` — cari dengan nomor baris. `--glob '!Tema.qml'` — kecualikan berkas token itu sendiri. Pola pertama menangkap warna heksadesimal, kedua nama warna, ketiga jarak atau radius bernilai angka mentah, keempat pembacaan `Palet` di komponen. Tanda `!` di depan membalik kode keluar: **berhasil bila tidak ada temuan**, sehingga skrip ini bisa dipasang di CI. Pada uji saya, `pustaka/` bersih, sedangkan berkas contoh pelanggar (`color: "#ff0000"` dan `radius: 8`) langsung terdeteksi **\[uji\]**. Tambahkan pengecualian untuk nilai `0` bila perlu.

**Mode gelap otomatis.** Sejak Qt 6.5 tersedia properti `QStyleHints::colorScheme` **\[dok, sumber Qt\]**; di QML, `Tema.gelap` dapat diikat ke skema sistem: `Tema.gelap = Qt.styleHints.colorScheme === Qt.Dark` **\[belum diuji lokal\]**. Di Qt 6.4.2 (yang saya uji) properti itu belum ada, jadi mode diatur manual.

**Opsi lain untuk logika yang sama:**

| Pendekatan | Kelebihan | Kekurangan |
| --- | --- | --- |
| Dua singleton, `Palet` dan `Tema` (ini) | Tipe statis; lint bersih **\[uji\]** | Dua berkas |
| Satu singleton + komponen inline untuk kelompok | Satu berkas | **\[belum diuji lokal\]**; perkakas lebih rumit |
| Properti terlampir untuk tema per subpohon | Bagian UI boleh berbeda mode | Lebih banyak kode; pola resmi Controls **\[dok\]** |
| Token dari JSON lalu dibangkitkan ke QML | Satu sumber untuk banyak platform | Perlu pembangkit kode **\[belum diuji lokal\]** |
| Style Qt Quick Controls (Modul 9.2) | Tema, font, palet lewat mekanisme resmi | Terikat pada Controls **\[dok\]** |

**Praktik terbaik:**

- Beri nama token menurut **peran**, bukan nilai.
- Tiga tingkat, panah ke bawah saja; komponen hanya membaca token semantik.
- Jaga token `readonly`; satu-satunya keadaan mutable adalah mode.
- Jadikan ukuran dan durasi gerak token juga.
- Pasang `cek-token.sh` dan `qmllint` di CI.
- Jangan menyimpan token warna di variabel JavaScript lalu mengganti mode: nilainya **mengikuti properti** (semantik referensi, lihat 14.1.1); simpan sebagai string bila butuh salinan **\[uji\]**.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Warna atau jarak berbeda-beda antar komponen | Nilai mentah di komponen | `cek-token.sh` dan token **\[uji\]** |
| `qmllint` penuh peringatan *property not found* | Token di `QtObject` bersarang | Pisahkan ke singleton **\[uji\]** |
| Mode gelap tak berlaku pada satu komponen | Komponen memakai `Palet` langsung | Hanya baca `Tema`; lint `Palet\.` |
| `Tema` tidak dikenal saat impor | Berkas belum ditandai singleton di CMake | `QT_QML_SINGLETON_TYPE TRUE` sebelum `qt_add_qml_module` **\[dok\]** |
| Tes membandingkan warna tak konsisten | Warna disimpan di variabel JS lalu mode diganti | Salin dengan `String(...)` **\[uji\]** |
| Teks sulit dibaca pada aksen tertentu | Kontras tak diuji | Tes kontras di 14.4.4 |

**Referensi:** [qt\_add\_qml\_module](https://doc.qt.io/qt-6/qt-add-qml-module.html) · [Module Definition qmldir Files](https://doc.qt.io/qt-6/qtqml-modules-qmldir.html) · [Customizing Qt Quick Controls](https://doc.qt.io/qt-6/qtquickcontrols-customize.html) · [qmllint](https://doc.qt.io/qt-6/qtqml-tooling-qmllint.html) · [WCAG 2.1: Contrast (Minimum)](https://www.w3.org/TR/WCAG21/#contrast-minimum)

---

### 14.4.3 Aksesibilitas bawaan

*Antarmuka yang dapat dipakai semua orang adalah antarmuka yang lebih baik bagi semua orang.*

**Apa dan mengapa.** Di pustaka, aksesibilitas bukan fitur tambahan melainkan **syarat dasar**: kalau komponen tidak aksesibel, **setiap** aplikasi yang memakainya ikut tidak aksesibel. Karena komponen dibuat sekali dan dipakai banyak kali, memperbaikinya di pustaka memperbaiki semuanya (Modul 9.4 membahas aksesibilitas di tingkat aplikasi).

**Konsep dan filosofi.** Lima kriteria penerimaan untuk setiap komponen interaktif, masing-masing dengan cara uji otomatis:

| Kriteria | Implementasi | Cara uji |
| --- | --- | --- |
| Dapat dioperasikan dengan keyboard | `activeFocusOnTab`, `Keys.onSpacePressed`, `Keys.onReturnPressed` | `keyClick` di Qt Quick Test **\[uji\]** |
| Fokus terlihat | Garis tepi `Tema.fokus` saat `activeFocus` | Galeri dan tes visual |
| Peran dan nama terbaca | `Accessible.role`, `Accessible.name` | Tes atribut dan `QAccessible` **\[uji\]** |
| Aksi tersedia untuk teknologi bantu | `Accessible.onPressAction` | Daftar aksi di `QAccessible` **\[uji\]** |
| Status nonaktif terbaca | Properti bawaan `enabled` | `QAccessible` (lihat catatan versi) |
| Kontras cukup | Pasangan token teks dan latar | Tes kontras WCAG **\[uji\]** |

Di Linux, teknologi bantu (mis. pembaca layar Orca) berbicara dengan aplikasi lewat AT-SPI; Qt menerjemahkan atribut `Accessible.*` menjadi antarmuka aksesibel yang dibaca di sana. Dokumentasi: nama (`Accessible.name`) harus singkat dan mudah dibaca; jenis kontrol sudah dinyatakan oleh `role` **\[dok\]**.

**Sintaks inti.** Bagian aksesibilitas `Tombol.qml` (lengkapnya di 14.4.1):

```qml
activeFocusOnTab: true
Accessible.role: Accessible.Button
Accessible.name: teks
Accessible.focusable: true
Accessible.onPressAction: akar.klik()      // pembaca layar memicu klik lewat aksi Press
Keys.onSpacePressed: klik()
Keys.onReturnPressed: klik()
// dan di dalam Rectangle: border.width: akar.activeFocus ? Tema.tebalFokus : 0
```

Pemeriksa dari C++ (`uji144.cpp`), mengambil antarmuka aksesibel yang dilihat teknologi bantu:

```cpp
QAccessible::setActive(true);
QObject *t = view.rootObject()->findChild<QObject *>("tombolSimpan");
QAccessibleInterface *i = QAccessible::queryAccessibleInterface(t);
qInfo() << "role =" << i->role() << " nama =" << i->text(QAccessible::Name)
        << " fokusable =" << i->state().focusable << " disabled =" << i->state().disabled;
if (auto *a = i->actionInterface()) qInfo() << "aksi =" << a->actionNames();
```

**Bedah kode:** `QAccessible::setActive(true)` — menyalakan aksesibilitas agar antarmuka dibuat. `queryAccessibleInterface(obj)` — mengambil antarmuka aksesibel milik objek QML. `role()`, `text(QAccessible::Name)` — peran dan nama yang akan dibacakan. `state().focusable` / `disabled` — keadaan. `actionInterface()->actionNames()` — aksi yang dapat dipicu teknologi bantu.

**Hasil uji \[uji, Qt 6.4.2\]:**

- `role = QAccessible::Button`, `nama = "Simpan"`, `fokusable = 1`; aksi yang terbaca: `Press` dan `SetFocus` (`Press` tercantum dua kali pada versi ini).
- Tes QML membuktikan `Space` dan `Enter` memicu `diklik`, klik pada item `enabled: false` tidak memicu apa pun, dan atribut `Accessible.role`/`name` terbaca.
- **Catatan versi:** pada tombol `enabled: false`, antarmuka aksesibel melaporkan `disabled = 0` di Qt 6.4.2, padahal properti `enabled` bernilai salah. Kode sumber cabang pengembangan Qt menyetel `disabled = true` dan mencabut `focusable` bila item tidak enabled **\[dok, sumber Qt\]**. Perilaku berbeda antar versi: **uji aksesibilitas di versi Qt target Anda**.
- Kontras (WCAG) dari tes token:

| Pasangan | Terang | Gelap |
| --- | --- | --- |
| `teks` pada `latar` | 17,74 | 16,98 |
| `teks` pada `permukaan` | 16,98 | 9,86 |
| `teksPadaAksen` pada `aksen` | 5,17 | 6,70 |
| `teksPadaAksen` pada `bahaya` | 4,83 | 6,47 |

Semuanya di atas 4,5:1 (batas WCAG AA untuk teks normal). Contoh pelajaran: aksen mode gelap semula `biru500` (`#3b82f6`); putih di atasnya hanya **3,68:1** dan akan **gagal**, sehingga dipilih `biru700` (6,70:1) **\[uji\]**.

**Opsi lain untuk logika yang sama:**

| Opsi | Kapan | Catatan |
| --- | --- | --- |
| Atribut `Accessible.*` di komponen sendiri (ini) | Komponen buatan sendiri | Anda bertanggung jawab atas semua kriteria |
| Berdiri di atas template Controls | Perilaku dan aksesibilitas standar | Mewarisi API Controls (Modul 9.2) **\[dok\]** |
| Uji manual dengan pembaca layar (Orca) | Sebelum rilis | Melengkapi, bukan menggantikan, uji otomatis **\[belum diuji lokal\]** |
| Pemeriksa `QAccessible` di C++ (ini) | Uji otomatis di CI | Perilaku bisa berbeda antar versi Qt **\[uji\]** |

**Praktik terbaik:**

- Jadikan lima kriteria sebagai **definisi selesai** sebuah komponen.
- Pakai properti bawaan (`enabled`, `focus`, `activeFocusOnTab`) agar teknologi bantu mengenalinya.
- Nama aksesibel singkat; jangan mengulang jenis kontrol («Tombol Simpan»).
- Jangan menyampaikan informasi hanya lewat warna; tambahkan teks atau ikon.
- Tetapkan kontras **di token**, uji otomatis di setiap mode.
- Uji di versi Qt yang Anda rilis; antarmuka aksesibel bisa berbeda antar versi **\[uji\]**.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Komponen tak bisa dipakai tanpa mouse | Hanya `MouseArea` | Fokus Tab plus `Keys.*` **\[uji\]** |
| Pengguna keyboard tak tahu posisi fokus | Fokus tak digambar | Garis tepi `Tema.fokus` |
| Pembaca layar membacakan «Tombol Tombol Simpan» | Nama mengulang jenis kontrol | Nama saja: `Simpan` **\[dok\]** |
| Status nonaktif tak terbaca | Status buatan sendiri | `enabled` bawaan; uji di versi target **\[uji\]** |
| Teks sulit dibaca di mode tertentu | Kontras tak dijaga | Tes kontras per mode **\[uji\]** |
| Hanya warna yang membedakan varian | Varian `bahaya` hanya merah | Tambahkan teks atau ikon |

**Referensi:** [Accessible QML Type](https://doc.qt.io/qt-6/qml-qtquick-accessible.html) · [Accessibility for Qt Quick Applications](https://doc.qt.io/qt-6/accessible-qtquick.html) · [QAccessible](https://doc.qt.io/qt-6/qaccessible.html) · [WCAG 2.1: Contrast (Minimum)](https://www.w3.org/TR/WCAG21/#contrast-minimum)

---

### 14.4.4 Tes per komponen

*Tes adalah janji yang bisa dijalankan.*

**Apa dan mengapa.** Tes menjaga tiga jenis janji: **kontrak** (API: `required`, default property, ukuran implisit), **perilaku** (klik, keyboard, signal), dan **visual** (warna token, tampilan tiap mode). Aturan kurikulum tetap: satu berkas Qt Quick Test per komponen; di pustaka ditambah satu berkas untuk **token** dan satu untuk **visual** (Modul 12.3 membahas dasar Qt Quick Test).

**Konsep dan filosofi.** Tes yang baik menguji **kontrak, bukan implementasi**: ia tetap hijau saat Anda merombak isi komponen dan memerah saat janji dilanggar. Karena `Tema` adalah singleton global, setiap tes harus mengembalikan keadaan global ke kondisi awal.

| Berkas | Menjaga | Contoh |
| --- | --- | --- |
| `tst_Tombol.qml` | Kontrak dan perilaku `Tombol` | `required`, klik, keyboard, nonaktif, atribut aksesibilitas |
| `tst_Kartu.qml` | Default property dan ukuran implisit | Anak masuk ke `isi`; tinggi tumbuh |
| `tst_Tema.qml` | Token | Kontras WCAG semua pasangan, di kedua mode |
| `tst_Visual.qml` | Tampilan | Warna latar tombol terang dan gelap lewat piksel |
| `tst_Anotasi.qml` | Engine menerima `@Deprecated` | Lihat 14.4.6 |

**Sintaks inti** — `tests/tst_Tombol.qml`:

```qml
import QtQuick
import QtTest
import Pustaka

TestCase {
    id: tc
    name: 'Tombol'
    when: windowShown
    width: 240; height: 120
    visible: true

    Component { id: fabrik; Tombol { teks: 'Simpan' } }
    SignalSpy { id: spy; signalName: 'diklik' }

    function init() { Tema.gelap = false }          // kembalikan keadaan global sebelum SETIAP tes

    function test_ukuran_implisit_mengikuti_token() {
        const t = createTemporaryObject(fabrik, tc)
        compare(t.implicitHeight, Tema.tinggiKontrol)
        verify(t.implicitWidth >= Tema.tinggiKontrol * 2)
    }
    function test_klik_mouse_memancarkan_sinyal() {
        const t = createTemporaryObject(fabrik, tc)
        spy.target = t; spy.clear()
        mouseClick(t)
        compare(spy.count, 1)
    }
    function test_nonaktif_tidak_memancarkan_sinyal() {
        const t = createTemporaryObject(fabrik, tc, { enabled: false })
        spy.target = t; spy.clear()
        mouseClick(t)
        compare(spy.count, 0)
    }
    function test_keyboard_spasi_dan_enter() {
        const t = createTemporaryObject(fabrik, tc)
        t.forceActiveFocus()
        spy.target = t; spy.clear()
        keyClick(Qt.Key_Space)
        keyClick(Qt.Key_Return)
        compare(spy.count, 2)
    }
    function test_aksesibilitas_atribut() {
        const t = createTemporaryObject(fabrik, tc)
        compare(t.Accessible.role, Accessible.Button)
        compare(t.Accessible.name, 'Simpan')
        verify(t.Accessible.focusable)
    }
    function test_teks_wajib() {
        let pesan = ''
        try { Qt.createQmlObject('import Pustaka\nTombol {}', tc, 'tanpa_teks.qml') } catch (e) { pesan = String(e) }
        verify(pesan.indexOf('Required property teks was not initialized') >= 0)
    }
}
```

**Bedah kode, kata per kata:**

- `TestCase` — akar satu berkas tes; `name` muncul di laporan. `when: windowShown` — tes baru berjalan setelah jendela tampil, wajib agar event mouse dan keyboard sampai **\[dok\]**. `visible: true` — `TestCase` adalah item sehingga dapat menampung objek uji.
- `Component { id: fabrik; Tombol {...} }` — «pabrik» objek uji; `createTemporaryObject(fabrik, tc, {sifat})` membuat objek baru untuk satu tes dan **menghancurkannya otomatis** sesudah fungsi tes selesai **\[dok\]**.
- `SignalSpy { signalName: 'diklik' }` — pencacah emisi signal; `spy.target`, `spy.clear()`, `spy.count`.
- `init()` — dijalankan sebelum **setiap** fungsi tes; di sini mengembalikan `Tema.gelap` ke `false` **\[dok\]**.
- `mouseClick(t)` — klik di tengah item; `keyClick(Qt.Key_Space)` — menekan tombol pada item yang sedang fokus (karena itu `forceActiveFocus()`).
- `compare(a, b)` — sama persis atau gagal dengan pesan nilai; `verify(kondisi)` — kondisi benar.
- `createTemporaryObject(fabrik, tc, { enabled: false })` — objek langsung nonaktif; klik tidak boleh memicu signal.
- `Qt.createQmlObject(sumber, induk, url)` — membuat objek dari teks QML; kegagalan melempar galat berisi pesan, yang diperiksa isinya.

**Tes token** — kontras WCAG dari token, di kedua mode (`tests/tst_Tema.qml`, potongan):

```qml
function lin(c) { return c <= 0.03928 ? c / 12.92 : Math.pow((c + 0.055) / 1.055, 2.4) }
function lum(w) { return 0.2126 * lin(w.r) + 0.7152 * lin(w.g) + 0.0722 * lin(w.b) }
function kontras(a, b) {
    const la = lum(a), lb = lum(b)
    return (Math.max(la, lb) + 0.05) / (Math.min(la, lb) + 0.05)
}

function test_kontras_teks_dasar_AA_terang_dan_gelap() {
    for (const gelap of [false, true]) {
        Tema.gelap = gelap
        verify(kontras(Tema.teks, Tema.latar) >= 4.5)
        verify(kontras(Tema.teksPadaAksen, Tema.aksen) >= 4.5)
        // ... pasangan lain
    }
    Tema.gelap = false
}
```

**Bedah:** `lin(c)` — linearisasi kanal warna sRGB; `lum(w)` — luminans relatif (bobot 0,2126, 0,7152, 0,0722); `kontras(a, b)` — rasio `(terang + 0,05) / (gelap + 0,05)`; ambang 4,5 adalah batas WCAG AA untuk teks normal. Tes ini menemukan masalah **sebelum desainer atau pengguna**: dengan aksen gelap `biru500`, putih di atasnya hanya 3,68:1 dan tes akan memerah **\[uji\]**.

**Tes visual** — membaca piksel hasil render (`tests/tst_Visual.qml`, potongan):

```qml
function test_warna_latar_tombol_terang_dan_gelap() {
    const t = createTemporaryObject(fabrik, tc)         // Tombol { teks: 'Simpan'; width: 120; height: 36 }
    for (const gelap of [false, true]) {
        Tema.gelap = gelap
        wait(50)                                         // beri waktu binding dan render
        const img = grabImage(t)
        const p = Qt.rgba(img.red(4, 18) / 255, img.green(4, 18) / 255, img.blue(4, 18) / 255, 1)
        verify(Math.abs(p.r - Tema.aksen.r) < 0.03 && Math.abs(p.g - Tema.aksen.g) < 0.03 && Math.abs(p.b - Tema.aksen.b) < 0.03)
    }
    Tema.gelap = false
}
```

**Bedah:** `grabImage(t)` — menangkap tampilan item sebagai gambar; `img.red(x, y)` — kanal merah piksel (0 sampai 255); `(4, 18)` — piksel di dalam tombol, jauh dari teks; toleransi 0,03 mengabsorbsi pembulatan. Dijalankan dengan `QT_QUICK_BACKEND=software` agar tak butuh GPU **\[uji\]**.

**Hasil uji \[uji, Qt 6.4.2\]:**

```text
Totals: 24 passed, 0 failed, 0 skipped, 0 blacklisted, 246ms
```

Dua kegagalan nyata selama pengembangan tes dan pelajarannya:

- Tes `Kartu` membaca `implicitHeight` segera setelah mengubah tinggi anak dan gagal: posisi dalam `Column` dihitung saat *polish*. Perbaikan: `tryVerify(function () { return k.implicitHeight > sebelum })` (atau `waitForPolish`) **\[uji, dok\]**.
- Tes `Tema` menyimpan `const t1 = Tema.latar`, mengganti mode, lalu membandingkan: **gagal**, karena nilai `color` di JavaScript berperilaku sebagai **referensi** ke properti (14.1.1). Perbaikan: simpan salinan string, `String(Tema.latar)` **\[uji\]**.

Menjalankan dari CMake/CTest (perintahnya diuji; pembungkus CTest **\[belum diuji lokal\]**):

```cmake
enable_testing()
add_test(NAME pustaka_qml
         COMMAND qmltestrunner -import ${CMAKE_BINARY_DIR}/qml -input ${CMAKE_SOURCE_DIR}/tests)
set_tests_properties(pustaka_qml PROPERTIES
         ENVIRONMENT "QT_QPA_PLATFORM=offscreen;QT_QUICK_BACKEND=software")
```

**Opsi lain untuk logika yang sama:**

| Opsi | Kapan | Catatan |
| --- | --- | --- |
| `qmltestrunner` (ini) | Tes QML murni, cepat, tanpa C++ | Pastikan ada di `PATH` (Arch: `/usr/lib/qt6/bin`) |
| `QUICK_TEST_MAIN` dengan `Qt6::QuickTest` | Satu executable, integrasi CTest, penyiapan engine kustom | **\[dok, belum diuji lokal\]** |
| QtTest C++ | Aksesibilitas, rendering, akses internal | Lihat `uji144.cpp` |
| Perbandingan screenshot dengan baseline | Regresi visual menyeluruh | Render software terbukti identik byte-per-byte pada mesin yang sama (14.4.5); font OS berbeda menuntut baseline per lingkungan |
| Uji manual | Eksplorasi dan rasa pakai | Tidak terulang; pelengkap |

**Praktik terbaik:**

- Satu berkas per komponen; nama fungsi menyatakan perilaku (`test_klik_mouse_memancarkan_sinyal`).
- Uji **kontrak**: `required`, default property, ukuran implisit, atribut aksesibilitas.
- Kembalikan keadaan global di `init()` atau `cleanup()`; jangan mengandalkan urutan tes.
- Uji **kedua mode** (terang dan gelap) untuk token dan visual.
- Tunggu kejadian asinkron dengan `tryVerify`, `waitForPolish`, atau `wait` pendek, bukan `sleep` panjang.
- Jalankan headless di CI dengan backend software.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Tes saling memengaruhi | Keadaan singleton global tak dikembalikan | `init()` atau `cleanup()` **\[uji\]** |
| Event mouse atau keyboard tak sampai | Jendela belum tampil | `when: windowShown`, `visible: true` **\[dok\]** |
| Perbandingan warna aneh | Warna disimpan sebagai referensi | Simpan `String(...)` **\[uji\]** |
| Ukuran terbaca lama | Belum polish | `tryVerify` atau `waitForPolish` **\[uji\]** |
| Tes visual gagal acak | GPU dan font berbeda antar mesin | Backend software, tolerans kecil, baseline per lingkungan |
| Tes bergantung implementasi | Menguji id anak atau struktur dalam | Uji hanya API publik |

**Referensi:** [TestCase QML Type](https://doc.qt.io/qt-6/qml-qttest-testcase.html) · [Qt Test QML module](https://doc.qt.io/qt-6/qttest-qmlmodule.html) · [Qt Quick Accessible](https://doc.qt.io/qt-6/qml-qtquick-accessible.html) · [WCAG 2.1: Contrast (Minimum)](https://www.w3.org/TR/WCAG21/#contrast-minimum)

---

### 14.4.5 Dokumentasi dan galeri contoh

*Dokumentasi yang bisa dijalankan tidak pernah usang diam-diam.*

**Apa dan mengapa.** Pemakai pustaka membutuhkan dua hal: **halaman per komponen** (tujuan, API, contoh, aksesibilitas, versi) dan **galeri contoh** (aplikasi kecil yang menampilkan semua komponen dan variannya). Tanpa contoh, pemakai menebak, dan tebakan itu menjadi dukungan teknis yang mahal.

**Konsep dan filosofi.** Dokumentasi yang ditulis tangan menyimpang dari kode; dokumentasi yang **dibangkitkan atau dijalankan** tidak. Karena itu: tabel API dibangkitkan dari kode, dan galeri dijalankan oleh CI sebagai tes sekaligus bahan tinjauan desain.

Templat halaman komponen (Markdown):

```markdown
# Tombol
**Tujuan.** Memicu satu aksi.   **Sejak:** 1.0

## API            <- tabel dibangkitkan dari kode (di bawah)
## Aksesibilitas   <- peran, nama, keyboard, kontras
## Contoh          <- potongan QML yang bisa disalin
## Catatan versi   <- perubahan per versi, status deprecated
```

**Tabel API otomatis** — `api-md.sh` memakai `qmldom` untuk membaca kode, lalu `jq` untuk menyusun tabel:

```bash
#!/usr/bin/env bash
set -euo pipefail
qmldom -d "$1" 2>/dev/null | jq -r '
  .currentItem.components[""][0].objects[0] as $o
  | "| Properti | Tipe | Wajib | Baca-saja | Default property |",
    "| --- | --- | --- | --- | --- |",
    ($o.propertyDefs | to_entries[]
      | "| `\(.key)` | `\(.value[0].typeName)` | \(if .value[0].isRequired then "ya" else "tidak" end) | \(if .value[0].isReadonly then "ya" else "tidak" end) | \(if .value[0].isDefaultMember then "ya" else "tidak" end) |"),
    "", "| Signal |", "| --- |",
    (($o.methods // {}) | to_entries[] | select(.value[0].methodType == 0) | "| `\(.key)` |")'
```

**Bedah kode:** `qmldom -d berkas.qml` — mencetak model kode QML sebagai JSON (`-d` = dump). `jq -r` — mengolah JSON dan mencetak teks mentah. `.currentItem.components[""][0].objects[0]` — objek akar berkas. `propertyDefs` — semua properti yang dideklarasikan (nama, `typeName`, `isRequired`, `isReadonly`, `isDefaultMember`). `methods` dengan `methodType == 0` — signal. Hasil nyata untuk `Tombol.qml` **\[uji\]**:

```text
| Properti | Tipe | Wajib | Baca-saja | Default property |
| --- | --- | --- | --- | --- |
| `bahaya` | `bool` | tidak | tidak | tidak |
| `melayang` | `bool` | tidak | ya | tidak |
| `teks` | `string` | ya | tidak | tidak |
| `tertekan` | `bool` | tidak | ya | tidak |

| Signal |
| --- |
| `diklik` |
```

Untuk `Kartu.qml` alat yang sama menemukan `isi` bertipe `alias` dan bertanda *default property*, serta `judul`.

**Galeri contoh** — `galeri/Galeri.qml` (potongan):

```qml
import QtQuick
import Pustaka

Rectangle {
    width: 560; height: 300
    color: Tema.latar
    property bool modeGelap: false
    onModeGelapChanged: Tema.gelap = modeGelap

    Column {
        anchors { fill: parent; margins: Tema.jarakL }
        spacing: Tema.jarakL
        Row {
            spacing: Tema.jarakM
            Tombol { objectName: 'tombolSimpan'; teks: 'Simpan' }
            Tombol { teks: 'Hapus'; bahaya: true }
            Tombol { objectName: 'tombolNonaktif'; teks: 'Nonaktif'; enabled: false }
        }
        Row { spacing: Tema.jarakM; Lencana { teks: 'Baru' } Lencana { teks: 'Gagal'; bahaya: true } }
        Kartu { width: 320; judul: 'Ringkasan'; Text { text: 'Isi masuk lewat default property.'; color: Tema.teks } }
    }
}
```

Render galeri ke PNG dari terminal (perender `uji144`, mode terang atau gelap):

```bash
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software \
  PUSTAKA_QML_DIR=build/qml GALERI_QML=galeri/Galeri.qml \
  ./build/uji144 galeri galeri_terang.png terang
```

**\[uji\]** Galeri terang dan gelap saya render lalu **periksa gambarnya**: tombol biasa berwarna aksen, tombol *Hapus* merah, tombol nonaktif tampak pudar, lencana berbentuk kapsul, kartu berlatar permukaan dengan teks terbaca, dan di mode gelap seluruh warna beralih tanpa komponen yang terlewat. Render dengan backend software **identik byte-per-byte** pada dua kali jalan di mesin yang sama, sehingga cocok sebagai baseline regresi visual.

**Opsi lain untuk logika yang sama:**

| Opsi | Kapan | Catatan |
| --- | --- | --- |
| Markdown per komponen + galeri (ini) | Pustaka internal atau kecil | Mudah dibaca di repositori dan terminal |
| `qdoc` dengan komentar `\qmltype` | Dokumentasi bergaya Qt (situs HTML) | Komentar tepat di atas deklarasi di berkas `.qml`; `\inqmlmodule` mengikat tipe ke modul **\[dok\]** |
| Tabel API dibangkitkan (`qmldom`) | Mencegah tabel menyimpang dari kode | Deskripsi tetap ditulis manusia |
| Galeri sebagai tes visual di CI | Mendeteksi regresi tampilan | Baseline per lingkungan (font) |
| Alat desain lain | Kolaborasi dengan desainer | Di luar cakupan modul ini |

**Praktik terbaik:**

- Setiap komponen punya contoh minimal yang bisa disalin dan dijalankan.
- Galeri menampilkan **setiap varian dan keadaan**: normal, hover, fokus, nonaktif, bahaya, mode gelap.
- Bangkitkan tabel API dari kode; tulis tangan hanya deskripsi dan alasan desain.
- Cantumkan «Sejak versi» dan status *deprecated* di setiap halaman.
- Jalankan galeri di CI agar contoh yang rusak langsung terlihat.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Pemakai menebak cara memakai komponen | Tak ada contoh | Halaman per komponen dengan contoh |
| Tabel API tak sesuai kode | Ditulis tangan | Bangkitkan dengan `qmldom` dan `jq` **\[uji\]** |
| Contoh di dokumentasi tidak jalan | Tak pernah dijalankan | Jadikan galeri bagian CI |
| Varian tertentu tak terdokumentasi | Galeri hanya keadaan normal | Daftar keadaan sebagai kriteria selesai |
| Baseline visual gagal di mesin lain | Font dan renderer berbeda | Baseline per lingkungan, backend software |

**Referensi:** [Categories of Documentation (QDoc, QML types)](https://doc.qt.io/qt-6/qdoc-categories.html) · [QML Documentation Style](https://doc.qt.io/qt-6.11/qtwritingstyle-qml.html) · [Keep a Changelog](https://keepachangelog.com/) · [Best Practices for QML and Qt Quick](https://doc.qt.io/qt-6/qtquick-bestpractices.html)

---

### 14.4.6 Versi dan pensiun fitur

*Perubahan yang diumumkan adalah perubahan yang dihormati.*

**Apa dan mengapa.** Pustaka hidup lintas rilis. Pemakai perlu tahu **apa yang berubah**, **kapan harus bertindak**, dan **apakah aman menaikkan versi**. Empat alat menjawabnya: *semantic versioning* (angka versi yang bermakna), definisi **breaking change** untuk UI, prosedur **pensiun fitur**, dan **otomatisasi** yang menjaga semuanya.

**Konsep dan filosofi.** Semantic Versioning memberi arti pada `MAJOR.MINOR.PATCH`: MAJOR naik bila ada perubahan tak kompatibel, MINOR bila ada fitur baru yang kompatibel, PATCH bila ada perbaikan yang kompatibel ([semver.org](https://semver.org/)). Untuk **komponen UI**, «tak kompatibel» punya tiga dimensi, bukan satu:

| Dimensi | Breaking (naikkan MAJOR) | Bukan breaking |
| --- | --- | --- |
| **API** | Menghapus atau mengganti nama properti, signal, atau komponen; mengubah tipe; menjadikan properti `required`; mengubah arti parameter | Menambah properti opsional atau komponen baru |
| **Perilaku** | Mengubah nilai bawaan yang memengaruhi logika; mengubah urutan fokus; signal tak lagi terpancar pada kasus yang dulu terpancar | Memperbaiki bug yang jelas menyalahi dokumentasi |
| **Visual** | Mengubah ukuran implisit (tata letak pemakai bergeser); menghapus atau mengganti nama token publik | Mengubah nilai token yang dijanjikan hanya sebagai «tema», atau memperbaiki kontras (PATCH, diumumkan di changelog) |

Kunci kebijakan: **tentukan dan tuliskan apa yang dijanjikan**. Ukuran implisit dan nama token publik dijanjikan; detail piksel di dalam komponen tidak.

Sumber versi sebaiknya satu dan terhubung: `project(lab144 VERSION 1.0.0 ...)` di CMake, `VERSION 1.0` pada `qt_add_qml_module` (versi impor modul QML hanya `major.minor`, 14.3.4), tag `git`, dan berkas `CHANGELOG.md`.

**Prosedur pensiun fitur.** Jangan menghapus sebelum memperingatkan:

```text
 v1.4  (MINOR)   label dihentikan: ditandai @Deprecated, teks menggantikannya, dicatat di changelog (Deprecated)
 v1.5 .. v1.9    label TETAP berfungsi; qmllint memperingatkan setiap pemakai
 v2.0  (MAJOR)   label dihapus; dicatat di changelog (Removed) disertai panduan migrasi
```

**Sintaks inti — anotasi `@Deprecated`** (diuji di Qt 6.4.2):

```qml
// Antiga.qml (di pustaka)
import QtQuick
Item {
    @Deprecated { reason: "Gunakan teks" }
    property string label: ""
    property string teks: ""
}
```

```qml
// kode pemakai
import QtQuick
Antiga { label: "x" }
```

**Bedah kode:** `@Deprecated { reason: "..." }` — anotasi tepat di atas deklarasi properti; `reason` adalah pesan yang dilihat pemakai. Engine menerima anotasi ini tanpa galat (tes `tst_Anotasi.qml` lolos), dan `qmllint` memperingatkan di sisi pemakai: `Binding on deprecated property "label" (Reason: Gunakan teks)` **\[uji\]**. Properti lama tetap berfungsi sampai MAJOR berikutnya.

**Otomatisasi 1: snapshot dan diff API.** Dua skrip kecil memakai `qmldom` untuk mencatat API publik (satu baris per anggota) dan membandingkannya antar versi (`api-snapshot.sh`, `api-diff.sh`):

```bash
#!/usr/bin/env bash                         # api-snapshot.sh <direktori-berisi-.qml>
set -euo pipefail
for f in "$1"/*.qml; do
  nama=$(basename "$f" .qml)
  qmldom -d "$f" 2>/dev/null | jq -r --arg n "$nama" '
    .currentItem.components[""][0].objects[0] as $o
    | ( $o.propertyDefs | to_entries[]
        | "\($n) property \(.key) : \(.value[0].typeName)"
          + (if .value[0].isRequired then " [required]" else "" end)
          + (if .value[0].isReadonly then " [readonly]" else "" end)
          + (if .value[0].isDefaultMember then " [default]" else "" end) ),
      ( ($o.methods // {}) | to_entries[]
        | "\($n) \(if .value[0].methodType == 0 then "signal" else "method" end) \(.key)" )'
done | LC_ALL=C sort
```

```bash
#!/usr/bin/env bash                         # api-diff.sh <snapshot-lama> <snapshot-baru>
set -euo pipefail
hapus=$(LC_ALL=C comm -23 "$1" "$2")        # ada di lama, hilang di baru  -> BREAKING
tambah=$(LC_ALL=C comm -13 "$1" "$2")       # baru di versi baru           -> MINOR
[ -n "$tambah" ] && printf 'MINOR (tambahan):\n%s\n' "$(sed 's/^/  + /' <<<"$tambah")"
if [ -n "$hapus" ]; then printf 'BREAKING (hilang atau berubah):\n%s\n' "$(sed 's/^/  - /' <<<"$hapus")"; exit 1; fi
```

**Bedah kode:** `qmldom -d` — model kode QML sebagai JSON. `jq` — memilih `propertyDefs` (nama, tipe, `isRequired`, `isReadonly`, `isDefaultMember`) dan `methods` (`methodType == 0` berarti signal). `sort` — urutan deterministik agar `diff` stabil. `comm -23` / `comm -13` — baris yang hanya ada di berkas pertama atau hanya di berkas kedua; **hilang atau berubah = breaking**, **baru = minor**. Perubahan tipe tampak sebagai satu baris hilang dan satu baris baru, sehingga otomatis tertangkap.

Snapshot v1.0 (potongan) **\[uji\]**:

```text
Kartu property isi : alias [default]
Kartu property judul : string
Tombol property bahaya : bool
Tombol property melayang : bool [readonly]
Tombol property teks : string [required]
Tombol property tertekan : bool [readonly]
Tombol signal diklik
```

Saya mensimulasikan versi 2 yang buruk (mengganti nama `teks` menjadi `label`, mengubah tipe `bahaya`, mengganti nama signal `diklik` menjadi `diketuk`, menambah `ikon`). Hasil `api-diff.sh` **\[uji\]**:

```text
MINOR (tambahan):
  + Tombol property bahaya : string
  + Tombol property ikon : string
  + Tombol property label : string [required]
  + Tombol signal diketuk
BREAKING (hilang atau berubah):
  - Tombol property bahaya : bool
  - Tombol property teks : string [required]
  - Tombol signal diklik
```

Skrip keluar dengan kode 1 pada kasus ini, sehingga CI dapat menggagalkan perubahan itu.

**Otomatisasi 2: gerbang rilis semver** (`cek-rilis.sh`): perubahan BREAKING hanya boleh bersama kenaikan MAJOR.

```bash
#!/usr/bin/env bash                         # cek-rilis.sh <snapshot-lama> <snapshot-baru> <versi-lama> <versi-baru>
set -euo pipefail
mayor() { echo "${1%%.*}"; }
if ! ./api-diff.sh "$1" "$2" >/dev/null; then          # ada perubahan yang memutus kompatibilitas
    [ "$(mayor "$4")" -gt "$(mayor "$3")" ] || { echo "GAGAL: perubahan BREAKING tetapi MAJOR tidak naik ($3 -> $4)"; exit 1; }
fi
echo "OK ($3 -> $4)"
```

**Bedah kode:** `mayor()` — mengambil angka sebelum titik pertama. `if ! api-diff` — bila diff melaporkan breaking, versi MAJOR baru wajib lebih besar. Hasil uji **\[uji\]**: `1.0.0 → 1.1.0` dengan perubahan breaking **GAGAL** (`GAGAL: perubahan BREAKING tetapi MAJOR tidak naik`); `1.0.0 → 2.0.0` **OK**; tanpa perubahan `1.0.0 → 1.0.1` **OK**.

Batas otomatisasi ini jujur dinyatakan: snapshot hanya menangkap **API**. Perubahan perilaku dan visual ditangkap tes komponen dan tes visual (14.4.4). Format JSON `qmldom` bukan API stabil Qt; kunci versi Qt di CI.

**Changelog** (format *Keep a Changelog*, enam kategori: Added, Changed, Deprecated, Removed, Fixed, Security; bagian `Unreleased` selalu di atas **\[dok\]**):

```markdown
# Changelog
Semua perubahan penting dicatat di sini. Format mengikuti Keep a Changelog dan Semantic Versioning.

## [Unreleased]

## [1.4.0] - 2027-01-15
### Added
- `Tombol.ikon` (opsional).
### Deprecated
- `Antiga.label`; gunakan `teks`. Dihapus di 2.0.0.

## [1.3.1] - 2027-01-02
### Fixed
- Kontras `teksPadaAksen` pada mode gelap kini 6,70:1.
```

**Opsi lain untuk logika yang sama:**

| Opsi | Kapan | Catatan |
| --- | --- | --- |
| `@Deprecated` + changelog (ini) | Pensiun terencana | Diuji di Qt 6.4.2 |
| Peringatan runtime | Perlu terlihat di log saat aplikasi berjalan | `onLabelChanged: console.warn('label dihentikan, gunakan teks')` **\[belum diuji lokal\]** |
| Alias kompatibilitas | Mengganti nama tanpa memutus pemakai | `property alias label: akar.teks` ditandai `@Deprecated` **\[belum diuji lokal\]** |
| Versi tipe di `qmldir` / `QML_ADDED_IN_VERSION` | Pemakai menyematkan versi impor (`import Pustaka 1.2`) | Lihat 14.3.4 dan 14.1 |
| Pembangkit changelog dari riwayat git | Mengurangi kerja | Tetap tulis ringkasan untuk manusia; jangan menumpahkan log git **\[dok\]** |

**Praktik terbaik:**

- Tulis **kebijakan kompatibilitas** (apa yang dijanjikan) di README pustaka.
- Deprecate dulu, hapus di MAJOR berikutnya, dan beri **panduan migrasi**.
- Commit snapshot API untuk setiap rilis; jalankan `cek-rilis.sh` di CI.
- Setiap rilis: tag git, entri changelog bertanggal, versi di CMake diperbarui.
- Jangan memakai ulang nama yang dihapus dengan arti baru.
- Perbaikan kontras atau aksesibilitas boleh sebagai PATCH asalkan tak mengubah API dan ukuran implisit; umumkan.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Aplikasi pemakai rusak setelah «update kecil» | Breaking disisipkan di MINOR atau PATCH | Gerbang `cek-rilis.sh` **\[uji\]** |
| Pemakai kaget saat fitur hilang | Dihapus tanpa pensiun | `@Deprecated`, peringatan lint, lalu hapus di MAJOR **\[uji\]** |
| Tata letak pemakai bergeser setelah rilis | Ukuran implisit berubah | Anggap ukuran implisit bagian API; tes `implicitHeight` |
| Tabel API dan kode berbeda | Dicatat manual | Bangkitkan dari kode (14.4.5) |
| Perubahan perilaku lolos | Snapshot hanya menangkap API | Tes komponen dan visual |

**Referensi:** [Semantic Versioning](https://semver.org/) · [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) · [qmllint](https://doc.qt.io/qt-6/qtqml-tooling-qmllint.html) · [QML Coding Conventions](https://doc.qt.io/qt-6/qml-codingconventions.html) · [qt\_add\_qml\_module](https://doc.qt.io/qt-6/qt-add-qml-module.html)

---

### 14.4.7 Peta keputusan pustaka UI *(TAMBAHAN)*

*Bangun yang perlu; pinjam yang sudah ada.*

**Apa dan mengapa.** Pustaka UI sendiri mahal: API harus dijaga, dokumentasi dan tes dipelihara, rilis dikelola. Bagian ini membantu memutuskan **apakah** dan **sebesar apa** pustaka itu perlu.

```text
 Perlu komponen UI bersama?
 |
 +-- Cukup tampilan dan perilaku standar? -------------------------------> Qt Quick Controls apa adanya (Modul 9.1)
 |
 +-- Perlu tampilan merek sendiri, perilaku standar? --------------------> STYLE kustom untuk Controls (Modul 9.2): API Controls dipertahankan
 |
 +-- Perlu komponen yang tidak ada di Controls? -------------------------> PUSTAKA SENDIRI (modul ini): komponen + token + tes + dokumentasi
 |        +-- hanya satu aplikasi? --------------------------------------> modul tertanam di aplikasi, tanpa janji versi publik
 |        +-- dipakai banyak aplikasi atau tim? -------------------------> modul terpisah berversi (14.3) + snapshot API + semver
 |
 +-- Butuh logika berat atau tipe kuat di komponen? ---------------------> tipe C++ (14.1) dan item kustom (14.2), tetap dikemas di modul yang sama
```

| Pertimbangan | Pustaka sendiri layak bila... | Waspada bila... |
| --- | --- | --- |
| Jumlah pemakai | Dua aplikasi atau lebih, atau lebih dari satu tim | Hanya satu pemakai: cukup modul tertanam |
| Kebutuhan merek | Tampilan harus konsisten lintas produk | Perbedaannya hanya warna: style Controls cukup |
| Perilaku | Komponen baru yang tak ada di Controls | Menduplikasi Controls tanpa alasan |
| Sumber daya | Ada yang memelihara API, tes, dokumen, rilis | Tak ada pemilik: pustaka akan membusuk |

Heuristik praktis: **jangan membangun pustaka sebelum ada tiga pemakaian nyata** komponen yang sama; sebelum itu, salin dan biarkan bentuk API muncul dari kebutuhan.

---

## Penutup Modul 14.4

### Terminologi esensial

| Istilah | Arti singkat |
| --- | --- |
| Design system | Kumpulan komponen, token, aturan, dan dokumentasi yang menjaga konsistensi UI |
| Design token | Nama untuk keputusan desain (warna, jarak, radius, gerak) |
| Token primitif | Nilai mentah palet (`Palet.biru600`) |
| Token semantik | Peran desain (`Tema.aksen`) yang memetakan ke primitif per mode |
| Singleton | Instans tunggal per engine, diakses lewat nama tipe (`Tema`) |
| API stabil | Anggota publik yang dijanjikan tidak berubah tanpa prosedur |
| `required property` | Properti yang wajib diisi pemakai; kegagalan terlihat saat dibuat |
| Default property | Properti penerima anak yang ditulis langsung di dalam komponen |
| Aliran data satu arah | Properti masuk, signal keluar |
| Kontras WCAG | Rasio luminans teks terhadap latar; AA menuntut 4,5:1 untuk teks normal |
| `Accessible` | Atribut terlampir yang menjelaskan peran, nama, dan aksi kepada teknologi bantu |
| `QAccessible` | Antarmuka C++ yang membaca keadaan aksesibel suatu objek |
| `TestCase`, `SignalSpy` | Penyusun tes dan penghitung emisi signal di Qt Quick Test |
| Tes visual | Tes yang membaca piksel hasil render |
| Galeri contoh | Aplikasi yang menampilkan semua komponen dan variannya |
| Semantic Versioning | Skema MAJOR.MINOR.PATCH dengan arti tetap |
| Breaking change | Perubahan yang merusak pemakai tanpa mereka mengubah apa pun (API, perilaku, atau visual) |
| Deprecated | Fitur yang masih berfungsi tetapi dijadwalkan dihapus |
| Snapshot API | Daftar API publik per versi untuk dibandingkan otomatis |
| Changelog | Catatan perubahan tiap versi untuk manusia |

### Latihan 15 menit (dari kurikulum)

**Tugas.** Pilih tiga komponen dari proyek latihan, tulis halaman dokumentasi singkat untuk masing-masing, dan perbaiki API yang terasa janggal.

**Contoh jawaban untuk `Tombol`:**

```markdown
# Tombol
**Tujuan.** Memicu satu aksi. **Sejak:** 1.0

| Properti | Tipe | Wajib | Keterangan |
| --- | --- | --- | --- |
| `teks` | `string` | ya | Label yang tampil dan dibacakan pembaca layar |
| `bahaya` | `bool` | tidak | Varian merah untuk aksi merusak |
| `enabled` | `bool` | tidak | Bawaan `Item`; nonaktif tak memicu `diklik` |

Signal: `diklik()`. Keyboard: Spasi dan Enter saat fokus. Aksesibilitas: peran Button, nama = `teks`.

    Tombol { teks: 'Simpan'; onDiklik: simpan() }
```

**API janggal yang lazim dan perbaikannya:**

| Janggal | Perbaikan |
| --- | --- |
| Status buatan sendiri (`aktif`) | Pakai `enabled` bawaan **\[uji\]** |
| Warna dan jarak diberikan sebagai properti publik mentah | Pakai token; buka varian (`bahaya`) bukan warna |
| Fungsi sebagai properti (`onKlik: function...`) | Signal `diklik()` |
| Mode berupa string bebas (`mode: 'besar'`) | Enum bertipe (14.1.2) |
| Properti wajib dibiarkan opsional | `required property` **\[uji\]** |
| Ukuran dipaku di komponen | `implicitWidth` / `implicitHeight` dari token |

**Tantangan opsional:** tambahkan komponen keempat (mis. `Pil`) lengkap dengan tes, halaman dokumentasi, entri galeri, dan jalankan `cek-token.sh`, `qmllint`, `qmltestrunner`, serta `cek-rilis.sh` sebagai satu rangkaian.

### Cek pemahaman, dengan jawaban

1. **Apa yang dimaksud *breaking change* pada komponen UI?** Perubahan yang membuat kode atau tampilan pemakai, yang sebelumnya benar, menjadi salah tanpa mereka mengubah apa pun. Ada tiga dimensi: API (hapus atau ganti nama anggota, ubah tipe, jadikan `required`), perilaku (default atau semantik), dan visual (ukuran implisit, token publik). Contoh nyata: mengganti nama `teks` menjadi `label` tertangkap sebagai BREAKING **\[uji\]**.
2. **Mengapa token dibuat tiga tingkat?** Primitif mengubah merek, semantik memetakan peran per mode, komponen hanya membaca semantik; hasilnya mode gelap dan tema baru tak menyentuh komponen.
3. **Mengapa `Tombol` memakai `enabled` dan bukan `aktif`?** Properti bawaan dikenali perkakas dan teknologi bantu; status buatan sendiri tidak. Catatan: laporan `disabled` di antarmuka aksesibel berbeda antar versi Qt **\[uji\]**.
4. **Apa gunanya tes kontras di tingkat token?** Mendeteksi masalah sebelum rilis: putih di atas `biru500` hanya 3,68:1 dan akan gagal AA, sedangkan `biru700` 6,70:1 **\[uji\]**.
5. **Mengapa tabel API dibangkitkan dari kode?** Tabel tulisan tangan menyimpang; hasil `qmldom` dan `jq` selalu sesuai kode **\[uji\]**.
6. **Urutan pensiun fitur yang benar?** Tandai `@Deprecated` dan umumkan di MINOR, pertahankan sambil `qmllint` memperingatkan, hapus di MAJOR berikutnya dengan panduan migrasi **\[uji\]**.
7. **Mengapa tes harus mengembalikan keadaan singleton?** `Tema` global; tes yang mengubah `Tema.gelap` tanpa pemulihan memengaruhi tes lain **\[uji\]**.
8. **Kapan style Controls lebih tepat daripada pustaka sendiri?** Bila perilaku standar sudah cukup dan yang berbeda hanya tampilan merek (Modul 9.2).

### Jembatan ke modul berikutnya

- **14.5:** membaca source Qt: bagaimana Controls memisahkan *template* (perilaku) dan *style* (tampilan), serta cara Qt menjaga kompatibilitas API.
- **14.6:** memakai atau memperluas pustaka UI milik proyek lain: baca snapshot API dan titik ekstensinya sebelum mengubah apa pun.
- **14.7:** memilih modul Qt (Controls, Quick 3D, Charts) dengan pertimbangan lisensi dan biaya.

### Catatan versi

| Hal | Keterangan | Sumber |
| --- | --- | --- |
| `@Deprecated` pada properti QML | Diterima engine dan diperingatkan `qmllint` di Qt 6.4.2 | **\[uji\]** |
| `Qt.styleHints.colorScheme` | Sejak Qt 6.5 | **\[dok\]** |
| Laporan `disabled` di `QAccessible` untuk `enabled: false` | `0` di Qt 6.4.2; kode sumber terbaru menyetel `true` | **\[uji, dok\]** |
| Format JSON `qmldom` | Bukan API stabil; kunci versi Qt di CI | **\[dok\]** |
| `grabImage`, `SignalSpy`, `createTemporaryObject` | Bekerja seperti dijelaskan di Qt 6.4.2 | **\[uji\]** |
| Seluruh uji | Qt 6.4.2, Linux (Ubuntu 24.04), offscreen + software | **\[uji\]** |

### Referensi utama modul

[QML Coding Conventions](https://doc.qt.io/qt-6/qml-codingconventions.html) · [Best Practices for QML and Qt Quick](https://doc.qt.io/qt-6/qtquick-bestpractices.html) · [Customizing Qt Quick Controls](https://doc.qt.io/qt-6/qtquickcontrols-customize.html) · [Accessible QML Type](https://doc.qt.io/qt-6/qml-qtquick-accessible.html) · [Accessibility for Qt Quick Applications](https://doc.qt.io/qt-6/accessible-qtquick.html) · [TestCase QML Type](https://doc.qt.io/qt-6/qml-qttest-testcase.html) · [qmllint](https://doc.qt.io/qt-6/qtqml-tooling-qmllint.html) · [Semantic Versioning](https://semver.org/) · [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) · [WCAG 2.1: Contrast (Minimum)](https://www.w3.org/TR/WCAG21/#contrast-minimum)

---

*Anda kini dapat menjaga janji sebuah pustaka UI dengan tes, token, dan aturan versi, bukan dengan harapan. Terus berevolusi.*

## Modul 14.5 — Membaca dan Belajar dari Source Qt

**Cara verifikasi modul ini.** Saya menyiapkan proyek lab `lab145` (Qt 6.4.2) dan mengambil source `qtdeclarative` serta `qtbase` pada tag `v6.4.2`, ditambah `qtdeclarative` pada tag `v6.12.1` (tag terbaru yang terlihat di mirror GitHub pada 22 Desember 2026). Lalu saya: membaca langsung berkas source; menjalankan program penyelidik C++ yang mencetak rantai kelas `Button` di empat style; menguji urutan `Component.onCompleted`; menjalankan jejak impor dan plugin; mengompilasi satu berkas dengan makro deprecation; memasang breakpoint `gdb` di `QQuickRectangle::updatePaintNode`; menjalankan satu berkas tes upstream dengan `qmltestrunner`; dan menelusuri riwayat git pada klon tanpa blob. Label sama: **\[uji\]**, **\[dok\]** (dokumentasi Qt 6.12), **\[belum diuji lokal\]**, ditambah satu label baru: **\[src\]** untuk fakta yang saya baca langsung di source tag tertentu tanpa menjalankannya. Nomor baris selalu disertai tag-nya karena bergeser antarversi.

### Daftar isi modul

1. **14.5.0** Lab: source yang cocok dengan versi, perkakas, program penyelidik *(TAMBAHAN)*
2. **14.5.1** Peta repositori Qt — modul, folder `src`, header publik dan privat, cara mencari
3. **14.5.2** Membaca header dan implementasi — studi kasus `Rectangle` dari properti sampai node
4. **14.5.3** Membaca Controls — template (perilaku), style (tampilan), pemilihan style
5. **14.5.4** Membaca mesin QML — jejak impor, plugin, urutan `Component.onCompleted`
6. **14.5.5** Evolusi API dan kompatibilitas — d-pointer, revisi, deprecation, tes BIC, riwayat git
7. **14.5.6** Debugging ke dalam Qt — kategori log, variabel lingkungan, `gdb`, debuginfod
8. **14.5.7** Tes sebagai dokumentasi — membaca dan menjalankan tes upstream
9. **14.5.8** Dari membaca ke kontribusi — laporan bug, Gerrit, kebijakan commit *(ringkas)*
10. **14.5.9** Peta keputusan membaca source *(TAMBAHAN)*
11. **Penutup**: terminologi, latihan, cek pemahaman, jembatan, catatan versi, referensi

### Audit singkat sebelum memulai

| # | Lokasi | Temuan | Tindakan |
| --- | --- | --- | --- |
| 1 | Sumber kurikulum | Bagian kurikulum yang saya baca untuk 14.5 adalah entri Edisi Revisi («Rekayasa mandiri dan riset», 20 butir) dan butir 14.5 dari teks Fase 14 yang Anda kirim (jejaknya ada di audit awal dokumen ini). Teks README.md terbaru untuk 14.5 tidak terlampir di percakapan ini, jadi urutan butirnya mungkin berbeda dari yang saya pakai | Lingkup dipertahankan pada membaca, menelusuri, debugging, dan kontribusi ringkas; butir benchmark, prototyping, riset keamanan, dan framework mandiri sudah punya rumah di modul lain (11.4, 13.1, 14.1–14.4). Bila teks 14.5 Anda berbeda, kirim bagiannya dan saya selaraskan |
| 2 | Contoh minimal, `git clone https://code.qt.io/qt/qtdeclarative.git` | Perintah itu mengambil cabang `dev` (pengembangan, di depan versi yang terpasang) dan seluruh riwayat. Nomor baris dan perilaku bisa berbeda dari Qt di mesin Anda: `QQuickRectangle::updatePaintNode` mulai di baris 526 dan panjangnya 63 baris pada 6.4.2, tetapi mulai di baris 774 dan 92 baris pada 6.12.1 **\[uji\]** | Ambil tag yang sama dengan Qt terpasang: `git clone --depth 1 --branch v<versi> ...` (3,6 detik untuk 6.4.2 **\[uji\]**); catat tag di setiap rujukan |
| 3 | Contoh minimal, `grep -rn 'updatePaintNode' src/quick` dipotong `head` | Ada 77 baris di 43 berkas, dan hasil teratas berasal dari dokumentasi (`scenegraph.qdoc`), bukan implementasi **\[uji\]** | Persempit dengan nama kelas: `rg -n 'QQuickRectangle::updatePaintNode' src/quick` (14.5.2) |
| 4 | Audit awal dokumen, butir 5 (pola `class QQuickRectangle`) | Dibuktikan ulang pada tag: `rg -n 'class QQuickRectangle' src/quick` hanya menemukan deklarasi maju, `friend`, dan kelas `QQuickRectanglePrivate`. Pola `rg -n 'class .*\bQQuickRectangle\b *:' src/quick` menemukan deklarasi sebenarnya di `qquickrectangle_p.h` baris 128 pada 6.4.2, dan juga di 6.12.1 (makro ekspor berubah dari `Q_QUICK_PRIVATE_EXPORT` menjadi `Q_QUICK_EXPORT`) **\[uji\]** | Pola yang diperbaiki dipakai di 14.5.1 |
| 5 | Latihan, «referensi baris» | Nomor baris rapuh (lihat butir 2). Rujukan yang awet menyebut berkas, fungsi, dan tag | Format `berkas:fungsi @tag` dipakai di seluruh modul dan di contoh jawaban latihan |
| 6 | Daftar isi, «Catatan rilis» | Pada kedua tag (6.4.2 dan 6.12.1) folder `dist/` hanya berisi berkas `changes-*` sampai `changes-6.0.0` **\[uji\]**; catatan rilis seri 6 tidak ada di sana | Sumber perubahan: dokumentasi (`\since`, halaman Qt Releases), `git log`, dan `git tag --contains` (14.5.5) |
| 7 | Kesalahan umum | Dua butir lama benar (mengandalkan jawaban forum tanpa memeriksa source versi Anda; laporan bug tanpa contoh minimal). Tambahan dari uji: membaca cabang `dev` padahal memakai rilis; menganggap urutan `Component.onCompleted` dijamin; memakai header `_p.h` seolah API publik | Masuk ke tabel kesalahan di tiap subbagian |
| 8 | Referensi | Edisi Revisi menautkan wiki kontribusi dengan garis bawah (`Qt_Contribution_Guidelines`); halaman yang saya temukan dan baca lewat pencarian memakai tanda hubung (`Qt-Contribution-Guidelines`) **\[dok\]** | Modul ini memakai tautan yang saya verifikasi |

### Pembaruan daftar kurikulum Modul 14.5 (TAMBAHAN)

```text
14.5.0 Lab: source yang cocok dengan versi, perkakas, program penyelidik (baru) · 14.5.1 Peta repositori Qt (modul, folder src, header publik dan privat, cara mencari) · 14.5.2 Membaca header dan implementasi (Rectangle dari properti sampai node) · 14.5.3 Membaca Controls (template, style, pemilihan style) · 14.5.4 Membaca mesin QML (jejak impor, plugin, urutan Component.onCompleted) · 14.5.5 Evolusi API dan kompatibilitas (d-pointer, revisi, deprecation, tes BIC, riwayat git) · 14.5.6 Debugging ke dalam Qt (kategori log, variabel lingkungan, gdb, debuginfod) · 14.5.7 Tes sebagai dokumentasi (membaca dan menjalankan tes upstream) · 14.5.8 Dari membaca ke kontribusi (laporan bug, Gerrit, kebijakan commit; ringkas) · 14.5.9 Peta keputusan membaca source (baru)
```

### Deskripsi konkret dan peran dalam kurikulum

Modul ini mengubah Qt dari kotak hitam menjadi bahan bacaan. Anda belajar menemukan kode yang tepat di antara jutaan baris, membacanya dengan peta konsep dari modul sebelumnya, memastikan bahwa yang dibaca cocok dengan versi yang dijalankan, lalu memakai hasilnya untuk menjawab pertanyaan, men-debug, menjaga kompatibilitas, dan bila perlu melaporkan masalah ke hulu. Ia adalah sintesis: 11.1 dan 14.2 memberi peta untuk membaca `Rectangle`; 14.3 memberi peta untuk membaca impor dan plugin; 9.2 dan 14.4 memberi peta untuk membaca Controls; 12.1 dan 12.3 memberi alat debugging dan tes.

### Konsep kunci dan filosofi

Membaca source Qt itu seperti membaca denah gedung sebelum mencari satu ruangan. Anda tidak menyusuri setiap lorong: Anda memakai papan petunjuk (nama kelas, teks log, nama tes), memastikan denahnya untuk gedung yang benar (versi), masuk ke ruangnya, lalu mencoba pintunya (program kecil) sebelum berkata «pintu ini terkunci». Setiap subbagian menjawab: *bagaimana saya tahu ini benar untuk versi saya, dan bagaimana saya membuktikannya?*

```text
 PERTANYAAN   («mengapa urutannya begini?»)
     |  tentukan versi (pacman -Q, lalu tag git)
     v
 PETA         modul -> folder -> berkas                 <- 14.5.1
     |  cari titik masuk (nama kelas, teks log, nama tes)
     v
 BACA         header -> implementasi -> tes             <- 14.5.2, 14.5.3, 14.5.4, 14.5.7
     |  rumuskan hipotesis
     v
 BUKTI        program kecil, log, gdb                   <- 14.5.0, 14.5.6
     |  catat sebagai berkas:fungsi @tag
     v
 JAWABAN      atau laporan bug dengan contoh minimal    <- 14.5.5, 14.5.8
```

Tiga aturan menyertai semuanya: **versi dulu** (baca tag yang sama dengan Qt yang dijalankan), **bukti, bukan dugaan** (hasil membaca diuji dengan program kecil, log, atau `gdb`), dan **rujukan yang awet** (`berkas:fungsi @tag`, bukan nomor baris). Prinsip keamanan dan kualitas yang sama dengan modul sebelumnya berlaku: *batas yang jelas, pemeriksaan otomatis, dan tidak ada keadaan tersembunyi*. Di sini artinya: pengetahuan dari source adalah *hipotesis* sampai diuji, dan header `_p.h` bukan janji.

### Hubungan dengan modul lain

| Arah | Modul | Hubungan |
| --- | --- | --- |
| Prasyarat | 10.2, 10.3 | `QObject`, meta-object, registrasi tipe (cara membaca `Q_OBJECT`, `Q_PROPERTY`, `QML_ELEMENT` di header Qt) |
| Prasyarat | 11.1, 14.2 | Scene graph dan `QQuickItem` kustom (peta untuk membaca `Rectangle`) |
| Prasyarat | 9.2, 14.4 | Style Controls; pustaka UI (peta untuk membaca template dan style) |
| Prasyarat | 8.1, 14.3 | Modul QML, impor, plugin (peta untuk membaca `qqmlimport.cpp` dan `qpluginloader.cpp`) |
| Prasyarat | 12.1, 12.3 | Debugging QML; Qt Quick Test (alat dan tes upstream) |
| Pendukung | 13.4 | Git, changelog, rilis (riwayat git dan Gerrit memakai keterampilan yang sama) |
| Penerus | 14.6 | Menambah fitur pada proyek asing (teknik membaca dan menelusuri yang sama pada kode orang lain) |
| Penerus | 14.7 | Peta keputusan modul Qt (pertanyaan «modul mana?» dijawab bersama peta repositori di 14.5.1) |

---

### 14.5.0 Lab: source yang cocok dengan versi, perkakas, program penyelidik *(TAMBAHAN)*

*Membaca tanpa mencoba melahirkan keyakinan palsu; mencoba tanpa membaca melahirkan kebetulan.*

**Apa dan mengapa.** Lab ini menyatukan dua hal: source Qt pada **tag yang sama dengan Qt yang Anda jalankan**, dan satu folder kerja kecil (`lab145`) untuk membuktikan hasil bacaan. Semua subbagian berikutnya memakai keduanya. Tag yang sama itu penting: fungsi `QQuickRectangle::updatePaintNode` bergeser dari baris 526 ke baris 774 dan memanjang dari 63 ke 92 baris antara 6.4.2 dan 6.12.1 **\[uji\]**; membaca versi yang salah menghasilkan kesimpulan yang salah.

```text
 ~/src/
 +-- qtdeclarative-6.4.2/   QML engine, Qt Quick, Controls   (git clone --depth 1 --branch v6.4.2)
 +-- qtbase-6.4.2/          QtCore, QtGui, pemuat plugin     (git clone --depth 1 --branch v6.4.2)
 lab145/
 +-- CMakeLists.txt  main.cpp  Main.qml   program penyelidik: rantai kelas Button per style   (14.5.3)
 +-- urutan/Urutan.qml                    urutan Component.onCompleted                       (14.5.4)
 +-- Impor.qml                            jejak impor dan plugin                             (14.5.4)
 +-- depr/depr.cpp                        makro deprecation                                  (14.5.5)
 +-- rect.qml                             Rectangle untuk gdb                                (14.5.6)
```

**Langkah 1 — tentukan versi yang terpasang** (Arch; **\[belum diuji lokal\]** karena sandbox saya Ubuntu):

```bash
pacman -Q qt6-base qt6-declarative          # mis. «qt6-declarative 6.x.y-1»
ver=$(pacman -Q qt6-declarative | awk '{print $2}' | sed -E 's/^([0-9.]+).*/\1/')
git ls-remote --tags --refs https://github.com/qt/qtdeclarative.git "v$ver"   # tag-nya ada?
```

**Bedah:** `sed` mengambil angka dan titik di awal sehingga nomor rilis paket (`-1`) terbuang; `git ls-remote` memeriksa tag tanpa mengunduh apa pun. Perintah serupa tanpa pola dipakai di sandbox untuk mencari tag terbaru (`v6.12.1`) **\[uji\]**.

**Langkah 2 — ambil source pada tag itu:**

```bash
mkdir -p ~/src && cd ~/src
git clone --depth 1 --branch "v$ver" https://code.qt.io/qt/qtdeclarative.git qtdeclarative-$ver
git clone --depth 1 --branch "v$ver" https://code.qt.io/qt/qtbase.git        qtbase-$ver
```

**Bedah:** `--branch "v$ver"` meminta **tag**, bukan cabang `dev`. `--depth 1` mengambil satu snapshot tanpa riwayat: cepat dan hemat (riwayat penuh dibahas di 14.5.5). `code.qt.io` adalah alamat resmi; mirror GitHub (`https://github.com/qt/qtdeclarative.git` dan `.../qtbase.git`) berisi tag yang sama dan hanya-baca. Dari sandbox saya hanya GitHub yang dapat dijangkau, jadi alamat `code.qt.io` **\[belum diuji lokal\]**. Kloning dari GitHub **\[uji\]**: `qtdeclarative` `v6.4.2` 3,6 detik (175 MB di disk), `qtbase` `v6.4.2` 10,8 detik (353 MB).

**Langkah 3 — perkakas:**

| Alat | Fungsi |
| --- | --- |
| `rg` (ripgrep) | Pencarian regex cepat yang menghormati `.gitignore`; alat utama membaca source |
| `git` | `log`, `blame`, `tag --contains`, `describe` (14.5.5) |
| `gdb` | Breakpoint pada fungsi Qt yang diekspor (14.5.6) |
| `qml`, `qmllint`, `qmltestrunner` | Menjalankan, melint, dan menguji QML (12.2, 12.3) |
| `cmake`, `ninja` | Membangun program penyelidik |

Arch: `sudo pacman -S --needed git ripgrep gdb cmake ninja qt6-declarative` (periksa nama biner dengan `pacman -Ql qt6-declarative | rg 'bin/'`, seperti di 14.4) **\[belum diuji lokal\]**. Ubuntu di sandbox, yang memecah modul QML menjadi paket terpisah **\[uji\]**: `apt-get install ripgrep gdb cmake ninja-build qt6-base-dev qt6-declarative-dev qt6-declarative-dev-tools qml-qt6 qml6-module-qtquick qml6-module-qtquick-controls qml6-module-qtquick-templates qml6-module-qtquick-window qml6-module-qtquick-layouts qml6-module-qttest`.

**Langkah 4 — program penyelidik.** `CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.21)
project(lab145 LANGUAGES CXX)
find_package(Qt6 REQUIRED COMPONENTS Quick QuickControls2)
qt_standard_project_setup()
set(CMAKE_CXX_STANDARD 17)
qt_add_executable(selidik main.cpp)
target_link_libraries(selidik PRIVATE Qt6::Quick Qt6::QuickControls2)
```

`Main.qml`:

```qml
import QtQuick.Controls

Button { text: "Simpan" }
```

`main.cpp`:

```cpp
#include <QGuiApplication>
#include <QQmlEngine>
#include <QQmlComponent>
#include <QQuickStyle>
#include <QMetaObject>
#include <QDebug>
#include <memory>

// Rantai kelas sebuah objek: nama kelas meta-objectnya, lalu superclass-nya ke atas.
static QString rantai(const QObject *o)
{
    QStringList n;
    for (auto *m = o->metaObject(); m; m = m->superClass())
        n << QString::fromLatin1(m->className());
    return n.join(QStringLiteral(" -> "));
}

int main(int argc, char **argv)
{
    QGuiApplication app(argc, argv);
    QQmlEngine engine;
    QQmlComponent c(&engine, QUrl::fromLocalFile(QStringLiteral("Main.qml")));
    std::unique_ptr<QObject> root(c.create());
    if (!root) { qWarning().noquote() << c.errorString(); return 1; }

    qInfo().noquote() << "style       :" << QQuickStyle::name();
    qInfo().noquote() << "Button      :" << rantai(root.get());
    for (const char *p : {"background", "contentItem"}) {
        auto *o = root->property(p).value<QObject *>();
        qInfo().noquote() << QStringLiteral("%1").arg(QLatin1String(p), -12) << ":"
                          << (o ? rantai(o) : QStringLiteral("(null)"));
    }
    return 0;
}
```

**Bedah kode, kata per kata:**

- `rantai()` — menelusuri `metaObject()` lalu `superClass()` sampai habis. Setiap kelas ber-`Q_OBJECT` punya satu meta-object; tipe yang dibuat dari berkas QML mendapat nama sintetis berakhiran `_QMLTYPE_<n>`. Angka `n` hanyalah penghitung internal engine dan berbeda antarsesi **\[uji\]** (2, 3, 8, dan 2 pada empat style di bawah).
- `QQmlComponent c(&engine, QUrl::fromLocalFile(...))` dan `c.create()` — membuat objek dari berkas QML tanpa jendela. Cukup, karena `Button` adalah `Item` dan tidak butuh `Window` untuk dibuat.
- `root->property(p).value<QObject *>()` — membaca `background` dan `contentItem` lewat sistem properti. Tipe aslinya `QQuickItem *`, dan dapat diambil sebagai `QObject *` karena `QQuickItem` turunan `QObject`.
- `QQuickStyle::name()` — nama style efektif setelah proses pemilihan (14.5.3). Memakai `Qt6::QuickControls2` untuk fungsi ini.
- `if (!root) { ... c.errorString() }` — galat pemuatan QML ditampilkan, bukan dibiarkan diam.

**Menjalankan:**

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release && cmake --build build
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software QT_QUICK_CONTROLS_STYLE=Basic timeout 20 ./build/selidik
```

`QT_QPA_PLATFORM=offscreen` — tanpa layar. `QT_QUICK_BACKEND=software` — renderer software, tanpa GPU. `timeout 20` — pagar agar perintah tidak menggantung.

**Hasil uji \[uji, Qt 6.4.2\]:**

```text
style       : Basic
Button      : Main_QMLTYPE_2 -> Button_QMLTYPE_1 -> QQuickButton -> QQuickAbstractButton -> QQuickControl -> QQuickItem -> QObject
background   : QQuickRectangle -> QQuickItem -> QObject
contentItem  : QQuickIconLabel -> QQuickItem -> QObject
```

Empat baris ini adalah ringkasan seluruh 14.5.3: `Button` yang Anda tulis di QML adalah tipe QML (`Button_QMLTYPE_1`, dari berkas `Button.qml` milik style) yang mewarisi kelas C++ **template** `QQuickButton`; gambarnya (`background`) adalah `Rectangle` biasa.

**Opsi lain untuk mendapatkan source:**

| Cara | Kelebihan | Kekurangan | Kapan |
| --- | --- | --- | --- |
| `git clone --depth 1 --branch v<ver>` (dipakai di sini) | Cepat, cocok dengan versi terpasang | Tanpa riwayat | Membaca dan menjalankan |
| Klon penuh (`git clone <url>`) | Riwayat lengkap | Besar; bawaannya cabang `dev` | Riset riwayat (14.5.5) |
| Klon tanpa blob (`--filter=blob:none`) | Riwayat lengkap; `.git` `qtdeclarative` hanya sekitar 57 MB untuk 40.380 commit **\[uji\]** | Berkas diunduh saat dibutuhkan (`blame`, `-S` perlu jaringan) | Riwayat dengan disk hemat |
| Arsip source dari unduhan Qt | Satu paket untuk semua modul | Tanpa riwayat **\[belum diuji lokal\]** | Tanpa jaringan git |
| Repositori paket distro (Arch: `pkgctl repo clone qt6-declarative`) | Memperlihatkan patch yang ditambahkan distro | Bukan source Qt itu sendiri **\[belum diuji lokal\]** | Perilaku distro berbeda dari upstream |
| Penjelajah daring (cgit `code.qt.io`, GitHub) | Tanpa unduhan | Tidak bisa `rg` lintas berkas | Melihat sekilas |

**Praktik terbaik:**

- Satu folder per tag (`qtdeclarative-6.4.2`, `qtdeclarative-6.12.1`) dan jangan menimpa, agar bisa `diff` antarversi (14.5.2).
- Jangan mengubah hasil klon; untuk bereksperimen, buat salinan atau cabang.
- Selalu catat tag di rujukan: `berkas:fungsi @tag`.
- Jalankan program uji dengan `offscreen`, `QT_QUICK_BACKEND=software`, dan `timeout`, agar bisa berjalan lewat SSH atau CI.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Kode yang dibaca tidak cocok dengan perilaku program | Klon bawaan adalah `dev`, sedangkan yang terpasang rilis | `--branch v<ver>` **\[uji\]** |
| `git clone --branch` gagal karena cabang atau tag tidak ditemukan | Tag tidak ada: nomor versi paket distro berbeda atau salah ketik | `git ls-remote --tags --refs <url>` untuk melihat tag yang ada **\[uji\]** |
| `find_package(Qt6 ... QuickControls2)` gagal | Paket pengembangan QML tidak terpasang | Pasang paket dev QML (Arch: sudah ikut `qt6-declarative`) |
| `qml` gagal memuat modul pada Ubuntu | Modul QML dipecah menjadi paket `qml6-module-*` | Pasang paket modul yang bersangkutan **\[uji\]** |
| Perintah menggantung tanpa keluaran | `qml` tidak berhenti sendiri bila tidak ada `Qt.quit()` | Tambah `Timer { running: true; interval: 1; onTriggered: Qt.quit() }` dan bungkus dengan `timeout` **\[uji\]** |

**Referensi:** [Qt Releases](https://doc.qt.io/qt-6/qt-releases.html) · [qtdeclarative di GitHub (mirror)](https://github.com/qt/qtdeclarative) · [qtdeclarative di cgit code.qt.io](https://code.qt.io/cgit/qt/qtdeclarative.git/)

---

### 14.5.1 Peta repositori Qt

*Di perpustakaan sebesar ini, yang menyelamatkan Anda adalah katalognya, bukan menyusuri rak demi rak.*

**Apa dan mengapa.** Qt bukan satu repositori, melainkan puluhan «modul», masing-masing repositori git sendiri di bawah organisasi `qt`: `qtbase`, `qtdeclarative`, `qtshadertools`, `qtsvg`, `qtwayland`, `qttools`, `qtquick3d`, `qtmultimedia`, `qt5compat`, `qtcharts`, `qtgraphs`, dan seterusnya (semuanya saya pastikan ada di mirror GitHub dengan `git ls-remote` **\[uji\]**). Untuk QML dan Qt Quick, dua repositori cukup: `qtbase` (fondasi: `QObject`, meta-object, `QPluginLoader`, `QLoggingCategory`) dan `qtdeclarative` (mesin QML, Qt Quick, Controls). Subbagian ini menjawab: «kalau saya ingin tahu X, buka repositori dan folder mana?»

**Konsep dan filosofi.** Tiga lapis nama harus selalu dipetakan: nama **QML** (`Rectangle`), nama **C++** (`QQuickRectangle`), dan nama **berkas** (`qquickrectangle.cpp`). Konvensinya membantu: tipe QML `Rectangle` adalah kelas `QQuickRectangle` (awalan `QQuick` ditambah nama), ditulis di `qquickrectangle_p.h` dan `qquickrectangle.cpp` (huruf kecil semua), dan didaftarkan ke QML oleh makro `QML_NAMED_ELEMENT(Rectangle)` di header itu **\[src\]**. Tetapi konvensi bukan hukum: satu header bisa memuat beberapa kelas, dan tipe style Controls bahkan ditulis dalam QML (14.5.3).

**Peta `qtdeclarative` pada tag `v6.4.2` \[src, uji\]:**

| Folder | Isi | Nama publik |
| --- | --- | --- |
| `src/qml` | Mesin QML: parser, compiler, `jsruntime` (JavaScript), `QQmlEngine`, `QQmlComponent`, impor (`qml/qqmlimport.cpp`) | `QtQml` |
| `src/qmlmodels`, `src/qmlworkerscript` | `ListModel`, `DelegateModel`, `WorkerScript` | `QtQml.Models`, `QtQml.WorkerScript` |
| `src/quick` | Qt Quick: `items/` (Item, Rectangle, Text, ...), `scenegraph/`, `handlers/`, `util/`, `window/`, `accessible/` | `QtQuick` |
| `src/quicktemplates2` | Kelas C++ **perilaku** control (`QQuickButton` dan kawan-kawan), tanpa tampilan | `QtQuick.Templates` |
| `src/quickcontrols2` | Modul `QtQuick.Controls` dan style; satu folder per style: `basic`, `fusion`, `imagine`, `material`, `universal`, `windows`, `macos`, `ios` | `QtQuick.Controls` |
| `src/quickcontrols2impl` | Tipe bantu bersama style (`IconLabel`, `PaddedRectangle`) | `QtQuick.Controls.impl` |
| `src/quicklayouts`, `src/quickdialogs2`, `src/quickshapes`, `src/quickwidgets`, `src/particles` | Layout, dialog, `Shape`, `QQuickWidget`, partikel | modul masing-masing |
| `src/qmltest`, `src/quicktestutils`, `src/quickcontrolstestutils` | Qt Quick Test dan pembantu tes | `QtTest` |
| `src/qmlcompiler`, `src/qmldom`, `src/qmltyperegistrar`, `src/qmlintegration` | Alat dan makro registrasi (14.1, 14.3) | — |
| `src/plugins`, `src/imports` | Plugin QML dan modul impor | — |
| `tools/` | Program: `qml`, `qmllint`, `qmlformat`, `qmlls`, `qmltestrunner`, `qmlcachegen`, dan lainnya | — |
| `tests/auto`, `examples` | Tes dan contoh (14.5.7) | — |

**Peta `qtbase` (bagian yang relevan) \[src\]:** `src/corelib` (`QObject`, `QMetaObject`, `QLoggingCategory`, dan `plugin/` berisi `qpluginloader.cpp`, `qlibrary.cpp`, `qfactoryloader.cpp`), `src/gui` (`QGuiApplication`, `QWindow`, RHI), `src/network`, `src/testlib` (Qt Test), `src/plugins` (plugin platform seperti `offscreen`, `xcb`).

**Peta yang berubah antarversi \[src\].** Folder tidak abadi. Pada `v6.12.1`, `quicktemplates2` menjadi `quicktemplates`, `quickcontrols2` menjadi `quickcontrols`, `quickcontrols2impl` menjadi `quickcontrolsimpl`, `quickdialogs2` menjadi `quickdialogs`, dan `quicknativestyle` pindah ke dalam `quickcontrols`; folder style bertambah (`fluentwinui3`, `native`). Muncul juga `src/qmllint`, `src/qmlformat`, `src/qmlls`, `src/qmltc`, `src/qmlpreview`, serta modul baru seperti `src/effects`, `src/qmlnetwork`, dan `src/quickvectorimage`. Akibatnya, perintah yang memakai jalur `src/quickcontrols2` hanya berlaku untuk seri 6 awal. Selalu mulai dengan `ls src` pada tag Anda.

**Header publik, privat, dan privat-implementasi:**

| Pola nama | Arti | Jaminan | Contoh |
| --- | --- | --- | --- |
| `qquickitem.h` (tanpa `_p`) | Header **publik**; ikut terpasang di `QtQuick/` | Kompatibilitas sumber dan biner dalam satu seri mayor **\[dok\]** | `QQuickItem` |
| `qquickrectangle_p.h` | Header **privat**: deklarasi kelas internal (tetap diekspor agar plugin Qt lain bisa memakainya) | Tidak ada; komentar di tiap berkas menyatakan isinya dapat berubah antarversi tanpa pemberitahuan, bahkan dihapus **\[src\]** | `QQuickRectangle` |
| `qquickrectangle_p_p.h` | Header privat **implementasi**: kelas `...Private` (pola d-pointer, 14.5.5) | Sama | `QQuickRectanglePrivate` |
| `qquickrectangle.cpp` | Implementasi | — | `updatePaintNode` |

Di `src/quick` pada 6.4.2 ada **33 header publik, 234 header `_p.h`, dan 44 header `_p_p.h`** **\[uji\]**: sekitar 89 persen header Qt Quick bersifat privat. Konsekuensinya dua arah. Untuk **membaca**, hampir semua kelas menarik (termasuk `QQuickRectangle`) ada di header privat; QML API-nya publik, C++ API-nya tidak. Untuk **memakai**, mengikat aplikasi pada header `_p.h` berarti mengikatnya pada versi Qt tertentu. Di Ubuntu, header privat Qt Quick berada di paket terpisah `qt6-declarative-private-dev` (ada di arsip, tidak terpasang di sandbox) **\[uji\]**. Di Arch, periksa dengan `pacman -Ql qt6-declarative | rg '/private/'` **\[belum diuji lokal\]**.

**Resep pencarian** (dijalankan di `~/src/qtdeclarative-6.4.2`):

```bash
rg -n 'class .*\bQQuickRectangle\b *:' src/quick                       # (1) deklarasi kelas
rg -n 'QQuickRectangle::updatePaintNode' src/quick                     # (2) definisi fungsi anggota
rg --files -g 'qquickrectangle*' src/quick                             # (3) berkas menurut nama
rg -n 'QML_NAMED_ELEMENT\(Rectangle\)' src                             # (4) nama QML -> kelas C++
rg -n 'is not available in' src/qml                                    # (5) teks galat -> kode
rg -n 'Q_PROPERTY\(QColor color' src/quick/items/qquickrectangle_p.h   # (6) properti
rg --files -g 'Button.qml' src/quickcontrols2                          # (7) berkas QML milik style
git grep -n 'QQuickRectangle::updatePaintNode' HEAD -- src/quick       # (8) pada revisi tertentu
```

**Bedah, per resep:**

- (1) `class .*\bQQuickRectangle\b *:` — kata utuh `QQuickRectangle` (`\b` batas kata) diikuti titik dua pewarisan. Pola longgar `class QQuickRectangle` juga cocok dengan `class QQuickRectanglePrivate`, deklarasi maju, dan `friend class`.
- (2) Nama penuh dengan `::` hanya cocok dengan **definisi**, bukan pemanggilan.
- (3) `rg --files -g` mendaftar berkas menurut nama tanpa membaca isi.
- (4) Tanda kurung harus di-escape (`\(`) karena `rg` memakai regex.
- (5) Pesan galat di source berupa templat (`%1.%2`); cari bagian **tetap** kalimatnya.
- (6) Properti dengan nama umum muncul di beberapa kelas dalam satu berkas.
- (7) Satu nama berkas, satu salinan per style; perbandingannya dibahas di 14.5.3.
- (8) `git grep` dengan revisi mencari tanpa checkout; berguna pada klon berisi banyak tag.

**Hasil uji \[uji, v6.4.2\]:**

- (1) `src/quick/items/qquickrectangle_p.h:128`, yaitu `class Q_QUICK_PRIVATE_EXPORT QQuickRectangle : public QQuickItem`.
- (2) `src/quick/items/qquickrectangle.cpp:526`.
- (3) Tepat tiga berkas: `qquickrectangle.cpp`, `qquickrectangle_p.h`, `qquickrectangle_p_p.h`. Glob longgar `*rectangle*` menambah `qquickrectangleextruder`, `qquickpaddedrectangle`, dan `qquickselectionrectangle`, sehingga hasil teratas menyesatkan.
- (4) `qquickrectangle_p.h:136`, bersama `QML_ADDED_IN_VERSION(2, 0)` di baris berikutnya.
- (5) Dua hasil: `src/qml/qml/qqmlpropertyvalidator.cpp:172` dan `src/qml/qml/qqmltypecompiler.cpp:380`. Itulah asal galat `"Item.containmentMask" is not available in QtQuick 2.10.` yang muncul di 14.5.5.
- (6) Tiga hasil di satu berkas: baris 31 (`QQuickPen`, anonim), baris 66 (`QQuickGradientStop`), dan baris 132 (`QQuickRectangle`). Header itu memuat empat kelas: `Pen`, `GradientStop`, `Gradient`, dan `Rectangle`; maka `Rectangle.border` bertipe `QQuickPen`, bukan `Rectangle`.
- (7) Delapan berkas, satu per style: `basic`, `fusion`, `imagine`, `ios`, `macos`, `material`, `universal`, `windows`.
- (8) `HEAD:src/quick/items/qquickrectangle.cpp:526`.

**Opsi lain untuk mencari:**

| Alat | Kelebihan | Kekurangan | Kapan |
| --- | --- | --- | --- |
| `rg` | Cepat; regex; mengikuti `.gitignore` | Tidak paham struktur C++ | Pilihan utama (modul ini) |
| `git grep` | Mencari pada revisi mana pun tanpa checkout | Lebih lambat pada pohon besar | Membandingkan tag |
| `grep -rn` | Ada di mana-mana | Lambat; menelusuri semua berkas; mencampur dokumentasi dan tes | Mesin tanpa `rg` |
| `clangd` atau Qt Creator | Lompat ke definisi, hierarki kelas | Perlu `compile_commands.json` atau proyek terbangun **\[belum diuji lokal\]** | Menelusuri alur panjang |
| Penjelajah daring (cgit, GitHub) | Tanpa unduhan | Pencarian lintas berkas terbatas | Melihat sekilas |

**Praktik terbaik:**

- Mulai dari string **unik**: nama kelas penuh (`QQuickRectangle::updatePaintNode`), teks pesan galat, nama kategori log, nama tes; bukan kata umum seperti `update`.
- Persempit folder (`src/quick`), jangan seluruh pohon.
- Lihat **jumlah** hasil sebelum memotongnya: `rg -n 'updatePaintNode' src/quick` memberi 77 baris di 43 berkas, dan hasil teratasnya dokumentasi **\[uji\]**.
- Baca header dulu (kontrak, `Q_PROPERTY`, sinyal), baru `.cpp` (cara kerja).
- Selalu catat tag dan jalur lengkap.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Pencarian `class X` menghasilkan banyak hasil salah | Pola terlalu longgar: cocok dengan `XPrivate`, deklarasi maju, `friend` | `class .*\bX\b *:` **\[uji\]** |
| Hasil teratas berupa dokumentasi atau tes | Urutan hasil tidak menandakan relevansi | Persempit folder; tambah `-g '*.cpp'` atau `-g '!*doc*'` |
| Nama QML tidak ditemukan di source C++ | Tipe itu ditulis dalam berkas `.qml` (style Controls) atau namanya berbeda dari konvensi | Cari `QML_NAMED_ELEMENT(Nama)` dan `Nama.qml` **\[uji\]** |
| Folder tak ada pada versi lain | Folder diganti nama (`quickcontrols2` menjadi `quickcontrols` pada 6.12.1) **\[uji\]** | `ls src` pada tag Anda |
| Aplikasi rusak setelah upgrade Qt | Menyertakan header `_p.h` | Pakai API publik, atau terima keterikatan versi dan uji tiap rilis |

**Referensi:** [Qt Releases](https://doc.qt.io/qt-6/qt-releases.html) · [Rectangle QML Type](https://doc.qt.io/qt-6/qml-qtquick-rectangle.html) · [qtdeclarative (mirror GitHub)](https://github.com/qt/qtdeclarative)

---

### 14.5.2 Membaca header dan implementasi — studi kasus `Rectangle`

*Header adalah janji; implementasi adalah cara janji itu ditepati; tes adalah buktinya.*

**Apa dan mengapa.** Studi kasus ini membaca ulang, pada kode Qt sungguhan, peta dari 11.1 (fase render) dan 14.2 (`QQuickItem` kustom): bagaimana `Rectangle { color: 'tomato' }` menjadi piksel. Hampir setiap aturan yang Anda pelajari untuk menulis item sendiri muncul di sini, ditulis oleh pembuat Qt. Itu tanda bahwa aturan tersebut bukan selera pribadi, melainkan cara kerja framework.

**Konsep dan filosofi.** Tiga langkah baca. (1) **Header adalah kontrak**: baca `Q_PROPERTY`, sinyal, makro `QML_*`, dan anggota `protected` yang `override`. (2) **Implementasi adalah mekanisme**: ikuti satu jalur dari properti sampai hasil, jangan membaca semuanya. (3) **Tanyakan «mengapa begini?»** pada setiap kebiasaan yang tampak aneh; biasanya jawabannya aturan yang sudah Anda kenal. Jalur yang kita ikuti (semua nomor baris pada `v6.4.2`):

```text
 QML:  Rectangle { color: 'tomato' }
   |  makro QML_NAMED_ELEMENT(Rectangle)                    qquickrectangle_p.h:136
   v
 QQuickRectangle  (header privat, 14.5.1)                   qquickrectangle_p.h:128
   |  setColor() -> update() -> emit colorChanged()         qquickrectangle.cpp:515
   v
 [fase sinkronisasi scene graph]                            (11.1, 14.2; dibuktikan dengan gdb di 14.5.6)
   QQuickRectangle::updatePaintNode()                       qquickrectangle.cpp:526
   |  d->sceneGraphContext()->createInternalRectangleNode()                :538
   v
 QSGContext::createInternalRectangleNode()   [murni virtual]  qsgcontext_p.h:92
   |-- QSGDefaultContext   -> QSGDefaultInternalRectangleNode   qsgdefaultcontext.cpp:129
   '-- QSGSoftwareContext  -> node versi software               adaptations/software/qsgsoftwarecontext.cpp:62
   v
 QSGBasicInternalRectangleNode::update() -> updateGeometry()    qsgbasicinternalrectanglenode.cpp:185, 197
   |  QSGGeometry::DrawTriangleStrip                                                                      :207
   v
 material: QSGVertexColorMaterial, atau QSGSmoothColorMaterial bila antialiasing   qsgdefaultinternalrectanglenode.cpp:89
```

**Langkah 1 — header (kontrak)**, `src/quick/items/qquickrectangle_p.h:128` (dipangkas):

```cpp
class Q_QUICK_PRIVATE_EXPORT QQuickRectangle : public QQuickItem
{
    Q_OBJECT
    Q_PROPERTY(QColor color READ color WRITE setColor NOTIFY colorChanged)
    Q_PROPERTY(QQuickPen * border READ border CONSTANT)
    Q_PROPERTY(qreal radius READ radius WRITE setRadius NOTIFY radiusChanged)
    QML_NAMED_ELEMENT(Rectangle)
    QML_ADDED_IN_VERSION(2, 0)
public:
    QQuickRectangle(QQuickItem *parent=nullptr);
    // ... aksesor, gradient, sinyal (dipangkas) ...
protected:
    QSGNode *updatePaintNode(QSGNode *, UpdatePaintNodeData *) override;
private:
    Q_DISABLE_COPY(QQuickRectangle)
    Q_DECLARE_PRIVATE(QQuickRectangle)
};
```

**Bedah header:**

- `Q_QUICK_PRIVATE_EXPORT` — simbol diekspor dari pustaka Qt Quick agar modul Qt lain dapat memakainya, tetapi headernya privat (14.5.1). Pada 6.12.1 makronya `Q_QUICK_EXPORT` **\[src\]**.
- `Q_PROPERTY(... NOTIFY colorChanged)` — kontrak ke QML: `color` dapat dibaca, ditulis, dan dipantau oleh binding.
- `border READ border CONSTANT` — objek `border` tidak pernah diganti; hanya isinya (`QQuickPen`) yang berubah.
- `QML_NAMED_ELEMENT(Rectangle)` dan `QML_ADDED_IN_VERSION(2, 0)` — nama QML dan versi pertama; dibaca alat registrasi saat build (14.1, 14.3).
- `updatePaintNode ... override` di bagian `protected` — titik masuk scene graph; dipanggil sistem, bukan kode aplikasi (14.2).
- `Q_DECLARE_PRIVATE` — pola **d-pointer**: data ada di kelas lain (langkah 2).

**Langkah 2 — kelas privat (data)**, `qquickrectangle_p_p.h` (dipangkas):

```cpp
class QQuickRectanglePrivate : public QQuickItemPrivate
{
    Q_DECLARE_PUBLIC(QQuickRectangle)
public:
    // konstruktor: color(Qt::white), gradient(undefined), pen(0), radius(0)
    QColor color;
    QJSValue gradient;
    QQuickPen *pen;
    qreal radius;
};
```

Kelas publik **tidak punya satu pun anggota data**; keempatnya tinggal di sini. Menambah anggota tidak mengubah ukuran dan tata letak kelas publik, sehingga tidak merusak kompatibilitas biner (14.5.5).

**Langkah 3 — konstruktor dan setter**, `qquickrectangle.cpp:315` dan `:515` (blok `#if` untuk Qt 5 dihilangkan):

```cpp
QQuickRectangle::QQuickRectangle(QQuickItem *parent)
    : QQuickItem(*(new QQuickRectanglePrivate), parent)
{
    setFlag(ItemHasContents);
}

void QQuickRectangle::setColor(const QColor &c)
{
    Q_D(QQuickRectangle);
    if (d->color == c)
        return;

    d->color = c;
    update();
    emit colorChanged();
}
```

**Bedah:**

- `QQuickItem(*(new QQuickRectanglePrivate), parent)` — konstruktor basis khusus yang menerima objek privat yang sudah dibuat; begitulah d-pointer milik subkelas terpasang sejak awal.
- `setFlag(ItemHasContents)` — tanpa flag ini scene graph tidak pernah memanggil `updatePaintNode` (14.2).
- `Q_D(QQuickRectangle)` — makro yang menyediakan variabel `d` bertipe `QQuickRectanglePrivate *`.
- `if (d->color == c) return;` — setter yang baik: tidak ada perubahan berarti tidak ada sinyal dan tidak ada render ulang; ini juga mencegah putaran binding tak berujung (14.1).
- `update()` lalu `emit colorChanged()` — `update()` menandai item kotor agar frame berikutnya memanggil `updatePaintNode`; `emit` memberi tahu binding QML. Setter **tidak menggambar apa pun**.

**Langkah 4 — `updatePaintNode`**, `qquickrectangle.cpp:526` (dipangkas; bagian pena, radius, antialiasing, dan gradien diringkas):

```cpp
QSGNode *QQuickRectangle::updatePaintNode(QSGNode *oldNode, UpdatePaintNodeData *data)
{
    Q_UNUSED(data);
    Q_D(QQuickRectangle);

    if (width() <= 0 || height() <= 0
            || (d->color.alpha() == 0 && (!d->pen || d->pen->width() == 0 || d->pen->color().alpha() == 0))) {
        delete oldNode;
        return nullptr;
    }

    QSGInternalRectangleNode *rectangle = static_cast<QSGInternalRectangleNode *>(oldNode);
    if (!rectangle) rectangle = d->sceneGraphContext()->createInternalRectangleNode();

    rectangle->setRect(QRectF(0, 0, width(), height()));
    rectangle->setColor(d->color);
    // ... pena (border), radius, antialiasing, gradien ...
    rectangle->update();
    return rectangle;
}
```

**Bedah:**

- **Guard** — bila tidak ada yang terlihat (ukuran nol, atau warna dan garis tepi sama-sama transparan), node lama dihapus dan fungsi mengembalikan `nullptr`. Itu aturan 14.2: tidak ada yang digambar berarti tidak ada node.
- **Pakai ulang `oldNode`** — `oldNode` adalah node yang dikembalikan pemanggilan sebelumnya; node baru dibuat hanya bila belum ada. Karena itu satu `Rectangle` tidak membuat node baru tiap frame.
- **Pabrik `sceneGraphContext()`** — node tidak dibuat dengan `new` langsung, sehingga backend (RHI bawaan atau renderer software) bebas memilih kelas node-nya.
- **Hanya menyalin data** — fungsi membaca `d->...` dan memasangnya ke node; ia tidak membuat objek QML dan tidak menyentuh JavaScript. Ia berjalan pada fase sinkronisasi, saat thread GUI menunggu (dibuktikan di 14.5.6).
- **`rectangle->update()`** — node membangun ulang geometri hanya bila ada yang berubah (langkah 5).

**Langkah 5 — node, material, geometri** (6.4.2):

| Berkas dan baris | Peran |
| --- | --- |
| `qsgcontext_p.h:92` | `createInternalRectangleNode()` murni virtual: pabrik node |
| `qsgdefaultcontext.cpp:129` | Implementasi untuk backend RHI (bawaan) |
| `adaptations/software/qsgsoftwarecontext.cpp:62` | Implementasi untuk renderer software |
| `qsgdefaultinternalrectanglenode_p.h:39` | `QSGDefaultInternalRectangleNode` (turunan `QSGBasicInternalRectangleNode`); memegang dua material: `m_material` (`QSGVertexColorMaterial`) dan `m_smoothMaterial` (`QSGSmoothColorMaterial`) |
| `qsgdefaultinternalrectanglenode.cpp:89` | `updateMaterialAntialiasing()`: antialiasing aktif memakai material halus |
| `qsgdefaultinternalrectanglenode.cpp:97` | `updateMaterialBlending()`: blending hanya bila ada transparansi (warna, gradien, atau garis tepi) |
| `qsgdefaultinternalrectanglenode.cpp:66` | `QSGSmoothColorMaterial::compare()` selalu mengembalikan 0: seluruh keadaan ada di atribut vertex, jadi semua material ini dianggap sama dan dapat digabung (batching, 11.1) |
| `qsgbasicinternalrectanglenode.cpp:185` | `update()`: bila geometri kotor, bangun ulang, hitung blending, lalu `markDirty` |
| `qsgbasicinternalrectanglenode.cpp:197` | `updateGeometry()`; mode gambar `DrawTriangleStrip` di baris 207 |

Node yang sama dipakai bersama oleh komponen lain: `createInternalRectangleNode` dipanggil juga dari `MouseArea`, `MultiPointTouchArea`, kursor `TextEdit`, dan `QQuickTextNode` **\[src\]**. Satu mesin gambar persegi, banyak pemakai.

**Apa yang diajarkan `Rectangle` tentang item kustom** (cocokkan dengan 14.2):

| Aturan item kustom | Bukti di `Rectangle` |
| --- | --- |
| Pasang `ItemHasContents` di konstruktor | `qquickrectangle.cpp:318` |
| Setter: bandingkan, ubah, `update()`, lalu `emit` | `setColor`, `qquickrectangle.cpp:515` |
| Data di d-pointer, bukan di kelas publik | `qquickrectangle_p_p.h` |
| `updatePaintNode` hanya menyalin data ke node | `qquickrectangle.cpp:526` sampai 592 |
| Pakai ulang `oldNode`; kembalikan `nullptr` bila tak ada yang digambar | awal `updatePaintNode` |
| Buat node lewat pabrik konteks, bukan `new` langsung | `qquickrectangle.cpp:538` |
| Material yang sama dapat digabung | `qsgdefaultinternalrectanglenode.cpp:66` |

**Hasil uji \[uji, 6.4.2 dan 6.12.1\]:**

- `QQuickRectangle::updatePaintNode` mulai di baris 526 dengan panjang 63 baris pada 6.4.2, dan mulai di baris 774 dengan panjang 92 baris pada 6.12.1. Perbandingannya: 32 baris bertambah, 3 baris hilang.
- Perubahan pada 6.12.1 **\[src\]**: (1) guard juga memeriksa gradien, sehingga persegi berwarna transparan tetapi bergradien tidak lagi dilewati; (2) lebar garis tepi dibulatkan dengan memperhitungkan `devicePixelRatio` di item, sehingga node dipanggil `setAligned(false)`; (3) radius per sudut (`topLeftRadius` dan kawan-kawan) dengan `REVISION(6, 7)`, yaitu sejak Qt 6.7, disimpan di struktur tambahan yang baru dialokasikan bila dipakai; (4) makro ekspor menjadi `Q_QUICK_EXPORT`.
- Yang bertahan antarversi adalah **polanya**: konstruktor dengan `ItemHasContents`, setter, `oldNode`, dan pabrik konteks. Yang berubah adalah detail fitur.

Perintah pembanding:

```bash
f=src/quick/items/qquickrectangle.cpp
diff -u <(sed -n '/QQuickRectangle::updatePaintNode/,/^}/p' ~/src/qtdeclarative-6.4.2/$f) \
        <(sed -n '/QQuickRectangle::updatePaintNode/,/^}/p' ~/src/qtdeclarative-6.12.1/$f)
```

**Opsi lain untuk memahami sebuah kelas:**

| Cara | Kelebihan | Kekurangan | Kapan |
| --- | --- | --- | --- |
| Header lalu `.cpp` (ini) | Kontrak dulu, mekanisme kemudian | Perlu tahu nama berkas (14.5.1) | Hampir selalu |
| Komentar `qdoc` di `.cpp` (`\qmltype Rectangle` di baris 269) | Penjelasan perilaku dari penulisnya | Bisa tertinggal dari kode | Awal membaca **\[src\]** |
| Tes upstream (14.5.7) | Perilaku diperlihatkan lewat contoh | Tidak menjelaskan alasan | Memastikan perilaku yang diharapkan |
| Jejak `gdb` (14.5.6) | Urutan panggilan yang benar-benar terjadi | Perlu simbol; hanya jalur yang dijalankan | Membuktikan jalur yang dibaca |
| Riwayat git fungsi (14.5.5) | Alasan sebuah perubahan | Perlu riwayat | «Mengapa kode ini aneh?» |

**Praktik terbaik:**

- Ikuti **satu jalur** (`color` dari QML sampai piksel); abaikan gradien dan pena sampai Anda memerlukannya.
- Baca fungsi dengan tiga pertanyaan: apa yang dijaga (guard), apa yang dibuat, apa yang dikembalikan.
- Bandingkan dua tag dengan `diff` untuk melihat evolusi; yang bertahan adalah pola, yang berubah adalah detail.
- Tiru **pola**, bukan baris: Qt memakai beberapa lisensi (LGPL-3.0, GPL-2.0/3.0, dan komersial; lihat folder `LICENSES`) **\[src\]**, jadi menyalin kode mentah ke proyek Anda perlu pemeriksaan lisensi.
- Jangan mengandalkan detail internal (jenis node, material) di kode aplikasi.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Menyimpulkan «warna langsung digambar» dari `setColor` | `setColor` hanya menandai kotor; menggambar terjadi di `updatePaintNode` pada sinkronisasi berikutnya | Ikuti `update()` sampai `updatePaintNode` (alur 11.1) |
| Mengira `Rectangle` membuat node baru tiap frame | `oldNode` dipakai ulang; node baru hanya bila belum ada | Baca baris `static_cast` pada `oldNode` |
| Menyalin pola 6.4.2 ke proyek 6.12 tanpa memeriksa | Detail berubah (DPR, radius per sudut) | `diff` dua tag |
| Memakai kelas dari header `_p.h` di aplikasi | Header privat tidak berjanji apa pun | 14.5.1 |
| Menyimpulkan hanya dari membaca | Jalur yang dibaca mungkin bukan yang berjalan (backend software berbeda dari RHI) | Buktikan dengan `gdb` (14.5.6) |

**Referensi:** [Rectangle QML Type](https://doc.qt.io/qt-6/qml-qtquick-rectangle.html) · [Qt Quick Scene Graph](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html) · [Qt Releases](https://doc.qt.io/qt-6/qt-releases.html)

---

### 14.5.3 Membaca Controls — template, style, pemilihan style

*Kontrol punya dua lapis: otak (perilaku) di C++, wajah (tampilan) di QML.*

**Apa dan mengapa.** `Button` yang Anda pakai setiap hari ternyata dua lapis: **template**, kelas C++ (`QQuickButton`) di modul `QtQuick.Templates` yang memegang perilaku, dan **style**, berkas QML (`Button.qml`) yang memasang tampilan. Memahami pemisahan ini menjawab pertanyaan dari 9.2 dan 14.4: mengapa kustomisasi dilakukan dengan mengganti `background` dan `contentItem`, mengapa style bisa ditukar tanpa menyentuh logika, dan bagaimana membangun pustaka UI sendiri yang tetap memiliki fokus, keyboard, dan aksesibilitas yang benar.

**Konsep dan filosofi.** Pemisahan perilaku dan tampilan, sama semangatnya dengan model dan view di 7.x: template tidak menggambar apa pun; style tidak memikirkan logika klik. Keduanya bertemu di dua properti: `background` dan `contentItem`.

```text
 Anda menulis:  Button { text: 'Simpan' }                       (import QtQuick.Controls)
       |
       v
 STYLE (QML)    src/quickcontrols2/<style>/Button.qml
                T.Button { contentItem: ...;  background: ... }
       |  mewarisi
       v
 TEMPLATE (C++) QQuickButton -> QQuickAbstractButton -> QQuickControl -> QQuickItem
                modul QtQuick.Templates (src/quicktemplates2/)
                perilaku: down, pressed, checked, klik, fokus, keyboard, hover, aksesibilitas, font, locale
```

**Langkah 1 — template (C++).** Pada `v6.4.2`, `qquickbutton_p.h` mendeklarasikan `class Q_QUICKTEMPLATES2_PRIVATE_EXPORT QQuickButton : public QQuickAbstractButton`, bernama QML `Button` lewat `QML_NAMED_ELEMENT(Button)` dan `QML_ADDED_IN_VERSION(2, 0)` **\[src\]**. Tiga kelas bertumpuk, masing-masing menambah lapisan:

| Kelas | Berkas | Menambahkan (contoh yang saya verifikasi) |
| --- | --- | --- |
| `QQuickControl` | `qquickcontrol_p.h` | `background`, `contentItem`, `padding`, `spacing`, inset (`leftInset` dan kawan-kawan), `implicitContentWidth`, `implicitBackgroundWidth`, `font`, `locale`, `mirrored`, `focusPolicy`, `visualFocus`, `hovered`, `hoverEnabled`, `wheelEnabled` |
| `QQuickAbstractButton` | `qquickabstractbutton_p.h` | `text`, `down`, `pressed`, `checked`, `checkable`, `autoRepeat`, `icon` dan `display` (keduanya `REVISION(2, 3)`), sinyal `pressAndHold`, penanganan mouse, sentuh, dan keyboard, serta properti dan peran aksesibilitas |
| `QQuickButton` | `qquickbutton_p.h` | `flat` dan `highlighted` |

**Langkah 2 — style (QML).** `src/quickcontrols2/basic/Button.qml` (46 baris pada 6.4.2, dipangkas):

```qml
import QtQuick
import QtQuick.Controls.impl
import QtQuick.Templates as T

T.Button {
    id: control

    implicitWidth: Math.max(implicitBackgroundWidth + leftInset + rightInset,
                            implicitContentWidth + leftPadding + rightPadding)
    implicitHeight: Math.max(implicitBackgroundHeight + topInset + bottomInset,
                             implicitContentHeight + topPadding + bottomPadding)

    padding: 6
    spacing: 6
    // ... ikon, warna dari control.palette ...

    contentItem: IconLabel {
        spacing: control.spacing
        mirrored: control.mirrored
        display: control.display
        icon: control.icon
        text: control.text
        font: control.font
        // color: ...
    }

    background: Rectangle {
        implicitWidth: 100
        implicitHeight: 40
        // visible, color (dari control.palette dan state), border ...
    }
}
```

**Bedah:**

- `import QtQuick.Templates as T` — namespace `T` supaya `T.Button` (template) tidak bertabrakan dengan nama `Button` yang sedang didefinisikan berkas ini.
- Akar `T.Button` — berkas ini **adalah** tipe `Button` untuk style Basic; semua perilaku diwarisi dari template.
- `implicitWidth` dan `implicitHeight` — diambil dari **dua** sumber, ukuran ideal `background` (ditambah inset) dan `contentItem` (ditambah padding), lalu dipilih yang lebih besar. Properti `implicitBackgroundWidth` dan `implicitContentWidth` disediakan template.
- `contentItem: IconLabel` — tipe bantu dari `QtQuick.Controls.impl` (kelas C++ `QQuickIconLabel`) yang menggabungkan ikon dan teks.
- `background: Rectangle` — ini yang tampak sebagai tombol; warnanya berasal dari `control.palette` dan state template (`down`, `checked`, `flat`, `highlighted`, `visualFocus`). Tampilan hanya **membaca** state; template yang menghitungnya.

**Langkah 3 — buktikan rantainya** (program penyelidik 14.5.0, dijalankan untuk empat style) **\[uji, 6.4.2\]**:

| Style | Tipe QML `Button` | `background` | `contentItem` |
| --- | --- | --- | --- |
| Basic | `Button_QMLTYPE_1` lalu `QQuickButton` | `QQuickRectangle` | `QQuickIconLabel` |
| Fusion | `Button_QMLTYPE_2` lalu `QQuickButton` | `ButtonPanel_QMLTYPE_1` lalu `QQuickRectangle` | `QQuickIconLabel` |
| Material | `Button_QMLTYPE_7` lalu `QQuickButton` | `QQuickRectangle` | `QQuickIconLabel` |
| Universal | `Button_QMLTYPE_1` lalu `QQuickButton` | `QQuickRectangle` | `QQuickIconLabel` |

Keempatnya berujung pada rantai yang sama: `QQuickButton`, `QQuickAbstractButton`, `QQuickControl`, `QQuickItem`, `QObject`. Yang berbeda hanya lapisan QML di atasnya. Panjang `Button.qml` per style pada 6.4.2 **\[uji\]**: `macos` 12 baris (hanya mendelegasikan), `fusion` dan `windows` 43, `basic` 46, `ios` 49, `universal` 56, `imagine` 65, `material` 85. Semakin kaya efek visualnya, semakin panjang berkasnya; perilakunya tidak berubah.

**Langkah 4 — buktikan bahwa template berdiri sendiri.** Pertama, `T.Button` tanpa style:

```qml
import QtQuick
import QtQuick.Templates as T

T.Button { text: "Kosong" }
```

Hasil **\[uji\]**: `background` dan `contentItem` keduanya `null`, ukuran implisit 0 kali 0. Template tidak menggambar apa pun. Kedua, perilakunya tetap lengkap tanpa style: tes Qt Quick Test `tst_template.qml` (empat `PASS`) memastikan bahwa menekan **spasi** pada `T.Button` yang terfokus memancarkan `clicked` (`focusPolicy` bernilai 11, yaitu `Qt::StrongFocus`), dan bahwa menekan mouse menyalakan `down` dan `pressed` **\[uji\]**. Ketiga, memberi template wajah sendiri hanya butuh dua properti:

```qml
import QtQuick
import QtQuick.Templates as T

T.Button {
    id: kontrol
    text: "Simpan"
    padding: 8
    implicitWidth: Math.max(implicitBackgroundWidth + leftInset + rightInset,
                            implicitContentWidth + leftPadding + rightPadding)
    implicitHeight: Math.max(implicitBackgroundHeight + topInset + bottomInset,
                             implicitContentHeight + topPadding + bottomPadding)
    contentItem: Text {
        text: kontrol.text
        color: kontrol.down ? "white" : "black"
        horizontalAlignment: Text.AlignHCenter
        verticalAlignment: Text.AlignVCenter
    }
    background: Rectangle {
        implicitWidth: 100; implicitHeight: 36; radius: 6
        color: kontrol.down ? "#2563eb" : "#e5e7eb"
    }
}
```

Hasil **\[uji\]**: `implicitWidth` 100 dan `implicitHeight` 36, diambil dari `background` karena teks plus padding lebih kecil. Tombol seperti ini sudah mendapat fokus, penanganan spasi, dan status aksesibilitas dari template; bandingkan dengan kontrol yang ditulis dari `Item` dan `MouseArea`, yang harus menulis semuanya sendiri.

**Dari mana datangnya penanganan spasi?** Ini latihan menelusuri ketika pencarian langsung gagal: `rg -n 'Key_Space' src/quicktemplates2` tidak menghasilkan apa pun **\[uji\]**. Penanganannya ada di `QQuickAbstractButton::keyPressEvent` (`qquickabstractbutton.cpp:1080`) yang bertanya pada `acceptKeyClick()` (baris 204); fungsi itu membaca `QPlatformTheme::ButtonPressKeys`, yaitu **petunjuk tema platform**, bukan konstanta tetap **\[src\]**. Pelajarannya: bila konstanta tidak ditemukan, cari **mekanisme** (`keyPressEvent`), bukan nilainya.

**Langkah 5 — bagaimana style dipilih.** Urutan prioritas dibaca dari `src/quickcontrols2/qquickstyle.cpp` **\[src\]**:

| Prioritas | Sumber | Catatan |
| --- | --- | --- |
| 1 | `QQuickStyle::setStyle("Nama")` di kode | Harus dipanggil **sebelum** QML yang mengimpor Controls dimuat; style tidak dapat diganti setelah tipe terdaftar (catatan dokumentasi di source) |
| 2 | Argumen baris perintah `-style` | Disimpan di `QGuiApplicationPrivate::styleOverride` |
| 3 | Variabel lingkungan `QT_QUICK_CONTROLS_STYLE` | Cara tercepat untuk mencoba style |
| 4 | Berkas `qtquickcontrols2.conf`, bagian `[Controls]`, kunci `Style` | Juga memuat kunci `FallbackStyle` |
| 5 | Bawaan platform | macOS memakai `macOS`, Windows memakai `Windows`, Android memakai `Material`, **Linux memakai `Fusion`**, selainnya `Basic` |

Di sandbox (Linux) tanpa pengaturan apa pun, program penyelidik melaporkan `style : Fusion` **\[uji\]**; blok `#elif defined(Q_OS_LINUX)` memilih `Fusion` di source 6.4.2 dan 6.12.1 **\[src\]**. Banyak orang mengira bawaan Qt Quick Controls adalah Basic; di Linux, bukan.

**Langkah 6 — bagaimana pilihan itu menjadi tipe `Button`.** `QtQuickControls2Plugin::registerTypes` (`qtquickcontrols2plugin.cpp`) memanggil `qmlRegisterModuleImport` dua kali: untuk style **cadangan** (fallback, bawaan Basic) dan style **utama** (pilihan). Hasilnya, `import QtQuick.Controls` ikut mengimpor `QtQuick.Controls.<Style>` secara otomatis. Berkas `qmldir` terpasang memperlihatkan sisi statisnya: `import QtQuick.Controls.impl auto`, lalu `optional import QtQuick.Controls.Fusion auto` dan seterusnya untuk Material, Imagine, Universal, Windows, macOS, iOS **\[uji\]**. Log nyata dengan `QT_LOGGING_RULES="qt.quick.controls.*=true"` **\[uji\]**:

```text
qt.quick.controls.style: no style (or Default) was specified; checking if we have an appropriate style for this platform
qt.quick.controls.style: using "Fusion" as a default
qt.quick.controls.qtquickcontrols2plugin: style: "Fusion" effective style: "Fusion" fallback style: "" effective fallback style: "Basic"
qt.quick.controls.qtquickcontrols2plugin: calling qmlRegisterModuleImport() to register fallback style ... import "QtQuick.Controls.Basic" ...
qt.quick.controls.qtquickcontrols2plugin: calling qmlRegisterModuleImport() to register primary style ... import "QtQuick.Controls.Fusion" ...
qt.quick.controls.styleplugin: registerTypes called with uri QtQuick.Controls.Fusion; plugin name is "Fusion"
```

Dengan `QT_QUICK_CONTROLS_STYLE=Material`, urutannya sama (fallback Basic, utama Material). Dengan `Basic`, hanya satu pendaftaran muncul, karena style utamanya sudah Basic **\[uji\]**. Fallback inilah yang menutup tipe yang tidak disediakan sebuah style: dokumentasi di source menyatakan bahwa style kustom jatuh ke Basic untuk kontrol yang tidak disediakannya, dan fallback lain dapat dipilih dengan `QQuickStyle::setFallbackStyle` **\[src\]**.

**Opsi lain untuk mengubah tampilan** (lanjutan 9.2):

| Cara | Cakupan | Kapan | Catatan |
| --- | --- | --- | --- |
| Ganti style global (`QT_QUICK_CONTROLS_STYLE`, `QQuickStyle::setStyle`, `qtquickcontrols2.conf`) | Seluruh aplikasi | Mengganti tampilan menyeluruh | Pilih sebelum engine memuat QML |
| Mengganti `background` atau `contentItem` pada satu instans | Satu kontrol | Variasi kecil | Anda ikut bertanggung jawab atas ukuran implisit dan state |
| Style sendiri (folder berisi `Button.qml` dan kawan-kawan beserta `qmldir`) | Semua kontrol yang Anda sediakan | Design system (14.4) | Tipe yang tak Anda sediakan jatuh ke fallback |
| Kontrol baru dari template (`T.Button`) | Kontrol baru | Pustaka UI sendiri | Perilaku standar gratis; seluruh tampilan Anda tulis |
| Kontrol dari `Item` dan `MouseArea` | Kendali penuh | Kasus sangat khusus | Fokus, keyboard, aksesibilitas ditulis sendiri |

**Praktik terbaik:**

- Sebelum mengubah tampilan, baca `Button.qml` style Basic: ia dokumentasi hidup tentang properti mana yang menggerakkan tampilan (`down`, `checked`, `flat`, `visualFocus`, `palette`).
- Salin pola ukuran implisit dua sumber (`background` dan `contentItem`) saat membuat kontrol sendiri.
- Pakai `palette` milik kontrol, bukan warna tetap, supaya tema terang dan gelap bekerja.
- Tetapkan style sebelum membuat engine, dan jangan berharap bisa menggantinya saat aplikasi berjalan.
- Uji aplikasi dengan lebih dari satu style (`QT_QUICK_CONTROLS_STYLE=...`) di CI: kustomisasi yang diam-diam bergantung pada satu style akan ketahuan.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| `background` pengganti tampak berukuran nol | Tidak ada `implicitWidth` dan `implicitHeight` pada `background` | Beri ukuran implisit, seperti `Button.qml` style Basic |
| `T.Button` tidak menggambar apa pun | Template memang tidak punya tampilan | Beri `background` dan `contentItem` **\[uji\]**: keduanya `null` |
| Mencari `Key_Space` di template dan tidak menemukan | Tombol aktivasi ditentukan tema platform | Cari mekanismenya: `keyPressEvent`, lalu `acceptKeyClick`, lalu `ButtonPressKeys` **\[src\]** |
| Tampilan berbeda di Linux padahal style tak diatur | Bawaan Linux adalah Fusion | Atur `QT_QUICK_CONTROLS_STYLE` atau `qtquickcontrols2.conf` **\[uji\]** |
| `QQuickStyle::setStyle` tidak berefek | Dipanggil setelah QML dimuat | Panggil sebelum `QQmlApplicationEngine` memuat QML **\[src\]** |
| `ls src/quickcontrols2` gagal pada Qt baru | Folder bernama `quickcontrols` pada 6.12.1 | `ls src` pada tag Anda **\[uji\]** |

**Referensi:** [Customizing Qt Quick Controls](https://doc.qt.io/qt-6/qtquickcontrols-customize.html) · [Styling Qt Quick Controls](https://doc.qt.io/qt-6/qtquickcontrols-styles.html) · [Button QML Type](https://doc.qt.io/qt-6/qml-qtquick-controls-button.html)

---

### 14.5.4 Membaca mesin QML — jejak impor, plugin, urutan `Component.onCompleted`

*Perilaku yang tampak acak biasanya punya aturan; aturannya hanya belum Anda baca.*

**Apa dan mengapa.** Tiga pertanyaan yang hanya dijawab tuntas oleh source: di mana mesin mencari modul dan memuat plugin (lanjutan 14.3), fungsi mana yang mencetak setiap baris jejak impor, dan mengapa `Component.onCompleted` berjalan dalam urutan tertentu padahal dokumentasi menyebut urutannya tidak terdefinisi. Ketiganya dikerjakan dengan satu teknik.

**Konsep dan filosofi.** Teknik paling berguna ketika Anda belum punya peta: **mulai dari keluaran**. Setiap baris log, pesan galat, atau jejak `gdb` adalah ujung benang. Tarik dari ujungnya: cari teksnya di source, loncat ke fungsi yang mencetaknya, baca ke atas untuk melihat siapa yang memanggil. Lalu kembali ke keluaran untuk membuktikan bahwa bacaan Anda benar. Urutannya selalu **hipotesis, uji, baca, bukti**.

**Bagian A — jejak impor dan plugin.** `Impor.qml` hanya berisi `import QtQuick`, `import QtQuick.Controls`, dan satu `Button`:

```bash
QML_IMPORT_TRACE=1 qml Impor.qml 2> jejak.txt ; wc -l jejak.txt
QT_DEBUG_PLUGINS=1 qml Impor.qml 2>&1 | rg 'quick2plugin|controls2plugin'
```

Hasil uji **\[uji, 6.4.2\]**: jejak impor berisi 162 baris. Cuplikan:

```text
qt.qml.import: addImportPath: "/usr/lib/x86_64-linux-gnu/qt6/qml"
qt.qml.import: addLibraryImport: file:///home/claude/lab145/Impor.qml "QtQuick" version ' invalid ' as ""
qt.qml.import: importExtension: file:///home/claude/lab145/Impor.qml loaded "/usr/lib/x86_64-linux-gnu/qt6/qml/QtQuick/qmldir"
qt.qml.import: addLibraryImport: file:///home/claude/lab145/Impor.qml "QtQml" version ' 6.4 ' as ""
```

Dan dari `QT_DEBUG_PLUGINS`:

```text
qt.core.plugin.loader: Found metadata in lib /usr/lib/x86_64-linux-gnu/qt6/qml/QtQuick/libqtquick2plugin.so, metadata=...
qt.core.library: "/usr/lib/x86_64-linux-gnu/qt6/qml/QtQuick/libqtquick2plugin.so" loaded library
qt.core.plugin.loader: Found metadata in lib /usr/lib/x86_64-linux-gnu/qt6/qml/QtQuick/Controls/libqtquickcontrols2plugin.so, metadata=...
        "className": "QtQuickControls2Plugin",
```

Setiap awalan pada jejak impor adalah nama fungsi pencetaknya. Pemetaan pada `src/qml/qml/qqmlimport.cpp` (6.4.2) **\[src\]**:

| Awalan di jejak | Fungsi | Baris |
| --- | --- | --- |
| `addImportPath:` | `QQmlImportDatabase::addImportPath` | 1628 |
| `addLibraryImport:` | `QQmlImports::addLibraryImport` | 1202 |
| `importExtension:` | `QQmlImports::importExtension` | 950 |
| `addFileImport:` | `QQmlImports::addFileImport` | 1286 |
| `resolveType:` | `QQmlImports::resolveType` | 450 dan 726 |
| `updateQmldirContent:` | `QQmlImports::updateQmldirContent` | 1416 |

**Bedah mekanisme:**

- `qt.qml.import` bukan kategori biasa dari makro `Q_LOGGING_CATEGORY`, melainkan objek `QLoggingCategory` buatan sendiri (kelas `QmlImportCategoryHolder`, `qqmlimport.cpp:44`) yang dinyalakan bila variabel lingkungan `QML_IMPORT_TRACE` ada (`DEFINE_BOOL_CONFIG_OPTION` di baris 37, diperiksa di baris 49) **\[src\]**. Karena tetap kategori logging, ia juga menuruti aturan logging: `QT_LOGGING_RULES="qt.qml.import=true"` menghasilkan 162 baris yang sama; tanpa keduanya, 0 baris **\[uji\]**.
- Plugin: `Q_LOGGING_CATEGORY_WITH_ENV_OVERRIDE` menghubungkan `QT_DEBUG_PLUGINS` dengan kategori `qt.core.plugin.loader` dan `qt.core.library` (`qtbase`, `qlibrary.cpp:53` dan `:54`) serta kategori pabrik plugin (`qfactoryloader.cpp:118`) **\[src\]**.
- Alur pemuatan: `QPluginLoader::instance()` (`qpluginloader.cpp:139`) memanggil `load()` (`:173`) yang memanggil `QLibraryPrivate::load()` (`qlibrary.cpp:506`); `isPlugin()` (`qlibrary.cpp:692`) memeriksa metadata JSON yang tertanam, itulah baris «Found metadata» di atas **\[src\]**.

Dengan dua keluaran ini, teori 14.3 menjadi terlihat: jalur impor mana yang ditambahkan, berkas `qmldir` mana yang dibaca, dan berkas `.so` plugin mana yang dimuat.

**Bagian B — urutan `Component.onCompleted`.** Ini latihan «telusuri perilaku yang membingungkan» dari kurikulum, dikerjakan dalam empat langkah.

**Langkah 1 — uji (hipotesis).** `urutan/Urutan.qml`:

```qml
import QtQuick

Item {
    id: akar
    Component.onCompleted: console.log("selesai: akar")

    Item {
        id: a
        Component.onCompleted: console.log("selesai: a")
        Item { Component.onCompleted: console.log("selesai: a.1") }
        Item { Component.onCompleted: console.log("selesai: a.2") }
    }
    Item {
        id: b
        Component.onCompleted: console.log("selesai: b")
        Item { Component.onCompleted: console.log("selesai: b.1") }
    }
    Timer { running: true; interval: 1; onTriggered: Qt.quit() }
}
```

Hasil **\[uji, 6.4.2\]**: `akar`, `b`, `b.1`, `a`, `a.2`, `a.1`. Dua variasi memperjelas polanya: memindahkan `Component.onCompleted` induk ke **akhir** (setelah anak-anaknya) tidak mengubah apa pun; dan pada empat saudara `x`, `akar`, `y`, `z`, hasilnya `akar`, `z`, `y`, `x`. **Aturan teramati:** induk lebih dulu, lalu anak-anaknya dari yang **terakhir** dideklarasikan ke yang pertama, rekursif.

**Langkah 2 — baca (mekanisme).** Tiga potongan source bekerja bersama **\[src\]**. Pertama, daftar objek attached `Component` disisipi di **kepala** (`qqmlcomponentattached_p.h:40`), dan `QQmlComponent::qmlAttachedProperties` (`qqmlcomponent.cpp:1142`) memanggilnya di baris 1152 saat objek attached dibuat:

```cpp
void insertIntoList(QQmlComponentAttached **listHead)
{
    m_prev = listHead;
    m_next = *listHead;
    *listHead = this;
    if (m_next)
        m_next->m_prev = &m_next;
}
```

Kedua, `QQmlObjectCreator::finalize` (`qqmlobjectcreator.cpp:1361`) mengambil dari **kepala** yang sama lalu memancarkan `completed()` (baris 1447 sampai 1455):

```cpp
while (sharedState->componentAttached) {
    QQmlComponentAttached *a = sharedState->componentAttached;
    a->removeFromList();
    // ...
    if (QQmlVME::componentCompleteEnabled())
        emit a->completed();
    // ...
}
```

Masuk di kepala, keluar dari kepala: **LIFO**. Objek attached yang **terakhir dibuat** akan **selesai paling dulu**. Ketiga, mengapa objek attached induk dibuat paling akhir? Generator unit menulis tabel binding tiap objek **per kelompok**, dalam urutan tetap: nilai (termasuk objek anak), penanganan sinyal, properti attached, properti grup, lalu nilai untuk alias (`QmlUnitGenerator`: `qqmlirbuilder.cpp:1690` sampai `1694`). `setupBindings` memproses tabel itu berurutan, sehingga anak-anak (beserta objek attached mereka sendiri) dibuat lebih dulu daripada binding attached `Component` milik induk. Posisi deklarasi `Component.onCompleted` di berkas tidak berpengaruh; itu sebabnya variasi di langkah 1 tidak mengubah hasil.

**Langkah 3 — bukti (gdb).** Pasang breakpoint pada fungsi yang diekspor dan cetak alamat objek (argumen pertama, `$rdi` pada x86-64; arsitektur lain memakai register berbeda, mis. `$x0` pada ARM64 **\[belum diuji lokal\]**). `urutan/Mini.qml` memberi nama dan mencetak alamat setiap objek saat selesai:

```qml
import QtQuick

Item {
    id: akar
    objectName: "akar"
    Component.onCompleted: console.log("selesai: akar", akar)
    Item { id: c1; objectName: "c1"; Component.onCompleted: console.log("selesai: c1", c1) }
    Item { id: c2; objectName: "c2"; Component.onCompleted: console.log("selesai: c2", c2) }
    Timer { running: true; interval: 1; onTriggered: Qt.quit() }
}
```

```text
# berkas cmds
set pagination off
set breakpoint pending on
break QQmlComponent::qmlAttachedProperties
commands
silent
printf "ATTACHED obj=%p\n", $rdi
continue
end
run
```

```bash
gdb -batch -nx -x cmds --args qml urutan/Mini.qml
```

Hasil **\[uji\]** (alamat berbeda pada tiap proses, tetapi urutannya tetap):

```text
ATTACHED obj=0x555555646070
ATTACHED obj=0x55555564b1b0
ATTACHED obj=0x5555555b9c20
qml: selesai: akar Mini_QMLTYPE_0(0x5555555b9c20, "akar")
qml: selesai: c2 QQuickItem(0x55555564b1b0, "c2")
qml: selesai: c1 QQuickItem(0x555555646070, "c1")
```

Pencocokan alamat membuktikan **urutan pembuatan**: `c1`, `c2`, lalu `akar`; urutan selesai tepat kebalikannya. Tumpukan panggilan memperkuatnya. Untuk anak, `qmlAttachedProperties` dipanggil dari dalam `setupBindings` milik **anak** yang sendiri berada di dalam `setPropertyBinding` milik induk; untuk `akar`, dari `setupBindings` tingkat akar setelah anak-anak kembali **\[uji\]**:

```text
(anak)  qmlAttachedPropertiesObject <- QQmlObjectCreator::setPropertyBinding <- setupBindings <- populateInstance
        <- createInstance <- setPropertyBinding  <- setupBindings <- populateInstance   (milik induk)
(akar)  qmlAttachedPropertiesObject <- setPropertyBinding <- setupBindings <- populateInstance
        <- createInstance <- QQmlObjectCreator::create <- QQmlComponentPrivate::beginCreate <- doBeginCreate
```

**Langkah 4 — kesimpulan dan batas.** Struktur yang sama ada di `v6.12.1`: `qqmlcomponent.cpp:1409` (sisip), `qqmlobjectcreator.cpp:1794` sampai `1802` (loop selesai), dan urutan kelompok binding di `qqmlirbuilder.cpp:1963` sampai `1967` **\[src\]**; saya tidak menjalankan uji urutan pada 6.12 **\[belum diuji lokal\]**. Yang terpenting: dokumentasi menyatakan urutan `onCompleted` **tidak terdefinisi** **\[dok\]**. Aturan di atas adalah **penjelasan perilaku saat ini**, bukan kontrak. Gunakan untuk memahami dan men-debug, jangan untuk merancang.

**Opsi lain untuk menelusuri perilaku engine:**

| Cara | Kelebihan | Kekurangan | Kapan |
| --- | --- | --- | --- |
| Jejak log (`QML_IMPORT_TRACE`, `QT_DEBUG_PLUGINS`, `QT_LOGGING_RULES`) | Tanpa alat tambahan; berlaku untuk aplikasi yang sudah jadi | Hanya yang sudah diberi log | Selalu pertama |
| Program QML kecil (`Urutan.qml`) | Cepat; mudah divariasikan | Menunjukkan perilaku, bukan sebab | Membentuk hipotesis |
| Membaca source dari teks keluaran | Menjelaskan mengapa | Perlu tag yang tepat | Setelah ada keluaran |
| `gdb` pada fungsi yang diekspor | Urutan panggilan dan pemanggil yang sebenarnya | Fungsi internal tanpa simbol tampil sebagai `??`; argumen perlu pengetahuan ABI | Membuktikan hipotesis |
| Dokumentasi | Kontrak resmi | Bisa menyatakan «tidak terdefinisi» | Memutuskan apa yang boleh diandalkan |

**Praktik terbaik:**

- Mulai dari keluaran, bukan dari folder: log, galat, dan jejak adalah ujung benang tercepat.
- Bedakan **perilaku teramati** dari **kontrak**. Bila dokumentasi bilang tidak terdefinisi, jangan membangun logika di atasnya; inisialisasi dari satu titik (akar), sinyal, atau binding.
- Siklusnya: hipotesis (program kecil), baca (source), bukti (`gdb` atau log), lalu tulis catatan `berkas:fungsi @tag`.
- Variasikan uji kecil (posisi deklarasi, jumlah saudara) sebelum menyimpulkan aturan.
- Pilih fungsi **yang diekspor** untuk breakpoint tanpa debug info; fungsi internal baru terbuka dengan simbol debug (14.5.6).

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Inisialisasi bergantung pada urutan `Component.onCompleted` antar objek | Urutan tidak dijamin; bergantung struktur dan versi | Satu titik inisialisasi di akar; sinyal atau binding |
| Menganggap anak selalu selesai sebelum induk | Pada 6.4.2 justru induk lebih dulu **\[uji\]** | Jangan berasumsi; uji pada versi Anda bila perlu memahami |
| `QML_IMPORT_TRACE` tidak mencetak apa pun | Variabel tidak diteruskan (IDE, layanan) atau stderr tidak ditangkap | Jalankan dari terminal; arahkan `2>` ke berkas |
| Mencari fungsi pencetak log dengan seluruh kalimat | Pesan di source berupa templat (`%1`) | Cari bagian tetapnya |
| `gdb` menampilkan `??` pada tumpukan | Fungsi internal tanpa simbol | Pasang debuginfod atau simbol debug (14.5.6) |
| Breakpoint pada nama fungsi tidak terpasang | Fungsi tidak diekspor atau namanya salah | Cek dengan `info functions` atau pilih fungsi publik di dekatnya |

**Referensi:** [Component QML Type](https://doc.qt.io/qt-6/qml-qtqml-component.html) · [QML Import Statements](https://doc.qt.io/qt-6/qtqml-syntax-imports.html) · [QLoggingCategory](https://doc.qt.io/qt-6/qloggingcategory.html)

---

### 14.5.5 Evolusi API dan kompatibilitas — d-pointer, revisi, deprecation, tes BIC, riwayat git

*Qt boleh tumbuh besar tanpa merusak aplikasi lama; ada mesin di balik janji itu, dan mesinnya bisa dibaca.*

**Apa dan mengapa.** Kurikulum meminta Anda menelusuri evolusi API, catatan rilis, deprecation, dan arsitektur internal. Pertanyaan praktisnya empat: «apakah aplikasi saya aman setelah upgrade Qt?», «sejak versi berapa fitur X ada?», «apakah API ini akan dihapus?», dan «mengapa perilakunya berubah?». Jawabannya tersebar di beberapa lapis; subbagian ini memetakan lapis-lapis itu dan alat untuk menanyainya.

**Konsep dan filosofi.** Kompatibilitas Qt adalah sebuah **janji** yang ditopang oleh **mekanisme** (kode) dan **pemeriksaan** (tes). Lima lapis, ditambah sejarah:

| Lapis | Pertanyaan | Mekanisme | Tempat membacanya |
| --- | --- | --- | --- |
| 1. Janji | Apa yang dijanjikan? | Kebijakan kompatibilitas sumber dan biner dalam satu seri mayor | Halaman Qt Releases **\[dok\]** |
| 2. Tata letak biner | Bagaimana kelas bertambah tanpa merusak biner lama? | d-pointer; header privat `_p.h` | `qquickrectangle_p.h` dan `_p_p.h` **\[src\]** |
| 3. Versi API QML | Sejak versi berapa sebuah properti ada? | `QML_ADDED_IN_VERSION`, `REVISION(maj, min)`, `Q_REVISION` | Header `_p.h`; galat «is not available in» **\[uji\]** |
| 4. Deprecation | Apa yang akan hilang? | Makro `QT_DEPRECATED_VERSION_X_<mayor>_<minor>` dan `QT_DISABLE_DEPRECATED_...` | Header Qt dan kompilasi **\[uji\]** |
| 5. Pengawasan | Siapa yang memeriksa janji? | Tes BIC (dump tata letak kelas) | `tests/auto/bic` **\[src\]** |
| + Sejarah | Mengapa dan kapan berubah? | `git log`, `git tag --contains`, baris `[ChangeLog]` | Git **\[uji\]**; halaman What’s New **\[dok\]** |

**Lapis 1 — janji \[dok\].** Qt memakai versi semantik. Dalam satu seri mayor, Qt berupaya menjaga **kompatibilitas sumber** (kode yang dikompilasi dengan Qt 6.0.0 tetap dapat dikompilasi dengan rilis Qt 6 lain, mungkin dengan peringatan deprecation) dan **kompatibilitas biner mundur** (aplikasi yang dibangun secara dinamis terhadap versi lama tetap berjalan terhadap versi lebih baru). Arahnya satu: aplikasi lama pada Qt baru, tidak sebaliknya. Syaratnya: toolchain dan lingkungan sistem yang sama, build dinamis, dan konfigurasi yang sama; pra-rilis serta modul atau API berstatus Technology Preview dikecualikan. Ada pengecualian kompatibilitas sumber yang didaftar di QUIP-6. Qt 6.4 yang saya pakai di sandbox sudah melewati masa dukungan standar, sedangkan 6.12 tercatat dengan dukungan standar sampai 30 September 2031, sesuai pola rilis LTS setiap empat versi minor sejak 6.8 (tabel dukungan pada halaman yang sama).

**Lapis 2 — tata letak biner \[src\].** Dari 14.5.2: `QQuickRectangle` tidak punya anggota data; keempatnya (`color`, `gradient`, `pen`, `radius`) ada di `QQuickRectanglePrivate`. Alasannya biner: menambah anggota data ke kelas publik mengubah ukuran dan tata letaknya, sehingga kode yang sudah dikompilasi rusak. Dengan d-pointer, yang berubah hanya kelas privat, yang tidak pernah terlihat oleh kode pengguna. Header `_p.h` sendiri tidak mendapat janji apa pun (14.5.1).

**Lapis 3 — revisi versi API QML.** Properti dan sinyal yang ditambahkan belakangan diberi nomor versi pertama kemunculannya, supaya `import QtQuick 2.10` tidak diam-diam menerima sesuatu yang baru ada di 2.11:

| Anggota | Penanda | Sumber |
| --- | --- | --- |
| `Item.containmentMask` | `REVISION(2, 11)` | `qquickitem.h:115`, 6.4.2 **\[src\]** |
| `Gradient.orientation` | `REVISION(2, 12)` | `qquickrectangle_p.h:92`, 6.4.2 **\[src\]** |
| `Control.horizontalPadding` | `REVISION(2, 5)` | `qquickcontrol_p.h:52`, 6.4.2 **\[src\]** |
| `AbstractButton.icon` dan `display` | `REVISION(2, 3)` | `qquickabstractbutton_p.h:38` dan `:39`, 6.4.2 **\[src\]** |
| `Rectangle.topLeftRadius` dan kawan-kawan | `REVISION(6, 7)` | 6.12.1 **\[src\]** |
| `AbstractButton.click()` | `Q_REVISION(6, 8)` | 6.12.1; di 6.4.2 galat «is not a function» **\[uji\]** |

Secara keseluruhan, `src/quicktemplates2` pada 6.4.2 memuat 267 baris dengan `QML_ADDED_IN_VERSION` atau `Q_REVISION` di 68 header `_p.h` **\[uji\]**. Uji nyata pada tipe C++ (`Item`):

```qml
import QtQuick 2.10

Item { containmentMask: null }
```

Hasil **\[uji\]**: `"Item.containmentMask" is not available in QtQuick 2.10.` (pesan dari `qqmlpropertyvalidator.cpp:172` dan `qqmltypecompiler.cpp:380`, 14.5.1). Dengan `import QtQuick 2.11`, properti diterima. Pagar yang sama bekerja pada **tipe template** Controls: dengan `import QtQuick.Templates 2.4 as T`, `T.Button { horizontalPadding: 4 }` ditolak dengan `"T.Button.horizontalPadding" is not available in QtQuick.Templates 2.4.`, sedangkan `2.5` diterima **\[uji\]**. Tes upstream `tests/auto/quickcontrols2/revisions` menjaga hal ini: impor `QtQuick.Templates` dan `QtQuick.Controls` versi 2.0 sampai 2.15 harus tetap dapat dibuat, dan `ApplicationWindow.screen` harus tidak tersedia pada Templates 2.0 sampai 2.2 tetapi tersedia pada 2.3 sampai 2.15 **\[src\]**. **Namun** pagar ini tidak sampai ke tipe style: `import QtQuick.Controls 2.4` dengan `Button { horizontalPadding: 4 }` **tetap diterima** padahal propertinya `REVISION(2, 5)` **\[uji\]**. Penjelasan yang konsisten dengan hasil itu: `Button` dari style adalah tipe QML yang memakai `import QtQuick.Templates as T` **tanpa versi** (`basic/Button.qml`, 14.5.3), sehingga versi impor Controls tidak lagi membatasi propertinya. Pelajarannya praktis: jangan menganggap nomor versi impor Controls menjaga Anda dari memakai fitur yang lebih baru; andalkan `qmllint`, tes, dan versi Qt minimum yang Anda tetapkan sendiri.

**Lapis 4 — deprecation \[src, uji\].** `qqmlengine.h:84` (6.4.2):

```cpp
#if QT_DEPRECATED_SINCE(6, 4)
    QT_DEPRECATED_VERSION_X_6_4("Import the module from QML instead")
    bool importPlugin(const QString &filePath, const QString &uri, QList<QQmlError> *errors);
#endif
```

Dua penjaga: `QT_DEPRECATED_VERSION_X_6_4(...)` menandai fungsi sebagai usang dengan pesan, dan `#if QT_DEPRECATED_SINCE(6, 4)` **menghilangkan deklarasinya** bila Anda meminta Qt berpura-pura versi usang itu sudah dihapus. Uji kompilasi `depr/depr.cpp` yang memanggil `engine.importPlugin(...)`:

| Kompilasi | Hasil **\[uji\]** |
| --- | --- |
| Biasa | `warning: ... 'bool QQmlEngine::importPlugin(...)' is deprecated: Import the module from QML instead [-Wdeprecated-declarations]` |
| `-DQT_DISABLE_DEPRECATED_BEFORE=0x060400` | `error: 'class QQmlEngine' has no member named 'importPlugin'` |
| `-DQT_DEPRECATED_WARNINGS_SINCE=0x060400` | Peringatan yang sama dengan kompilasi biasa |

Baris kedua adalah alat upgrade yang berguna: **bangun proyek Anda dengan makro itu bernilai versi tujuan; setiap galat adalah API usang yang harus diganti sebelum upgrade**. Catatan versi untuk makro itu **\[src\]**: pada 6.4.2 yang ada hanya `QT_DISABLE_DEPRECATED_BEFORE` (`qglobal.h`); pada 6.12.1, `QT_DEPRECATED_SINCE` didefinisikan lewat `QT_DISABLE_DEPRECATED_UP_TO` (`qtdeprecationmarkers.h:69`), sedangkan `QT_DISABLE_DEPRECATED_BEFORE` tetap diterima sebagai alias (`qtdeprecationdefinitions.h.in:10` sampai `11`).

**Lapis 5 — pengawasan \[src\].** Qt tidak hanya berjanji, ia memeriksa. `tests/auto/bic/README` menjelaskan: berkas data dipakai oleh `tst_bic` untuk memastikan tidak ada perubahan yang tidak kompatibel secara biner antarrilis; tes dijalankan setelah setiap integrasi yang sukses, hanya di Linux; data dibuat ulang setelah setiap rilis minor; berkas yang dihasilkan memuat tabel virtual, dan tes membandingkan keluaran baru dengan data lama. Contoh pada 6.4.2: `tests/auto/bic/data/` berisi dump `QtQml`, `QtQuick`, `QtQuickTest`, dan `QtQuickWidgets` untuk 6.0.0 dan 6.2.0; `tests/auto/quickcontrols2/bic/data/` berisi dump `QtQuickControls2` dari 5.10.0 sampai 5.14.0 dan 6.0.0 (berkas 6.0.0 panjangnya 14.468 baris) **\[uji\]**. Isinya daftar kelas dengan `size`, `align`, dan tata letak, mis. `Class std::__failure_type / size=1 align=1`. Skrip pembuat data dan tesnya sendiri hidup di repositori `qtqa`, bukan di `qtdeclarative`.

**Sejarah — git dan dokumen.** Riwayat adalah satu-satunya sumber yang menjawab «mengapa». Dengan klon tanpa blob (14.5.0), perintah berikut dijalankan di `qtdeclarative` **\[uji, 22 Desember 2026; keluaran bergantung waktu\]**:

```bash
git log --follow --no-merges -n 5 --format='%h %ad %s' --date=short -- src/quick/items/qquickrectangle.cpp
git log -S'setGradientVertical' --format='%h %ad %s' --date=short -- src/quick/items/qquickrectangle.cpp
git show -s --format='penulis=%ad  commit=%cd' --date=short 9506f274fa
git tag --contains 9506f274fa --sort=version:refname 'v5.*'
git show 9506f274fa -- src/quick/items/qquickrectangle_p.h | rg 'REVISION'
git tag --contains 4c61813534 --sort=version:refname 'v6.*'
git log --grep='QTBUG-' --no-merges -n 3 --format='%h %ad %s' --date=short -- src/quick/items/qquickrectangle.cpp
```

Hasilnya, berurutan:

```text
4cef4eb9d4 2026-11-26 Rectangle: update pixel aligned borders on DPR change
c1581be955 2026-03-10 Doc: Add alternate text for images in Qt Quick classes and util
4c61813534 2026-05-18 QtQuick: Provide RESET accessor for Rectangle.color
01cd43d30e 2025-09-16 Set explicit default security level of all files with default security
7d3c2da9ff 2025-05-12 Fix Rectangle with gradient and color set to transparent

9506f274fa 2017-10-26 Add support for horizontal gradients in Rectangle

penulis=2017-10-26  commit=2018-05-03

v5.12.0
v5.12.0-alpha1
v5.12.0-beta1

REVISION 12   (baris Q_PROPERTY orientation pada gaya lama)

v6.12.0-beta1
v6.12.0-beta2
v6.12.0-beta3
```

**Bedah:**

- `git log --follow -- <berkas>` — riwayat satu berkas, melintasi penggantian nama. Daftar tidak urut tanggal karena `%ad` adalah tanggal **penulis**; `%cd` memberi tanggal commit.
- `git log -S'teks'` (pickaxe) — commit yang **menambah atau menghapus** jumlah kemunculan `teks`; cara tercepat menemukan «kapan ini ditambahkan». Pada klon tanpa blob ia mengunduh berkas yang dibutuhkan, memakan sekitar 17 detik untuk satu berkas **\[uji\]**. Hasilnya: `setGradientVertical` muncul di commit `9506f274fa`, «Add support for horizontal gradients in Rectangle».
- `git show -s --format='penulis=%ad commit=%cd'` — tanggal penulis 2017-10-26 tetapi masuk ke repositori 2018-05-03; untuk «kapan tersedia bagi pengguna», tanggal commit lebih jujur.
- `git tag --contains <sha>` — semua tag yang memuat commit itu. Urutan `version:refname` menempatkan `v5.12.0` sebelum `v5.12.0-alpha1` karena akhiran pra-rilis; yang tertua adalah `alpha1`. Jawabannya: Qt 5.12.
- `git show <sha> -- <header> | rg REVISION` — memastikan dari sisi kode: pada commit itu `orientation` bertanda `REVISION 12`; pada 6.4.2 tertulis `REVISION(2, 12)` **\[src\]**, yaitu QtQuick 2.12, cocok dengan Qt 5.12.
- Pola sama untuk fitur baru: `RESET accessor` pada `Rectangle.color` (commit `4c61813534`, 2026-05-18) pertama kali ada di tag `v6.12.0-beta1`, dan `resetColor` memang ada di header 6.12.1 tetapi tidak di 6.4.2 **\[src\]**.
- `git log --grep='QTBUG-'` — mengaitkan perubahan dengan laporan bug lewat baris `Fixes:` atau `Task-number:` di pesan commit; hasil tiga commit pada contoh ini.

Pesan commit Qt adalah sumber catatan rilis. Contoh dari commit `4c61813534` (nama peninjau dihilangkan), dengan baris `[ChangeLog]` yang kelak muncul di catatan rilis:

```text
QtQuick: Provide RESET accessor for Rectangle.color

The default color is specified to be white, which is not the
default-constructed QColor. Provide a way to get the default color back
after customizing the color.

[ChangeLog][QtQuick] You can now reset the color of a Rectangle (for
example by assigning undefined to the property in QML).

Change-Id: I...
Reviewed-by: <nama peninjau>
```

Untuk membaca **hasil jadi** perubahan antarrilis tanpa git: halaman «What’s New in Qt 6.12» dan «New Classes and Functions in Qt 6.12» (daftar anggota dengan tanda «since 6.12», termasuk bagian New QML Properties) **\[dok\]**. Folder `dist/` di repositori **tidak** membantu untuk seri 6: pada 6.4.2 maupun 6.12.1 isinya hanya `changes-*` sampai `changes-6.0.0` **\[uji\]**.

**Opsi lain untuk mengetahui «sejak versi berapa fitur ini ada»:**

| Cara | Kelebihan | Kekurangan | Kapan |
| --- | --- | --- | --- |
| Tanda «since» di dokumentasi | Satu pandangan, tanpa unduhan | Tidak selalu lengkap untuk properti lama | Pertama |
| `QML_ADDED_IN_VERSION` atau `REVISION` di header | Tepat untuk versi API QML | Perlu source dan pemahaman pola Qt 5 versus Qt 6 | Menentukan versi impor |
| `git log -S` lalu `git tag --contains` | Tepat sampai rilis pertama | Perlu riwayat; pickaxe lambat | Fitur tanpa catatan |
| What’s New dan New Classes and Functions | Ringkas per rilis | Hanya hal yang dianggap penting | Merencanakan upgrade |
| Uji pada beberapa versi Qt | Bukti langsung | Perlu beberapa instalasi | Memastikan perilaku, bukan sejarah |

**Praktik terbaik:**

- Sebelum upgrade, bangun dengan `QT_DISABLE_DEPRECATED_BEFORE` bernilai versi tujuan (atau `QT_DISABLE_DEPRECATED_UP_TO` pada Qt baru), perbaiki semua galat, lalu jalankan tes.
- Tetapkan versi Qt **minimum** yang didukung dan uji di dalamnya; versi impor QML tidak cukup sebagai pagar, terutama pada Controls.
- Gunakan tanggal **commit** (`%cd`) untuk pertanyaan «kapan tersedia», dan `git tag --contains` untuk «rilis mana».
- Baca baris `[ChangeLog]` dan `Fixes:` pada pesan commit sebelum menyimpulkan bahwa sebuah perubahan «bug».
- Jangan bergantung pada header `_p.h`; bila terpaksa, tulis uji yang gagal jelas ketika Qt diperbarui.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Menganggap janji kompatibilitas berlaku dua arah | Janji hanya aplikasi lama pada Qt baru | Bangun dengan Qt minimum yang didukung |
| Aplikasi rusak setelah upgrade meski «kompatibel» | Memakai header privat, Technology Preview, atau toolchain berbeda | Periksa syarat janji di Qt Releases **\[dok\]** |
| `git tag --contains` tampak menunjuk rilis final lebih dulu dari pra-rilis | `version:refname` menaruh rilis final sebelum akhiran pra-rilis | Baca seluruh daftar; yang tertua adalah `alpha1` |
| Memakai `%ad` sebagai tanggal rilis fitur | Itu tanggal penulis; commit bisa masuk berbulan-bulan kemudian | Pakai `%cd` dan `git tag --contains` |
| Mengandalkan `import QtQuick.Controls 2.x` untuk membatasi fitur | Pagar revisi tidak merata pada tipe QML style **\[uji\]** | `qmllint`, tes, dan versi Qt minimum |
| Mengompilasi dengan `QT_DISABLE_DEPRECATED_BEFORE` di Qt baru tidak berefek | Makro diganti `..._UP_TO`; alias lama hanya diterima bila ada | Periksa `qtdeprecationdefinitions.h.in` pada tag Anda **\[src\]** |

**Referensi:** [Qt Releases](https://doc.qt.io/qt-6/qt-releases.html) · [What’s New in Qt 6.12](https://doc.qt.io/qt-6/whatsnew612.html) · [New Classes and Functions in Qt 6.12](https://doc.qt.io/qt-6/newclasses612.html) · [Qt Commit Policy](https://wiki.qt.io/Commit_Policy)

---

### 14.5.6 Debugging ke dalam Qt — kategori log, variabel lingkungan, gdb, debuginfod

*Ketika Qt berperilaku aneh, jangan menebak: tanyakan pada Qt sendiri, dari pertanyaan yang murah ke yang mahal.*

**Apa dan mengapa.** Subbagian ini menutup butir «debugging perilaku framework». 14.5.4 sudah memakai sebagian alatnya untuk satu pertanyaan; di sini alat-alat itu disusun menjadi urutan kerja yang bisa dipakai pada pertanyaan apa pun. Kuncinya: naik ke alat yang lebih berat hanya bila alat yang lebih ringan tidak cukup.

**Konsep dan filosofi.** Lima anak tangga:

```text
 1. LOG       QT_LOGGING_RULES, QML_IMPORT_TRACE, QT_DEBUG_PLUGINS, QSG_INFO     murah; tanpa alat tambahan
 2. TEGAS     QT_FATAL_WARNINGS=1: abort pada peringatan pertama                  menjawab «siapa yang memperingatkan?»
 3. BERKAS    strace -e trace=openat: berkas apa yang benar-benar dibuka           kebenaran tingkat sistem berkas
 4. BERHENTI  gdb: breakpoint pada fungsi Qt yang diekspor, lalu bt                tahu fungsinya, belum tahu barisnya
 5. LIHAT     simbol debug (debuginfod): baris, argumen, variabel lokal           paling informatif, paling berat
```

**Anak tangga 1 — log kategori.** Qt mengelompokkan log menjadi kategori bernama. Menemukan daftarnya di source adalah soal `rg`:

```bash
cd ~/src/qtdeclarative-6.4.2
rg -o -N 'Q_LOGGING_CATEGORY\([A-Za-z0-9_]+, *"[a-z0-9_.]+"' src | sed -E 's/.*"([^"]+)"/\1/' | sort -u | wc -l
```

Hasil **\[uji, 6.4.2\]**: **123** nama unik: `qt.quick` 83, `qt.qml` 22, `qt.scenegraph` 13, dan `qt.labs` 4. Contoh yang berguna: `qt.qml.binding.removal`, `qt.qml.context`, `qt.qml.diskcache`, `qt.quick.controls.style` (14.5.3), `qt.quick.controls.popup`, `qt.quick.controls.focusframe`, `qt.quick.controls.imageselector`, dan `qt.quick.controls.qtquickcontrols2plugin`. Pola pencarian ini **tidak lengkap**: kategori buatan tangan seperti `qt.qml.import` (14.5.4) tidak terjaring, jadi bila Anda sudah tahu namanya dari keluaran, cari string-nya langsung.

Menyalakan kategori:

```bash
QT_LOGGING_RULES="qt.quick.controls.*=true" ./build/selidik
QT_LOGGING_RULES="qt.qml.import=true" qml Impor.qml
QT_MESSAGE_PATTERN='[%{category}] %{type}: %{message}' QT_LOGGING_RULES="qt.quick.controls.style=true" ./build/selidik
```

Keluaran pola ketiga **\[uji\]**: `[qt.quick.controls.style] debug: resolving style`. Awas: pola `%{function}` dan `%{file}:%{line}` pada build rilis ini menghasilkan `unknown` dan `unknown:0` **\[uji\]**, karena konteks pesan hanya dikompilasi pada build tertentu. Untuk mengetahui **siapa** yang mencetak, andalkan anak tangga 4.

Selain `QT_LOGGING_RULES`, ada variabel lingkungan khusus. Yang terdokumentasi di `src/quick/doc` untuk scene graph **\[src\]**: `QSG_VISUALIZE`, `QSG_INFO`, `QSG_RHI_BACKEND`, `QSG_RENDER_LOOP`, `QSG_RHI_PREFER_SOFTWARE_RENDERER`, `QSG_RHI_DEBUG_LAYER`, `QSG_RENDER_TIMING`, `QSG_RENDERER_DEBUG`, `QSG_RENDERER_BUFFER_STRATEGY`, `QSG_RENDERER_BATCH_VERTEX_THRESHOLD`, `QSG_RENDERER_BATCH_NODE_THRESHOLD`, dan `QSG_NO_VSYNC`. Contoh **\[uji\]**: `QSG_INFO=1 qml rect.qml` mencetak `qt.scenegraph.general: Loading backend software`, bukti backend yang sedang dipakai, yang menentukan jalur kode mana yang berjalan (lihat anak tangga 4).

**Anak tangga 2 — `QT_FATAL_WARNINGS=1`.** Bila log penuh peringatan dan Anda ingin tahu **siapa** yang pertama memperingatkan, ubah peringatan menjadi abort lalu minta `gdb` menunjukkan tumpukannya. `peringatan.qml`:

```qml
import QtQuick

Item {
    Component.onCompleted: {
        console.warn("ini peringatan uji")
        console.log("baris ini tak tercapai bila fatal")
        Qt.quit()
    }
}
```

Hasil **\[uji\]**: tanpa variabel, kedua baris tercetak dan kode keluar 0. Dengan `QT_FATAL_WARNINGS=1` di bawah `gdb`, hanya `qml: ini peringatan uji` yang tercetak, lalu `SIGABRT`; tumpukannya: `abort`, `qAbort()`, `QMessageLogger::warning(char const*, ...)`, lalu frame internal (`???`). Satu kejutan yang saya temui: **sebelum** menyetel `XDG_RUNTIME_DIR`, abort terjadi lebih awal, pada peringatan lingkungan dari `QStandardPaths::writableLocation`, bukan dari kode saya. Peringatan pertama tidak selalu milik Anda; baca `bt`-nya.

**Anak tangga 3 — `strace`.** Log menunjukkan apa yang Qt **putuskan**; `strace` menunjukkan berkas apa yang **benar-benar disentuh**:

```bash
strace -f -e trace=openat -o st.txt qml Impor.qml
rg 'qmldir' st.txt
rg 'plugin\.so' st.txt
```

Hasil **\[uji\]** untuk `Impor.qml` (14.5.4): 551 baris `openat`. `qmldir` yang dibuka, berurutan: `QtQuick/qmldir`, `QtQml/WorkerScript/qmldir`, `QtQuick/Controls/qmldir`, `Controls/Fusion/qmldir`, `Controls/Basic/qmldir`, `Controls/impl/qmldir`, `QtQuick/Templates/qmldir`, dan `Controls/Fusion/impl/qmldir`. Plugin yang dibuka: `libqtquick2plugin.so` (dua kali: periksa metadata, lalu muat), `libworkerscriptplugin.so`, dan `libqtquickcontrols2plugin.so`. Ada 17 percobaan gagal (`ENOENT`) pada `qmldir` atau plugin, yaitu jalur impor yang diperiksa tetapi tidak berisi modulnya. Fusion (style utama) dibuka sebelum Basic (fallback), padahal log di 14.5.3 menunjukkan Basic yang didaftarkan lebih dulu; alasan urutan pemrosesan impor modul itu tidak saya telusuri di source.

**Anak tangga 4 — `gdb` tanpa simbol debug.** Fungsi yang **diekspor** pustaka punya nama di tabel simbol dinamis, jadi `gdb` bisa memasang breakpoint dan mencetak tumpukan walau tanpa debug info. Berkas perintah `cmds`:

```text
set pagination off
set breakpoint pending on
break QQuickRectangle::updatePaintNode
run
bt 12
info symbol $pc
kill
```

```bash
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software gdb -batch -nx -x cmds --args qml rect.qml
```

Hasil **\[uji, 6.4.2\]**:

```text
#0  QQuickRectangle::updatePaintNode(QSGNode*, QQuickItem::UpdatePaintNodeData*) ()
#1  QQuickWindowPrivate::updateDirtyNode(QQuickItem*) ()
#2  QQuickWindowPrivate::updateDirtyNodes() ()
#3  QQuickWindowPrivate::syncSceneGraph() ()
#4  ??? ()
#5  ??? ()
#6  QWindow::event(QEvent*) ()
#7  QCoreApplication::notifyInternal2(QObject*, QEvent*) ()
#8  QGuiApplicationPrivate::processExposeEvent(QWindowSystemInterfacePrivate::ExposeEvent*) ()
#9  QWindowSystemInterface::sendWindowSystemEvents(QFlags<QEventLoop::ProcessEventsFlag>) ()
QQuickRectangle::updatePaintNode(...) + 8 in section .text of /lib/x86_64-linux-gnu/libQt6Quick.so.6
```

**Cara membaca:** frame #1 sampai #3 adalah fase sinkronisasi scene graph dari 11.1 dan 14.5.2 (`syncSceneGraph`, `updateDirtyNodes`, `updateDirtyNode`), tepat di atas `updatePaintNode`. Ini membuktikan bahwa jalur yang Anda baca di 14.5.2 benar-benar berjalan. Frame #6 sampai #9 memperlihatkan bahwa pada backend **software**, sinkronisasi dipicu oleh peristiwa expose di thread GUI; pada render loop berutas, menurut 11.1, fungsi ini berjalan di thread render saat thread GUI menunggu. Frame `???` adalah fungsi internal yang tidak diekspor; namanya baru terbuka dengan simbol debug. Untuk mengecek apakah sebuah fungsi dapat dipasangi breakpoint: `gdb -batch -nx -ex 'info functions QQuickRectangle::updatePaintNode' /usr/lib/x86_64-linux-gnu/libQt6Quick.so.6` menampilkannya di bawah «Non-debugging symbols» **\[uji\]**.

**Anak tangga 5 — simbol debug dengan debuginfod.** Dengan simbol, `gdb` menampilkan berkas dan baris, argumen, dan variabel lokal. Arch menyediakan layanan **debuginfod** (`https://debuginfod.archlinux.org`); `gdb` mengunduh berkas debug otomatis dari server yang tercantum di variabel `DEBUGINFOD_URLS`, dan `libelf` (dependensi `gdb`) memasang `/etc/profile.d/debuginfod.sh` yang mengisinya saat login **\[dok, Arch Wiki\]**. Sesi yang diharapkan (sandbox saya tidak dapat menjangkau server Arch, jadi bagian ini **\[belum diuji lokal\]**):

```bash
echo $DEBUGINFOD_URLS                      # berisi https://debuginfod.archlinux.org
gdb --args qml rect.qml
(gdb) set debuginfod enabled on
(gdb) break QQuickRectangle::updatePaintNode
(gdb) run
(gdb) bt 6                                 # kini dengan berkas:baris dan argumen
(gdb) print d->color                       # variabel lokal, bila simbolnya tersedia
```

Catatan: pada sesi sandbox saya mematikan unduhan dengan `set debuginfod enabled off` agar keluaran deterministik; perintah itu diterima `gdb` Ubuntu **\[uji\]**. Agar `gdb` menampilkan **kode** pada baris tersebut, samakan source: gunakan klon pada tag yang sama dengan Qt terpasang (14.5.0) lalu arahkan dengan `set substitute-path <jalur build di debug info> ~/src/qtdeclarative-<ver>`; `info source` setelah berhenti memperlihatkan jalur yang diharapkan **\[belum diuji lokal\]**.

**Apa yang dijawab tiap anak tangga:**

| Anak tangga | Menjawab | Tidak menjawab | Biaya |
| --- | --- | --- | --- |
| 1. Log | Apa yang Qt putuskan (style, impor, backend) | Siapa yang memanggil | Rendah |
| 2. Peringatan fatal | Dari mana peringatan pertama berasal | Peringatan yang tidak ada | Rendah, ditambah `gdb` |
| 3. `strace` | Berkas mana yang dibuka atau gagal dibuka | Mengapa Qt memilihnya | Sedang |
| 4. `gdb` tanpa simbol | Urutan fungsi yang diekspor | Baris, argumen, variabel | Sedang |
| 5. `gdb` dengan simbol | Baris, argumen, variabel lokal | Perlu source yang cocok | Tinggi: unduhan dan penyelarasan source |

**Opsi lain:**

| Alat | Kelebihan | Kekurangan | Kapan |
| --- | --- | --- | --- |
| Qt Creator (antarmuka debugger) | Visual; terintegrasi dengan proyek | Tetap memerlukan simbol untuk kode Qt | Sesi interaktif panjang |
| `lldb` | Pengganti `gdb` yang lazim | Perintahnya berbeda **\[belum diuji lokal\]** | Preferensi atau toolchain `clang` |
| `rr` (rekam dan putar ulang) | Mundur dalam waktu | Perlu dukungan perangkat keras **\[belum diuji lokal\]** | Bug sporadis |
| Debugger dan profiler QML (12.1, 11.4) | Memahami level QML (binding, JS) | Tidak menembus ke C++ Qt | Pertanyaan tentang kode QML Anda |

**Praktik terbaik:**

- Naik anak tangga satu per satu; log dulu, `gdb` terakhir.
- Tulis sesi `gdb` sebagai berkas perintah (`-batch -x`) agar dapat diulang dan dilampirkan pada laporan bug (14.5.8).
- Catat versi Qt, platform (`QT_QPA_PLATFORM`), dan backend (`QSG_INFO=1`): jalur kode bisa berbeda antara software dan RHI.
- Setel `XDG_RUNTIME_DIR` pada sesi SSH atau CI agar peringatan lingkungan tidak menutupi peringatan Anda.
- Pasang breakpoint pada fungsi **publik atau diekspor**; periksa dengan `info functions` pada pustakanya.
- Simpan **keluaran**, bukan hanya kesimpulan, sebagai bukti.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| `abort` saat program baru mulai dengan `QT_FATAL_WARNINGS=1` | Peringatan lingkungan (mis. `XDG_RUNTIME_DIR`) | `bt` dulu; setel variabel yang hilang **\[uji\]** |
| `%{function}` dan `%{line}` bernilai `unknown` | Build rilis tanpa konteks pesan | Gunakan `gdb`, atau build yang menyertakan konteks pesan **\[uji\]** |
| Breakpoint «pending» tidak pernah terpicu | Nama salah, fungsi tidak diekspor, atau jalur tidak dijalankan (backend lain) | `info functions`; periksa `QSG_INFO=1` **\[uji\]** |
| Banyak frame `???` | Fungsi internal tanpa simbol | debuginfod atau paket simbol debug |
| `gdb` batch tidak berhenti | Program tetap berjalan setelah perintah terakhir | Akhiri berkas perintah dengan `kill` **\[uji\]** |
| Hasil berbeda dengan mesin teman | Versi, platform, atau backend render berbeda | Bandingkan `QSG_INFO`, platform, dan versi |

**Referensi:** [Debuginfod — Arch Wiki](https://wiki.archlinux.org/title/Debuginfod) · [QLoggingCategory](https://doc.qt.io/qt-6/qloggingcategory.html) · [Qt Quick Scene Graph](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html)

---

### 14.5.7 Tes sebagai dokumentasi — membaca dan menjalankan tes upstream

*Dokumentasi bisa tertinggal dari kode; tes yang lulus tidak bisa.*

**Apa dan mengapa.** Subbagian ini menjawab cek pemahaman kurikulum, «mengapa tes di repositori Qt berguna sebagai dokumentasi?», dan menjadikan contoh minimal `ls tests/auto` sebuah teknik. Tes upstream adalah kumpulan contoh yang dijaga mesin: bila perilaku berubah, tes ikut berubah atau gagal. Tiga manfaatnya: **spesifikasi perilaku** (urutan sinyal, nilai bawaan), **contoh minimal** (berkas QML data yang kecil dan siap jalan), dan **bukti** untuk laporan bug (14.5.8).

**Konsep dan filosofi.** Tiga sumber menjawab tiga pertanyaan berbeda: dokumentasi menjawab «apa yang dijanjikan?», source menjawab «bagaimana caranya?», tes menjawab «apa yang dijaga agar tetap benar?». Bila ketiganya sepakat, Anda boleh bergantung. Bila tes bisu tentang suatu perilaku, jangan menganggapnya dijamin. Contohnya urutan `Component.onCompleted` (14.5.4): saya mencari `completed.*order` di `tests/auto/qml` dan tidak menemukan apa pun, padahal 663 berkas QML di sana memakai `Component.onCompleted` **\[uji\]**; urutannya dipakai di mana-mana tetapi tidak dijadikan kontrak.

**Peta tes `qtdeclarative` pada 6.4.2 \[uji\].** Ada 297 berkas `tst_*.cpp` (Qt Test, C++), 180 berkas `tst_*.qml` (Qt Quick Test, dijalankan `qmltestrunner`), dan 4.962 berkas QML di bawah `tests/auto`, sebagian besar data tes. Folder tingkat atas: `bic`, `cmake`, `core`, `guiapplauncher`, `particles`, `qml`, `qmldom`, `qmlls`, `qmltest`, `qmltest-blacklist`, `quick`, `quickcontrols2`, `quickdialogs`, `quicktest`, `quickwidgets`, dan `toolsupport`.

| Anda ingin tahu tentang | Lihat | Contoh |
| --- | --- | --- |
| Mesin QML (binding, komponen, impor, plugin) | `tests/auto/qml/<nama>` (92 folder) | `qqmlcomponent`, `qqmlecmascript`, `qqmlimport`, `qqmlmoduleplugin`, `qqmlproperty` |
| Item Qt Quick | `tests/auto/quick/<nama>` | `qquickrectangle` |
| Perilaku kontrol | `tests/auto/quickcontrols2/controls/data/tst_<nama>.qml` | `tst_button.qml` |
| Versi impor, style, kustomisasi | `tests/auto/quickcontrols2/revisions`, `styleimports`, `customization` | `revisions` (14.5.5) |
| Kompatibilitas biner | `tests/auto/bic`, `tests/auto/quickcontrols2/bic` | 14.5.5 |

**Dua gaya tes.** (1) **C++ dengan data QML**: `tst_<kelas>.cpp` memuat berkas dari `data/` dan memeriksa hasilnya; nama fungsi `tst_<kelas>::<perilaku>()`, dan varian data-driven memakai fungsi `<nama>_data()`. (2) **QML murni**: `tst_<nama>.qml` dengan `TestCase` dan fungsi `test_...`, dijalankan `qmltestrunner` (12.3).

**Studi A — `Rectangle` (C++).** `tests/auto/quick/qquickrectangle/` berisi `tst_qquickrectangle.cpp` dan folder `data/` **\[uji\]**. Fungsi tesnya: `color`, `gradient`, `gradient_border`, `gradient_separate`, `gradient_multiple`, `gradient_preset`, dan `antialiasing`. Data: `color.qml`, `gradient.qml`, `gradient-border.qml`, `gradient-multiple.qml`, `gradient-preset.qml`, `gradient-separate.qml`. **Membaca nama saja sudah memberi peta fitur**: gradien punya varian preset, banyak titik henti, terpisah, dan dengan garis tepi. Berkas data adalah contoh minimal yang siap dipakai; `gradient.qml` (dipangkas):

```qml
import QtQuick 2.0

Rectangle {
    function resetGradient() {
        gradient = undefined
    }

    gradient: Gradient {
        GradientStop { position: 0.0; color: "gray" }
        GradientStop { position: 1.0; color: "white" }
    }
}
```

Selain contoh gradien, berkas ini juga petunjuk perilaku: cara mengosongkan gradien adalah menugaskan `undefined`, selaras dengan `RESET resetGradient` pada header `QQuickRectangle` yang kita baca di 14.5.2 **\[src\]**.

**Studi B — `Button` (QML).** `tests/auto/quickcontrols2/controls/data/tst_button.qml` memuat 12 fungsi tes **\[uji\]**: `test_text`, `test_mouse`, `test_touch`, `test_multiTouch`, `test_keys`, `test_autoRepeat`, `test_baseline`, `test_checkable`, `test_highlighted`, `test_spacing`, `test_display_data`, dan `test_display`. Daftar nama itu adalah daftar perilaku yang wajib dimiliki sebuah `Button`. `test_touch` menuliskan juga **urutan sinyal** yang dijamin: saat ditekan, `pressedChanged`, `downChanged`, lalu `pressed`; saat dilepas di dalam tombol, `pressedChanged`, `downChanged`, `released`, lalu `clicked`; bila titik sentuh digeser keluar, `pressedChanged` dan `downChanged` menjadi salah, dan akhirnya `canceled` **\[src\]**.

Urutan itu dapat dibuktikan pada Qt terpasang dengan tes pendek `tst_urutan_sinyal.qml`:

```qml
import QtQuick
import QtTest
import QtQuick.Templates as T

TestCase {
    id: testCase
    name: "UrutanSinyal"
    when: windowShown
    width: 200; height: 100; visible: true

    Component {
        id: tombol
        T.Button {
            width: 80; height: 30
            property var log: []
            onPressedChanged: log.push("pressedChanged(" + pressed + ")")
            onDownChanged: log.push("downChanged(" + down + ")")
            onPressed: log.push("pressed")
            onReleased: log.push("released")
            onClicked: log.push("clicked")
            onCanceled: log.push("canceled")
        }
    }

    function test_urutan() {
        var b = createTemporaryObject(tombol, testCase)
        mousePress(b, 10, 10)
        mouseRelease(b, 10, 10)
        console.log("klik   :", JSON.stringify(b.log))

        b.log = []
        mousePress(b, 10, 10)
        mouseMove(b, 300, 300)
        mouseRelease(b, 300, 300)
        console.log("keluar :", JSON.stringify(b.log))
    }
}
```

**Bedah:** `TestCase { when: windowShown ... visible: true }` — tes ini butuh jendela nyata; `when: windowShown` menunda tes sampai jendela tampil. `createTemporaryObject(tombol, testCase)` — membuat objek dari `Component` dan membersihkannya otomatis seusai tes. `mousePress`, `mouseMove`, `mouseRelease` — simulasi input pada item (koordinat relatif terhadap item). `log.push` — mencatat urutan, lalu `JSON.stringify` untuk dilihat.

**Hasil uji \[uji, 6.4.2\]** (`qmltestrunner -input tst_urutan_sinyal.qml`, 3 `PASS`):

```text
klik   : ["pressedChanged(true)","downChanged(true)","pressed","pressedChanged(false)","downChanged(false)","released","clicked"]
keluar : ["pressedChanged(true)","downChanged(true)","pressed","pressedChanged(false)","downChanged(false)","canceled"]
```

Cocok dengan kontrak yang tertulis di tes upstream: tes tertulis dan hasil jalan menyatakan hal yang sama, jadi aman dijadikan pegangan (di sini tampil juga mengapa `clicked` tidak terpancar bila lepas di luar tombol).

**Menjalankan tes upstream terhadap Qt terpasang:**

```bash
cd ~/src/qtdeclarative-6.4.2/tests/auto
ls quick | rg rectangle
rg -o '^void tst_[a-zA-Z0-9]+::[a-zA-Z0-9_]+' quick/qquickrectangle/tst_qquickrectangle.cpp
rg -o 'function test_[a-zA-Z0-9_]+' quickcontrols2/controls/data/tst_button.qml
QT_QPA_PLATFORM=offscreen qmltestrunner -input quickcontrols2/controls/data/tst_button.qml
```

Hasil perintah terakhir **\[uji\]**: `Totals: 19 passed, 1 failed`. Satu kegagalan: `test_touch` pada baris 147 (`Compared values are not the same`, aktual `true`, diharapkan `false`), yaitu setelah titik sentuh digeser jauh keluar tombol, `pressed` seharusnya `false` tetapi `true`. Penyebabnya **tidak saya telusuri**; kandidatnya platform `offscreen` dan paket Ubuntu yang berbeda dari build CI Qt. Pelajarannya ada dua: tes upstream dapat dijalankan sebagai alat uji mandiri terhadap Qt yang terpasang, dan kegagalan di lingkungan Anda perlu ditelusuri dulu sebelum disebut bug, tetapi juga jangan diabaikan.

**Opsi lain untuk memahami perilaku:**

| Cara | Kelebihan | Kekurangan | Kapan |
| --- | --- | --- | --- |
| Membaca tes | Perilaku yang dijaga, lengkap dengan urutan | Tidak menjelaskan alasan | Pertanyaan «apa yang terjadi bila...» |
| Menjalankan tes upstream | Bukti pada versi dan lingkungan Anda | Perlu source yang cocok dengan versi | Memastikan paket atau build Anda sehat |
| Menulis tes sendiri | Mengunci perilaku yang Anda andalkan | Perlu dirawat | Setiap upgrade (12.3) |
| Membaca dokumentasi | Janji resmi | Bisa tertinggal atau menyatakan «tidak terdefinisi» | Memutuskan apa yang boleh diandalkan |
| Membaca source (14.5.2 sampai 14.5.4) | Mekanisme dan alasan | Memakan waktu | Setelah tes dan dokumentasi tidak cukup |

**Praktik terbaik:**

- Untuk pertanyaan «apa yang terjadi bila...», cari **tes** dulu, sebelum implementasi.
- Baca **nama** fungsi tes sebagai daftar fitur dan perilaku.
- Jadikan berkas `data/*.qml` titik awal contoh minimal untuk laporan bug: salin, perkecil, jalankan.
- Jalankan tes terkait terhadap versi Qt Anda sebelum mempercayai hasilnya; catat platform dan versi.
- Tulis tes kecil untuk perilaku yang Anda andalkan (seperti urutan sinyal di atas) dan jalankan pada tiap upgrade.
- Anggap **ketiadaan tes** sebagai informasi: perilaku tanpa tes dan tanpa dokumentasi belum tentu dijamin.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Menganggap semua yang diperiksa tes adalah janji publik | Tes juga memeriksa detail internal dan regresi lama | Cocokkan dengan dokumentasi dan header publik |
| Tes upstream gagal di mesin Anda | Platform, konfigurasi, atau paket distro berbeda dari CI Qt | Telusuri penyebabnya; coba platform lain; bandingkan dengan tag yang sama **\[uji\]** |
| Menyimpulkan «tidak ada tes berarti tidak ada perilaku» | Pencarian terlalu sempit | `rg -l` dengan beberapa kata kunci di seluruh `tests/auto` |
| Mencari tes Controls di `tests/auto/quick` | Controls punya folder sendiri | `tests/auto/quickcontrols2` **\[uji\]** |
| Tes `TestCase` tidak berjalan | Menunggu jendela yang tak pernah tampil | `when: windowShown` dan `visible: true`; di CI pakai `QT_QPA_PLATFORM=offscreen` **\[uji\]** |

**Referensi:** [Qt Test Overview](https://doc.qt.io/qt-6/qtest-overview.html) · [Qt Quick Test](https://doc.qt.io/qt-6/qtquicktest-index.html) · [qtdeclarative (mirror GitHub)](https://github.com/qt/qtdeclarative)

---

### 14.5.8 Dari membaca ke kontribusi — laporan bug, Gerrit, kebijakan commit *(ringkas)*

*Membaca source membuat Anda bisa bertanya dengan tepat; kontribusi adalah bertanya kepada orang yang tepat, dengan bukti.*

**Apa dan mengapa.** Kurikulum memuat butir kontribusi upstream, pelaporan bug, patch, dan code review. Bagian ini sengaja **ringkas**: tujuannya bukan membuat Anda mengirim patch hari ini, melainkan membuat laporan yang dapat ditindaklanjuti dan memahami jalur yang ditempuh sebuah perubahan. Jalur resmi di bawah berasal dari dokumentasi Qt **\[dok\]**; sandbox saya tidak menjangkau layanan Qt dan saya tidak mengirim apa pun, jadi alur Gerrit itu sendiri **\[belum diuji lokal\]**. Bagian yang bisa diuji secara lokal (pengumpul info lingkungan, contoh minimal, bentuk pesan commit) diuji.

**Konsep dan filosofi.** Tiga tingkat kontribusi, dari ringan ke berat: **laporan** (bug dengan contoh minimal), **patch kecil** (perbaikan yang menyertakan tes), dan **fitur** (didiskusikan lebih dulu). Ketiganya membutuhkan hal yang sama: bukti yang bisa diulang, versi yang jelas, dan penjelasan **mengapa**, bukan hanya apa. Bahan-bahannya sudah Anda miliki dari subbagian sebelumnya: tag yang tepat (14.5.0), lokasi kode (14.5.2), jejak `gdb` dan log (14.5.6), tes (14.5.7), dan riwayat (14.5.5).

**Jalur resmi \[dok\].** Ringkasan dari halaman kontribusi Qt:

- Satu **akun Qt** dipakai untuk pelacak bug (JIRA, `bugreports.qt.io`, kunci proyek `QTBUG`) dan untuk Gerrit (`codereview.qt-project.org`).
- Kode masuk lewat **Gerrit**: perubahan didorong ke cabang tujuan `refs/for/dev` (cabang pengembangan), bukan lewat mirror GitHub yang dipakai modul ini hanya untuk membaca.
- **Commit Policy**: commit atomik; pesan deskriptif memakai templat dengan footer; ajukan terhadap `dev` lalu tambahkan footer `Pick-to:` untuk cabang stabil; baris `[ChangeLog]` mengikuti QUIP-17.
- **Urutan footer**: `Fixes:`, `Task-number:`, dan `Pick-to:` lebih dulu, `Change-Id:` paling akhir.
- Ada **perjanjian kontributor**; perubahan kecil dapat dilampirkan sebagai patch pada laporan bug; diskusi umum di milis `development@qt-project.org`.

**Anatomi pesan commit Qt.** Bentuk nyata dari commit `4c61813534` (14.5.5), nama peninjau diganti:

```text
QtQuick: Provide RESET accessor for Rectangle.color

The default color is specified to be white, which is not the
default-constructed QColor. Provide a way to get the default color back
after customizing the color.

[ChangeLog][QtQuick] You can now reset the color of a Rectangle (for
example by assigning undefined to the property in QML).

Change-Id: I...
Reviewed-by: <nama peninjau>
```

Dan kerangka untuk perbaikan yang Anda tulis sendiri (angka dan cabang contoh):

```text
Rectangle: <ringkasan satu baris, bentuk perintah>

<Mengapa: apa yang salah, apa dampaknya, mengapa perbaikan ini benar.>

Fixes: QTBUG-nnnnn
Pick-to: 6.12 6.8
Change-Id: I...
```

**Bedah:** baris pertama meringkas **perubahan**, bukan masalah; badan pesan menjelaskan **alasan**; `[ChangeLog][Modul]` hanya untuk perubahan yang terlihat pengguna dan kelak muncul di catatan rilis; `Fixes:` mengaitkan commit dengan laporan bug (itulah yang dicari `git log --grep='QTBUG-'` di 14.5.5); `Change-Id:` dibuat otomatis oleh hook Gerrit **\[belum diuji lokal\]**.

**Laporan bug yang dapat ditindaklanjuti.** Daftar periksa:

1. **Cari dulu** apakah sudah ada laporan (`QTBUG-`), dan apakah `git log --grep` menunjukkan perbaikan di versi yang lebih baru (14.5.5).
2. **Judul spesifik**: komponen dan gejala.
3. **Lingkungan persis**: versi Qt sampai patch, sistem, platform, backend render, style. Skrip di bawah mengumpulkannya.
4. **Contoh minimal**: satu berkas QML yang dapat dijalankan dengan `qml`. Mulailah dari berkas `data/*.qml` tes upstream bila ada (14.5.7), lalu perkecil sampai bug hilang; yang terakhir Anda buang adalah petunjuknya.
5. **Langkah, hasil diharapkan, hasil aktual**, ditambah log kategori yang relevan atau `bt` (14.5.6).
6. **Isolasi**: apakah masih terjadi di rilis terbaru (`v6.12.1`), di style Basic, di backend lain?
7. **Analisis (opsional)**: rujukan `berkas:fungsi @tag` dan hipotesis Anda.

Skrip pengumpul lingkungan `info-lingkungan.sh`:

```bash
#!/usr/bin/env bash
# Pemakaian: ./info-lingkungan.sh contoh.qml
berkas="${1:-contoh.qml}"
echo "== Qt";        qmake6 -query QT_VERSION 2>/dev/null || echo "qmake6 tidak ditemukan"
echo "== Sistem";    ( . /etc/os-release && echo "$PRETTY_NAME" ); uname -srm
echo "== Platform";  echo "XDG_SESSION_TYPE=${XDG_SESSION_TYPE:-?}  QT_QPA_PLATFORM=${QT_QPA_PLATFORM:-(bawaan)}"
echo "== Backend render"; QSG_INFO=1 timeout 20 qml "$berkas" 2>&1 | grep -E 'qt\.(scenegraph|rhi)' | head -4
echo "== Style Controls"; echo "QT_QUICK_CONTROLS_STYLE=${QT_QUICK_CONTROLS_STYLE:-(tidak diset)}"
```

Hasil **\[uji, sandbox\]**:

```text
== Qt
6.4.2
== Sistem
Ubuntu 24.04.5 LTS
Linux 6.18.44-fc-v5705 x86_64
== Platform
XDG_SESSION_TYPE=?  QT_QPA_PLATFORM=offscreen
== Backend render
qt.scenegraph.general: Loading backend software
== Style Controls
QT_QUICK_CONTROLS_STYLE=(tidak diset)
```

Sebagai pembanding cepat, `qml --version` mencetak `Qml Runtime 6.4.2` **\[uji\]**.

Kerangka laporan:

```text
Judul: Rectangle: <gejala singkat> pada <kondisi>

Lingkungan: (tempel keluaran info-lingkungan.sh)

Contoh minimal (terlampir; jalankan dengan: qml contoh.qml):
  <kode>

Langkah: 1) ... 2) ...
Diharapkan: ...
Aktual: ...
Juga terjadi pada: Qt <versi terbaru>? <ya, tidak, belum dicoba>; style Basic? <...>
Analisis (opsional): <berkas:fungsi @tag> dan alasan Anda
```

**Memperbaiki sendiri (ringkas).** Urutannya sama dengan bekerja di proyek Anda sendiri: tulis tes yang **gagal** lebih dulu (gaya 14.5.7), baru perbaiki, lalu pastikan tes lulus; ubah sekecil mungkin; ikuti Commit Policy. Membangun dan menjalankan tes Qt sendiri (CMake pada repositori `qtdeclarative`) **\[belum diuji lokal\]**.

**Opsi lain:**

| Jalur | Cocok untuk | Catatan |
| --- | --- | --- |
| Laporan bug (`QTBUG`) | Perilaku yang menurut Anda salah dan dapat direproduksi | Wajib contoh minimal dan versi |
| Patch kecil yang dilampirkan pada laporan | Perbaikan sepele | Disebut di panduan kontribusi **\[dok\]** |
| Perubahan lewat Gerrit | Perbaikan dan fitur | Ikuti Commit Policy; perlu akun dan perjanjian kontributor |
| Milis `development@qt-project.org` | Diskusi desain sebelum fitur besar | Bukan tempat laporan bug |
| Forum komunitas | Pertanyaan pemakaian | Bukan jalur untuk bug yang sudah terbukti |

**Praktik terbaik:**

- Satu laporan untuk satu masalah; contoh minimal selalu menyertai.
- Sebut versi, platform, dan backend render; jalur kode berbeda antara software dan RHI (14.5.6).
- Periksa dokumentasi dulu: perilaku yang dinyatakan «tidak terdefinisi» (mis. urutan `Component.onCompleted`) bukan bug **\[dok\]**.
- Pesan commit menjelaskan **mengapa**; patch kecil, atomik, dengan tes.
- Tanggapi komentar peninjau dengan memperbarui perubahan yang sama, bukan membuka yang baru **\[belum diuji lokal\]**.
- Hormati lisensi: kontribusi kode tunduk pada ketentuan Qt (lihat `LICENSES`, 14.5.2).

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Laporan tanpa contoh minimal | Hanya mendeskripsikan, tidak membuktikan | Berkas QML mandiri yang dapat dijalankan |
| Melaporkan di versi lama tanpa memeriksa yang terbaru | Bug mungkin sudah diperbaiki | `git log --grep` dan uji di rilis terbaru (14.5.5) |
| Menyebut perilaku tak terdefinisi sebagai bug | Dokumentasi menyatakannya tak terdefinisi | Baca dokumentasi dulu (14.5.4) |
| Mencoba mengajukan perubahan lewat mirror GitHub | Jalur yang didokumentasikan adalah Gerrit | Ikuti panduan kontribusi |
| Pesan commit hanya «fix bug» | Tidak menjelaskan mengapa | Ikuti Commit Policy; jelaskan alasan dan dampak |
| Menulis `Change-Id` sendiri | Dibuat oleh hook Gerrit | Pasang hook dari Gerrit **\[belum diuji lokal\]** |

**Referensi:** [Qt Contribution Guidelines](https://wiki.qt.io/Qt-Contribution-Guidelines) · [Commit Policy](https://wiki.qt.io/Commit_Policy) · [Gerrit Introduction](https://wiki.qt.io/Gerrit_Introduction) · [Things To Look Out For In Reviews](https://wiki.qt.io/TTLOFIR) · [Qt Bug Tracker](https://bugreports.qt.io/)

---

### 14.5.9 Peta keputusan membaca source *(TAMBAHAN)*

*Peta yang baik menjawab «mulai dari mana?», bukan «apa saja yang ada?».*

**Apa dan mengapa.** Sembilan subbagian sebelumnya adalah alat; yang sering hilang adalah **urutan memakainya**. Peta di bawah merangkum, per jenis pertanyaan, titik awal, langkah berikutnya, alat pembuktian, dan subbagian tempat teknik itu dibahas. Gunakan sebagai daftar periksa saat Anda menatap perilaku Qt yang membingungkan dan belum tahu harus mulai dari mana.

**Peta keputusan:**

| Pertanyaan Anda | Mulai dari | Lanjut ke | Bukti dan alat | Lihat |
| --- | --- | --- | --- | --- |
| «Bagaimana perilaku X pada versi **saya**?» | Tentukan versi dan tag (`pacman -Q`) | Klon `--depth 1 --branch v<ver>` | `rg`, `git grep` pada tag itu | 14.5.0, 14.5.1 |
| «Di mana kelas atau tipe X?» | Nama QML: cari `QML_NAMED_ELEMENT(X)` | Header `_p.h`, lalu `.cpp` | `rg -n 'class .*\bX\b *:' src` | 14.5.1 |
| «Bagaimana X digambar?» | `X::updatePaintNode` | Pabrik konteks, node, material | `gdb` pada fungsi itu, lalu `bt` | 14.5.2, 14.5.6 |
| «Mengapa kontrol tampil atau bertingkah begini?» | `Button.qml` style dan kelas template | Urutan pemilihan style | `QT_LOGGING_RULES="qt.quick.controls.*=true"`, program penyelidik | 14.5.3 |
| «Mengapa modul atau plugin tidak ditemukan?» | `QML_IMPORT_TRACE=1`, `QT_DEBUG_PLUGINS=1` | `qqmlimport.cpp`, `qpluginloader.cpp` | `strace -f -e trace=openat` | 14.5.4, 14.5.6 |
| «Mengapa urutannya begini?» | Program QML kecil dan variasinya | Source tempat urutan ditentukan | `gdb` pada fungsi yang diekspor | 14.5.4 |
| «Dari mana peringatan ini?» | `QT_FATAL_WARNINGS=1` di bawah `gdb` | Tumpukan panggilan | `bt` | 14.5.6 |
| «Aman upgrade? Sejak kapan fitur ini ada?» | Header (`REVISION`), halaman What’s New | `git log -S`, `git tag --contains` | Kompilasi dengan `QT_DISABLE_DEPRECATED_BEFORE` | 14.5.5 |
| «Apa yang sebenarnya dijamin?» | Dokumentasi | Tes upstream | `qmltestrunner -input tst_...qml` | 14.5.7 |
| «Ini bug atau perilaku yang diharapkan?» | Dokumentasi dan tes | Contoh minimal, rilis terbaru | `info-lingkungan.sh`, laporan bug | 14.5.7, 14.5.8 |

**Cara memakainya.** Tiga langkah yang berlaku untuk semua baris:

1. **Nyatakan hipotesis** dalam satu kalimat sebelum membuka source («saya kira anak selesai lebih dulu daripada induk»).
2. **Uji dulu, baca kemudian**: program kecil yang memperlihatkan perilaku dalam hitungan menit; variasikan satu hal per percobaan.
3. **Buktikan, lalu catat**: log, `gdb`, atau tes yang mengonfirmasi mekanisme; tulis sebagai `berkas:fungsi @tag` beserta hasil keluarannya.

**Kapan berhenti membaca.** Berhenti bila (a) hipotesis sudah terbukti oleh keluaran, (b) dokumentasi menyatakan perilakunya tidak terdefinisi (maka Anda tidak boleh bergantung padanya), atau (c) jalur masuk ke kode yang tidak diekspor dan Anda belum punya simbol debug (kembali ke 14.5.6). Tanda Anda tersesat: membaca lebih dari setengah jam tanpa hipotesis yang bisa diuji, atau membaca kode yang tidak dilalui program kecil Anda.

**Praktik terbaik:**

- Cetak peta ini di sebelah layar; pilih **satu baris**, jangan lompat antarbaris.
- Simpan folder lab dan skrip uji per pertanyaan; pertanyaan yang sama kerap muncul lagi pada versi berikutnya.
- Ulangi bukti pada versi Qt baru sebelum menyatakan perilaku «masih sama».

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Membaca tanpa hipotesis | Belum ada pertanyaan yang bisa dijawab | Tulis satu kalimat dan satu uji kecil lebih dulu |
| Menyimpulkan dari satu versi | Detail berubah antarversi | Bandingkan dua tag (14.5.2) |
| Berhenti di «sudah baca kodenya» | Tanpa bukti yang dijalankan | Konfirmasi dengan log, `gdb`, atau tes |
| Menggantungkan aplikasi pada perilaku yang hanya teramati | Tidak ada janji dokumentasi atau tes | Periksa janji lebih dulu (14.5.5, 14.5.7) |

---

### Terminologi esensial

| Istilah | Arti singkat |
| --- | --- |
| Tag (git) | Penanda versi rilis di repositori (mis. `v6.4.2`); menentukan source yang cocok dengan Qt terpasang |
| Cabang `dev` | Cabang pengembangan Qt; selalu di depan versi rilis |
| Modul Qt (repositori) | Satu repositori git, mis. `qtbase`, `qtdeclarative` |
| Header publik | Header tanpa `_p`; ikut terpasang dan berada di bawah janji kompatibilitas |
| Header `_p.h` | Header privat; tidak berjanji apa pun, dapat berubah atau dihapus |
| Header `_p_p.h` | Header privat implementasi; berisi kelas `...Private` (d-pointer) |
| d-pointer | Pola menaruh data anggota di kelas privat agar tata letak kelas publik tak berubah (`Q_DECLARE_PRIVATE`, `Q_D`) |
| Template (Controls) | Kelas C++ perilaku kontrol di `QtQuick.Templates`, tanpa tampilan |
| Style (Controls) | Berkas QML yang memasang tampilan di atas template |
| Style cadangan (fallback) | Style bagi tipe yang tidak disediakan style utama; bawaannya Basic |
| `QML_NAMED_ELEMENT` | Makro yang mendaftarkan kelas C++ ke QML dengan nama tertentu |
| Revisi (`REVISION`, `Q_REVISION`, `QML_ADDED_IN_VERSION`) | Penanda versi pertama sebuah anggota API QML |
| Deprecation | API ditandai usang dengan pesan; dihilangkan dari header dengan `QT_DISABLE_DEPRECATED_BEFORE` atau `..._UP_TO` |
| Tes BIC | Tes yang membandingkan tata letak kelas dan tabel virtual antarrilis untuk menjaga kompatibilitas biner |
| Kategori log | Nama kelompok pesan log (`qt.quick.controls.style`) yang dinyalakan lewat `QT_LOGGING_RULES` |
| Pickaxe (`git log -S`) | Mencari commit yang menambah atau menghapus kemunculan sebuah teks |
| `git tag --contains` | Mendaftar tag yang memuat sebuah commit; cara mencari rilis pertama |
| Fungsi yang diekspor | Fungsi bernama di tabel simbol dinamis; dapat dipasangi breakpoint tanpa debug info |
| debuginfod | Layanan yang menyajikan simbol debug menurut build-id; `gdb` mengunduhnya lewat `DEBUGINFOD_URLS` |
| `QT_FATAL_WARNINGS` | Variabel lingkungan yang mengubah setiap peringatan Qt menjadi abort |
| LIFO | Masuk terakhir, keluar pertama; sifat daftar objek attached `Component` (14.5.4) |
| Perilaku teramati dan kontrak | Yang kebetulan terjadi pada satu versi, dibedakan dari yang dijanjikan dokumentasi atau dijaga tes |

### Latihan 15 menit (dari kurikulum)

**Tugas.** Pilih satu perilaku Qt yang membingungkan (misalnya urutan `Component.onCompleted`), telusuri implementasinya di `qtdeclarative`, dan tulis catatan dua halaman lengkap dengan potongan kode dan rujukan.

**Contoh jawaban (catatan penelusuran) untuk urutan `Component.onCompleted`:**

```markdown
# Urutan Component.onCompleted pada Qt 6.4.2

**Pertanyaan.** Dalam urutan apa handler `Component.onCompleted` berjalan pada pohon objek?

**Versi.** Qt 6.4.2 (Ubuntu 24.04), source `qtdeclarative` tag `v6.4.2`, backend software, platform offscreen.

**Hipotesis.** Anak selesai lebih dulu daripada induk (inisialisasi dari bawah ke atas).

**Uji.** `urutan/Urutan.qml` (akar, a dengan a.1 dan a.2, b dengan b.1) menghasilkan:
akar, b, b.1, a, a.2, a.1. Variasi: memindahkan `Component.onCompleted` ke akhir tidak mengubah hasil;
saudara x, akar, y, z menghasilkan akar, z, y, x.
**Hipotesis ditolak**: induk lebih dulu, lalu anak dari yang terakhir dideklarasikan ke yang pertama.

**Mekanisme (source).**
- `qqmlcomponentattached_p.h:insertIntoList @v6.4.2` (baris 40): sisip di kepala daftar.
- `qqmlcomponent.cpp:QQmlComponent::qmlAttachedProperties @v6.4.2` (baris 1142): membuat objek attached
  dan menyisipkannya.
- `qqmlobjectcreator.cpp:QQmlObjectCreator::finalize @v6.4.2` (baris 1361; loop 1447-1455): mengambil dari
  kepala dan memancarkan `completed()`. Jadi LIFO.
- `qqmlirbuilder.cpp @v6.4.2` (baris 1690-1694): tabel binding ditulis per kelompok (nilai termasuk objek
  anak, lalu sinyal, lalu properti attached). Jadi anak dibuat sebelum objek attached induk.

**Bukti.** `gdb` pada `QQmlComponent::qmlAttachedProperties`: alamat c1, c2, akar dalam urutan itu;
selesai: akar, c2, c1.

**Batas.** Dokumentasi menyatakan urutan tidak terdefinisi; pencarian `completed.*order` di `tests/auto/qml`
kosong. Jangan bergantung padanya.

**Belum diperiksa.** Perilaku pada 6.12 (struktur kode sama, uji belum dijalankan).
```

**Kebiasaan penelusuran yang lemah dan perbaikannya:**

| Kebiasaan lemah | Perbaikan |
| --- | --- |
| Rujukan hanya berupa nomor baris | `berkas:fungsi @tag`; nomor baris sebagai pelengkap |
| Kesimpulan tanpa keluaran | Sertakan keluaran uji, log, atau `bt` |
| Versi, platform, dan backend tidak disebut | Tulis tag, platform, dan backend render |
| Perilaku teramati ditulis seolah janji | Pisahkan «teramati» dari «dijanjikan» |
| Tidak mencatat yang belum diperiksa | Bagian «Belum diperiksa» di setiap catatan |

**Tantangan opsional:** ulangi penelusuran urutan `Component.onCompleted` pada tag `v6.12.1`. Jalankan `Urutan.qml` dan berkas perintah `gdb` pada Qt 6.12, bandingkan hasilnya dengan catatan di atas, dan perbarui bagian «Belum diperiksa».

### Cek pemahaman, dengan jawaban

1. **Mengapa tes di repositori Qt berguna sebagai dokumentasi?** Karena tes dijalankan pada setiap perubahan, sehingga tidak bisa diam-diam tertinggal dari kode. Nama fungsi tes menjadi daftar perilaku; berkas `data/*.qml` menjadi contoh minimal; dan tes bisa menuliskan hal yang tak ada di dokumen, seperti urutan sinyal `Button` (`pressedChanged`, `downChanged`, `pressed`, ...). Tes juga dapat dijalankan terhadap Qt Anda: `tst_button.qml` menghasilkan 19 lulus dan 1 gagal pada 6.4.2 **\[uji\]**. Batasnya: tes tidak menjelaskan **mengapa**, ikut memeriksa detail internal, dan ketiadaan tes berarti sebuah perilaku belum tentu dijamin.
2. **Mengapa harus membaca tag yang sama dengan Qt terpasang, dan mengapa `rg -n 'class QQuickRectangle' src/quick` gagal menemukan deklarasinya?** Fungsi yang sama bergeser dari baris 526 (63 baris) ke baris 774 (92 baris) antara 6.4.2 dan 6.12.1, folder berganti nama, dan cabang `dev` selalu di depan **\[uji\]**. Pola longgar cocok dengan `QQuickRectanglePrivate`, deklarasi maju, dan `friend`; pola `class .*\bQQuickRectangle\b *:` menemukan deklarasi sebenarnya (`qquickrectangle_p.h:128`).
3. **Mengapa `Button` dikatakan dua lapis, dan apa isi tiap lapis?** Template C++ (`QQuickButton` dan induknya) menyimpan perilaku: `down`, `pressed`, `checked`, klik, fokus, aktivasi tombol lewat petunjuk tema platform. Style QML (`Button.qml`) memasang `background` dan `contentItem`. `T.Button` tanpa style berperilaku penuh tetapi `background` dan `contentItem`-nya `null` dan ukuran implisitnya 0 kali 0 **\[uji\]**.
4. **Mengapa Anda melihat style Fusion di Linux padahal tidak mengatur apa pun?** Bawaan platform dibaca terakhir di `qquickstyle.cpp`: macOS memakai `macOS`, Windows `Windows`, Android `Material`, Linux `Fusion`, selainnya `Basic` **\[src, uji\]**. Ubah lewat `QQuickStyle::setStyle`, argumen `-style`, `QT_QUICK_CONTROLS_STYLE`, atau `qtquickcontrols2.conf`.
5. **Apakah aman mengandalkan urutan `Component.onCompleted` yang Anda amati?** Tidak. Dokumentasi menyatakannya tidak terdefinisi **\[dok\]**, tes upstream tidak mengujinya, dan mekanismenya (daftar LIFO ditambah urutan kelompok binding) adalah detail implementasi **\[src\]**. Satu titik inisialisasi di akar, sinyal, atau binding lebih aman.
6. **Bagaimana mengetahui sejak versi berapa sebuah properti ada?** Lihat `QML_ADDED_IN_VERSION` atau `REVISION` di header, tanda «since» di dokumentasi, lalu pastikan dengan riwayat: `git log -S'teks'` menemukan commit pertama, `git tag --contains` menemukan rilis pertama. Contoh: `Gradient.orientation` dari commit `9506f274fa`, `REVISION(2, 12)`, Qt 5.12 **\[uji\]**.
7. **Bagaimana menyiapkan upgrade Qt dengan makro deprecation?** Bangun dengan `QT_DISABLE_DEPRECATED_BEFORE` bernilai versi tujuan (atau `QT_DISABLE_DEPRECATED_UP_TO` pada Qt baru). API usang yang dihilangkan menjadi galat kompilasi (contoh `QQmlEngine::importPlugin` pada 6.4), yang harus Anda perbaiki sebelum upgrade; lalu jalankan tes **\[uji\]**.
8. **Kapan `gdb` tanpa simbol cukup, dan kapan perlu debuginfod?** Cukup bila fungsi yang dituju diekspor dan Anda hanya butuh urutan panggilan (`bt` dengan nama fungsi). Perlu simbol bila Anda ingin berkas dan baris, argumen, variabel lokal, atau frame yang tampil sebagai `???`. Di Arch, `DEBUGINFOD_URLS` biasanya sudah terisi **\[dok\]**.

### Jembatan ke modul berikutnya

- **14.6:** menambah fitur pada proyek asing. Teknik yang baru Anda pelajari (peta repositori, `rg`, tes sebagai dokumentasi, log, dan `gdb`) dipakai pada kode orang lain yang tidak punya dokumentasi, ditambah disiplin «ubah sekecil mungkin dan buktikan».
- **14.7:** peta keputusan modul Qt. Pertanyaan «modul mana untuk kebutuhan apa?» dijawab dengan peta repositori di 14.5.1 sebagai dasarnya.

### Catatan versi

| Hal | Keterangan | Sumber |
| --- | --- | --- |
| Folder `quickcontrols2`, `quicktemplates2` | Menjadi `quickcontrols`, `quicktemplates` pada 6.12.1; style baru `fluentwinui3` dan `native` | **\[uji, src\]** |
| Style bawaan di Linux | `Fusion` pada 6.4.2 dan 6.12.1 | **\[uji, src\]** |
| `QT_DISABLE_DEPRECATED_BEFORE` | Satu-satunya pada 6.4.2; 6.12.1 memakai `QT_DISABLE_DEPRECATED_UP_TO` dan menerima nama lama sebagai alias | **\[src\]** |
| `AbstractButton.click()` | Tidak ada di 6.4.2; `Q_REVISION(6, 8)` di 6.12.1 | **\[uji, src\]** |
| `Rectangle.color` dapat di-reset | Tidak ada di 6.4.2; ada sejak tag `v6.12.0-beta1` | **\[src, uji\]** |
| Radius per sudut (`topLeftRadius`, dst.) | `REVISION(6, 7)` pada 6.12.1 | **\[src\]** |
| Makro ekspor `QQuickRectangle` | `Q_QUICK_PRIVATE_EXPORT` (6.4.2) menjadi `Q_QUICK_EXPORT` (6.12.1) | **\[src\]** |
| Urutan `Component.onCompleted` | Tidak terdefinisi menurut dokumentasi; perilaku diuji pada 6.4.2; struktur kode 6.12.1 sama, uji belum dijalankan | **\[uji, src, dok\]** |
| `dist/changes-*` | Berhenti di `changes-6.0.0` pada 6.4.2 dan 6.12.1 | **\[uji\]** |
| Dukungan versi | Qt 6.4 di luar dukungan standar; 6.12 sampai 30 September 2031 | **\[dok\]** |
| Sesi `gdb` dengan debuginfod Arch | Tidak dapat dijangkau dari sandbox | **\[belum diuji lokal\]** |
| Seluruh uji | Qt 6.4.2, Ubuntu 24.04, offscreen dan software; `tst_button.qml` upstream: 19 lulus, 1 gagal | **\[uji\]** |

### Referensi utama modul

[Qt Releases](https://doc.qt.io/qt-6/qt-releases.html) · [What’s New in Qt 6.12](https://doc.qt.io/qt-6/whatsnew612.html) · [New Classes and Functions in Qt 6.12](https://doc.qt.io/qt-6/newclasses612.html) · [Component QML Type](https://doc.qt.io/qt-6/qml-qtqml-component.html) · [QML Import Statements](https://doc.qt.io/qt-6/qtqml-syntax-imports.html) · [QLoggingCategory](https://doc.qt.io/qt-6/qloggingcategory.html) · [Customizing Qt Quick Controls](https://doc.qt.io/qt-6/qtquickcontrols-customize.html) · [Qt Test Overview](https://doc.qt.io/qt-6/qtest-overview.html) · [Qt Quick Test](https://doc.qt.io/qt-6/qtquicktest-index.html) · [Qt Contribution Guidelines](https://wiki.qt.io/Qt-Contribution-Guidelines) · [Commit Policy](https://wiki.qt.io/Commit_Policy) · [Debuginfod (Arch Wiki)](https://wiki.archlinux.org/title/Debuginfod)

---

*Anda kini dapat membuka kotak hitam Qt: menemukan kodenya, membuktikan perilakunya, dan tahu apa yang boleh Anda andalkan. Terus berevolusi.*

## Modul 14.6 — Menambah Fitur pada Proyek Asing

**Cara verifikasi modul ini.** Saya membuat «proyek asing» bernama `Catatan` di repositori git terpisah, seolah ditulis orang lain: aplikasi Qt Quick kecil dengan model C++ (`NoteModel`, ber-`QML_ELEMENT`), komponen `NoteCard`, singleton `Theme`, dan satu berkas tes Qt Quick Test. Pada proyek itu saya menjalankan seluruh metodologi kurikulum untuk fitur nyata «opsi tema gelap lewat `--gelap`»: membangun dan menjalankan, memetakan, menelusuri impor, mencari titik ekstensi, menjalankan `Main.qml` **asli** secara terisolasi dengan model tiruan, menulis tes lebih dulu (merah), menerapkan patch (hijau), memeriksa lint dan format, lalu mengemas dengan `git format-patch` dan menerapkannya ke klon bersih dengan `git am`. Sebagai pembanding dunia nyata, saya memetakan Quickshell (mirror `quickshell-mirror/quickshell`, cabang `0.2`, versi 0.2.1) tanpa membangunnya. Semua pada Qt 6.4.2, Ubuntu 24.04, `QT_QPA_PLATFORM=offscreen`, `QT_QUICK_BACKEND=software`. Label sama: **\[uji\]**, **\[dok\]**, **\[belum diuji lokal\]**, dan **\[src\]** untuk fakta yang saya baca langsung dari berkas source tanpa menjalankannya.

### Daftar isi modul

1. **14.6.0** Lab: proyek asing `Catatan`, perkakas, baseline *(TAMBAHAN)*
2. **14.6.1** Menjalankan dan mereproduksi
3. **14.6.2** Memetakan arsitektur
4. **14.6.3** Menelusuri dengan log dan `QML_IMPORT_TRACE`
5. **14.6.4** Menemukan titik ekstensi
6. **14.6.5** Contoh minimal terisolasi
7. **14.6.6** Patch kecil dan terfokus
8. **14.6.7** Tes untuk fitur baru
9. **14.6.8** Dokumentasi dan review
10. **14.6.9** Studi kasus nyata: memetakan Quickshell *(TAMBAHAN)*
11. **Penutup**: terminologi, latihan, cek pemahaman, jembatan, catatan versi, referensi

### Audit singkat sebelum memulai

| # | Lokasi | Temuan | Tindakan |
| --- | --- | --- | --- |
| 1 | Sumber kurikulum | Bagian yang saya baca adalah entri Edisi Revisi «Modul 14.6 — Metodologi menambah fitur pada proyek orang lain (baru)»: delapan butir, contoh minimal, templat catatan investigasi, kesalahan umum, latihan, dan cek pemahaman. Saya menambahkan semua janji kepada 14.6 dari modul 14.1 sampai 14.5 di dokumen ini. README.md terbaru tidak terlampir di percakapan ini (sama seperti 14.5) | Lingkup mengikuti delapan butir itu. Bila teks 14.6 Anda berbeda, kirim bagiannya dan saya selaraskan |
| 2 | Contoh minimal, `grep -rn` untuk `ApplicationWindow` atau `Window {`, dipotong `head` | `grep -r` menelusuri semua folder termasuk `build/`: pada proyek lab hasilnya ganda, salinan hasil build `./build/Catatan/qml/Main.qml:5` di samping `./qml/Main.qml:5` **\[uji\]**; `head` juga memotong hasil (14.5.1) | `rg` dengan glob `*.qml` dan path `.` mengikuti `.gitignore` dan hanya menemukan `./qml/Main.qml:5` **\[uji\]**; atau `git grep` (hanya berkas terlacak) |
| 3 | Contoh minimal, `QML_IMPORT_TRACE=1 ./build/app` dipotong `head -30` | `./build/app` hanya contoh nama biner (di lab: `./build/catatan`). Pipa ke `head -30` menghentikan aplikasi dengan SIGPIPE (kode keluar 141) setelah 30 baris, sebelum kode yang Anda selidiki sempat berjalan; jejak penuh di lab 85 baris **\[uji\]** | Arahkan keluaran ke berkas dengan `timeout` (14.6.3) |
| 4 | Semua perintah `rg` | Pada skrip, pipa, atau CI tanpa TTY, `rg pola` **tanpa path** membaca stdin dan tidak mencari di folder: keluarannya kosong **\[uji\]** | Selalu beri path (`.`) pada perintah yang akan dipakai di skrip |
| 5 | Contoh minimal, `git log --oneline --follow -- qml/Main.qml` | Baik: menunjukkan kapan titik masuk berubah; di lab, dua commit setelah patch **\[uji\]** | Dipertahankan; tambahkan `git log -p -n 3` untuk melihat isinya |
| 6 | Latihan, «patch yang rapi» | «Rapi» tidak didefinisikan | Didefinisikan di 14.6.6 dan 14.6.8: kecil, atomik, peringatan lint tidak bertambah, format mengikuti gaya setempat, bisa diterapkan bersih lewat `git am`, tes lama dan baru hijau **\[uji\]** |
| 7 | Daftar isi, urutan butir 6 dan 7 | «Patch» tertulis sebelum «Tes», padahal urutan kerja yang disarankan adalah tes lebih dulu | Susunan modul tetap mengikuti kurikulum; praktiknya tes ditulis merah dulu, baru patch (14.6.7) |
| 8 | Cek pemahaman «mengapa contoh minimal terisolasi lebih cepat?» | Jawabannya sebaiknya berangka | Di Penutup: `Main.qml` asli terisolasi berjalan dalam 0,07 sampai 0,08 detik, bangun ulang aplikasi 2,4 sampai 4,0 detik **\[uji\]** |

### Pembaruan daftar kurikulum Modul 14.6 (TAMBAHAN)

```text
14.6.0 Lab: proyek asing Catatan, perkakas, baseline (baru) · 14.6.1 Menjalankan dan mereproduksi · 14.6.2 Memetakan arsitektur (titik masuk main.cpp dan Main.qml) · 14.6.3 Menelusuri dengan log dan QML_IMPORT_TRACE · 14.6.4 Menemukan titik ekstensi (dari yang paling tidak invasif) · 14.6.5 Contoh minimal terisolasi (qml runner, model tiruan) · 14.6.6 Patch kecil dan terfokus · 14.6.7 Tes untuk fitur baru (merah, lalu hijau) · 14.6.8 Dokumentasi dan review (catatan investigasi, pesan commit, format-patch) · 14.6.9 Studi kasus nyata: memetakan Quickshell (baru)
```

### Deskripsi konkret dan peran dalam kurikulum

Modul ini mengajarkan alur kerja sistematis untuk memahami proyek QML dan Qt yang tidak Anda tulis, lalu menambahkan fitur tanpa merusaknya. Ia menyatukan modul-modul sebelumnya: 14.1 (`QML_EXTENDED` dan `QML_FOREIGN` sebagai alat «operasi sekecil mungkin»), 14.2 (item kustom ditambahkan dengan perubahan minimal), 14.3 (mengenali jalur ekstensi yang sudah ada sebelum menambah mekanisme baru), 14.4 (membaca snapshot API dan titik ekstensi pustaka UI), dan 14.5 (membaca source dan membuktikan). Keluarannya bukan hanya fitur yang berjalan, melainkan **perubahan yang bisa diterima pemilik proyek**.

### Konsep kunci dan filosofi

Jangan mulai dari mengubah kode. Mulailah dari **memahami, menjalankan, dan memetakan**, lalu cari **titik ekstensi** yang membuat fitur dapat ditambah dengan perubahan sekecil mungkin. Alurnya:

```text
 FITUR YANG DIMINTA   («tambahkan opsi tema gelap»)
      |
      v
 1 JALANKAN           bangun, jalankan, tes lama hijau             -> baseline yang dipercaya
 2 PETAKAN            titik masuk, modul, siapa memakai apa        -> peta
 3 TELUSURI           log, QML_IMPORT_TRACE                         -> alur nyata
 4 CARI TITIK EKSTENSI  dari yang paling tidak invasif              -> rencana
 5 ISOLASI            contoh minimal dengan tiruan                  -> putaran kerja cepat
 6 TES DULU, LALU PATCH merah -> hijau                              -> perubahan terbukti   (14.6.7, 14.6.6)
 7 DOKUMENTASI, REVIEW  catatan, pesan commit, patch bersih         -> bisa diterima        (14.6.8)
```

Tiga janji kepada pemilik proyek: **jangan merusak yang ada** (tes lama tetap hijau), **jangan menambah beban** (peringatan lint tidak bertambah, format mengikuti gaya setempat, tanpa perubahan di luar tujuan), dan **jangan menyisakan teka-teki** (catatan investigasi, tes, dan pesan commit yang menjelaskan **mengapa**). Prinsip *batas yang jelas, pemeriksaan otomatis, dan tidak ada keadaan tersembunyi* dari modul sebelumnya tetap berlaku: di proyek asing, «pemeriksaan otomatis» adalah tes dan lint yang sudah ada.

### Hubungan dengan modul lain

| Arah | Modul | Hubungan |
| --- | --- | --- |
| Prasyarat | 14.1 | `QML_EXTENDED`, `QML_FOREIGN`, dan alur keputusan: alat untuk menambah kemampuan tanpa mengubah kode orang lain |
| Prasyarat | 14.2, 14.4 | Item kustom dan pustaka UI yang ditambahkan dengan perubahan minimal; membaca snapshot API |
| Prasyarat | 14.3 | Plugin, modul, dan jalur impor: mengenali yang sudah ada sebelum menambah yang baru |
| Prasyarat | 14.5 | Teknik membaca, membuktikan, dan melaporkan; tes sebagai dokumentasi |
| Pendukung | 12.1, 12.3 | Debugging QML dan Qt Quick Test |
| Pendukung | 13.4 | Git, commit, dan rilis |
| Penerus | 14.7 | Peta keputusan modul Qt: mengambil keputusan setelah Anda mengenal cara proyek nyata disusun |

---

### 14.6.0 Lab: proyek asing Catatan, perkakas, baseline *(TAMBAHAN)*

*Proyek asing yang Anda karang sendiri adalah satu-satunya yang dapat diperiksa sampai ke dasar.*

**Apa dan mengapa.** Metodologi menambah fitur hanya bisa dilatih pada kode yang bukan milik Anda. Agar setiap langkah **dapat dibuktikan**, saya membuat satu proyek kecil dan memperlakukannya seolah ditulis orang lain: ia punya repositori git sendiri, tes sendiri, dan titik masuk sendiri. Setiap subbagian berikutnya memakainya; 14.6.9 lalu menerapkan cara memetakan yang sama pada proyek nyata (Quickshell).

```text
proyek-asing/
+-- catatan/                    repositori git «asing»; baseline = commit «Rilis awal Catatan»
|   +-- CMakeLists.txt (20)  main.cpp (13)  .gitignore (1)
|   +-- src/notemodel.h (30)  src/notemodel.cpp (42)       model C++ ber-QML_ELEMENT
|   +-- qml/Main.qml (28)  NoteCard.qml (42)  Theme.qml (10)
|   '-- tests/tst_notecard.qml (28)  tests/Catatan/qmldir (3)
'-- isolasi/                    ruang kerja kita, DI LUAR repositori (14.6.5)
    '-- Catatan/qmldir  Catatan/NoteModel.qml  jalankan.qml
```

Sembilan berkas terlacak, total 217 baris **\[uji\]**. Berkasnya, lengkap supaya Anda dapat membangunnya sendiri:

`CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.21)
project(catatan LANGUAGES CXX)

find_package(Qt6 REQUIRED COMPONENTS Quick)
qt_standard_project_setup()
set(CMAKE_CXX_STANDARD 17)

set_source_files_properties(qml/Theme.qml PROPERTIES QT_QML_SINGLETON_TYPE TRUE)

qt_add_executable(catatan main.cpp)

qt_add_qml_module(catatan
    URI Catatan
    VERSION 1.0
    QML_FILES qml/Main.qml qml/NoteCard.qml qml/Theme.qml
    SOURCES src/notemodel.h src/notemodel.cpp
)

target_include_directories(catatan PRIVATE src)
target_link_libraries(catatan PRIVATE Qt6::Quick)
```

`main.cpp`:

```cpp
#include <QGuiApplication>
#include <QQmlApplicationEngine>
#include <QUrl>

int main(int argc, char *argv[])
{
    QGuiApplication app(argc, argv);
    QQmlApplicationEngine engine;
    QObject::connect(&engine, &QQmlApplicationEngine::objectCreationFailed,
                     &app, []() { QCoreApplication::exit(-1); }, Qt::QueuedConnection);
    engine.load(QUrl(QStringLiteral("qrc:/Catatan/qml/Main.qml")));
    return app.exec();
}
```

`src/notemodel.h` dan `src/notemodel.cpp`:

```cpp
#pragma once

#include <QAbstractListModel>
#include <QList>
#include <QtQml/qqmlregistration.h>

class NoteModel : public QAbstractListModel
{
    Q_OBJECT
    QML_ELEMENT

public:
    enum Roles { TitleRole = Qt::UserRole + 1, BodyRole, DoneRole };

    explicit NoteModel(QObject *parent = nullptr);

    int rowCount(const QModelIndex &parent = QModelIndex()) const override;
    QVariant data(const QModelIndex &index, int role) const override;
    QHash<int, QByteArray> roleNames() const override;

    Q_INVOKABLE void toggleDone(int row);

private:
    struct Note {
        QString title;
        QString body;
        bool done;
    };
    QList<Note> m_notes;
};
```

```cpp
#include "notemodel.h"

NoteModel::NoteModel(QObject *parent)
    : QAbstractListModel(parent)
{
    m_notes = {
        { QStringLiteral("Belanja"),  QStringLiteral("Beli kopi dan roti"),          false },
        { QStringLiteral("Laporan"),  QStringLiteral("Selesaikan laporan mingguan"), true },
        { QStringLiteral("Olahraga"), QStringLiteral("Lari pagi 30 menit"),          false },
    };
}

int NoteModel::rowCount(const QModelIndex &parent) const
{
    return parent.isValid() ? 0 : int(m_notes.size());
}

QVariant NoteModel::data(const QModelIndex &index, int role) const
{
    if (!index.isValid() || index.row() < 0 || index.row() >= m_notes.size())
        return {};
    const Note &n = m_notes.at(index.row());
    switch (role) {
    case TitleRole: return n.title;
    case BodyRole:  return n.body;
    case DoneRole:  return n.done;
    }
    return {};
}

QHash<int, QByteArray> NoteModel::roleNames() const
{
    return { { TitleRole, "title" }, { BodyRole, "body" }, { DoneRole, "done" } };
}

void NoteModel::toggleDone(int row)
{
    if (row < 0 || row >= m_notes.size())
        return;
    m_notes[row].done = !m_notes[row].done;
    emit dataChanged(index(row), index(row), { DoneRole });
}
```

`qml/Theme.qml`, `qml/NoteCard.qml`, `qml/Main.qml`:

```qml
pragma Singleton
import QtQuick

QtObject {
    readonly property color latar: "#fafafa"
    readonly property color kartu: "#ffffff"
    readonly property color teks: "#1f2937"
    readonly property color aksen: "#2563eb"
    readonly property int jarak: 12
}
```

```qml
import QtQuick
import Catatan

Rectangle {
    id: root

    property string judul
    property string isi
    property bool selesai: false
    signal diklik()

    implicitWidth: 320
    implicitHeight: kolom.implicitHeight + 2 * Theme.jarak
    radius: 8
    color: Theme.kartu
    border.width: 2
    border.color: selesai ? Theme.aksen : "transparent"

    Column {
        id: kolom
        anchors.fill: parent
        anchors.margins: Theme.jarak
        spacing: 4

        Text {
            text: root.judul
            font.bold: true
            color: Theme.teks
        }
        Text {
            width: parent.width
            text: root.isi
            wrapMode: Text.Wrap
            color: Theme.teks
        }
    }

    MouseArea {
        anchors.fill: parent
        onClicked: root.diklik()
    }
}
```

```qml
import QtQuick
import QtQuick.Window
import Catatan

Window {
    id: jendela
    width: 360
    height: 480
    visible: true
    title: "Catatan"
    color: Theme.latar

    NoteModel { id: catatan }

    ListView {
        anchors.fill: parent
        anchors.margins: Theme.jarak
        spacing: Theme.jarak
        model: catatan
        delegate: NoteCard {
            width: ListView.view.width
            judul: model.title
            isi: model.body
            selesai: model.done
            onDiklik: catatan.toggleDone(index)
        }
    }
}
```

`tests/tst_notecard.qml` dan `tests/Catatan/qmldir`:

```qml
import QtQuick
import QtTest
import Catatan

TestCase {
    id: testCase
    name: "NoteCard"
    when: windowShown
    width: 360; height: 200; visible: true

    Component { id: kartu; NoteCard { judul: "Judul"; isi: "Isi catatan"; width: 300 } }
    Component { id: spyKomponen; SignalSpy {} }

    function test_ukuran_implisit() {
        var k = createTemporaryObject(kartu, testCase)
        verify(k.implicitHeight > 0)
    }
    function test_warna_kartu_mengikuti_tema() {
        var k = createTemporaryObject(kartu, testCase)
        compare(k.color, Theme.kartu)
    }
    function test_klik_memancarkan_sinyal() {
        var k = createTemporaryObject(kartu, testCase)
        var spy = createTemporaryObject(spyKomponen, testCase, { target: k, signalName: "diklik" })
        mouseClick(k)
        compare(spy.count, 1)
    }
}
```

```text
module Catatan
singleton Theme 1.0 ../../qml/Theme.qml
NoteCard 1.0 ../../qml/NoteCard.qml
```

**Bedah yang penting bagi pembaca proyek asing:**

- `qt_add_qml_module(catatan URI Catatan ...)` pada **executable** menanamkan modul ke dalam biner (resource `qrc:/Catatan/...`). Karena itu `main.cpp` memuat `qrc:/Catatan/qml/Main.qml`, dan `qmltestrunner` tidak dapat mengimpor `Catatan` dari biner. `tests/Catatan/qmldir` menutup celah itu: ia memetakan tipe yang diuji ke berkas QML **di disk**.
- `set_source_files_properties(... QT_QML_SINGLETON_TYPE TRUE)` harus ditulis **sebelum** `qt_add_qml_module`, dan berpasangan dengan `pragma Singleton` di `Theme.qml`.
- `QML_ELEMENT` di `notemodel.h` membuat `NoteModel` dapat dipakai di QML tanpa registrasi manual; berkas registrasi dibuat saat build (`catatan_qmltyperegistrations.cpp`).
- `QQmlApplicationEngine::objectCreationFailed` membuat aplikasi keluar dengan kode -1 bila `Main.qml` gagal dimuat, alih-alih menggantung tanpa jendela.

**Membangun dan membuat baseline \[uji, Qt 6.4.2\]:**

```bash
cd proyek-asing/catatan
git init && git add -A && git commit -m 'Rilis awal Catatan (proyek asing)'
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software timeout 5 ./build/catatan ; echo "exit=$?"
qmltestrunner -import tests -input tests/tst_notecard.qml
```

Hasil: 25 langkah build selesai; aplikasi keluar dengan `exit=124`, artinya **masih berjalan** saat `timeout` menghentikannya, tanpa galat atau peringatan; tes menghasilkan `Totals: 5 passed, 0 failed` (tiga fungsi tes ditambah `initTestCase` dan `cleanupTestCase`). Inilah **baseline yang dipercaya**: semua perubahan berikutnya diukur terhadapnya.

**Dua tersandung nyata saat menyiapkan lab** (dan pelajarannya untuk proyek asing mana pun):

- Build pertama gagal: `fatal error: notemodel.h: No such file or directory`, dari berkas yang **dibuat** build (`catatan_qmltyperegistrations.cpp`) yang menyertakan header apa adanya. Solusinya `target_include_directories(catatan PRIVATE src)` **\[uji\]**. Galat di berkas buatan sering menunjuk celah di CMake, bukan di kode Anda.
- `git add -A` sempat menyeret folder `build/` ke commit baseline. Saya memperbaikinya dengan `.gitignore` berisi `build/` dan `git rm -r --cached build`. Baseline yang kotor merusak `git diff` dan `git format-patch` berikutnya; periksa `git ls-files` sebelum mengomit **\[uji\]**.

**Perkakas:**

| Alat | Fungsi di modul ini |
| --- | --- |
| `cmake`, `ninja` | Membangun proyek |
| `qml` | Menjalankan QML terisolasi (14.6.5) dan membaca argumen |
| `qmltestrunner` | Menjalankan tes yang sudah ada dan yang baru (14.6.7) |
| `qmllint`, `qmlformat` | Pemeriksaan sebelum review (14.6.8) |
| `rg`, `git` | Memetakan dan membaca riwayat; membuat patch (14.6.2, 14.6.8) |
| `gdb` | Bila perlu masuk lebih dalam (14.5.6) |

**Opsi lain untuk bahan latihan:**

| Bahan | Kelebihan | Kekurangan | Kapan |
| --- | --- | --- | --- |
| Proyek buatan sendiri (ini) | Terkendali; tiap langkah bisa dibuktikan | Kurang realistis | Melatih alur, dan di modul ini |
| Contoh resmi Qt (`examples/`) | Kecil dan terdokumentasi | Terlalu rapi dibanding proyek nyata | Latihan membaca |
| Proyek sumber terbuka kecil (saran kurikulum) | Realistis | Perlu waktu memahami; belum tentu mudah dibangun | Latihan akhir |
| Proyek besar nyata (Quickshell) | Paling realistis | Dipetakan dulu, jarang langsung diubah | 14.6.9 |

**Praktik terbaik:**

- Buat **baseline git** sebelum menyentuh apa pun, dan pastikan `git ls-files` hanya berisi source.
- Kerjakan fitur di **cabang** terpisah; jangan mengubah baseline.
- Catat versi Qt, platform, dan cara menjalankan tes **sebelum** mengubah kode.
- Jalankan aplikasi GUI selalu dengan `timeout` dan platform `offscreen` di lingkungan tanpa layar.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| `notemodel.h: No such file or directory` pada berkas buatan build | Jalur include tidak mencakup folder header | `target_include_directories(... src)` **\[uji\]** |
| `git diff` dan patch penuh berkas `build/` | `build/` ikut terlacak | `.gitignore` dan `git rm -r --cached build` **\[uji\]** |
| `qmltestrunner` tidak menemukan modul `Catatan` | Modul tertanam di biner | `qmldir` di disk yang memetakan berkas QML **\[uji\]** |
| Aplikasi tidak pernah berhenti di skrip | Aplikasi GUI memang berjalan terus | `timeout`; kode `124` berarti «hidup» |

**Referensi:** [qt\_add\_qml\_module](https://doc.qt.io/qt-6/qt-add-qml-module.html) · [Qt Quick Test](https://doc.qt.io/qt-6/qtquicktest-index.html)

---

### 14.6.1 Menjalankan dan mereproduksi

*Sebelum mengubah apa pun, buktikan bahwa Anda dapat mengamati keadaan sebelum perubahan.*

**Apa dan mengapa.** Butir pertama kurikulum punya dua tujuan: **baseline yang dipercaya** (apa yang berjalan, apa yang lulus, apa yang sudah bermasalah) dan **reproduksi kebutuhan** (bukti bahwa fitur memang belum ada, ditambah definisi tegas kapan ia dianggap ada). Tanpa keduanya Anda tidak dapat membedakan «saya merusaknya» dari «sudah rusak sejak awal», dan tidak tahu kapan harus berhenti.

**Konsep dan filosofi.** Teknisi tidak membongkar mesin sebelum menghidupkannya. Tiga pertanyaan yang harus terjawab dengan keluaran nyata: **bisakah saya membangunnya? bisakah saya menjalankannya? apa kata tes yang sudah ada?** Jawabannya dicatat sebagai baseline. Satu pertanyaan lagi, yang dijawab **sebelum** menulis kode: **bagaimana saya tahu fitur ini selesai?**

**Langkah dan hasil uji** (semuanya pada proyek lab 14.6.0, **\[uji\]**):

**Langkah 1 — baca dokumen proyek** (`README`, `BUILD`, `CONTRIBUTING`) lebih dulu. Lab tidak punya; proyek nyata biasanya punya (14.6.9 membacanya di Quickshell).

**Langkah 2 — bangun** di lingkungan Anda: berhasil setelah satu perbaikan jalur include (14.6.0).

**Langkah 3 — jalankan** dengan pagar waktu dan platform tanpa layar:

```bash
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software timeout 5 ./build/catatan ; echo "exit=$?"
```

Hasil: `exit=124`, yaitu aplikasi **hidup** sampai dihentikan `timeout`, tanpa galat atau peringatan. Kode keluar bermakna: `124` berarti hidup; `255` (dari `exit(-1)`) berarti `Main.qml` gagal dimuat karena kait `objectCreationFailed` di `main.cpp` **\[src\]**.

**Langkah 4 — jalankan tes yang sudah ada**: `qmltestrunner -import tests -input tests/tst_notecard.qml` menghasilkan `Totals: 5 passed, 0 failed`.

**Langkah 5 — catat pembanding lain** yang akan dipakai sesudahnya: jumlah peringatan `qmllint` dan status `qmlformat` (14.6.8).

**Langkah 6 — reproduksi kebutuhan**: buktikan bahwa `--gelap` memang belum didukung:

```bash
rg -n 'arguments|gelap' qml src main.cpp
timeout 5 ./build/catatan --gelap ; echo "exit=$?"
```

Hasil: `rg` tidak menemukan apa pun (tidak ada kode yang membaca argumen), dan aplikasi tetap hidup (`exit=124`); Qt tidak menolak argumen yang tak dikenal, jadi `--gelap` **diabaikan diam-diam**. Pada 14.6.5, `Main.qml` asli dijalankan terisolasi dengan `-- --gelap` dan warna jendelanya tetap `#fafafa` sebelum patch **\[uji\]**.

**Langkah 7 — tulis definisi selesai** (kriteria penerimaan) sebelum mengubah kode:

- Dengan `--gelap`: `Theme.latar` menjadi `#111827`, kartu `#1f2937`, teks `#f9fafb`; warna aksen tetap.
- Tanpa argumen: tampilan sama persis dengan sekarang.
- Semua tes lama tetap hijau; tes baru untuk fitur ini ada dan hijau.
- Peringatan `qmllint` tidak bertambah; format mengikuti gaya berkas sekitarnya.
- Perubahan kecil dan bisa diterapkan bersih lewat `git am`.

**Catatan baseline** (isi nyata dari lab; simpan di catatan investigasi, 14.6.8):

```text
BASELINE (sebelum perubahan apa pun)
Commit    : 858bb5f «Rilis awal Catatan (proyek asing)»
Lingkungan: Qt 6.4.2, Ubuntu 24.04, QT_QPA_PLATFORM=offscreen, QT_QUICK_BACKEND=software
Bangun    : cmake -S . -B build -G Ninja && cmake --build build   -> sukses (25 langkah)
Jalan     : timeout 5 ./build/catatan   -> exit 124 (hidup), tanpa peringatan
Tes       : qmltestrunner -import tests -input tests/tst_notecard.qml -> 5 lulus, 0 gagal
Lint      : qmllint -I build qml/*.qml  -> 6 peringatan, semuanya di Main.qml (sudah ada sejak awal)
Format    : Main.qml dan NoteCard.qml tidak sesuai qmlformat sejak awal; Theme.qml rapi
            -> jangan memformat ulang berkas yang tidak sesuai (akan menambah derau di patch)
Kebutuhan : «--gelap» belum didukung; rg tidak menemukan kode yang membaca argumen
```

Enam peringatan lint baseline adalah: `QAbstractItemModel was not found`, `Type NoteModel is used but it is not resolved` (qmllint tidak melihat tipe C++ model), dan empat `Unqualified access` pada delegate di `Main.qml` **\[uji\]**. Mengetahui angka ini sekarang membuat Anda dapat membuktikan nanti bahwa patch **tidak menambah** peringatan.

**Bagaimana bila baseline tidak hijau?** Proyek asing sering sudah punya tes gagal. Contoh nyata dari modul ini: tes upstream `tst_button.qml` menghasilkan 19 lulus dan 1 gagal pada 6.4.2 (14.5.7). Aturannya: **catat** kegagalan yang sudah ada sebagai «diketahui», **jangan memperbaikinya dalam patch yang sama**, dan bandingkan hasil sebelum dan sesudah, bukan terhadap «hijau semua».

**Opsi lain untuk menetapkan baseline:**

| Cara | Kelebihan | Kekurangan | Kapan |
| --- | --- | --- | --- |
| Bangun lokal dari source (ini) | Persis yang akan Anda ubah | Memakan waktu pertama kali | Selalu, untuk kode yang akan diubah |
| Log CI milik proyek | Cepat; menunjukkan kegagalan yang sudah dikenal | Lingkungannya bukan lingkungan Anda | Memeriksa apakah kegagalan lokal wajar |
| Kontainer atau mesin bersih | Menyingkirkan pengaruh lingkungan | Perlu penyiapan | Hasil lokal meragukan |
| Paket biner distro | Sangat cepat | Bukan source yang akan Anda ubah | Hanya untuk melihat perilaku bawaan |

**Praktik terbaik:**

- Tulis baseline dan definisi selesai **sebelum** membuka editor.
- Simpan perintah persis yang dipakai; baseline yang tidak bisa diulang tidak berguna.
- Pada setiap perintah `rg` yang dipakai di skrip, beri path (`.`); tanpa path, pada pipa atau CI tanpa TTY `rg` membaca stdin dan keluarannya kosong **\[uji\]**.
- Jalankan aplikasi GUI selalu dengan `timeout` dan platform `offscreen` bila tanpa layar.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| «Saya yang merusak ini?» tidak terjawab | Tidak ada baseline sebelum mengubah | Catat baseline lebih dulu |
| Fitur «selesai» tetapi pemilik proyek menolak | Tidak ada definisi selesai bersama | Tulis kriteria penerimaan di awal |
| Memperbaiki tes yang gagal sejak awal di patch yang sama | Mencampur dua urusan | Pisahkan: laporkan atau perbaiki dalam patch lain |
| `rg` tidak menghasilkan apa pun di skrip | Tanpa path, `rg` membaca stdin | Tambahkan `.` atau path folder **\[uji\]** |
| Aplikasi dianggap macet | Aplikasi GUI memang tidak berhenti | `timeout`; kode `124` berarti hidup |

**Referensi:** [Qt Quick Test](https://doc.qt.io/qt-6/qtquicktest-index.html) · [QQmlApplicationEngine](https://doc.qt.io/qt-6/qqmlapplicationengine.html)

---

### 14.6.2 Memetakan arsitektur

*Peta dibuat dari yang pasti ke yang mungkin: titik masuk dulu, ketergantungan kemudian.*

**Apa dan mengapa.** Butir kedua kurikulum: temukan titik masuk (`main.cpp` dan `Main.qml`), siapa memanggil siapa, dan apa yang terdaftar. Hasilnya satu halaman peta yang menjawab: «bila saya mengubah X, berkas mana yang terlibat dan siapa yang terdampak?» Peta ini juga yang kelak memberi tahu Anda di mana titik ekstensi berada (14.6.4).

**Konsep dan filosofi.** Pemetaan top-down dalam tiga lapis: **struktur** (berkas dan ukurannya), **alur** (dari titik masuk ke tipe-tipe), dan **kontrak** (apa yang diekspos: properti, sinyal, peran model, singleton). Semuanya dapat diperoleh dari pencarian teks yang murah dan akurat; tidak perlu IDE.

**Resep** (dijalankan di baseline, folder `catatan`):

```bash
git ls-files                                                   # (1) struktur
rg -n 'engine.load|QUrl' main.cpp                              # (2) titik masuk
rg -n 'QML_ELEMENT|QML_SINGLETON|QML_NAMED_ELEMENT|qmlRegister|QT_QML_SINGLETON_TYPE|pragma Singleton' . -g '!build'   # (3) registrasi tipe
rg -n '^import' qml                                            # (4) ketergantungan impor
rg -c 'Theme\.' qml                                             # (5) siapa memakai Theme
rg -n '^\s*(signal|property|readonly property) ' qml            # (6) kontrak komponen
```

**Hasil uji \[uji\]:**

- (1) Sembilan berkas terlacak ditambah `.gitignore`: `CMakeLists.txt`, `main.cpp`, `qml/Main.qml`, `qml/NoteCard.qml`, `qml/Theme.qml`, `src/notemodel.cpp`, `src/notemodel.h`, `tests/Catatan/qmldir`, `tests/tst_notecard.qml`.
- (2) `main.cpp:11`: `engine.load(QUrl(QStringLiteral("qrc:/Catatan/qml/Main.qml")))`. Titik masuk adalah `Main.qml` di resource modul `Catatan`.
- (3) Tiga baris: `src/notemodel.h:10` (`QML_ELEMENT`), `CMakeLists.txt:8` (`QT_QML_SINGLETON_TYPE TRUE`), dan `qml/Theme.qml:1` (`pragma Singleton`). Hanya **satu** tipe C++ yang terdaftar dan **satu** singleton.
- (4) `Main.qml` mengimpor `QtQuick`, `QtQuick.Window`, dan `Catatan`; `NoteCard.qml` mengimpor `QtQuick` dan `Catatan`; `Theme.qml` hanya `QtQuick`. Semua tipe proyek berasal dari satu modul, `Catatan`.
- (5) `NoteCard.qml` memakai `Theme.` pada 6 baris, `Main.qml` pada 3 baris. Theme dipakai oleh semua berkas tampilan.
- (6) Kontrak `NoteCard`: properti `judul`, `isi`, `selesai`, dan sinyal `diklik()`. Kontrak `Theme`: lima properti `readonly` (`latar`, `kartu`, `teks`, `aksen`, `jarak`).

**Peta yang dihasilkan:**

```text
 main.cpp ── memuat ──> qrc:/Catatan/qml/Main.qml  (Window)
                          |-- NoteModel  (C++, src/notemodel.*, QML_ELEMENT)   <- sumber data
                          |-- ListView ── delegate ──> NoteCard.qml            <- komponen tampilan
                          |                             |-- sinyal diklik() -> catatan.toggleDone(index)
                          |                             '-- warna: Theme.kartu, Theme.teks, Theme.aksen
                          '-- warna jendela: Theme.latar
 Theme.qml (singleton)   <- 9 baris pemakaian: NoteCard 6, Main 3             <- satu-satunya sumber warna
 tests/tst_notecard.qml  <- menguji NoteCard dan Theme lewat tests/Catatan/qmldir
```

**Membaca peta:** (1) seluruh warna lewat `Theme`, jadi tampilan dapat diubah dari satu tempat; (2) `NoteModel` hanya diakses lewat tiga peran (`title`, `body`, `done`) dan satu fungsi (`toggleDone`); (3) antarmuka `NoteCard` kecil dan eksplisit; (4) hanya ada satu modul, jadi tidak ada ketergantungan lintas modul yang perlu dikhawatirkan. Keempat butir ini langsung menjadi bahan 14.6.4.

**Templat peta satu halaman** untuk proyek lain:

```text
Titik masuk        : berkas dan baris (mis. main.cpp:11 memuat Main.qml)
Modul dan URI      : daftar URI yang diekspos proyek
Tipe C++ terdaftar : daftar kelas ber-QML_ELEMENT atau qmlRegister*, beserta berkasnya
Singleton          : daftar dan siapa pemakainya
Komponen QML       : nama, properti dan sinyal publik (antarmuka)
Alur data          : dari sumber (model, layanan) ke tampilan
Tes dan cara jalan : perintah persis
Sambungan luar     : plugin, resource, argumen baris perintah, variabel lingkungan
```

**Opsi lain untuk memetakan:**

| Cara | Kelebihan | Kekurangan | Kapan |
| --- | --- | --- | --- |
| `rg` dan `git ls-files` (ini) | Cepat, tepat, bisa diulang di skrip | Tidak paham struktur bahasa | Pemetaan awal |
| Qt Creator («cari pemakaian», hierarki) | Paham struktur C++ dan QML | Perlu proyek terbuka dan terkonfigurasi **\[belum diuji lokal\]** | Menelusuri alur panjang |
| Server bahasa `qmlls` di editor | Lompat ke definisi dan pemakaian | Perlu konfigurasi editor **\[belum diuji lokal\]** | Pembacaan harian |
| `qmllint` (14.6.8) | Menemukan tipe yang tak terselesaikan | Bukan alat pemetaan | Memeriksa ketergantungan impor |

**Praktik terbaik:**

- Mulai dari titik masuk, bukan dari berkas yang namanya menarik.
- Tulis peta sebagai **keluaran perintah**, bukan ingatan; perintahnya bisa diulang saat proyek berubah.
- Batasi peta pada **jalur fitur** yang Anda kerjakan; peta seluruh proyek jarang diperlukan.
- Kecualikan folder hasil build (`-g '!build'`, atau andalkan `.gitignore`), supaya hasil tidak ganda **\[uji\]**.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Hasil pencarian ganda | Salinan hasil build ikut dicari | `-g '!build'` atau `rg` dengan `.gitignore` **\[uji\]** |
| Titik masuk tak ditemukan | Dikira selalu `Main.qml`; padahal dimuat `main.cpp` atau daftar `QML_FILES` | Baca `main.cpp` dan `CMakeLists.txt` lebih dulu |
| Tipe C++ terlewat | Registrasi bisa lewat makro, `qmlRegisterType`, atau berkas `qmldir` | Cari ketiganya (resep 3) |
| Peta terlalu besar | Memetakan seluruh proyek | Batasi pada jalur fitur |
| Keluaran kosong di skrip | `rg` tanpa path membaca stdin | Beri path `.` (14.6.1) **\[uji\]** |

**Referensi:** [Defining QML Types from C++](https://doc.qt.io/qt-6/qtqml-cppintegration-definetypes.html) · [QML Modules](https://doc.qt.io/qt-6/qtqml-modules-topic.html)

---

### 14.6.3 Menelusuri dengan log dan `QML_IMPORT_TRACE`

*Biarkan program menceritakan alurnya sendiri sebelum Anda menebak.*

**Apa dan mengapa.** Butir ketiga kurikulum: setelah peta **statis** (14.6.2), amati alur **dinamis**: modul apa yang benar-benar diimpor, dari jalur mana, berkas apa yang dimuat, dan apa yang tercetak. Peta menjawab «apa yang ada»; penelusuran menjawab «apa yang terjadi».

**Konsep dan filosofi.** Empat jenis jejak, dari yang paling tidak menyentuh proyek: (1) variabel lingkungan dan kategori log Qt, tanpa mengubah kode; (2) `strace`, kebenaran tingkat sistem berkas; (3) `console.log` di **harness Anda sendiri**, bukan di proyek; (4) `gdb` (14.5.6). Aturan emasnya: **jangan menyisipkan log ke proyek asing**; bila terpaksa, sementara dan tidak pernah ikut dikomit.

**Langkah 1 — jejak impor aplikasi sungguhan:**

```bash
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software QML_IMPORT_TRACE=1 timeout 5 ./build/catatan 2> jejak.txt
wc -l < jejak.txt
rg -F '"Catatan"' jejak.txt
rg 'addImportPath' jejak.txt
rg 'importExtension' jejak.txt
```

Hasil **\[uji\]**: jejak berisi 85 baris. Cuplikan yang menjawab pertanyaan peta:

```text
qt.qml.import: addImportPath: "/usr/lib/x86_64-linux-gnu/qt6/qml"
qt.qml.import: addImportPath: "qrc:/qt-project.org/imports"
qt.qml.import: addImportPath: "/home/claude/proyek-asing/catatan/build"
qt.qml.import: addLibraryImport: qrc:/Catatan/qml/Main.qml "Catatan" version ' invalid ' as ""
qt.qml.import: addLibraryImport: qrc:/Catatan/qml/NoteCard.qml "Catatan" version ' invalid ' as ""
```

Dan `importExtension` memuat tujuh `qmldir`, di antaranya `"/home/claude/proyek-asing/catatan/build/Catatan/qmldir"` untuk modul proyek, serta `QtQuick`, `QtQuick/Window`, `QtQml/WorkerScript` (dari `/usr/lib/x86_64-linux-gnu/qt6/qml`) dan `QtQuick`, `QtQml`, `QtQml/Models` (dari resource `:/qt-project.org/imports`).

**Membaca jejak:**

- **Dua** berkas mengimpor `Catatan`: `Main.qml` dan `NoteCard.qml`. Keduanya bergantung pada modul induk yang sama (cocok dengan peta 14.6.2).
- **Tiga jalur impor**: pustaka sistem Qt, resource `qrc:/qt-project.org/imports`, dan **folder tempat biner berada** (`build`). Qt menambahkan folder aplikasi ke jalur impor secara otomatis; karena itu `build/Catatan/qmldir` ditemukan.
- `build/Catatan/qmldir` hasil CMake berisi `prefer :/Catatan/` dan memetakan `Main`, `NoteCard`, dan `Theme` ke berkas relatif **\[uji\]**: Qt membaca `qmldir` itu dari disk, tetapi berkas QML-nya diambil dari **resource** di dalam biner.
- Bukti sisi sebaliknya: bila `qmltestrunner` diarahkan ke folder itu (`-import build`), tes gagal dengan `Type NoteCard unavailable` dan `qrc:/Catatan/qml/NoteCard.qml: No such file or directory`, karena resource itu hanya ada di dalam biner `catatan` **\[uji\]**. Itulah alasan 14.6.0 memakai `tests/Catatan/qmldir` yang menunjuk berkas QML di disk.

Pemetaan baris jejak ke fungsi (`addImportPath`, `addLibraryImport`, `importExtension`) sudah ada di 14.5.4.

**Langkah 2 — log berkonteks.** Pesan `console.log` dari QML membawa konteks **berkas, baris, dan ekspresi** walau Qt dipasang sebagai build rilis; ini berbeda dari log internal Qt yang konteksnya `unknown` (14.5.6). Pada harness `isolasi/jalankan.qml` (14.6.5) **\[uji\]**:

```bash
QT_MESSAGE_PATTERN='[%{category}] %{file}:%{line} %{function}: %{message}' qml -I isolasi isolasi/jalankan.qml
```

```text
[qml] file:///home/claude/proyek-asing/isolasi/jalankan.qml:13 expression for onCompleted: args: ["/usr/lib/qt6/bin/qml","-I","isolasi","isolasi/jalankan.qml"]
[qml] file:///home/claude/proyek-asing/isolasi/jalankan.qml:14 expression for onCompleted: warna jendela = #fafafa
```

Semua `console.log` berada di kategori `qml`. `QT_LOGGING_RULES="qml.debug=false"` membungkamnya (2 baris menjadi 0) tanpa memengaruhi jejak impor, yang tetap 169 baris pada harness; sebaliknya, `QT_LOGGING_RULES="*.debug=false;qml.debug=true"` tetap menyisakan kedua baris `console.log` dan **juga tidak** membungkam `QML_IMPORT_TRACE`, karena jejak impor dinyalakan oleh variabel lingkungannya sendiri **\[uji\]**. Untuk menelusuri proyek asing tanpa mengubahnya, taruh `console.log` di **harness** yang memuat komponen proyek, bukan di komponennya.

**Langkah 3 — `strace` untuk berkas QML yang dimuat.** Bila QML dimuat dari disk (seperti pada harness terisolasi), setiap berkas QML memunculkan satu percobaan membuka berkas cache `.qmlc`; urutan percobaan itu memperlihatkan **berkas apa yang dimuat dan dalam urutan apa**:

```bash
strace -f -e trace=openat -o st.txt qml -I isolasi isolasi/jalankan.qml
rg -o '[^"/]+\.qmlc' st.txt
```

Hasil **\[uji\]**: `jalankan`, `Theme`, `Main`, `NoteModel`, lalu `NoteCard` (ditambah `default` dan `resizeItemToWindow`, milik runtime `qml` sendiri). Jadi `Main.qml` menarik `Theme` lebih dulu (impor modul), baru `NoteModel` dan `NoteCard` (tipe yang dipakai). Probe juga menunjukkan lokasi cache disk `qml`: `/root/.cache/QtProject/Qml Runtime/qmlcache/<sha1>.qmlc`.

Pada **aplikasi sungguhan**, hasilnya kosong: dari 500 baris `openat`, tidak ada satu pun berkas `.qml` atau `.qmlc` yang dibuka, karena QML tertanam sebagai resource **\[uji\]**. Dalam kasus itu, jejak impor (langkah 1) adalah alat Anda. Log `QT_LOGGING_RULES="qt.qml.diskcache=true"` juga kosong untuk aplikasi ini **\[uji\]**.

**Langkah 4 — kapan naik ke `gdb`.** Bila jejak impor, log, dan `strace` belum menjelaskan **mengapa sebuah tipe dibuat atau sebuah nilai berubah**, naiklah ke 14.5.6: breakpoint pada fungsi Qt yang diekspor (mis. `QQmlComponent::create`) atau `QT_FATAL_WARNINGS=1` untuk menemukan sumber peringatan.

**Opsi lain untuk menelusuri:**

| Cara | Kelebihan | Kekurangan | Kapan |
| --- | --- | --- | --- |
| `QML_IMPORT_TRACE` dan `QT_LOGGING_RULES` | Tanpa mengubah proyek | Hanya yang sudah diberi log oleh Qt | Selalu pertama |
| `QT_MESSAGE_PATTERN` | Menambah berkas, baris, fungsi pada pesan QML | Konteks internal Qt tetap `unknown` pada build rilis | Menelusuri `console.log` |
| `strace -e trace=openat` | Kebenaran tingkat sistem berkas | Tidak melihat resource tertanam | Memastikan berkas yang dimuat |
| `console.log` di harness | Fleksibel; tanpa menyentuh proyek | Hanya yang dapat dijangkau harness | Mengamati properti dan sinyal |
| Debugger dan profiler QML (12.1, 11.4) | Memahami binding dan JS | Perlu menyalakan debugging di build | Pertanyaan level QML |
| `gdb` (14.5.6) | Urutan panggilan nyata | Perlu simbol untuk detail | Setelah semua di atas |

**Praktik terbaik:**

- Mulai dari jejak yang **tidak mengubah proyek**; baru naik bila perlu.
- Arahkan jejak ke **berkas** (`2> jejak.txt`) dan sertakan `timeout`; jangan memotong dengan `head`, karena `head` menghentikan aplikasi dengan SIGPIPE sebelum kode yang Anda selidiki berjalan (14.6 audit, butir 3).
- Simpan jejak baseline untuk dibandingkan dengan jejak setelah patch (jumlah baris dan modul yang diimpor harus sama, kecuali Anda sengaja menambah impor).
- Catat bahwa QML tertanam tidak terlihat di `strace`; pilih alat sesuai cara proyek memuat QML.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Jejak terpotong, kode yang diselidiki tak sempat jalan | Pipa ke `head` menghentikan aplikasi (SIGPIPE, kode 141) | Keluaran ke berkas, dengan `timeout` **\[uji\]** |
| `strace` tidak menampilkan berkas QML | QML tertanam sebagai resource | Pakai jejak impor, atau jalankan QML dari disk lewat harness **\[uji\]** |
| `%{function}` bernilai `unknown` untuk pesan Qt | Build rilis tanpa konteks pesan | Gunakan pesan QML (`console.log`) atau `gdb` **\[uji\]** |
| Dikira modul proyek tak ditemukan dari disk | `build/Catatan/qmldir` memang dibaca dari disk; hanya isinya yang menunjuk ke resource | Baca `qmldir` hasil build **\[uji\]** |
| Menyisipkan `console.log` ke proyek lalu terlanjur dikomit | Log sementara ikut `git add -A` | Pakai harness; periksa `git diff` sebelum komit (14.6.8) |

**Referensi:** [QML Import Statements](https://doc.qt.io/qt-6/qtqml-syntax-imports.html) · [QLoggingCategory](https://doc.qt.io/qt-6/qloggingcategory.html)

---

### 14.6.4 Menemukan titik ekstensi

*Cara terbaik menambah fitur ke kode orang lain adalah lewat pintu yang memang sudah mereka pasang.*

**Apa dan mengapa.** Butir keempat kurikulum. **Titik ekstensi** adalah tempat perilaku atau tampilan dapat ditambah atau diubah tanpa membongkar logika yang ada: sinyal, properti, singleton konfigurasi, delegate, atau tipe yang bisa diperluas dari luar. Mengenalinya **sebelum menulis kode** menentukan ukuran patch, dan ukuran patch menentukan apakah pemilik proyek mau menerimanya.

**Konsep dan filosofi.** «Tangga invasivitas»: dari yang tidak menyentuh kode pemilik sampai yang mengubah logikanya. Aturannya: **pilih anak tangga terendah yang masih mencukupi kebutuhan untuk semua pemakai**. Prinsip «operasi sekecil mungkin» dari 14.1 adalah ini, dalam bentuk pendek.

| Anak tangga | Contoh | Menyentuh kode pemilik? |
| --- | --- | --- |
| 1. Konfigurasi dari luar | Argumen baris perintah, variabel lingkungan, berkas pengaturan | Tidak |
| 2. Properti atau singleton konfigurasi yang sudah ada | `Theme` yang menjadi satu-satunya sumber warna | Menambah nilai, bukan logika |
| 3. Sinyal dan handler | `Connections`, `onDiklik` | Tidak mengubah pemancarnya |
| 4. Antarmuka komponen | Memakai `NoteCard` apa adanya dengan properti dan sinyalnya | Tidak |
| 5. Penggantian komponen | `delegate`, `Loader`, style Controls (14.5.3) | Sedikit |
| 6. Perluasan tipe C++ dari luar | `QML_EXTENDED`, `QML_FOREIGN` (14.1) | Tidak, tetapi perlu tipenya dapat dijangkau dari modul Anda |
| 7. Modul atau plugin baru | Kode baru yang terpisah (14.3) | Satu titik pemasangan |
| 8. Patch pada kode asli | Mengubah fungsi atau komponen pemilik | Ya; pilihan terakhir |

**Mencari titik ekstensi di proyek nyata** (baseline `catatan`, **\[uji\]**):

```bash
rg -n 'pragma Singleton' qml                                   # anak tangga 2
rg -n '^\s*signal |^\s*on[A-Z][A-Za-z]*:' qml                  # anak tangga 3
rg -n '^\s*property ' qml                                      # anak tangga 4
rg -n 'Loader|Component \{|delegate:' qml                      # anak tangga 5
rg -n 'arguments|qgetenv|QSettings|Qt.application' qml src main.cpp   # anak tangga 1
rg --files -g 'qmldir' . | rg -v '^./build'                    # anak tangga 7
```

**Hasil dan pembacaannya:**

| Anak tangga | Di `Catatan` | Bukti |
| --- | --- | --- |
| 1. Konfigurasi luar | **Tidak dipakai kode mana pun**, tetapi tersedia: `Qt.application.arguments` dapat dibaca dari QML (terbukti di 14.6.5) | Pencarian argumen dan lingkungan kosong |
| 2. Properti atau singleton | **Ada: `Theme`**, satu-satunya singleton dan satu-satunya sumber warna | `qml/Theme.qml:1`; 9 baris pemakai (14.6.2) |
| 3. Sinyal | `NoteCard.diklik()`, dipakai `Main.qml:25` | Tidak relevan untuk tema |
| 4. Antarmuka komponen | `judul`, `isi`, `selesai` (`NoteCard.qml:7` sampai `9`) | Tidak ada properti warna; menambahnya mengubah antarmuka |
| 5. Penggantian komponen | `delegate: NoteCard {` (`Main.qml:20`); tidak ada `Loader` | Tidak relevan untuk tema |
| 6. `QML_EXTENDED` atau `QML_FOREIGN` | **Praktis tidak tersedia**: `NoteModel` ada di dalam executable (`qt_add_executable` dengan `qt_add_qml_module` pada target yang sama), sehingga modul lain tidak dapat menautkannya **\[src\]** | `CMakeLists.txt` |
| 7. Modul baru | Mungkin, tetapi berlebihan untuk tema | Satu `qmldir` di source: hanya milik tes |

**Memilih.** Kebutuhan: «ubah **semua** warna». Karena seluruh warna berasal dari `Theme` (anak tangga 2), satu properti `gelap` di sana langsung berlaku bagi setiap pemakai, tanpa menyentuh `NoteCard.qml`. Pembanding tiga kandidat, dengan angka dari lab:

| Kandidat | Berkas disentuh | Ukuran | Catatan |
| --- | --- | --- | --- |
| A. Properti `gelap` di `Theme` dan pembacaan argumen di `Main` (**dipilih**) | 2 (`Theme.qml`, `Main.qml`) | 7 baris ditambah, 3 diubah | Semua pemakai `Theme` ikut berubah; antarmuka komponen tidak berubah **\[uji\]** |
| B. Menyalin `NoteCard` dan `Theme` menjadi varian gelap | 2 berkas baru, plus `Main` harus memilih | 52 baris duplikat (42 + 10) | Dua salinan harus dirawat bersama; setiap perbaikan dilakukan dua kali **\[uji\]** |
| C. Menambah properti warna ke `NoteCard` dan meneruskannya dari `Main` | `NoteCard.qml`, `Main.qml`, mungkin `Theme.qml` | Menyentuh 9 baris pemakai `Theme.` dan mengubah antarmuka komponen | Mengubah API komponen yang mungkin dipakai pihak lain |

**Titik ekstensi yang dirancang dan yang kebetulan.** Yang **dirancang**: singleton konfigurasi, properti dan sinyal berantarmuka jelas, `delegate`, `Loader`, `Component`. Yang **kebetulan**: referensi `id` lintas berkas, rantai `parent.parent`, status global. Mengaitkan fitur Anda pada yang kebetulan membuatnya patah saat pemilik merapikan kodenya; pilih yang dirancang.

**Gambaran di proyek yang lebih besar \[uji\].** Quickshell (14.6.9) mendaftarkan tipe QML dengan 91 `QML_ELEMENT`, 30 `QML_NAMED_ELEMENT`, 30 `QML_SINGLETON`, 39 `QML_UNCREATABLE`, dan 5 `QML_ATTACHED`, tetapi **nol** `QML_EXTENDED` dan **nol** `QML_FOREIGN`. Perluasan tipe dari luar jarang menjadi jalan utama; yang lazim adalah modul QML yang saling terpisah, singleton, dan tipe terlampir.

**Praktik terbaik:**

- Tulis daftar titik ekstensi yang ada **sebelum** memilih; pilihan terbaik sering terlihat setelah daftarnya ada.
- Periksa **radius dampak** sebelum mengubah antarmuka: `rg` pemakai, dan baca tes yang menyentuhnya.
- Pilih anak tangga terendah yang menutup kebutuhan **semua** pemakai, bukan hanya kasus Anda.
- Bila Anda harus naik ke anak tangga yang lebih tinggi, tulis alasannya di catatan investigasi (14.6.8).

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Fitur kecil menghasilkan patch besar | Memilih anak tangga yang nyaman bagi Anda, bukan yang terendah | Daftar titik ekstensi dulu; ukur tiap kandidat |
| Menambah properti ke komponen padahal singleton konfigurasi sudah ada | Tidak mencari `pragma Singleton` | Resep anak tangga 2 |
| Menyalin komponen menjadi varian | Takut mengubah yang ada | Cari properti atau singleton yang membuat satu salinan cukup (kandidat A) **\[uji\]** |
| Mengandalkan `id` atau `parent.parent` lintas berkas | Memakai titik ekstensi kebetulan | Pakai properti dan sinyal yang dideklarasikan |
| Mengira `QML_EXTENDED` selalu bisa dipakai | Tipe ada di executable, tidak dapat ditautkan | Periksa cara target dibangun (`CMakeLists.txt`) **\[src\]** |
| Mengubah antarmuka komponen tanpa memeriksa pemakai | Tidak mencari pemakai | `rg` nama komponen dan baca tesnya |

**Referensi:** [Defining QML Types from C++](https://doc.qt.io/qt-6/qtqml-cppintegration-definetypes.html) · [QML Modules](https://doc.qt.io/qt-6/qtqml-modules-topic.html)

---

### 14.6.5 Contoh minimal terisolasi

*Mengubah satu hal pada satu waktu hanya mungkin bila putaran kerjanya hitungan detik, bukan menit.*

**Apa dan mengapa.** Butir kelima kurikulum: jalankan bagian proyek yang relevan **sendirian**, dengan runner `qml`. Manfaatnya ganda: putaran «ubah, jalankan, amati» menjadi sangat cepat, dan hasilnya adalah **contoh minimal** yang dapat dilampirkan pada laporan bug atau patch. Pada proyek dengan tipe C++, kuncinya adalah **menggantikan batas C++ dengan tiruan QML** yang kontraknya sama.

**Konsep dan filosofi.** Pisahkan dua hal: **yang ingin diuji** (di sini `Main.qml` asli, `NoteCard.qml`, `Theme.qml`) dan **yang hanya menjadi syarat** (di sini `NoteModel` yang berupa C++ dan tidak dapat dimuat oleh `qml`). Yang pertama dipakai **apa adanya dari proyek**; yang kedua diganti tiruan kecil dengan antarmuka yang sama (tiga peran dan satu fungsi). Ruang kerja isolasi diletakkan **di luar repositori**, supaya tidak pernah ikut masuk ke patch.

**Tiga berkas harness** (folder `proyek-asing/isolasi`, di luar `catatan`):

`Catatan/qmldir`: memetakan modul `Catatan` ke berkas asli, kecuali `NoteModel`:

```text
module Catatan
singleton Theme 1.0 ../../catatan/qml/Theme.qml
NoteCard 1.0 ../../catatan/qml/NoteCard.qml
NoteModel 1.0 NoteModel.qml
```

`Catatan/NoteModel.qml`: tiruan QML untuk `NoteModel`; peran dan fungsi sama dengan versi C++:

```qml
import QtQuick

// Tiruan (mock) QML untuk NoteModel yang aslinya C++: peran dan fungsi sama.
ListModel {
    ListElement { title: "Belanja"; body: "Beli kopi dan roti"; done: false }
    ListElement { title: "Laporan"; body: "Selesaikan laporan mingguan"; done: true }

    function toggleDone(row) { setProperty(row, "done", !get(row).done) }
}
```

`jalankan.qml`: memuat `Main.qml` **asli** dan mencetak hal yang ingin diamati:

```qml
import QtQuick
import Catatan

Item {
    Component.onCompleted: {
        var c = Qt.createComponent(Qt.resolvedUrl("../catatan/qml/Main.qml"))
        if (c.status !== Component.Ready) {
            console.log("GALAT:", c.errorString())
            Qt.quit()
            return
        }
        var w = c.createObject(null)
        console.log("args:", JSON.stringify(Qt.application.arguments))
        console.log("warna jendela =", w.color)
        Qt.quit()
    }
}
```

**Bedah:**

- `qmldir` harness menggantikan modul `Catatan` yang tertanam di biner (14.6.3) dengan pemetaan ke berkas di disk. Karena `Main.qml` hanya menulis `import Catatan`, ia tidak perlu diubah sama sekali.
- `NoteModel.qml` bertipe `ListModel`; bagi `Main.qml` dan `NoteCard`, peran `title`, `body`, `done` serta `toggleDone(row)` identik dengan model C++.
- `Qt.createComponent(...)` lalu `c.status` dan `c.errorString()`: cara memuat berkas QML dengan **melihat galatnya**, bukan membiarkan gagal diam-diam. `c.createObject(null)` membuat jendelanya tanpa induk.
- Harness mencetak argumen dan warna jendela: dua hal yang berubah oleh fitur kita (14.6.6).
- `Qt.quit()` di akhir membuat proses berhenti sendiri; tanpanya `qml` menggantung (14.6.1).

**Menjalankan dan hasil uji \[uji, Qt 6.4.2\]:**

```bash
cd proyek-asing
QT_QPA_PLATFORM=offscreen qml -I isolasi isolasi/jalankan.qml
QT_QPA_PLATFORM=offscreen qml -I isolasi isolasi/jalankan.qml -- --gelap
```

| Keadaan | Tanpa argumen | Dengan `-- --gelap` |
| --- | --- | --- |
| **Sebelum** patch (baseline) | `warna jendela = #fafafa` | `warna jendela = #fafafa` (argumen diabaikan) |
| **Sesudah** patch (14.6.6) | `warna jendela = #fafafa` | `warna jendela = #111827` |

`Qt.application.arguments` memuat **seluruh** baris perintah termasuk `-I isolasi`, nama berkas, `--`, dan `--gelap`, sehingga `Array.from(...).includes("--gelap")` dapat mendeteksinya.

**Seberapa cepat putaran ini \[uji\]:**

| Putaran | Waktu | Yang diperiksa |
| --- | --- | --- |
| `qml -I isolasi isolasi/jalankan.qml` | 0,07 sampai 0,08 detik (pertama kali 0,32 detik) | `Main.qml` asli dengan model tiruan |
| `cmake --build build` setelah mengubah satu berkas QML | 2,4 sampai 4,0 detik (dua pengukuran: 2,36 dan 3,98) | Seluruh aplikasi, **belum** termasuk menjalankannya |

Pada proyek mainan ini selisihnya sekitar 30 sampai 50 kali; pada proyek besar dengan banyak target C++, selisih menit lawan detik adalah hal biasa. **Jawaban untuk cek pemahaman kurikulum** («mengapa contoh minimal terisolasi lebih cepat?»): (1) tidak ada kompilasi dan penautan C++; (2) Anda mulai tepat dari titik yang relevan, bukan dari awal aplikasi; (3) keluarannya teks di konsol sehingga mudah diulang di skrip; (4) tidak ada keadaan lain yang mengganggu; (5) hasilnya dapat dilampirkan pada laporan bug.

**Batas tiruan.** Tiruan hanya menjaga **kontrak** (peran dan fungsi), bukan perilaku internal: `ListModel` bukan `QAbstractListModel`, sehingga hal seperti urutan sinyal `dataChanged` atau penanganan indeks tidak persis sama. Karena itu verifikasi **akhir** selalu dilakukan pada aplikasi sungguhan (14.6.6: bangun ulang, jalankan dengan `--gelap`).

**Opsi lain untuk menjalankan sebagian proyek:**

| Cara | Kelebihan | Kekurangan | Kapan |
| --- | --- | --- | --- |
| `qml` dengan harness dan tiruan (ini) | Sangat cepat; mudah dilampirkan | Tiruan bukan kode asli | Memahami dan mengembangkan sisi QML |
| `qmltestrunner` dengan `qmldir` di disk (14.6.0) | Otomatis dan dapat diulang | Perlu menulis tes | Mengunci perilaku (14.6.7) |
| Bangun ulang dan jalankan aplikasi | Paling jujur | Paling lambat | Verifikasi akhir |
| Tipe C++ dibangun sebagai plugin lalu dimuat oleh `qml` | Tanpa tiruan | Mengubah cara proyek dibangun | Bila proyek memang menyediakannya |

**Praktik terbaik:**

- Pakai berkas **asli** proyek (tautan lewat `qmldir`, bukan salinan) agar harness selalu mengikuti perubahan Anda.
- Tiru **hanya batas** (tipe C++, layanan sistem); jangan menyalin komponen QML.
- Letakkan harness di luar repositori; bila ingin dibagikan, lampirkan terpisah dari patch.
- Cetak **hal yang berubah** oleh fitur Anda (di sini argumen dan warna), bukan seluruh pohon objek.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Harness memuat `Catatan` tertanam dan gagal | Modul hanya ada di biner | `qmldir` di disk yang memetakan berkas asli **\[uji\]** |
| Menyalin komponen ke harness lalu hasilnya tidak mengikuti perubahan | Salinan basi | Tautkan berkas asli lewat `qmldir` |
| `qml` menggantung | Tidak ada `Qt.quit()` | Panggil `Qt.quit()` atau bungkus dengan `timeout` |
| Hasil harness benar tetapi aplikasi sungguhan salah | Tiruan berbeda dari kode asli | Verifikasi akhir di aplikasi (14.6.6) |
| Argumen tidak sampai ke QML | Argumen sebelum `--` dimakan oleh `qml` | Taruh argumen aplikasi setelah `--` **\[uji\]** |

**Referensi:** [Qt QML Tools: qml runtime](https://doc.qt.io/qt-6/qtqml-tooling-qml.html) · [Qt Quick Test](https://doc.qt.io/qt-6/qtquicktest-index.html)

---

### 14.6.6 Patch kecil dan terfokus

*Patch yang baik dapat dibaca dalam satu tarikan napas.*

**Apa dan mengapa.** Butir keenam kurikulum: ubah sedikit, di tempat yang tepat. Patch kecil lebih cepat ditinjau, lebih mudah diuji, lebih jarang bentrok dengan pekerjaan orang lain, dan lebih mungkin diterima. Kesalahan umum yang disebut kurikulum, «mengubah banyak hal sekaligus», adalah lawannya.

**Konsep dan filosofi.** Enam aturan patch kecil, yang di 14.6.8 juga menjadi daftar periksa review:

1. **Satu tujuan** per patch.
2. **Default tidak berubah**: tanpa argumen, perilaku sama persis dengan sebelumnya.
3. **Menambah, bukan mengganti** antarmuka yang sudah ada.
4. **Hanya baris yang perlu disentuh**: tanpa format ulang atau penggantian nama di luar tujuan.
5. **Peringatan lint tidak bertambah.**
6. **Tidak ada kode debug atau kode mati.**

Urutan kerja sebenarnya: tes lebih dulu (14.6.7, merah), baru patch ini (hijau). Susunan modul mengikuti kurikulum, tetapi praktiknya terbalik.

**Patch akhir** (kode produksi, `git diff master fitur/tema-gelap -- qml`) **\[uji\]**:

```diff
--- a/qml/Main.qml
+++ b/qml/Main.qml
@@ -10,6 +10,8 @@ Window {
     title: "Catatan"
     color: Theme.latar
 
+    Component.onCompleted: Theme.gelap = Array.from(Qt.application.arguments).includes("--gelap")
+
     NoteModel { id: catatan }
 
     ListView {
--- a/qml/Theme.qml
+++ b/qml/Theme.qml
@@ -2,9 +2,11 @@ pragma Singleton
 import QtQuick
 
 QtObject {
-    readonly property color latar: "#fafafa"
-    readonly property color kartu: "#ffffff"
-    readonly property color teks: "#1f2937"
+    property bool gelap: false
+
+    readonly property color latar: gelap ? "#111827" : "#fafafa"
+    readonly property color kartu: gelap ? "#1f2937" : "#ffffff"
+    readonly property color teks: gelap ? "#f9fafb" : "#1f2937"
     readonly property color aksen: "#2563eb"
     readonly property int jarak: 12
 }
```

**Bedah, per keputusan:**

- `property bool gelap: false` — satu-satunya keadaan baru yang dapat ditulis; nilai awal `false` menjaga perilaku lama (aturan 2).
- Tiga warna berubah menjadi ekspresi `gelap ? gelap_nilai : terang_nilai`. Tetap `readonly` (tidak dapat ditugaskan dari luar), tetapi tetap **binding** yang bereaksi bila `gelap` berubah. Nama dan tipenya tidak berubah, jadi antarmuka `Theme` hanya **bertambah** satu properti (aturan 3). `aksen` dan `jarak` tidak disentuh.
- `Main.qml`: satu baris `Component.onCompleted` setelah properti jendela dan sebelum anak-anaknya, mengikuti urutan yang sudah dipakai berkas itu.
- `Array.from(Qt.application.arguments).includes("--gelap")`: pilihan ini hasil perbandingan. Versi pertama saya, `Qt.application.arguments.indexOf("--gelap") >= 0`, bekerja tetapi menaikkan peringatan `qmllint` dari 6 menjadi 7 (`Property "indexOf" not found on type "QStringList"`, aturan 5). Dua varian lint-netral saya coba: properti bantu `property var argumen: Qt.application.arguments` (dua baris), dan `Array.from(...).includes(...)` (satu baris). Keduanya tetap 6 peringatan; dipilih yang satu baris, dan terbukti benar pada `Main.qml` asli secara terisolasi (14.6.5) serta pada aplikasi yang dibangun ulang **\[uji\]**.

**Ukuran dan apa yang sengaja tidak diubah \[uji\]:** kode produksi menyentuh **dua berkas, tujuh baris ditambah, tiga baris diubah**; dengan tes baru, `git diff --stat master fitur/tema-gelap` menunjukkan tiga berkas, 53 penambahan dan 3 penghapusan. `NoteCard.qml`, `main.cpp`, dan seluruh C++ **nol baris**; tidak ada `import` baru, tidak ada penggantian nama, tidak ada format ulang.

**Mengapa tidak `qmlformat -i`?** Pada baseline, `Main.qml` dan `NoteCard.qml` sudah tidak sesuai `qmlformat` (hanya `Theme.qml` yang rapi) **\[uji\]**. Memformat ulang berkas yang tak rapi menambah puluhan baris derau pada patch dan menyembunyikan perubahan sebenarnya. Aturannya: **ikuti gaya berkas sekitarnya**; format hanya kode baru Anda sendiri bila proyek memang menerapkannya.

**Opsi lain untuk membentuk perubahan:**

| Cara | Kelebihan | Kekurangan | Kapan |
| --- | --- | --- | --- |
| Satu patch kecil (ini) | Mudah ditinjau dan dibatalkan | Perlu disiplin memilih titik ekstensi | Fitur kecil, tujuan tunggal |
| Beberapa commit kecil berurutan | Tiap langkah dapat ditinjau sendiri | Perlu menjaga tiap commit tetap hijau | Fitur lebih besar: refaktor tanpa perubahan perilaku, lalu fitur, lalu tes |
| Satu patch besar | Cepat ditulis | Sulit ditinjau; sering ditolak | Hindari |
| Fork yang berjalan lama | Bebas | Semakin sulit digabung kembali | Hindari kecuali proyek memang menolak patch |

**Praktik terbaik:**

- Baca `git diff` Anda **sebagai pemeriksa**: adakah baris yang tidak langsung melayani tujuan?
- Stage hanya yang dimaksud (`git add -p` atau berkas demi berkas), bukan `git add -A`; di lab `git add -A` pernah menyeret `build/` (14.6.0).
- Bandingkan **jumlah** peringatan lint sebelum dan sesudah; bila bertambah, ganti bentuk kodenya.
- Pastikan perilaku default tidak berubah dengan tes yang eksplisit (14.6.7).

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Patch berisi puluhan baris format | `qmlformat -i` atau penyunting memformat ulang berkas | Format hanya kode baru; periksa `git diff --stat` **\[uji\]** |
| Peringatan lint bertambah | Bentuk kode yang tidak disukai alat | Bandingkan jumlah; coba varian lint-netral **\[uji\]** |
| Perilaku default berubah | Fitur menyala tanpa diminta | Tes default yang eksplisit |
| Antarmuka diganti, bukan ditambah | Mengganti nama atau tipe | Tambahkan properti baru, pertahankan yang lama |
| Patch menduplikasi komponen | Tidak mencari titik ekstensi | 14.6.4, kandidat B |
| Berkas build ikut terkomit | `git add -A` tanpa `.gitignore` | Periksa `git status` dan `git diff --stat` **\[uji\]** |

**Referensi:** [QML Coding Conventions](https://doc.qt.io/qt-6/qml-codingconventions.html) · [Defining QML Types from C++](https://doc.qt.io/qt-6/qtqml-cppintegration-definetypes.html)

---

### 14.6.7 Tes untuk fitur baru

*Tes yang tidak pernah merah tidak membuktikan apa-apa.*

**Apa dan mengapa.** Butir ketujuh kurikulum. Tes baru berfungsi tiga kali: membuktikan fitur bekerja, mengunci perilakunya agar tidak hilang, dan memperlihatkan kepada pemilik proyek bahwa Anda memahami kontraknya. Tes **lama** membuktikan hal lain: bahwa Anda tidak merusak yang sudah ada.

**Konsep dan filosofi.** Siklus **merah, hijau, rapikan**. Tes ditulis **sebelum** fitur, dijalankan, dan harus **gagal karena alasan yang benar**: pesan gagalnya menunjuk ketiadaan fitur, bukan salah ketik atau salah impor. Baru kemudian patch dibuat sampai hijau. Tes yang tidak pernah merah mungkin menguji hal yang salah.

Berkas `tests/tst_tema.qml` (46 baris) menguji fitur dari **empat sudut**:

| Fungsi tes | Sudut | Yang dibuktikan |
| --- | --- | --- |
| `test_bawaan_terang` | Regresi default | Tanpa mengaktifkan apa pun, `gelap` bernilai `false` dan palet tetap terang |
| `test_gelap_mengubah_warna` | Data | Palet gelap bernilai `#111827`, `#1f2937`, `#f9fafb` |
| `test_kartu_mengikuti_tema_gelap` | Integrasi komponen | `NoteCard` ikut berubah tanpa disentuh |
| `test_piksel_kartu_mengikuti_tema` | Hasil render | Piksel kartu yang digambar benar-benar berubah warna |
| `test_aksen_tidak_berubah` | Invarian | Warna aksen sama di kedua tema |

```qml
import QtQuick
import QtTest
import Catatan

TestCase {
    id: testCase
    name: "Tema"
    when: windowShown
    width: 360; height: 200; visible: true

    Component { id: kartu; NoteCard { judul: "Judul"; isi: "Isi catatan"; width: 300 } }

    function cleanup() { Theme.gelap = false }

    function test_bawaan_terang() {
        compare(Theme.gelap, false)
        compare(Theme.latar, "#fafafa")
    }
    function test_gelap_mengubah_warna() {
        Theme.gelap = true
        compare(Theme.latar, "#111827")
        compare(Theme.kartu, "#1f2937")
        compare(Theme.teks, "#f9fafb")
    }
    function test_kartu_mengikuti_tema_gelap() {
        var k = createTemporaryObject(kartu, testCase)
        Theme.gelap = true
        compare(k.color, Theme.kartu)
        verify(k.color != Qt.color("#ffffff"))
    }
    function test_piksel_kartu_mengikuti_tema() {
        var k = createTemporaryObject(kartu, testCase)
        var terang = grabImage(k)
        compare(terang.red(150, 6), 0xff)
        Theme.gelap = true
        var gelap = grabImage(k)
        compare(gelap.red(150, 6), 0x1f)
        compare(gelap.green(150, 6), 0x29)
        compare(gelap.blue(150, 6), 0x37)
    }
    function test_aksen_tidak_berubah() {
        var terang = Theme.aksen
        Theme.gelap = true
        compare(Theme.aksen, terang)
    }
}
```

**Urutan kerja dan hasil \[uji, Qt 6.4.2\]:**

```bash
qmltestrunner -import tests -input tests/tst_tema.qml        # (1) MERAH: sebelum patch 14.6.6
# ... terapkan patch 14.6.6 ...
qmltestrunner -import tests -input tests/tst_tema.qml        # (2) HIJAU
qmltestrunner -import tests -input tests/tst_notecard.qml    # (3) tes lama tetap hijau
```

Fase **merah** (terhadap kode baseline): `Totals: 3 passed, 4 failed`. Pesan gagalnya menunjuk alasan yang benar:

| Tes | Pesan gagal | Pembacaan |
| --- | --- | --- |
| `test_bawaan_terang` | aktual `undefined`, diharapkan `false` | Properti `gelap` belum ada |
| `test_gelap_mengubah_warna` | aktual `#fafafa`, diharapkan `#111827` | Palet gelap belum ada |
| `test_kartu_mengikuti_tema_gelap` | `verify()` bernilai `FALSE` | Kartu tetap putih |
| `test_piksel_kartu_mengikuti_tema` | aktual `255`, diharapkan `31` | Piksel hasil render masih putih |
| `test_aksen_tidak_berubah` | **lulus** sebelum fitur ada | Tes invarian dan regresi boleh hijau sejak awal |

Fase **hijau** (setelah patch): `tst_tema` menghasilkan `Totals: 7 passed, 0 failed` dan tes lama `tst_notecard` tetap `5 passed, 0 failed`. Tujuh adalah lima fungsi tes ditambah `initTestCase` dan `cleanupTestCase`.

**Pelajaran dari eksperimen: keadaan singleton bocor antar tes.** `Theme` adalah singleton, jadi `Theme.gelap = true` di satu tes **masih berlaku** di tes berikutnya. Itulah fungsi `cleanup()`, yang dijalankan setelah setiap fungsi tes. Saya menghapusnya untuk melihat akibatnya **\[uji\]**: hasilnya `Totals: 5 passed, 2 failed`. `test_aksen_tidak_berubah` (yang berurutan lebih dulu, sebab fungsi tes berjalan menurut abjad) meninggalkan `gelap = true`, sehingga `test_bawaan_terang` gagal (aktual `true`, diharapkan `false`) dan `test_piksel_kartu_mengikuti_tema` gagal (aktual `31`, diharapkan `255`). Tes yang bergantung pada urutan seperti ini adalah penyebab «hijau di komputer saya, merah di CI».

**Bedah:**

- `when: windowShown` dan `visible: true`: tes yang menggambar butuh jendela nyata; pada platform `offscreen` dengan backend software hal ini bekerja **\[uji\]**.
- `createTemporaryObject(kartu, testCase)`: objek dibuat dari `Component` dan dibersihkan otomatis seusai tes.
- `compare(k.color, Theme.kartu)` memeriksa **binding**; `grabImage(k)` lalu `red(150, 6)` memeriksa **hasil render**. Keduanya perlu: yang pertama menangkap salah sambung, yang kedua menangkap «benar di properti tetapi tidak tergambar».
- Titik `(150, 6)` dipilih di **area isian kartu yang solid**: tengah lebar (kartu 300 piksel) dan di dalam margin atas 12 piksel, di atas teks judul (geometri `NoteCard.qml`, 14.6.0). Hindari titik di tepi atau di atas teks, karena antialiasing menghasilkan warna campuran.
- `0xff` untuk putih terang; `0x1f`, `0x29`, `0x37` adalah `#1f2937` dalam heksadesimal.

**Celah yang masih ada.** Kait `--gelap` di `Main.qml` **tidak** dicakup tes otomatis; ia hanya dibuktikan secara manual lewat harness terisolasi (14.6.5). Mengotomatiskannya butuh harness plus tiruan model di dalam tes. Mencatat celah ini di catatan review (14.6.8) lebih jujur daripada diam.

**Opsi lain untuk membuktikan fitur:**

| Cara | Kelebihan | Kekurangan | Kapan |
| --- | --- | --- | --- |
| Tes Qt Quick Test seperti di atas | Otomatis, cepat, mudah diulang | Hanya komponen yang dapat diimpor tes | Selalu, untuk logika dan tampilan komponen |
| Harness terisolasi (14.6.5) | Menjalankan `Main.qml` asli | Manual kecuali ditulis menjadi tes | Menutup celah titik masuk |
| Gambar acuan (screenshot emas) | Menangkap seluruh tampilan | Rapuh terhadap font dan platform **\[belum diuji lokal\]** | Tampilan yang sangat stabil |
| Pemeriksaan manual | Paling cepat untuk sekali pakai | Tidak berulang | Hanya pelengkap |

**Praktik terbaik:**

- Jalankan tes baru **sebelum** fitur dan pastikan gagalnya karena **alasan yang benar**.
- Jalankan **semua** tes (lama dan baru), bukan hanya yang baru.
- Beri `cleanup()` untuk setiap keadaan global atau singleton yang diubah tes.
- Uji perilaku dari beberapa sudut: data, integrasi, hasil render, dan invarian.
- Pilih titik piksel di area solid; catat mengapa koordinat itu dipilih.
- Catat celah yang tidak tercakup tes.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Tes baru hijau sebelum fitur ada | Menguji hal yang salah atau terlalu longgar | Pastikan ada tes yang merah di awal (kecuali invarian) **\[uji\]** |
| Tes gagal karena salah ketik atau salah impor | Gagal karena alasan yang salah | Baca pesan gagal; ia harus menyebut ketiadaan fitur |
| Hasil tes bergantung urutan | Singleton atau keadaan global bocor | `cleanup()` **\[uji\]** |
| Tes piksel sesekali gagal | Titik di tepi atau di atas teks | Titik di area solid **\[uji\]** |
| Hanya menjalankan tes baru | Mengira tes lama tak terpengaruh | Jalankan semua dan bandingkan dengan baseline |
| Fitur titik masuk tidak ada tesnya | Hanya komponen yang diuji | Catat celahnya atau tulis harness |

**Referensi:** [Qt Quick Test](https://doc.qt.io/qt-6/qtquicktest-index.html) · [TestCase QML Type](https://doc.qt.io/qt-6/qml-qttest-testcase.html)

---

### 14.6.8 Dokumentasi dan review

*Patch belum selesai sampai orang lain dapat memahaminya tanpa bertanya kepada Anda.*

**Apa dan mengapa.** Butir kedelapan kurikulum: dokumentasi (catatan investigasi, pesan commit, deskripsi patch) dan review (diri sendiri lebih dulu, baru pemilik proyek). Tujuannya satu: patch yang **dapat diterima**, bukan hanya patch yang berjalan di komputer Anda.

**Konsep dan filosofi.** Tiga pembaca menunggu hasil kerja Anda: Anda sendiri tiga bulan lagi, pemelihara yang meninjau, dan orang yang kelak menelusuri riwayat dengan `git log` (14.5.5). Masing-masing membutuhkan **mengapa**, bukan hanya apa; apa-nya sudah ada di diff.

**Catatan investigasi.** Templat kurikulum (tujuan fitur; di mana data berasal; di mana UI terkait; titik ekstensi terdekat; risiko; rencana tes) saya lengkapi dengan baseline, keputusan, dan hasil. Isi nyata dari lab, seluruhnya berasal dari subbagian 14.6.1 sampai 14.6.7:

```markdown
# Catatan investigasi: opsi tema gelap (--gelap)

**Tujuan fitur.** Aplikasi dapat dijalankan dengan `--gelap` dan menampilkan palet gelap; tanpa argumen
tampilan tidak berubah.

**Baseline.** Commit 858bb5f; Qt 6.4.2, offscreen dan software; tes 5 lulus; lint 6 peringatan (semuanya
di Main.qml); Main.qml dan NoteCard.qml tidak sesuai qmlformat sejak awal.

**Di mana data berasal.** Seluruh warna dari singleton `qml/Theme.qml`. Tidak ada warna literal di berkas
lain (`rg -n '"#[0-9a-fA-F]{3,8}"' qml` hanya menemukan Theme.qml).

**Di mana UI terkait.** `qml/NoteCard.qml` (6 baris memakai Theme) dan `qml/Main.qml` (3 baris).

**Titik ekstensi terdekat.** Properti baru di `Theme` (anak tangga 2). Argumen dibaca dari QML lewat
`Qt.application.arguments`; C++ tidak disentuh.

**Kandidat ditolak.** (B) menyalin komponen: 52 baris duplikat. (C) properti warna di NoteCard: mengubah
antarmuka dan menyentuh 9 baris pemakai Theme.

**Risiko.** Warna literal di luar Theme akan lolos dari tema (diperiksa: tidak ada). Theme.gelap hanya
ditetapkan saat startup. Belum ada kontrol UI dan belum persisten.

**Rencana tes.** tests/tst_tema.qml (default, palet, kartu, piksel, invarian); tes lama tetap hijau;
harness terisolasi untuk kait --gelap.

**Hasil.** Merah 3 lulus dan 4 gagal, lalu hijau 7 dan 0; tes lama 5 dan 0; lint 6 menjadi 6; kode produksi
2 berkas, +7 dan -3; git am pada klon bersih lulus.

**Belum dicakup.** Kait --gelap di Main.qml tidak punya tes otomatis; tidak ada kontrol UI.
```

Pemeriksaan «tidak ada warna literal di luar Theme» menjawab risiko terbesar fitur ini dan dapat diulang oleh peninjau **\[uji\]**. Perhatikan bahwa catatan ini juga **mengakui celah** (tes otomatis untuk kait argumen, kontrol UI); itu lebih berguna bagi pemilik proyek daripada klaim «selesai».

**Pesan commit** (nyata, dari lab):

```text
Tambahkan opsi tema gelap (--gelap)

Theme kini punya properti gelap yang memilih palet. Main.qml menyalakannya
bila aplikasi dijalankan dengan argumen --gelap. Palet terang tetap bawaan
dan warna aksen tidak berubah.

Tes: tests/tst_tema.qml (palet, kartu, dan piksel hasil render).
```

Baris pertama berbentuk perintah, pendek (36 karakter), dan menyebut fitur; badan menjelaskan **perubahan dan jaminannya** (default tetap, aksen tetap) serta tes. Format ini **mengikuti kebiasaan lab**; di proyek nyata, ikuti aturan commit proyek itu: Qt memakai templat dengan footer `Fixes:` dan `Pick-to:` (14.5.8), Quickshell memakai awalan `lingkup: pesan` (14.6.9). Membacanya **sebelum** menulis pesan adalah bagian dari menghormati proyek orang.

**Pemeriksaan sebelum mengirim** (review diri). Semuanya dijalankan pada cabang fitur:

| Pemeriksaan | Perintah | Hasil **\[uji\]** |
| --- | --- | --- |
| Tes lama | `qmltestrunner -import tests -input tests/tst_notecard.qml` | 5 lulus, 0 gagal |
| Tes baru | `qmltestrunner -import tests -input tests/tst_tema.qml` | 7 lulus, 0 gagal |
| Lint | `qmllint -I build qml/*.qml` (jumlah peringatan) | 6; sama dengan baseline |
| Format | `qmlformat` pada tiap berkas dibanding isinya | `Theme.qml` rapi; `Main.qml` tak sesuai sejak awal, jadi tidak diformat ulang |
| Spasi berlebih | `git diff --check` | Bersih |
| Ukuran | `git diff --stat master fitur/tema-gelap` | 3 berkas, 53 penambahan, 3 penghapusan |
| Berkas yang terlacak | `git status` dan `git ls-files` | Bersih; tanpa `build/` |
| Aplikasi sungguhan | Bangun ulang; jalankan dengan `--gelap` | `exit=124` (hidup), tanpa peringatan |
| Kait argumen | Harness terisolasi (14.6.5) | `#fafafa` tanpa argumen; `#111827` dengan `--gelap` |
| Patch mandiri | `git format-patch`, lalu `git am` di klon bersih (di bawah) | Terapan; tes lulus |

**Mengemas dan membuktikan bahwa patch mandiri:**

```bash
git switch -c fitur/tema-gelap
git add qml/Main.qml qml/Theme.qml tests/tst_tema.qml
git commit                                   # pesan seperti di atas
git format-patch -1 -o /tmp/patch
git clone --branch master . /tmp/bersih && cd /tmp/bersih
git am /tmp/patch/0001-*.patch
qmltestrunner -import tests -input tests/tst_tema.qml
```

Hasil **\[uji\]**: berkas `0001-Tambahkan-opsi-tema-gelap-gelap.patch` (tanda kurung dan tanda hubung pada judul diratakan menjadi `-`). Kepalanya memuat `Subject: [PATCH] Tambahkan opsi tema gelap (--gelap)`, badan pesan, ringkasan `3 files changed, 53 insertions(+), 3 deletions(-)`, dan `create mode 100644 tests/tst_tema.qml`. `git am` pada klon bersih menerapkannya tanpa konflik, dan tes lama maupun baru lulus (5 dan 7). Inilah bukti bahwa patch tidak bergantung pada berkas yang hanya ada di mesin Anda (misalnya harness atau `build/`).

**Deskripsi untuk pemilik proyek** (templat, isi nyata disingkat):

```text
Apa     : opsi --gelap yang memilih palet gelap.
Mengapa : satu-satunya sumber warna adalah Theme; menambah properti di sana mencakup semua pemakai.
Diuji   : tes baru (7 lulus) dan tes lama (5 lulus); lint 6 sama dengan baseline; git am di klon bersih.
Dampak  : tanpa argumen tidak ada perubahan; antarmuka Theme hanya bertambah satu properti.
Tidak diubah: NoteCard.qml, C++, format berkas lain.
Celah   : kait --gelap tidak punya tes otomatis; tidak ada kontrol UI maupun penyimpanan.
Susulan : kontrol UI dan penyimpanan pilihan (patch terpisah bila diminta).
```

**Review diri sebagai pemeriksa.** Baca `git diff` seolah bukan Anda yang menulis: adakah baris yang tidak langsung melayani tujuan? Adakah nama yang membingungkan? Bagaimana bila `--gelap` diberikan dua kali atau bersama argumen lain (`includes` tetap benar)? Apa yang terjadi bila `Theme.gelap` diubah saat berjalan (binding memperbarui semua warna, tetapi belum ada kontrolnya)? Pertanyaan yang tak terjawab menjadi bagian «Celah» atau «Risiko».

**Dokumentasi pengguna.** Proyek lab tidak punya README atau teks bantuan, jadi opsi `--gelap` dijelaskan di pesan commit dan deskripsi. Bila proyek asing punya README atau keluaran `--help`, tambahkan satu baris di sana, di commit yang sama atau terpisah mengikuti kebiasaan proyek.

**Opsi lain untuk mengirim perubahan:**

| Cara | Kelebihan | Kekurangan | Kapan |
| --- | --- | --- | --- |
| Berkas patch (`git format-patch`) | Mandiri; dapat dilampirkan dan diuji dengan `git am` | Peninjau harus menerapkannya | Proyek yang menerima patch lewat surel atau lampiran |
| Pull request | Peninjauan di antarmuka web | Bergantung pada platform | Proyek di GitHub atau GitLab |
| Gerrit (Qt, 14.5.8) | Proses peninjauan ketat | Perlu akun dan perjanjian | Perubahan ke Qt **\[belum diuji lokal\]** |
| Lampiran pada laporan bug | Cocok untuk perbaikan kecil | Tidak menggantikan review | Proyek yang menyarankannya |

**Praktik terbaik:**

- Tulis catatan investigasi **selama** bekerja; menyusunnya sesudahnya memaksa Anda menebak.
- Bukti, bukan klaim: sertakan angka (lulus, gagal, jumlah peringatan, ukuran diff).
- Akui celah dan risiko di catatan; pemilik proyek menghargainya.
- Baca aturan kontribusi dan gaya commit proyek **sebelum** menulis pesan.
- Buktikan bahwa patch mandiri dengan `git am` pada klon bersih.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| «Cuma jalan di komputer saya» | Patch bergantung pada berkas lokal | `git am` di klon bersih dan jalankan tes **\[uji\]** |
| Pemilik tidak paham alasan perubahan | Pesan commit hanya «fix» atau «tambah» | Jelaskan **mengapa** dan jaminan yang dijaga |
| Review mundur berkali-kali | Celah dan risiko tidak diungkapkan | Bagian «Celah» dan «Risiko» yang jujur |
| Gaya commit ditolak | Tidak membaca aturan proyek | Baca `CONTRIBUTING` dulu (14.6.9) |
| Nama berkas patch aneh | `git format-patch` meratakan karakter judul | Wajar; yang penting isinya |

**Referensi:** [git format-patch](https://git-scm.com/docs/git-format-patch) · [git am](https://git-scm.com/docs/git-am) · [Qt Commit Policy](https://wiki.qt.io/Commit_Policy)

---

### 14.6.9 Studi kasus nyata: memetakan Quickshell *(TAMBAHAN)*

*Peta yang baru terbukti pada proyek mainan harus diuji pada proyek yang bukan buatan Anda.*

**Apa dan mengapa.** Kurikulum (Edisi Revisi, bagian 14.7) menyarankan mempelajari proyek pihak ketiga yang memakai QML untuk komponen shell seperti bar dan launcher di Wayland, misalnya Quickshell, sebagai latihan membaca kode dan menambah fitur sesuai Modul 14.6. Di sini saya **memetakan** (langkah 1 dan 2, ditambah membaca aturan kontribusi dari butir 8) tanpa membangun dan tanpa mengubah. Membangun Quickshell membutuhkan dependensi sistem yang tidak tersedia di sandbox, dan pemetaan baca-saja justru memperlihatkan kekuatan metodologi ini: hampir seluruh hasilnya datang dari `rg`, `git`, dan membaca dokumen proyek.

**Perintah** (dari folder klon):

```bash
git clone --depth 1 --branch 0.2 https://github.com/quickshell-mirror/quickshell.git
cd quickshell
git log -1 --format='%h %ad %s' --date=short
ls ; ls src
rg --files -g '*.cpp' -g '*.hpp' -g '*.h' src | wc -l
rg --files -g '*.qml' . | wc -l
rg -o --no-filename 'URI [A-Za-z0-9_.]+' --glob 'CMakeLists.txt' src | sort -u | wc -l
rg -n 'int main|int qs_main' src --glob '*.cpp'
rg --files src | rg -i '/test'
```

**Hasil pemetaan \[uji\]** (cabang `0.2`, mirror GitHub):

| Hal | Hasil |
| --- | --- |
| Versi | `a1a150f`, 2025-10-11, «version: bump to 0.2.1» |
| Lapisan atas | `BUILD.md`, `CONTRIBUTING.md`, `README.md`, `CMakeLists.txt`, `Justfile`, `LICENSE`, `LICENSE-GPL`, `changelog`, `ci`, `cmake`, `assets`, berkas Nix (`flake.nix`, `default.nix`, `shell.nix`, `overlay.nix`), `quickshell.scm`, `src` |
| Isi `src/` | `bluetooth`, `core`, `crash`, `dbus`, `debug`, `io`, `ipc`, `launch`, `main.cpp`, `services`, `ui`, `wayland`, `widgets`, `window`, `x11`, ditambah `build` dan `CMakeLists.txt` |
| Ukuran | 337 berkas C++ dan header, **16** berkas QML, 43 berkas `CMakeLists.txt` |
| Modul QML | **26** URI unik: `Quickshell`, `.Bluetooth`, `.DBusMenu`, `.Hyprland`, `.I3`, `.Io`, `.Services.` (`Greetd`, `Mpris`, `Notifications`, `Pam`, `Pipewire`, `SystemTray`, `UPower`), `.Wayland`, `.Widgets`, `.X11`, serta modul berawalan garis bawah (`_Ipc`, `_FocusGrab`, `_Window`, dan sejenisnya) |
| Registrasi tipe | `QML_ELEMENT` 91, `QML_NAMED_ELEMENT` 30, `QML_SINGLETON` 30, `QML_UNCREATABLE` 39, `QML_ATTACHED` 5, `QML_EXTENDED` 0, `QML_FOREIGN` 0 |
| Titik masuk | `src/main.cpp:3` meneruskan ke `qs::launch::main`, yang didefinisikan di `src/launch/main.cpp:104` |
| Tes | 26 berkas di folder `test/`: tes C++ (mis. `src/window/test/windowattached.cpp`, `popupwindow.cpp`) dan berkas QML manual (mis. `src/bluetooth/test/manual/test.qml`, `src/wayland/hyprland/test/manual/*.qml`) |
| Catatan rilis | `changelog/v0.1.0.md`, `v0.2.0.md`, `v0.2.1.md` |

**Cara membacanya:**

- **Toolkit, bukan aplikasi.** 337 berkas C++ berbanding 16 berkas QML: fitur ditambahkan sebagai tipe C++ ber-makro registrasi di modul yang tepat; QML di repositori hanyalah contoh dan tes manual. Peta untuk proyek seperti ini harus berpusat pada **modul**, bukan pada `Main.qml`.
- **Modul yang berdiri sendiri.** 26 URI berarti 26 «pintu». Tugas pertama menambah fitur adalah memilih modul yang tepat; modul berawalan garis bawah tampaknya internal (dugaan dari penamaan, belum saya periksa di dokumentasi).
- **Registrasi.** Makro `QML_ELEMENT` dan `QML_NAMED_ELEMENT` mendominasi, dengan 30 singleton dan 5 tipe terlampir. **Nol** `QML_EXTENDED` dan `QML_FOREIGN`: anak tangga 6 dari 14.6.4 tidak dipakai; ekstensi di proyek ini berarti tipe atau modul baru, atau properti tambahan pada kelas yang ada.
- **Dokumentasi di dalam modul.** Tiap modul membawa `module.md` (mis. `src/services/mpris/module.md`), dan dokumentasi API dihasilkan dari komentar dokumen pada source.
- **Pola properti.** Contoh di `src/services/mpris/player.hpp:90`: `Q_PROPERTY(bool canControl READ default NOTIFY canControlChanged BINDABLE bindableCanControl);` yaitu properti bindable Qt 6 (14.1). Menambah properti berarti **mengikuti pola ini**, bukan menciptakan gaya baru.

**Aturan kontribusi** (dibaca dari `CONTRIBUTING.md`, diparafrasekan; **\[uji\]**):

| Bagian | Isi |
| --- | --- |
| Format | Memakai `clang-format`, ditambah daftar preferensi gaya yang tidak tertangkap `clang-format` |
| Linter | Semua kontribusi harus lulus linter; menjalankannya memerlukan menonaktifkan precompiled header dan menyertakan jalur tes |
| Tes | Tulis tes bila fitur kompleks atau mudah rusak; tes yang lulus sebelum perubahan harus tetap lulus |
| Dokumentasi | Anotasi dengan komentar dokumen pada `Q_PROPERTY` dan `Q_INVOKABLE`; dokumentasi sebagian besar dihasilkan dari source |
| Commit | Bentuk `lingkup[!]: pesan` (mis. `core`, `service/mpris`); tanda `!` untuk perubahan yang merusak API; susun ulang (squash atau rebase) agar riwayat mudah dicari |
| Mengirim | Pull request di GitHub, meminta akun di server git mereka, atau mengirim patch atau bundel git lewat surel |
| Bantuan | Ruang obrolan pengembangan proyek; disarankan bertanya sejak dini |

Bandingkan dengan Qt (14.5.8): Qt memakai Gerrit dan footer `Fixes:`, `Pick-to:`, dan `Change-Id:`; Quickshell memakai awalan `lingkup: pesan` dan menerima pull request. **Satu perubahan yang sama ditulis berbeda menurut proyeknya**; itulah alasan butir «baca aturan proyek dulu».

**Rencana menerapkan metodologi** (contoh: menambah satu properti baca-saja pada pemutar media; **\[belum diuji lokal\]** karena tidak dibangun):

1. **Jalankan**: ikuti `BUILD.md`; bangun; jalankan tes yang ada; catat baseline (14.6.1).
2. **Petakan**: `rg -n 'class MprisPlayer' src/services/mpris` menemukan deklarasi di `player.hpp:87`; modul `Quickshell.Services.Mpris` berisi `player.*`, `watcher.*`, definisi D-Bus (`*.xml`), dan `module.md` **\[uji\]**.
3. **Telusuri**: jejak impor `QML_IMPORT_TRACE=1` pada konfigurasi QML yang minimal (14.6.3).
4. **Titik ekstensi**: properti baru pada `MprisPlayer` mengikuti pola `BINDABLE` yang sudah ada; ini perubahan tambahan, bukan penggantian (14.6.4).
5. **Terisolasi**: konfigurasi QML kecil yang hanya memuat modul itu (14.6.5).
6. **Patch kecil**: ikuti `clang-format`; satu properti dengan pola yang sama; komentar dokumen (14.6.6).
7. **Tes**: tes C++ bila fitur kompleks, sesuai aturan proyek (14.6.7).
8. **Dokumentasi dan review**: pesan `service/mpris: ...`, kirim lewat pull request, lengkapi catatan investigasi (14.6.8).

**Opsi lain untuk berlatih pada proyek nyata:**

| Cara | Kelebihan | Kekurangan | Kapan |
| --- | --- | --- | --- |
| Memetakan saja (ini) | Cepat; tanpa dependensi | Tidak ada bukti perilaku | Memilih proyek atau modul |
| Membangun dan menjalankan tes | Baseline nyata | Memerlukan dependensi sistem | Sebelum mengubah apa pun |
| Memperbaiki isu kecil yang berlabel pemula | Mendapat umpan balik pemilik | Perlu waktu dan akun | Latihan akhir kurikulum |
| Menulis modul sendiri di luar repositori | Tidak bergantung pada penerimaan | Tidak melatih proses review | Fitur khusus pribadi |

**Praktik terbaik:**

- Baca `README`, `BUILD`, dan `CONTRIBUTING` **sebelum** membaca kode.
- Tentukan **jenis proyek** (aplikasi atau toolkit) dari perbandingan C++ dan QML; itu menentukan bentuk peta.
- Cari **pola yang sudah ada** untuk hal yang akan Anda tambahkan (di sini properti bindable) dan tiru, bukan menciptakan ulang.
- Periksa berkas lisensi (di sini `LICENSE` dan `LICENSE-GPL`) sebelum memakai ulang kode.
- Pada proyek yang belum Anda bangun, tandai klaim perilaku sebagai **\[belum diuji lokal\]**.

**Kesalahan umum dan solusi:**

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Mencari `Main.qml` sebagai titik masuk | Proyek adalah toolkit C++ | Mulai dari `src/main.cpp` dan modul |
| Menambah fitur dengan gaya sendiri | Tidak membaca pola dan aturan proyek | Ikuti pola yang ada dan `CONTRIBUTING.md` |
| Pesan commit gaya Qt dikirim ke proyek lain | Aturan commit berbeda per proyek | Baca bagian «Commits» proyek itu |
| Menganggap tiap proyek memakai `QML_EXTENDED` | Anak tangga 6 tidak universal | Hitung makro registrasi dulu **\[uji\]** |
| Mengklaim «sudah teruji» tanpa membangun | Hanya membaca | Tandai **\[belum diuji lokal\]** |

**Referensi:** [Quickshell (mirror GitHub)](https://github.com/quickshell-mirror/quickshell) · [Defining QML Types from C++](https://doc.qt.io/qt-6/qtqml-cppintegration-definetypes.html)

---

### Terminologi esensial

| Istilah | Arti singkat |
| --- | --- |
| Proyek asing | Kode yang tidak Anda tulis, dengan pemilik dan aturan yang bukan milik Anda |
| Baseline | Keadaan terukur sebelum perubahan: bangun, jalan, tes, jumlah peringatan lint, status format |
| Definisi selesai | Daftar syarat penerimaan yang ditulis **sebelum** menulis kode |
| Titik ekstensi | Tempat perilaku atau tampilan dapat ditambah tanpa membongkar logika yang ada |
| Tangga invasivitas | Urutan titik ekstensi dari yang tidak menyentuh kode pemilik sampai yang mengubah logikanya |
| Operasi sekecil mungkin | Prinsip 14.1: menambah kemampuan dengan perubahan paling kecil |
| Contoh minimal terisolasi | Program terkecil yang masih memperlihatkan perilaku; untuk QML, dijalankan dengan `qml` |
| Harness | Kode pengait buatan Anda, di luar proyek, yang memuat komponen proyek |
| Tiruan (mock) | Pengganti sebuah batas (mis. model C++) dengan kontrak yang sama |
| `QML_IMPORT_TRACE` | Variabel lingkungan yang mencetak jejak impor modul |
| Merah, hijau | Tes ditulis lebih dulu dan gagal karena alasan yang benar, lalu dibuat lulus |
| Tes invarian | Tes yang memastikan sesuatu **tidak** berubah; boleh hijau sejak awal |
| Kebocoran keadaan | Keadaan global atau singleton yang tertinggal antar tes; diatasi dengan `cleanup()` |
| Patch kecil dan terfokus | Satu tujuan, default tidak berubah, antarmuka hanya bertambah, tanpa format ulang, tanpa peringatan lint baru |
| `git format-patch` dan `git am` | Membuat patch mandiri, dan menerapkannya di klon bersih untuk membuktikannya |
| Catatan investigasi | Dokumen tujuan, sumber data, UI, titik ekstensi, risiko, tes, hasil, dan celah |
| Peringatan lint baseline | Jumlah peringatan sebelum perubahan; patch tidak boleh menambahnya |
| Aturan kontribusi proyek | `CONTRIBUTING` dan sejenisnya: format, gaya commit, tes, cara mengirim |
| Toolkit dan aplikasi | Dibedakan dari perbandingan C++ dan QML; menentukan bentuk peta |
| Celah | Hal yang belum dicakup tes atau patch, diakui secara terbuka |

### Latihan 15 menit (dari kurikulum)

**Tugas.** Pilih proyek QML sumber terbuka kecil. Tambahkan satu fitur kecil (misalnya opsi tema tambahan) lengkap dengan tes dan catatan investigasi. Hasilkan patch yang rapi.

**Contoh jawaban:** seluruh Modul 14.6 adalah jawabannya, pada proyek lab `Catatan`. Gunakan rubrik di bawah untuk menilai latihan Anda sendiri; kolom kanan berisi hasil pada lab sebagai pembanding **\[uji\]**.

| Kriteria | Cara memeriksa | Hasil pada lab |
| --- | --- | --- |
| Baseline tercatat | Catatan baseline (14.6.1) | Commit `858bb5f`; tes 5 lulus; lint 6; format dicatat |
| Definisi selesai tertulis | Lima kriteria penerimaan | Ada, sebelum kode |
| Titik ekstensi dipilih dengan alasan | Tangga 8 anak tangga dan tiga kandidat | Properti di `Theme` (kandidat A) |
| Tes merah, lalu hijau | Log kedua fase | 3 lulus dan 4 gagal, lalu 7 dan 0 |
| Tes lama tetap hijau | Jalankan semua tes | `tst_notecard`: 5 dan 0 |
| Patch kecil | `git diff --stat` | Kode produksi 2 berkas, +7 dan -3 |
| Lint tidak bertambah | Hitung peringatan sebelum dan sesudah | 6 menjadi 6 |
| Format mengikuti gaya setempat | `qmlformat` pada baseline | Tidak ada format ulang |
| Patch mandiri | `git am` di klon bersih, lalu tes | Lulus |
| Catatan investigasi dan celah | Dokumen | Ada, termasuk celah kait `--gelap` |

**Kebiasaan lemah dan perbaikannya:**

| Kebiasaan lemah | Perbaikan |
| --- | --- |
| Mulai mengubah kode sebelum menjalankan proyek | Baseline dulu (14.6.1) |
| Menyalin komponen menjadi varian | Cari titik ekstensi yang membuat satu salinan cukup (14.6.4) |
| Tes yang tidak pernah merah | Jalankan sebelum patch dan baca alasan gagalnya (14.6.7) |
| Memformat ulang berkas yang tidak rapi | Ikuti gaya setempat; format hanya kode baru (14.6.6) |
| Mengirim tanpa catatan dan celah | Catatan investigasi dan deskripsi jujur (14.6.8) |

**Tantangan opsional:** (1) tambahkan kontrol UI untuk mengganti tema saat berjalan dan simpan pilihannya dengan `QSettings`, sebagai **patch terpisah** dari patch ini; (2) otomatiskan kait `--gelap` sebagai tes (harness ditambah tiruan model di dalam tes); (3) terapkan langkah 1 sampai 4 pada satu modul Quickshell pilihan Anda dan tulis catatan investigasinya.

### Cek pemahaman, dengan jawaban

1. **Mengapa contoh minimal terisolasi lebih cepat daripada men-debug langsung di aplikasi penuh?** Karena tidak ada kompilasi dan penautan C++, Anda mulai tepat dari titik yang relevan, keluarannya teks yang mudah diulang di skrip, tidak ada keadaan lain yang mengganggu, dan hasilnya dapat dilampirkan pada laporan bug. Pada lab: 0,07 sampai 0,08 detik lawan bangun ulang 2,4 sampai 4,0 detik **\[uji\]**; pada proyek besar selisihnya menit lawan detik.
2. **Mengapa baseline dicatat sebelum mengubah kode?** Agar «saya merusaknya» dapat dibedakan dari «sudah rusak sejak awal», dan agar patch dapat dibuktikan tidak menambah beban: lint 6 sebelum dan sesudah, tes lama tetap hijau. Contoh baseline yang tidak hijau: `tst_button.qml` upstream, 19 lulus dan 1 gagal (14.5.7).
3. **Apa itu tangga invasivitas, dan mengapa `Theme` dipilih?** Urutan titik ekstensi dari tanpa menyentuh kode pemilik sampai mengubah logikanya; pilih anak tangga terendah yang menutup kebutuhan semua pemakai. Seluruh warna berasal dari `Theme`, sehingga satu properti `gelap` di sana berlaku bagi semua: 7 baris ditambah dan 3 diubah pada 2 berkas, dibanding 52 baris duplikat bila komponen disalin **\[uji\]**.
4. **Mengapa tes ditulis merah dulu, dan apa arti «gagal karena alasan yang benar»?** Tes yang tidak pernah merah mungkin menguji hal yang salah. Pesan gagalnya harus menunjuk ketiadaan fitur (`gelap` bernilai `undefined`, palet masih `#fafafa`, piksel `255` bukan `31`), bukan salah ketik atau salah impor. Tes invarian (aksen tidak berubah) boleh hijau sejak awal **\[uji\]**.
5. **Mengapa tes tema membutuhkan `cleanup()`?** `Theme` adalah singleton, jadi `Theme.gelap = true` di satu tes masih berlaku di tes berikutnya. Tanpa `cleanup()`, hasilnya 5 lulus dan 2 gagal: `test_bawaan_terang` melihat `true` dan `test_piksel_kartu_mengikuti_tema` melihat piksel `31` **\[uji\]**.
6. **Mengapa `Qt.application.arguments.indexOf(...)` tidak dipilih?** Bekerja, tetapi menaikkan peringatan `qmllint` dari 6 menjadi 7. `Array.from(...).includes(...)` lint-netral (tetap 6) dan satu baris; prinsipnya: patch tidak boleh menambah beban bagi pemilik **\[uji\]**.
7. **Bagaimana membuktikan bahwa patch mandiri?** `git format-patch`, lalu `git am` pada klon bersih dari baseline, lalu jalankan tes. Itu membuktikan patch tidak bergantung pada berkas yang hanya ada di mesin Anda (harness, `build/`) **\[uji\]**.
8. **Apa yang berbeda bila proyeknya Quickshell, bukan Catatan?** Ia toolkit C++ (337 berkas C++, 16 berkas QML), punya 26 modul, tidak memakai `QML_EXTENDED` dan `QML_FOREIGN`, mewajibkan linter, menggunakan commit `lingkup[!]: pesan`, dan menerima pull request. Peta berpusat pada modul, dan aturan proyek dibaca **sebelum** kode **\[uji\]**.

### Jembatan ke modul berikutnya

- **14.7:** peta keputusan modul Qt, modul terakhir Fase 14. Pertanyaan «modul mana untuk kebutuhan apa?» dijawab dengan peta repositori (14.5.1) dan pengalaman memetakan proyek nyata (14.6.9); tangga invasivitas membantu memilih antara memperluas yang ada dan menambah modul baru.

### Catatan versi

| Hal | Keterangan | Sumber |
| --- | --- | --- |
| `QQmlApplicationEngine::objectCreationFailed` | Tersedia dan dipakai pada 6.4.2 | **\[uji\]** |
| `qt_add_qml_module` pada executable | Modul tertanam di biner; `build/Catatan/qmldir` berisi `prefer :/Catatan/` | **\[uji\]** |
| `Qt.application.arguments` dan `Array.from(...).includes(...)` | Bekerja pada 6.4.2; `indexOf` langsung pada `QStringList` memunculkan peringatan `qmllint` 6.4.2 | **\[uji\]** |
| Perilaku `qmllint` pada versi lebih baru | Belum diperiksa | **\[belum diuji lokal\]** |
| `grabImage` dengan `red`, `green`, `blue` | Bekerja pada `offscreen` dan backend software 6.4.2 | **\[uji\]** |
| `qmltestrunner -import` dengan `qmldir` di disk | Pola yang bekerja pada 6.4.2; `-import build` gagal (resource tertanam) | **\[uji\]** |
| Urutan fungsi tes di Qt Quick Test | Terlihat menurut abjad pada 6.4.2 | **\[uji\]** |
| Quickshell | Cabang `0.2`, versi 0.2.1 (2025-10-11); hitungan dan struktur dapat berbeda pada versi lain; tidak dibangun | **\[uji\]**, **\[belum diuji lokal\]** |
| Seluruh uji | Qt 6.4.2, Ubuntu 24.04, `offscreen` dan software, `qmllint` dan `qmlformat` 6.4.2 | **\[uji\]** |

### Referensi utama modul

[QML Modules](https://doc.qt.io/qt-6/qtqml-modules-topic.html) · [Defining QML Types from C++](https://doc.qt.io/qt-6/qtqml-cppintegration-definetypes.html) · [QML Import Statements](https://doc.qt.io/qt-6/qtqml-syntax-imports.html) · [Qt Quick Test](https://doc.qt.io/qt-6/qtquicktest-index.html) · [TestCase QML Type](https://doc.qt.io/qt-6/qml-qttest-testcase.html) · [QML Coding Conventions](https://doc.qt.io/qt-6/qml-codingconventions.html) · [git format-patch](https://git-scm.com/docs/git-format-patch) · [git am](https://git-scm.com/docs/git-am) · [Quickshell (mirror GitHub)](https://github.com/quickshell-mirror/quickshell)

---

*Anda kini dapat masuk ke proyek yang bukan milik Anda, menambah fitur dengan perubahan sekecil mungkin, dan membuktikannya dengan tes dan catatan. Terus berevolusi.*

**Status:** Modul 14.6 selesai. Menunggu konfirmasi Anda untuk melanjutkan ke **Modul 14.7 — Peta Keputusan Modul Qt**.

---

## Modul 14.7 — Peta Keputusan Modul Qt

Cara verifikasi modul ini: **\[uji\]** berarti saya jalankan di sandbox (Ubuntu 24.04, Qt 6.4.2 dari apt; sebagian memakai Qt 6.12.1 lewat PySide6), dengan layar virtual dan tanpa perangkat keras nyata. **\[dokumentasi\]** berarti bersumber dari dokumentasi atau halaman paket tanpa saya jalankan. Perintah khusus Arch belum diuji karena sandbox tidak memiliki pacman.

### Daftar isi modul

- 14.7.0 Lab: memeriksa keberadaan modul (TAMBAHAN)
- 14.7.1 Lima langkah menilai modul baru
- 14.7.2 Lisensi: LGPL, GPL, komersial, dan penautan
- 14.7.3 Bobot dependensi, diukur (TAMBAHAN)
- 14.7.4 Peta kebutuhan ke modul
- 14.7.5 Grafik: Qt Charts dan Qt Graphs
- 14.7.6 Posisi, sensor, media, dan perangkat
- 14.7.7 Komunikasi antarproses
- 14.7.8 Modul berat dan khusus
- 14.7.9 Qt for Python
- 14.7.10 Studi kasus: peta modul Quickshell (TAMBAHAN)
- 14.7.11 Peta keputusan akhir Fase 14 (TAMBAHAN)
- Penutup: terminologi, latihan, cek pemahaman, penutup fase, referensi

### Audit singkat sebelum memulai

Yang dibaca: entri «Modul 14.7 — Peta modul Qt lain dan cara memilih» di Kurikulum Edisi Revisi, judul 14.7 pada tabel status dokumen ini, dan janji yang dibuat Modul 14.1–14.6 untuk modul ini. Teks Fase 14 versi Anda untuk 14.7 tidak ada di percakapan ini; bila butirnya berbeda, kirim bagiannya agar saya selaraskan.

| # | Lokasi | Temuan | Tindakan |
| --- | --- | --- | --- |
| 1 | Judul | Edisi Revisi dan tabel status memakai judul berbeda | Memakai judul tabel status, isi mengikuti Edisi Revisi |
| 2 | Grafik dan bagan data | Qt Charts usang sejak Qt 6.10 | Graphs untuk proyek baru; Charts untuk merawat kode lama |
| 3 | Lokasi dan sensor | Qt Location tidak ada paketnya di Ubuntu 24.04; sensor bisa tampak aktif padahal datanya palsu | Dibahas di 14.7.4 dan 14.7.6 |
| 4 | Periksa lisensi | Daftar GPL pusat tidak memuat Charts; kolom lisensi paket Arch tidak per modul | Pemeriksaan berlapis di 14.7.2 |
| 5 | Latihan | Belum ada ukuran selesai | Ditambah kriteria dan contoh jawaban |

### Pembaruan daftar kurikulum Modul 14.7 (TAMBAHAN)

Baris siap-tempel untuk README:

```markdown
#### Modul 14.7 — Peta modul Qt lain dan cara memilih
- Lab: memeriksa keberadaan modul (CMake dan QML) (TAMBAHAN)
- Lima langkah menilai modul baru, dengan kartu modul
- Lisensi LGPL/GPL/komersial, penautan, pemeriksa lisensi
- Bobot dependensi: pustaka, memori, proses (TAMBAHAN)
- Peta kebutuhan ke modul dan contoh minimal
- Studi kasus Quickshell; peta keputusan akhir Fase 14 (TAMBAHAN)
```

### Deskripsi konkret dan peran dalam kurikulum

Peta singkat modul Qt di luar inti QML dan Qt Quick: kapan Anda perlu menyentuhnya, dan bagaimana menilainya sebelum bergantung padanya. Anda tidak diminta menghafal API-nya. Yang dilatih adalah cara mengambil keputusan, karena setiap modul baru membawa lisensi, paket yang harus terpasang di mesin pengguna, dan kadang proses tambahan. Ini modul penutup Fase 14.

### Konsep kunci dan filosofi

```text
kebutuhan
   |
[1] baca ikhtisar modul
[2] kenali tipe QML dan kelas C++ yang diekspos
[3] buat contoh minimal di luar proyek
[4] periksa batasan: lisensi, platform, bobot
      tidak lolos -> modul lain, proses terpisah, atau tanpa fitur itu
[5] integrasikan di balik antarmuka milik Anda
```

Tiga prinsip:

- **Modul adalah dependensi, bukan fitur gratis.** Ia harus dipasang, dimuat, diperbarui, dan lisensinya dipatuhi.
- **Periksa lisensi sebelum menulis kode**, bukan menjelang rilis, ketika mengganti modul sudah mahal.
- **Bungkus modul di balik antarmuka Anda** (komponen dari Modul 5.1 atau tipe C++ dari Fase 10), supaya bisa diganti. Peralihan Charts ke Graphs adalah contoh nyatanya.

### Hubungan dengan modul lain

| Arah | Modul | Hubungan |
| --- | --- | --- |
| Dari | 14.1.9 dan 14.2.7 | Peta keputusan tipe dan item kustom: cek modul resmi sebelum menulis sendiri |
| Dari | 14.3.6 | Lisensi pada penautan statis atau dinamis |
| Dari | 14.4 | Controls, Quick 3D, Charts: pertimbangan lisensi dan biaya |
| Dari | 14.5.1 | Peta repositori Qt untuk menemukan modul |
| Dari | 14.6.9 | Memetakan proyek nyata (Quickshell) |
| Ke | Jalur J0–J19 | Pendalaman JavaScript setelah jalur utama |

### 14.7.0 Lab: memeriksa keberadaan modul (TAMBAHAN)

**Apa dan mengapa.** Sebelum membaca API, pastikan modulnya ada pada versi Qt dan distro Anda. Modul di dokumentasi terbaru belum tentu ada di versi yang terpasang.

Di Arch Linux:

```bash
pacman -Ss '^qt6-'            # daftar paket modul
pacman -Si qt6-charts         # deskripsi dan dependensi
pacman -Ql qt6-charts | grep -E 'qmldir|Config\.cmake'
qmake6 -query QT_VERSION
```

Skrip `periksa_modul.sh`, yang tidak bergantung pada distro:

```bash
#!/usr/bin/env bash
# Pakai: periksa_modul.sh <KomponenCMake> [ImporQML]
komponen=$1; impor=$2
cmake_dir="$(qmake6 -query QT_INSTALL_LIBS)/cmake"
qml_dir="$(qmake6 -query QT_INSTALL_QML)"
ada() { [[ -f $1 ]] && echo ada || echo TIDAK-ADA; }
printf '%-18s cmake:%-10s' "$komponen" "$(ada "$cmake_dir/Qt6$komponen/Qt6${komponen}Config.cmake")"
[[ -n $impor ]] && printf 'qml:%-10s %s' "$(ada "$qml_dir/${impor//.//}/qmldir")" "$impor"
echo
```

Sebagian keluaran pada Qt 6.4.2 **\[uji\]**:

```text
Quick3D            cmake:ada       qml:ada        QtQuick3D
Charts             cmake:ada       qml:ada        QtCharts
Graphs             cmake:TIDAK-ADA qml:TIDAK-ADA  QtGraphs
Location           cmake:TIDAK-ADA qml:TIDAK-ADA  QtLocation
SerialPort         cmake:ada
Bluetooth          cmake:ada       qml:TIDAK-ADA  QtBluetooth
```

Cara membaca: Graphs dan Location tidak tersedia di instalasi ini, sedangkan Serial Port dan Bluetooth hanya punya API C++ (tanpa modul QML).

### 14.7.1 Lima langkah menilai modul baru

| Langkah | Yang dicari | Tanda berhenti |
| --- | --- | --- |
| 1. Baca ikhtisar | Tujuan, contoh resmi, status (usang atau pratinjau teknologi) | Ditandai usang, padahal proyek Anda baru |
| 2. Kenali tipe | Tipe QML dan kelas C++; apakah C++ wajib | Hanya ada API C++, proyek Anda hanya QML |
| 3. Contoh minimal | Satu berkas yang jalan, di luar proyek | Tidak jalan di platform sasaran |
| 4. Periksa batasan | Lisensi, platform, bobot | Lisensi bentrok atau bobot tidak sepadan |
| 5. Integrasikan | Di balik komponen atau kelas Anda; CMake, paket, dokumentasi | Kode lain mulai memanggil modul langsung |

Kartu modul, diisi untuk Qt Positioning:

```text
Modul        : Qt Positioning
Kebutuhan    : posisi dari penerima GPS atau log NMEA
Tipe QML     : PositionSource, PluginParameter
Kelas C++    : QGeoPositionInfoSource, QGeoCoordinate
CMake        : find_package(Qt6 REQUIRED COMPONENTS Positioning)
Paket (Arch) : qt6-positioning
Lisensi      : tidak ada di daftar khusus GPL (cek lagi halaman modul)
Platform     : bergantung plugin sumber posisi yang tersedia
Bobot        : +4 pustaka bersama, sekitar +1 MiB (14.7.3)
Contoh       : posisi.qml + jalur.nmea, 5 posisi terbaca (14.7.6)
Jangan pakai : bila koordinat hanya diketik pengguna; simpan sebagai angka
```

### 14.7.2 Lisensi: LGPL, GPL, komersial, dan penautan

Ini ringkasan teknis, bukan nasihat hukum. Untuk produk yang didistribusikan, mintalah pendapat ahli hukum.

| Pilihan | Artinya untuk aplikasi Anda |
| --- | --- |
| LGPLv3 (sebagian besar modul) | Kode Anda boleh tertutup bila syarat dipenuhi: pengguna dapat mengganti pustaka Qt, source Qt yang Anda pakai tersedia, teks lisensi dan pemberitahuan disertakan |
| GPL (sebagian modul) | Aplikasi yang didistribusikan bersama modul itu harus tersedia di bawah GPL |
| Komersial | Berbayar dari The Qt Company; kewajiban mengikuti kontrak |

Bagi pengguna sumber terbuka, halaman lisensi Qt 6.12 mencantumkan modul khusus GPL berikut **\[dokumentasi\]**: Canvas Painter, CoAP, Graphs, gRPC, HTTP Server, Lottie, MQTT, Network Authorization, Qml Compiler, Quick 3D, Quick 3D Physics, Quick Timeline, Virtual Keyboard, dan Wayland Compositor. Halaman modul **Qt Charts** dan **Qt Data Visualization** (keduanya usang) juga menyebut GPL atau komersial, walau tidak masuk daftar pusat. Pelajarannya: selalu buka halaman modulnya.

**Penautan** (janji Modul 14.3.6):

- **Dinamis**, bawaan paket distro: pengguna bisa mengganti `libQt6*.so`. Ini jalur paling sederhana untuk memenuhi LGPL.
- **Statis**: kewajiban bertambah. Anda harus memberi pengguna cara menautkan ulang dengan Qt versi mereka, dan aplikasi bisa ikut terkena LGPL.
- **Perangkat tertutup** (tertanam): LGPLv3 menuntut pengguna dapat memasang pustaka yang dimodifikasi di perangkat tersebut.

Cara memeriksa, berlapis: halaman modul (bagian Licenses), halaman lisensi pusat, lalu komponen pihak ketiga di dalam modul (misalnya Chromium pada WebEngine). Jangan mengandalkan kolom lisensi paket Arch: `qt6-graphs` mencantumkan GPL dan LGPL sekaligus, padahal modulnya khusus GPL **\[dokumentasi\]**.

**Pemeriksa lisensi** (TAMBAHAN), `cek_lisensi.py`:

```python
#!/usr/bin/env python3
"""Tandai modul Qt yang bagi pengguna sumber terbuka hanya GPL.
Pakai: cek_lisensi.py --qml FOLDER --biner BERKAS [BERKAS ...]
Alat bantu, bukan nasihat hukum."""
import argparse, json, re, subprocess, sys

GPL_PUSTAKA = ("CanvasPainter", "Charts", "Coap", "DataVisualization", "Graphs",
               "Grpc", "HttpServer", "Bodymovin", "Mqtt", "NetworkAuth", "QmlCompiler",
               "Quick3D", "QuickTimeline", "VirtualKeyboard", "WaylandCompositor")
GPL_IMPOR = ("QtCharts", "QtDataVisualization", "QtGraphs", "QtQuick3D",
             "QtQuick.Timeline", "QtQuick.VirtualKeyboard",
             "QtWayland.Compositor", "Qt.labs.lottieqt")

def qmake(kunci):
    return subprocess.check_output(["qmake6", "-query", kunci], text=True).strip()

def impor_qml(folder):
    alat = qmake("QT_INSTALL_LIBEXECS") + "/qmlimportscanner"
    hasil = subprocess.check_output(
        [alat, "-rootPath", folder, "-importPath", qmake("QT_INSTALL_QML")], text=True)
    return {m.get("name", "") for m in json.loads(hasil)}

def pustaka(biner):
    keluaran = subprocess.check_output(["ldd", biner], text=True)
    return set(re.findall(r"libQt6(\w+)\.so", keluaran))

p = argparse.ArgumentParser()
p.add_argument("--qml")
p.add_argument("--biner", nargs="*", default=[])
a = p.parse_args()

temuan = []
for b in a.biner:
    temuan += [f"pustaka tertaut  libQt6{n}  ({b})"
               for n in sorted(pustaka(b)) if n.startswith(GPL_PUSTAKA)]
if a.qml:
    temuan += [f"impor QML        {n}"
               for n in sorted(impor_qml(a.qml)) if n.startswith(GPL_IMPOR)]

if temuan:
    print("MODUL KHUSUS GPL DITEMUKAN:")
    print("\n".join("  " + t for t in temuan))
    sys.exit(1)
print("Tidak ada modul dari daftar GPL. (Plugin saat jalan tidak terperiksa.)")
```

Hasil pada dua proyek kecil **\[uji\]**: proyek yang memakai `ChartView` ditandai lewat `impor QML QtCharts` dengan kode keluar 1; proyek Quick + Controls lolos dengan kode keluar 0.

Ada jebakan penting: proyek Charts itu menautkan `Qt6::Charts` di CMake, tetapi `ldd` tidak menampilkannya. Tidak ada simbol C++ yang dipakai, sehingga linker membuang tautan itu, lalu QML memuat pluginnya saat jalan. Memeriksa biner saja akan meloloskannya. Baru setelah `main.cpp` memakai `QChart`, pustakanya muncul **\[uji\]**. Alat ini juga tidak menangkap plugin yang diaktifkan saat jalan, misalnya papan ketik virtual lewat `QT_IM_MODULE`.

### 14.7.3 Bobot dependensi, diukur (TAMBAHAN)

**Cara ukur.** Tiap berkas berisi `Window`, `Text`, dan satu objek dari modul yang diuji. Tiga detik setelah siap, dicatat jumlah proses, pustaka bersama yang termuat, dan PSS seluruh pohon proses. Angka adalah median tiga putaran di Qt 6.4.2 dengan layar virtual dan rendering CPU **\[uji\]**.

| Isi | Proses | Pustaka bersama | libQt6 | Memori (PSS) |
| --- | --- | --- | --- | --- |
| Dasar (Window + Text) | 1 | 140 | 12 | 131 MiB |
| Controls: Button | 1 | +9 | +3 | +6 MiB |
| Positioning: PositionSource | 1 | +4 | +2 | +1 MiB |
| Sensors: Accelerometer | 1 | +6 | +2 | +1 MiB |
| Remote Objects (impor saja) | 1 | +3 | +2 | +1 MiB |
| Multimedia: MediaPlayer + AudioOutput | 1 | +42 | +2 | +9 MiB |
| Charts: ChartView | 1 | +4 | +3 | +7 MiB |
| Quick 3D: satu kubus | 1 | +5 | +4 | +23 MiB |
| Virtual Keyboard: InputPanel | 1 | +15 | +4 | +14 MiB |
| Wayland Compositor (objek saja) | 1 | +3 | +1 | +2 MiB |
| WebEngine: about:blank | 4 | +29 | +4 | +146 MiB |

Angka mutlak akan berbeda di mesin Anda; bandingkan selisihnya. WebEngine menambah tiga proses dan lebih dari dua kali memori dasar. Multimedia menarik puluhan pustaka backend dan codec.

**Menunda biaya.** Letakkan impor modul berat di berkas QML terpisah, lalu muat dengan `Loader`. Dengan `active: false`, tidak satu pun pustaka Quick 3D termuat; dengan `active: true`, bertambah 4 libQt6 dan sekitar 23 MiB **\[uji\]**.

```qml
Loader {
    anchors.fill: parent
    active: tampilkan3D          // false = modul 3D belum dimuat
    source: "Tampilan3D.qml"     // berkas inilah yang mengimpor QtQuick3D
}
```

### 14.7.4 Peta kebutuhan ke modul

Nama paket adalah paket Arch **\[dokumentasi\]**. «Bukan khusus GPL» berarti modul tidak masuk daftar di 14.7.2; tetap buka halaman modulnya.

| Kebutuhan | CMake dan impor QML | Paket Arch | Lisensi sumber terbuka | Tidak perlu bila |
| --- | --- | --- | --- | --- |
| Grafis 3D | Quick3D, QtQuick3D | qt6-quick3d | GPL | Tampilan 2D cukup |
| Grafik data (baru) | Graphs, QtGraphs | qt6-graphs | GPL | Cukup beberapa batang dari Rectangle |
| Grafik data (lama) | Charts, QtCharts | qt6-charts | GPL, usang | Proyek baru |
| Konten web tertanam | WebEngineQuick, QtWebEngine | qt6-webengine | Bukan khusus GPL, membawa Chromium | Cukup membuka peramban lewat Qt.openUrlExternally |
| Audio dan video | Multimedia, QtMultimedia | qt6-multimedia, qt6-multimedia-ffmpeg | Bukan khusus GPL; periksa codec | Tidak ada media |
| Posisi | Positioning, QtPositioning | qt6-positioning | Bukan khusus GPL | Koordinat diketik pengguna |
| Peta | Location, QtLocation | qt6-location | Bukan khusus GPL; ikuti syarat penyedia peta | Cukup menampilkan angka koordinat |
| Sensor | Sensors, QtSensors | qt6-sensors | Bukan khusus GPL | Perangkat sasaran tanpa sensor |
| Port serial | SerialPort, hanya C++ | qt6-serialport | Bukan khusus GPL | Tidak ada perangkat serial |
| Bluetooth | Bluetooth, hanya C++ | qt6-connectivity | Bukan khusus GPL | Tidak ada perangkat Bluetooth |
| IPC | DBus atau Network (C++); RemoteObjects | qt6-base, qt6-remoteobjects | Bukan khusus GPL | Satu proses sudah cukup |
| Server Wayland sendiri | WaylandCompositor, QtWayland.Compositor | qt6-wayland | GPL | Anda hanya membuat klien atau shell |
| Skrip Python | PySide6 | pyside6 | LGPL atau GPL; modul mengikuti lisensinya sendiri | Tim tidak memakai Python |
| Papan ketik virtual | QtQuick.VirtualKeyboard | qt6-virtualkeyboard | GPL | Ada papan ketik fisik |

### 14.7.5 Grafik: Qt Charts dan Qt Graphs

Qt Charts usang sejak Qt 6.10 **\[dokumentasi\]**. Ada jebakan saat merawat kode lama: `ChartView` membutuhkan `QApplication`, bukan `QGuiApplication`. Dijalankan dengan `qml --apptype gui`, programnya langsung `Segmentation fault` (kode 139) di Qt 6.4.2 **\[uji\]**.

Contoh Qt Graphs, merender tanpa galat di Qt 6.12.1 dengan `QGuiApplication` **\[uji\]**:

```qml
import QtQuick
import QtGraphs

Item {
    width: 400; height: 300
    GraphsView {
        anchors.fill: parent
        axisX: ValueAxis { max: 3 }
        axisY: ValueAxis { max: 10 }
        LineSeries {
            XYPoint { x: 0; y: 1 }
            XYPoint { x: 1; y: 4 }
            XYPoint { x: 2; y: 3 }
            XYPoint { x: 3; y: 8 }
        }
    }
}
```

Warna garis bawaan sangat pucat pada hasil render, jadi atur warna seri atau tema sendiri. Qt Graphs tidak tersedia di Qt 6.4.2.

### 14.7.6 Posisi, sensor, media, dan perangkat

**Posisi dari berkas NMEA**, tanpa GPS. Lima posisi terbaca berurutan dan `valid` bernilai true **\[uji\]**.

```qml
import QtQuick
import QtPositioning

Item {
    PositionSource {
        name: "nmea"
        PluginParameter { name: "nmea.source"; value: Qt.resolvedUrl("jalur.nmea") }
        active: true
        onPositionChanged: {
            const k = position.coordinate
            console.log(k.latitude.toFixed(4), k.longitude.toFixed(4),
                        position.timestamp.toISOString())
        }
        onSourceErrorChanged: console.log("galat sumber:", sourceError)
    }
}
```

Isi `jalur.nmea` cukup beberapa pasang kalimat GGA dan RMC, misalnya:

```text
$GPGGA,030000.00,0612.0000,S,10648.0000,E,1,08,0.9,10.0,M,0.0,M,,*7C
$GPRMC,030000.00,A,0612.0000,S,10648.0000,E,0.5,45.0,290926,,,A*7C
```

**Sensor: aktif belum tentu nyata.** Di sandbox tanpa sensor apa pun, `Accelerometer` tetap `active: true`, `connectedToBackend: true`, dan memancarkan 209 perubahan dalam 2 detik. `identifier`-nya `dummy.accelerometer`: datanya palsu dari plugin dummy **\[uji\]**. Periksa `identifier` sebelum mempercayai pembacaan.

```qml
Accelerometer {
    id: akselerometer
    active: true
    readonly property bool palsu: identifier.startsWith("dummy.")
}
```

**Media.** Pada Qt 6.4.2 Ubuntu, backend bawaan gagal memutar WAV dengan galat «Could not determine type of stream» walaupun plugin GStreamer base dan good terpasang; penyebabnya belum saya telusuri. Dengan `QT_MEDIA_BACKEND=ffmpeg`, berkas termuat dan `duration` terbaca 1500 ms; pemutaran suara tidak teruji karena tidak ada perangkat audio **\[uji\]**. Selalu tangani galatnya:

```qml
MediaPlayer {
    id: pemutar
    source: Qt.resolvedUrl("nada.wav")
    audioOutput: AudioOutput {}
    onDurationChanged: console.log("durasi ms:", pemutar.duration)
    onErrorOccurred: (kode, teks) => console.warn("media:", kode, teks)
}
```

**Port serial** diuji dengan sepasang port virtual:

```bash
socat pty,raw,echo=0,link=/tmp/ttyA pty,raw,echo=0,link=/tmp/ttyB &
./serial /tmp/ttyA /tmp/ttyB
```

```cpp
QSerialPort a, b;
a.setPortName(app.arguments().at(1));
b.setPortName(app.arguments().at(2));
for (QSerialPort *p : {&a, &b}) {
    p->setBaudRate(QSerialPort::Baud115200);
    if (!p->open(QIODevice::ReadWrite)) { qCritical() << p->errorString(); return 1; }
}
QObject::connect(&b, &QSerialPort::readyRead, &app, [&] {
    if (!b.canReadLine()) return;          // data bisa datang sepotong-sepotong
    qInfo() << "B menerima" << b.readLine().trimmed();
    b.write("PONG\n");
});
QObject::connect(&a, &QSerialPort::readyRead, &app, [&] {
    if (!a.canReadLine()) return;
    qInfo() << "A menerima" << a.readLine().trimmed();
    app.quit();
});
a.write("PING\n");
```

PING dan PONG sampai, tetapi `QSerialPortInfo::availablePorts()` hanya mendaftar `/dev/ttyS0`: port virtual bisa dibuka lewat jalurnya walau tidak terdaftar **\[uji\]**. Jadi beri pengguna cara mengetik jalur port.

**Bluetooth.** Tanpa BlueZ, Qt memberi peringatan dan `QBluetoothLocalDevice::allDevices()` berisi 0 adaptor **\[uji\]**. Perlakukan «tidak ada adaptor» sebagai keadaan normal di UI.

### 14.7.7 Komunikasi antarproses

| Pilihan | Cocok untuk | Perhatikan |
| --- | --- | --- |
| QLocalSocket | Dua proses milik Anda, protokol sendiri | Anda merancang format dan batas pesan |
| Qt D-Bus | Integrasi layanan desktop Linux | Semua yang diekspor bisa dipanggil aplikasi lain di bus |
| Qt Remote Objects | Berbagi objek Qt (properti, signal, slot) antarproses | Kedua sisi memakai berkas .rep yang sama |

**QLocalSocket: batasi izin.** Tanpa opsi, soket dibuat berizin 755; dengan `UserAccessOption`, 700 **\[uji\]**.

```cpp
QLocalServer server;
server.setSocketOptions(QLocalServer::UserAccessOption);
server.listen(qEnvironmentVariable("XDG_RUNTIME_DIR") + "/lab147.sock");
```

**D-Bus: ekspor seperlunya.**

```cpp
class Hitung : public QObject {
    Q_OBJECT
    Q_CLASSINFO("D-Bus Interface", "org.contoh.Hitung")
public slots:
    Q_SCRIPTABLE int tambah(int a, int b) { return a + b; }
    void hapusSemua() { qWarning() << "hapusSemua() dipanggil dari luar"; }
};

// di main()
Hitung h;
auto bus = QDBusConnection::sessionBus();
bus.registerObject("/Hitung", &h, QDBusConnection::ExportScriptableSlots);
bus.registerService("org.contoh.Lab147");
```

```bash
dbus-send --session --print-reply --dest=org.contoh.Lab147 \
  /Hitung org.contoh.Hitung.tambah int32:2 int32:3       # int32 5
```

Dengan `ExportScriptableSlots`, panggilan ke `hapusSemua` ditolak (`UnknownMethod`). Dengan `ExportAllSlots`, panggilan itu benar-benar dijalankan **\[uji\]**.

**Remote Objects.**

```text
class Penghitung
{
    PROP(int nilai=0 READONLY)
    SLOT(void naik())
}
```

```cpp
// proses pemilik data
class Penghitung : public PenghitungSimpleSource {
    Q_OBJECT
public slots:
    void naik() override { setNilai(nilai() + 1); }
};
QRemoteObjectHost host(QUrl("local:lab147-ro"));
Penghitung sumber;
host.enableRemoting(&sumber);

// proses pemakai
QRemoteObjectNode node;
node.connectToNode(QUrl("local:lab147-ro"));
std::unique_ptr<PenghitungReplica> r(node.acquire<PenghitungReplica>());
if (r->waitForSource(3000))
    r->naik();
```

```cmake
set(CMAKE_INCLUDE_CURRENT_DIR ON)
find_package(Qt6 REQUIRED COMPONENTS Core RemoteObjects)
add_executable(ro ro.cpp)
qt6_add_repc_merged(ro penghitung.rep)
target_link_libraries(ro PRIVATE Qt6::Core Qt6::RemoteObjects)
```

Replika naik dari 0 ke 3 lewat proses lain **\[uji\]**. Tanpa `CMAKE_INCLUDE_CURRENT_DIR`, build di Qt 6.4.2 gagal karena `rep_penghitung_merged.h` tidak ditemukan **\[uji\]**. Contoh ini tanpa autentikasi; jangan membuka alamat `tcp:` di jaringan yang tidak Anda percayai.

### 14.7.8 Modul berat dan khusus

**Quick 3D.** Satu kubus sudah cukup untuk memastikan rantai render bekerja. Hasil tangkapan: piksel tengah berwarna kemerahan, pojok hitam **\[uji\]**.

```qml
View3D {
    anchors.fill: parent
    environment: SceneEnvironment { backgroundMode: SceneEnvironment.Color; clearColor: "black" }
    PerspectiveCamera { z: 300 }
    DirectionalLight { }
    Model {
        source: "#Cube"
        eulerRotation: Qt.vector3d(30, 45, 0)
        materials: PrincipledMaterial { baseColor: "tomato" }
    }
}
```

**WebEngine.**

```qml
WebEngineView {
    anchors.fill: parent
    onLoadingChanged: function (info) {
        if (info.status === WebEngineView.LoadSucceededStatus)
            runJavaScript("document.title", function (judul) { console.log(judul) })
    }
    Component.onCompleted: loadHtml("<title>Halo dari Chromium</title><p>uji</p>")
}
```

Pada paket Ubuntu 24.04, mesinnya melaporkan diri sebagai Chrome/102 **\[uji\]**. Untuk menampilkan konten dari internet, pastikan versi Qt Anda masih menerima tambalan keamanan. Sandbox ini berjalan sebagai root sehingga perlu `--no-sandbox`; jangan meniru itu di aplikasi nyata.

**Virtual Keyboard.** `InputPanel` gagal dimuat sampai paket QML `Qt.labs.folderlistmodel` dipasang, sebuah dependensi ikutan yang tidak terlihat dari impor Anda **\[uji\]**. Uji aplikasi di mesin bersih sebelum rilis.

**Wayland Compositor (belum berhasil diuji).** Diperlukan hanya bila Anda membuat komposer sendiri. Di layar virtual tanpa GPU, komposer berhenti dengan pesan bahwa ekstensi `EGL_WL_bind_wayland_display` tidak ada **\[uji\]**, jadi kode berikut perlu Anda jalankan di mesin nyata:

```qml
import QtQuick
import QtQuick.Window
import QtWayland.Compositor
import QtWayland.Compositor.XdgShell

WaylandCompositor {
    socketName: "lab147-wl"
    WaylandOutput {
        sizeFollowsWindow: true
        window: Window {
            width: 400; height: 300; visible: true
            Repeater {
                model: daftar
                delegate: ShellSurfaceItem { shellSurface: model.permukaan }
            }
        }
    }
    XdgShell {
        onToplevelCreated: function (toplevel, xdgSurface) {
            daftar.append({ permukaan: xdgSurface })
        }
    }
    ListModel { id: daftar }
}
```

Sebagai klien, aplikasi Qt membutuhkan paket `qt6-wayland`; tanpanya muncul «Could not find the Qt platform plugin wayland» **\[uji\]**.

### 14.7.9 Qt for Python

```python
import sys
from pathlib import Path
from PySide6.QtCore import QObject, Property, Signal, Slot
from PySide6.QtGui import QGuiApplication
from PySide6.QtQml import QQmlApplicationEngine, QmlElement

QML_IMPORT_NAME = "Lab147"
QML_IMPORT_MAJOR_VERSION = 1

@QmlElement
class Penghitung(QObject):
    nilaiBerubah = Signal()

    def __init__(self, parent=None):
        super().__init__(parent)
        self._nilai = 0

    @Property(int, notify=nilaiBerubah)
    def nilai(self):
        return self._nilai

    @Slot()
    def naik(self):
        self._nilai += 1
        self.nilaiBerubah.emit()

app = QGuiApplication(sys.argv)
engine = QQmlApplicationEngine()
engine.load(Path(__file__).with_name("Main.qml"))
sys.exit(app.exec() if engine.rootObjects() else 1)
```

```qml
import QtQuick
import Lab147

Item {
    Penghitung { id: p; onNilaiBerubah: console.log("QML melihat nilai:", nilai) }
    Timer { interval: 100; running: true; onTriggered: { p.naik(); p.naik(); Qt.quit() } }
}
```

QML melihat nilai 1 lalu 2 dengan PySide6 6.12.1 **\[uji\]**. Di Ubuntu, menampilkan jendela lewat X11 juga membutuhkan paket sistem `libxcb-cursor0` **\[uji\]**.

### 14.7.10 Studi kasus: peta modul Quickshell (TAMBAHAN)

Dari `CMakeLists.txt` Quickshell pada commit 9b0f339 (21 Oktober 2026) **\[uji\]**:

| Kelompok | Modul Qt |
| --- | --- |
| Inti | Gui, Qml, Quick, QuickControls2, Widgets, ShaderTools |
| API privat | QuickPrivate, WaylandClientPrivate |
| Sesuai fitur yang dinyalakan | WaylandClient, DBus, Network, Test |

Tiga pelajaran:

- Sebuah shell Wayland adalah **klien**, sehingga memakai Wayland Client, bukan Wayland Compositor.
- API privat terikat pada versi Qt tertentu. Setelah Qt ditingkatkan, proyek seperti ini perlu dibangun ulang dan bisa rusak.
- Tidak satu pun modul dari daftar khusus GPL pada 14.7.2 muncul di situ. Proyeknya menyertakan berkas lisensi LGPLv3 dan GPL.

### 14.7.11 Peta keputusan akhir Fase 14 (TAMBAHAN)

```text
ada kebutuhan baru
 |
 |- bisa dengan Qt Quick / Controls yang sudah ada?  -> pakai itu
 |- cukup tipe atau item kustom?                     -> peta 14.1.9 dan 14.2.7
 |- ada modul Qt resmi?
 |     ada di versi dan distro sasaran?  (periksa_modul.sh)
 |     lisensinya cocok?                 (halaman modul, cek_lisensi.py)
 |     bobotnya sepadan?                 (14.7.3, muat dengan Loader)
 |     ya semua -> bungkus di komponen atau kelas milik Anda
 |- tidak ada atau tidak lolos
       pustaka lain di balik tipe C++ (Fase 10), atau
       proses terpisah lewat IPC (14.7.7), atau
       tunda fiturnya
```

Di proyek orang lain, gabungkan dengan tangga invasivitas pada 14.6.4: perluas yang sudah ada sebelum menambah dependensi baru.

### Terminologi esensial

| Istilah | Arti singkat |
| --- | --- |
| Dependensi ikutan | Paket yang dibutuhkan oleh dependensi Anda, bukan diimpor langsung |
| PSS | Ukuran memori yang membagi rata halaman bersama antarproses |
| API privat | Bagian internal Qt tanpa jaminan kompatibilitas |
| IPC | Komunikasi antarproses |
| Komposer | Server Wayland yang menyusun jendela klien ke layar |

### Latihan 15 menit (dari kurikulum)

Pilih satu modul dari tabel 14.7.4, buat contoh minimal satu halaman, lalu tulis catatan: apa yang dibutuhkan, batasannya, dan kapan Anda memilih tidak memakainya.

Selesai bila: contohnya jalan dengan satu perintah, kartu modul terisi, dan ada satu kalimat «jangan pakai bila». Contoh jawaban: Qt Positioning. Jalankan `qml posisi.qml` dengan `jalur.nmea` di folder yang sama, lalu isi kartu seperti di 14.7.1.

### Cek pemahaman, dengan jawaban

1. **Apa lima langkah sebelum bergantung pada modul Qt yang belum dikenal?** Baca ikhtisar, kenali tipe QML dan kelas C++, buat contoh minimal, periksa batasan (lisensi, platform, bobot), baru integrasikan.
2. **Mengapa `ldd` saja tidak cukup untuk memeriksa lisensi aplikasi QML?** Plugin QML dimuat saat jalan, dan tautan C++ yang tidak dipakai dibuang linker.
3. **Sensor berstatus aktif dan angkanya mengalir. Sudah pasti dari perangkat keras?** Belum; periksa `identifier`, bisa jadi plugin dummy.
4. **Bagaimana menunda biaya modul berat?** Taruh impornya di berkas terpisah dan muat dengan `Loader`, atau pindahkan ke proses lain.

### Penutup Fase 14

Anda sudah melewati tipe kustom (14.1), item dan scene graph (14.2), plugin (14.3), pustaka UI (14.4), membaca source Qt (14.5), menambah fitur di proyek asing (14.6), dan memilih modul (14.7). Langkah berikut yang tersedia di Kurikulum Edisi Revisi adalah Jalur Pendalaman JavaScript dalam QML (J0–J19). Saya tidak melanjutkannya sebelum Anda mengonfirmasi.

### Catatan versi

| Hal | Catatan |
| --- | --- |
| Qt Charts | Usang sejak 6.10 |
| Qt Graphs, Qt Location | Tidak ada di instalasi Qt 6.4.2 yang diuji; ada paketnya di Arch |
| Multimedia | Backend bawaan berbeda antar-versi dan distro |
| WebEngine | Versi Chromium mengikuti versi Qt |
| Remote Objects | Di 6.4.2 perlu `CMAKE_INCLUDE_CURRENT_DIR` |

### Referensi utama modul

- [Qt Licensing](https://doc.qt.io/qt-6/licensing.html)
- [Kewajiban LGPL dan GPL](https://www.qt.io/development/open-source-lgpl-obligations)
- [Qt Charts](https://doc.qt.io/qt-6.12/qtcharts-index.html)
- [Plugin peta OSM](https://doc.qt.io/qt-6/location-plugin-osm.html)
- [Lisensi Qt WebEngine](https://doc.qt.io/qt-6/qtwebengine-licensing.html)
- [Grup paket qt6 di Arch](https://archlinux.org/groups/x86_64/qt6/)

**Status:** Modul 14.7 selesai, sehingga Fase 14 selesai.

> - **[⬆️ Ke Atas](#)**
> - **[⬅️ Sebelumnya][sebelumnya]**
> - **[📚 Kurikulum][kurikulum]**
> - **[🏠 Home][domain]**

[domain]: ../../../../../../README.md
[kurikulum]: ../qml.md
[sebelumnya]: ../bagian-14/README.md
[selanjutnya]: ../bagian-16/README.md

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

