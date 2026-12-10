# Fase 14 — Mastery · Materi Qt 6 QML

*Disusun bertahap: satu modul per giliran, lalu menunggu konfirmasi Anda. Dokumen ini hidup — modul berikutnya ditambahkan di bagian bawah.*

**Cara verifikasi.** Seluruh contoh C++/QML Modul 14.1 saya kompilasi dan jalankan di sandbox (Ubuntu 24.04, **Qt 6.4.2**, CMake + Ninja, `QT_QPA_PLATFORM=offscreen`) lewat skrip uji otomatis berisi puluhan pemeriksaan. Label yang dipakai: **\[uji\]** = perilaku yang saya amati langsung; **\[dok\]** = dinyatakan dokumentasi resmi Qt (versi 6.12); **\[belum diuji lokal\]** = butuh Qt ≥ 6.5, sintaksnya diambil dari dokumentasi. Di Arch Linux Anda kemungkinan memakai Qt lebih baru daripada sandbox ini — cek dengan `pacman -Q qt6-declarative`.

## Status Fase 14

<details>
  <summary>📃 Daftar Isi</summary>

---
| Modul | Judul | Status |
| --- | --- | --- |
| 14.1 | Tipe Kustom Tingkat Lanjut | selesai (dokumen ini) |
| 14.2 | QQuickItem Kustom dan Scene Graph | menunggu konfirmasi |
| 14.3 | Plugin dan Arsitektur Modular | belum |
| 14.4 | Membangun Pustaka UI dan Design System | belum |
| 14.5 | Membaca dan Belajar dari Source Qt | belum |
| 14.6 | Menambah Fitur pada Proyek Asing (baru) | belum |
| 14.7 | Peta Keputusan Modul Qt (baru) | belum |

</details>

---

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

**Status:** Modul 14.1 selesai.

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

