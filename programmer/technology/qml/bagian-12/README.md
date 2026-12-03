# Materi Qt 6 QML — Fase 11: Rendering dan Performa

*Disusun bertahap per modul; setiap modul baru ditambahkan di bawah modul sebelumnya. Dasar teknis: dokumentasi resmi Qt 6.12 (diperiksa 1 Desember 2026) dan paket Arch Linux. Status: seluruh Fase 11 (Modul 11.1 sampai 11.5) selesai.*

## Peta Fase 11

| Modul | Judul | Status |
| --- | --- | --- |
| 11.1 | Scene Graph dan Render Loop | **Selesai** (di bawah) |
| 11.2 | Backend Grafis (RHI) dan Renderer Software | **Selesai** (di bawah) |
| 11.3 | Shader dan Efek Kustom | **Selesai** (di bawah) |
| 11.4 | Profiling dan Optimasi | **Selesai** (di bawah) |
| 11.5 | Kompilasi QML (baru) | **Selesai** (di bawah) |

Aturan utama fase ini: **ukur dulu, baru ubah.** Angka yang bergantung pada mesin Anda ditandai *\[ukur\]*, karena hasilnya berbeda antar perangkat keras, versi Qt, dan driver. Contoh keluaran di materi ini hanyalah ilustrasi bentuk, bukan hasil pengukuran.

## Audit Kurikulum (Fase 11, fokus Modul 11.1)

Metode: teks kurikulum dibandingkan dengan halaman resmi Qt 6.12 (Scene Graph, Default Renderer, Performance, Animator, FrameAnimation) dan daftar berkas paket `qt6-declarative` di Arch. Modul 11.2 sampai 11.5 diaudit pada gilirannya masing-masing.

| # | Temuan | Tindakan di materi |
| --- | --- | --- |
| A1 | Kurikulum memakai `qml Main.qml`, tetapi paket `qt6-declarative` di Arch memasang `qml6` di `/usr/bin`, bukan `qml`. | Semua perintah memakai `qml6`. Disarankan mengganti `qml` menjadi `qml6` di seluruh Fase 11 pada README. |
| A2 | 11.1.3 (render loop) memakai istilah polish dan sync yang baru diajarkan di 11.1.4. | Urutan ditukar: 11.1.3 Polish dan sync, 11.1.4 Render loop. |
| A3 | Kalimat “hanya di momen sync kedua thread bersentuhan” benar untuk interaksi Item dan node (dokumentasi menyebutnya satu-satunya saat keduanya berinteraksi), tetapi belum memuat pesan antar-thread, tekanan balik (back-pressure) vsync, dan fakta bahwa loop `basic` hanya punya satu thread. | Nuansa ditambahkan di 11.1.3, 11.1.4, dan jawaban Cek pemahaman. |
| A4 | Diagram kurikulum menaruh sync di jalur Thread GUI. Menurut dokumentasi, polish berjalan di thread GUI, sedangkan sync (`updatePaintNode`) dijalankan thread render selagi thread GUI diblokir. | Diagram dikoreksi di 11.1.3. |
| A5 | Animator tidak diajarkan di 11.1, padahal tabel 11.4 menyuruh “pakai animator”, dan hubungan Animator dengan thread render adalah akibat praktis terbesar dari loop `threaded`. | TAMBAHAN 11.1.7. |
| A6 | Tidak ada sub-bagian yang mengajarkan cara mengukur frame time. Latihan “catat jumlah batch” ambigu karena `QSG_VISUALIZE=batches` tidak mencetak angka. | 11.1.5 diperluas; latihan diberi protokol tiga konfigurasi dengan angka dari `QSG_RENDERER_DEBUG=render`. |
| A7 | Texture atlas, mutability group (Qt 6.12), dan antialiasing sebagai penentu batching belum tercakup. | Masuk ke 11.1.2 dan 11.1.6. |
| A8 | Belum ada jembatan ke C++, padahal Fase 10 selesai dan `updatePaintNode` adalah titik temu Item dan node. | TAMBAHAN 11.1.8 (opsional). |
| A9 | Fitur berversi: `FrameAnimation` sejak Qt 6.4, `QSG_USE_SIMPLE_ANIMATION_DRIVER` sejak 6.5, `mutabilityGroup` sejak 6.12. | Setiap fitur ditandai versinya; cek dengan `pacman -Q qt6-declarative`. |

<details>
  <summary>📃 Daftar Isi</summary>

---

### Daftar Modul 11.1 yang diperbarui (usulan untuk README)

```text
Modul 11.1 — Scene Graph dan Render Loop
  11.1.1 Dari item ke node
  11.1.2 Batching dan hal yang memecahkannya     [+ texture atlas, mutability group]
  11.1.3 Polish dan sync                          [urutan baru]
  11.1.4 Render loop basic dan threaded           [urutan baru; + animation driver, vsync]
  11.1.5 Visualisasi dan pengukuran               [diperluas]
  11.1.6 Layer, clip, dan opacity                 [+ opak vs translusen, antialiasing]
  11.1.7 Animator dan thread render               [TAMBAHAN]
  11.1.8 Mengintip dari C++: updatePaintNode      [TAMBAHAN, opsional]
```

---

## Modul 11.1 — Scene Graph dan Render Loop

### Daftar isi modul

1. Peran dalam kurikulum dan prasyarat
2. Persiapan laboratorium di Arch Linux (termasuk Lab A)
3. 11.1.1 Dari item ke node
4. 11.1.2 Batching dan hal yang memecahkannya
5. 11.1.3 Polish dan sync
6. 11.1.4 Render loop `basic` dan `threaded`
7. 11.1.5 Visualisasi dan pengukuran
8. 11.1.6 Layer, clip, dan opacity
9. 11.1.7 (TAMBAHAN) Animator dan thread render
10. 11.1.8 (TAMBAHAN, opsional) Mengintip dari C++: `updatePaintNode`
11. Terminologi esensial, hubungan dengan modul lain, latihan 15 menit, cek pemahaman, kesalahan umum, referensi

---

</details>

### Peran dalam kurikulum dan prasyarat

Fase 1 sampai 10 mengajarkan cara *menulis* aplikasi Qt Quick. Fase 11 mengajarkan cara *kerja layar di bawahnya*: mengapa aplikasi mulus atau tersendat, dan bagaimana membuktikannya dengan data. Modul 11.1 adalah fondasinya. Tanpa model mental “siapa membuat frame, kapan, dan apa yang mahal”, Modul 11.2 (backend grafis), 11.3 (shader), 11.4 (profiling), dan 11.5 (kompilasi) hanya akan terasa seperti kumpulan trik.

**Analogi dapur restoran** (untuk siapa pun, tanpa latar IT):

- **Thread GUI = pelayan.** Menerima pesanan (klik, ketikan, animasi) dan menulis nota (state QML: properti dan binding).
- **Thread render = koki.** Memasak berdasarkan *salinan* nota, bukan nota asli.
- **Sync = serah-terima nota.** Hanya saat inilah pelayan dan koki bertemu; selama serah-terima, pelayan berhenti sejenak.
- **Batching = memasak sekaligus.** Koki menggabung pesanan serupa dalam satu panci (satu *draw call*), bukan satu panci per pesanan.
- **Vsync = bel pengantaran** yang berbunyi tiap 16,67 ms pada layar 60 Hz. Hidangan yang telat harus menunggu bel berikutnya: itulah *frame terlewat*.

**Prasyarat:** Modul 4.1 dan 4.2 (Item, primitif visual, `z`), 6.2 (animasi), 7.2 (View dan delegate), 10.7 (threading; thread render adalah thread lain lagi), dan untuk 11.1.8 Modul 10.3 dan 10.4 (registrasi tipe C++).

### Persiapan laboratorium di Arch Linux

**Langkah 1: cek versi dan nama executable.**

```bash
pacman -Q qt6-base qt6-declarative
command -v qml6 || pacman -Ql qt6-declarative | grep '/bin/qml'
```

- `pacman -Q` = *query*: tampilkan versi paket yang terpasang. `qt6-base` = inti Qt; `qt6-declarative` = QML dan Qt Quick (berisi `qml6`).
- `command -v qml6` = cetak lokasi `qml6` bila ada di PATH; bila tidak ada, perintah gagal.
- `||` = operator “atau”: perintah sesudahnya hanya dijalankan bila yang sebelumnya gagal.
- `pacman -Ql ... | grep '/bin/qml'` = daftar semua berkas paket (`-Ql`), dipipa (`|`) ke `grep` yang hanya meloloskan baris berisi `/bin/qml`.
- Menurut daftar berkas paket di Arch, `qml6` berada di `/usr/bin`. Jika di mesin Anda `qml` (tanpa angka) sudah berfungsi lewat alias atau PATH, ganti `qml6` dengan `qml` di seluruh materi.
- Fitur bertanda Qt 6.12 memerlukan versi itu atau lebih baru. Arch dapat menyediakan 6.11.x di repo stabil dan 6.12.x di repo pengujian; periksa versi Anda sebelum mencoba `mutabilityGroup`.

**Langkah 2 (opsional): alat bantu.**

```bash
sudo pacman -S --needed qt6-wayland mesa-utils vulkan-tools htop nvtop gammaray
```

- `--needed` = lewati paket yang sudah terpasang.
- `qt6-wayland` = plugin platform Wayland untuk Qt. `mesa-utils` = `glxinfo` (info OpenGL). `vulkan-tools` = `vulkaninfo`. `htop` = pemantau proses (bisa melihat thread). `nvtop` = pemantau GPU berbasis terminal. `gammaray` = inspektur internal aplikasi Qt (GUI, opsional).
- Memilih platform: awali perintah dengan `QT_QPA_PLATFORM=wayland` atau `QT_QPA_PLATFORM=xcb`. `xcb` berarti X11 atau XWayland; `wayland` memerlukan `qt6-wayland`.

**Langkah 3: folder lab.**

```bash
mkdir -p ~/lab/fase11 && cd ~/lab/fase11
```

- `mkdir -p` = buat folder beserta induknya, tanpa galat bila sudah ada. `&&` = jalankan perintah berikutnya hanya bila yang sebelumnya sukses. `cd` = pindah ke folder itu. `~` = folder rumah Anda.

**Lab A: layar daftar dengan tiga mode clip.** Dipakai di 11.1.2, 11.1.5, 11.1.6, dan Latihan. Simpan sebagai `Main.qml`:

```qml
pragma ComponentBehavior: Bound
import QtQuick

Window {
    id: root
    width: 420
    height: 720
    visible: true
    color: '#0e1116'

    // 0 = tanpa clip, 1 = clip di ListView, 2 = clip di setiap delegate
    property int mode: 0
    title: 'Mode ' + mode + '  (tekan 0, 1, atau 2)'

    Shortcut { sequence: '0'; onActivated: root.mode = 0 }
    Shortcut { sequence: '1'; onActivated: root.mode = 1 }
    Shortcut { sequence: '2'; onActivated: root.mode = 2 }

    ListView {
        anchors.fill: parent
        anchors.margins: 12
        spacing: 8
        model: 60
        clip: root.mode === 1

        delegate: Rectangle {
            id: baris
            required property int index
            width: ListView.view.width
            height: 56
            color: baris.index % 2 ? '#1c2430' : '#212c3a'
            clip: root.mode === 2

            Text {
                anchors.centerIn: parent
                text: 'Baris ' + baris.index
                color: '#e6edf3'
                font.pixelSize: 18
            }
        }
    }
}
```

| Kode | Arti |
| --- | --- |
| `pragma ComponentBehavior: Bound` | aturan dokumen QML: delegate boleh merujuk `id` di luar komponennya (`root`) secara aman dan terketik; wajib bila delegate memakai `required property` |
| `import QtQuick` | memuat modul Qt Quick: `Window`, `ListView`, `Rectangle`, `Text`, `Shortcut` |
| `Window { ... }` | jendela tingkat atas; `id: root` memberinya nama agar bisa dirujuk |
| `width`, `height`, `visible: true` | ukuran dalam piksel logis dan perintah menampilkan jendela |
| `color: '#0e1116'` | warna latar jendela. Dokumentasi menyarankan warna latar polos lewat jendela, bukan Rectangle akar |
| `property int mode: 0` | properti buatan sendiri bertipe bilangan bulat; nilai 0, 1, 2 memilih konfigurasi clip |
| `title: 'Mode ' + mode + ...` | binding: judul jendela mengikuti `mode`, sehingga tidak perlu menambah elemen (node) ke scene |
| `Shortcut { sequence: '0'; onActivated: ... }` | pintasan keyboard global jendela; menekan tombol 0, 1, atau 2 mengubah `mode` |
| `ListView { ... }` | daftar yang hanya membuat delegate untuk baris yang terlihat (Modul 7.2) |
| `anchors.fill: parent`, `anchors.margins: 12` | penuhi induk, sisakan 12 piksel di tiap sisi |
| `spacing: 8` | jarak 8 piksel antarbaris |
| `model: 60` | model berupa bilangan: 60 baris; tiap delegate menerima `index` |
| `clip: root.mode === 1` | clip hanya di ListView pada mode 1 (`===` = sama persis) |
| `delegate: Rectangle { ... }` | cetakan satu baris, dibuat ulang untuk tiap baris |
| `required property int index` | delegate wajib menerima `index` dari model (gaya Qt 6, ramah kompilasi) |
| `width: ListView.view.width` | lebar baris = lebar ListView, lewat properti terlampir `ListView.view` |
| `height: 56` | tinggi tetap; sengaja tanpa binding rumit |
| `color: baris.index % 2 ? ... : ...` | warna selang-seling; semuanya **opak** |
| `clip: root.mode === 2` | clip di tiap delegate hanya pada mode 2: pemecah batching yang akan kita ukur |
| `Text { anchors.centerIn: parent ... }` | teks di tengah baris; teks digambar lewat pass alpha |

Jalankan dan amati:

```bash
cd ~/lab/fase11
QSG_VISUALIZE=batches qml6 Main.qml
QSG_RENDERER_DEBUG=render qml6 Main.qml 2>&1 | grep --line-buffered -E 'Opaque:|Alpha:'
```

- `QSG_VISUALIZE=batches` di depan perintah = variabel lingkungan yang hanya berlaku untuk proses ini. `QSG` = *Qt Scene Graph*.
- `2>&1` = alihkan galat/debug (aliran 2) ke keluaran biasa (aliran 1), karena pesan debug Qt keluar lewat stderr.
- `| grep --line-buffered -E '...'` = saring baris dengan pola regex (`-E`), cetak langsung per baris (`--line-buffered`). Pola `Opaque:|Alpha:` meloloskan baris ringkasan jumlah node dan batch.
- Tekan 0, 1, 2 dan gulirkan daftar dengan roda mouse. Di mode 0, baris yang bergulir keluar menimpa margin 12 px: itulah harga tanpa clip.
- Yang diharapkan (verifikasi sendiri): mode 0 dan 1 menghasilkan sedikit warna batch; mode 2 menghasilkan jauh lebih banyak batch. Angka persisnya *\[ukur\]*.

---

### 11.1.1 Dari item ke node

**Mini-daftar isi:** dua pohon, bukan satu · jenis node · geometri dan material · urutan visual dan urutan gambar · memeriksa dari terminal · alternatif · tips dan kesalahan umum.

#### Konsep kunci dan filosofi

QML yang Anda tulis membangun **pohon Item**: objek `QQuickItem` yang hidup di thread GUI. Qt lalu menurunkan darinya **pohon node** (*scene graph*): struktur data ringkas yang sudah *lengkap* untuk menggambar satu frame. Dokumentasi menekankan dua hal: node **tidak berisi kode menggambar** (tidak ada fungsi `paint()` virtual), dan pohon node tidak memegang rujukan balik ke Item. Karena itu renderer bebas mengatur ulang, menggabung, dan menyimpan data di GPU tanpa bertanya kepada Item.

Filosofinya: pisahkan **apa** yang tampil (Item, deklaratif) dari **bagaimana** menggambarnya (node dan renderer). Pola ini disebut *retained mode*: adegan disimpan antar-frame, hanya bagian yang berubah yang diperbarui, dan seluruh adegan diketahui sebelum menggambar. Lawannya *immediate mode* (seperti `QPainter`): setiap repaint menerbitkan ulang semua perintah gambar, sehingga penggambar tak pernah tahu gambaran utuh. Contoh dokumentasi: daftar 10 baris dengan latar, ikon, dan teks butuh sekitar 30 draw call secara tradisional, tetapi hanya 3 bila primitif sejenis dikelompokkan.

*Analogi non-IT:* Item adalah **naskah** sandiwara; pohon node adalah **denah panggung** yang sudah memuat posisi tiap properti. Petugas panggung tak perlu membaca naskah lagi, cukup mengikuti denah, dan karena denahnya utuh ia dapat menata pemindahan properti seefisien mungkin.

#### Jenis node yang perlu dikenal

| Node | Peran | Kapan muncul |
| --- | --- | --- |
| `QSGNode` | kelas dasar semua node | selalu |
| `QSGTransformNode` | menyimpan posisi (`x`, `y`), `scale`, dan `rotation` | tiap Item menyisipkan satu (dokumentasi Default Renderer) |
| `QSGOpacityNode` | mengubah opasitas | bila `opacity` Item bukan 1 |
| `QSGClipNode` | memotong tampilan | bila `clip: true` |
| `QSGGeometryNode` | **semua konten yang digambar**: geometri ditambah material | `Rectangle`, `Image`, `Text`, `ShaderEffect`, dan seterusnya |
| `QSGRenderNode` | menyisipkan perintah grafis langsung (OpenGL, Vulkan, Metal, Direct3D) | Item kustom di C++ (lihat 11.1.8) |

Pemetaan konseptual Item bawaan (tipe node internalnya dapat berubah antar versi; yang tetap adalah prinsipnya):

| Item QML | Isi pohon node |
| --- | --- |
| `Item` tanpa konten | hanya node transformasi |
| `Rectangle` | node geometri: persegi dengan material warna |
| `Image` | node geometri dengan material tekstur |
| `Text` | node geometri berisi glyph (bentuk huruf) |
| `ShaderEffect` | node geometri dengan material kustom (Modul 11.3) |
| Item dengan `layer.enabled` | subpohon dirender ke tekstur, lalu digambar sebagai satu node bertekstur (11.1.6) |

#### Geometri dan material

Sebuah node geometri punya dua bagian. **Geometri** (`QSGGeometry`) adalah bentuknya: kumpulan titik sudut (*vertex*) yang bisa membentuk garis, persegi, poligon, banyak persegi terpisah, bahkan mesh 3D. **Material** (`QSGMaterial`) adalah cara mengisi piksel di dalam bentuk itu: ia membungkus *shader* (program kecil di GPU) beserta state-nya. Material bawaan: warna solid (`QSGFlatColorMaterial`), warna per-vertex (`QSGVertexColorMaterial`), dan tekstur (`QSGTextureMaterial`, `QSGOpaqueTextureMaterial`). Kemiripan material antar node inilah yang menentukan apakah keduanya bisa digabung (11.1.2).

#### Urutan visual bukan urutan gambar

Node geometri tampil sesuai urutan anak, dengan induk di belakang anak-anaknya. Dokumentasi menegaskan bahwa ini **hanya menjamin hasil visual**, bukan urutan panggilan gambar yang sebenarnya di renderer. Renderer berhak mengubah urutan selama hasil visualnya identik. Akibatnya: jangan pernah menalar performa dari “urutan QML”; nalarlah dari struktur batch (11.1.2).

#### Memeriksa pohon dari terminal

Simpan sebagai `Pohon.qml`:

```qml
import QtQuick

Window {
    width: 320; height: 200; visible: true; color: '#0e1116'

    Rectangle {
        x: 20; y: 20; width: 140; height: 90; color: 'tomato'
        Text { anchors.centerIn: parent; text: 'Halo'; color: 'white' }
    }

    Component.onCompleted: {
        contentItem.dumpItemTree()
        cetak(contentItem, 0)
    }

    function cetak(item, kedalaman) {
        console.log('  '.repeat(kedalaman) + item)
        for (let i = 0; i < item.children.length; ++i)
            cetak(item.children[i], kedalaman + 1)
    }
}
```

| Kode | Arti |
| --- | --- |
| `Window { ... visible: true }` | jendela tingkat atas yang ditampilkan |
| `Rectangle { x: 20; y: 20; ... color: 'tomato' }` | persegi merah-jingga di titik (20, 20), ukuran 140 kali 90 |
| `Text { anchors.centerIn: parent ... }` | anak Rectangle; `anchors.centerIn: parent` memusatkannya pada induknya |
| `Component.onCompleted: { ... }` | handler yang berjalan sekali, saat komponen selesai dibuat |
| `contentItem.dumpItemTree()` | `contentItem` = Item akar di dalam Window; `dumpItemTree()` (Qt 6.3 ke atas) mencetak pohon Item ke keluaran debug |
| `cetak(contentItem, 0)` | memanggil fungsi buatan sendiri mulai dari akar, kedalaman 0 |
| `function cetak(item, kedalaman)` | fungsi JavaScript; `item` = Item yang dicetak, `kedalaman` = tingkat saat ini |
| `'  '.repeat(kedalaman) + item` | dua spasi diulang sebanyak kedalaman (indentasi), digabung dengan representasi teks Item |
| `for (let i = 0; ...) cetak(item.children[i], ...)` | menelusuri `children` (anak langsung) dan memanggil dirinya sendiri untuk tiap anak (rekursi) |

```bash
qml6 Pohon.qml
QSG_RENDERER_DEBUG=dump qml6 Pohon.qml 2> dump.txt
```

Perintah kedua menulis keluaran debug ke `dump.txt` (`2>` = alihkan stderr ke berkas). Tutup jendela, lalu baca dengan `less dump.txt`. Opsi `dump` ada di kode sumber renderer Qt 6 tetapi **tidak terdokumentasi resmi**: menurut namanya ia mencetak struktur pohon node; format dan kelengkapannya tidak dijamin dan dapat berubah antar versi. Anggap sebagai alat intip, bukan kontrak.

```text
POHON ITEM (QML, thread GUI)          POHON NODE (data gambar, dipakai thread render)

Window                                 node akar
 `- contentItem                         `- QSGTransformNode          <- tiap Item menyisipkan satu
     `- Rectangle (x:20 y:20)               `- QSGTransformNode      <- posisi Rectangle
         `- Text 'Halo'                          |- QSGGeometryNode  [persegi + material warna]
                                                 `- QSGTransformNode
                                                     `- QSGGeometryNode [glyph + material teks]
```

*(Ilustrasi konseptual; bentuk persis tergantung tipe internal dan versi Qt.)*

#### Opsi lain untuk melihat struktur

| Opsi | Melihat apa | Catatan |
| --- | --- | --- |
| `Item.dumpItemTree()` | pohon Item | Qt 6.3 ke atas; paling sederhana |
| rekursi JavaScript atas `children` | pohon Item dengan format bebas | bisa disaring dan menampilkan properti pilihan |
| `QSG_RENDERER_DEBUG=dump` | pohon node (diduga) | tidak terdokumentasi; format dapat berubah |
| GammaRay (Qt Quick Inspector) | Item dan scene graph secara interaktif | paket `gammaray` di repo `extra` Arch |
| `QSG_VISUALIZE=...` | dampak node pada batch, klip, dan perubahan | dibahas di 11.1.5 |

#### Tips dan kesalahan umum

- Dokumentasi: tiap Item menyisipkan satu node transformasi. Pohon Item yang dalam dan lebar berarti pohon node besar dan pekerjaan sync lebih banyak. Hindari Item pembungkus yang tak berfungsi, tetapi jangan merombak sebelum pengukuran (11.1.5) menunjukkan masalah.
- Pakai `Item` sebagai akar komponen bila tak butuh latar; `Rectangle` akar menggambar sesuatu yang sering tak perlu. Warna latar polos jendela cukup lewat `Window { color: ... }`.
- **Kesalahan:** menyamakan Item dengan node. *Solusi:* Item adalah model di thread GUI; node adalah data gambar yang dipakai thread render.
- **Kesalahan:** menalar performa dari urutan di berkas QML. *Solusi:* hanya hasil visual yang dijamin; urutan gambar nyata ditentukan renderer.
- **Kesalahan:** mengira `Item` kosong gratis. *Solusi:* ia kecil ongkosnya (node transformasi, event, binding), tetapi bukan nol.

**Rujukan 11.1.1:** [Scene Graph: struktur dan node](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html#nodes) · [Default Renderer: transform node](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph-renderer.html#transform-nodes) · [QSGNode](https://doc.qt.io/qt-6/qsgnode.html) · [QSGGeometryNode](https://doc.qt.io/qt-6/qsggeometrynode.html) · [GammaRay di Arch](https://archlinux.org/packages/extra/x86_64/gammaray)

---

### 11.1.2 Batching dan hal yang memecahkannya

**Mini-daftar isi:** mengapa batching · pass opak dan pass alpha · batch root · merged dan unmerged · texture atlas · mutability group (Qt 6.12) · daftar pemecah batching · membaca `QSG_RENDERER_DEBUG=render` · opsi lain · tips dan kesalahan umum.

#### Mengapa batching

GPU cepat menggambar *banyak piksel*, tetapi lambat bila diganggu *banyak perintah kecil*: setiap draw call dan setiap pergantian state (shader, tekstur, blending) punya ongkos tetap. UI umumnya berisi banyak elemen kecil, sehingga ongkos tetap itulah yang mendominasi. Renderer bawaan Qt Quick menjaga hasil visual tetap identik sambil menggabungkan primitif yang kompatibel ke dalam **batch**; satu batch kira-kira satu draw call.

*Analogi non-IT:* mengirim 100 surat satu per satu ke kantor pos berarti 100 perjalanan; memasukkannya ke satu karung per tujuan hanya 3 perjalanan.

#### Dua pass: opak dahulu, alpha kemudian

```text
                    pohon node
                        |
          +-------------+--------------+
          |                            |
     PASS OPAK                    PASS ALPHA (translusen)
  - depan -> belakang            - belakang -> depan
  - depth test + early-z         - blending aktif, depth write mati
  - tanpa blending               - urutan harus benar, jadi renderer
  - urutan boleh diacak            memeriksa tumpang-tindih (bounding rect)
    (tiap primitif punya z unik)
          |                            |
   digambar lebih dulu          digambar sesudahnya
```

- **Opak.** Menurut dokumentasi: `Rectangle` berwarna opak dan gambar yang benar-benar opak (misalnya JPEG atau BMP). Karena tiap primitif diberi posisi z unik di depth buffer, renderer bebas mengurutkan ulang tanpa peduli letaknya di layar, dan GPU dapat melewati piksel yang tertutup (*early-z*). Opak juga tidak butuh blending, yang mahal di GPU kelas bawah. Catatan: vertex shader tetap berjalan untuk node yang tertutup, jadi bila Anda *tahu* sesuatu tertutup penuh, sembunyikan dengan `visible` atau `opacity`.
- **Alpha.** Teks, gambar berkanal alpha, warna dengan alpha, dan tepi yang di-antialias. Karena hasil blending bergantung pada urutan, renderer menelusuri semuanya dan melihat *bounding rect* serta state material untuk memutuskan mana yang boleh dibatch.
- `Item.z` hanya mengatur tumpukan antar-saudara; ia **tidak** berhubungan langsung dengan z-buffer renderer.
- Gambar yang punya satu piksel translusen dianggap translusen seluruhnya; PNG berkanal alpha tetap dianggap translusen walau semua pikselnya penuh. Bila memungkinkan, pakai JPEG atau format tanpa alpha.

Alpha yang saling menimpa tidak bisa digabung sembarangan:

```text
KIRI (bisa digabung)                KANAN (tidak bisa digabung)

 +-------+  +-------+                +-----------+
 |latar 1|  |latar 2|                | latar 3   |
 | teks 1|  | teks 2|                |  teks 3 +-------+
 +-------+  +-------+                +---------| latar4|
                                               | teks 4|
 Teks hanya menimpa latarnya sendiri:          +-------+
 1 draw call untuk semua latar,
 1 untuk semua teks.                 Latar 4 menimpa teks 3: urutan latar 3,
                                     teks 3, latar 4, teks 4 harus dijaga,
                                     jadi digambar dalam beberapa panggilan.
```

#### Batch root dan transform node

Selain menggabung primitif, renderer berusaha meminimalkan data yang dikirim ke GPU tiap frame. Ia mengenali subpohon yang saling terkait, menaruhnya dalam batch terpisah, lalu menyimpannya di GPU (dalam *vertex buffer*). Ingat: tiap Item menyisipkan satu `QSGTransformNode`. Node transformasi yang berubah antar-frame dan punya subpohon cukup kompleks dapat menjadi **batch root**.

- Geometri di bawah batch root ditransformasi lebih dulu terhadap root di CPU, diunggah, lalu dipertahankan di GPU.
- Saat transformasi root berubah (misalnya daftar digulir), renderer hanya memperbarui matriks root, bukan tiap item. Itulah sebabnya scroll daftar dan grid sangat cepat: selama tidak ada node yang ditambah atau dibuang, merender daftar nyaris gratis.
- Bila konten baru masuk, hanya batch yang menerimanya yang disusun ulang.
- Bagian UI yang tak berubah (misalnya baris tombol di bawah daftar yang digulir) tetap memakai geometri yang sudah ada di GPU.
- Di bawah satu batch root, tiap kombinasi unik (state material, tipe geometri) menjadi satu batch.
- Ambang jumlah node dan vertex agar sebuah node menjadi batch root dapat diubah dengan `QSG_RENDERER_BATCH_NODE_THRESHOLD` dan `QSG_RENDERER_BATCH_VERTEX_THRESHOLD`. Dokumentasi menyebutnya terutama berguna bagi vendor platform; bagi pengguna biasa cukup tahu bahwa ambang itu ada.

#### Merged dan unmerged

Dokumentasi `QSG_VISUALIZE=batches` membedakan batch **merged** (digambar dengan warna solid) dari batch **unmerged** (digambar berpola garis diagonal). Aturan praktisnya: sedikit warna unik berarti batching bagus; batch unmerged jelek bila memuat banyak node individual. Batching juga hanya berfungsi untuk indeks 16-bit: semua item bawaan memakainya, tetapi geometri kustom yang memakai indeks 32-bit kehilangan batching.

#### Texture atlas

Tekstur yang aktif adalah state tunggal di GPU, jadi primitif dengan tekstur berbeda tidak bisa dibatch. Solusinya **texture atlas**: banyak tekstur kecil ditempatkan sebagai sub-wilayah satu tekstur besar, sehingga banyak `Image`, `BorderImage`, `ShaderEffect`, dan node bertekstur kustom dapat dibatch bersama.

- `Image` dan `BorderImage` memakai atlas otomatis, kecuali gambarnya terlalu besar atau memakai mipmap (keduanya tidak masuk atlas dan tidak dibatch).
- Di C++, atlas diminta dengan `QQuickWindow::TextureCanUseAtlas` saat `createTextureFromImage()`; koordinat tekstur atlas tidak berkisar 0 sampai 1, jadi gunakan `QSGTexture::normalizedTextureSubRect()`.
- Ukuran atlas ditentukan heuristik; dapat diubah dengan `QSG_ATLAS_WIDTH`, `QSG_ATLAS_HEIGHT`, `QSG_ATLAS_SIZE_LIMIT` (terutama untuk vendor).
- `QSG_ATLAS_OVERLAY` mewarnai semua tekstur atlas agar mudah dikenali.

**Lab C (opsional): melihat atlas.** Siapkan PNG kecil bernama `ikon.png` di folder lab, misalnya dengan menyalin salah satu ikon sistem:

```bash
cp $(find /usr/share/icons -name '*.png' -size -8k | head -n 1) ikon.png
```

Lalu simpan kode ini sebagai `Atlas.qml`:

```qml
import QtQuick

Window {
    width: 380; height: 240; visible: true; color: '#0e1116'

    Grid {
        x: 12; y: 12
        columns: 8
        spacing: 6

        Repeater {
            model: 40
            Image {
                source: 'ikon.png'
                sourceSize: Qt.size(32, 32)
            }
        }
    }
}
```

- `find /usr/share/icons -name '*.png' -size -8k` = cari berkas PNG berukuran di bawah 8 KiB di folder ikon; `| head -n 1` = ambil hasil pertama; `$( ... )` = substitusi perintah (hasilnya dipakai sebagai argumen `cp`); `cp` menyalinnya menjadi `ikon.png`.
- `Grid { columns: 8; spacing: 6 }` = positioner (Modul 5.2): menata anak dalam 8 kolom dengan jarak 6 piksel.
- `Repeater { model: 40 ... }` = membuat 40 salinan delegate di dalamnya.
- `Image { source: 'ikon.png'; sourceSize: Qt.size(32, 32) }` = memuat gambar dan men-decode-nya pada ukuran 32 kali 32 (hemat memori; cukup kecil untuk masuk atlas).
- Jalankan `QSG_ATLAS_OVERLAY=1 qml6 Atlas.qml`. Gambar yang berada di atlas tampak diwarnai overlay; bandingkan tanpa variabel itu. Bila tidak berubah warna, gambar tidak masuk atlas (terlalu besar atau bermipmap).

#### Mutability group (Qt 6.12)

Kadang analisis menunjukkan renderer menggabung konten yang sering berubah dengan konten statis dalam satu batch, sehingga konten statis ikut diunggah ulang tiap ada perubahan kecil. Contoh dokumentasi: dua label statis ikut dibatch dengan sebuah label yang berubah tiap detik, sehingga 88 vertex teks statis diunggah ulang setiap kali label itu berubah. Sejak **Qt 6.12**, `Item` punya properti `mutabilityGroup` sebagai petunjuk: item dengan grup berbeda tidak akan dibatch bersama. Konstanta yang tersedia: `Item.AutoMutabilityGroup` (bawaan, grup 0), `StaticMutabilityGroup`, `ModerateMutabilityGroup`, dan `DynamicMutabilityGroup`. Total ada 16 grup (0 sampai 15); item dengan laju perubahan serupa boleh berbagi grup. Pakai hanya bila analisis menemukan bottleneck akibat unggah ulang geometri statis yang besar.

Simpan sebagai `Mutabilitas.qml`:

```qml
import QtQuick

Column {
    spacing: 6

    Timer {
        interval: 1000; running: true; repeat: true
        onTriggered: detik.nilai++
    }

    Text {
        id: detik
        property int nilai: 0
        text: 'Detik: ' + nilai
        mutabilityGroup: Item.DynamicMutabilityGroup   // Qt 6.12 ke atas
    }
    Text { text: 'Label statis 1' }
    Text { text: 'Label statis 2' }
}
```

- `Column { spacing: 6 }` = positioner vertikal; akar berupa Item, jadi `qml6` membuatkan jendelanya.
- `Timer { interval: 1000; running: true; repeat: true }` = pewaktu yang berdetak tiap 1000 ms; `onTriggered: detik.nilai++` menambah angka pada tiap detak.
- `Text { id: detik; property int nilai: 0 ... }` = label dinamis dengan properti buatan sendiri `nilai`; `text` mengikuti `nilai` lewat binding.
- `mutabilityGroup: Item.DynamicMutabilityGroup` = petunjuk bahwa label ini sering berubah. Hapus baris itu untuk membandingkan. Bila Qt Anda lebih lama dari 6.12, QML akan menolak properti yang tidak dikenal.

```bash
QSG_RENDERER_DEBUG=render qml6 Mutabilitas.qml 2>&1 | grep --line-buffered -E 'retained|upload'
```

Yang diharapkan menurut dokumentasi: dengan grup dinamis, label statis menjadi batch tersendiri yang `[retained]`, dan hanya batch label dinamis yang `[ upload]` tiap detik. Hasil nyata *\[ukur\]*. Sebelum 6.12, orang memecah batch secara manual; artikel blog Qt tahun 2017 di Referensi menunjukkan salah satu tekniknya beserta keluaran `render` yang terpecah menjadi tiga batch.

#### Daftar pemicu yang memecah atau menghambat batching

| Pemicu | Efek | Cara menghindari |
| --- | --- | --- |
| `clip: true` pada item kecil (delegate, label, sel tabel) | batching item itu dibatasi pada anak-anaknya sendiri | klip hanya pada kontainer besar; elide untuk teks; potong gambar lewat image provider |
| Elemen alpha yang saling menimpa | latar dan teks tak bisa dikelompokkan | kurangi tumpang-tindih; susun ulang desain |
| State material atau tekstur berbeda | tak bisa satu batch | atlas untuk gambar kecil; seragamkan font dan gaya bila wajar |
| Konten translusen | masuk pass alpha: lebih sulit dibatch dan lebih mahal | warna dan gambar opak; format tanpa alpha |
| Antialiasing vertex (`antialiasing: true`) | primitif harus diblending; batching menyusut | matikan bila tak perlu; MSAA dapat menjaga primitif tetap opak, dengan biaya GPU dan memori |
| Gambar besar atau bermipmap | tak masuk atlas, tak dibatch | skala lewat `sourceSize`; hindari `mipmap` bila tak perlu |
| Material kustom ber-flag `QSGMaterial::RequiresFullMatrix` | mencegah semua batching | jangan set flag itu tanpa alasan kuat |
| Indeks 32-bit pada geometri kustom | tak dibatch | pakai indeks 16-bit |
| `layer.enabled` | isi layer dirender ke tekstur di pass terpisah, tidak dibatch dengan sisa adegan | pakai hemat (lihat 11.1.6) |

#### Membaca `QSG_RENDERER_DEBUG=render`

Dokumentasi Default Renderer menyebut variabel ini sebagai cara melihat statistik batching: berapa batch dipakai, mana yang dipertahankan (*retained*), dan mana yang opak. Pedoman dokumentasi: unggah data hanya bila perlu, batch sebaiknya kurang dari 10, dan sekurangnya 3 sampai 4 di antaranya opak. Anggap itu patokan awal, bukan hukum; **ukur** pada aplikasi Anda.

```bash
QSG_RENDERER_DEBUG=render qml6 Main.qml 2>&1 | grep --line-buffered -E 'Opaque:|Alpha:'
```

Bentuk keluaran per frame (ILUSTRASI; angka rekaan, label dapat berbeda antar versi):

```text
Renderer::render() ... "rebuild: full"
-> Opaque: 12 nodes in 1 batches...
-> Alpha: 12 nodes in 1 batches...
- 0x... [ upload] [noclip] ... [ merged] Nodes: 12 Vertices: 48 Indices: 72 root: 0x0 opacity: 1
- 0x... [ upload] [noclip] [ alpha] [ merged] Nodes: 12 Vertices: ... Indices: ... root: 0x0 opacity: 1
-> times: build: ..., prepare(opaque/alpha): ..., sorting: ..., upload(opaque/alpha): ..., render: ...
```

- `rebuild: full`, `partial`, atau `none` = seberapa banyak batch disusun ulang pada frame itu.
- `-> Opaque: N nodes in M batches` dan `-> Alpha: ...` = ringkasan per pass. **Inilah angka yang kita catat di Latihan.**
- Baris per batch: `[retained]` berarti dipakai ulang dari frame sebelumnya, `[ upload]` berarti data dikirim ulang ke GPU; `[noclip]` atau `[ clip]` menunjukkan ada tidaknya klip; `[ alpha]` menandai pass alpha (batch opak berlabel lain); `[ merged]` berarti hasil penggabungan; lalu jumlah node, vertex, indeks, `root`, dan `opacity`.
- `-> times:` = waktu tiap tahap renderer.
- Sebuah baris `Batch thresholds` dapat muncul di awal; ia memuat ambang batch root yang berlaku (pada contoh log publik: 64 node dan 1024 vertex) *\[ukur\]*.
- Karena pengecekan nilai bersifat “mengandung teks”, beberapa nilai dapat digabung, misalnya `QSG_RENDERER_DEBUG=render,change` (daftar nilai lain ada di 11.1.5).

#### Opsi lain: cara mengurangi jumlah batch

| Cara | Kapan dipakai | Harga atau risiko |
| --- | --- | --- |
| Hapus clip pada delegate; ganti dengan `elide` | teks panjang di dalam baris | tidak ada; hanya mengubah cara teks dipotong |
| Clip satu kali pada kontainer (ListView) | konten harus dipotong di tepi | batching dibatasi di dalam kontainer; wajar untuk kontainer besar |
| Tutup area sekeliling Flickable dengan item opak | menghindari clip pada daftar | desain harus mendukung; andalkan tepi jendela |
| Warna dan gambar opak | latar, kartu, ikon tanpa tembus pandang | desain harus opak |
| Gambar kecil dengan `sourceSize` agar masuk atlas | banyak ikon | gambar besar atau bermipmap tak masuk atlas |
| `mutabilityGroup` (Qt 6.12) | item dinamis bercampur dengan yang statis | hanya bila terbukti jadi bottleneck |
| Kurangi tumpang-tindih alpha | kartu dan teks yang saling menimpa | mengubah desain |

#### Tips dan kesalahan umum

- Sembunyikan yang tidak tampil dengan `visible: false`. Renderer bawaan tidak melakukan pemotongan viewport di sisi CPU maupun deteksi okultasi; item yang tak seharusnya terlihat tetapi masih “ditampilkan” tetap diproses.
- Warna latar polos aplikasi: set lewat `Window { color: ... }`, bukan Rectangle akar (dokumentasi: nilainya dipakai untuk pembersihan layar, yang berpotensi lebih cepat).
- Patokan dokumentasi: batch kurang dari 10, sekurangnya 3 sampai 4 opak, unggah hanya bila perlu. Ukur sebelum mengejarnya.
- **Kesalahan:** mengira `z` sama dengan z-buffer. *Solusi:* `z` hanya mengatur tumpukan antar-saudara.
- **Kesalahan:** memakai PNG berkanal alpha untuk latar yang sebenarnya opak. *Solusi:* JPEG atau format tanpa alpha; untuk gambar buatan sendiri lewat `QQuickImageProvider` atau `createTextureFromImage()`, pakai `QImage::Format_RGB32` bila memungkinkan.
- **Kesalahan:** `clip: true` di delegate demi “kerapian”. *Solusi:* `elide` untuk teks, gambar yang sudah dipotong, atau clip di kontainer.
- **Kesalahan:** menghabiskan waktu mengoptimalkan batching padahal bottleneck ada di JavaScript atau binding. *Solusi:* profil dulu (Modul 11.4).

**Rujukan 11.1.2:** [Default Renderer: Batching](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph-renderer.html#batching) · [Texture Atlas](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph-renderer.html#texture-atlas) · [Batch Roots](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph-renderer.html#batch-roots) · [Mutability groups](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph-renderer.html#mutability-groups) · [Performance: Rendering](https://doc.qt.io/qt-6/qtquick-performance.html#rendering) · [Blog Qt 2017: batching dan scene graph](https://qt.io/blog/2017/01/19/shoot-foot-using-scene-graph-neat-optimization-trick-inside) · [Kode sumber qsgbatchrenderer.cpp](https://codebrowser.dev/qt6/qtdeclarative/src/quick/scenegraph/coreapi/qsgbatchrenderer.cpp.html)

---

### 11.1.3 Polish dan sync

**Mini-daftar isi:** satu frame langkah demi langkah · polish · sync · sinyal `QQuickWindow` · aturan emas · nuansa “bersentuhan” · mengamati dari terminal · opsi lain · tips dan kesalahan umum.

#### Satu frame, langkah demi langkah (loop `threaded`)

Ini urutan resmi menurut dokumentasi Qt, diterjemahkan:

1. Ada perubahan di adegan QML (animasi atau input) sehingga `QQuickItem::update()` dipanggil. Sebuah event diposting ke thread render untuk memulai frame baru.
2. Thread render bersiap menggambar dan memulai blokir terhadap thread GUI.
3. Selagi thread render bersiap, thread GUI memanggil `QQuickItem::updatePolish()` pada item: sentuhan akhir, termasuk tata letak.
4. Thread GUI diblokir.
5. Sinyal `QQuickWindow::beforeSynchronizing()` dipancarkan.
6. **Sync:** `QQuickItem::updatePaintNode()` dipanggil pada semua item yang berubah sejak frame sebelumnya. Inilah satu-satunya saat Item QML dan node berinteraksi.
7. Blokir thread GUI dilepas.
8. **Render:** `beforeRendering()`; `QSGNode::preprocess()` pada node yang memintanya; renderer memproses node, menghasilkan state, dan merekam draw call; `afterRendering()`; buffer di-swap (OpenGL) atau perintah present direkam dan command buffer dikirim ke antrean grafis (Vulkan, Metal); `frameSwapped()` dipancarkan.
9. Selama render berlangsung, thread GUI bebas memajukan animasi dan memproses event.

Diagram yang dikoreksi (menggantikan diagram kurikulum, lihat audit A4):

```text
waktu ---------------------------------------------------------------------->

GUI    : [event+animasi+binding][updatePolish][ ##### DIBLOKIR ##### ][event+animasi frame N+1 ...]
Render : [siap-siap frame ......................][SYNC: updatePaintNode][render + rekam draw call][swap]
                                                   ^                    ^
                          satu-satunya saat Item    GUI dilepas, lalu render
                          dan node berinteraksi     berjalan paralel dengan GUI
```

Pada loop `basic` hanya ada satu jalur: event, polish, sync, render, swap berurutan di thread GUI (11.1.4).

#### Polish

*Polish* adalah sentuhan akhir pada Item sebelum dirender. `QQuickItem::polish()` meminta polish, `updatePolish()` melakukannya, dan semuanya berjalan di **thread GUI**. Dokumentasi menyebutnya tempat menyelesaikan tata letak yang diperlukan sebelum frame digambar; `ensurePolished()` (Qt 6.3 ke atas) memaksa polish segera. Gagasan umumnya: banyak perubahan properti dalam satu frame cukup memicu satu penataan akhir, bukan penataan ulang pada tiap perubahan.

#### Sync

*Sync* menyalin state QML ke scene graph: `updatePaintNode()` dipanggil pada item yang berubah. Ia dijalankan **thread render sementara thread GUI diblokir**, sehingga aman membaca state Item tanpa kunci tambahan. Konsekuensinya: lama sync adalah lama thread GUI berhenti, jadi `updatePaintNode()` harus ringan. Hitung yang berat di tempat lain; di sini cukup salin hasilnya.

#### Sinyal `QQuickWindow` di sekitar sync dan render

| Sinyal | Terjadi saat | Catatan |
| --- | --- | --- |
| `beforeSynchronizing()` | sebelum sync | hubungkan dengan `Qt::DirectConnection` untuk persiapan sebelum `updatePaintNode()` |
| `beforeRendering()` | awal render | grafis kustom tampil **di bawah** scene QML |
| `afterRendering()` | akhir render | grafis kustom tampil **di atas** scene QML |
| `frameSwapped()` | frame sudah di-swap atau dikirim untuk presentasi | penanda akhir tiap frame |

Slot yang dihubungkan secara langsung berjalan di thread render (bila ada), sehingga kodenya harus sadar thread. Pemakaian API grafis native sejak Qt 6.0 harus dibungkus `beginExternalCommands()` dan `endExternalCommands()`; topik itu lanjutan dan di luar modul ini.

#### Aturan emas

1. Di dalam `updatePaintNode()` hanya pakai kelas berawalan `QSG`. Jangan menyentuh objek QML atau JavaScript.
2. Operasi grafis native hanya di thread render.
3. Walau Anda berada di loop `basic`, tulis kode seolah-olah `threaded`; bila tidak, kode Anda tidak portabel (dokumentasi).
4. Jangan memutar event loop sendiri dan jangan memblokir thread GUI lebih dari beberapa milidetik per frame (dokumentasi Performance).

#### Nuansa “bersentuhan” (audit A3)

Kalimat kurikulum “hanya di momen sync kedua thread bersentuhan” tepat untuk **data scene** (Item dan node). Tiga nuansa tambahan:

- Ada **pesan**: `update()` memposting event ke thread render untuk memulai frame, dan `frameSwapped()` melapor di akhir.
- Ada **tekanan balik (back-pressure)**: bila thread render belum selesai (misalnya swap sedang menunggu vsync), thread GUI menunggu pada blokir frame berikutnya. Dokumentasi menyebut thread GUI secara efektif dibatasi pada laju yang sama dengan thread render.
- Pada loop `basic` tidak ada dua thread: polish, sync, render, swap berurutan di satu thread.

#### Mengamati dari terminal

```bash
QT_LOGGING_RULES='qt.scenegraph.time.renderloop=true' qml6 Main.qml
```

- `QT_LOGGING_RULES` = variabel lingkungan yang dibaca sistem logging Qt. Isinya daftar aturan `kategori=true` atau `kategori=false`, dipisah titik koma.
- `qt.scenegraph.time.renderloop` = nama kategori: `qt` (ruang nama), `scenegraph`, `time` (pengukuran waktu), `renderloop` (langkah-langkah render loop). Dokumentasi: dengan loop `threaded`, kategori ini memperlihatkan jeda antar langkah persiapan frame, baik di thread GUI maupun di thread render.
- Tanda kutip tunggal melindungi karakter khusus dari shell.
- Cara membaca (label berbeda antar versi): cari durasi tiap tahap per frame. Frame yang melewati 16,67 ms pada 60 Hz adalah frame terlewat. Lihat sisi mana yang membengkak: polish, sync, atau binding di thread GUI (kerja QML dan JavaScript), atau render dan swap di thread render (GPU, jumlah draw call, vsync).

| Opsi lain | Tujuan |
| --- | --- |
| `QSG_RENDER_TIMING=1` | variabel yang disebut dokumentasi Default Renderer untuk mencetak parameter waktu |
| `qt.scenegraph.time.renderer=true` | waktu tiap langkah di dalam renderer |
| `qt.scenegraph.time.texture=true` | waktu unggah tekstur |
| `qt.scenegraph.time.glyph=true` | waktu menyiapkan glyph distance field |
| `qt.scenegraph.renderloop=true` | log tahap sangat rinci; terutama untuk pengembang Qt |

#### Tips dan kesalahan umum

- Jaga `updatePaintNode()` seringan mungkin: durasinya langsung memperpanjang jalur kritis frame.
- Binding dan handler yang berat memperpanjang fase GUI sebelum polish; ukur dengan `qt.scenegraph.time.renderloop` lalu profil (Modul 11.4).
- Jangan panggil `QCoreApplication::processEvents()` atau buat `QEventLoop` sendiri demi “menghindari blokir”; dokumentasi menyebutnya berbahaya karena binding dan animasi lain ikut berjalan di dalamnya.
- **Kesalahan:** mengira semua kode QML berjalan di thread render. *Solusi:* seluruh QML dan JavaScript berjalan di thread GUI; thread render hanya mengurus node dan GPU.
- **Kesalahan:** menyentuh objek QML dari dalam `updatePaintNode()`. *Solusi:* salin state ke anggota C++ biasa lebih dulu, lalu baca salinannya.
- **Kesalahan:** lupa memanggil `update()` setelah mengubah state yang dipakai `updatePaintNode()`, sehingga tampilan tidak diperbarui (contoh di 11.1.8).

**Rujukan 11.1.3:** [Scene Graph: Threaded Render Loop](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html#threaded-render-loop-threaded) · [QQuickItem::updatePolish](https://doc.qt.io/qt-6/qquickitem.html#updatePolish) · [QQuickItem::updatePaintNode](https://doc.qt.io/qt-6/qquickitem.html#updatePaintNode) · [QQuickWindow](https://doc.qt.io/qt-6/qquickwindow.html) · [Logging Support](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html#logging-support) · [Performance: Timing Considerations](https://doc.qt.io/qt-6/qtquick-performance.html#timing-considerations)

---

### 11.1.4 Render loop `basic` dan `threaded`

**Mini-daftar isi:** dua varian · perbandingan · mana yang dipakai di Linux · memilih dan memverifikasi · anggaran frame dan contoh hitungan · animation driver dan vsync · loop yang dikendalikan aplikasi · membuktikan loop dari daftar thread · variabel terkait · tips dan kesalahan umum.

#### Dua varian

Dokumentasi menyebut dua varian: `basic` bersifat single-thread, sedangkan `threaded` menjalankan rendering scene graph di thread khusus. Qt berusaha memilih yang cocok berdasarkan platform dan driver grafis; bila itu tidak memuaskan, atau untuk pengujian, variabel `QSG_RENDER_LOOP` memaksa pilihan. Untuk memastikan loop mana yang benar-benar dipakai, aktifkan kategori logging `qt.scenegraph.general`.

```text
BASIC (satu thread)

GUI    : |event|polish|sync|render+rekam|swap|event|polish|sync|render+rekam|swap| ...
         frame time = jumlah semua tahap

THREADED (dua thread; sync = titik temu)

GUI    : |event+polish (N+1)....|BLOK|event+polish (N+2)....|BLOK|
Render : |render+swap (N).......|sync|render+swap (N+1).....|sync|
         GUI menyiapkan frame N+1 selagi thread render menggambar frame N
```

| Aspek | `basic` | `threaded` |
| --- | --- | --- |
| Thread untuk menggambar | satu (thread GUI) | dua: thread GUI dan thread render |
| Urutan per frame | event, polish, sync, render, swap secara berurutan | GUI menyiapkan frame berikutnya selagi render menggambar frame sebelumnya; bertemu di sync |
| Kelebihan | sederhana; tak ada serah-terima antar-thread; pilihan aman bila `threaded` bermasalah di driver | memanfaatkan banyak inti CPU dan menutupi waktu tunggu seperti swap yang memblokir; Animator tetap berjalan saat thread GUI sibuk |
| Keterbatasan | semua pekerjaan menumpuk di satu thread; Animator tidak ada manfaatnya | interaksi dengan scene graph dibatasi (hanya saat sync); kode kustom lebih rumit |
| Animasi biasa digerakkan oleh | timer sistem (kira-kira tiap 16 ms) | animation driver yang terikat vsync |

#### Mana yang dipakai di Linux

Menurut dokumentasi, loop `threaded` dipakai secara bawaan di Linux kecuali pada Mesa llvmpipe (rasterisasi software OpenGL, lazim di mesin virtual atau mesin tanpa GPU), dan juga dengan Vulkan di platform mana pun. Loop `basic` dipakai bawaan di “Linux dengan beberapa driver” sebagai tindakan berjaga-jaga karena tidak semua kombinasi driver OpenGL dan sistem jendela telah diuji. Dokumentasi menegaskan semua ini dapat berubah di rilis mendatang. Kesimpulannya: **jangan menebak, verifikasi** di mesin Anda.

#### Memilih dan memverifikasi

```bash
QSG_RENDER_LOOP=basic qml6 Main.qml
QSG_RENDER_LOOP=threaded qml6 Main.qml
QT_LOGGING_RULES='qt.scenegraph.general=true' qml6 Main.qml
```

- Dua perintah pertama memaksa loop; yang ketiga mencetak informasi umum scene graph, termasuk loop yang dipakai.
- `QSG_INFO=1` adalah jalan pintas lama untuk kategori `qt.scenegraph.general`.
- Variabel pemaksa ini untuk pengujian dan diagnosis. Biarkan aplikasi rilis memakai pilihan otomatis Qt kecuali ada alasan terukur.

#### Anggaran frame dan contoh hitungan

Rumus: **anggaran per frame (ms) = 1000 dibagi frekuensi layar (Hz)**.

| Frekuensi layar | Anggaran per frame |
| --- | --- |
| 30 Hz | 33,33 ms |
| 60 Hz | 16,67 ms |
| 90 Hz | 11,11 ms |
| 120 Hz | 8,33 ms |
| 144 Hz | 6,94 ms (angka ini juga muncul di dokumentasi) |
| 240 Hz | 4,17 ms |

Contoh hitungan ILUSTRATIF (bukan hasil ukur): anggap pekerjaan GUI (event, binding, polish) 6 ms, sync 1 ms, render dan rekam draw call 7 ms.

- Loop `basic`: 6 + 1 + 7 = **14 ms**. Lolos untuk 60 Hz (16,67 ms), gagal untuk 120 Hz (8,33 ms).
- Loop `threaded`, pendekatan kasar: kerja GUI frame berikutnya bertumpang-tindih dengan render frame sebelumnya, sehingga kira-kira maksimum dari (6 + 1) dan 7, yaitu **sekitar 7 ms**. Lolos untuk 120 Hz.
- Pendekatan ini kasar: sync adalah titik serialisasi, dan swap yang menunggu vsync membatasi laju lebih jauh. Pelajarannya: pembagian kerja antar thread menentukan batas atas frame rate, bukan hanya “kecepatan kode”.

#### Animation driver dan vsync

Animasi biasa (misalnya `NumberAnimation`) harus “dimajukan” tiap frame oleh sebuah *animation driver*.

- **`basic`:** driver bawaan memakai timer sistem (interval kira-kira 16 ms). Keuntungannya, ia tak bergantung pada rendering sehingga hasilnya seragam di refresh rate berbeda; kekurangannya, tak pernah sepenuhnya akurat.
- **`threaded`:** memasang **dua** driver: satu di thread GUI (untuk animasi biasa) dan satu di thread render (untuk tipe Animator). Keduanya dimajukan saat persiapan frame, sehingga animasi tersinkron dengan rendering yang dibatasi vsync oleh stack grafis. Karena sync, thread GUI secara efektif ikut dibatasi pada laju yang sama dengan thread render.
- Refresh rate dibaca dari `QScreen` dan platform; pada layar 144 Hz interval-nya 6,94 ms.
- Syarat animasi mulus pada `threaded`: tepat **satu** jendela di layar, dan throttling vsync benar-benar bekerja.
- Bila tidak ada jendela yang dapat dirender (misalnya diminimalkan) atau ada lebih dari satu jendela, `threaded` otomatis beralih ke timer sistem untuk menggerakkan animasi; ini transparan bagi aplikasi.
- **Bila vsync rusak atau dimatikan** (mesin virtual berbasis rasterisasi software, atau panel kontrol driver yang menimpa pengaturan aplikasi): sebelum Qt 6.4 satu-satunya jalan adalah `QSG_RENDER_LOOP=basic`. Sejak Qt 6.4, `QSG_NO_VSYNC` bernilai bukan nol, atau `swapInterval` jendela bernilai 0, membuat `threaded` sadar dan beralih ke timer; Qt juga memakai heuristik untuk mendeteksi frame yang “ditampilkan terlalu cepat”, lalu beralih sendiri dan mencatatnya di log (`QSG_INFO` atau `qt.scenegraph.general`) dengan pesan bahwa throttling vsync jendela itu rusak.
- Semua penanganan itu **tidak membantu Animator**: tanpa blokir vsync, Animator melaju lebih cepat dari seharusnya. Sejak Qt 6.5 tersedia driver berbasis waktu terlewat (`QElapsedTimer`) yang diaktifkan dengan `QSG_USE_SIMPLE_ANIMATION_DRIVER` bernilai bukan nol; harganya, animasi bisa terasa kurang mulus, sehingga ia bersifat opt-in.
- Loop menjadwalkan update lewat `QWindow::requestUpdate()`, yang pada sebagian besar platform didukung timer GUI 5 ms. Untuk benchmark tingkat rendah, dokumentasi menyarankan `QT_QPA_UPDATE_IDLE_TIME=0` agar waktu menganggur thread GUI berkurang.

#### Loop yang dikendalikan aplikasi

Dengan `QQuickRenderControl`, tanggung jawab menggerakkan rendering berpindah ke aplikasi: tidak ada render loop bawaan, dan aplikasi sendiri memanggil langkah polish, sync, dan render pada saat yang tepat, baik secara threaded maupun tidak. Aplikasi juga boleh memasang `QAnimationDriver` sendiri, berguna untuk konten yang tidak tampil di layar. Ini topik lanjutan; cukup tahu bahwa ia ada.

#### Membuktikan loop dari daftar thread

```bash
QSG_RENDER_LOOP=threaded qml6 Main.qml & pid=$!
sleep 2
ps -L -o tid,comm,pcpu -p $pid
kill $pid
```

- `QSG_RENDER_LOOP=threaded qml6 Main.qml &` = jalankan di latar belakang (`&`) dengan loop `threaded`.
- `pid=$!` = simpan nomor proses (PID) dari proses latar terakhir ke variabel `pid`. Sintaks ini untuk bash dan zsh; di fish gunakan `set pid $last_pid`.
- `sleep 2` = tunggu 2 detik agar jendela dan thread terbentuk.
- `ps -L` = satu baris per *thread*. `-o tid,comm,pcpu` = kolom yang ditampilkan: ID thread, nama thread, dan persen CPU rata-rata. `-p $pid` = hanya proses itu.
- `kill $pid` = hentikan proses.
- Yang dicari: pada `threaded`, umumnya ada thread bernama `QSGRenderThread` (nama dapat berbeda antar versi). Ulangi dengan `QSG_RENDER_LOOP=basic`: thread itu seharusnya tidak ada. Untuk pantauan langsung, pakai `top -H -p $pid` (`-H` = tampilkan thread) atau `htop`.

#### Variabel terkait loop dan animasi

| Variabel | Fungsi | Versi |
| --- | --- | --- |
| `QSG_RENDER_LOOP` | memaksa `basic` atau `threaded` | Qt 6 |
| `QSG_NO_VSYNC` | meminta swap tanpa menunggu vsync; membuat `threaded` beralih ke timer untuk animasi biasa | Qt 6.4 ke atas |
| `QSG_USE_SIMPLE_ANIMATION_DRIVER` | driver animasi berbasis waktu terlewat, termasuk untuk Animator | Qt 6.5 ke atas |
| `QT_QPA_UPDATE_IDLE_TIME` | nilai 0 mengurangi waktu menganggur thread GUI untuk benchmark | dokumentasi scene graph |
| `QSG_INFO` atau `qt.scenegraph.general` | mencetak informasi inisialisasi, termasuk loop yang dipakai dan peringatan vsync | Qt 6 |

Semuanya untuk diagnosis dan pengukuran. Efek `QSG_NO_VSYNC` bergantung pada driver dan kompositor Anda *\[ukur\]*.

#### Tips dan kesalahan umum

- Biarkan pilihan loop otomatis kecuali ada alasan terukur (driver bermasalah, mesin virtual).
- Tulis kode seolah loop-nya `threaded`, walau Anda di `basic` (dokumentasi).
- Jangan menilai performa dari mesin virtual tanpa GPU: di sana rasterisasi software (llvmpipe) dan loop `basic` lazim terjadi.
- Pada layar refresh tinggi anggaran frame mengecil; uji bila target pengguna Anda memilikinya.
- **Kesalahan:** menyimpulkan “`threaded` pasti lebih cepat”. *Solusi:* ia lebih unggul bila ada pekerjaan paralel yang bisa ditumpuk; selalu ukur pada skenario Anda.
- **Kesalahan:** membuka beberapa jendela lalu heran animasi berubah perilaku. *Solusi:* itu fallback otomatis ke timer sistem; ketahui kondisinya.
- **Kesalahan:** mengandalkan Animator saat loop `basic`. *Solusi:* periksa loop yang aktif (11.1.7).
- **Kesalahan:** menjadikan `QSG_NO_VSYNC` bagian dari konfigurasi rilis. *Solusi:* pakai hanya untuk pengukuran.

**Rujukan 11.1.4:** [Threaded Render Loop](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html#threaded-render-loop-threaded) · [Non-threaded Render Loop](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html#non-threaded-render-loop-basic) · [Driving Animations](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html#driving-animations) · [QQuickRenderControl](https://doc.qt.io/qt-6/qquickrendercontrol.html) · [Scene Graph Adaptations](https://doc.qt.io/qt-6/qtquick-visualcanvas-adaptations.html)

---

### 11.1.5 Visualisasi dan pengukuran

**Mini-daftar isi:** disiplin pengukuran · `QSG_VISUALIZE` · `QSG_RENDERER_DEBUG` · kategori logging dan `QSG_INFO` · mengukur dari dalam QML dengan `FrameAnimation` (Lab E) · melihat thread dan GPU dari terminal · pertanyaan dan alat · tips dan kesalahan umum.

#### Disiplin pengukuran: satu perubahan, satu pengukuran

Optimasi tanpa pengukuran sama dengan menebak penyakit tanpa pemeriksaan. Siklusnya:

1. Rumuskan dugaan (misalnya: “clip di delegate memecah batching”).
2. Tetapkan skenario yang bisa diulang (misalnya: gulir daftar 10 detik dengan kecepatan yang sama).
3. Catat lingkungan: versi Qt, backend grafis, loop, resolusi dan refresh rate, GPU dan driver.
4. Ukur **sebelum** perubahan.
5. Ubah **satu** hal.
6. Ukur **sesudah**, dengan skenario yang sama.
7. Simpan catatan agar perbandingan di kemudian hari bermakna.

Contoh tabel catatan:

| Skenario | Konfigurasi | Metrik | Sebelum | Sesudah | Catatan |
| --- | --- | --- | --- | --- | --- |
| gulir 10 detik | Qt 6.x, opengl, threaded, 60 Hz | batch (Opaque dan Alpha) | *\[ukur\]* | *\[ukur\]* | mode clip 0, 1, 2 |

*Efek pengamat:* alat ukur ikut mengubah sistem. Mencetak log ke terminal memperlambat aplikasi, dan `FrameAnimation` yang berjalan menjaga animasi tetap hidup. Ukur juga tanpa alat bila yang ditanyakan adalah beban saat diam.

#### `QSG_VISUALIZE`: melihat keputusan renderer

Dokumentasi: set variabel ini ke **salah satu** nilai berikut. Catatan dokumentasi: elemen yang divisualisasikan tidak menghormati klip, dan urutan render yang tampak sembarang.

| Nilai | Yang ditampilkan | Cara membaca |
| --- | --- | --- |
| `batches` | batch yang dipakai renderer | batch merged berwarna solid, unmerged berpola garis diagonal. Sedikit warna unik = bagus. Unmerged yang memuat banyak node = buruk |
| `clip` | area merah di atas scene menandai klip | Item tidak ber-clip secara bawaan, jadi biasanya tak ada yang tampak. Setiap area merah adalah `clip: true` yang perlu Anda pertanggungjawabkan |
| `changes` | overlay berkedip berwarna acak saat ada perubahan | warna solid = perubahan pada primitif itu sendiri; pola = perubahan pada leluhur (matriks atau opasitas). Cocok untuk mencari “siapa yang berubah terus” |
| `overdraw` | seluruh item dalam 3D untuk menonjolkan overdraw | item opak bertint hijau, translusen merah, kotak viewport biru. Juga dapat membantu menemukan geometri di luar viewport |

```bash
QSG_VISUALIZE=batches qml6 Main.qml
QSG_VISUALIZE=clip qml6 Main.qml
QSG_VISUALIZE=changes qml6 Main.qml
QSG_VISUALIZE=overdraw qml6 Main.qml
```

Catatan: visualisasi ini milik renderer bawaan; pada renderer software (Modul 11.2) kemungkinan besar tidak tersedia.

#### `QSG_RENDERER_DEBUG`: nilai-nilai

Hanya `render` yang disebut dokumentasi resmi (lihat 11.1.2). Kode sumber renderer Qt 6 mengenali nilai lain; arti di bawah ini **diduga dari namanya**, tidak terdokumentasi, dan dapat berubah. Verifikasi di kode sumber (tautan di Referensi) sebelum bergantung padanya.

| Nilai | Status | Arti (diduga) |
| --- | --- | --- |
| `render` | terdokumentasi | statistik batching per frame |
| `build` | tidak terdokumentasi | log penyusunan batch |
| `change` | tidak terdokumentasi | log perubahan scene graph yang memicu render |
| `upload` | tidak terdokumentasi | log unggahan data ke GPU |
| `roots` | tidak terdokumentasi | informasi batch root |
| `dump` | tidak terdokumentasi | cetak struktur pohon node |
| `pools` | tidak terdokumentasi | informasi pool memori renderer |
| `noalpha`, `noopaque`, `noclip` | tidak terdokumentasi | mematikan pass alpha, pass opak, atau klip untuk mengisolasi masalah |

Karena pengecekannya berupa “mengandung teks”, nilai dapat digabung: `QSG_RENDERER_DEBUG=render,change`.

#### Kategori logging dan `QSG_INFO`

| Kategori | Isi (menurut dokumentasi) |
| --- | --- |
| `qt.scenegraph.general` | informasi umum tentang scene graph dan stack grafis |
| `qt.rhi.*` | informasi RHI saat inisialisasi (backend, adaptor); dibahas di Modul 11.2 |
| `qt.scenegraph.time.renderloop` | waktu tiap langkah render loop, di thread GUI dan thread render |
| `qt.scenegraph.time.renderer` | waktu tiap langkah di dalam renderer |
| `qt.scenegraph.time.texture` | waktu unggah tekstur |
| `qt.scenegraph.time.compilation` | waktu kompilasi shader |
| `qt.scenegraph.time.glyph` | waktu menyiapkan glyph distance field |
| `qt.scenegraph.renderloop` | log tahap sangat rinci; terutama untuk pengembang Qt |

```bash
QT_LOGGING_RULES='qt.scenegraph.general=true;qt.rhi.*=true' qml6 Main.qml
```

- Dua aturan dipisah titik koma; `*` adalah wildcard (semua kategori berawalan `qt.rhi.`).
- Dokumentasi: saat ada masalah grafis atau Anda ragu loop atau API grafis apa yang dipakai, mulai dengan `qt.scenegraph.general` dan `qt.rhi.*` aktif, atau `QSG_INFO=1`.
- Cari: loop yang dipakai, backend grafis, nama GPU dan driver, serta peringatan vsync. Susunan baris berbeda antar versi dan mesin.

#### Mengukur dari dalam QML: `FrameAnimation` (Lab E)

`FrameAnimation` (Qt 6.4 ke atas) memicu handler pada setiap pembaruan frame animasi. Simpan sebagai `Fps.qml`:

```qml
import QtQuick

Window {
    width: 360; height: 200; visible: true; color: '#0e1116'

    FrameAnimation {
        running: true
        property int hitung: 0
        onTriggered: {
            hitung++
            if (hitung % 60 === 0) {
                const fps = smoothFrameTime > 0 ? 1 / smoothFrameTime : 0
                console.log('frame', currentFrame,
                            'frameTime', (frameTime * 1000).toFixed(2), 'ms',
                            'fps', fps.toFixed(1))
            }
        }
    }
}
```

| Kode | Arti |
| --- | --- |
| `FrameAnimation { running: true }` | animasi khusus yang berdetak tiap frame; `running: true` memulainya |
| `property int hitung: 0` | penghitung buatan sendiri; kita hanya mencetak tiap 60 detak agar terminal tak banjir |
| `onTriggered: { ... }` | handler yang berjalan pada setiap frame |
| `hitung % 60 === 0` | sisa bagi 60 sama dengan 0: tepat tiap kelipatan 60 |
| `smoothFrameTime` | waktu antar-frame yang dihaluskan, dalam **detik** |
| `frameTime` | waktu sejak pembaruan frame sebelumnya, dalam **detik**; dikali 1000 menjadi milidetik |
| `currentFrame` | nomor frame sejak mulai |
| `1 / smoothFrameTime` | kebalikan dari waktu per frame = frame per detik; dijaga dari pembagian nol oleh ternary `? :` |
| `.toFixed(2)` | membulatkan ke 2 angka desimal dan menjadikannya teks |
| `console.log(...)` | mencetak ke terminal |

Apa yang diukur: ritme detak animasi. Dalam kondisi sehat ia kira-kira sama dengan interval vsync (16,67 ms pada 60 Hz). Ia naik bila thread GUI atau thread render menahan. Ia **tidak** membedakan penyebabnya dan bukan waktu GPU; padukan dengan `qt.scenegraph.time.renderloop`.

Beban buatan untuk melihat lonjakan; tambahkan di dalam `Window`:

```qml
    Timer {
        interval: 100; running: true; repeat: true
        onTriggered: {
            const t = Date.now()
            while (Date.now() - t < 30) { }   // sengaja memblokir thread GUI 30 ms
        }
    }
```

Yang diharapkan: lonjakan `frameTime` yang jauh di atas anggaran tiap sekitar 100 ms, karena thread GUI diblokir. Bandingkan `qml6 Fps.qml` dengan `QSG_RENDER_LOOP=basic qml6 Fps.qml` *\[ukur\]*.

#### Thread dan GPU dari terminal

- Thread proses: `ps -L -o tid,comm,pcpu -p $pid` atau `top -H -p $pid` (lihat 11.1.4).
- GPU: `nvtop` menampilkan penggunaan GPU di terminal (dukungan bergantung driver). `vulkaninfo --summary` dan `glxinfo -B` untuk identitas GPU dibahas di Modul 11.2.
- Profil bergambar: QML Profiler di Qt Creator (Modul 11.4).
- Inspektur: GammaRay (Quick Inspector menyertakan inspeksi scene graph).

#### Pertanyaan dan alat

| Pertanyaan | Alat |
| --- | --- |
| Berapa batch, dan mana yang dipertahankan? | `QSG_RENDERER_DEBUG=render` |
| Mengapa batch banyak? | `QSG_VISUALIZE=batches` dan `clip` |
| Siapa yang berubah terus? | `QSG_VISUALIZE=changes` |
| Ada overdraw atau translusen berlebih? | `QSG_VISUALIZE=overdraw` |
| Loop apa, backend apa, GPU apa? | `qt.scenegraph.general`, `qt.rhi.*`, `QSG_INFO=1` |
| Di tahap mana waktu habis? | `qt.scenegraph.time.renderloop`, `qt.scenegraph.time.renderer`, `QSG_RENDER_TIMING=1` |
| Berapa frame time dari sisi QML? | `FrameAnimation` |
| Thread apa saja yang ada? | `ps -L`, `top -H` |

#### Tips dan kesalahan umum

- Satu perubahan, satu pengukuran; catat lingkungan di tabel.
- Jalankan skenario cukup lama (30 sampai 60 detik) dan perhatikan **lonjakan**, bukan hanya rata-rata: pengguna merasakan frame terlewat, bukan rata-rata.
- Saring keluaran dengan `grep` agar terminal terbaca.
- Ukur pada build yang representatif; build Debug tidak mewakili (Modul 11.4).
- **Kesalahan:** mengoptimalkan tanpa melihat `QSG_VISUALIZE` (kesalahan umum dari kurikulum). *Solusi:* lihat dulu batch, klip, dan overdraw sebelum mengubah apa pun.
- **Kesalahan:** menyimpulkan dari satu frame. *Solusi:* kumpulkan banyak frame dan bandingkan sebaran.
- **Kesalahan:** menyalahkan QML padahal sumbernya driver atau backend. *Solusi:* bandingkan backend (Modul 11.2).

**Rujukan 11.1.5:** [Visualizing](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph-renderer.html#visualizing) · [Logging Support](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html#logging-support) · [FrameAnimation](https://doc.qt.io/qt-6/qml-qtquick-frameanimation.html) · [Qt Creator: Profiling QML](https://doc.qt.io/qtcreator/creator-qml-performance-monitor.html) · [QRhi: Frame Captures and Performance Profiling](https://doc.qt.io/qt-6/qrhi.html#frame-captures-and-performance-profiling) · [Kode sumber qsgbatchrenderer.cpp](https://codebrowser.dev/qt6/qtdeclarative/src/quick/scenegraph/coreapi/qsgbatchrenderer.cpp.html)

---

### 11.1.6 Layer, clip, dan opacity

**Mini-daftar isi:** clip · opacity dan menyembunyikan · opak vs translusen · antialiasing · layer (`layer.enabled`) · biaya memori layer · Lab B · opsi lain · tips dan kesalahan umum.

#### Clip: pemotong yang mahal

Mengatur `clip: true` membuat sebuah `QSGClipNode` berisi persegi. Renderer bawaan menerapkannya dengan *scissor*; bila item diputar bukan kelipatan 90 derajat, ia memakai *stencil buffer*. Dari QML hanya klip persegi yang tersedia.

- Subpohon yang diklip harus digambar dengan state GPU yang unik, sehingga **batching item itu dibatasi pada anak-anaknya sendiri**.
- Itu wajar untuk kontainer dengan banyak anak (ListView, GridView) atau anak yang kompleks (TextArea). Pada item kecil (label tombol, kolom teks, **delegate daftar**, sel tabel) klip memecah batching dan sebaiknya dihindari.
- Dokumentasi Performance menyebut klip sebagai **efek visual, bukan optimasi**: ia menambah kerumitan bagi renderer karena renderer tak lagi bebas mengurutkan gambar. Klip di dalam delegate disebut “especially bad”, yaitu sangat buruk dan sebaiknya dihindari sedapat mungkin.
- Klip pada Flickable sering bisa dihindari: susun UI agar item opak menutupi area di sekeliling Flickable, dan andalkan tepi jendela untuk memotong sisanya.
- `clip: true` juga menyalakan flag `ItemIsViewport`. Anak yang mengamati viewport (`ItemObservesViewport`), misalnya `Text`, dapat melewati baris teks yang sepenuhnya berada di luar viewport.
- Ganti klip dengan alat yang lebih tepat: untuk teks panjang pakai `elide`; untuk gambar, sediakan gambar yang sudah dipotong (misalnya lewat `QQuickImageProvider`).

Percobaannya sudah Anda punya: **Lab A**. Tekan 0, 1, 2 dan bandingkan `QSG_VISUALIZE=batches`, `QSG_VISUALIZE=clip`, dan angka `QSG_RENDERER_DEBUG=render`.

#### Opacity dan menyembunyikan

- `opacity` Item bukan 1 menghadirkan `QSGOpacityNode`, dan opasitas Item juga diterapkan ke anak-anaknya secara individual. Itulah yang diperlihatkan Lab B di bawah.
- Item berkonten translusen masuk pass alpha (11.1.2).
- Untuk benar-benar menyembunyikan sesuatu, dokumentasi menyarankan `visible` atau `opacity`, dengan catatan bahwa `visible: false` selalu lebih cepat.

| Aspek | `visible: false` | `opacity: 0` |
| --- | --- | --- |
| Digambar? | tidak | tidak |
| Menerima input? | tidak | menurut dokumentasi Item tetap menerima (verifikasi di versi Anda) |
| Binding dan animasi di dalamnya | tetap aktif | tetap aktif |
| Cocok untuk | menyembunyikan sungguhan | transisi pudar menuju nol |

Item yang tak terlihat tetapi masih aktif tetap membayar ongkos binding dan animasi. Item di tab yang tak ditampilkan sebaiknya dibuat malas (Loader) atau dihancurkan (Modul 7.3).

#### Opak vs translusen, dan antialiasing

- Konten opak umumnya jauh lebih cepat digambar karena tidak butuh blending dan renderer dapat mengoptimalkannya lebih baik.
- Satu piksel translusen membuat seluruh gambar dianggap translusen; hal yang sama berlaku untuk `BorderImage` dengan tepi transparan.
- Secara bawaan, persegi dan gambar di-antialias dengan menambah vertex di tepinya sehingga tepi memudar ke transparan (*vertex antialiasing*). Ini bisa diatur per item lewat `antialiasing`. Konsekuensinya, primitif itu harus diblending, batching menyusut, dan di GPU kelas bawah persegi bersudut bulat atau gambar yang menutupi layar bisa mahal karena seluruh isinya ikut diblending.
- Jika jendela memakai format permukaan multisampel (`QSurfaceFormat` dengan `samples` lebih dari 0), scene graph lebih memilih **MSAA**. Dengan MSAA, persegi bersudut bulat dan gambar tetap bisa **opak**, sehingga batching dan early-z lebih mudah; harganya memori dan siklus GPU lebih banyak. Metode dapat dipaksa dengan `QSG_ANTIALIASING_METHOD` bernilai `vertex` atau `msaa`.
- Vertex antialiasing dapat menimbulkan garis celah (*seam*) di antara tepi primitif yang bersebelahan; MSAA tidak.

|  | Vertex antialiasing | MSAA |
| --- | --- | --- |
| Cara kerja | vertex tambahan di tepi, memudar ke transparan | GPU menghitung cakupan per piksel |
| Status node | translusen (diblending) | tetap bisa opak |
| Biaya | blending dan batching menyusut | memori dan siklus GPU |
| Kendala | celah antar-tepi | konten layer memerlukan dukungan framebuffer multisampel |

#### Layer: `layer.enabled`

Dengan `layer.enabled: true`, subpohon sebuah Item dirender lebih dulu ke **tekstur di luar layar** (*offscreen*), lalu tekstur itu digambar sebagai satu node bertekstur. Pemakaian yang sah:

1. **Sumber efek:** `ShaderEffect` atau efek lain memerlukan tekstur masukan (Modul 11.3).
2. **Opasitas kelompok:** subpohon “direkatkan” dulu menjadi satu gambar, baru opasitasnya diterapkan.
3. **Cache untuk subpohon kompleks yang statis:** layer dirender ulang hanya saat isinya berubah.
4. **Mask dan efek bentuk** (Modul 11.3).

Harganya: memori tekstur, satu pass render tambahan, dan isi layer tidak dibatch dengan sisa adegan. Dokumentasi Performance menyebut bahwa menjadikan sebuah adegan tekstur lebih dulu (seperti pada `ShaderEffectSource`) adalah beban tambahan yang bisa mahal. Bila isi layer berubah hampir tiap frame, ongkosnya berlipat: render ulang offscreen, lalu gambar ulang tekstur.

Properti `layer.*` yang tersedia di Item: `enabled`, `textureSize`, `smooth`, `samples`, `mipmap` (Qt 6.5), `format`, `live`, `sourceRect`, `wrapMode`, `textureMirroring`, `effect`, dan `samplerName`. Arti masing-masing ada di dokumentasi Item.

#### Biaya memori layer

Tekstur RGBA8 memakai 4 byte per piksel. Ukuran dihitung dalam **piksel perangkat**, jadi pada layar berskala 2 kali, item logis 960 kali 540 sudah setara 1920 kali 1080 piksel.

| Resolusi | Piksel | Ukuran tekstur (4 byte per piksel) |
| --- | --- | --- |
| 1280 x 720 | 921.600 | 3.686.400 B, sekitar 3,5 MiB |
| 1920 x 1080 | 2.073.600 | 8.294.400 B, sekitar 7,9 MiB |
| 2560 x 1440 | 3.686.400 | 14.745.600 B, sekitar 14,1 MiB |
| 3840 x 2160 | 8.294.400 | 33.177.600 B, sekitar 31,6 MiB |

Layer multisampel membutuhkan buffer tambahan sebanding jumlah sampel. Satu layer layar penuh di 4K saja sudah puluhan MiB; jangan menaburkannya di banyak item.

#### Lab B: opasitas kelompok dengan dan tanpa layer

Simpan sebagai `Layer.qml`:

```qml
import QtQuick

Window {
    width: 520; height: 300; visible: true; color: '#0e1116'

    // Kiri: opacity biasa. Kanan: opacity pada layer.
    Repeater {
        model: 2

        Item {
            id: grup
            required property int index
            x: 20 + index * 250; y: 40
            width: 220; height: 200
            opacity: 0.5
            layer.enabled: grup.index === 1

            Rectangle { x: 0;  y: 0;  width: 140; height: 140; color: '#ff5a5f' }
            Rectangle { x: 60; y: 50; width: 140; height: 140; color: '#2b7cff' }
        }
    }
}
```

| Kode | Arti |
| --- | --- |
| `Repeater { model: 2 ... }` | membuat dua salinan kelompok: indeks 0 dan 1 |
| `Item { id: grup ... }` | pembungkus yang menampung dua persegi; menjadi satu kelompok |
| `required property int index` | indeks salinan, diberikan Repeater |
| `x: 20 + index * 250` | kelompok kedua digeser 250 piksel ke kanan |
| `opacity: 0.5` | setengah transparan; diterapkan ke seluruh kelompok |
| `layer.enabled: grup.index === 1` | hanya kelompok kedua (indeks 1) dijadikan layer |
| dua `Rectangle` | merah di belakang, biru di depan, saling menimpa sebagian |

```bash
qml6 Layer.qml
QSG_VISUALIZE=overdraw qml6 Layer.qml
```

Yang diharapkan: pada kelompok kiri (tanpa layer) merah tampak menembus biru di area irisan, karena tiap persegi diblending sendiri-sendiri. Pada kelompok kanan (layer) kelompok digabung dulu menjadi satu gambar, jadi irisan hanya menampilkan biru, lalu seluruh gambar diberi opasitas 50 persen. Bandingkan juga `QSG_VISUALIZE=overdraw`.

#### Opsi lain: opasitas kelompok

| Cara | Kapan | Biaya |
| --- | --- | --- |
| `layer.enabled: true` pada pembungkus | paling ringkas | satu tekstur dan satu pass tambahan |
| `ShaderEffectSource` dengan `hideSource: true` | butuh kendali lebih (ukuran tekstur, `live`, `sourceRect`) | sama dengan layer, kode lebih panjang |
| Rancang tanpa tumpang-tindih atau pakai warna yang sudah dicampur | kartu sederhana | tanpa pass tambahan; menuntut desain |
| `MultiEffect` (Modul 11.3) | opasitas bersama efek lain | memakai layer di balik layar |

Bentuk `ShaderEffectSource`:

```qml
Item { id: sumber; width: 220; height: 200
    Rectangle { x: 0;  y: 0;  width: 140; height: 140; color: '#ff5a5f' }
    Rectangle { x: 60; y: 50; width: 140; height: 140; color: '#2b7cff' }
}
ShaderEffectSource {
    sourceItem: sumber
    hideSource: true
    width: sumber.width; height: sumber.height
    opacity: 0.5
}
```

- `sourceItem: sumber` = item yang dijadikan tekstur. `hideSource: true` = sembunyikan aslinya agar tak tampil dua kali. `width`, `height` = ukuran tampilan tekstur. `opacity: 0.5` = opasitas diterapkan pada tekstur gabungan.

#### Tips dan kesalahan umum

- `clip` hanya pada kontainer besar dan hanya bila perlu; **tidak pernah pada delegate**.
- Teks panjang: `elide`. Gambar: potong sumbernya.
- Hindari klip pada Flickable bila UI dapat menutup tepinya dengan item opak.
- Layer hanya dengan alasan jelas (efek, opasitas kelompok, cache statis) dan setelah menghitung memorinya.
- `Item` sebagai akar komponen; warna latar jendela lewat `Window { color }`.
- **Kesalahan:** menyalakan `layer.enabled` di mana-mana “agar cepat”. *Solusi:* layer menambah pass dan memori; pakai bila terbukti perlu.
- **Kesalahan:** memperlakukan `clip` sebagai optimasi. *Solusi:* ia efek visual dengan ongkos.
- **Kesalahan:** `opacity` pada kontainer yang anak-anaknya saling menimpa lalu heran hasilnya “bocor”. *Solusi:* layer, `ShaderEffectSource`, atau desain tanpa tumpang-tindih.
- **Kesalahan:** layer pada item yang berubah tiap frame. *Solusi:* hindari, atau pisahkan bagian yang statis.
- **Kesalahan:** mengira `opacity: 0` menghentikan input. *Solusi:* pakai `visible: false` atau `enabled: false` sesuai kebutuhan.

**Rujukan 11.1.6:** [Default Renderer: Clipping](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph-renderer.html#clipping) · [Antialiasing](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph-renderer.html#antialiasing) · [Performance: Clipping](https://doc.qt.io/qt-6/qtquick-performance.html#clipping) · [Translucent vs Opaque](https://doc.qt.io/qt-6/qtquick-performance.html#translucent-vs-opaque) · [Shaders (ShaderEffectSource)](https://doc.qt.io/qt-6/qtquick-performance.html#shaders) · [Item](https://doc.qt.io/qt-6/qml-qtquick-item.html) · [ShaderEffectSource](https://doc.qt.io/qt-6/qml-qtquick-shadereffectsource.html)

---

### 11.1.7 (TAMBAHAN) Animator dan thread render

*Bagian tambahan dari audit A5: tabel Modul 11.4 menyuruh “pakai animator”, padahal pemahaman mengapa itu bekerja berasal dari render loop `threaded`.*

**Mini-daftar isi:** apa itu Animator · cara kerja dan batasan · Lab D · opsi lain · tips dan kesalahan umum.

#### Apa itu Animator

Dokumentasi: Animator adalah jenis animasi khusus yang bekerja **langsung pada scene graph**, bukan pada objek QML dan propertinya seperti animasi biasa. Keuntungannya, animasi dapat berjalan di **thread render** bahkan ketika thread UI sedang diblokir.

| Animator | Menganimasikan |
| --- | --- |
| `XAnimator`, `YAnimator` | posisi `x`, `y` |
| `ScaleAnimator` | `scale` |
| `RotationAnimator` | `rotation` |
| `OpacityAnimator` | `opacity` |
| `UniformAnimator` | uniform pada `ShaderEffect` (Modul 11.3) |

#### Cara kerja dan batasan (menurut dokumentasi)

- Nilai properti QML baru diperbarui **setelah animasi selesai**; selama berjalan, properti itu tidak berubah. Akibat logisnya, binding atau hit-test yang bergantung pada nilai `x` akan melihat nilai lama selama animasi.
- Bila semua sub-animasi sebuah `ParallelAnimation` atau `SequentialAnimation` adalah Animator, kelompok itu juga diperlakukan sebagai Animator dan dijalankan di thread render bila memungkinkan.
- Animator bisa dipakai di dalam `Transition`, tetapi tidak mendukung properti `reversible`.
- **Tidak ada manfaat bila loop-nya `basic`** (11.1.4).
- Tanpa blokir vsync, Animator melaju terlalu cepat; solusinya `QSG_USE_SIMPLE_ANIMATION_DRIVER` (Qt 6.5 ke atas).
- Dokumentasi menekankan: jangan mengandalkan Animator untuk menyembunyikan kerja berat yang memblokir thread GUI. Rancang secara asinkron: `WorkerScript`, pemuatan gambar asinkron, thread pekerja, Qt Concurrent, atau coroutine di C++.

#### Lab D: Animator melawan thread GUI yang diblokir

Simpan sebagai `Animator.qml`:

```qml
import QtQuick

Window {
    width: 480; height: 240; visible: true; color: '#0e1116'
    title: 'Spasi = blokir thread GUI 2 detik'

    Rectangle {
        id: kotakBiasa
        y: 40; width: 40; height: 40; color: '#ff5a5f'
    }
    Rectangle {
        id: kotakAnimator
        y: 140; width: 40; height: 40; color: '#2b7cff'
    }

    NumberAnimation {
        target: kotakBiasa; property: 'x'
        from: 0; to: 400; duration: 3000
        loops: Animation.Infinite; running: true
    }
    XAnimator {
        target: kotakAnimator
        from: 0; to: 400; duration: 3000
        loops: Animation.Infinite; running: true
    }

    Shortcut {
        sequence: 'Space'
        onActivated: {
            const t = Date.now()
            while (Date.now() - t < 2000) { }   // sengaja memblokir thread GUI
        }
    }
}
```

| Kode | Arti |
| --- | --- |
| `Rectangle { id: kotakBiasa ... }` | kotak merah, digerakkan animasi biasa |
| `Rectangle { id: kotakAnimator ... }` | kotak biru, digerakkan Animator |
| `NumberAnimation { target; property: 'x' ... }` | animasi angka pada properti `x` kotak merah, berjalan di thread GUI |
| `from: 0; to: 400; duration: 3000` | dari 0 ke 400 piksel dalam 3000 ms |
| `loops: Animation.Infinite; running: true` | diulang tanpa henti dan langsung berjalan |
| `XAnimator { target: kotakAnimator ... }` | pindahkan `x` kotak biru langsung di scene graph (thread render) |
| `Shortcut { sequence: 'Space' ... }` | tombol spasi memicu handler |
| `while (Date.now() - t < 2000) { }` | putaran sibuk 2 detik: sengaja memblokir thread GUI |

```bash
qml6 Animator.qml
QSG_RENDER_LOOP=basic qml6 Animator.qml
```

Tekan spasi pada tiap percobaan. Yang diharapkan menurut dokumentasi: pada loop `threaded`, kotak biru terus bergerak selama 2 detik blokir sementara kotak merah membeku; pada loop `basic`, keduanya membeku. Konfirmasi dengan `QT_LOGGING_RULES='qt.scenegraph.general=true'` bahwa loop yang aktif memang yang Anda kira *\[ukur\]*.

#### Opsi lain: menganimasikan `x`

| Cara | Berjalan di | Properti QML ikut berubah? | Terpengaruh blokir GUI? |
| --- | --- | --- | --- |
| `NumberAnimation` pada `x` | thread GUI | ya, tiap frame | ya |
| `Behavior on x { NumberAnimation { } }` | thread GUI | ya | ya |
| `FrameAnimation` dengan `x += kecepatan * frameTime` | thread GUI | ya | ya |
| `XAnimator` | thread render (loop `threaded`) | hanya setelah selesai | tidak |

#### Tips dan kesalahan umum

- Pakai Animator untuk gerak sederhana (`x`, `y`, `scale`, `rotation`, `opacity`) bila tak ada binding yang perlu mengikuti nilainya selama animasi.
- Jangan menjadikannya tambal-sulam bagi kerja berat di thread GUI; pindahkan kerja itu (Modul 7.4 dan 10.7).
- Pastikan loop `threaded` aktif sebelum mengandalkannya.
- **Kesalahan:** mengikat sesuatu (misalnya area klik atau label pengikut) ke `x` yang dianimasikan Animator. *Solusi:* gunakan animasi biasa untuk bagian itu, atau terima bahwa nilainya baru berubah di akhir.
- **Kesalahan:** mengandalkan Animator saat loop `basic`. *Solusi:* periksa loop yang aktif.
- **Kesalahan:** Animator terlalu cepat di mesin dengan vsync rusak. *Solusi:* `QSG_USE_SIMPLE_ANIMATION_DRIVER`.

**Rujukan 11.1.7:** [Animator](https://doc.qt.io/qt-6/qml-qtquick-animator.html) · [XAnimator](https://doc.qt.io/qt-6/qml-qtquick-xanimator.html) · [OpacityAnimator](https://doc.qt.io/qt-6/qml-qtquick-opacityanimator.html) · [Driving Animations](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html#driving-animations)

---

### 11.1.8 (TAMBAHAN, opsional) Mengintip dari C++: `updatePaintNode`

*Bagian tambahan dari audit A8: jembatan antara Fase 10 (C++ dan QML) dan Fase 11. Boleh dilewati tanpa merusak urutan modul.*

**Mini-daftar isi:** tujuan · resep Item kustom · kode · penjelasan baris demi baris · membangun dan menjalankan · opsi lain · tips dan kesalahan umum.

#### Tujuan dan resep

Di 11.1.3 Anda belajar bahwa sync adalah satu-satunya saat Item dan node bertemu. Di sini Anda melihat titik temu itu sebagai kode. Resep dari dokumentasi: buat subkelas `QQuickItem`, set flag `ItemHasContents`, lalu override `updatePaintNode()`; di dalamnya hanya pakai kelas berawalan `QSG`. Node yang dikembalikan dimiliki scene graph (flag `OwnedByParent`), jadi Anda tidak menghapusnya sendiri.

#### Kode

`kotak.h`:

```cpp
#pragma once

#include <QColor>
#include <QQuickItem>
#include <QtQml/qqmlregistration.h>

class Kotak : public QQuickItem
{
    Q_OBJECT
    QML_ELEMENT
    Q_PROPERTY(QColor warna READ warna WRITE setWarna NOTIFY warnaChanged FINAL)

public:
    explicit Kotak(QQuickItem *parent = nullptr);

    QColor warna() const { return m_warna; }
    void setWarna(const QColor &w);

signals:
    void warnaChanged();

protected:
    QSGNode *updatePaintNode(QSGNode *oldNode, UpdatePaintNodeData *) override;

private:
    QColor m_warna = Qt::cyan;
};
```

`kotak.cpp`:

```cpp
#include "kotak.h"

#include <QSGSimpleRectNode>

Kotak::Kotak(QQuickItem *parent)
    : QQuickItem(parent)
{
    setFlag(ItemHasContents, true);
}

void Kotak::setWarna(const QColor &w)
{
    if (m_warna == w)
        return;
    m_warna = w;
    update();
    emit warnaChanged();
}

QSGNode *Kotak::updatePaintNode(QSGNode *oldNode, UpdatePaintNodeData *)
{
    auto *node = static_cast<QSGSimpleRectNode *>(oldNode);
    if (!node)
        node = new QSGSimpleRectNode;

    node->setRect(boundingRect());
    node->setColor(m_warna);
    return node;
}
```

`Main.qml`:

```qml
import QtQuick
import Lab

Window {
    width: 320; height: 240; visible: true

    Kotak {
        id: kotak
        x: 40; y: 40; width: 160; height: 100
        warna: 'tomato'

        TapHandler { onTapped: kotak.warna = 'seagreen' }
    }
}
```

Potongan `CMakeLists.txt` (kerangka lain, seperti `find_package(Qt6 ... Quick)`, `qt_standard_project_setup`, dan `main.cpp` yang memuat modul `Lab` tipe `Main`, sama seperti proyek Modul 8.3 dan 10.3):

```cmake
qt_add_executable(labkotak main.cpp)

qt_add_qml_module(labkotak
    URI Lab
    VERSION 1.0
    QML_FILES Main.qml
    SOURCES kotak.h kotak.cpp
)

target_link_libraries(labkotak PRIVATE Qt6::Quick)
```

#### Penjelasan baris demi baris

| Kode | Arti |
| --- | --- |
| `#pragma once` | jaga agar berkas header hanya dimuat sekali |
| `class Kotak : public QQuickItem` | kelas baru `Kotak` mewarisi semua kemampuan Item Qt Quick |
| `Q_OBJECT` | mengaktifkan meta-object: properti, sinyal, dan slot (Modul 10.2) |
| `QML_ELEMENT` | mendaftarkan kelas ke QML dengan nama `Kotak` (Modul 10.3) |
| `Q_PROPERTY(QColor warna READ ... WRITE ... NOTIFY ... FINAL)` | properti `warna` bertipe warna: cara baca, cara tulis, sinyal perubahan; `FINAL` = tidak akan ditimpa kelas turunan |
| `explicit Kotak(QQuickItem *parent = nullptr)` | konstruktor; `explicit` mencegah konversi implisit |
| `QSGNode *updatePaintNode(QSGNode *oldNode, UpdatePaintNodeData *) override` | fungsi yang dipanggil saat **sync**; `oldNode` = node dari frame sebelumnya (kosong pada panggilan pertama); `override` = menimpa fungsi bawaan `QQuickItem` |
| `QColor m_warna = Qt::cyan;` | anggota C++ biasa yang menyimpan warna; nilai awal cyan |
| `setFlag(ItemHasContents, true)` | menyatakan Item ini punya konten gambar; **tanpa ini `updatePaintNode` tak pernah dipanggil** |
| `if (m_warna == w) return;` | tidak berbuat apa-apa bila nilainya sama |
| `update()` | meminta frame baru sehingga `updatePaintNode` dipanggil pada sync berikutnya |
| `emit warnaChanged()` | memberi tahu binding QML bahwa nilai berubah |
| `static_cast<QSGSimpleRectNode *>(oldNode)` | memperlakukan `oldNode` sebagai tipe yang kita buat sebelumnya |
| `if (!node) node = new QSGSimpleRectNode;` | membuat node hanya sekali; selanjutnya dipakai ulang |
| `node->setRect(boundingRect())` | bentuk persegi mengikuti ukuran Item |
| `node->setColor(m_warna)` | warna diambil dari anggota C++, bukan dari objek QML |
| `return node;` | menyerahkan node ke scene graph, yang memilikinya |
| `import Lab` | memuat modul QML dengan URI `Lab` yang dibuat `qt_add_qml_module` |
| `TapHandler { onTapped: ... }` | handler ketukan atau klik (Modul 6.3) yang mengganti warna |

#### Membangun dan menjalankan

```bash
cmake -S . -B build -G Ninja
cmake --build build
QSG_VISUALIZE=batches ./build/labkotak
```

- `-S .` = folder sumber; `-B build` = folder hasil build; `-G Ninja` = generator Ninja. `cmake --build build` = kompilasi. Baris terakhir menjalankan hasilnya dengan visualisasi batch.
- Klik kotak: warna berubah. Alurnya: `setWarna` memanggil `update()`; pada sync berikutnya `updatePaintNode` dipanggil dengan `oldNode` yang sudah ada; hanya warna yang diubah.
- Eksperimen: tambahkan `#include <QDebug>` dan satu baris `qDebug() << oldNode;` di awal `updatePaintNode`. Panggilan pertama mencetak null, panggilan berikutnya mencetak alamat yang sama: bukti node dipakai ulang. Letakkan banyak `Kotak` berwarna berbeda lalu bandingkan `QSG_VISUALIZE=batches` dengan banyak `Rectangle` *\[ukur\]*.

#### Opsi lain untuk konten kustom

| Cara | Kapan | Catatan |
| --- | --- | --- |
| Item QML biasa (`Rectangle`, `Shape`, `Canvas`) | mayoritas kebutuhan | tanpa C++ |
| `ShaderEffect` | efek per piksel | Modul 11.3 |
| `QQuickItem` dan `updatePaintNode` dengan `QSGGeometryNode` | geometri dan material sendiri | performa terbaik; inilah bagian ini |
| `QSGSimpleRectNode`, `QSGSimpleTextureNode` | persegi solid atau tekstur sederhana | kelas kemudahan dari Qt |
| `QSGRenderNode` | perintah grafis langsung (QRhi atau API native) | disisipkan ke aliran perintah scene graph; lanjutan |
| `QQuickRhiItem` | render ke tekstur dengan QRhi | terdaftar sebagai turunan `QQuickItem` di dokumentasi 6.12; lanjutan |
| `QQuickPaintedItem` | memindahkan kode `QPainter` yang sudah ada | dokumentasi: lewat permukaan 2D tak langsung (dua langkah), jadi API scene graph langsung selalu jauh lebih cepat |

#### Tips dan kesalahan umum

- Di `updatePaintNode` hanya pakai kelas `QSG`; baca state dari anggota C++, bukan dari objek QML.
- Daur ulang `oldNode`; alokasikan sekali, perbarui seterusnya.
- Panggil `update()` setiap kali mengubah state yang dipakai `updatePaintNode`.
- Untuk konten lebar dan detail, pertimbangkan `ItemObservesViewport` dan `clipRect()` agar hanya menggambar yang terlihat (konsekuensinya `updatePaintNode` lebih sering dipanggil).
- Mulailah dari QML dan `ShaderEffect`; turun ke C++ hanya bila terukur perlu.
- **Kesalahan:** lupa `setFlag(ItemHasContents, true)`. *Gejala:* Item tak tampil dan `updatePaintNode` tak pernah dipanggil.
- **Kesalahan:** lupa `update()` setelah mengubah state. *Gejala:* tampilan tak berubah sampai ada pemicu lain.
- **Kesalahan:** membuat node baru di setiap panggilan. *Solusi:* pakai ulang `oldNode`.
- **Kesalahan:** menyentuh objek QML atau JavaScript di dalamnya. *Solusi:* salin dulu ke anggota C++.

**Rujukan 11.1.8:** [Scene Graph - Custom Geometry](https://doc.qt.io/qt-6/qtquick-scenegraph-customgeometry-example.html) · [QSGSimpleRectNode](https://doc.qt.io/qt-6/qsgsimplerectnode.html) · [QQuickItem](https://doc.qt.io/qt-6/qquickitem.html) · [Scene Graph - Custom QSGRenderNode](https://doc.qt.io/qt-6/qtquick-scenegraph-customrendernode-example.html) · [QQuickPaintedItem](https://doc.qt.io/qt-6/qquickpainteditem.html)

---

### Terminologi esensial

Dua tabel: konsep, lalu nama variabel dibaca kata demi kata.

| Istilah | Arti |
| --- | --- |
| Scene graph | pohon node data gambar yang diturunkan dari pohon Item; dirender oleh renderer |
| Node | satu simpul di scene graph; tidak punya kode menggambar |
| `QSGGeometryNode` | node yang digambar: geometri ditambah material |
| `QSGTransformNode` | node transformasi (posisi, skala, rotasi); tiap Item menyisipkan satu |
| `QSGOpacityNode`, `QSGClipNode` | node opasitas dan node klip |
| Geometri, vertex | bentuk (kumpulan titik sudut), dan satu titik sudut itu |
| Material, shader | cara mengisi piksel, dan program kecil di GPU yang melakukannya |
| Retained mode, immediate mode | adegan disimpan antar-frame, lawan perintah gambar diterbitkan ulang tiap repaint |
| Draw call | satu perintah ke GPU untuk menggambar sekumpulan primitif |
| Batch (merged, unmerged) | sekelompok node yang digambar dalam satu draw call; digabung atau tidak digabung |
| Batch root | node transformasi yang menjadi akar sekumpulan batch yang disimpan di GPU |
| Pass opak, pass alpha | tahap menggambar primitif opak (depan ke belakang) dan translusen (belakang ke depan) |
| Depth buffer (z-buffer) | buffer kedalaman; membuat urutan primitif opak bebas diacak |
| Early-z | GPU melewati piksel tertutup sebelum menjalankan fragment shader |
| Overdraw | piksel yang sama digambar berkali-kali |
| Scissor, stencil | pemotongan persegi sederhana, dan pemotongan dengan buffer stensil untuk bentuk atau rotasi lain |
| Tekstur, atlas | gambar di GPU, dan satu tekstur besar berisi banyak gambar kecil |
| Offscreen, FBO | menggambar ke tekstur, bukan ke layar |
| Layer | Item yang dirender ke tekstur lebih dulu (`layer.enabled`) |
| Polish | sentuhan akhir Item (tata letak) sebelum frame; `updatePolish()` di thread GUI |
| Sync | penyalinan state Item ke node: `updatePaintNode()` di thread render selagi thread GUI diblokir |
| Render loop (`basic`, `threaded`) | mekanisme yang mengatur urutan polish, sync, render, swap; satu atau dua thread |
| Thread GUI, thread render | thread yang menjalankan QML dan JavaScript, dan thread yang mengurus node serta GPU |
| Vsync | sinkronisasi presentasi frame dengan penyegaran layar |
| Swap, present | menampilkan frame yang telah selesai |
| Frame time, anggaran frame | waktu per frame, dan jatahnya (1000 dibagi Hz, dalam ms) |
| Back-pressure (tekanan balik) | pihak hilir yang lambat menahan pihak hulu |
| Animation driver | pemajuan animasi tiap frame; `basic` memakai timer, `threaded` terikat vsync |
| Animator | animasi yang bekerja langsung di scene graph, di thread render |
| Mutability group | petunjuk pengelompokan batch menurut laju perubahan (Qt 6.12) |
| RHI | lapisan abstraksi grafis Qt (Modul 11.2) |
| `ItemHasContents` | flag Item: memiliki konten gambar |

| Nama variabel | Dibaca kata demi kata |
| --- | --- |
| `QSG_RENDER_LOOP` | QSG = *Qt Scene Graph*; RENDER\_LOOP = putaran render |
| `QSG_VISUALIZE` | Qt Scene Graph, visualisasi |
| `QSG_RENDERER_DEBUG` | Qt Scene Graph, renderer, pencetakan diagnosis |
| `QSG_INFO` | Qt Scene Graph, informasi |
| `QSG_NO_VSYNC` | Qt Scene Graph, tanpa vsync |
| `QSG_ATLAS_OVERLAY` | Qt Scene Graph, atlas, lapisan penanda warna |
| `QT_LOGGING_RULES` | Qt, aturan logging |
| `qt.scenegraph.time.renderloop` | ruang nama `qt`, bagian `scenegraph`, jenis `time` (pengukuran waktu), objek `renderloop` |
| `QT_QPA_PLATFORM` | Qt, QPA (*Qt Platform Abstraction*), platform |

### Hubungan dengan modul lain

```text
Fase 4   (Item, z) -----------+
Fase 6.2 (Animasi) -----------+
Fase 7.2 (View, delegate) ----+--> 11.1 Scene Graph dan Render Loop --+--> 11.2 RHI dan renderer software
Fase 10.3 dan 10.4 (C++) -----+                                       +--> 11.3 Shader dan efek kustom
Fase 10.7 (threading) --------+                                       +--> 11.4 Profiling dan optimasi
                                                                      +--> 11.5 Kompilasi QML
```

- **Dari fase sebelumnya:** Item dan `z` (4.1, 4.2) menjadi node dan tumpukan; animasi (6.2) kini terlihat sisi thread-nya; delegate dan view (7.2) adalah medan uji clip dan batching; registrasi tipe C++ (10.3, 10.4) dipakai di 11.1.8; threading (10.7) melengkapi gambaran bahwa thread render adalah thread tersendiri.
- **Ke 11.2:** renderer ini berjalan di atas RHI. Dokumentasi menyebut backend bawaan Linux adalah OpenGL, dipilih lewat `QSG_RHI_BACKEND` atau `QQuickWindow::setGraphicsApi`. Renderer software tidak mengikuti konsep batching ini (adaptasi lain).
- **Ke 11.3:** `ShaderEffect` adalah material kustom; layer (11.1.6) adalah sumber teksturnya; `UniformAnimator` (11.1.7) menganimasikan uniform.
- **Ke 11.4:** tabel gejala di 11.4 memakai istilah modul ini (batch, clip, layer, frame time, render loop). Kerangka ukur-ubah-ukur dari 11.1.5 menjadi disiplin dasarnya.
- **Ke 11.5:** kompilasi QML memperpendek pekerjaan binding dan JavaScript di thread GUI, yaitu fase sebelum polish dan sync.

### Latihan 15 menit (protokol yang diperjelas)

Tujuan kurikulum: *menjalankan visualisasi batch pada layar daftar dan mencatat jumlah batch sebelum dan sesudah menghapus clip.* Protokol:

1. Siapkan **Lab A** (`Main.qml` di folder `~/lab/fase11`).
2. Jalankan: `QSG_RENDERER_DEBUG=render qml6 Main.qml 2>&1 | grep --line-buffered -E 'Opaque:|Alpha:'`.
3. Tekan **2** (clip di tiap delegate), gulir sebentar, lalu catat baris `Opaque:` dan `Alpha:` terakhir yang stabil (jumlah node dan jumlah batch).
4. Tekan **1** lalu **0**; catat dengan cara yang sama.
5. Jalankan `QSG_VISUALIZE=batches qml6 Main.qml`; pada tiap mode hitung jumlah daerah berwarna unik. Cocokkan dengan angka langkah 3 dan 4.
6. Isi tabel (isinya milik mesin Anda):

| Mode | Opaque (node / batch) | Alpha (node / batch) | Warna unik pada visualisasi |
| --- | --- | --- | --- |
| 0 tanpa clip | *\[ukur\]* | *\[ukur\]* | *\[ukur\]* |
| 1 clip di ListView | *\[ukur\]* | *\[ukur\]* | *\[ukur\]* |
| 2 clip di tiap delegate | *\[ukur\]* | *\[ukur\]* | *\[ukur\]* |

7. Tulis **satu kalimat** kesimpulan, misalnya: “Clip di tiap delegate menaikkan batch dari X menjadi Y.” Anda selesai bila tabel terisi dan Anda bisa menjelaskan sebabnya.
8. Tambahan bila waktu masih ada: `QSG_VISUALIZE=clip` dan `QSG_VISUALIZE=overdraw` pada Lab A, Lab B (layer), dan Lab D (Animator).

### Cek pemahaman, dengan kunci jawaban

1. **Pada fase mana thread GUI dan thread render bersentuhan?** *Jawaban:* pada **sync**. Thread GUI diblokir sementara thread render memanggil `updatePaintNode()` pada Item yang berubah dan menyalin state ke node; dokumentasi menyebutnya satu-satunya saat Item dan node berinteraksi. Nuansa: ada juga pesan (`update()` memposting event, `frameSwapped()` melapor), ada tekanan balik vsync, dan pada loop `basic` tidak ada dua thread.
2. **Mengapa `clip: true` di setiap delegate buruk?** *Jawaban:* subpohon yang diklip harus digambar dengan state GPU unik, sehingga batching terbatas pada anak-anak item itu. Dengan N delegate ber-clip, batch bertambah kira-kira berbanding N, bukan tetap beberapa. Ganti dengan `elide`, gambar yang sudah dipotong, atau satu clip di kontainer.
3. **Mengapa Animator tak berguna pada loop `basic`?** *Jawaban:* Animator mengandalkan thread render yang terpisah. Pada `basic` semuanya berjalan di thread GUI, sehingga bila thread GUI diblokir, animasi ikut berhenti.
4. **Mengapa menutup item dengan item opak bukan pengganti `visible: false`?** *Jawaban:* renderer bawaan tidak melakukan deteksi okultasi di CPU, dan vertex shader tetap berjalan untuk node yang tertutup; `visible: false` mengeluarkannya dari proses gambar.
5. **Berapa anggaran frame pada 144 Hz?** *Jawaban:* 1000 dibagi 144, sekitar 6,94 ms.

### Kesalahan umum (ringkasan modul)

| Kesalahan | Mengapa terjadi | Solusi |
| --- | --- | --- |
| Mengira semua kode QML berjalan di thread render | nama “render thread” menyesatkan | QML dan JavaScript hanya di thread GUI; thread render mengurus node dan GPU (11.1.3) |
| `clip` dan `layer.enabled` di mana-mana | dianggap optimasi atau kerapian | keduanya efek visual berongkos; pakai hemat dan ukur (11.1.6) |
| Mengoptimalkan tanpa melihat `QSG_VISUALIZE` | mengandalkan firasat | lihat batch, klip, perubahan, dan overdraw dulu (11.1.5) |
| Perintah `qml` tidak ditemukan di Arch | paket memasang `qml6` | pakai `qml6`, atau cek dengan `command -v` (Persiapan) |
| Menilai performa dari mesin virtual | llvmpipe dan loop `basic` lazim di sana | uji di perangkat keras nyata, bandingkan backend (Modul 11.2) |
| Mengukur sekali lalu menyimpulkan | satu frame tak mewakili | kumpulkan banyak frame dan lihat lonjakan (11.1.5) |
| Menjadikan variabel diagnosis permanen | lupa bahwa itu alat ukur | `QSG_NO_VSYNC`, `QSG_RENDER_LOOP`, dan sejenisnya hanya untuk diagnosis |

### Referensi

**Dokumentasi resmi Qt 6**

- [Qt Quick Scene Graph](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html)
- [Qt Quick Scene Graph Default Renderer](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph-renderer.html)
- [Scene Graph Adaptations](https://doc.qt.io/qt-6/qtquick-visualcanvas-adaptations.html)
- [Performance considerations and suggestions](https://doc.qt.io/qt-6/qtquick-performance.html)
- [Animator](https://doc.qt.io/qt-6/qml-qtquick-animator.html) · [XAnimator](https://doc.qt.io/qt-6/qml-qtquick-xanimator.html) · [OpacityAnimator](https://doc.qt.io/qt-6/qml-qtquick-opacityanimator.html)
- [FrameAnimation](https://doc.qt.io/qt-6/qml-qtquick-frameanimation.html)
- [Item](https://doc.qt.io/qt-6/qml-qtquick-item.html) · [ShaderEffectSource](https://doc.qt.io/qt-6/qml-qtquick-shadereffectsource.html)
- [QQuickItem](https://doc.qt.io/qt-6/qquickitem.html) · [QQuickWindow](https://doc.qt.io/qt-6/qquickwindow.html) · [QQuickRenderControl](https://doc.qt.io/qt-6/qquickrendercontrol.html) · [QQuickPaintedItem](https://doc.qt.io/qt-6/qquickpainteditem.html)
- [QSGNode](https://doc.qt.io/qt-6/qsgnode.html) · [QSGGeometryNode](https://doc.qt.io/qt-6/qsggeometrynode.html) · [QSGSimpleRectNode](https://doc.qt.io/qt-6/qsgsimplerectnode.html) · [QSGRenderNode](https://doc.qt.io/qt-6/qsgrendernode.html)
- [Scene Graph - Custom Geometry](https://doc.qt.io/qt-6/qtquick-scenegraph-customgeometry-example.html) · [Scene Graph - Custom QSGRenderNode](https://doc.qt.io/qt-6/qtquick-scenegraph-customrendernode-example.html)
- [QRhi: Frame Captures and Performance Profiling](https://doc.qt.io/qt-6/qrhi.html#frame-captures-and-performance-profiling)

**Alat dan paket**

- [Qt Creator: Profiling QML Applications](https://doc.qt.io/qtcreator/creator-qml-performance-monitor.html)
- [GammaRay (KDAB)](https://www.kdab.com/gammaray/) · [paket gammaray di Arch](https://archlinux.org/packages/extra/x86_64/gammaray)
- [Daftar berkas paket qt6-declarative di Arch](https://archlinux.org/packages/extra/x86_64/qt6-declarative/files/)

**Artikel dan kode sumber**

- [Qt Blog (2017): How to shoot yourself in the foot using only a scene graph](https://qt.io/blog/2017/01/19/shoot-foot-using-scene-graph-neat-optimization-trick-inside)
- [Kode sumber qsgbatchrenderer.cpp (Qt 6)](https://codebrowser.dev/qt6/qtdeclarative/src/quick/scenegraph/coreapi/qsgbatchrenderer.cpp.html)

**Bacaan lanjut (dirujuk dokumentasi Qt)**

- Ulrich Drepper, [What Every Programmer Should Know About Memory](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf)
- Agner Fog, [manual optimasi](http://www.agner.org/optimize/)

### Penutup

Satu frame kini bukan lagi kotak hitam bagi Anda: ada naskah, ada panggung, ada serah-terima. Ukur, ubah satu hal, ukur lagi, lalu terus berevolusi.

---

## Modul 11.2 — Backend Grafis (RHI) dan Renderer Software

### Audit Modul 11.2

Metode sama seperti 11.1: teks kurikulum dibandingkan dengan halaman resmi Qt 6.12 (QRhi, Software Adaptation, GraphicsInfo, Qt Quick 3D Graphics Requirements, QQuickGraphicsConfiguration) dan dokumentasi Mesa.

| # | Temuan | Tindakan di materi |
| --- | --- | --- |
| B1 | Perintah memakai `qml`; di Arch namanya `qml6` (audit A1). | Semua perintah memakai `qml6`. |
| B2 | Istilah “renderer software” dipakai untuk **dua hal berbeda**: (a) adaptasi *Software* Qt Quick, yang memakai QPainter dan tidak melewati RHI; (b) rasterizer software di balik API grafis (llvmpipe, lavapipe, WARP) yang tetap lewat RHI dengan fitur lengkap. Kurikulum (11.2.4 dan kesalahan umum “fallback software”) mencampurnya. | 11.2.4 dipisah menjadi dua bagian; TAMBAHAN 11.2.6 mengajarkan strategi fallback. |
| B3 | Kalimat “renderer software tidak mendukung fitur berbasis shader” benar tetapi sempit. Dokumentasi juga menyebut: tak ada efek partikel, teks memakai rasterisasi software (kurang baik saat diskalakan), Qt Quick 3D tidak didukung, dan partial update mati pada skala pecahan; fitur yang tak didukung diabaikan tanpa galat. | Daftar lengkap di 11.2.4. |
| B4 | Contoh kurikulum memaksa `vulkan` tanpa menyebut bahwa bawaan Linux adalah OpenGL dan bahwa memaksa API yang tak tersedia berujung gagal, bukan fallback otomatis. | Dijelaskan di 11.2.2 dan 11.2.6. |
| B5 | Latihan “bandingkan tampilan” tidak berguna tanpa adegan uji yang memuat efek; perbedaan software tak akan terlihat. | Lab F: adegan uji dengan `GraphicsInfo` dan `MultiEffect`. |
| B6 | Celah: tidak ada cara melihat backend dari dalam QML (`GraphicsInfo`), `QSG_RHI_DEBUG_LAYER`, `QQuickGraphicsConfiguration`, dan memilih GPU pada laptop hibrida (`DRI_PRIME`). | Masuk ke 11.2.2 dan 11.2.5. |
| B7 | “Perilaku antar-backend” tanpa daftar perbedaan konkret hanya menjadi slogan. | Tabel fitur dan versi dari dokumentasi QRhi di 11.2.3. |
| B8 | Versi: setter C++ `QQuickGraphicsConfiguration` untuk beberapa variabel lingkungan tersedia sejak Qt 6.5; sebelumnya hanya variabel lingkungan. | Ditandai di 11.2.2. |

```text
Modul 11.2 — Backend Grafis (RHI) dan Renderer Software   (daftar yang diperbarui)
  11.2.1 Peran RHI
  11.2.2 Memilih backend (variabel lingkungan dan C++)      [+ GraphicsInfo, QQuickGraphicsConfiguration, DRI_PRIME]
  11.2.3 Perilaku antar-backend                             [+ tabel fitur dan versi]
  11.2.4 Renderer software dan batasannya                   [dipisah: adaptasi Software vs rasterizer software]
  11.2.5 Diagnosa masalah driver                            [+ alur triase, debug layer, frame capture]
  11.2.6 Menyiapkan fallback di aplikasi                    [TAMBAHAN]
```

### Daftar isi modul 11.2

1. Peran dalam kurikulum dan prasyarat
2. 11.2.1 Peran RHI
3. 11.2.2 Memilih backend
4. 11.2.3 Perilaku antar-backend
5. 11.2.4 Renderer software dan batasannya
6. 11.2.5 Diagnosa masalah driver
7. 11.2.6 (TAMBAHAN) Menyiapkan fallback di aplikasi
8. Terminologi, hubungan dengan modul lain, latihan, cek pemahaman, kesalahan umum, referensi

### Peran dalam kurikulum dan prasyarat

Modul 11.1 menjawab *apa yang digambar dan kapan*. Modul 11.2 menjawab **dengan apa digambar**: renderer scene graph berbicara ke GPU lewat satu lapisan perantara, **RHI** (*Rendering Hardware Interface*). Memahaminya mengubah cara Anda membaca masalah: gambar yang rusak belum tentu salah QML Anda; bisa saja backend atau driver. Tanpa modul ini, Modul 11.3 (shader) dan 11.4 (profiling) akan terasa menggantung.

*Analogi juru bahasa:* Qt hanya berbicara satu bahasa. RHI menerjemahkannya ke dialek OpenGL, Vulkan, Metal, atau Direct3D, sesuai mesin yang ada. Adaptasi *Software* adalah jalur darurat tanpa juru bahasa: Qt menggambar sendiri dengan CPU.

**Prasyarat:** Modul 11.1 (terutama render loop, `QSG_INFO`, dan kategori logging 11.1.5). Folder lab tetap `~/lab/fase11`.

---

### 11.2.1 Peran RHI

**Mini-daftar isi:** konsep RHI · backend yang tersedia dan versi minimumnya · jalur shader · model perintah tertunda · diagram tumpukan · tips dan kesalahan umum.

#### Konsep dan filosofi

Di Qt 6, Qt Quick tidak memanggil OpenGL, Vulkan, atau Direct3D secara langsung. Ia memakai **QRhi**, abstraksi grafis ber-akselerasi 2D/3D: satu kelas, banyak backend. Filosofinya sama dengan scene graph di 11.1: pisahkan *apa* dari *bagaimana*. Kode Qt Quick menyatakan niat (gambar geometri ini dengan material itu), dan backend memilih cara menyampaikannya ke driver. Dokumentasi menegaskan bahwa pemilihan backend adalah **keputusan saat runtime** yang menjadi hak aplikasi atau pustaka yang membuat QRhi.

Catatan: kelas keluarga QRhi masuk **API privat** Qt GUI (`Qt::GuiPrivate`) dan hanya menawarkan jaminan kompatibilitas terbatas. Sebagai pengguna QML Anda hampir tak menyentuhnya langsung; Anda berinteraksi lewat variabel lingkungan, `GraphicsInfo`, dan `QQuickWindow`.

#### Backend yang tersedia (menurut dokumentasi QRhi)

| Backend | Platform | Syarat minimum |
| --- | --- | --- |
| OpenGL / OpenGL ES | lintas platform | OpenGL 2.1 atau OpenGL ES 2.0 ke atas; profil core didukung |
| Vulkan | lintas platform | Vulkan 1.0 ke atas (sebagian fitur 1.1 dipakai bila ada) |
| Metal | macOS, iOS | Metal 1.2 ke atas |
| Direct3D 11 | Windows | 11.2 ke atas, DXGI 1.3, Shader Model 5.0; adaptor software (WARP) tetap bisa dipakai |
| Direct3D 12 | Windows | Windows 10 versi 1703 ke atas, Shader Model 5.0 |
| Null | lintas platform | backend “boneka”: tidak menerbitkan panggilan grafis sama sekali |

Di Linux (Arch) yang relevan adalah **OpenGL, Vulkan, dan Null**, ditambah adaptasi Software yang bukan bagian RHI (11.2.4).

#### Jalur shader: satu bahasa, banyak terjemahan

Agar shader cukup ditulis sekali, dokumentasi menetapkan satu bahasa sumber: GLSL gaya Vulkan, dikompilasi ke **SPIR-V**, lalu diterjemahkan ke GLSL, HLSL, dan MSL beserta informasi refleksi (input, output, sumber daya). Semuanya dikemas dalam objek `QShader`, yang di disk berupa berkas **`.qsb`**. Alat pembuatnya (`qsb`) milik modul Qt Shader Tools. Inilah alasan shader Qt 6 harus berbentuk `.qsb`; dibahas lanjut di Modul 11.3.

#### Model perintah tertunda

Semua backend QRhi merekam perintah ke *command buffer*; tidak ada fungsi yang langsung mengeksekusi draw native. Eksekusi baru dimulai saat frame diselesaikan (`endFrame`). Ini sejalan dengan tahap “render + rekam draw call” di 11.1.3: pekerjaan CPU merekam, GPU mengeksekusi kemudian. Backend seperti Vulkan dan Metal juga membiarkan CPU berjalan beberapa frame di depan GPU (dokumentasi: biasanya sampai 2 frame “in flight”), sehingga ada selisih antara kerja CPU dan hasil di layar.

```text
QML (Item, binding)                      thread GUI
   |
Pohon Item  ->  Pohon node (scene graph)        <- 11.1
   |
Renderer bawaan (batching, opak/alpha)           thread render
   |
   +--------------------+
   |                    |
  QRhi              Adaptasi Software
   |                (QPainter, CPU saja; tanpa RHI)
   +-> OpenGL / OpenGL ES
   +-> Vulkan
   +-> Metal             (macOS)
   +-> Direct3D 11 / 12  (Windows)
   +-> Null              (tanpa keluaran)
   |
Driver grafis  ->  GPU
```

#### Tips dan kesalahan umum

- Anggap backend sebagai variabel eksperimen: aplikasi yang sehat harus tampil benar di semua backend yang Anda targetkan.
- Jangan memakai kelas QRhi langsung di aplikasi QML biasa; jaminan kompatibilitasnya terbatas.
- **Kesalahan:** mengira “Qt Quick = OpenGL”. *Solusi:* di Qt 6 OpenGL hanyalah salah satu backend.
- **Kesalahan:** mengira Vulkan otomatis lebih cepat. *Solusi:* ukur; kualitas driver dan beban kerja menentukan.

**Rujukan 11.2.1:** [QRhi](https://doc.qt.io/qt-6/qrhi.html) · [Qt Quick Scene Graph](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html) · [RHI Window Example](https://doc.qt.io/qt-6/qtgui-rhiwindow-example.html)

---

### 11.2.2 Memilih backend (variabel lingkungan dan C++)

**Mini-daftar isi:** bawaan per platform · variabel lingkungan · memilih dari C++ · `QQuickGraphicsConfiguration` · melihat backend dari QML (`GraphicsInfo`, Lab F) · memilih GPU pada laptop hibrida · opsi lain · tips dan kesalahan umum.

#### Bawaan per platform

Dokumentasi: bila tidak diminta lain, backend dipilih menurut platform: **Direct3D 11 di Windows, Metal di macOS, OpenGL di tempat lain**. Jadi di Arch bawaannya OpenGL, walau Vulkan tersedia. Qt tidak berpindah ke Vulkan sendiri.

#### Variabel lingkungan

```bash
QSG_RHI_BACKEND=opengl qml6 Main.qml
QSG_RHI_BACKEND=vulkan qml6 Main.qml
QT_QUICK_BACKEND=software qml6 Main.qml
```

- `QSG_RHI_BACKEND` = *Qt Scene Graph, RHI, backend*. Nilai yang didokumentasikan: `vulkan`, `metal`, `opengl`, `d3d11`, `d3d12` (di Linux hanya `opengl` dan `vulkan` yang bermakna).
- `QT_QUICK_BACKEND=software` memilih adaptasi *Software* (11.2.4); ini mekanisme yang dipakai kurikulum.
- Variabel hanya berlaku untuk proses yang diawali; pakailah untuk pengujian, bukan konfigurasi aplikasi rilis.

#### Memilih dari C++

Untuk menetapkan API secara eksplisit, panggil `QQuickWindow::setGraphicsApi()` **sebelum membuat QQuickWindow pertama**. Dokumentasi memberi contoh: panggilan di awal `main()` yang memaksa Vulkan, dan *akan gagal bila Vulkan tidak tersedia* (tidak ada fallback otomatis).

```cpp
QGuiApplication app(argc, argv);
QQuickWindow::setGraphicsApi(QSGRendererInterface::Vulkan);   // sebelum jendela mana pun dibuat
QQmlApplicationEngine engine;
```

| Bagian | Arti |
| --- | --- |
| `QGuiApplication app(argc, argv)` | objek aplikasi GUI; harus ada sebelum jendela apa pun |
| `QQuickWindow::setGraphicsApi(...)` | fungsi statis: berlaku untuk semua jendela Qt Quick berikutnya |
| `QSGRendererInterface::Vulkan` | konstanta API; pilihan lain: `OpenGL`, `Direct3D11`, `Direct3D12`, `Metal`, `Null`, dan `Software` |
| “sebelum jendela pertama” | setelah scene graph terbentuk, pilihan tak dapat diubah |

#### `QQuickGraphicsConfiguration`

Pengaturan grafis tingkat rendah yang memengaruhi cara API (misalnya Vulkan) diinisialisasi dan sebagian perilaku renderer ditampung di `QQuickGraphicsConfiguration`. Aturan dokumentasi: ia harus dipasang **sebelum scene graph diinisialisasi**, yaitu sebelum `show()` pada `QQuickWindow` atau `QQuickView`. Sejak Qt 6.5 sebagian variabel lingkungan (misalnya `QSG_RHI_DEBUG_LAYER` dan `QSG_RHI_PREFER_SOFTWARE_RENDERER`) punya padanan C++ di kelas ini; sebelumnya hanya lewat variabel lingkungan. Kelas ini juga memuat pengaturan *pipeline cache* untuk mempercepat start berikutnya (isinya bergantung backend).

#### Melihat backend dari QML: `GraphicsInfo` (Lab F)

`GraphicsInfo` (`import QtQuick`) adalah tipe terlampir pada Item yang melaporkan backend dan API grafis jendela tempat Item berada. Nilainya baru benar setelah Item terhubung ke jendela, jadi binding yang memakainya akan diperbarui sendiri. Simpan sebagai `Backend.qml`:

```qml
import QtQuick
import QtQuick.Effects

Window {
    width: 480; height: 300; visible: true; color: '#0e1116'

    function namaApi(api) {
        switch (api) {
        case GraphicsInfo.Software:   return 'Software (QPainter, tanpa RHI)'
        case GraphicsInfo.OpenGL:     return 'OpenGL lewat RHI'
        case GraphicsInfo.Vulkan:     return 'Vulkan lewat RHI'
        case GraphicsInfo.Direct3D11: return 'Direct3D 11 lewat RHI'
        case GraphicsInfo.Direct3D12: return 'Direct3D 12 lewat RHI'
        case GraphicsInfo.Metal:      return 'Metal lewat RHI'
        case GraphicsInfo.Null:       return 'Null (tanpa keluaran)'
        default:                      return 'Belum diketahui'
        }
    }

    Column {
        x: 20; y: 16; spacing: 4
        Text { color: '#e6edf3'; font.pixelSize: 15
               text: 'API grafis: ' + namaApi(GraphicsInfo.api) }
        Text { color: '#e6edf3'; font.pixelSize: 15
               text: 'OpenGL (bila dipakai): ' + GraphicsInfo.majorVersion + '.' + GraphicsInfo.minorVersion }
    }

    Rectangle {
        id: kartu
        x: 20; y: 110; width: 190; height: 130; radius: 14; color: '#2b7cff'
        Text { anchors.centerIn: parent; text: 'Asli'; color: 'white'; font.pixelSize: 22 }
    }

    MultiEffect {
        x: 250; y: 110; width: 190; height: 130
        source: kartu
        blurEnabled: true
        blurMax: 32
        blur: 1.0
    }
}
```

| Kode | Arti |
| --- | --- |
| `import QtQuick.Effects` | modul efek (`MultiEffect`, Qt 6.5 ke atas); dasarnya shader, jadi tak tampil di adaptasi Software |
| `function namaApi(api) { switch ... }` | fungsi bantu: mengubah angka enumerasi menjadi nama; `switch` memilih cabang yang cocok, `default` untuk sisanya |
| `GraphicsInfo.api` | properti terlampir pada Text yang memakainya: API yang aktif |
| `GraphicsInfo.Software`, `.OpenGL`, `.Vulkan`, ... | konstanta enumerasi untuk dibandingkan |
| `GraphicsInfo.majorVersion`, `minorVersion` | versi OpenGL; hanya bermakna untuk OpenGL |
| `Column { x; y; spacing }` | menyusun dua Text secara vertikal |
| `Rectangle { id: kartu ... }` | kartu biru sebagai sumber efek; `Text` di dalamnya bertuliskan Asli |
| `MultiEffect { source: kartu ... }` | salinan kartu yang diburamkan: `blurEnabled` menyalakan blur, `blurMax` radius maksimum, `blur: 1.0` kekuatan penuh |

```bash
QSG_INFO=1 QSG_RHI_BACKEND=opengl qml6 Backend.qml
QSG_INFO=1 QSG_RHI_BACKEND=vulkan qml6 Backend.qml
QT_QUICK_BACKEND=software qml6 Backend.qml
```

Yang diharapkan menurut dokumentasi: pada dua baris pertama judul API berbeda dan kartu buram tampil; pada adaptasi Software, kartu asli tampil tetapi kartu buram **tidak** (fitur yang tak didukung diabaikan). Bandingkan juga keluaran terminal `QSG_INFO=1`. Hasil visual dan teks log *\[ukur\]*.

#### Memilih GPU pada laptop hibrida (rarely discussed)

Di laptop dengan dua GPU, GPU bawaan adalah yang dipakai Wayland atau Xorg. Variabel Mesa `DRI_PRIME` memilih GPU lain untuk OpenGL maupun Vulkan; pada Vulkan artinya GPU itu ditaruh pertama di daftar perangkat fisik. Sintaksnya: `DRI_PRIME=1` (GPU non-bawaan pertama), `DRI_PRIME=pci-0000_02_00_0` (GPU pada bus PCIe tertentu), atau `DRI_PRIME=vendor:device` (pasangan ID). Dokumentasi Mesa menyarankan `lspci -nn | grep VGA` untuk mencari bus atau ID. Contoh: `DRI_PRIME=1 QSG_INFO=1 qml6 Backend.qml`. Driver proprietari NVIDIA memakai mekanismenya sendiri; lihat Arch Wiki (Referensi).

#### Opsi lain

| Variabel atau API | Tujuan | Catatan |
| --- | --- | --- |
| `QSG_RHI_BACKEND` | memilih backend RHI | pengujian; bawaan Linux: OpenGL |
| `QT_QUICK_BACKEND=software` | memilih adaptasi Software | tanpa shader, tanpa partikel (11.2.4) |
| `QSG_INFO=1` | mencetak info sistem saat scene graph diinisialisasi | sangat berguna untuk troubleshooting |
| `QT_LOGGING_RULES='qt.rhi.*=true'` | log RHI rinci | 11.1.5 |
| `QSG_RHI_DEBUG_LAYER=1` | menyalakan debug atau validation layer (Vulkan, Direct3D) bila ada | 11.2.5 |
| `QSG_RHI_PREFER_SOFTWARE_RENDERER=1` | minta adaptor software di balik API (11.2.4) | berlaku bila API punya konsep adaptor |
| `QQuickWindow::setGraphicsApi()` | pilih API dari C++ | sebelum jendela pertama |
| `QQuickGraphicsConfiguration` | pengaturan awal tingkat rendah | sebelum `show()`; padanan variabel sejak 6.5 |

#### Tips dan kesalahan umum

- Verifikasi hasil pemilihan dengan `GraphicsInfo.api` atau `QSG_INFO=1`; jangan percaya bahwa variabel “berhasil” hanya karena tidak ada galat.
- Variabel lingkungan untuk pengujian; C++ untuk keputusan yang memang bagian produk.
- **Kesalahan:** memanggil `setGraphicsApi()` setelah jendela dibuat, sehingga tak berpengaruh atau gagal. *Solusi:* panggil paling awal di `main()`.
- **Kesalahan:** memaksa API yang tak tersedia dan mengira Qt akan mundur sendiri. *Solusi:* siapkan fallback (11.2.6).
- **Kesalahan:** memasang `QQuickGraphicsConfiguration` setelah `show()`. *Solusi:* pasang sebelum jendela ditampilkan.

**Rujukan 11.2.2:** [Qt Quick 3D Graphics Requirements (pemilihan API dan variabel)](https://doc.qt.io/qt-6.3/qtquick3d-requirements.html) · [GraphicsInfo](https://doc.qt.io/qt-6/qml-qtquick-graphicsinfo.html) · [QQuickGraphicsConfiguration](https://doc.qt.io/qt-6/qquickgraphicsconfiguration.html) · [Mesa: environment variables](https://docs.mesa3d.org/envvars.html) · [Arch Wiki: PRIME](https://wiki.archlinux.org/title/PRIME)

---

### 11.2.3 Perilaku antar-backend

**Mini-daftar isi:** prinsip · perbedaan kemampuan (tabel) · konvensi koordinat · pembuatan pipeline dan cache · thread dan frame in flight · cara membandingkan · tips dan kesalahan umum.

#### Prinsip

QML yang sama harus tampil sama di semua backend, dan untuk item bawaan itulah janji Qt. Namun backend berbeda dalam **kemampuan, ketepatan driver, dan perilaku waktu**. Tugas Anda bukan menghafal semuanya, melainkan tahu *jenis* perbedaan agar tahu apa yang diuji.

#### Perbedaan kemampuan (cuplikan dokumentasi QRhi)

Dokumentasi QRhi menyediakan flag fitur untuk ditanyakan saat runtime. Cuplikan yang menggambarkan jenis perbedaannya:

| Fitur | Kapan tidak tersedia |
| --- | --- |
| Tekstur multisampel | OpenGL lebih lama dari 3.0, OpenGL ES lebih lama dari 3.1 |
| Compute shader | OpenGL lebih lama dari 4.3, OpenGL ES lebih lama dari 3.1 |
| Instancing | OpenGL ES 2.0 dan OpenGL 3.2 ke bawah |
| Garis lebar (`WideLines`) | selalu tidak ada di D3D11, D3D12, Metal; di Vulkan tergantung implementasi |
| Topologi triangle fan | Metal dan Direct3D 11/12 |
| Geometry shader | Metal; eksperimental di lainnya |
| Timestamp GPU | opsional di beberapa API; ada di Vulkan, Metal, D3D, dan OpenGL 3.3 ke atas |
| Muat dan simpan pipeline cache | tidak berfungsi di sebagian backend |

Pelajaran: fitur “opsional” berarti **cek dulu**. Bagi pengguna QML murni, dampaknya muncul tidak langsung: MSAA tersedia atau tidak, efek shader tertentu bisa berbeda, dan GPU lama dengan OpenGL tua akan kehilangan fitur.

#### Konvensi koordinat

Backend berbeda dalam arah sumbu Y pada framebuffer dan ruang NDC, serta rentang kedalaman clip. QRhi menyediakan penyesuaian (`clipSpaceCorrMatrix()`, `isYUpInFramebuffer()`, `isYUpInNDC()`). Item bawaan Qt Quick sudah menanganinya. **Kode kustom** (node C++ di 11.1.8, shader di 11.3, pembacaan balik piksel) wajib memperhitungkannya, sebab hasil yang tampak benar di satu backend bisa terbalik di backend lain.

#### Pembuatan pipeline dan cache

Backend modern (Vulkan, Metal, D3D) membuat objek *pipeline* yang mahal pada pemakaian pertama; ini sumber tersendat pada frame pertama sebuah efek. Dokumentasi QRhi: di Vulkan cache ini adalah `VkPipelineCache`; di D3D11 yang disimpan adalah hasil kompilasi HLSL ke bytecode (bisa memangkas waktu start dengan sangat besar bila banyak sumber HLSL); di OpenGL “cache” disimulasikan lewat biner program shader bila driver mendukung. Sejak 6.x Qt Quick dapat menyimpan dan memuat cache itu lewat `QQuickGraphicsConfiguration`. Akibat praktis: **frame pertama tidak mewakili**; ukur setelah pemanasan.

#### Thread dan frame in flight

Satu instans QRhi hanya boleh dipakai satu thread; pada loop `threaded` (11.1.4), thread render memiliki QRhi-nya sendiri. Backend seperti Vulkan dan Metal membolehkan CPU mendahului GPU sampai N frame (biasanya 2), sehingga latensi masukan hingga tampilan bisa lebih besar di backend tertentu.

#### Cara membandingkan (rangkuman)

1. Pilih adegan uji yang mewakili aplikasi (bukan hanya yang paling sederhana).
2. Jalankan di backend A dan B dengan `QSG_INFO=1`, simpan log.
3. Bandingkan tampilan, lalu pengukuran 11.1.5: `FrameAnimation` dan `qt.scenegraph.time.renderloop`.
4. Abaikan beberapa frame pertama (pemanasan pipeline).
5. Bila ada beda tampilan, kecilkan adegan sampai satu elemen penyebab; itulah bahan laporan bug.

#### Tips dan kesalahan umum

- Uji di minimal dua backend sebelum merilis fitur visual baru.
- Ukur setelah pemanasan; abaikan frame pertama.
- **Kesalahan:** menyimpulkan “Vulkan lebih lambat” dari frame pertama saja. *Solusi:* ukur kondisi mapan.
- **Kesalahan:** kode kustom yang hanya diuji di OpenGL lalu terbalik di backend lain. *Solusi:* uji lintas backend dan pakai fungsi koreksi QRhi.

**Rujukan 11.2.3:** [QRhi: fitur dan flag](https://doc.qt.io/qt-6/qrhi.html#Feature-enum) · [QRhi: pipeline cache](https://doc.qt.io/qt-6/qrhi.html#Flag-enum) · [QShader](https://doc.qt.io/qt-6/qshader.html)

---

### 11.2.4 Renderer software dan batasannya

**Mini-daftar isi:** dua makna “software” · adaptasi Software (cara kerja, batasan) · rasterizer software di balik API · memilih di antara keduanya · eksperimen dengan Lab F · tips dan kesalahan umum.

#### Dua makna yang sering tertukar (audit B2)

| Aspek | (a) Adaptasi *Software* Qt Quick | (b) Rasterizer software di balik API grafis |
| --- | --- | --- |
| Apa itu | renderer alternatif yang memakai paint engine raster (QPainter) untuk menggambar isi scene graph | implementasi software dari OpenGL, Vulkan, atau Direct3D: Mesa llvmpipe dan lavapipe, WARP di Windows |
| Lewat RHI? | tidak | ya |
| Shader dan `ShaderEffect` | tidak didukung | didukung, tetapi lambat |
| Cara memilih | `QT_QUICK_BACKEND=software`, atau `setGraphicsApi(QSGRendererInterface::Software)` | OpenGL: `LIBGL_ALWAYS_SOFTWARE=true`. Vulkan atau Direct3D: `QSG_RHI_PREFER_SOFTWARE_RENDERER=1` |
| Kegunaan | perangkat tanpa API grafis 3D; mengisolasi masalah RHI | menguji fitur penuh tanpa GPU; mengisolasi bug driver GPU; mesin virtual |

#### (a) Adaptasi Software: cara kerja dan batasan

Menurut dokumentasi, adaptasi Software adalah renderer alternatif Qt Quick yang memakai **paint engine raster** untuk menggambar isi scene graph, bukan API grafis 3D ber-akselerasi. Ia dulu bernama *Qt Quick 2D Renderer*. Kebanyakan aplikasi dapat berjalan tanpa perubahan, tetapi **fitur dan optimasi tertentu tidak tersedia, dan upaya memakai fitur yang tak didukung diabaikan** (tanpa galat). Daftar batasannya:

- **`ShaderEffect` tidak dapat dirender.** Efek yang dibangun di atas shader (misalnya `MultiEffect` di Lab F) ikut hilang karena dasarnya sama.
- **Efek partikel tidak dapat dirender.** Dokumentasi menyarankan membuangnya dari scene; bila tetap ada, ia masih memakan pemrosesan walau tak terlihat.
- **Qt Quick 3D tidak didukung** untuk konten 3D.
- **Teks** dirender dengan rasterisasi software: kualitasnya mirip `Text.NativeRendering` dan kurang baik saat ditransformasi, misalnya diskalakan.
- **Partial update:** hanya area yang berubah yang dikirim ke layar, yang dapat meningkatkan performa banyak aplikasi. `QSG_SOFTWARE_RENDERER_FORCE_PARTIAL_UPDATES=0` mematikannya (berdampak buruk pada performa).
- **High DPI** didukung, tetapi pada skala pecahan (bukan bilangan bulat) partial update dinonaktifkan dan seluruh jendela digambar ulang tiap frame. `QSG_SOFTWARE_RENDERER_FORCE_PARTIAL_UPDATES=1` memaksanya, dengan risiko artefak; jangan dipakai tanpa pengujian menyeluruh.
- Alat visualisasi renderer bawaan (`QSG_VISUALIZE`, 11.1.5) adalah milik renderer batching; jangan berharap ia bekerja di sini *\[ukur\]*.

Kapan berguna: perangkat tanpa dukungan API 3D, dan **diagnosis**: bila bug hilang di adaptasi Software, lapisan RHI atau driver patut dicurigai.

#### (b) Rasterizer software di balik API grafis

- **OpenGL:** Mesa menyediakan `LIBGL_ALWAYS_SOFTWARE=true` (dokumentasi Mesa: selalu pakai software rendering), yang biasanya berarti llvmpipe.
- **Vulkan dan Direct3D:** `QSG_RHI_PREFER_SOFTWARE_RENDERER=1` memetakan ke flag RHI `PreferSoftwareRenderer`: backend memilih adaptor atau perangkat fisik yang merender di CPU (di Direct3D adaptor “Basic Render Driver”, di Vulkan perangkat bertipe CPU). Bila tak ada atau tak bisa ditentukan, flag diabaikan. Di Arch, driver Vulkan software (lavapipe) biasanya datang dari paket `vulkan-swrast`; periksa dengan `pacman -Ss swrast`.
- Dokumentasi QRhi juga menyebut bahwa mesin seperti Qt Quick punya logika fallback yang mencoba `create()` ulang dengan flag berbeda, misalnya `PreferSoftwareRenderer`. Perilaku persisnya bergantung platform dan versi.
- Jalur ini menjalankan **fitur penuh** (shader, efek), hanya lambat. Pada llvmpipe loop render bawaan adalah `basic` (11.1.4).

#### Memilih di antara keduanya

| Tujuan | Pilih |
| --- | --- |
| Menjalankan UI sederhana di perangkat tanpa GPU atau API 3D | (a) adaptasi Software, dengan UI yang dirancang tanpa shader |
| Menguji apakah suatu bug berasal dari driver GPU | (b) rasterizer software |
| Menguji apakah suatu bug berasal dari RHI atau backend | (a) dan ganti backend |
| Menjalankan aplikasi berefek di mesin virtual | (b), dengan harapan performa rendah |

#### Eksperimen dengan Lab F

```bash
QSG_INFO=1 QSG_RHI_BACKEND=opengl qml6 Backend.qml
QT_QUICK_BACKEND=software qml6 Backend.qml
LIBGL_ALWAYS_SOFTWARE=true QSG_INFO=1 QSG_RHI_BACKEND=opengl qml6 Backend.qml
QSG_RHI_PREFER_SOFTWARE_RENDERER=1 QSG_INFO=1 QSG_RHI_BACKEND=vulkan qml6 Backend.qml
```

- Baris 1: OpenGL di GPU Anda. Baris 2: adaptasi Software. Baris 3: OpenGL lewat rasterizer software Mesa. Baris 4: Vulkan dengan preferensi perangkat software (diabaikan bila tak ada).
- Perhatikan pada tiap baris: judul API (`GraphicsInfo`), tampil tidaknya kartu buram, dan nama renderer atau perangkat di log `QSG_INFO`.

| Konfigurasi | `GraphicsInfo.api` | Kartu buram | Catatan |
| --- | --- | --- | --- |
| OpenGL di GPU | OpenGL | harus tampil | *\[ukur\]* |
| Adaptasi Software | Software | tidak tampil | fitur tak didukung diabaikan |
| OpenGL + `LIBGL_ALWAYS_SOFTWARE` | OpenGL | harus tampil | lambat; log memuat nama renderer software *\[ukur\]* |
| Vulkan + preferensi software | Vulkan | harus tampil bila perangkat software ada | *\[ukur\]* |

#### Tips dan kesalahan umum

- Rancang UI yang harus berjalan tanpa GPU sebagai **dua jalur**: jalur dasar tanpa shader, dan jalur efek (11.2.6).
- Jangan menilai performa di rasterizer software; ia alat diagnosis, bukan tolok ukur.
- **Kesalahan:** mencampur dua makna “software”. *Solusi:* tanyakan: apakah RHI masih dipakai (b) atau tidak (a)?
- **Kesalahan:** memakai `ShaderEffect` atau partikel di UI yang harus tampil di adaptasi Software. *Solusi:* deteksi dengan `GraphicsInfo.api` dan sediakan tampilan alternatif.
- **Kesalahan:** pada skala pecahan, heran mengapa adaptasi Software lambat. *Solusi:* partial update mati; pertimbangkan skala bilangan bulat.

**Rujukan 11.2.4:** [Qt Quick Software Adaptation](https://doc.qt.io/qt-6/qtquick-visualcanvas-adaptations-software.html) · [Scene Graph Adaptations](https://doc.qt.io/qt-6/qtquick-visualcanvas-adaptations.html) · [QRhi: flag PreferSoftwareRenderer](https://doc.qt.io/qt-6/qrhi.html#Flag-enum) · [Mesa: environment variables](https://docs.mesa3d.org/envvars.html) · [GraphicsInfo](https://doc.qt.io/qt-6/qml-qtquick-graphicsinfo.html)

---

### 11.2.5 Diagnosa masalah driver

**Mini-daftar isi:** alur triase · mengumpulkan informasi · validation layer · uji silang backend dan driver · frame capture · melaporkan bug · tabel gejala · tips dan kesalahan umum.

#### Alur triase

```text
Gejala rendering aneh (artefak, layar hitam, crash, lambat)
   |
   v
1. Reproduksi minimal: adakah satu Item penyebabnya?
   |
   v
2. Ganti backend: opengl <-> vulkan (QSG_RHI_BACKEND)
   |-- hilang di backend lain --> dugaan kuat: backend atau driver
   |-- tetap ada ---------------+
                                 v
3. Rasterizer software (LIBGL_ALWAYS_SOFTWARE=true, QSG_RHI_PREFER_SOFTWARE_RENDERER=1)
   |-- hilang --> dugaan: driver GPU (atau perilaku tak terdefinisi yang kebetulan jalan)
   |-- tetap  --> dugaan: QML atau kode kustom Anda
                                 v
4. Debug atau validation layer (QSG_RHI_DEBUG_LAYER=1): baca peringatan
                                 v
5. Frame capture (RenderDoc) untuk melihat perintah dan state
                                 v
6. Laporkan: versi, backend, log QSG_INFO, repro minimal
```

Hasil tiap langkah adalah **petunjuk, bukan bukti**; gabungkan beberapa petunjuk sebelum menyimpulkan.

#### Mengumpulkan informasi

```bash
pacman -Q qt6-base qt6-declarative mesa
lspci -k | grep -A3 -E 'VGA|3D'
glxinfo -B
vulkaninfo --summary
QSG_INFO=1 QT_LOGGING_RULES='qt.rhi.*=true' qml6 Backend.qml 2> info.txt
journalctl -k -b | grep -i -E 'drm|gpu'
```

- `pacman -Q` = versi paket Qt dan Mesa yang terpasang.
- `lspci -k` = daftar perangkat PCI beserta driver kernel yang dipakai (*Kernel driver in use*); `grep -A3 -E 'VGA|3D'` mencetak baris yang memuat VGA atau 3D plus 3 baris sesudahnya (`-A3`).
- `glxinfo -B` (paket `mesa-utils`) = ringkasan OpenGL; nama renderer yang memuat llvmpipe berarti software.
- `vulkaninfo --summary` (paket `vulkan-tools`) = daftar perangkat dan driver Vulkan.
- `... 2> info.txt` = simpan log Qt (stderr) ke berkas; tutup jendela lalu baca dengan `less info.txt`.
- `journalctl -k -b` = pesan kernel sejak boot ini; disaring dengan `grep -i -E 'drm|gpu'` (`-i` = abaikan besar-kecil huruf) untuk pesan driver grafis.

#### Validation layer

`QSG_RHI_DEBUG_LAYER=1` meminta lapisan debug atau validasi API, **di mana berlaku (Vulkan dan Direct3D)** dan bila terpasang. Untuk Vulkan, lapisannya `VK_LAYER_KHRONOS_validation`; di Arch paketnya `vulkan-validation-layers`. Dokumentasi QRhi: pesan Vulkan diarahkan ke `qDebug`, jadi tampil seperti peringatan Qt biasa. Contoh: `QSG_RHI_DEBUG_LAYER=1 QSG_RHI_BACKEND=vulkan qml6 Backend.qml 2> vk.txt`. Peringatan validasi sering menunjuk penyebab sebenarnya; tetapi untuk item bawaan Qt Quick yang bersih, pesan yang muncul patut dilaporkan ke Qt, bukan diatasi sendiri.

#### Uji silang driver (opsional)

- `MESA_LOADER_DRIVER_OVERRIDE` memilih driver Mesa lain, misalnya `zink` (OpenGL di atas Vulkan), bila tersedia di build Mesa Anda. Berguna sebagai pembanding A/B.
- `DRI_PRIME` memilih GPU lain pada laptop hibrida (11.2.2).
- Variabel Mesa lain seperti `MESA_GL_VERSION_OVERRIDE` hanya untuk pengembang; jangan dipakai sebagai solusi.

#### Frame capture

Aplikasi Qt yang merender lewat QRhi, dari sisi API grafis, tidak berbeda dari aplikasi 3D lain, sehingga alat debugging game berlaku. Dokumentasi QRhi menyebut: **RenderDoc** (Windows dan Linux; OpenGL, Vulkan, D3D11/12) untuk menangkap frame dan memeriksa perintah serta state pipeline, dan alat vendor seperti NVIDIA Nsight Graphics (Windows dan Linux) serta AMD Radeon GPU Profiler untuk waktu dan informasi perangkat keras. Backend dapat memberi nama pada grup perintah dan sumber daya (debug marker) bila diaktifkan, yang sangat membantu pada frame besar. RenderDoc bersifat GUI; di Arch periksa paketnya dengan `pacman -Ss renderdoc`.

#### Melaporkan bug

Sertakan: versi Qt dan Mesa atau driver proprietari, nama GPU, backend yang dipakai, keluaran `QSG_INFO=1`, perintah yang dijalankan, QML minimal yang mereproduksi, tangkapan layar, serta hasil di backend lain dan di rasterizer software. Tempat melapor: [Qt Bug Tracker](https://bugreports.qt.io) untuk dugaan masalah Qt, [Mesa issues](https://gitlab.freedesktop.org/mesa/mesa/-/issues) untuk dugaan masalah driver Mesa.

#### Gejala, dugaan, dan uji pertama

| Gejala | Dugaan umum | Uji pertama |
| --- | --- | --- |
| Jendela hitam atau kosong tanpa galat | inisialisasi backend atau driver gagal | `QSG_INFO=1`, ganti backend, rasterizer software |
| Artefak hanya di satu backend | bug driver, atau kode kustom yang bergantung konvensi koordinat | bandingkan backend; RenderDoc |
| Tersendat hanya pada frame awal efek | pembuatan pipeline | ukur setelah pemanasan (11.2.3) |
| Crash saat start dengan Vulkan | driver atau ICD Vulkan bermasalah | `vulkaninfo --summary`; coba `QSG_RHI_BACKEND=opengl` |
| Sangat lambat di mesin virtual | rasterizer software | `glxinfo -B`: cari llvmpipe |
| Efek tidak tampil sama sekali | adaptasi Software aktif | `GraphicsInfo.api` |

#### Tips dan kesalahan umum

- Catat versi paket (`pacman -Q`) tiap kali menguji; Arch bergulir, dan bug sering bergantung kombinasi versi.
- Kecilkan adegan sampai satu elemen penyebab sebelum menuduh siapa pun.
- **Kesalahan:** menganggap bug rendering pasti bug QML padahal berasal dari driver. *Solusi:* jalankan alur triase di atas sebelum menulis ulang QML.
- **Kesalahan:** menganggap bug pasti di driver padahal QML atau kode kustom salah. *Solusi:* uji di rasterizer software dan lewat validation layer.
- **Kesalahan:** melapor tanpa versi dan repro minimal. *Solusi:* ikuti daftar “Melaporkan bug”.

**Rujukan 11.2.5:** [QRhi: Troubleshooting and Profiling](https://doc.qt.io/qt-6/qrhi.html#troubleshooting-and-profiling) · [RenderDoc](https://renderdoc.org/) · [Vulkan Validation Layers](https://github.com/KhronosGroup/Vulkan-ValidationLayers) · [Mesa: environment variables](https://docs.mesa3d.org/envvars.html)

---

### 11.2.6 (TAMBAHAN) Menyiapkan fallback di aplikasi

*Bagian tambahan dari audit B2 dan B4: kurikulum mencantumkan “tidak menyiapkan fallback software” sebagai kesalahan umum tetapi tidak pernah mengajarkannya.*

**Mini-daftar isi:** mengapa perlu · strategi · contoh C++ · jalur dua di QML · tips dan kesalahan umum.

#### Mengapa perlu

Memaksa API lewat `setGraphicsApi()` berarti aplikasi **gagal** bila API itu tak ada. Sebaliknya, bila Anda tidak memaksa apa pun, Qt memakai bawaan platform (OpenGL di Linux). Fallback adalah keputusan Anda: kapan memilih API tertentu, apa yang terjadi bila gagal, dan bagaimana UI bersikap bila efek shader tak tersedia.

| Strategi | Kapan | Harga |
| --- | --- | --- |
| Biarkan bawaan Qt | sebagian besar aplikasi | tak ada kendali; tak ada fitur khusus API |
| Pilih API, lalu mundur bila tak ada (probe) | butuh fitur Vulkan | kode tambahan; probe tidak menjamin driver sehat |
| Override oleh pengguna lewat variabel lingkungan | dukungan teknis, pengujian | harus didokumentasikan |
| Deteksi adaptasi Software di QML dan matikan efek shader | menyasar perangkat tanpa GPU | dua jalur tampilan |

#### Contoh C++: coba Vulkan, mundur ke OpenGL

```cpp
#include <QGuiApplication>
#include <QQmlApplicationEngine>
#include <QQuickWindow>
#include <QSGRendererInterface>
#if QT_CONFIG(vulkan)
#include <QVulkanInstance>
#endif

int main(int argc, char *argv[])
{
    QGuiApplication app(argc, argv);

    if (qEnvironmentVariableIsEmpty("QSG_RHI_BACKEND")) {   // hormati pilihan pengguna
#if QT_CONFIG(vulkan)
        QVulkanInstance probe;
        if (probe.create()) {
            probe.destroy();
            QQuickWindow::setGraphicsApi(QSGRendererInterface::Vulkan);
        } else {
            QQuickWindow::setGraphicsApi(QSGRendererInterface::OpenGL);
        }
#endif
    }

    QQmlApplicationEngine engine;
    engine.loadFromModule("Lab", "Main");
    return app.exec();
}
```

| Kode | Arti |
| --- | --- |
| `#if QT_CONFIG(vulkan)` ... `#endif` | kompilasi bagian ini hanya bila Qt Anda dibangun dengan dukungan Vulkan |
| `qEnvironmentVariableIsEmpty("QSG_RHI_BACKEND")` | benar bila variabel itu tidak diatur atau kosong; bila pengguna mengaturnya, kode kita tidak menimpa |
| `QVulkanInstance probe; probe.create()` | mencoba membuat instans Vulkan; hasil `true` berarti loader dan driver Vulkan dasar tersedia |
| `probe.destroy()` | melepas instans uji sebelum Qt Quick membuat miliknya sendiri |
| `setGraphicsApi(... Vulkan)` atau `(... OpenGL)` | menetapkan API sebelum jendela pertama |
| `engine.loadFromModule("Lab", "Main")` | memuat tipe `Main` dari modul `Lab` (Modul 8.3 dan 10.3) |

Keterbatasan yang jujur: `probe.create()` hanya membuktikan instans Vulkan bisa dibuat; kegagalan yang lebih dalam (perangkat, swapchain) tidak tertangkap. Karena itu tetap sediakan override lewat variabel lingkungan dan petunjuk bagi pengguna. Untuk mesin yang sama sekali tanpa GPU, jalur terakhirnya adalah adaptasi Software lewat `QT_QUICK_BACKEND=software`.

#### Jalur dua di QML

```qml
MultiEffect {
    source: kartu
    visible: GraphicsInfo.api !== GraphicsInfo.Software
    blurEnabled: true
}
```

- `GraphicsInfo.api !== GraphicsInfo.Software` = benar bila **bukan** adaptasi Software; efek hanya ditampilkan bila shader tersedia.
- Di jalur Software, tampilkan alternatif sederhana (misalnya persegi berwarna tanpa blur) agar UI tetap bermakna.

#### Tips dan kesalahan umum

- Hormati variabel lingkungan pengguna; jangan menimpanya dari kode.
- Catat backend terpilih (`QSG_INFO`, atau `GraphicsInfo.api`) di log aplikasi untuk memudahkan dukungan.
- **Kesalahan:** memaksa Vulkan tanpa probe lalu aplikasi tidak mau start. *Solusi:* probe dan fallback, atau biarkan bawaan.
- **Kesalahan:** menganggap probe menjamin Vulkan sehat. *Solusi:* sediakan override.
- **Kesalahan:** tak menyiapkan jalur untuk perangkat tanpa shader. *Solusi:* deteksi dengan `GraphicsInfo.api` dan rancang dua jalur.

**Rujukan 11.2.6:** [QSGRendererInterface](https://doc.qt.io/qt-6/qsgrendererinterface.html) · [QVulkanInstance](https://doc.qt.io/qt-6/qvulkaninstance.html) · [QQuickWindow](https://doc.qt.io/qt-6/qquickwindow.html) · [GraphicsInfo](https://doc.qt.io/qt-6/qml-qtquick-graphicsinfo.html)

---

### Terminologi esensial (Modul 11.2)

| Istilah | Arti |
| --- | --- |
| RHI, QRhi | *Rendering Hardware Interface*: lapisan abstraksi yang membuat satu kode berjalan di banyak API grafis |
| Backend | implementasi RHI untuk satu API: OpenGL, Vulkan, Metal, Direct3D 11 atau 12, Null |
| API grafis | antarmuka pemrograman ke GPU (OpenGL, Vulkan, Metal, Direct3D) |
| Driver GPU | perangkat lunak vendor atau Mesa yang menerjemahkan API menjadi perintah untuk GPU |
| Adaptasi Software | renderer Qt Quick berbasis QPainter (paint engine raster) tanpa RHI |
| Rasterizer software | implementasi software dari API grafis (llvmpipe, lavapipe, WARP) |
| llvmpipe, lavapipe | rasterizer software Mesa untuk OpenGL dan untuk Vulkan |
| Adaptor, perangkat fisik | GPU (atau penggantinya) yang dipilih backend; `PreferSoftwareRenderer` memilih yang berbasis CPU |
| `.qsb`, `QShader` | format shader terkemas multi-API (11.3) |
| Command buffer | daftar perintah yang direkam, dieksekusi saat frame diselesaikan |
| Pipeline, pipeline cache | objek status gambar yang mahal dibuat, dan cache-nya untuk mempercepat start |
| Validation layer | lapisan pemeriksa penggunaan API yang benar, dipasang di atas driver |
| Fallback | jalur cadangan bila pilihan utama gagal |
| `QSG_RHI_BACKEND` | *Qt Scene Graph, RHI, backend* |
| `QT_QUICK_BACKEND` | *Qt Quick, backend* (memilih adaptasi Software) |
| `LIBGL_ALWAYS_SOFTWARE` | *libGL, selalu software*: variabel Mesa |
| `DRI_PRIME` | variabel Mesa untuk memilih GPU (*Direct Rendering Infrastructure, PRIME*) |

### Hubungan dengan modul lain

```text
11.1 Scene graph dan render loop ---> 11.2 RHI dan renderer software ---> 11.3 Shader dan efek kustom
    (renderer, QSG_INFO, log)            (backend, GraphicsInfo,              (.qsb per backend; software
                                          software, triase driver)             tidak mendukung ShaderEffect)
                                                     |
                                                     +-----------------> 11.4 Profiling dan optimasi
                                                                         (ukur lintas backend, alat GPU)
```

- **Dari 11.1:** renderer dan render loop berada di atas RHI; `QSG_INFO` dan kategori log dipakai ulang; `basic` lazim di llvmpipe.
- **Dari Fase 8 dan 10:** CMake dan registrasi tipe (8.3, 10.3) membentuk proyek tempat kode `main()` 11.2.6 berada.
- **Ke 11.3:** shader harus berbentuk `.qsb` karena backend berbeda; `ShaderEffect` tidak tampil di adaptasi Software.
- **Ke 11.4:** profiling harus mencatat backend dan driver; frame capture dan alat vendor melengkapi QML Profiler.

### Latihan 15 menit (protokol yang diperjelas)

Tujuan kurikulum: *membandingkan tampilan dan keluaran `QSG_INFO=1` pada dua backend berbeda, lalu pada renderer software.* Protokol:

1. Simpan **Lab F** (`Backend.qml`) di `~/lab/fase11`.
2. Jalankan `QSG_INFO=1 QSG_RHI_BACKEND=opengl qml6 Backend.qml 2> opengl.txt`; catat judul API dan apakah kartu buram tampil.
3. Jalankan `QSG_INFO=1 QSG_RHI_BACKEND=vulkan qml6 Backend.qml 2> vulkan.txt`; bila gagal, itu data berharga: simpan pesannya.
4. Jalankan `QT_QUICK_BACKEND=software qml6 Backend.qml 2> software.txt`.
5. Bandingkan dengan `diff opengl.txt vulkan.txt | less`, lalu cari nama GPU, driver, dan versi API.
6. Isi tabel (isinya milik mesin Anda):

| Konfigurasi | `GraphicsInfo.api` | GPU dan driver (dari log) | Kartu buram | Catatan |
| --- | --- | --- | --- | --- |
| opengl | *\[ukur\]* | *\[ukur\]* | *\[ukur\]* |  |
| vulkan | *\[ukur\]* | *\[ukur\]* | *\[ukur\]* |  |
| software | *\[ukur\]* | tidak berlaku | *\[ukur\]* |  |

7. Tulis satu kalimat kesimpulan, misalnya: “Di mesin ini OpenGL dan Vulkan menampilkan blur; adaptasi Software tidak.”
8. Tambahan: ulangi Lab A dengan `FrameAnimation` (11.1.5) di tiap backend dan bandingkan `frameTime`; coba juga baris rasterizer software di 11.2.4.

### Cek pemahaman, dengan kunci jawaban

1. **Fitur apa yang hilang pada renderer software?** *Jawaban:* pada adaptasi Software: `ShaderEffect` (dan efek berbasis shader), efek partikel, serta Qt Quick 3D; teks memakai rasterisasi software yang kurang baik saat diskalakan; partial update tidak berlaku pada skala pecahan; fitur yang tak didukung diabaikan tanpa galat. Pada rasterizer software di balik API, fitur tetap ada tetapi lambat.
2. **Mengapa `setGraphicsApi()` harus dipanggil sebelum jendela dibuat?** *Jawaban:* scene graph dan RHI dibuat saat jendela pertama; sesudahnya API tak dapat diganti. Memaksa API yang tak tersedia membuat inisialisasi gagal, bukan mundur otomatis.
3. **Apa beda adaptasi Software dengan rasterizer software?** *Jawaban:* adaptasi Software menggambar dengan QPainter tanpa RHI dan tanpa shader; rasterizer software (llvmpipe, lavapipe, WARP) adalah GPU “palsu” di CPU yang tetap dipakai lewat RHI dengan fitur penuh.
4. **Backend bawaan di Arch, dan bagaimana membuktikannya?** *Jawaban:* OpenGL; buktikan dengan `GraphicsInfo.api` atau `QSG_INFO=1`.
5. **Apa langkah triase pertama untuk bug rendering?** *Jawaban:* reproduksi minimal, lalu ganti backend; bug yang hilang di backend lain mengarah ke backend atau driver.

### Kesalahan umum (ringkasan modul)

| Kesalahan | Mengapa terjadi | Solusi |
| --- | --- | --- |
| Menganggap bug rendering pasti bug QML | efek driver mirip bug logika | jalankan alur triase 11.2.5 |
| Memanggil `setGraphicsApi` terlambat | jendela sudah dibuat | panggil paling awal di `main()` |
| Tidak menyiapkan fallback | mengira Qt mundur otomatis | 11.2.6 |
| Mencampur dua makna “software” | istilah yang sama | tanyakan apakah RHI masih dipakai |
| Menilai performa di rasterizer software | tak ada GPU di mesin uji | ukur di perangkat keras nyata |
| Menyimpulkan dari frame pertama | pembuatan pipeline | ukur setelah pemanasan |

### Referensi (Modul 11.2)

- [QRhi](https://doc.qt.io/qt-6/qrhi.html) · [RHI Window Example](https://doc.qt.io/qt-6/qtgui-rhiwindow-example.html)
- [Qt Quick Scene Graph](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html) · [Scene Graph Adaptations](https://doc.qt.io/qt-6/qtquick-visualcanvas-adaptations.html) · [Software Adaptation](https://doc.qt.io/qt-6/qtquick-visualcanvas-adaptations-software.html)
- [GraphicsInfo](https://doc.qt.io/qt-6/qml-qtquick-graphicsinfo.html) · [QQuickGraphicsConfiguration](https://doc.qt.io/qt-6/qquickgraphicsconfiguration.html) · [QQuickWindow](https://doc.qt.io/qt-6/qquickwindow.html) · [QSGRendererInterface](https://doc.qt.io/qt-6/qsgrendererinterface.html)
- [Qt Quick 3D Graphics Requirements](https://doc.qt.io/qt-6.3/qtquick3d-requirements.html)
- [Mesa: environment variables](https://docs.mesa3d.org/envvars.html) · [Arch Wiki: PRIME](https://wiki.archlinux.org/title/PRIME)
- [RenderDoc](https://renderdoc.org/) · [Vulkan Validation Layers](https://github.com/KhronosGroup/Vulkan-ValidationLayers)

### Penutup

Anda kini tahu bahwa di bawah setiap frame ada juru bahasa dan sebuah driver, dan bahwa keduanya boleh diuji. Curiga dengan data, bukan dengan firasat, dan terus berevolusi.

---

## Modul 11.3 — Shader dan Efek Kustom

### Audit Modul 11.3

Teks kurikulum dibandingkan dengan halaman resmi Qt 6.12 (ShaderEffect, QSB Manual, qt\_add\_shaders) dan daftar berkas paket `qt6-shadertools` di Arch.

| # | Temuan | Tindakan di materi |
| --- | --- | --- |
| C1 | Kurikulum memakai `qml` dan `qsb`. Daftar berkas paket `qt6-shadertools` di Arch memuat `usr/lib/qt6/bin/qsb` (terverifikasi). Simlink bernama `qsb6` di `/usr/bin`, seperti `qml6`, kemungkinan ada tetapi **belum terverifikasi**. | Perintah memakai `qsb6`; bila tidak ada, pakai jalur penuh `/usr/lib/qt6/bin/qsb`. Cek: `ls /usr/bin \| grep qsb`. |
| C2 | `qsb --qt6 -o tint.frag.qsb tint.frag` benar, tetapi kurikulum tak menjelaskan bahwa **tanpa opsi target `qsb` hanya menghasilkan SPIR-V** (jalan di Vulkan saja). Bawaan Linux adalah OpenGL (11.2), jadi `.qsb` tanpa `--qt6` akan gagal di OpenGL. `--qt6` setara `--glsl "100 es,120,150" --hlsl 50 --msl 12`. | Dijelaskan di 11.3.3. |
| C3 | Kesalahan umum “urutan uniform tidak sesuai urutan properti” **tidak sesuai dokumentasi**. Pencocokan properti QML dengan anggota uniform dilakukan lewat **nama**. Yang diwajibkan: blok `std140` di binding 0; `qt_Matrix` di offset 0 dan `qt_Opacity` di offset 64 bila memakai shader bawaan; anggota kustom sesudahnya; blok **identik** di vertex dan fragment shader. | Kesalahan diganti dengan aturan sebenarnya di 11.3.2 dan 11.3.4. |
| C4 | Contoh `tint.frag`: warna dikirim ke shader dalam bentuk **premultiplied alpha** (dokumentasi). `Qt.rgba(1, 0.4, 0, 0.5)` menjadi `vec4(0.5, 0.2, 0, 0.5)`, sehingga `mix(c.rgb, tint.rgb, tint.a)` memberi kontribusi jingga sekitar 25 persen, bukan 50 persen yang tampaknya dimaksud. | Lab G memakai `kekuatan` terpisah dan membagi tint dengan alpha-nya; konsepnya diajarkan di 11.3.2. |
| C5 | Vertex shader untuk Qt Quick **wajib** diproses dengan `-b` (`BATCHABLE` di CMake). Kurikulum tak menyebutnya. | 11.3.3 dan 11.3.5. |
| C6 | Di Qt 6, `status` pada `ShaderEffect` selalu `Compiled` untuk berkas `.qsb`, dan `log` biasanya kosong; kesalahan tata letak baru muncul belakangan. Tak ada materi debug. | TAMBAHAN 11.3.7. |
| C7 | Gambar dari texture atlas (11.1.2) **disalin keluar** ke tekstur mandiri bila diberikan ke `ShaderEffect`, kecuali `supportsAtlasTextures` atau `qt_SubRect_<nama>`; `blending` bawaannya `true`. Keduanya penting bagi performa, tidak tercakup. | 11.3.4. |
| C8 | Celah: `layer.effect`, `layer.samplerName`, `MultiEffect` sebagai alternatif, serta peringatan bahwa `.qsb` dianggap **konten tepercaya**. | 11.3.4 dan 11.3.6. |

```text
Modul 11.3 — Shader dan Efek Kustom   (daftar yang diperbarui)
  11.3.1 Alur shader di Qt 6
  11.3.2 Menulis fragment shader                    [+ premultiplied alpha, tata letak std140]
  11.3.3 qsb dan qt_add_shaders                     [+ opsi target, -b, -d]
  11.3.4 ShaderEffect dan properti sebagai uniform  [+ pemetaan tipe, atlas, blending, layer.effect]
  11.3.5 Vertex shader dasar                        [+ mesh, BATCHABLE]
  11.3.6 Batas: renderer software                   [+ MultiEffect, keamanan]
  11.3.7 Debug shader                               [TAMBAHAN]
```

### Daftar isi modul 11.3

1. Peran dalam kurikulum dan prasyarat
2. Persiapan (Lab G)
3. 11.3.1 Alur shader di Qt 6
4. 11.3.2 Menulis fragment shader
5. 11.3.3 `qsb` dan `qt_add_shaders`
6. 11.3.4 `ShaderEffect` dan properti sebagai uniform
7. 11.3.5 Vertex shader dasar
8. 11.3.6 Batas: renderer software, MultiEffect, keamanan
9. 11.3.7 (TAMBAHAN) Debug shader
10. Terminologi, hubungan dengan modul lain, latihan, cek pemahaman, kesalahan umum, referensi

### Peran dalam kurikulum dan prasyarat

Modul 11.1 menjelaskan apa yang digambar dan kapan; 11.2 menjelaskan dengan apa ia digambar. Modul 11.3 menjelaskan **apa yang terjadi pada tiap piksel**: sebuah *shader* adalah resep kecil yang dijalankan GPU, secara paralel, untuk setiap titik sudut (*vertex*) dan setiap piksel (*fragment*). Dengan `ShaderEffect` Anda menulis resep itu sendiri: efek pewarnaan, blur, gelombang, lipatan halaman, dan sebagainya.

*Analogi dapur:* shader fragment adalah satu instruksi pada kartu resep, “ambil piksel ini, ubah warnanya begini”, yang dibacakan serentak kepada ribuan koki. Karena instruksinya sama dan masing-masing koki hanya melihat pikselnya sendiri, GPU sangat cepat; tetapi instruksinya tidak boleh bergantung pada hasil koki lain.

**Prasyarat:** Modul 11.2 (backend, `.qsb` per backend), 11.1.2 (atlas, opak dan alpha), 11.1.6 (layer). **Folder lab:** `~/lab/fase11/shader`.

### Persiapan

```bash
mkdir -p ~/lab/fase11/shader && cd ~/lab/fase11/shader
command -v qsb6 || ls /usr/lib/qt6/bin/qsb
cp $(find /usr/share/icons -name '*.png' -size -8k | head -n 1) foto.png
```

- Baris 2: cetak lokasi `qsb6` bila ada di PATH; bila tidak, tampilkan jalur asli `/usr/lib/qt6/bin/qsb`. Bila hanya yang kedua yang ada, pakai jalur itu menggantikan `qsb6` di seluruh materi.
- Baris 3: salin satu ikon kecil sebagai `foto.png` (ganti dengan gambar Anda sendiri bila mau).
- Paket: `qt6-shadertools` berisi `qsb`. Cek `pacman -Q qt6-shadertools`.

---

### 11.3.1 Alur shader di Qt 6

**Mini-daftar isi:** mengapa berubah dari Qt 5 · satu sumber, banyak terjemahan · offline atau saat build · peran `.qsb` · tips dan kesalahan umum.

#### Konsep dan filosofi

Di Qt 5, efek ditulis sebagai kode sumber GLSL (bahasa shader OpenGL), sering tertanam sebagai string di QML. Di Qt 6, Qt Quick memakai banyak API grafis (11.2), dan masing-masing punya bahasa shader sendiri: GLSL, HLSL (Direct3D), MSL (Metal), dan SPIR-V (Vulkan). Menulis satu string GLSL tidak lagi memadai. Maka dokumentasi menetapkan **satu bahasa sumber**, GLSL yang kompatibel dengan Vulkan, yang dikompilasi menjadi **SPIR-V**, lalu diambil informasi refleksinya (input, output, blok uniform, sampler), lalu diterjemahkan ke bahasa lain. Semua hasil dikemas dalam satu paket berekstensi **`.qsb`**. Proses ini dilakukan offline atau paling lambat saat build; saat runtime scene graph dan lapisan RHI hanya memakai `.qsb`.

Filosofinya: **tulis sekali, terjemahkan di muka, pilih saat runtime.** Itulah jawaban kunci atas pertanyaan “mengapa shader Qt 6 harus dikompilasi menjadi `.qsb`”: agar satu shader berjalan di semua backend, dan agar kesalahan sintaks tertangkap saat build, bukan di komputer pengguna.

```text
tint.frag  (GLSL gaya Vulkan, #version 440)
    |   qsb: kompilasi (glslang)
    v
SPIR-V 1.0 ----------> informasi refleksi (input, output, blok uniform, sampler)
    |   qsb: terjemahkan (SPIRV-Cross)
    +--> GLSL 100 es / 120 / 150     (OpenGL dan OpenGL ES)
    +--> HLSL 50                     (Direct3D)
    +--> MSL 12                      (Metal)
    |
    v
tint.frag.qsb  (satu paket)                      <-- build time atau offline
    |
    v
ShaderEffect { fragmentShader: 'tint.frag.qsb' } <-- QML
    |
    v
RHI memilih varian untuk backend yang aktif       <-- runtime
```

#### Tips dan kesalahan umum

- Anggap `.qsb` sebagai “hasil kompilasi”, seperti berkas objek: simpan sumber `.frag`, bangun `.qsb`.
- Dokumentasi: berkas `.qsb` dan shader dianggap **konten tepercaya**; jangan memuat shader dari pengguna.
- **Kesalahan:** menulis string GLSL di QML seperti di Qt 5. *Solusi:* pindahkan ke berkas `.frag`, ubah ke GLSL gaya Vulkan, bangun `.qsb`.

**Rujukan 11.3.1:** [ShaderEffect: Shaders](https://doc.qt.io/qt-6/qml-qtquick-shadereffect.html#shaders) · [Qt Shader Tools](https://doc.qt.io/qt-6/qtshadertools-index.html) · [QShader](https://doc.qt.io/qt-6/qshader.html)

---

### 11.3.2 Menulis fragment shader

**Mini-daftar isi:** anatomi shader · aturan GLSL gaya Vulkan · tata letak std140 · premultiplied alpha · Lab G (shader) · penjelasan baris demi baris · opsi lain · tips dan kesalahan umum.

#### Anatomi dan aturan (menurut dokumentasi ShaderEffect)

- Baris pertama `#version 440` (atau `450`).
- Input dan output memakai kata kunci modern `in` dan `out`, **dengan lokasi**: `layout(location = 0) in vec2 ...`. Namespace lokasi input dan output terpisah, jadi keduanya boleh mulai dari 0.
- Fragment shader wajib punya satu keluaran `vec4` di lokasi 0 (lazimnya `fragColor`).
- **Tak ada** variabel `uniform` lepas: semua data ada di satu blok `layout(std140, binding = 0) uniform buf { ... }`.
- Sampler dideklarasikan terpisah dan memakai **binding mulai dari 1**: `layout(binding = 1) uniform sampler2D source;` (binding 0 dipakai blok uniform).
- Pakai `texture()`, bukan `texture2D()`. Kualifikasi presisi (`lowp`, `mediump`, `highp`) tidak dipakai.
- Titik asal tekstur scene graph di **kiri-atas**, bukan kiri-bawah seperti kebiasaan OpenGL.
- Bila hanya fragment shader yang diberikan, ia menerima koordinat tekstur dari vertex shader bawaan sebagai `vec2 qt_TexCoord0` di lokasi 0, dan dianjurkan memakai **nama yang sama**. Sampler bawaan bernama `source` di binding 1.

#### Blok uniform dan tata letak std140

Blok uniform berisi `qt_Matrix` (matriks transformasi gabungan, `mat4`) dan `qt_Opacity` (opasitas gabungan, `float`), lalu anggota kustom yang namanya sama dengan properti `ShaderEffect`. Dokumentasi: bila hanya satu shader yang Anda sediakan, `qt_Matrix` harus di offset 0 dan `qt_Opacity` di offset 64; anggota kustom sesudahnya. Ini wajib walau shader Anda tak memakai keduanya, sebab saat runtime hanya ada satu buffer uniform yang dipakai bersama oleh vertex dan fragment shader.

| Anggota | Tipe | Offset (byte) | Catatan std140 |
| --- | --- | --- | --- |
| `qt_Matrix` | `mat4` | 0 | 64 byte |
| `qt_Opacity` | `float` | 64 | 4 byte; sisanya sampai 80 adalah padding |
| `tint` | `vec4` | 80 | `vec4` harus rata di kelipatan 16 |
| `kekuatan` | `float` | 96 | 4 byte |

Karena itu urutan anggota kustom *boleh* bebas, tetapi **perhitungan offset** harus mengikuti std140, dan kedua shader harus mendeklarasikan blok yang **identik**, termasuk anggota yang tidak dipakai salah satunya. Nama anggota harus cocok, karena pada sebagian API blok diubah menjadi struct. Nama blok (`buf`) bebas tetapi harus sama di kedua shader.

#### Premultiplied alpha (konsep kunci)

Warna *premultiplied* artinya komponen RGB sudah dikalikan alpha. Piksel merah setengah transparan: biasa `(1, 0, 0, 0.5)`, premultiplied `(0.5, 0, 0, 0.5)`. Dokumentasi menyatakan: tekstur dari `Image` dan `ShaderEffectSource` sudah premultiplied; `QColor` yang dikirim ke shader **dipremultiply lebih dulu** (`Qt.rgba(0.2, 0.6, 1.0, 0.5)` menjadi `vec4(0.1, 0.3, 0.5, 0.5)`); dan **keluaran fragment shader harus premultiplied**. Akibatnya, mencampur warna tanpa memperhatikan hal ini memberi hasil yang lebih redup dari niat (audit C4).

#### Lab G: shader pewarnaan

Simpan sebagai `tint.frag`:

```glsl
#version 440

layout(location = 0) in vec2 qt_TexCoord0;
layout(location = 0) out vec4 fragColor;

layout(std140, binding = 0) uniform buf {
    mat4 qt_Matrix;
    float qt_Opacity;
    vec4 tint;
    float kekuatan;
};
layout(binding = 1) uniform sampler2D source;

void main() {
    vec4 c = texture(source, qt_TexCoord0);
    vec3 warna = tint.a > 0.0 ? tint.rgb / tint.a : vec3(0.0);
    vec3 campur = mix(c.rgb, warna * c.a, kekuatan);
    fragColor = vec4(campur, c.a) * qt_Opacity;
}
```

| Kode | Arti |
| --- | --- |
| `#version 440` | versi bahasa: GLSL 4.40 gaya Vulkan |
| `layout(location = 0) in vec2 qt_TexCoord0;` | masukan: koordinat tekstur (2 angka) dari vertex shader bawaan, lokasi 0 |
| `layout(location = 0) out vec4 fragColor;` | keluaran: warna akhir piksel (merah, hijau, biru, alpha) di lokasi 0 |
| `layout(std140, binding = 0) uniform buf { ... };` | blok data dari aplikasi; `std140` = aturan tata letak; `binding = 0` = slot 0; `buf` = nama blok |
| `mat4 qt_Matrix;` | matriks transformasi 4 kali 4; wajib pertama, walau tak dipakai |
| `float qt_Opacity;` | opasitas gabungan item; wajib kedua |
| `vec4 tint;` | warna pewarna: properti QML bernama `tint` |
| `float kekuatan;` | seberapa kuat pewarnaan (0 sampai 1): properti QML bernama `kekuatan` |
| `layout(binding = 1) uniform sampler2D source;` | tekstur masukan di slot 1; namanya `source` = properti QML `source` |
| `vec4 c = texture(source, qt_TexCoord0);` | ambil warna tekstur pada koordinat piksel ini (sudah premultiplied) |
| `tint.a > 0.0 ? tint.rgb / tint.a : vec3(0.0)` | kembalikan warna tint ke bentuk biasa dengan membagi alpha; bila alpha 0, pakai hitam. `? :` = ternary |
| `warna * c.a` | premultiply lagi dengan alpha piksel, supaya cocok dengan `c.rgb` |
| `mix(c.rgb, ..., kekuatan)` | campuran linear: 0 = asli, 1 = tint penuh |
| `vec4(campur, c.a) * qt_Opacity` | susun warna akhir (alpha dipertahankan) lalu kalikan opasitas; keluaran tetap premultiplied |

#### Opsi lain: logika yang sama dengan cara berbeda

- **Hitam-putih** (latihan kurikulum): ganti isi `main()`: `vec4 c = texture(source, qt_TexCoord0); float g = dot(c.rgb, vec3(0.344, 0.5, 0.156)); fragColor = vec4(vec3(g), c.a) * qt_Opacity;` (bobot yang sama dengan contoh dokumentasi). `dot` = hasil kali titik: jumlah dari merah, hijau, biru yang masing-masing dibobot.
- **Tanpa shader:** `MultiEffect { source: foto; colorization: 0.5; colorizationColor: 'orange' }` (Qt 6.5 ke atas; 11.3.6).
- **Efek pada layer:** `layer.enabled: true; layer.effect: ShaderEffect { fragmentShader: ... }` (11.3.4).

#### Tips dan kesalahan umum

- Tulis shader sependek mungkin; setiap piksel menjalankannya.
- Selalu keluarkan warna **premultiplied** dan kalikan `qt_Opacity`.
- Salin blok uniform yang persis sama ke setiap shader yang berpasangan.
- **Kesalahan:** memakai shader OpenGL lama (`attribute`, `varying`, `gl_FragColor`, `texture2D`) tanpa konversi. *Solusi:* ubah ke GLSL gaya Vulkan (tabel migrasi dokumentasi).
- **Kesalahan:** mengira urutan anggota uniform harus mengikuti urutan properti. *Solusi:* yang menentukan adalah **nama**; yang harus dijaga adalah offset std140 dan blok identik.
- **Kesalahan:** `vec3` setelah `float` tanpa memahami padding. *Solusi:* hitung offset dengan tabel std140 dan periksa dengan `qsb6 -d` (11.3.7).
- **Kesalahan:** mencampur warna tanpa memikirkan premultiplied alpha. *Solusi:* ikuti pola `tint.rgb / tint.a` di atas.

**Rujukan 11.3.2:** [ShaderEffect: Shader Inputs and Resources](https://doc.qt.io/qt-6/qml-qtquick-shadereffect.html#shader-inputs-and-resources) · [Migrasi dari Qt 5](https://doc.qt.io/qt-6/qml-qtquick-shadereffect.html#migrating-from-qt-5) · [GL\_KHR\_vulkan\_glsl](https://github.com/KhronosGroup/GLSL/blob/master/extensions/khr/GL_KHR_vulkan_glsl.txt)

---

### 11.3.3 `qsb` dan `qt_add_shaders`

**Mini-daftar isi:** menjalankan `qsb` · opsi target · vertex shader dan `-b` · memeriksa isi `.qsb` · integrasi CMake · opsi lain · tips dan kesalahan umum.

#### Menjalankan `qsb`

```bash
qsb6 --qt6 -o tint.frag.qsb tint.frag
qsb6 -d tint.frag.qsb | less
```

- `qsb6` = alat *Qt Shader Baker* dari modul Qt Shader Tools (nama asli `qsb`).
- `--qt6` = jalan pintas untuk `--glsl "100 es,120,150" --hlsl 50 --msl 12` (dokumentasi): paket yang cocok dengan OpenGL ES 2.0 ke atas, OpenGL 2.1 ke atas, OpenGL core 3.2 ke atas, Direct3D (Shader Model 5.0), dan Metal 1.2. Ini set yang dipakai shader bawaan Qt Quick.
- `-o tint.frag.qsb` = berkas keluaran; `tint.frag` = masukan. **Ekstensi masukan menentukan jenis shader**: `.vert`, `.tesc`, `.tese`, `.geom`, `.frag`, `.comp`.
- `-d` (*dump*) = mode inspeksi: mencetak metadata refleksi (JSON) dan daftar varian shader di dalam paket. Dipipa ke `less` agar bisa digulir.
- **Tanpa opsi target**, `qsb` hanya menghasilkan SPIR-V 1.0; paket seperti itu hanya berfungsi di Vulkan. Karena bawaan Linux adalah OpenGL, selalu sertakan `--qt6` (audit C2).
- Bila shader memakai fungsi yang tak ada padanannya di target yang diminta, `qsb` gagal. Menaikkan versi GLSL target (misalnya `textureLod` butuh `300 es`) berarti menaikkan syarat minimum sistem aplikasi.

#### Vertex shader dan `-b` (batchable)

Renderer Qt Quick menggabung geometri (11.1.2) dengan menyuntikkan kode ke `main()` vertex shader. Di Qt 6 itu tak bisa dilakukan saat runtime, jadi `qsb` membuat **dua varian**, standar dan *batchable*, bila diberi `-b`. Dokumentasi: aplikasi **wajib** memberi `-b` (atau `BATCHABLE` di CMake) saat memproses vertex shader untuk `ShaderEffect` atau `QSGMaterialShader`; Qt Quick memilih varian yang tepat secara otomatis. Pada berkas non-`.vert`, `-b` tidak berpengaruh.

```bash
qsb6 --qt6 -b -o efek.vert.qsb efek.vert
```

#### Opsi `qsb` lain

| Opsi | Fungsi |
| --- | --- |
| `--glsl`, `--hlsl`, `--msl` | menentukan versi bahasa target secara manual |
| `-b`, `--batchable` | menambah varian batchable untuk vertex shader |
| `-d`, `--dump` | mencetak isi dan refleksi paket `.qsb` |
| `-x`, `--extract` | menulis satu varian (misalnya SPIR-V) dari paket ke berkas |
| `-r`, `--replace` | mengganti satu varian dengan berkas buatan tangan |
| `-e`, `--erase` | membuang satu varian dari paket |
| `-O` | memanggil `spirv-opt` (alat eksternal) untuk mengoptimalkan SPIR-V |
| `-g` | menyertakan info debug penuh agar RenderDoc dapat menampilkan sumber |
| `-D nama=nilai` | mendefinisikan makro untuk `#ifdef` di sumber GLSL |
| `-s` | mode senyap: hanya galat fatal |
| `--depfile` | menghasilkan berkas dependensi dari `#include` |

#### Integrasi CMake: `qt_add_shaders`

Dokumentasi: `qt_add_shaders` menjalankan `qsb` saat build untuk tiap berkas di `FILES` dan memasukkan hasil `.qsb` ke sumber daya Qt di bawah `PREFIX`. Perintah itu ada di komponen `ShaderTools`; **target harus sudah ada** sebelum dipanggil; `resource_name` harus unik per pemanggilan pada target yang sama. Secara bawaan ia memanggil `qsb --glsl "100 es,120,150" --hlsl 50 --msl 12` (sama dengan `--qt6`). Berkas sumber `.frag` **tidak** ikut dikemas, dan galat kompilasi muncul saat build sehingga build gagal.

```cmake
find_package(Qt6 REQUIRED COMPONENTS Quick ShaderTools)

qt_add_executable(labshader main.cpp)

qt_add_shaders(labshader "shaders"
    PREFIX "/shaders"
    FILES tint.frag
)
```

Hasilnya tersedia di `:/shaders/tint.frag.qsb`, dirujuk dari QML sebagai `qrc:/shaders/tint.frag.qsb`.

| Kode | Arti |
| --- | --- |
| `find_package(Qt6 REQUIRED COMPONENTS Quick ShaderTools)` | memuat Qt Quick dan komponen `ShaderTools` yang menyediakan `qt_add_shaders` |
| `qt_add_executable(labshader main.cpp)` | membuat target aplikasi; harus ada lebih dulu |
| `qt_add_shaders(labshader "shaders" ...)` | pada target `labshader`, buat sumber daya bernama `shaders` |
| `PREFIX "/shaders"` | awalan jalur di sistem resource: hasil berada di bawah `/shaders` |
| `FILES tint.frag` | daftar sumber shader yang diproses |

Kata kunci lain: `BATCHABLE` (wajib untuk vertex shader Qt Quick), `GLSL`/`HLSL`/`MSL` (versi target), `NOGLSL`/`NOHLSL`/`NOMSL` (matikan target), `OPTIMIZED` (spirv-opt), `DEBUGINFO` (info debug), `DEFINES`, `OUTPUTS`, `BASE` (alias jalur), `QUIET`. Di Windows, `PRECOMPILE` mengompilasi HLSL ke bytecode saat build.

#### Tips dan kesalahan umum

- Selama belajar, jalankan `qsb6` manual agar hasil langsung terlihat; pindah ke `qt_add_shaders` di proyek sungguhan.
- Jangan menyimpan `.qsb` hasil bangun di git; simpan `.frag`.
- **Kesalahan:** lupa `--qt6` sehingga shader hanya jalan di Vulkan. *Solusi:* selalu sertakan, atau pakai `qt_add_shaders`.
- **Kesalahan:** lupa `-b` pada vertex shader. *Solusi:* `-b` atau `BATCHABLE`.
- **Kesalahan:** memanggil `qt_add_shaders` sebelum target dibuat. *Solusi:* urutkan setelah `qt_add_executable`.
- **Kesalahan:** rujukan jalur `.qsb` salah di QML. *Solusi:* jalur relatif dihitung terhadap berkas `.qml`; jalur sumber daya memakai skema `qrc:`.

**Rujukan 11.3.3:** [QSB Manual](https://doc.qt.io/qt-6/qtshadertools-qsb.html) · [qt\_add\_shaders](https://doc.qt.io/qt-6/qt-add-shaders.html) · [Qt Shader Tools](https://doc.qt.io/qt-6/qtshadertools-index.html) · [Daftar berkas qt6-shadertools di Arch](https://archlinux.org/packages/extra/x86_64/qt6-shadertools/files/)

---

### 11.3.4 `ShaderEffect` dan properti sebagai uniform

**Mini-daftar isi:** memakai shader dari QML (Lab G) · pemetaan properti ke uniform · sampler dan sumber tekstur · atlas · `blending` · `layer.effect` · `status` dan `log` · opsi lain · tips dan kesalahan umum.

#### Memakai shader dari QML (Lab G)

Bangun shader lalu simpan `Main.qml`:

```bash
qsb6 --qt6 -o tint.frag.qsb tint.frag
```

```qml
import QtQuick

Window {
    width: 460; height: 270; visible: true; color: '#0e1116'
    title: 'Lab G: panah kiri atau kanan mengubah kekuatan'

    Image { id: foto; source: 'foto.png'; visible: false }

    Image { x: 20; y: 20; width: 200; height: 200; source: 'foto.png' }

    ShaderEffect {
        id: efek
        x: 240; y: 20; width: 200; height: 200

        property variant source: foto
        property color tint: Qt.rgba(1, 0.4, 0, 1)
        property real kekuatan: 0.5

        fragmentShader: 'tint.frag.qsb'
    }

    Shortcut { sequence: 'Left';  onActivated: efek.kekuatan = Math.max(0, efek.kekuatan - 0.1) }
    Shortcut { sequence: 'Right'; onActivated: efek.kekuatan = Math.min(1, efek.kekuatan + 0.1) }
}
```

| Kode | Arti |
| --- | --- |
| `Image { id: foto; ...; visible: false }` | gambar sumber; disembunyikan karena hanya dipakai sebagai tekstur masukan |
| `Image { x: 20 ... source: 'foto.png' }` | salinan asli di kiri sebagai pembanding |
| `ShaderEffect { ... }` | persegi tempat shader dijalankan; ukurannya 200 kali 200 |
| `property variant source: foto` | sampler `source` di shader: tekstur dari Image `foto` |
| `property color tint: Qt.rgba(1, 0.4, 0, 1)` | anggota `tint` (vec4); jingga pekat. `Qt.rgba(r, g, b, a)` menerima 0 sampai 1 |
| `property real kekuatan: 0.5` | anggota `kekuatan` (float) |
| `fragmentShader: 'tint.frag.qsb'` | berkas shader; jalur relatif terhadap berkas `.qml` ini |
| `Shortcut { sequence: 'Left' ... }` | panah kiri atau kanan mengurangi atau menambah `kekuatan` |
| `Math.max(0, ...)`, `Math.min(1, ...)` | menjaga nilai tetap di antara 0 dan 1 |

```bash
qml6 Main.qml
QSG_RHI_BACKEND=vulkan qml6 Main.qml
QT_QUICK_BACKEND=software qml6 Main.qml
```

Yang diharapkan: di OpenGL dan Vulkan, gambar kanan berwarna jingga dan berubah dengan panah; di adaptasi Software (11.2.4) gambar kanan **tidak tampil** *\[ukur\]*.

#### Pemetaan properti QML ke uniform (dokumentasi)

| Tipe properti QML | Tipe di shader | Catatan |
| --- | --- | --- |
| `bool`, `int`, `real` | `bool`, `int`, `float` | dikonversi otomatis bila tipe di shader berbeda |
| `color` | `vec4` | **dipremultiply** lebih dulu |
| `rect` | `vec4` | `Qt.rect(x, y, w, h)` menjadi `vec4(x, y, w, h)` |
| `point`, `size` | `vec2` |  |
| `vector3d`, `vector4d` | `vec3`, `vec4` |  |
| `matrix4x4` | `mat4` |  |
| `quaternion` | `vec4` | skalar `w` ada di komponen terakhir |
| `Image` | `sampler2D` | asal kiri-atas, premultiplied; **fillMode tidak ikut** |
| `ShaderEffectSource` | `sampler2D` | asal kiri-atas, premultiplied |

Untuk menyertakan `fillMode`, gunakan `ShaderEffectSource` atau `Image.layer.enabled`. Pemetaan terjadi **berdasarkan nama**: properti `tint` mengisi anggota uniform `tint`, properti `source` mengisi sampler `source`.

#### Texture atlas dan `blending`

- Gambar kecil yang ditaruh Qt di texture atlas (11.1.2) **disalin keluar** ke tekstur mandiri saat diberikan ke ShaderEffect, agar koordinat 0 sampai 1 dan mode wrap benar. Salinan ini menambah pemakaian memori.
- Untuk menghindarinya: `supportsAtlasTextures: true` bila shader sederhana dan memakai `qt_MultiTexCoord0` (hanya efektif dengan tepat satu sampler), atau deklarasikan `uniform vec4 qt_SubRect_<nama>` untuk tiap sampler dan hitung koordinat dengan `qt_SubRect_<nama>.xy + qt_SubRect_<nama>.zw * koordinat`.
- `blending` bawaannya `true`: keluaran dicampur dengan latar (source-over). Dokumentasi menyarankan **mematikannya bila tak perlu** karena blending menurunkan performa; hubungannya dengan pass opak dan alpha ada di 11.1.2.
- Keluaran shader harus premultiplied. Pencampuran *additive* dapat dicapai dengan alpha keluaran nol.

#### `layer.effect` dan `layer.samplerName`

ShaderEffect dapat dipasang sebagai efek sebuah layer (11.1.6), sehingga tekstur layer otomatis menjadi sumbernya:

```qml
Item {
    layer.enabled: true
    layer.effect: ShaderEffect {
        fragmentShader: 'abu.frag.qsb'
    }
    // ... anak-anak yang akan diberi efek
}
```

- `layer.enabled: true` = render isi item ke tekstur. `layer.effect: ShaderEffect { ... }` = efek yang dijalankan pada tekstur itu; samplernya bernama `source` secara bawaan.
- `layer.samplerName` mengganti nama sampler untuk item layer lain, sehingga beberapa layer bisa digabung dalam satu efek (contoh mask pada dokumentasi).

#### `status`, `log`, dan `cullMode`

`status` bernilai `Uncompiled`, `Compiled`, atau `Error`. Dokumentasi: untuk berkas `.qsb`, status **selalu `Compiled`**, dan isi shader baru diperiksa jauh di dalam pipeline; kesalahan seperti ketidakcocokan tata letak baru terdeteksi belakangan. `log` karena itu biasanya kosong (audit C6). `cullMode` (`NoCulling`, `BackFaceCulling`, `FrontFaceCulling`) menentukan sisi mana yang terlihat.

#### Opsi lain

| Cara | Kapan |
| --- | --- |
| `property variant source: <Image id>` | efek pada satu gambar (Lab G) |
| `ShaderEffectSource` sebagai sumber | efek pada subpohon Item, atau agar `fillMode` ikut |
| `layer.enabled` dan `layer.effect` | efek pada seluruh isi sebuah Item |
| `MultiEffect` | efek umum tanpa menulis shader (11.3.6) |

#### Tips dan kesalahan umum

- Nama properti QML harus **persis sama** dengan nama anggota uniform dan sampler.
- Matikan `blending` bila efek opak; tambahkan `supportsAtlasTextures` bila memakai satu sampler dari atlas.
- **Kesalahan:** nama properti dan anggota uniform berbeda, sehingga nilai tak sampai. *Solusi:* samakan nama; periksa dengan `qsb6 -d`.
- **Kesalahan:** mengharapkan `fillMode` Image ikut. *Solusi:* `ShaderEffectSource` atau `layer`.
- **Kesalahan:** mengandalkan `status` atau `log` untuk mendeteksi galat shader. *Solusi:* 11.3.7.

**Rujukan 11.3.4:** [ShaderEffect](https://doc.qt.io/qt-6/qml-qtquick-shadereffect.html) · [ShaderEffectSource](https://doc.qt.io/qt-6/qml-qtquick-shadereffectsource.html) · [Item Layers](https://doc.qt.io/qt-6/qml-qtquick-item.html#item-layers)

---

### 11.3.5 Vertex shader dasar

**Mini-daftar isi:** apa itu vertex shader · shader bawaan · masukan dan keluaran · `mesh` · contoh gelombang · `-b` · tips dan kesalahan umum.

#### Konsep

Fragment shader bekerja per piksel; **vertex shader** bekerja per titik sudut: ia menentukan *di mana* tiap titik sudut berada di layar, lalu GPU mengisi bagian dalamnya. Secara bawaan `ShaderEffect` hanya punya empat titik sudut (empat pojok), dan vertex shader bawaan meneruskan koordinat tekstur ke fragment shader sebagai `vec2 qt_TexCoord0` di lokasi 0. Untuk efek yang melengkungkan bentuk (gelombang, lipatan halaman) Anda butuh **lebih banyak titik sudut** (`mesh`) dan vertex shader sendiri.

#### Masukan dan keluaran (dokumentasi)

- Masukan vertex: lokasi **0** untuk posisi (`vec4`, lazimnya `qt_Vertex`; pojok kiri-atas (0, 0), kanan-bawah (lebar, tinggi)) dan lokasi **1** untuk koordinat tekstur (`vec2`, lazimnya `qt_MultiTexCoord0`; (0, 0) sampai (1, 1)). Yang penting hanya lokasi; nama bebas.
- Uniform bawaan: `qt_Matrix` dan `qt_Opacity`; **nama keduanya tidak boleh diubah**.
- Keluaran vertex dan masukan fragment ditentukan penulis shader. Demi portabilitas, pakai **lokasi dan nama yang sama**; bila hanya memberi vertex shader (fragment bawaan), keluarkan `qt_TexCoord0` di lokasi 0.
- `mesh`: ukuran (misalnya `Qt.size(24, 24)`) membuat `GridMesh` dengan resolusi itu; bawaannya 1 kali 1 (empat titik sudut).

#### Contoh: permukaan bergelombang

Simpan `gelombang.vert`:

```glsl
#version 440

layout(location = 0) in vec4 qt_Vertex;
layout(location = 1) in vec2 qt_MultiTexCoord0;
layout(location = 0) out vec2 qt_TexCoord0;

layout(std140, binding = 0) uniform buf {
    mat4 qt_Matrix;
    float qt_Opacity;
    float waktu;
    float amplitudo;
};

void main() {
    qt_TexCoord0 = qt_MultiTexCoord0;
    vec4 posisi = qt_Vertex;
    posisi.y += sin(posisi.x * 0.05 + waktu) * amplitudo;
    gl_Position = qt_Matrix * posisi;
}
```

Bangun (perhatikan `-b`) dan simpan `Gelombang.qml`:

```bash
qsb6 --qt6 -b -o gelombang.vert.qsb gelombang.vert
```

```qml
import QtQuick

Window {
    width: 300; height: 300; visible: true; color: '#0e1116'

    ShaderEffect {
        x: 50; y: 50; width: 200; height: 200

        property variant source: Image { source: 'foto.png' }
        property real waktu: 0
        property real amplitudo: 8

        mesh: Qt.size(24, 24)
        vertexShader: 'gelombang.vert.qsb'

        NumberAnimation on waktu { from: 0; to: 6.2832; duration: 2000; loops: Animation.Infinite }
    }
}
```

| Kode | Arti |
| --- | --- |
| `layout(location = 0) in vec4 qt_Vertex;` | masukan: posisi titik sudut (x, y, z, w) |
| `layout(location = 1) in vec2 qt_MultiTexCoord0;` | masukan: koordinat tekstur titik sudut |
| `layout(location = 0) out vec2 qt_TexCoord0;` | keluaran ke fragment shader bawaan; nama dan lokasi harus cocok |
| `float waktu; float amplitudo;` | anggota uniform kustom setelah `qt_Matrix` dan `qt_Opacity` |
| `qt_TexCoord0 = qt_MultiTexCoord0;` | teruskan koordinat tekstur apa adanya |
| `vec4 posisi = qt_Vertex;` | salin posisi agar bisa diubah |
| `posisi.y += sin(posisi.x * 0.05 + waktu) * amplitudo;` | geser y mengikuti gelombang sinus: `sin` berganti-ganti tiap jarak, `waktu` menggeser fasa, `amplitudo` tinggi gelombang |
| `gl_Position = qt_Matrix * posisi;` | posisi akhir di layar: kalikan matriks transformasi (**wajib** ditulis) |
| `mesh: Qt.size(24, 24)` | kisi 24 kali 24 sehingga banyak titik sudut yang bisa digeser |
| `NumberAnimation on waktu { ... }` | menganimasikan `waktu` dari 0 ke 2 pi (sekitar 6,2832) berulang; dibaca shader tiap frame |

Yang diharapkan: gambar bergelombang mengalir *\[ukur\]*. Fragment shader di sini adalah bawaan, yang membaca sampler `source`.

#### Mengapa `-b`

Renderer menyuntikkan kode ke `main()` vertex shader agar geometri beberapa Item dapat digabung (11.1.2). Di Qt 6 itu dilakukan di muka oleh `qsb -b`; dokumentasi menyatakan wajib untuk vertex shader `ShaderEffect`. Tanpa varian batchable, vertex shader Anda tak dapat dipakai dengan benar oleh renderer.

#### Tips dan kesalahan umum

- Pasangkan vertex shader kustom dengan `mesh` yang cukup rapat; empat titik sudut tak bisa melengkung.
- Sama dengan fragment: blok uniform yang identik bila kedua shader kustom.
- **Kesalahan:** lupa `gl_Position = qt_Matrix * ...`. *Gejala:* efek tak tampil atau salah tempat.
- **Kesalahan:** nama keluaran vertex dan masukan fragment berbeda. *Solusi:* samakan nama dan lokasi (terutama `qt_TexCoord0`).
- **Kesalahan:** lupa `-b`. *Solusi:* `-b` atau `BATCHABLE`.

**Rujukan 11.3.5:** [ShaderEffect: Having One Shader Only](https://doc.qt.io/qt-6/qml-qtquick-shadereffect.html#having-one-shader-only) · [mesh](https://doc.qt.io/qt-6/qml-qtquick-shadereffect.html#mesh-prop) · [GridMesh](https://doc.qt.io/qt-6/qml-qtquick-gridmesh.html)

---

### 11.3.6 Batas: renderer software, `MultiEffect`, dan keamanan

**Mini-daftar isi:** batas renderer software · kapan memakai `MultiEffect` · keamanan · biaya · tips dan kesalahan umum.

- **Adaptasi Software:** dokumentasi `ShaderEffect` menyatakan efeknya tidak dirender sama sekali pada backend `software` (11.2.4). Rancang dua jalur dengan `GraphicsInfo.api` (11.2.6).
- **`MultiEffect`** (`import QtQuick.Effects`, Qt 6.5 ke atas) menyediakan efek umum yang sudah jadi (blur, bayangan, pewarnaan, kecerahan, kontras, saturasi, mask) tanpa Anda menulis atau mengompilasi shader. Ia juga berbasis shader, jadi sama-sama tak tampil di adaptasi Software.

```qml
MultiEffect {
    source: foto
    anchors.fill: foto
    colorization: 0.5
    colorizationColor: 'orange'
}
```

| Kebutuhan | Pilih |
| --- | --- |
| Efek umum (blur, bayangan, pewarnaan, penyesuaian warna, mask) | `MultiEffect` |
| Efek yang tak ada di `MultiEffect`, atau yang harus tepat per piksel | `ShaderEffect` |
| Deformasi geometri (gelombang, lipatan) | `ShaderEffect` dengan `mesh` dan vertex shader |
| UI yang harus tampil tanpa GPU | tanpa efek, atau dua jalur |

- **Keamanan:** dokumentasi memperingatkan bahwa shader, termasuk berkas `.qsb`, dianggap konten tepercaya. Jangan memuat `.qsb` dari sumber yang tak Anda kendalikan.
- **Biaya:** efek dijalankan per piksel; area besar dengan shader berat dan `blending` menaikkan beban GPU, terlebih bila sumbernya layer yang dirender ulang tiap frame (11.1.6). Ukur dengan alat 11.1.5 dan, nanti, 11.4.
- **Kesalahan:** memakai `ShaderEffect` untuk efek sederhana yang sudah ada di `MultiEffect`. *Solusi:* mulai dari `MultiEffect`; turun ke `ShaderEffect` bila perlu.
- **Kesalahan:** mengira efek tampil di semua backend. *Solusi:* uji dengan `QT_QUICK_BACKEND=software`.

**Rujukan 11.3.6:** [MultiEffect](https://doc.qt.io/qt-6/qml-qtquick-effects-multieffect.html) · [ShaderEffect](https://doc.qt.io/qt-6/qml-qtquick-shadereffect.html) · [Software Adaptation](https://doc.qt.io/qt-6/qtquick-visualcanvas-adaptations-software.html)

---

### 11.3.7 (TAMBAHAN) Debug shader

*Bagian tambahan dari audit C6: karena `status` selalu `Compiled` dan `log` kosong di Qt 6, debug harus bertumpu pada alat lain.*

**Mini-daftar isi:** periksa paket dengan `qsb6 -d` · galat saat build · galat saat runtime · melihat nilai antara · `-g` dan RenderDoc · tabel gejala.

- **Periksa paket:** `qsb6 -d tint.frag.qsb | less`. Cari daftar varian (misalnya GLSL 100 es, 120, 150, HLSL 50, MSL 12, SPIR-V) dan bagian `uniformBlocks` yang memuat nama, tipe, dan **offset** tiap anggota; cocokkan dengan tabel std140 di 11.3.2 (offset 80 untuk `tint` dan 96 untuk `kekuatan`).
- **Galat saat build:** kesalahan sintaks dilaporkan `glslang` oleh `qsb` (dan `qt_add_shaders` menggagalkan build) lengkap dengan baris, bukan saat dijalankan.
- **Galat saat runtime:** pakai `QT_LOGGING_RULES='qt.rhi.*=true'` dan, di Vulkan, `QSG_RHI_DEBUG_LAYER=1` (11.2.5).
- **Melihat nilai antara:** keluarkan nilai sebagai warna, misalnya `fragColor = vec4(vec3(c.a), 1.0);` untuk melihat alpha; atau `vec4(texCoord, 0.0, 1.0)` untuk melihat koordinat. Makro: `qsb6 --qt6 -D DEBUG=1 ...` dengan `#ifdef DEBUG` di sumber.
- **Info debug penuh:** `qsb6 -g --qt6 -o tint.frag.qsb tint.frag` lalu tangkap frame dengan RenderDoc agar sumber shader tampil dan piksel dapat di-debug (dokumentasi QSB).

| Gejala | Dugaan | Uji |
| --- | --- | --- |
| Efek tidak tampil di OpenGL tetapi tampil di Vulkan | `.qsb` dibuat tanpa `--qt6` (hanya SPIR-V) | `qsb6 -d`: adakah varian GLSL? |
| Efek tidak tampil sama sekali | jalur `.qsb` salah, atau adaptasi Software aktif | periksa jalur relatif; `GraphicsInfo.api` |
| Warna terlalu redup atau pucat | lupa premultiplied alpha | 11.3.2 |
| Nilai uniform tak berpengaruh | nama berbeda, atau offset salah | samakan nama; `qsb6 -d` |
| Gambar terbalik | asal tekstur kiri-atas | periksa penggunaan koordinat |
| Tekstur dari atlas bergeser | koordinat atlas | `supportsAtlasTextures` atau `qt_SubRect_*` |
| Vertex shader kustom tak bekerja | tanpa `-b`, atau lupa `qt_Matrix` | `-b`; periksa `gl_Position` |

**Rujukan 11.3.7:** [QSB Manual](https://doc.qt.io/qt-6/qtshadertools-qsb.html) · [RenderDoc](https://renderdoc.org/) · [QRhi: Troubleshooting](https://doc.qt.io/qt-6/qrhi.html#troubleshooting-and-profiling)

---

### Terminologi esensial (Modul 11.3)

| Istilah | Arti |
| --- | --- |
| Shader | program kecil yang dijalankan GPU secara paralel |
| Vertex shader, fragment shader | shader per titik sudut (posisi), dan per piksel (warna) |
| GLSL, HLSL, MSL, SPIR-V | bahasa shader OpenGL, Direct3D, Metal, dan format bytecode Vulkan |
| `.qsb`, QShader | paket shader terkemas untuk banyak API |
| `qsb` | alat pembuat dan pemeriksa `.qsb` |
| Uniform, blok uniform | data dari aplikasi ke shader; dikelompokkan dalam satu blok |
| `std140` | aturan tata letak (rata dan ukuran) anggota blok uniform |
| Sampler, `sampler2D` | cara shader membaca tekstur |
| Premultiplied alpha | warna yang RGB-nya sudah dikali alpha |
| `qt_Matrix`, `qt_Opacity` | uniform bawaan: matriks transformasi dan opasitas gabungan |
| `qt_Vertex`, `qt_MultiTexCoord0`, `qt_TexCoord0` | posisi titik sudut, koordinat tekstur masuk, dan koordinat yang diteruskan ke fragment |
| Mesh, `GridMesh` | kisi titik sudut tempat efek digambar |
| Batchable | varian vertex shader yang dapat digabung renderer |
| `qt_add_shaders` | perintah CMake yang menjalankan `qsb` saat build |
| `MultiEffect` | efek siap pakai Qt 6.5 ke atas |

### Hubungan dengan modul lain

- **Dari 11.1:** layer sebagai sumber efek (11.1.6), atlas dan blending (11.1.2), `UniformAnimator` (11.1.7) yang menganimasikan uniform.
- **Dari 11.2:** `.qsb` memuat varian per backend; `ShaderEffect` tak tampil di adaptasi Software; debug layer dan RenderDoc.
- **Ke 11.4:** biaya per piksel, overdraw, dan layer akan muncul di tabel gejala profiling.
- **Ke 11.5:** `qt_add_shaders` hidup bersama langkah build QML (`qmlcachegen`).
- **Dari Fase 8:** CMake (8.3) menjadi dasar `qt_add_shaders`.

### Latihan 15 menit (protokol yang diperjelas)

Tujuan kurikulum: *mengubah shader agar menghasilkan gambar hitam-putih, mengompilasi ulang, dan menjalankannya.*

1. Salin `tint.frag` menjadi `abu.frag` dan ganti isinya dengan:

```glsl
#version 440

layout(location = 0) in vec2 qt_TexCoord0;
layout(location = 0) out vec4 fragColor;

layout(std140, binding = 0) uniform buf {
    mat4 qt_Matrix;
    float qt_Opacity;
    float kekuatan;
};
layout(binding = 1) uniform sampler2D source;

void main() {
    vec4 c = texture(source, qt_TexCoord0);
    float g = dot(c.rgb, vec3(0.344, 0.5, 0.156));
    fragColor = vec4(mix(c.rgb, vec3(g), kekuatan), c.a) * qt_Opacity;
}
```

2. Kompilasi: `qsb6 --qt6 -o abu.frag.qsb abu.frag`, lalu periksa: `qsb6 -d abu.frag.qsb | less` (cari offset `kekuatan`, yang kini 68).
3. Di `Main.qml` ubah `fragmentShader: 'abu.frag.qsb'`, hapus properti `tint`, dan set `property real kekuatan: 1.0`.
4. Jalankan `qml6 Main.qml`; panah mengatur dari berwarna ke hitam-putih.
5. Tulis satu kalimat tentang apa yang berubah, dan catat di tabel hasil Anda: offset `kekuatan` di `tint.frag` (96) dibanding `abu.frag` (68).
6. Tambahan: jalankan di backend lain (`QSG_RHI_BACKEND=vulkan`) dan di adaptasi Software.

### Cek pemahaman, dengan kunci jawaban

1. **Mengapa shader Qt 6 harus dikompilasi menjadi `.qsb`?** *Jawaban:* karena Qt 6 mendukung banyak API grafis dengan bahasa shader berbeda; shader ditulis sekali dalam GLSL gaya Vulkan, dikompilasi ke SPIR-V, diterjemahkan ke GLSL, HLSL, dan MSL, lalu dikemas dalam `.qsb` di muka, agar RHI memilih varian yang cocok saat runtime dan galat tertangkap saat build.
2. **Apa akibat lupa `--qt6` di Linux?** *Jawaban:* `qsb` hanya menghasilkan SPIR-V; shader hanya berfungsi di Vulkan, sedangkan bawaan Linux adalah OpenGL.
3. **Mengapa warna `Qt.rgba(1, 0.4, 0, 0.5)` tampak lebih redup dari harapan di `mix`?** *Jawaban:* warna dikirim premultiplied (menjadi 0.5, 0.2, 0, 0.5), sehingga alpha terhitung dua kali.
4. **Apa aturan blok uniform?** *Jawaban:* `std140`, binding 0, `qt_Matrix` di offset 0 dan `qt_Opacity` di 64, anggota kustom sesudahnya dengan nama sama seperti properti, dan blok identik di kedua shader.
5. **Mengapa vertex shader butuh `-b`?** *Jawaban:* agar renderer dapat menggabung geometri (batching) memakai varian batchable.
6. **Apa yang terjadi pada `ShaderEffect` di adaptasi Software?** *Jawaban:* tidak dirender sama sekali.

### Kesalahan umum (ringkasan modul)

| Kesalahan | Mengapa terjadi | Solusi |
| --- | --- | --- |
| Memakai shader OpenGL lama tanpa konversi | kebiasaan Qt 5 | ubah ke GLSL gaya Vulkan lalu bangun `.qsb` (11.3.2) |
| Mengira urutan uniform harus sama dengan urutan properti | salah paham pemetaan | pemetaan lewat nama; jaga offset std140 dan blok identik |
| Memakai `ShaderEffect` untuk efek yang ada di `MultiEffect` | tak tahu `MultiEffect` | mulai dari `MultiEffect` (11.3.6) |
| Lupa `--qt6` atau `-b` | tak membaca dokumentasi `qsb` | 11.3.3 |
| Mengabaikan premultiplied alpha | warna terlihat benar pada alpha 1 | 11.3.2 |
| Mengandalkan `status` atau `log` | kebiasaan Qt 5 | 11.3.7 |

### Referensi (Modul 11.3)

- [ShaderEffect](https://doc.qt.io/qt-6/qml-qtquick-shadereffect.html) · [ShaderEffectSource](https://doc.qt.io/qt-6/qml-qtquick-shadereffectsource.html) · [GridMesh](https://doc.qt.io/qt-6/qml-qtquick-gridmesh.html) · [MultiEffect](https://doc.qt.io/qt-6/qml-qtquick-effects-multieffect.html)
- [Qt Shader Tools](https://doc.qt.io/qt-6/qtshadertools-index.html) · [QSB Manual](https://doc.qt.io/qt-6/qtshadertools-qsb.html) · [qt\_add\_shaders](https://doc.qt.io/qt-6/qt-add-shaders.html) · [QShader](https://doc.qt.io/qt-6/qshader.html)
- [GL\_KHR\_vulkan\_glsl](https://github.com/KhronosGroup/GLSL/blob/master/extensions/khr/GL_KHR_vulkan_glsl.txt) · [SPIR-V](https://www.khronos.org/spir/) · [RenderDoc](https://renderdoc.org/)
- [Daftar berkas qt6-shadertools di Arch](https://archlinux.org/packages/extra/x86_64/qt6-shadertools/files/)

### Penutup

Satu resep kecil, dijalankan jutaan kali dalam sekejap: itulah shader. Teruslah mencoba, ukur hasilnya, dan terus berevolusi.

---

## Modul 11.4 — Profiling dan Optimasi

### Audit Modul 11.4

Teks kurikulum dibandingkan dengan halaman resmi Qt 6.12 (Profiling QML Applications, Debugging QML Applications, qmlprofiler, Qt Quick Performance), manual QML Profiler di Qt Creator, dan daftar berkas paket `qt6-declarative` di Arch.

| # | Temuan | Tindakan di materi |
| --- | --- | --- |
| E1 | Referensi kurikulum hanya halaman ringkasan “Prototyping, Debugging, and Profiling”. Rinciannya ada di halaman *Profiling QML Applications*, *Debugging QML Applications* (infrastruktur debug), halaman alat `qmlprofiler`, dan manual QML Profiler di Qt Creator. | Semua ditambahkan ke Referensi dan dipakai sebagai dasar. |
| E2 | Kurikulum menyuruh menjalankan `qmlprofiler`. Daftar berkas `qt6-declarative` di Arch memuat di `/usr/bin` hanya `qml6`, `qmleasing6`, `qmlls6`, `qmlpreview6`, `qmlscene6`: **tidak ada simlink `qmlprofiler`** (terverifikasi). Binary-nya mungkin di `/usr/lib/qt6/bin/qmlprofiler` seperti pada distro lain, tetapi untuk Arch belum terverifikasi. | Cek dengan `pacman -Ql qt6-declarative \| grep qmlprofiler`; pakai jalur penuh bila ada. Jalur cadangan: Qt Creator. |
| E3 | “Tambahkan `QT_QML_DEBUG` pada target untuk build ini saja” kurang spesifik. Dokumentasi memberi dua cara: `-DCMAKE_CXX_FLAGS_INIT=-DQT_QML_DEBUG` (khusus satu build) dan `target_compile_definitions(... QT_QML_DEBUG)` (permanen, berisiko untuk rilis). | Materi memakai cara pertama pada folder `build-profil` yang terpisah. |
| E4 | `qmlprofiler` dapat **meluncurkan** aplikasi atau **menempel** (`--attach`) ke aplikasi yang dijalankan dengan `-qmljsdebugger`. Dokumentasi menyarankan membatasi `services` (`CanvasFrameRate`, `EngineControl`, `DebugMessages`) karena layanan lain memengaruhi hasil; layanan `v4 debug` mematikan JIT. | 11.4.1 dan 11.4.2. |
| E5 | QML Profiler **tidak memprofil kode C++** (manual Qt Creator). Penyebab di C++ (paint, signal handler, `QQuickItem` kustom) tak tertangkap, padahal kurikulum tak punya bagian untuk itu. | TAMBAHAN 11.4.7 (profil native: `perf`, `heaptrack`). |
| E6 | Tabel gejala melewatkan penyebab yang tercatat di dokumentasi: tata letak teks (`StyledText`), `Image.asynchronous`, `cacheBuffer`, item tak terlihat tetapi aktif, JavaScript saat animasi, salinan sequence dan value type. | Tabel diperluas di 11.4.4. |
| E7 | “Memori dan kebocoran objek” tanpa fondasi: heap native vs heap JavaScript, garbage collector (inkremental sejak Qt 6.8), `gc()` manual, tipe implisit. | 11.4.5 diperluas. |
| E8 | Kesalahan umum “mengaktifkan infrastruktur debug di build rilis” belum punya cara memeriksa. Dokumentasi: aplikasi mencetak peringatan bila infrastruktur aktif. | Pemeriksaan di 11.4.1. |

```text
Modul 11.4 — Profiling dan Optimasi   (daftar yang diperbarui)
  11.4.1 Menyiapkan build untuk profil          [+ qmljsdebugger, keamanan, pemeriksaan rilis]
  11.4.2 QML Profiler                           [+ qmlprofiler CLI dan Qt Creator]
  11.4.3 Membaca timeline                       [+ kategori, scene graph, Statistics, Flame Graph]
  11.4.4 Pemicu umum (binding, delegate, gambar) [+ JavaScript, teks, animasi, item aktif tak terlihat]
  11.4.5 Memori dan kebocoran objek             [+ heap, GC, tipe implisit, VmRSS]
  11.4.6 Disiplin: satu perubahan, satu pengukuran
  11.4.7 Profil native (C++)                    [TAMBAHAN]
```

### Daftar isi modul 11.4

1. Peran dalam kurikulum dan prasyarat
2. 11.4.1 Menyiapkan build untuk profil
3. 11.4.2 QML Profiler
4. 11.4.3 Membaca timeline
5. 11.4.4 Pemicu umum
6. 11.4.5 Memori dan kebocoran objek
7. 11.4.6 Disiplin: satu perubahan, satu pengukuran
8. 11.4.7 (TAMBAHAN) Profil native (C++)
9. Terminologi, hubungan dengan modul lain, latihan, cek pemahaman, kesalahan umum, referensi

### Peran dalam kurikulum dan prasyarat

Modul 11.1 sampai 11.3 memberi Anda *model* (scene graph, backend, shader). Modul 11.4 memberi Anda *disiplin*: cara mengetahui bagian mana dari model itu yang sedang bermasalah di aplikasi Anda. Dokumentasi menyatakannya tegas: mengoptimalkan tanpa profiling cenderung hanya memberi perbaikan sangat kecil, sedangkan mengetahui ke mana waktu habis memungkinkan Anda fokus pada masalah yang sungguh ada, bukan yang hanya mungkin ada.

*Analogi dokter:* optimasi tanpa profiler seperti meresepkan obat tanpa memeriksa pasien. Siklusnya: **ukur, buat hipotesis, ubah satu hal, ukur lagi.**

**Prasyarat:** seluruh Modul 11.1 sampai 11.3 (terutama alat ukur 11.1.5), Fase 7.2 (View dan delegate), Fase 8.3 (CMake), dan Fase 10.7 (threading).

---

### 11.4.1 Menyiapkan build untuk profil

**Mini-daftar isi:** tiga jenis build · membuat build profil · menjalankan dengan `-qmljsdebugger` · keamanan · memeriksa build rilis · tips dan kesalahan umum.

#### Mengapa tiga build berbeda

| Aspek | Debug | Profil (`RelWithDebInfo` + `QT_QML_DEBUG`) | Rilis (`Release`) |
| --- | --- | --- | --- |
| Optimasi C++ milik Anda | tidak | ya | ya |
| Simbol debug | ya | ya | tidak |
| Infrastruktur debug QML (`QT_QML_DEBUG`) | boleh | **ya** | **tidak** |
| Angka waktu mewakili pengguna | tidak | hampir | ya |
| Bisa diprofil QML Profiler | ya, tetapi angka menyesatkan | **ya** | tidak |
| Boleh dikirim ke pengguna | tidak | tidak | ya |

Build **Debug** tak optimal sehingga angkanya tidak mewakili; build **Rilis** tidak bisa diprofil dan tak boleh memuat infrastruktur debug; build **Profil** adalah jalan tengah: optimal, tetapi membuka infrastruktur. Catatan: nama berkas konfigurasi CMake paket Arch (misalnya `...-relwithdebinfo.cmake` pada `qt6-shadertools`) menunjukkan bahwa pustaka Qt dari Arch sendiri dibangun dalam mode `RelWithDebInfo`; yang Anda kendalikan adalah build kode **Anda**.

#### Membuat build profil

```bash
cmake -S . -B build-profil -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_CXX_FLAGS_INIT=-DQT_QML_DEBUG
cmake --build build-profil
```

| Bagian | Arti |
| --- | --- |
| `-S .` | folder sumber: titik ini |
| `-B build-profil` | folder hasil build khusus profil, terpisah dari build lain |
| `-G Ninja` | memakai generator Ninja (cepat) |
| `-DCMAKE_BUILD_TYPE=RelWithDebInfo` | optimasi penuh ditambah simbol debug |
| `-DCMAKE_CXX_FLAGS_INIT=-DQT_QML_DEBUG` | cara dokumentasi untuk mengaktifkan infrastruktur debug QML hanya pada build ini; `-D` di dalamnya adalah definisi makro untuk kompilator |
| `cmake --build build-profil` | kompilasi |

`CMAKE_CXX_FLAGS_INIT` hanya berlaku saat folder build **pertama kali** dikonfigurasi; karena itu pakailah folder baru. Cara lain menurut dokumentasi adalah `target_compile_definitions(MyApp PRIVATE QT_QML_DEBUG)` di `CMakeLists.txt`, tetapi itu permanen dan berisiko ikut terbawa ke build rilis, jadi tidak dianjurkan.

#### Menjalankan dengan infrastruktur debug

```bash
./build-profil/labkotak -qmljsdebugger=port:3768,block,services:CanvasFrameRate,EngineControl,DebugMessages
```

- `-qmljsdebugger=` = opsi baris perintah yang menyalakan layanan debug. Isinya dipisah koma.
- `port:3768` = port TCP yang dibuka (3768 juga bawaan `qmlprofiler`). `host:` dan `file:` (soket lokal) opsional.
- `block` = aplikasi **menunggu** sampai klien (profiler) terhubung, supaya awal eksekusi tak terlewat.
- `services:...` = daftar layanan. Dokumentasi menyarankan membatasi ke `CanvasFrameRate`, `EngineControl`, `DebugMessages` karena layanan lain dapat memengaruhi hasil. Layanan `v4 debug` bahkan **mematikan JIT**, sehingga angka waktu berubah.
- Setelah siap, aplikasi mencetak `QML Debugger: Waiting for connection on port ...`.
- Pastikan `qmltooling` terpasang (otomatis bersama Qt; pada perangkat target harus disalin).

#### Keamanan dan pemeriksaan build rilis

Dokumentasi memperingatkan bahwa infrastruktur ini dapat mengorbankan integritas aplikasi dan sistem; **aktifkan hanya di lingkungan terkendali**. Saat aktif, aplikasi mencetak peringatan `QML debugging is enabled. Only use this in a safe environment.` Manfaatkan itu sebagai pemeriksa: jalankan build rilis Anda dan pastikan teks itu **tidak** muncul.

```bash
./build-rilis/labkotak 2>&1 | grep -c 'QML debugging is enabled'
```

- `2>&1` = gabungkan stderr ke stdout. `grep -c` = hitung baris yang cocok. Hasil yang diharapkan: `0`. (Bila aplikasi tidak berhenti sendiri, tutup jendelanya.)

#### Tips dan kesalahan umum

- Folder `build-profil` terpisah; jangan menyalin hasilnya ke rilis.
- Batasi `services` agar pengukuran tak terganggu.
- **Kesalahan:** profil di build Debug (angka tak representatif). *Solusi:* `RelWithDebInfo`.
- **Kesalahan:** mengaktifkan infrastruktur debug di build rilis. *Solusi:* build terpisah dan pemeriksaan di atas.
- **Kesalahan:** lupa `block` lalu melewatkan awal eksekusi. *Solusi:* pakai `block`.

**Rujukan 11.4.1:** [Debugging QML Applications: infrastruktur debug](https://doc.qt.io/qt-6/qtquick-debugging.html#qml-debugging-infrastructure) · [Profiling QML Applications](https://doc.qt.io/qt-6/qtquick-profiling.html) · [Prototyping, Debugging and Profiling](https://doc.qt.io/qt-6/qtqml-prototyping-debugging-profiling.html)

---

### 11.4.2 QML Profiler

**Mini-daftar isi:** apa yang diprofil · lewat Qt Creator · `qmlprofiler` di terminal · merekam sebagian saja · pengukuran kecil dari dalam kode · tips dan kesalahan umum.

#### Apa yang diprofil

QML Profiler melacak waktu render, eksekusi JavaScript, penanganan sinyal, dan alokasi memori; hasilnya berupa visualisasi timeline. Ia bagian dari **Qt Creator** dan Qt Design Studio (Qt Extension for Visual Studio Code juga punya penampil jejak). Menurut dokumentasi, cara terbaik memakainya adalah lewat pengaturan build dan run bawaan Qt Creator. Batas penting dari manual Qt Creator: **ia tidak memprofil kode C++**.

#### Lewat Qt Creator

Buka proyek, pilih konfigurasi build profil (11.4.1), lalu jalankan dari menu **Analyze > QML Profiler**; Qt Creator mengatur infrastruktur debug dan mengambil data. Di Arch, paket Qt Creator biasanya `qtcreator` (periksa dengan `pacman -Ss qtcreator`).

#### `qmlprofiler` di terminal

Dokumentasi alat: `qmlprofiler [opsi] executable [parameter...]`. Alat ini mengambil data jejak lalu menyimpannya ke berkas yang dapat dimuat dan dianalisis di Qt Creator.

```bash
qmlprofiler -o jejak.qtd ./build-profil/labkotak
qmlprofiler --attach 127.0.0.1 -p 3768 -o jejak.qtd
```

- Baris 1: `qmlprofiler` **meluncurkan** aplikasi sendiri; `-o` = berkas keluaran (bawaannya stdout).
- Baris 2: **menempel** (`-a`, `--attach`) ke aplikasi yang sudah berjalan dengan `-qmljsdebugger=port:3768,...`; `-p` = port (bawaan 3768).
- Karena di Arch simlink `qmlprofiler` tak ada di `/usr/bin` (audit E2), gunakan jalur penuh bila perlu, misalnya `/usr/lib/qt6/bin/qmlprofiler`, setelah memastikannya dengan `pacman -Ql qt6-declarative \| grep qmlprofiler`.

| Opsi | Fungsi |
| --- | --- |
| `-a`, `--attach <host>` | menempel ke aplikasi yang sudah berjalan |
| `-p`, `--port <port>` | port TCP; bawaan 3768 |
| `-o`, `--output <berkas>` | berkas hasil |
| `--record on` atau `off` | `off` = tidak langsung merekam; mulai lewat perintah interaktif atau `console.profile()` |
| `--include <fitur,...>` | hanya merekam fitur tertentu |
| `--exclude <fitur,...>` | mengecualikan fitur tertentu |
| `--interactive` | kendali manual: `r` rekam, `o` tulis, `c` hapus, `f` flush, `q` keluar |
| `--verbose` | cetak keluaran debug |

Fitur yang dikenal: `javascript`, `memory`, `pixmapcache`, `scenegraph`, `animations`, `painting`, `compiling`, `creating`, `binding`, `handlingsignal`, `inputevents`, `debugmessages`, `quick3d`. Merekam hanya yang perlu (misalnya `--include binding,javascript,handlingsignal,scenegraph,animations`) mengurangi gangguan terhadap pengukuran.

#### Merekam sebagian saja dari dalam kode

Dokumentasi Console API: `console.profile()` menyalakan profiler QML dan JavaScript, `console.profileEnd()` mematikannya, dan **klien profiling harus sudah terhubung** sebelum `profileEnd()`. Gabungkan dengan `--record off`:

```qml
function ukurOperasiBerat() {
    console.profile()
    // ... bagian yang ingin diprofil
    console.profileEnd()
}
```

Untuk pengukuran kecil tanpa profiler: `console.time('nama')` dan `console.timeEnd('nama')` mencetak durasi dalam milidetik; `console.count('nama')` menghitung berapa kali kode berjalan; `console.trace()` mencetak jejak tumpukan JavaScript (maksimal 10 frame).

#### Tips dan kesalahan umum

- Ambil data dengan skenario yang bisa diulang (misalnya gulir daftar 10 detik) dan rekam hanya fitur yang relevan.
- Simpan berkas jejak bersama catatan lingkungan (11.1.5).
- **Kesalahan:** menganggap tidak ada masalah karena profiler tak menunjukkan apa pun, padahal penyebabnya di C++. *Solusi:* lihat 11.4.7.
- **Kesalahan:** mengaktifkan semua layanan sehingga pengukuran terganggu. *Solusi:* batasi `services`.

**Rujukan 11.4.2:** [qmlprofiler](https://doc.qt.io/qt-6/qtqml-tooling-qmlprofiler.html) · [Qt Creator: QML Profiler](https://doc.qt.io/qtcreator/creator-qml-performance-monitor.html) · [Console API](https://doc.qt.io/qt-6/qtquick-debugging.html#console-api)

---

### 11.4.3 Membaca timeline

**Mini-daftar isi:** tiga tampilan · kategori event · event scene graph · cara membaca langkah demi langkah · pola gejala · tips dan kesalahan umum.

#### Tiga tampilan

- **Timeline:** grafik eksekusi QML dan JavaScript dari waktu ke waktu; tiap baris satu kategori event. Arahkan kursor untuk melihat durasi dan lokasi di sumber. Pilih rentang untuk melihat frame rate event dan jeda antar-event.
- **Statistics:** berapa kali tiap event binding, create, compile, JavaScript, atau sinyal terjadi, beserta rata-rata waktunya; median, terlama, dan tersingkat tersedia lewat **Extended Event Statistics**. *Callers* menunjukkan siapa yang memicu sebuah binding; *Callees* menunjukkan apa yang dipicu binding itu.
- **Flame Graph:** gambaran statistik ringkas; batang horizontal menunjukkan total waktu semua pemanggilan sebuah fungsi, dan susunan bertingkat menunjukkan siapa memanggil siapa. Pilihan **Memory** dan **Allocations** menampilkan total memori dan jumlah alokasi. Ia **tidak** cocok untuk menganalisis waktu per frame karena tak menampilkan saat tak ada QML atau JavaScript yang berjalan.

#### Kategori event (manual Qt Creator)

| Kategori | Isi |
| --- | --- |
| Pixmap Cache | jumlah data gambar yang di-cache dan tiap gambar yang dimuat |
| Scene Graph | waktu tiap tahap render frame (lihat di bawah) |
| Memory Usage | alokasi blok oleh pengelola memori JavaScript, dan pemakaian heap JavaScript |
| Input Events | peristiwa mouse dan papan ketik |
| Animations | jumlah animasi aktif dan frame rate-nya; animasi thread render di baris terpisah |
| Compiling | waktu mengompilasi berkas QML |
| Creating | waktu membuat elemen: tahap struktur data, lalu tahap callback penyelesaian |
| Binding | kapan sebuah binding dievaluasi dan berapa lama |
| Handling Signal | kapan sinyal ditangani dan berapa lama |
| JavaScript | waktu menjalankan JavaScript di balik binding dan handler |
| Painting | tidak dipakai |
| Quick3D | rendering Qt Quick 3D (Qt 6.3 ke atas) |

#### Event scene graph dan padanannya di `QSG_RENDER_TIMING`

Manual Qt Creator menghubungkan event ini dengan konsep 11.1: tidak semua event ada di semua render loop, dan pada loop `basic` thread GUI dan thread render adalah satu.

| Event | Thread | Arti |
| --- | --- | --- |
| Polish | GUI | sentuhan akhir lewat `updatePolish()` (11.1.3) |
| GUI Thread Wait | GUI | menjalankan slot `afterAnimating` lalu menunggu; bila mulai jauh sebelum sync, ada waktu bebas di thread GUI |
| GUI Thread Sync | GUI | lama thread GUI **diblokir** menunggu thread render |
| Animations | GUI | memajukan animasi; tak ada pada loop `basic` |
| Render Thread Sync | Render | menyalin state QML ke scene graph lewat `updatePaintNode()` |
| Render | Render | total waktu render frame (kotor), termasuk menyiapkan dan mengunggah data ke GPU |
| Swap | Render | menukar frame setelah render |
| Render Preprocess, Update, Bind, Render | Render | bagian dari Render kotor: `preprocess()`, penggabungan node, pengikatan framebuffer, pengiriman ke GPU |
| Material Compile | Render | mengompilasi program shader |
| Glyph Render dan Glyph Upload | Render | membuat dan mengunggah tekstur huruf |
| Texture Bind, Convert, Swizzle, Upload, Mipmap, Delete | Render | siklus hidup tekstur |

Variabel `QSG_RENDER_TIMING` memberi keluaran teks serupa tetapi sedikit berbeda (11.1.5), berguna untuk mencocokkan angka tanpa membuka Qt Creator.

#### Cara membaca, langkah demi langkah

1. Mulai dari baris **Animations** dan **Scene Graph**: adakah frame yang melewati anggaran (16,67 ms pada 60 Hz)?
2. Pada frame bermasalah, lihat apakah di thread GUI ada event **JavaScript**, **Binding**, atau **Creating** yang panjang. Manual Qt Creator: usahakan fungsi JavaScript di bawah 16 ms per frame.
3. Bila **tidak ada** event QML atau JavaScript tetapi frame tetap jatuh dan ada celah besar yang tak terjelaskan, periksa implementasi `QQuickItem` kustom Anda dan kode C++ lain (profiler tidak melihatnya): lanjut ke 11.4.7.
4. Bila thread GUI sibuk dengan item yang tidak terlihat, cari banyak binding atau handler pendek yang dievaluasi tiap frame.
5. Buka **Statistics** untuk melihat *jumlah* dan *rata-rata*: jumlah kemunculan yang tinggi menandakan event yang dipicu tanpa perlu.
6. Gunakan **Callers** untuk menemukan siapa pemicunya; gunakan visualisasi overdraw (11.1.5) untuk item yang tak pernah terlihat.

| Pola di timeline | Dugaan | Tindakan |
| --- | --- | --- |
| Event JavaScript panjang | fungsi atau binding berat di thread GUI | pindahkan kerja berat; sederhanakan binding (11.4.4) |
| Banyak event Binding pendek tiap frame | binding yang dievaluasi tanpa perlu | cari pemicu lewat Callers |
| Creating panjang saat gulir | delegate berat | ringankan delegate, `reuseItems`, `cacheBuffer` |
| GUI Thread Sync panjang | thread render lambat atau GUI menunggu | periksa Render dan Swap |
| Render Thread Sync panjang | `updatePaintNode` berat | ringankan kode kustom |
| Render panjang | banyak draw call atau overdraw, tekstur besar | 11.1.2, 11.1.5 |
| Texture Upload atau Glyph Upload melonjak | gambar besar atau teks yang sering berubah | `sourceSize`, kurangi perubahan teks |
| Frame jatuh tanpa event QML | kode C++ atau GPU | 11.4.7, 11.2.5 |

#### Tips dan kesalahan umum

- Baca **Statistics** untuk “berapa kali” dan **Timeline** untuk “kapan”.
- **Kesalahan:** menyimpulkan dari rata-rata. *Solusi:* lihat lonjakan di timeline.
- **Kesalahan:** mencari event animasi saat loop `basic` aktif. *Solusi:* pada `basic` event Animations tak ada; pakai kategori Animations dan `FrameAnimation`.

**Rujukan 11.4.3:** [Qt Creator: QML Profiler](https://doc.qt.io/qtcreator/creator-qml-performance-monitor.html) · [Scene Graph](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html) · [Default Renderer](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph-renderer.html)

---

### 11.4.4 Pemicu umum (binding, delegate, gambar)

**Mini-daftar isi:** tabel gejala yang diperluas · JavaScript dan binding · teks dan gambar · delegate dan view (Lab H) · animasi · item tak terlihat tetapi aktif · opsi lain · tips dan kesalahan umum.

#### Tabel gejala (kurikulum ditambah dokumentasi Qt Quick Performance)

| Gejala | Penyebab umum | Perbaikan | Bukti yang dicari |
| --- | --- | --- | --- |
| Scroll tersendat | delegate berat, gambar besar | delegate ringan; `sourceSize`; `Image.asynchronous`; `reuseItems`; `cacheBuffer` | event Creating panjang saat gulir |
| Frame time naik saat animasi | layout dihitung ulang; binding yang bergantung pada properti teranimasi; JavaScript tiap frame; animasi skrip di thread utama | animasikan properti non-layout; Animator (11.1.7); hindari JavaScript selama animasi | baris Animations dan Binding |
| CPU tinggi saat diam | binding atau timer berlebih; item tak terlihat tetapi masih aktif | hapus evaluasi yang tak perlu; `visible: false`, `Loader.active`, `destroy()` | Statistics: jumlah binding tinggi; `QSG_VISUALIZE=changes` |
| Banyak batch | `clip`, `layer`, opacity bertingkat | kurangi pemecah batch (11.1.2, 11.1.6) | `QSG_RENDERER_DEBUG=render` |
| Start lambat | terlalu banyak komponen dibuat sekaligus; Loader berlebih; gambar belum dioptimalkan | inisialisasi malas; chain loading; optimalkan PNG dan JPG; kompilasi QML (11.5) | Compiling dan Creating di awal |
| Teks lambat | tata letak teks, `StyledText` atau `RichText` | `PlainText`; hindari `AutoText` bila tak perlu | event Binding dan JavaScript |
| Memori terus naik | objek dinamis tak dihancurkan; tipe implisit berulang | 11.4.5 | Memory Usage; VmRSS |

#### JavaScript dan binding (dokumentasi)

Mengambil properti dari tipe QML bisa membuat objek JavaScript pembungkus; murah dalam banyak kasus, tetapi mahal untuk value type dan sequence type besar (disalin tiap diubah di tempat atau ditugaskan ke properti lain), dan membuat `url` dari string dapat memerlukan konstruksi `QUrl` yang mahal. Dua pola dasar:

```qml
// lambat: rect.color diambil berulang di dalam loop
for (var i = 0; i < 1000; ++i)
    console.log(rect.color.r, rect.color.g, rect.color.b)

// lebih baik: ambil sekali, di luar loop
var warna = rect.color
for (var i = 0; i < 1000; ++i)
    console.log(warna.r, warna.g, warna.b)
```

- Tiap `rect.color` membuat pembungkus value type di heap JavaScript, menjalankan getter, dan menyalin `QColor`. Mengambilnya sekali di luar loop menghilangkan semua itu.

```qml
Component.onCompleted: {
    var data = [1, 2, 3, 4, 5, 20]
    var sementara = total
    for (var i = 0; i < data.length; ++i)
        sementara += data[i]
    total = sementara       // satu penugasan, satu evaluasi binding
}
```

- `total` adalah properti yang dipakai binding lain. Bila loop menambah `total` langsung, binding yang membacanya dievaluasi ulang di setiap iterasi (contoh dokumentasi: enam kali, termasuk tata letak teks). Dengan penampung `sementara`, evaluasi hanya sekali.
- Aturan sejenis untuk sequence: ubah salinan sementara, lalu tugaskan hasilnya sekali. Menulis satu elemen sequence referensi setara biayanya dengan menugaskan seluruh sequence.
- Jaga binding sederhana: binding dievaluasi ulang bila properti mana pun yang dirujuk berubah. Hindari `eval()` dan jangan menghapus properti objek.

#### Teks dan gambar (dokumentasi)

- **Teks:** tata letak teks bisa lambat. Pakai `PlainText` bila memungkinkan; `StyledText` bila perlu format; `AutoText` hanya bila teks *mungkin* StyledText karena ada biaya parsing; hindari `RichText` karena `StyledText` memberi hampir semua fiturnya dengan biaya jauh lebih kecil.
- **`Image.asynchronous: true`:** memuat gambar lokal di thread pekerja berprioritas rendah (gambar jarak jauh selalu asinkron), asalkan tidak merusak tampilan.
- **`sourceSize`:** bila gambar besar ditampilkan kecil, set ke ukuran tampil agar yang disimpan di memori versi kecil. Mengubahnya memicu pemuatan ulang.
- **Gambar yang sudah dikomposisikan:** sediakan sumber daya jadi (misalnya dengan bayangan) alih-alih menyusunnya saat runtime. `smooth` hanya bila perlu. Pakai `Item` sebagai akar komponen, bukan `Rectangle`.
- **Posisi:** jangkar (*anchors*) lebih efisien daripada binding untuk posisi relatif; untuk tata letak statis, inisialisasi statis `x`, `y`, `width`, `height` paling efisien.

#### Delegate dan view (Lab H)

Dokumentasi tentang delegate: makin sedikit elemen makin cepat dibuat; jaga jumlah binding seminimal mungkin dan pakai anchors; **hindari `ShaderEffect` di dalam delegate; jangan pernah memberi `clip` pada delegate.** `cacheBuffer` memungkinkan delegate di luar area terlihat dibuat dan di-*buffer* secara asinkron (ada ongkos memori; ukur nilai terbaiknya). Untuk peningkatan lain, aktifkan **pemakaian ulang item** (`reuseItems`). Simpan sebagai `Daftar.qml`:

```qml
pragma ComponentBehavior: Bound
import QtQuick

Window {
    id: root
    width: 420; height: 720; visible: true; color: '#0e1116'

    property bool pakaiReuse: false
    title: 'reuseItems: ' + pakaiReuse + '  (tekan R untuk mengganti)'

    Shortcut { sequence: 'R'; onActivated: root.pakaiReuse = !root.pakaiReuse }

    ListView {
        id: daftar
        anchors.fill: parent
        anchors.margins: 12
        spacing: 6
        model: 1000
        reuseItems: root.pakaiReuse
        cacheBuffer: 200

        delegate: Rectangle {
            id: baris
            required property int index
            width: ListView.view.width
            height: 48
            color: baris.index % 2 ? '#1c2430' : '#212c3a'

            Component.onCompleted: console.count('delegate dibuat')
            ListView.onReused: console.count('delegate dipakai ulang')

            Text {
                x: 12
                anchors.verticalCenter: parent.verticalCenter
                text: 'Baris ' + baris.index
                color: '#e6edf3'
                font.pixelSize: 16
            }
        }
    }

    SequentialAnimation {
        running: true; loops: Animation.Infinite
        NumberAnimation { target: daftar; property: 'contentY'; from: 0; to: 40000; duration: 8000 }
        NumberAnimation { target: daftar; property: 'contentY'; to: 0; duration: 8000 }
    }
}
```

| Kode | Arti |
| --- | --- |
| `model: 1000` | seribu baris (sesuai latihan kurikulum) |
| `reuseItems: root.pakaiReuse` | menyalakan pemakaian ulang delegate; nilainya diganti dengan tombol R |
| `cacheBuffer: 200` | menyiapkan delegate 200 piksel di luar area terlihat |
| `Component.onCompleted: console.count('delegate dibuat')` | tiap kali sebuah delegate **dibuat**, cetak penghitung bertambah |
| `ListView.onReused: console.count(...)` | handler sinyal terlampir yang berjalan saat delegate **dipakai ulang** dari kolam |
| `SequentialAnimation { ... loops: Animation.Infinite }` | gulir otomatis ke bawah lalu ke atas berulang: skenario yang bisa diulang persis |
| `NumberAnimation { property: 'contentY' ... }` | menggeser isi daftar; 40000 piksel dalam 8 detik |

```bash
timeout 20 qml6 Daftar.qml 2>&1 | grep -c 'delegate dibuat'
```

- `timeout 20` = hentikan perintah setelah 20 detik. `2>&1` = gabungkan stderr (tempat `console.count` mencetak) ke stdout. `grep -c 'delegate dibuat'` = hitung baris yang memuat teks itu, yaitu jumlah delegate yang dibuat dalam 20 detik.
- Jalankan dua kali: pertama tanpa menekan apa pun, kedua dengan menekan **R** segera setelah jendela muncul. Yang diharapkan menurut dokumentasi: tanpa pemakaian ulang, jumlah pembuatan terus naik seiring baris yang melewati layar; dengan pemakaian ulang, jumlahnya mendatar karena delegate dipakai lagi. Angka persis *\[ukur\]*. Bandingkan juga event Creating di profiler.

#### Animasi dan item tak terlihat tetapi aktif

- Menganimasikan sebuah properti membuat semua binding yang merujuknya dievaluasi ulang. Bila tak diinginkan, putus binding sebelum animasi dan pasang lagi sesudahnya. Hindari menjalankan JavaScript kompleks per frame; animasi skrip berjalan di thread utama dan dapat menjatuhkan frame.
- Item yang tak terlihat tetapi aktif (tab kedua yang belum dibuka) tetap membayar animasi dan evaluasi binding. Buat secara malas dengan `Loader` (`active`, `setSource`, `asynchronous`) dan hancurkan bila tak dipakai (reset `source` atau `sourceComponent`, atau `destroy()`); minimal set `visible: false`.
- Jangan berlebihan memakai Loader: ia menambah satu Item dan satu konteks QML; cocok untuk halaman besar, boros untuk hal sederhana. Untuk start cepat, dokumentasi menyarankan *chain loading* (jumlah Loader aktif sebanyak inti CPU, Loader pertama tidak asinkron).

#### Opsi lain: menurunkan biaya view

| Cara | Efek | Harga |
| --- | --- | --- |
| `reuseItems` | delegate dipakai ulang, bukan dibuat ulang | state delegate harus direset (sinyal `onReused`) |
| `cacheBuffer` | delegate dibuat asinkron di luar layar | memori bertambah; ukur |
| `Image.asynchronous` dan `sourceSize` | tak memblokir; memori kecil | gambar muncul menyusul; pemuatan ulang bila ukuran berubah |
| Delegate yang lebih sederhana | cepat dibuat dan di-gulir | desain lebih polos |
| `Loader` untuk bagian berat yang jarang tampil | tidak dibuat sampai perlu | satu Item dan konteks tambahan |

#### Tips dan kesalahan umum

- Optimalkan yang terbukti di profil; ambil yang termurah dulu (hapus pekerjaan sia-sia) sebelum merancang ulang.
- **Kesalahan:** `clip` atau `ShaderEffect` di delegate. *Solusi:* hapus (dokumentasi).
- **Kesalahan:** menaikkan `cacheBuffer` besar-besaran. *Solusi:* ukur; memori menekan frame rate bila berlebihan.
- **Kesalahan:** memperbarui properti di dalam loop padahal hanya hasil akhir yang penting. *Solusi:* penampung sementara.

**Rujukan 11.4.4:** [Qt Quick Performance](https://doc.qt.io/qt-6/qtquick-performance.html) · [Reusing Items for ListView](https://doc.qt.io/qt-6/qml-qtquick-listview.html#reusing-items) · [Reusing Items for TableView dan TreeView](https://doc.qt.io/qt-6/qml-qtquick-tableview.html#reusing-items) · [Loader](https://doc.qt.io/qt-6/qml-qtquick-loader.html)

---

### 11.4.5 Memori dan kebocoran objek

**Mini-daftar isi:** dua heap · garbage collector · tipe implisit · umur objek dinamis · Lab I (mengukur kebocoran) · alat · tips dan kesalahan umum.

#### Dua heap (dokumentasi)

Aplikasi QML memakai memori dari **heap native** (C++) dan **heap JavaScript** yang dikelola otomatis.

- **Native:** beban tetap mesin QML; data terkompilasi per komponen (dibuat atau dimuat dari *disk cache*); data C++ per objek beserta hierarki metaobject; data milik impor (pustaka).
- **JavaScript:** beban tetap mesin JavaScript dan integrasinya; informasi tata letak per tipe; data per objek (properti `var`, fungsi, handler, binding yang tak dioptimalkan); variabel saat evaluasi.
- Ada satu heap JavaScript untuk thread utama dan, bila memakai `WorkerScript`, satu heap lagi (bisa beberapa megabita).

#### Garbage collector

Memori di heap JavaScript dikumpulkan otomatis. Sejak **Qt 6.8** pengumpulnya *inkremental*: jeda lebih pendek tetapi mungkin lebih sering. Memanggil `gc()` secara manual menjalankan pengumpulan **penuh dan tidak inkremental** yang menurut dokumentasi dapat memakan beberapa ratus sampai lebih dari seribu milidetik dan memblokir thread GUI, jadi hampir selalu tidak bijak. Satu pengecualian yang disebut dokumentasi: saat aplikasi benar-benar menganggur, bila heap JavaScript besar menyebabkan pengumpulan mengganggu tugas peka-performa.

#### Tipe implisit

Elemen yang mendefinisikan properti kustom sendiri di QML menjadi **tipe implisit** tersendiri. Banyak tipe implisit identik memboroskan memori. Bila dipakai lebih dari sekali, jadikan komponen sendiri (berkas `.qml` atau *inline component* dengan kata kunci `component`). Gunakan ulang komponen yang sudah ada, dan pakai singleton `QObject` alih-alih skrip `pragma library` untuk data lintas-aplikasi.

#### Umur objek dinamis

- Buat komponen secara malas; hancurkan dengan `destroy()` objek yang dibuat dinamis, daripada menunggu pengumpul sampah.
- Item yang dimuat Loader dilepas dengan mengosongkan `source` atau `sourceComponent`.
- Di C++, kepemilikan objek yang diberikan ke QML menentukan siapa menghapusnya (Modul 10.4); objek tanpa pemilik jelas adalah sumber kebocoran klasik.

#### Lab I: mengukur pertumbuhan memori

Simpan sebagai `Bocor.qml`:

```qml
import QtQuick

Window {
    id: root
    width: 360; height: 360; visible: true; color: '#0e1116'

    property bool bersihkan: false      // ubah ke true lalu jalankan ulang
    title: 'bersihkan: ' + bersihkan

    Component {
        id: kotak
        Rectangle { width: 12; height: 12; color: 'tomato' }
    }

    Timer {
        interval: 20; running: true; repeat: true
        onTriggered: {
            const o = kotak.createObject(root.contentItem,
                                         { x: Math.random() * 340, y: Math.random() * 340 })
            if (root.bersihkan)
                o.destroy(1000)
        }
    }
}
```

| Kode | Arti |
| --- | --- |
| `Component { id: kotak; Rectangle { ... } }` | cetakan objek yang akan dibuat berulang |
| `Timer { interval: 20 ... repeat: true }` | berdetak tiap 20 ms, sekitar 50 kali per detik |
| `kotak.createObject(root.contentItem, { x: ..., y: ... })` | membuat satu kotak sebagai anak Item akar jendela, dengan posisi acak |
| `o.destroy(1000)` | menghancurkan objek 1000 ms setelah dibuat; hanya bila `bersihkan` bernilai true |

```bash
qml6 Bocor.qml & pid=$!
for i in 1 2 3 4 5 6; do sleep 10; grep VmRSS /proc/$pid/status; done
kill $pid
```

- `& pid=$!` = jalankan di latar belakang dan simpan PID-nya (sintaks bash dan zsh; di fish pakai `set pid $last_pid`).
- `for i in 1 2 3 4 5 6; do ...; done` = ulangi enam kali: tunggu 10 detik (`sleep 10`), lalu cetak baris `VmRSS` dari `/proc/PID/status`, yaitu memori fisik yang dipakai proses (dalam kB).
- `kill $pid` = hentikan proses.
- Yang diharapkan: dengan `bersihkan: false` `VmRSS` naik terus dan animasi melambat karena jumlah Item bertambah; dengan `true` angkanya mendatar. Bandingkan **tren**, bukan angka mutlak (ada pemanasan dan cache) *\[ukur\]*.

#### Alat

| Alat | Memperlihatkan |
| --- | --- |
| QML Profiler: kategori Memory Usage | blokir alokasi heap JavaScript dan pemakaian aktualnya |
| Flame Graph: **Memory** dan **Allocations** | total memori dan jumlah alokasi per fungsi |
| `grep VmRSS /proc/PID/status` | memori fisik proses dari terminal |
| `watch -n 2 'grep VmRSS /proc/PID/status'` | pantauan langsung (ganti PID) |
| `heaptrack` (11.4.7) | alokasi heap native |

#### Tips dan kesalahan umum

- Instansiasi malas dan `destroy()` adalah pengendali memori utama.
- Jangan memanggil `gc()` untuk “membersihkan”; ia memblokir thread GUI.
- **Kesalahan:** mengira kebocoran hanya di C++. *Solusi:* di QML bentuknya objek dinamis atau delegate yang tak pernah dilepas.
- **Kesalahan:** menyimpulkan dari satu angka `VmRSS`. *Solusi:* amati tren dalam interval.
- **Kesalahan:** membuat banyak tipe implisit identik. *Solusi:* `component` atau berkas `.qml`.

**Rujukan 11.4.5:** [Performance: Memory Allocation And Collection](https://doc.qt.io/qt-6/qtquick-performance.html#memory-allocation-and-collection) · [Garbage Collection](https://doc.qt.io/qt-6/qtquick-performance.html#garbage-collection) · [Qt Creator: QML Profiler](https://doc.qt.io/qtcreator/creator-qml-performance-monitor.html)

---

### 11.4.6 Disiplin: satu perubahan, satu pengukuran

**Mini-daftar isi:** aturan · protokol · benchmark sebagai kode · tabel catatan · tips dan kesalahan umum.

#### Aturan dan protokol

1. **Hipotesis tertulis** sebelum mengubah apa pun: “jumlah delegate dibuat turun bila `reuseItems` dinyalakan”.
2. **Skenario tetap** dan terukur: sama persis tiap kali (Lab H memakai gulir otomatis).
3. **Lingkungan tercatat:** versi Qt, backend, loop, resolusi dan refresh rate, GPU dan driver, jenis build (11.1.5).
4. **Ukur sebelum**, minimal tiga kali; ambil median.
5. **Ubah satu hal.**
6. **Ukur sesudah**, dengan skenario dan jumlah ulangan yang sama.
7. **Putuskan:** perbaikan nyata (di atas variasi antar-ulangan) dipertahankan; yang tidak, dikembalikan.
8. **Catat** hasil, termasuk yang gagal; hipotesis yang salah tetap berharga.

Benchmark sebagai kode agar bisa diulang:

```bash
#!/bin/bash
for i in 1 2 3; do
  timeout 20 qml6 Daftar.qml 2>&1 | grep -c 'delegate dibuat'
done
```

- `#!/bin/bash` = penafsir skrip. `for i in 1 2 3; do ... done` = tiga ulangan. Isi loop sama dengan pengukuran di Lab H: jumlah delegate dibuat dalam 20 detik. Simpan sebagai `bench.sh`, jadikan dapat dieksekusi dengan `chmod +x bench.sh`, jalankan `./bench.sh`, dan taruh di repositori agar regresi mudah terlihat.

| Perubahan | Hipotesis | Metrik | Sebelum (median) | Sesudah (median) | Keputusan |
| --- | --- | --- | --- | --- | --- |
| `reuseItems: true` | pembuatan delegate turun | delegate dibuat per 20 detik | *\[ukur\]* | *\[ukur\]* |  |

#### Tips dan kesalahan umum

- Satu perubahan per pengukuran; bila dua perubahan sekaligus, Anda tak tahu mana yang bekerja.
- Tetapkan target angka (misalnya frame time di bawah 16,67 ms) agar tahu kapan selesai.
- **Kesalahan:** mengoptimalkan berdasarkan firasat (kesalahan umum kurikulum). *Solusi:* mulai dari profil.
- **Kesalahan:** membandingkan dua skenario yang berbeda. *Solusi:* skenario otomatis dan identik.

**Rujukan 11.4.6:** [Qt Quick Performance: Profiling](https://doc.qt.io/qt-6/qtquick-performance.html#profiling) · [Timing Considerations](https://doc.qt.io/qt-6/qtquick-performance.html#timing-considerations)

---

### 11.4.7 (TAMBAHAN) Profil native (C++)

*Bagian tambahan dari audit E5: manual Qt Creator menyatakan QML Profiler tidak memprofil kode C++.*

**Mini-daftar isi:** kapan perlu · `perf` · `heaptrack` · alat lain · tips dan kesalahan umum.

#### Kapan perlu

Bila frame jatuh tanpa event QML atau JavaScript yang menjelaskannya, dan ada celah besar di timeline, periksa kode C++: `QQuickItem` kustom (`updatePaintNode`, 11.1.8), signal handler berat, dan model data. Dokumentasi untuk model C++ kustom: sebisa mungkin asinkron, kerjakan di thread pekerja berprioritas rendah, dan kelompokkan operasi backend agar I/O dan IPC minimal. Manual Qt Creator menyarankan Valgrind Callgrind atau profiler umum lain untuk kode C++.

#### `perf` (sampling CPU)

```bash
./build-profil/labkotak & pid=$!
perf record -g -p $pid -- sleep 15
perf report
kill $pid
```

- `perf record -g` = ambil sampel CPU beserta *call graph*. `-p $pid` = tempelkan ke proses itu. `-- sleep 15` = rekam selama 15 detik.
- `perf report` = penampil berbasis terminal (TUI): urutan fungsi menurut waktu CPU. Simbol terbaca karena build profil memakai `RelWithDebInfo` (11.4.1).
- Paket Arch: `perf`. Bila ditolak karena izin, periksa `/proc/sys/kernel/perf_event_paranoid`; mengubahnya adalah keputusan keamanan sistem Anda.

#### `heaptrack` (alokasi heap native)

```bash
heaptrack ./build-profil/labkotak
heaptrack_print <berkas keluaran heaptrack>
```

- Menjalankan aplikasi dengan pelacak alokasi, lalu merangkum fungsi yang paling banyak mengalokasi atau membocorkan. Nama berkas keluarannya dicetak saat `heaptrack` selesai. Paket Arch: `heaptrack` (periksa dengan `pacman -Ss heaptrack`).

#### Alat lain

| Alat | Untuk |
| --- | --- |
| Valgrind Callgrind (disebut manual Qt Creator) | profil instruksi dan pemanggilan C++, lambat |
| *Full stack tracing* di Qt Creator | menelusuri dari QML dan JavaScript sampai C++ dan kernel; dilihat di Chrome Trace Format Viewer |
| RenderDoc dan alat vendor GPU (11.2.5) | sisi GPU |

#### Tips dan kesalahan umum

- Profil native memerlukan simbol: pakai build profil, bukan rilis.
- **Kesalahan:** menyimpulkan “QML lambat” padahal waktu habis di C++. *Solusi:* jika timeline QML bersih tetapi frame jatuh, turun ke `perf`.
- **Kesalahan:** menjalankan `perf` pada build tanpa simbol. *Solusi:* `RelWithDebInfo`.

**Rujukan 11.4.7:** [Qt Creator: QML Profiler](https://doc.qt.io/qtcreator/creator-qml-performance-monitor.html) · [Valgrind Callgrind di Qt Creator](https://doc.qt.io/qtcreator/creator-cache-profiler.html) · [Custom C++ Models](https://doc.qt.io/qt-6/qtquick-performance.html#custom-c-models)

---

### Terminologi esensial (Modul 11.4)

| Istilah | Arti |
| --- | --- |
| Profiler | alat yang mencatat ke mana waktu atau memori habis |
| Timeline, Statistics, Flame Graph | tiga tampilan QML Profiler: kapan, berapa kali, dan seberapa banyak total |
| Frame time, anggaran frame | waktu per frame, dan jatahnya (1000 dibagi Hz) |
| Evaluasi binding | menjalankan ulang ekspresi binding saat properti yang dirujuk berubah |
| Hot path | jalur kode yang paling sering atau paling lama dijalankan |
| Overdraw | piksel yang sama digambar berkali-kali (11.1.5) |
| Heap native, heap JavaScript | memori C++ dan memori yang dikelola mesin JavaScript |
| Garbage collector (GC) | pengumpul memori JavaScript yang tak terpakai; inkremental sejak Qt 6.8 |
| Tipe implisit | tipe yang lahir dari elemen dengan properti kustom di QML |
| RSS (`VmRSS`) | memori fisik yang dipakai proses |
| `QT_QML_DEBUG` | makro kompilasi yang menyalakan infrastruktur debug QML |
| `-qmljsdebugger` | opsi baris perintah untuk membuka layanan debug; punya `port`, `block`, `services` |
| Sampling | profil yang mengambil cuplikan kondisi program secara berkala (misalnya `perf`) |
| Call graph | peta siapa memanggil siapa beserta waktunya |
| Build Debug, Profil, Rilis | tiga jenis build menurut tujuan (11.4.1) |

### Hubungan dengan modul lain

- **Dari 11.1:** event scene graph di profiler adalah tahap polish, sync, render yang Anda pelajari; `QSG_RENDER_TIMING` dan `QSG_VISUALIZE` melengkapi.
- **Dari 11.2 dan 11.3:** bandingkan backend saat memprofil; biaya shader dan layer muncul sebagai Render panjang, Material Compile, dan Texture Upload.
- **Dari Fase 6.2, 7.2, 8.3, 10.4, 10.7:** animasi, delegate dan view, CMake, kepemilikan objek C++, dan threading adalah sumber dan obat sebagian besar temuan.
- **Ke 11.5:** kompilasi QML mengurangi biaya Compiling dan JavaScript; profiler dipakai untuk **membuktikan** manfaatnya sebelum dan sesudah.

### Latihan 15 menit (protokol yang diperjelas)

Tujuan kurikulum: *memprofil daftar 1000 baris dengan dan tanpa `reuseItems`, lalu membandingkan.*

1. Simpan **Lab H** (`Daftar.qml`) di `~/lab/fase11`.
2. **Metode cepat (terminal):** jalankan `timeout 20 qml6 Daftar.qml 2>&1 | grep -c 'delegate dibuat'` tiga kali tanpa `reuseItems`, lalu tiga kali dengan menekan **R** segera setelah jendela muncul. Catat median.
3. **Metode profil (opsional):** bangun proyek Anda dengan build profil (11.4.1), rekam 20 detik per mode dengan `qmlprofiler --include creating,binding,javascript,scenegraph,animations -o jejak.qtd ...` (atau Qt Creator), lalu bandingkan jumlah dan total waktu event Creating di Statistics, serta frame rate di baris Animations.
4. Isi tabel (milik mesin Anda):

| Mode | Delegate dibuat per 20 s (median) | Creating (jumlah, total ms) | Frame rate Animations |
| --- | --- | --- | --- |
| `reuseItems: false` | *\[ukur\]* | *\[ukur\]* | *\[ukur\]* |
| `reuseItems: true` | *\[ukur\]* | *\[ukur\]* | *\[ukur\]* |

5. Tulis satu kalimat kesimpulan, misalnya: “`reuseItems` menurunkan pembuatan delegate dari X menjadi Y.”
6. Tambahan: Lab I (memori) dengan `bersihkan` false lalu true.

### Cek pemahaman, dengan kunci jawaban

1. **Mengapa build untuk profil harus berbeda dari build Debug dan juga dari build rilis?** *Jawaban:* build Debug tak dioptimalkan sehingga angka waktunya tidak mewakili pengguna; build rilis tidak memuat infrastruktur debug QML sehingga tak bisa diprofil, dan infrastruktur itu tak boleh dikirim ke pengguna karena risiko integritas dan keamanan. Build profil (`RelWithDebInfo` ditambah `QT_QML_DEBUG`, di folder terpisah) optimal tetapi terbuka untuk profiler.
2. **Apa yang tidak dilihat QML Profiler?** *Jawaban:* kode C++ (paint, signal handler, `QQuickItem` kustom). Pakai `perf`, Callgrind, atau `heaptrack`.
3. **Mengapa `services` pada `-qmljsdebugger` perlu dibatasi?** *Jawaban:* layanan lain dapat memengaruhi hasil, dan layanan `v4 debug` mematikan JIT.
4. **Mengapa tidak memanggil `gc()` secara rutin?** *Jawaban:* ia menjalankan pengumpulan penuh yang memblokir thread GUI ratusan hingga lebih dari seribu milidetik.
5. **Pada contoh penjumlahan di 11.4.4 (versi buruk), berapa kali binding teks dievaluasi?** *Jawaban:* enam kali (sekali per elemen data); versi baik hanya sekali.

### Kesalahan umum (ringkasan modul)

| Kesalahan | Mengapa terjadi | Solusi |
| --- | --- | --- |
| Mengoptimalkan berdasarkan firasat | tak ada data | profil dulu (11.4.2, 11.4.3) |
| Profil di build Debug | build bawaan | build profil `RelWithDebInfo` (11.4.1) |
| Mengaktifkan infrastruktur debug di build rilis | definisi dibiarkan permanen | folder build terpisah; periksa peringatan `QML debugging is enabled` |
| Mengira profiler melihat C++ | nama “profiler” umum | 11.4.7 |
| Menyimpulkan dari satu pengukuran | variasi antar-ulangan | tiga ulangan dan median (11.4.6) |
| Mengaktifkan semua layanan debug | bawaan `-qmljsdebugger` adalah semua yang ada | batasi `services` |

### Referensi (Modul 11.4)

- [Prototyping, Debugging and Profiling QML Applications](https://doc.qt.io/qt-6/qtqml-prototyping-debugging-profiling.html) · [Profiling QML Applications](https://doc.qt.io/qt-6/qtquick-profiling.html) · [Debugging QML Applications](https://doc.qt.io/qt-6/qtquick-debugging.html) · [qmlprofiler](https://doc.qt.io/qt-6/qtqml-tooling-qmlprofiler.html)
- [Qt Quick Performance](https://doc.qt.io/qt-6/qtquick-performance.html) · [Qt Creator: QML Profiler](https://doc.qt.io/qtcreator/creator-qml-performance-monitor.html) · [Qt Extension for Visual Studio Code: Profile QML code](https://doc.qt.io/vscodeext/vscodeext-how-profile-qml.html)
- [Reusing Items for ListView](https://doc.qt.io/qt-6/qml-qtquick-listview.html#reusing-items) · [Loader](https://doc.qt.io/qt-6/qml-qtquick-loader.html) · [QML Disk Cache](https://doc.qt.io/qt-6/qmldiskcache.html)
- [QRhi: Frame Captures and Performance Profiling](https://doc.qt.io/qt-6/qrhi.html#frame-captures-and-performance-profiling)
- Ulrich Drepper, [What Every Programmer Should Know About Memory](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf) · Agner Fog, [manual optimasi](http://www.agner.org/optimize/)

### Penutup

Data mengalahkan firasat, setiap kali. Ukur dengan sabar, ubah satu hal, dan terus berevolusi.

---

## Modul 11.5 — Kompilasi QML

### Audit Modul 11.5

Teks kurikulum dibandingkan dengan halaman resmi Qt 6.12 (Qt Quick Compiler, QML script compiler, QML type compiler, Structure of a QML Document, qmllint, Styling Qt Quick Controls).

| # | Temuan | Tindakan di materi |
| --- | --- | --- |
| G1 | **Koreksi penting.** Tabel kurikulum menulis `qmlcachegen` = “bytecode dan cache” dan `qmlsc` = “menghasilkan kode native, hanya komersial”. Menurut dokumentasi, **keduanya** (komponen *QML script compiler*) mengompilasi binding dan fungsi menjadi bytecode **dan** kode C++ untuk bagian yang dipahami sepenuhnya oleh kompilator, otomatis lewat `qt_add_qml_module`. `qmlsc` hanya dipakai *menggantikan* `qmlcachegen` bila Qt Quick Compiler Extensions terpasang, dan menambah dua mode: **Direct Mode** dan **Static Mode**. Jadi pengguna open source *sudah* mendapat kompilasi ke C++. | Tabel diperbaiki di 11.5.1; pembahasan di 11.5.2 dan 11.5.4. |
| G2 | Kurikulum hanya menulis “lihat dokumentasi untuk status `qmltc`”. Statusnya: **Tech Preview**; build gagal bila ada konstruksi yang belum didukung; kode C++ aplikasi **harus diubah** untuk memakai kelas hasilnya; menautkan API privat Qt; tanpa jaminan kompatibilitas bahkan antar rilis tambalan. | 11.5.3. |
| G3 | “Anotasi tipe ditegakkan sejak Qt 6.7” **benar**. Perlu ditambah: sebelum 6.7 hanya kompilator skrip yang menegakkannya; `pragma FunctionSignatureBehavior: Ignored` mengembalikan perilaku lama; ini perubahan perilaku (pemanggilan dengan argumen tak cocok yang dulu lolos kini bisa gagal). | 11.5.5. |
| G4 | “Hindari pemilihan style saat runtime” **benar** dan punya alternatif konkret: *compile-time style selection* (`import QtQuick.Controls.Material` dan sejenisnya) agar kompilator tahu style yang dipakai. Harganya: satu biner, satu style. | 11.5.6. |
| G5 | Kategori peringatan kompilator pada `qmllint` **tidak aktif secara bawaan**; tanpa menyalakannya, latihan “jalankan `all_qmllint` sebelum dan sesudah” tak akan menampilkan masalah kompilasi. | 11.5.7: berkas `.qmllint.ini` dengan `CompilerWarnings`. |
| G6 | Tidak ada cara mengukur seberapa banyak yang berhasil dikompilasi. Dokumentasi menyediakan target CMake `all_aotstats`. | TAMBAHAN 11.5.8. |
| G7 | Nama alat di Arch: dari daftar berkas yang saya periksa, `/usr/bin` paket `qt6-declarative` memuat `qml6`, `qmleasing6`, `qmlls6`, `qmlpreview6`, `qmlscene6`. Simlink untuk `qmllint`, `qmlcachegen`, `qmltc` **tak terverifikasi** (mungkin di `/usr/lib/qt6/bin`). | Pakai target CMake (`all_qmllint`) dan cek jalur dengan `pacman -Ql qt6-declarative \| grep -E 'qmllint\|qmltc\|qmlcachegen'`. `qmlls6` (language server) terverifikasi ada. |
| G8 | `qml6 Main.qml` menjalankan berkas mentah; manfaat kompilasi saat build hanya ada pada proyek yang memakai `qt_add_qml_module`. | Semua eksperimen kompilasi memakai proyek CMake (proyek lab 11.1.8). |

```text
Modul 11.5 — Kompilasi QML   (daftar yang diperbarui)
  11.5.1 Jalur kompilasi QML                    [tabel alat dikoreksi]
  11.5.2 qmlcachegen dan CMake
  11.5.3 qmltc                                  [+ status Tech Preview dan batasan]
  11.5.4 qmlsc dan lisensinya                   [+ Direct Mode dan Static Mode]
  11.5.5 Anotasi tipe dan as                    [+ pragma FunctionSignatureBehavior, ValueTypeBehavior]
  11.5.6 Aturan QML ramah kompilasi             [+ compile-time style selection]
  11.5.7 Membaca peringatan qmllint             [+ kategori compiler, .qmllint.ini, --fix]
  11.5.8 Mengukur hasil kompilasi               [TAMBAHAN: all_aotstats]
```

### Daftar isi modul 11.5

1. Peran dalam kurikulum dan prasyarat
2. 11.5.1 Jalur kompilasi QML
3. 11.5.2 `qmlcachegen` dan CMake
4. 11.5.3 `qmltc`
5. 11.5.4 `qmlsc` dan lisensinya
6. 11.5.5 Anotasi tipe dan `as`
7. 11.5.6 Aturan QML ramah kompilasi
8. 11.5.7 Membaca peringatan `qmllint`
9. 11.5.8 (TAMBAHAN) Mengukur hasil kompilasi
10. Terminologi, hubungan dengan modul lain, latihan, cek pemahaman, kesalahan umum, referensi, penutup Fase 11

### Peran dalam kurikulum dan prasyarat

Modul 11.4 mengajarkan cara membuktikan masalah; Modul 11.5 mengajarkan cara **memberi kompilator informasi** agar sebagian masalah itu hilang sejak build. QML adalah bahasa dinamis: tanpa petunjuk, mesin tak tahu tipe tiap nilai sehingga harus bertanya saat runtime. Semakin jelas tipe yang Anda tulis, semakin banyak yang dapat dihitung di muka.

*Analogi resep:* QML yang diinterpretasi seperti membaca resep sambil memasak; yang dikompilasi seperti resep yang sudah dihafal. Menuliskan tipe sama dengan menuliskan takaran yang jelas: koki tak perlu menebak.

**Prasyarat:** Modul 8.3 (CMake dan `qt_add_qml_module`), 8.4 (qmllint), 10.3 dan 10.4 (registrasi tipe C++, `required property`, context property), 7.2 (delegate), dan Modul 11.4 untuk memverifikasi manfaatnya.

---

### 11.5.1 Jalur kompilasi QML

**Mini-daftar isi:** tiga komponen · apa yang ada di unit kompilasi · alur build dan runtime · tabel alat yang dikoreksi · tips dan kesalahan umum.

#### Konsep

Dokumentasi: *Qt Quick Compiler* memproses kode QML dan JavaScript saat **build**, bukan saat runtime, sehingga start aplikasi lebih cepat dan evaluasi binding dan fungsi lebih cepat. Ia terdiri dari dua komponen: *QML type compiler* (`qmltc`) dan *QML script compiler* (`qmlcachegen` atau `qmlsc`). Dokumentasi menekankan bahwa `qmltc`, `qmlsc`, dan `qmlcachegen` adalah **alat build internal**; bila Anda harus mengurus pemanggilannya sendiri, Anda sedang menulis sistem build atau melakukan sesuatu yang keliru. Cara normalnya adalah `qt_add_qml_module`.

Untuk tiap dokumen QML atau JavaScript, saat build dibuat berkas C++ yang berisi **unit kompilasi** (*QML compilation unit*):

- representasi efisien dari struktur dokumen;
- bytecode untuk semua fungsi dan binding;
- kode C++ untuk fungsi dan binding yang dipahami sepenuhnya oleh kompilator.

Saat runtime, mesin tidak lagi mengompilasi sumber QML; ia memakai unit yang sudah jadi. Binding yang sudah menjadi C++ berjalan lebih cepat; yang lain dijalankan dari bytecode oleh interpreter atau dikompilasi menjadi kode mesin oleh JIT. Analisis tipe saat build lebih mendalam, sehingga C++ hasilnya umumnya lebih efisien daripada hasil JIT.

```text
Main.qml (teks)
   |
   |-- tanpa kompilasi saat build: pada runtime  parse -> bytecode -> interpreter atau JIT
   |
   `-- dengan Qt Quick Compiler (qt_add_qml_module), saat BUILD:
          qmlcachegen atau qmlsc
             |--> struktur dokumen
             |--> bytecode semua fungsi dan binding
             `--> kode C++ untuk yang dipahami sepenuhnya (butuh informasi tipe)
          -> berkas C++ -> masuk ke biner aplikasi (unit kompilasi)
   saat RUNTIME: mesin memuat unit
          -> bagian C++ dipanggil langsung; sisanya interpreter atau JIT
```

Batas yang disebut dokumentasi: banyak konstruksi JavaScript sulit diwakili di C++; fungsi yang memuatnya dilewati untuk C++ dan hanya mendapat bytecode. Ekspresi QML yang umum, yaitu pencarian nilai pada QObject, aritmetika, if/else dan loop sederhana, mudah dikompilasi.

#### Tabel alat (versi yang dikoreksi, audit G1)

| Alat | Apa yang dikompilasi | Keluaran | Ketersediaan |
| --- | --- | --- | --- |
| `qmlcachegen` | dokumen QML menjadi unit kompilasi: struktur, bytecode, **dan C++** untuk bagian yang dipahami | dipakai internal oleh mesin | semua versi Qt, otomatis lewat CMake |
| `qmlsc` | sama dengan `qmlcachegen`, ditambah **Direct Mode** dan **Static Mode** | sama | hanya add-on komersial *Qt Quick Compiler Extensions*; dipakai menggantikan `qmlcachegen` bila terpasang |
| `qmltc` | **tipe QML menjadi kelas C++** | kelas yang dipakai langsung oleh kode C++ Anda | semua versi Qt; **Tech Preview** |

#### Tips dan kesalahan umum

- Cukup deklarasikan modul dengan `qt_add_qml_module`; kompilasi terjadi sendiri.
- Ingat G8: `qml6 Main.qml` tidak mencerminkan hasil kompilasi build.
- **Kesalahan:** mengira hanya `qmlsc` yang menghasilkan C++ (audit G1). *Solusi:* `qmlcachegen` juga, untuk bagian yang dipahami.
- **Kesalahan:** memanggil `qmlcachegen` atau `qmltc` secara manual. *Solusi:* biarkan CMake.

**Rujukan 11.5.1:** [Qt Quick Compiler](https://doc.qt.io/qt-6/qtqml-qtquick-compiler-tech.html) · [QML script compiler](https://doc.qt.io/qt-6/qtqml-qml-script-compiler.html) · [QML Disk Cache](https://doc.qt.io/qt-6/qmldiskcache.html)

---

### 11.5.2 `qmlcachegen` dan CMake

**Mini-daftar isi:** cara kerja · memicunya lewat CMake · mengendalikannya · membuktikan bahwa ia berjalan · tips dan kesalahan umum.

#### Cara kerja

Dokumentasi: `qmlcachegen` memakai sistem meta-object, membuat *lookup* dan menyimpannya di tempat pusat (unit kompilasi). Unit memuat struktur dokumen, bytecode ringkas tiap fungsi dan ekspresi, dan kode native untuk fungsi serta binding yang sepenuhnya dipahami. Proses ini **terjadi otomatis di balik layar** bagi modul yang Anda deklarasikan dengan `qt_add_qml_module`.

#### Memicunya lewat CMake

```cmake
qt_add_qml_module(labkotak
    URI Lab
    VERSION 1.0
    QML_FILES Main.qml Hitung.qml
    SOURCES kotak.h kotak.cpp
)
```

- `qt_add_qml_module(labkotak ...)` = mendeklarasikan modul QML pada target `labkotak` (proyek 11.1.8). Karena modulnya dideklarasikan lewat perintah ini, setiap berkas di `QML_FILES` otomatis diproses kompilator.
- `URI Lab` = nama modul untuk `import Lab`. `VERSION` = versi modul.
- `QML_FILES` = daftar berkas QML yang menjadi bagian modul (dan dikompilasi).
- `SOURCES` = berkas C++ tipe yang diregistrasi (11.1.8).

#### Mengendalikan

- Argumen tambahan untuk kompilator skrip diberikan lewat properti target `QT_QMLCACHEGEN_ARGUMENTS`: `set_target_properties(labkotak PROPERTIES QT_QMLCACHEGEN_ARGUMENTS "--direct-calls")` (hanya bermakna untuk `qmlsc`, 11.5.4).
- Opsi `qt_add_qml_module` yang mengatur *caching compiled QML sources* terdokumentasi di [bagian itu](https://doc.qt.io/qt-6/qt-add-qml-module.html#caching-compiled-qml-sources). Dokumentasi menyatakan bahwa CMake dan qmake **tidak** membuka pilihan menghasilkan berkas cache `.qmlc`, `.jsc`, `.mjsc`; yang dihasilkan adalah C++ (unit kompilasi).

#### Membuktikan bahwa ia berjalan

```bash
cmake -S . -B build -G Ninja
cmake --build build -- -v 2>&1 | grep -c qmlcachegen
```

- `cmake --build build -- -v` = bangun, lalu teruskan `-v` (*verbose*) ke Ninja agar tiap perintah penuh dicetak. `2>&1` = gabungkan stderr ke stdout. `grep -c qmlcachegen` = hitung baris perintah yang memuat `qmlcachegen`.
- Yang diharapkan: angka lebih dari nol pada build pertama (satu pemanggilan per berkas atau kelompok berkas). Bila 0, periksa apakah modul dideklarasikan dengan `qt_add_qml_module` dan apakah build ini baru (Ninja tak mencetak langkah yang sudah mutakhir). *\[ukur\]*

#### Tips dan kesalahan umum

- Selalu deklarasikan semua berkas QML di `QML_FILES`; berkas yang tak terdaftar tidak ikut dikompilasi.
- **Kesalahan:** menaruh berkas QML di luar modul lalu heran tak ada percepatan. *Solusi:* daftarkan lewat `qt_add_qml_module`.
- **Kesalahan:** menilai percepatan dengan `qml6`. *Solusi:* ukur di biner proyek (G8).

**Rujukan 11.5.2:** [qmlcachegen](https://doc.qt.io/qt-6/qtqml-tool-qmlcachegen.html) · [qt\_add\_qml\_module](https://doc.qt.io/qt-6/qt-add-qml-module.html) · [Caching compiled QML sources](https://doc.qt.io/qt-6/qt-add-qml-module.html#caching-compiled-qml-sources)

---

### 11.5.3 `qmltc`

**Mini-daftar isi:** apa yang ia lakukan · status dan peringatan · mengaktifkan lewat CMake · memakai kelas hasil · batasan · kapan memakainya · tips dan kesalahan umum.

#### Apa yang ia lakukan

`qmltc` menerjemahkan **tipe QML menjadi kelas C++** yang dikompilasi bersama kode Anda. Kelas itu menggantikan pembuatan objek lewat `QQmlComponent`, sehingga dapat lebih cepat karena kompilator C++ punya lebih banyak peluang optimasi. Aturan terjemahan umum (dokumentasi): tipe QML menjadi tipe C++; properti menjadi `Q_PROPERTY`; fungsi JavaScript menjadi fungsi `Q_INVOKABLE`; sinyal QML menjadi sinyal Qt; enumerasi QML menjadi enumerasi C++ ber-`Q_ENUM`. Nama kelas diambil dari nama berkas (`HelloWorld.qml` menjadi `class HelloWorld`); berkas berawalan huruf kecil menghasilkan kelas anonim.

#### Status dan peringatan (audit G2)

- **Tech Preview**: mungkin tidak dapat mengompilasi program QML sembarang.
- Bila `qmltc` menolak sebuah dokumen (galat, peringatan, atau konstruksi yang belum didukung), **build gagal**.
- Tanpa perubahan pada kode C++ aplikasi (memakai kelas hasil, bukan `QQmlComponent`), **tidak ada manfaat**.
- Tak ada jaminan kompatibilitas API, sumber, atau biner bahkan antar rilis tambalan; aplikasi yang memakai modul QML bawaan Qt harus menautkan **API privat** Qt.
- Kelas hasil **tidak dapat** diekspos kembali ke QML.
- Modul yang berisi tipe berbasis QML (misalnya `QtQuick.Controls`) mungkin tak dikompilasi dengan benar; yang andal: `QtQml`, `QtQuick`, dan modul yang hanya berisi kelas C++.

#### Mengaktifkan lewat CMake

```cmake
qt_add_qml_module(labkotak
    URI Lab
    QML_FILES Main.qml
    ENABLE_TYPE_COMPILER
    NO_GENERATE_EXTRA_QMLDIRS
)

find_package(Qt6 COMPONENTS QmlPrivate QuickPrivate)
target_link_libraries(labkotak PRIVATE Qt::QmlPrivate Qt::QuickPrivate)
```

- `ENABLE_TYPE_COMPILER` = jalankan `qmltc` untuk berkas di `QML_FILES` dan masukkan hasilnya ke aplikasi.
- `NO_GENERATE_EXTRA_QMLDIRS` = opsi yang dipakai contoh dokumentasi bersama `qmltc`.
- `find_package(Qt6 COMPONENTS QmlPrivate QuickPrivate)` dan `Qt::QmlPrivate Qt::QuickPrivate` = menautkan modul **privat** yang dibutuhkan kode hasil.

#### Memakai kelas hasil (diadaptasi dari dokumentasi)

```cpp
#include "myapp.h"   // header hasil qmltc (dari myApp.qml)

QGuiApplication app(argc, argv);
QQmlEngine e;
QQuickWindow window;

QScopedPointer<QmltcExample::myApp> documentRoot(
    new QmltcExample::myApp(&e, nullptr, [](auto &component) {
        component.setWidth(800);
    }));

documentRoot->setParentItem(window.contentItem());
window.show();
app.exec();
```

| Bagian | Arti |
| --- | --- |
| `#include "myapp.h"` | header yang dihasilkan; namanya mengikuti nama berkas QML |
| `QmltcExample::myApp` | kelas hasil; ruang nama mengikuti URI modul |
| `new QmltcExample::myApp(&e, nullptr, ...)` | membuat objek langsung, menggantikan `QQmlComponent::create()`; `&e` = mesin QML |
| lambda `[](auto &component) { ... }` | pengisi nilai awal properti; bila ada `required property`, nilai awalnya wajib diberikan |
| `setParentItem(window.contentItem())` | menaruh objek di jendela, seperti pada versi `QQmlComponent` |

Dokumentasi menyarankan: batasi pemanggilan API hasil; utamakan logika di QML dan JavaScript serta tipe C++ tulisan sendiri yang diekspos ke QML, dan pakai kelas `qmltc` hanya untuk instansiasi objek sederhana.

#### Kapan memakai

| Situasi | Saran |
| --- | --- |
| Aplikasi QML biasa | tidak perlu: `qmlcachegen` sudah memberi kompilasi otomatis |
| Membuat banyak objek QML sederhana dari C++ dan instansiasi `QQmlComponent` terbukti lambat | pertimbangkan `qmltc` setelah profil (11.4) |
| Butuh kestabilan API/ABI | hindari: Tech Preview dan API privat |

#### Tips dan kesalahan umum

- **Kesalahan:** mengaktifkan `qmltc` tanpa mengubah kode C++. *Solusi:* tanpa kelas hasil tak ada manfaat.
- **Kesalahan:** memakainya pada modul bergantung `QtQuick.Controls`. *Solusi:* periksa batasan; pakai hanya pada `QtQml` dan `QtQuick`.
- **Kesalahan:** mengandalkan `qmltc` di produk jangka panjang. *Solusi:* ingat statusnya Tech Preview dan API privat.

**Rujukan 11.5.3:** [QML type compiler](https://doc.qt.io/qt-6/qtqml-qml-type-compiler.html) · [Compiling QML to C++ with the QML Type Compiler](https://doc.qt.io/qt-6/qt-add-qml-module.html#compiling-qml-to-c-with-qml-type-compiler) · [Declarative type registration](https://doc.qt.io/qt-6/qtqml-cppintegration-definetypes.html)

---

### 11.5.4 `qmlsc` dan lisensinya

**Mini-daftar isi:** siapa `qmlsc` · Static Mode · Direct Mode · lisensi · perlu atau tidak · tips dan kesalahan umum.

#### Siapa `qmlsc`

`qmlsc` adalah versi *QML script compiler* yang merupakan bagian dari add-on **komersial** *Qt Quick Compiler Extensions*. Bila add-on itu terpasang, `qmlsc` dipakai **menggantikan** `qmlcachegen`. Ia memperluas fungsi dasar `qmlcachegen` dengan dua mode. Build Qt dari Arch adalah build open source, jadi add-on ini tidak ada di sana kecuali Anda memasangnya dari lisensi komersial.

#### Static Mode

Dalam *static mode*, `qmlsc` mengasumsikan **tak ada properti** pada tipe yang diekspos ke C++ yang dapat “dibayangi” (*shadowed*) oleh tipe turunan. Mekanisme pemeriksaan bayangan dihilangkan sehingga lebih banyak JavaScript dapat dikompilasi ke C++ dan kodenya lebih cepat. Mengaktifkannya lewat `QT_QMLCACHEGEN_ARGUMENTS`:

```cmake
qt_add_qml_module(someTarget
    ...
)

set_target_properties(someTarget PROPERTIES
    QT_QMLCACHEGEN_ARGUMENTS "--static"
)
```

**Peringatan dokumentasi:** bila ada properti yang ternyata dibayangi di dokumen QML, static mode menghasilkan **kode yang tidak valid**.

#### Direct Mode

Dalam *direct mode*, `qmlsc` mengasumsikan semua tipe C++ yang dipakai kode QML tersedia sebagai header C++ yang dapat disertakan ke kode hasil. Properti dibaca dan ditulis dengan memanggil langsung *getter*, *setter*, dan fungsi *invokable*, tanpa jalur *lookup* yang dipakai interpreter dan JIT (disebut *Indirect Mode*). Syaratnya:

```cmake
find_package(Qt6 COMPONENTS QmlPrivate QuickPrivate)

qt_add_qml_module(someTarget
    ...
)

set_target_properties(someTarget PROPERTIES
    QT_QMLCACHEGEN_ARGUMENTS "--direct-calls"
)

target_link_libraries(someTarget PRIVATE
    Qt::QmlPrivate
    Qt::QuickPrivate
)
```

- Tautkan modul **privat** Qt, bukan padanan publiknya.
- **Peringatan:** API privat Qt sering berubah; Anda harus mengompilasi ulang untuk tiap versi Qt.
- **Peringatan:** tipe yang hanya terdefinisi di plugin atau tak punya header tak dapat dipakai di direct mode.
- **Jangan** menyetel `PLUGIN_TARGET` sama dengan target pustaka pendukung; direct mode tidak akan berfungsi.

| Aspek | Indirect Mode (`qmlcachegen`) | Static Mode | Direct Mode |
| --- | --- | --- | --- |
| Cara memanggil metode tipe lain | lewat mekanisme *lookup* | lewat *lookup* | langsung memanggil header C++ |
| Pemeriksaan bayangan properti | ya | **dihilangkan** | tergantung mode lain |
| Risiko | rendah | kode tidak valid bila ada bayangan | tautan ke API privat; kompilasi ulang per versi Qt |
| Lisensi | semua | komersial | komersial |

#### Perlu atau tidak

- Tanpa lisensi komersial: **tidak relevan**; manfaat terbesar sudah ada di `qmlcachegen` bila Anda mengikuti 11.5.5 dan 11.5.6.
- Dengan lisensi: ukur dulu (11.5.8 dan 11.4); Static dan Direct Mode menukar kenyamanan dan stabilitas dengan kecepatan tambahan.

#### Tips dan kesalahan umum

- Jangan menyetel `--static` atau `--direct-calls` bila `qmlsc` tidak terpasang; pengaturannya tak berarti tanpa alatnya.
- **Kesalahan:** mengandalkan `qmlsc` tanpa lisensi komersial. *Solusi:* manfaatkan `qmlcachegen` dan aturan 11.5.5 sampai 11.5.7.
- **Kesalahan:** menyalakan static mode pada kode yang memakai properti yang dibayangi. *Solusi:* pastikan tak ada bayangan, atau tinggalkan mode itu.

**Rujukan 11.5.4:** [QML script compiler](https://doc.qt.io/qt-6/qtqml-qml-script-compiler.html) · [Qt Quick Compiler](https://doc.qt.io/qt-6/qtqml-qtquick-compiler-tech.html)

---

### 11.5.5 Anotasi tipe dan `as`

**Mini-daftar isi:** sintaks anotasi · penegakan sejak Qt 6.7 · operator `as` · value type · contoh sebelum dan sesudah (Lab J) · tips dan kesalahan umum.

#### Sintaks dan alasan

Anotasi tipe menuliskan tipe parameter dan tipe kembalian sebuah fungsi. Bagi kompilator, itu informasi: ia dapat menghasilkan kode C++ tanpa menebak.

```qml
import QtQuick

Item {
    function kuadrat(x: real): real { return x * x }
    function lebarDari(obj: QtObject): real { return (obj as Item)?.width ?? 0 }
}
```

| Bagian | Arti |
| --- | --- |
| `function kuadrat(...)` | mendeklarasikan fungsi bernama `kuadrat` |
| `x: real` | parameter `x` bertipe `real` (bilangan pecahan) |
| `): real` | tipe kembalian fungsi setelah tanda kurung; `void` bila tak mengembalikan apa pun |
| `return x * x` | mengembalikan kuadrat |
| `obj: QtObject` | parameter `obj` bertipe `QtObject`, tipe dasar semua objek QML |
| `(obj as Item)` | **type assertion**: bila `obj` adalah `Item` hasilnya objek itu; bila bukan, hasilnya `null` |
| `?.width` | *optional chaining*: bila sisi kiri `null` atau `undefined`, seluruh ekspresi menjadi `undefined` tanpa galat |
| `?? 0` | *nullish coalescing*: bila sisi kiri `null` atau `undefined`, pakai `0` |

#### Penegakan sejak Qt 6.7 (audit G3)

Dokumentasi struktur dokumen QML: **sejak Qt 6.7 anotasi tipe ditegakkan saat fungsi dipanggil**. Sebelumnya hanya kompilator skrip yang menegakkannya, sedangkan interpreter dan JIT mengabaikannya. Ini perubahan perilaku: pemanggilan dengan argumen yang tak cocok, yang dulu lolos, kini dapat bermasalah. `pragma FunctionSignatureBehavior: Ignored` (sejak Qt 6.5) membuat mesin dan kompilator skrip mengabaikan anotasi dan memulihkan perilaku sebelum 6.7; konsekuensinya lebih sedikit kode yang dapat dikompilasi ke C++. Nilai `Enforced` adalah bawaan.

#### Operator `as` dan value type

- `as` untuk **tipe objek** (`Item`, `QtObject`, tipe C++ terdaftar) aman: gagal berarti `null`.
- Untuk **value type** (`rect`, `point`, `size`, ...), nama tipenya berhuruf kecil sehingga bukan nama tipe secara bawaan. Aktifkan `pragma ValueTypeBehavior: Addressable` (Qt 6.6) agar `as rect` dan `instanceof rect` dapat dipakai. Dokumentasi menyarankan selalu menambahkan `Assertable` (Qt 6.8) bila memakai `as` pada value type, karena di Qt 6.6 dan 6.7 `a as rect` juga *membuat* `rect` bila `a` bertipe yang kompatibel; itu bukan tujuan type assertion. Perhatikan: `rect` kini menjadi nama tipe dan membayangi properti bernama `rect`.
- Properti sebaiknya bertipe spesifik, bukan `var`: `qmllint` memberi peringatan `PreferNonVarProperties`.

#### Lab J: sebelum dan sesudah

Taruh dua berkas ini di folder modul proyek lab (didaftarkan di `QML_FILES`). **Sebelum**, `HitungSebelum.qml`:

```qml
import QtQuick

Item {
    id: root
    property var skala: 2

    function kuadrat(x) { return x * x }
    function lebarDari(obj) { return obj.width }
    function skalakan(nilai) { return nilai * skala }

    Text { text: kuadrat(4) + ' / ' + skalakan(3) }
}
```

**Sesudah**, `HitungSesudah.qml`:

```qml
import QtQuick

Item {
    id: root
    property real skala: 2

    function kuadrat(x: real): real { return x * x }
    function lebarDari(obj: QtObject): real { return (obj as Item)?.width ?? 0 }
    function skalakan(nilai: real): real { return nilai * root.skala }

    Text { text: root.kuadrat(4) + ' / ' + root.skalakan(3) }
}
```

| Perubahan | Alasan |
| --- | --- |
| `property var skala` menjadi `property real skala` | tipe spesifik; `var` dapat berisi apa saja |
| tiga fungsi diberi anotasi tipe | kompilator tahu tipe parameter dan hasil |
| `obj.width` menjadi `(obj as Item)?.width ?? 0` | `obj` bisa objek apa saja; assertion membuat akses ke `width` aman dan terketik |
| `skala` menjadi `root.skala` dan `kuadrat(...)` menjadi `root.kuadrat(...)` | akses berkualifikasi lewat `id` |

#### Tips dan kesalahan umum

- Mulailah dari fungsi yang dipanggil sering (di binding dan animasi).
- Pakai `QtObject` atau tipe spesifik; `var` hanya bila benar-benar butuh nilai bebas.
- **Kesalahan:** fungsi tanpa anotasi tipe (kesalahan umum kurikulum). *Solusi:* beri tipe pada parameter dan hasil.
- **Kesalahan:** `as` pada value type tanpa `pragma ValueTypeBehavior: Addressable` dan `Assertable`. *Solusi:* pasang keduanya, atau hindari.
- **Kesalahan:** terkejut karena argumen salah tipe kini ditolak setelah naik ke Qt 6.7. *Solusi:* perbaiki pemanggilan; `Ignored` hanya sebagai jalan keluar sementara.

**Rujukan 11.5.5:** [Structure of a QML Document: pragmas](https://doc.qt.io/qt-6/qtqml-documents-structure.html#pragmas) · [JavaScript Expressions in QML](https://doc.qt.io/qt-6/qtqml-javascript-expressions.html)

---

### 11.5.6 Aturan QML ramah kompilasi

**Mini-daftar isi:** daftar aturan · delegate dengan `required property` dan `Bound` · akses berkualifikasi · context property · pemilihan style · tips dan kesalahan umum.

| # | Aturan | Mengapa membantu kompilator | Peringatan `qmllint` |
| --- | --- | --- | --- |
| 1 | Beri anotasi tipe pada fungsi (11.5.5) | tipe parameter dan hasil diketahui | `MissingType`, kategori compiler |
| 2 | Properti bertipe spesifik, bukan `var` | tipe nilai jelas | `PreferNonVarProperties` |
| 3 | `required property` pada delegate | tipe data model jelas, bukan context property | `RequiredProperty` |
| 4 | `pragma ComponentBehavior: Bound` | `id` luar dapat dipakai dan tipenya diketahui | peringatan akses tak berkualifikasi |
| 5 | Akses berkualifikasi lewat `id` | menghindari pencarian dinamis di lingkup luar | `UnqualifiedAccess` |
| 6 | Hindari context property | tipenya tak diketahui kompilator | `ContextProperties` |
| 7 | Pilih style Controls saat kompilasi | kompilator tahu style yang dipakai | kategori compiler |
| 8 | Ekspresi sederhana; hindari `eval` dan `with` | konstruksi sederhana mudah diwakili di C++ | `Eval`, `WithStatement` |

#### Aturan 3 dan 4: delegate

```qml
// kurang ramah kompilasi: index dari context property
ListView {
    model: 100
    delegate: Text { text: 'Baris ' + index }
}
```

```qml
pragma ComponentBehavior: Bound
import QtQuick

ListView {
    model: 100
    delegate: Text {
        required property int index
        text: 'Baris ' + index
    }
}
```

- `pragma ComponentBehavior: Bound` = komponen terikat pada konteks aslinya: `id` luar dapat dipakai dengan aman dan tipenya diketahui alat. Dokumentasi: bawaannya `Unbound`, dan di versi Qt mendatang bawaan akan berubah menjadi `Bound`.
- Pada delegate yang terikat, **tidak ada context property** seperti `model` atau `index` yang tersedia dengan sendirinya; deklarasikan `required property` agar menerimanya (versi kedua di atas).
- `required property int index` = properti wajib bertipe `int`; ListView mengisinya dari model.

#### Aturan 5: akses berkualifikasi

```qml
Item {
    id: root
    property int a: 1
    Item {
        property int b: a          // tak berkualifikasi: kompilator sulit memastikan
        property int c: root.a     // berkualifikasi lewat id: jelas
    }
}
```

- Akses `a` tanpa `id` bergantung pada pencarian dinamis di lingkup luar dan memicu peringatan `UnqualifiedAccess`; `root.a` tegas. `qmllint --fix` dapat menerapkan perbaikan otomatis untuk kasus ini (11.5.7).

#### Aturan 6: context property

Context property (`setContextProperty` di sisi C++, Modul 10.4) membuat nama tampak “dari ketiadaan” di QML sehingga kompilator tak tahu tipenya. Gantilah dengan tipe yang diregistrasi deklaratif: `QML_ELEMENT`, `QML_SINGLETON`, `required property`, atau properti awal. `qmllint` dapat menandai pemakaiannya (kategori `ContextProperties`) dan mendukung berkas `.contextProperties.ini` untuk mengatur nama yang sengaja dipertahankan.

#### Aturan 7: pemilihan style Controls (audit G4)

Dokumentasi *Styling Qt Quick Controls*:

- **Compile-time style selection:** impor style secara eksplisit, **sebelum** impor `QtQuick.Controls` lain, misalnya `import QtQuick.Controls.Material`. Keuntungannya: kompilator tahu style yang dipakai dan dapat menghasilkan C++ untuk binding pada tipe Controls. Kerugiannya: satu biner mendukung satu style.
- **Run-time style selection:** `import QtQuick.Controls` lalu pilih style lewat `QQuickStyle::setStyle()`, argumen `-style`, variabel `QT_QUICK_CONTROLS_STYLE`, atau berkas konfigurasi. Kerugiannya: kompilator **tidak** bisa menghasilkan C++ untuk properti tipe Controls. Keuntungannya: satu biner dapat melayani banyak style.
- Jangan mengimpor dua style berbeda dalam satu aplikasi; dokumentasi menyarankan hanya memakai salah satu pendekatan. Bila Anda memuat kode QML pihak ketiga, samakan style lewat `QQuickStyle::setStyle()` lebih dulu.

```qml
// style harus diimpor sebelum impor QtQuick.Controls lain
import QtQuick.Controls.Material

ApplicationWindow {
    // ...
}
```

#### Tips dan kesalahan umum

- Terapkan aturan berurutan dari nomor 1; periksa dengan `qmllint` setelah tiap langkah.
- Prioritaskan berkas yang sering dievaluasi (delegate, binding animasi).
- **Kesalahan:** akses tak berkualifikasi yang menggagalkan optimasi (kesalahan umum kurikulum). *Solusi:* kualifikasi lewat `id` (aturan 5).
- **Kesalahan:** memakai `model` atau `index` implisit di delegate yang `Bound`. *Solusi:* `required property`.
- **Kesalahan:** mengandalkan pemilihan style saat runtime di aplikasi yang mementingkan kompilasi. *Solusi:* pilih style saat kompilasi bila satu style cukup.

**Rujukan 11.5.6:** [Structure of a QML Document: ComponentBehavior](https://doc.qt.io/qt-6/qtqml-documents-structure.html#pragmas) · [Styling Qt Quick Controls](https://doc.qt.io/qt-6/qtquickcontrols-styles.html) · [QML and C++ Integration](https://doc.qt.io/qt-6/qtqml-cppintegration-overview.html)

---

### 11.5.7 Membaca peringatan `qmllint`

**Mini-daftar isi:** apa yang diperiksa · menjalankan lewat CMake · menyalakan peringatan kompilator · `.qmllint.ini` · perbaikan otomatis · menonaktifkan sebagian · editor dan `qmlls6` · tips dan kesalahan umum.

#### Apa yang diperiksa

`qmllint` memeriksa kesahihan sintaks berkas QML dan memperingatkan pola buruk: akses properti tak berkualifikasi, penangan sinyal tanpa sinyal yang sesuai, pernyataan `with`, **masalah yang berkaitan dengan kompilasi QML**, impor tak terpakai, komponen dan properti usang, dan lainnya. Ia butuh informasi tipe dari modul di jalur impor; tambahkan jalur lain dengan `-I`.

#### Menjalankan lewat CMake

Untuk proyek yang memakai `qt_add_qml_module`, target praktis seperti **`all_qmllint`** dibuat otomatis, menjalankan `qmllint` pada seluruh berkas QML sebuah modul atau proyek:

```bash
cmake --build build --target all_qmllint
```

- `--target all_qmllint` = bangun target khusus ini saja, yang tak menghasilkan biner tetapi menjalankan lint pada semua modul proyek.

#### Menyalakan peringatan kompilator (audit G5)

Peringatan tentang kode yang tak dapat dikompilasi oleh kompilator skrip **tidak aktif secara bawaan**. Nyalakan dengan berkas pengaturan `.qmllint.ini` di folder sumber (di folder berkas QML atau induknya), karena `qmllint` mencarinya otomatis:

```ini
[Warnings]
CompilerWarnings=warning
PreferNonVarProperties=warning
UnqualifiedAccess=warning
```

- `[Warnings]` = bagian pengaturan tingkat peringatan.
- `CompilerWarnings=warning` = nyalakan kategori compiler (bawaannya `disable`).
- Tingkat yang sah: `info`, `warning`, `error`, `disable`. Opsi baris perintah menimpa berkas ini; kuncinya senama dengan opsi `--help` (misalnya `--unqualified=warning`). Cek nama opsi persisnya dengan `qmllint --help`.
- `qmllint --write-defaults` membuat berkas pengaturan bawaan sebagai titik awal.

#### Perbaikan otomatis dan pemilihan sebagian

```bash
qmllint --only-explicit-categories --ignore-settings --fix --unqualified=warning HitungSebelum.qml
qmllint --dry-run --fix --unqualified=warning HitungSebelum.qml
```

- `--fix` = terapkan saran perbaikan otomatis (*fixit*) bila ada. `--dry-run` = lihat hasilnya tanpa mengubah berkas.
- `--only-explicit-categories --ignore-settings` = matikan semua kategori lain dan abaikan berkas pengaturan, sehingga hanya kategori yang disebut eksplisit (`--unqualified`) yang diperbaiki. Dokumentasi menyarankan memecah perbaikan menjadi bagian kecil.
- Jalur `qmllint` di Arch tak terverifikasi (audit G7); cari dengan `pacman -Ql qt6-declarative | grep qmllint`, atau pakai target CMake.

#### Menonaktifkan sebagian, dan integrasi

- Per baris: `// qmllint disable unqualified` di akhir baris; per blok: baris `// qmllint disable unqualified` ... `// qmllint enable unqualified`. Selalu sebutkan kategorinya.
- Keluaran mesin: `qmllint --json -` mencetak JSON (berkas, baris, tingkat) untuk hook pra-komit dan CI.
- **Editor:** `qmlls6` (QML Language Server) tersedia di `/usr/bin` paket `qt6-declarative` (terverifikasi) dan memberi lint secara langsung saat mengetik bila editor Anda mendukung LSP. Peringatan di editor dan di `all_qmllint` berasal dari mesin yang sama.
- Keamanan: jalankan `qmllint` di lingkungan terisolasi bila memeriksa kode yang tak tepercaya.

#### Kamus peringatan yang paling sering

| Kategori (kunci `.qmllint.ini`) | Arti | Perbaikan |
| --- | --- | --- |
| `UnqualifiedAccess` | properti diakses tanpa `id` | kualifikasi: `root.a` |
| `MissingType`, `UnresolvedType` | tipe tak ditemukan atau tak diketahui | impor modul yang benar; periksa jalur impor `-I` |
| `ContextProperties` | pemakaian context property | tipe terdaftar, singleton, `required property` |
| `RequiredProperty` | `required property` tak diberi nilai | beri nilai atau sediakan dari model |
| `PreferNonVarProperties` | `property var` yang dapat bertipe spesifik | ganti ke tipe spesifik |
| `CompilerWarnings` | kode tak dapat dikompilasi oleh kompilator skrip | tambahkan tipe, kualifikasi, sederhanakan |
| `Deprecated` | komponen atau properti usang | pakai penggantinya |
| `UnusedImports` | impor tak terpakai (info) | hapus |

*(Format baris peringatan berbeda antar versi; umumnya berbentuk `berkas:baris:kolom: pesan` dengan nama kategori di akhir.)*

#### Tips dan kesalahan umum

- Jadikan nol peringatan sebagai standar proyek; masukkan `all_qmllint` ke CI.
- Perbaiki per kategori, bukan semua sekaligus.
- **Kesalahan:** mengira “tak ada peringatan” berarti terkompilasi penuh. *Solusi:* kategori compiler tak aktif secara bawaan; nyalakan dan ukur (11.5.8).
- **Kesalahan:** menonaktifkan semua peringatan dengan `// qmllint disable` tanpa kategori. *Solusi:* sebutkan kategori.

**Rujukan 11.5.7:** [qmllint](https://doc.qt.io/qt-6/qtqml-tooling-qmllint.html) · [QML Lint Warning and Errors](https://doc.qt.io/qt-6/qmllint-warnings-and-errors.html) · [Linting QML sources (CMake)](https://doc.qt.io/qt-6/qt-add-qml-module.html#linting-qml-sources) · [QML Language Server (qmlls)](https://doc.qt.io/qt-6/qtqml-tooling-qmlls.html)

---

### 11.5.8 (TAMBAHAN) Mengukur hasil kompilasi

*Bagian tambahan dari audit G6: kurikulum belum punya cara melihat seberapa banyak kode yang benar-benar dikompilasi.*

**Mini-daftar isi:** statistik AOT · protokol sebelum dan sesudah · membuktikan manfaat dengan profiler · tips dan kesalahan umum.

#### Statistik kompilasi

Dokumentasi: kompilator skrip mencatat statistik saat mengompilasi QML ke C++: waktu kompilasi, berhasil atau tidak, dan bila gagal, galat penyebabnya, per binding atau fungsi, lalu diringkas per berkas, per modul, dan per proyek. Tampilkan dengan target CMake **`all_aotstats`**:

```bash
cmake --build build --target all_aotstats
```

- Pengumpulan statistik **aktif secara bawaan**; matikan dengan variabel CMake `QT_QML_GENERATE_AOTSTATS` bernilai `OFF` sebelum panggilan pertama `qt_add_qml_module`.
- Hanya tersedia untuk modul yang didaftarkan lewat `qt_add_qml_module`.

#### Protokol sebelum dan sesudah

1. Bangun proyek dengan `HitungSebelum.qml` terdaftar; jalankan `all_qmllint` (dengan `CompilerWarnings=warning`) dan `all_aotstats`; simpan keluarannya.
2. Ganti dengan `HitungSesudah.qml` (11.5.5), bangun ulang, jalankan keduanya lagi.
3. Bandingkan: jumlah peringatan, serta jumlah binding dan fungsi yang berhasil dikompilasi di statistik.
4. Buktikan manfaat di runtime dengan alat 11.4 (QML Profiler: durasi event Binding dan JavaScript pada skenario yang sama; Creating dan Compiling pada awal aplikasi) dan `console.time` untuk fungsi tertentu *\[ukur\]*.

#### Tips dan kesalahan umum

- Statistik menunjukkan *apa yang dapat dikompilasi*, bukan *seberapa cepat aplikasi*; buktikan kecepatan dengan profiler.
- **Kesalahan:** menganggap kompilasi pasti mempercepat bagian yang jadi bottleneck. *Solusi:* profil sebelum dan sesudah.
- **Kesalahan:** mengoptimalkan berkas yang tidak pernah dievaluasi sering. *Solusi:* mulai dari hot path di profil.

**Rujukan 11.5.8:** [Obtaining statistics](https://doc.qt.io/qt-6/qtqml-qml-script-compiler.html#obtaining-statistics-about-the-compilation-of-functions-and-bindings) · [QT\_QML\_GENERATE\_AOTSTATS](https://doc.qt.io/qt-6/cmake-variable-qt-qml-generate-aotstats.html)

---

### Terminologi esensial (Modul 11.5)

| Istilah | Arti |
| --- | --- |
| Bytecode | kode antara ringkas yang dijalankan interpreter atau di-JIT |
| Interpreter, JIT | pelaksana bytecode saat runtime; JIT mengubahnya menjadi kode mesin saat berjalan |
| AOT (*ahead-of-time*) | kompilasi di muka, saat build |
| Unit kompilasi (*compilation unit*) | paket hasil kompilasi satu dokumen: struktur, bytecode, C++ |
| `qmlcachegen`, `qmlsc`, `qmltc` | tiga alat Qt Quick Compiler (11.5.1) |
| Direct Mode, Static Mode | mode tambahan `qmlsc` (komersial) |
| Lookup | pencarian properti atau metode lewat meta-object saat runtime |
| Shadowing (bayangan) | tipe turunan mendefinisikan ulang properti dengan nama yang sama |
| Anotasi tipe | penulisan tipe parameter dan hasil fungsi |
| Type assertion, `as` | menyatakan sebuah nilai bertipe tertentu; gagal berarti `null` |
| Optional chaining `?.`, nullish `??` | akses aman terhadap `null` dan nilai pengganti |
| `required property` | properti yang wajib diberi nilai oleh pembuat objek |
| `pragma ComponentBehavior: Bound` | mengikat komponen pada konteksnya |
| Context property | nama global yang disuntik ke QML dari C++; dihindari |
| Compile-time style selection | memilih style Controls lewat impor eksplisit |
| `qmllint`, `qmlls` | pemeriksa statis QML, dan server bahasanya |
| `all_qmllint`, `all_aotstats` | target CMake: lint seluruh proyek, dan statistik kompilasi |

### Hubungan dengan modul lain

- **Dari Fase 8 dan 10:** `qt_add_qml_module` (8.3), qmllint (8.4), registrasi tipe, context property dan `required property` (10.3, 10.4) adalah bahan baku modul ini.
- **Dari 11.4:** profiler dipakai untuk **membuktikan** manfaat kompilasi (11.5.8); Compiling dan Creating di timeline adalah tempat dampaknya terlihat.
- **Dari 11.1 sampai 11.3:** kompilasi memperpendek fase GUI (binding dan JavaScript) yang mendahului polish dan sync; ia tidak mengubah biaya render.
- **Ke fase berikutnya:** disiplin tipe dan lint ini berlaku untuk semua kode QML berikutnya.

### Latihan 15 menit (protokol yang diperjelas)

Tujuan kurikulum: *memberi anotasi tipe pada tiga fungsi di proyek latihan dan menjalankan `all_qmllint` sebelum dan sesudah.*

1. Di proyek lab (11.1.8), tambahkan `HitungSebelum.qml` dan `HitungSesudah.qml` ke `QML_FILES` pada `qt_add_qml_module`.
2. Buat `.qmllint.ini` di folder sumber dengan `CompilerWarnings=warning`, `PreferNonVarProperties=warning`, dan `UnqualifiedAccess=warning`.
3. Jalankan `cmake --build build --target all_qmllint 2> lint-sebelum.txt` dengan hanya `HitungSebelum.qml` yang dipakai (bila perlu, sementara hapus `HitungSesudah.qml` dari daftar). Simpan hasilnya.
4. Ulangi dengan `HitungSesudah.qml` menggantikannya: `... 2> lint-sesudah.txt`.
5. Bandingkan: `diff lint-sebelum.txt lint-sesudah.txt | less`, lalu hitung peringatan: `grep -c -i warning lint-sebelum.txt lint-sesudah.txt`.
6. Isi tabel (milik mesin Anda):

| Berkas | Jumlah peringatan | Kategori yang muncul |
| --- | --- | --- |
| `HitungSebelum.qml` | *\[ukur\]* | *\[ukur\]* |
| `HitungSesudah.qml` | *\[ukur\]* | *\[ukur\]* |

7. Tulis satu kalimat kesimpulan. Tambahan: jalankan `all_aotstats` untuk keduanya (11.5.8).

### Cek pemahaman, dengan kunci jawaban

1. **Mengapa `qmlsc` tidak tersedia untuk semua pengguna Qt?** *Jawaban:* karena ia bagian dari add-on komersial *Qt Quick Compiler Extensions*. Pengguna open source tetap mendapat `qmlcachegen`, yang sudah mengompilasi binding dan fungsi ke bytecode dan C++ untuk bagian yang dipahami; `qmlsc` menambah Direct Mode dan Static Mode.
2. **Apa beda `qmlcachegen` dan `qmltc`?** *Jawaban:* `qmlcachegen` menghasilkan unit kompilasi yang dipakai mesin secara internal; `qmltc` menghasilkan kelas C++ yang harus dipakai langsung oleh kode Anda (menggantikan `QQmlComponent`), masih Tech Preview.
3. **Sejak versi berapa anotasi tipe ditegakkan, dan bagaimana menonaktifkannya?** *Jawaban:* Qt 6.7; `pragma FunctionSignatureBehavior: Ignored` memulihkan perilaku lama, dengan akibat lebih sedikit kode terkompilasi.
4. **Mengapa delegate yang `Bound` butuh `required property`?** *Jawaban:* komponen terikat konteksnya tidak menerima context property seperti `index` atau `model` secara otomatis.
5. **Apa kelemahan pemilihan style saat runtime bagi kompilator?** *Jawaban:* kompilator tak tahu style mana yang akan dipakai sehingga tak bisa menghasilkan C++ untuk binding pada properti tipe Controls.

### Kesalahan umum (ringkasan modul)

| Kesalahan | Mengapa terjadi | Solusi |
| --- | --- | --- |
| Mengandalkan `qmlsc` tanpa lisensi komersial | mengira hanya `qmlsc` yang menghasilkan C++ | pakai `qmlcachegen` dan aturan 11.5.5 sampai 11.5.7 |
| Fungsi tanpa anotasi tipe | kebiasaan JavaScript dinamis | beri tipe parameter dan hasil |
| Akses tanpa kualifikasi | meniru gaya lama | kualifikasi lewat `id`; `qmllint --fix` |
| Mengaktifkan `qmltc` tanpa mengubah kode C++ | mengira otomatis | pakai kelas hasil, atau jangan aktifkan |
| Menilai kompilasi dengan `qml6` | `qml6` menjalankan berkas mentah | ukur di proyek CMake |
| Menganggap tanpa peringatan = terkompilasi penuh | kategori compiler mati secara bawaan | nyalakan `CompilerWarnings` dan lihat `all_aotstats` |

### Referensi (Modul 11.5)

- [Qt Quick Compiler](https://doc.qt.io/qt-6/qtqml-qtquick-compiler-tech.html) · [QML script compiler](https://doc.qt.io/qt-6/qtqml-qml-script-compiler.html) · [QML type compiler](https://doc.qt.io/qt-6/qtqml-qml-type-compiler.html) · [qmlcachegen](https://doc.qt.io/qt-6/qtqml-tool-qmlcachegen.html)
- [qmllint](https://doc.qt.io/qt-6/qtqml-tooling-qmllint.html) · [QML Lint Warning and Errors](https://doc.qt.io/qt-6/qmllint-warnings-and-errors.html) · [QML Language Server](https://doc.qt.io/qt-6/qtqml-tooling-qmlls.html)
- [Structure of a QML Document](https://doc.qt.io/qt-6/qtqml-documents-structure.html) · [Styling Qt Quick Controls](https://doc.qt.io/qt-6/qtquickcontrols-styles.html) · [qt\_add\_qml\_module](https://doc.qt.io/qt-6/qt-add-qml-module.html)
- [QT\_QML\_GENERATE\_AOTSTATS](https://doc.qt.io/qt-6/cmake-variable-qt-qml-generate-aotstats.html)

---

## Penutup Fase 11 dan usulan pembaruan README

Lima modul Fase 11 membentuk satu rantai: **11.1** menjelaskan apa yang terjadi pada tiap frame; **11.2** dengan apa ia digambar; **11.3** bagaimana tiap piksel dihitung; **11.4** bagaimana membuktikan dan memperbaiki masalah dengan data; **11.5** bagaimana memberi kompilator informasi agar kerja GUI lebih ringan sejak build.

#### Sepuluh aturan Fase 11

1. Ukur dulu, baru ubah; satu perubahan, satu pengukuran.
2. Anggaran frame = 1000 dibagi Hz; lonjakan lebih penting daripada rata-rata.
3. Item adalah model di thread GUI; node adalah data gambar di thread render; keduanya bertemu hanya saat sync.
4. Batching: opak lebih baik daripada translusen; clip hanya di kontainer, tak pernah di delegate.
5. Layer, shader, dan efek adalah pass tambahan: pakai dengan alasan dan hitung ongkosnya.
6. Animator berguna hanya pada loop `threaded`, dan nilai QML-nya baru berubah di akhir.
7. Backend dan driver adalah variabel eksperimen; triase: ganti backend, lalu rasterizer software.
8. Shader Qt 6: GLSL gaya Vulkan, `qsb --qt6` (plus `-b` untuk vertex), warna premultiplied.
9. Profil dengan build profil terpisah; QML Profiler tak melihat C++.
10. Beri tipe: anotasi, `required property`, akses berkualifikasi, `Bound`; periksa dengan `qmllint` dan `all_aotstats`.

#### Usulan pembaruan README (ringkasan seluruh audit)

| Modul | Perubahan yang diusulkan |
| --- | --- |
| Semua | `qml` menjadi `qml6`, `qsb` menjadi `qsb6` (cek simlink), `qmlprofiler` pakai jalur penuh bila perlu |
| 11.1 | tukar urutan 11.1.3 (Polish dan sync) dan 11.1.4 (Render loop); 11.1.5 diperluas menjadi Visualisasi dan pengukuran; tambah 11.1.7 (Animator) dan 11.1.8 (opsional, `updatePaintNode`) |
| 11.2 | pecah 11.2.4 menjadi adaptasi Software dan rasterizer software; tambah 11.2.6 (fallback) |
| 11.3 | ganti kesalahan umum “urutan uniform” dengan aturan nama, std140, dan blok identik; tambah catatan `--qt6`, `-b`, premultiplied alpha; tambah 11.3.7 (debug shader) |
| 11.4 | tambah rujukan profiling dan debugging; tambah 11.4.7 (profil native C++) |
| 11.5 | koreksi tabel alat (qmlcachegen juga menghasilkan C++; qmltc Tech Preview); tambah 11.5.8 (statistik AOT) |

### Penutup

Satu fase, lima lensa: frame, perangkat, piksel, data, dan tipe. Anda kini bisa melihat ke dalam mesin yang menggambar aplikasi Anda. Teruslah mengukur, teruslah belajar, dan terus berevolusi.
> - **[⬆️ Ke Atas](#)**
> - **[➡️ Selanjutnya][selanjutnya]**
> - **[⬅️ Sebelumnya][sebelumnya]**
> - **[📚 Kurikulum][kurikulum]**
> - **[🏠 Home][domain]**

[domain]: ../../../../../../README.md
[kurikulum]: ../qml.md
[sebelumnya]: ../bagian-11/README.md
[selanjutnya]: ../bagian-13/README.md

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

