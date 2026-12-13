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
| 14.2 | QQuickItem Kustom dan Scene Graph | selesai (dokumen ini) |
| 14.3 | Plugin dan Arsitektur Modular | selesai (dokumen ini) |
| 14.4 | Membangun Pustaka UI dan Design System | menunggu konfirmasi |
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

