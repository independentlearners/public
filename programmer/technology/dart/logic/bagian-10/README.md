# Membangun Logika Dart — Fase 10: Capstone & Penguasaan

*Tempat semua sumbu bertemu: kebenaran, keamanan, ketahanan, kecepatan, efisiensi, dan keterawatan, dalam satu proyek yang kamu buktikan dan pertahankan.*

| Atribut | Keterangan |
| --- | --- |
| Level | Expert |
| Estimasi waktu | 6–7 minggu, ±65 jam (kurikulum: ≈ 60 jam). Proyek 2 dan 5 paling realistis dalam anggaran itu; Proyek 1, 3, dan 4 membutuhkan materi yang belum ada (lihat audit) |
| Prasyarat | Fase 9 selesai (daftar periksa kelulusan terpenuhi, sembilan latihan di-commit). **Catatan:** prasyarat kurikulum belum lengkap: Fase *Keamanan, Isolasi & Anonimitas* belum dibuat, dan kecukupan Modul 2.2–2.3 belum diaudit |
| Alat esensial | Dart SDK stabil (per 20 November 2026: 3.14), seluruh alat Fase 8 dan 9 (`test`, `kiri_check`, `fake_async`, `clock`, `lints`, `just`), `dart compile exe` untuk benchmark AOT, `ProcessInfo.maxRss` untuk memori puncak |
| Batas versi fitur | dot shorthands: ≥ 3.10 · primary constructors: ≥ 3.13 · makro: dibatalkan |
| Komunitas | Lampiran D |
| Sertifikasi | Lampiran E: tak ada sertifikasi resmi yang saya verifikasi; portofolio terbukti lebih bernilai |

**Hasil pembelajaran Fase 10 — setelah fase ini kamu mampu:**

- memilih proyek capstone berdasarkan kesiapan materi, bukan selera, dan menuliskan alasannya;
- menulis spesifikasi dengan kriteria penerimaan dan model tipe yang menutup keadaan ilegal;
- menyusun bukti untuk keenam sumbu dalam bentuk artefak yang dapat diperiksa mesin (rubrik sebagai kode);
- mengukur kinerja AOT (min, median, p95) dan memori puncak, dan memutuskan optimasi mana yang diterima atau ditolak dengan kriteria yang tertulis;
- menulis model ancaman satu halaman dan Catatan Keputusan Desain yang jujur tentang sumbu yang dikorbankan;
- menjelaskan dan mempertahankan karyamu secara lisan kepada dua jenis pendengar, dan tahu modul mana yang diulang bila macet.

<details>
  <summary>📃 Daftar Isi</summary>

## Daftar Isi Fase 10

- **0. Audit Kurikulum, Penomoran, dan Kesiapan Prasyarat**
- **10.1 Dari Spesifikasi ke Keputusan: Metodologi, Templat, dan Rubrik yang Dapat Diperiksa Mesin** *(TAMBAHAN)*
- **10.2 Proyek Rujukan Lengkap: KV Store dengan WAL** *(TAMBAHAN)*
- **10.3 Cetak Biru Proyek 1, 3, 4, dan 5** *(TAMBAHAN)*
- **10.4 Mengukur dan Melaporkan: Harness Benchmark AOT dan Keputusan Optimasi** *(TAMBAHAN)*
- **10.5 Evaluasi Diri Akhir dan Jalur Kembali** *(TAMBAHAN)*
- **Lampiran A–G (diaudit dan dilengkapi), Ringkasan Kurikulum, dan Referensi Induk**

---

</details>

## 0. Audit Kurikulum, Penomoran, dan Kesiapan Prasyarat

**Sifat fase ini.** Kurikulum tidak memberi modul untuk Fase 10, hanya lima pilihan proyek, rubrik, dan tujuh lampiran. Struktur 10.1–10.5 di sini seluruhnya **TAMBAHAN** dari materi: metodologi, satu proyek rujukan yang dikerjakan lengkap, cetak biru untuk empat proyek lainnya, harness pengukuran, dan protokol evaluasi diri.

**Peta penomoran kurikulum ↔ materi.** Lampiran B kurikulum merujuk fase menurut *nomor kurikulum*, yang tak sejajar dengan nomor materi. Tabel ini dipakai untuk menerjemahkannya:

| Topik | Nomor di kurikulum | Nomor di materi | Status |
| --- | --- | --- | --- |
| Fondasi, kendali aliran, pemodelan data, logika di fungsi dan class | Fase 1–4 | Fase 1–4 | perkiraan berdasar judul; isi belum diaudit |
| Penanganan kegagalan dan ketahanan dasar | bagian Fase 3 dan 9.2 | Fase 5 | terverifikasi (judul) |
| Kinerja dan efisiensi | Fase 6 | Fase 6 | terverifikasi (judul) |
| Asinkron dan konkurensi | Fase 5 | Fase 7 | terverifikasi |
| Kualitas dan verifikasi | Fase 8 | Fase 8 | terverifikasi |
| Arsitektur, ketahanan, interoperabilitas | Fase 9 | Fase 9 | terverifikasi |
| **Keamanan, isolasi, anonimitas** | **Fase 7** | **belum dibuat** | prasyarat untuk Proyek 4 dan rubrik Keamanan |
| Rekursi, DP, graf, pencarian, penjadwalan | Modul 2.2–2.3 | belum dipastikan | prasyarat untuk Proyek 1 dan 3 |

**Peta kesiapan proyek** (berdasarkan materi Fase 1–9 yang sudah ada):

| Proyek | Yang sudah tercakup | Yang belum tercakup | Penilaian |
| --- | --- | --- | --- |
| 1. Interpreter mini | sealed dan pola, galat sebagai tipe, benchmark | rekursi dan parser (2.2, belum dipastikan); batas kedalaman dan ukuran (Keamanan) | **sebagian**; rubrik Keamanan sulit |
| 2. KV store dengan WAL | invarian, imutabilitas, I/O dan stream, ketahanan, konkurensi, tes properti dan crash, benchmark | hanya hardening keamanan lanjutan | **siap**: dikerjakan lengkap di 10.2 |
| 3. Penjadwal berbasis graf | isolate, balapan, pola ketahanan, pembatalan | graf, urut topologis, penjadwalan (2.3, belum dipastikan) | **sebagian** |
| 4. Brankas rahasia CLI | arsitektur, tes, konfigurasi | KDF, AEAD, waktu-konstan, sandbox `bwrap`, rantai pasok (Keamanan) | **belum siap**: butuh Fase Keamanan |
| 5. TUI Game of Life atau Snake | mesin keadaan, alokasi, determinisme, tes | I/O terminal mentah (blueprint 10.3 menutupnya) | **siap dengan blueprint** |

**Temuan audit pada teks kurikulum Fase 10.**

1. **Prasyarat belum lengkap.** Rubrik Keamanan (model ancaman, validasi di batas, dependensi diaudit) dan Proyek 4 menuntut materi yang belum dibuat. Rekomendasi: kerjakan **Proyek 2** (paling siap) atau Proyek 5; tunda Proyek 4 sampai Fase Keamanan selesai. Memilih proyek di luar kesiapan adalah risiko yang harus dicatat di Catatan Keputusan Desain.
2. **Lampiran B memakai penomoran kurikulum.** “Server: Fase 5, 7, 9” dan seterusnya salah dibaca bila diikuti dengan nomor materi (Fase 7 materi adalah Asinkron). Peta di atas dan Lampiran B yang dikoreksi menyelesaikannya.
3. **Lampiran G sudah usang.** Kurikulum (10 November 2026) menyebut Dart 3.13.7 dan “saat Dart 3.14 rilis stabil”; Dart 3.14 dirilis 11 November 2026 (terverifikasi). Materi memakai 3.14.
4. **Butir rubrik “tidak ada `dynamic` atau `!` di domain” tak dapat dipenuhi lint saja.** `strict-*` dan `avoid_dynamic_calls` menangani `dynamic`, tetapi tak ada lint untuk operator `!`. Disediakan `tool/cek_rubrik.dart` yang memindai pola, dengan keterbatasan yang dinyatakan jujur (10.1).
5. **Rantai pasok: dua paket yang disarankan bermasalah pemeliharaan.** `dart_console` (Proyek 5): terdapat fork sementara `dart_console_plus` yang menyatakan perbaikan terminal native belum ada di rilis upstream. `cryptography` (Proyek 4): halaman pustaka turunan `cryptography_plus` menyatakan repositori dipindahkan karena kurangnya pemeliharaan. Ini contoh langsung dari butir rubrik “dependensi diaudit”: periksa pemeliharaan sebelum bergantung. (Keduanya terverifikasi lewat halaman pub.dev pada sesi ini.)
6. **Proyek 5 tak wajib memakai `dart_console`.** `dart:io` sudah menyediakan mode mentah (`stdin.echoMode`, `stdin.lineMode`) dan ukuran terminal; blueprint 10.3 memakainya tanpa dependensi tambahan, sejalan dengan prinsip mengurangi permukaan rantai pasok.
7. **“Satu optimasi diterima dan satu ditolak” tanpa kriteria.** Ditambahkan kriteria keputusan tertulis di 10.4 (ambang efek, stabilitas antar-ulangan, biaya keterawatan).
8. **“Evaluasi diri 10 menit” tanpa rubrik.** Ditambahkan protokol dan skor di 10.5, termasuk jalur kembali ke modul.
9. **Estimasi 60 jam optimistis.** Untuk proyek yang menuntut seluruh sumbu dan materi yang belum ada (Proyek 1, 3, 4), anggaran ini tak realistis; estimasi disesuaikan menjadi ±65 jam hanya untuk proyek yang siap.
10. **Tautan lampiran tidak diverifikasi ulang.** Tautan interop Java dan Objective-C, `dart.dev/server`, serialisasi JSON, spesifikasi bahasa, dan Chat.md diambil dari kurikulum; ditandai tanpa ✔ di Lampiran dan Referensi Induk.

**Fakta yang diverifikasi saat penyusunan (20 November 2026).** (a) Dart 3.14 dirilis 11 November 2026; primary constructors stabil di 3.13; dot shorthands aktif sejak 3.10. (b) Sertifikasi “Certified Dart Professional” dari Vskills ada, berbayar, daring; silabus yang tampak berpusat pada Flutter dan aplikasi chat berbasis Firestore, bukan kualitas logika. (c) `dart_console_plus` adalah fork sementara dari `dart_console` dengan perbaikan terminal native. (d) `cryptography` (seri 2.x, Dart murni dan Web Crypto di peramban) memiliki fork `cryptography_plus` karena kurangnya pemeliharaan; `cipherbird_dart` adalah pustaka baru berbasis FFI (Argon2id, XChaCha20-Poly1305, AEAD berkomitmen kunci).

**Ditunda secara sadar:** pengerjaan penuh Proyek 1, 3, dan 4 (menunggu materi prasyarat); keamanan lanjutan untuk Proyek 2 (menunggu Fase Keamanan).

**Cara memakai dokumen ini:** pilih proyek di 10.1, kerjakan, lalu jalankan rubrik dan evaluasi diri. **Status verifikasi kode (25 November 2026):** kode di 10.1 (skrip rubrik), 10.2, 10.3, dan 10.4 sudah dikompilasi dan dijalankan oleh penyusun dengan Dart 3.14.1 di Linux x64. `dart analyze` bersih di bawah tiga mode strict, dan seluruh tes lulus (10.2: 14 tes; 10.3: tes domain keempat proyek; 10.4: 25 tes), dengan uji mutasi pada beberapa bagian. Tes dijalankan dengan *shim* kecil pengganti `package:test`, `package:fake_async`, dan `package:clock` karena `pub.dev` tak dapat dijangkau dari lingkungan penyusun. Verifikasi itu menemukan masalah nyata yang kini sudah diperbaiki di teks (di antaranya bug posisi berkas T1 yang terkonfirmasi di 10.2, dan nilai balik `main` yang diabaikan Dart di 10.3 dan 10.4). **Hanya dianalisis atau diperiksa tipenya, belum dijalankan:** adaptor terminal interaktif Proyek 5 (`bin/hidup.dart`), dan Proyek 4 di luar kerangkanya (pustaka kriptografi belum ada). Belum diuji di Windows dan macOS. Tetap jalankan `dart analyze` dan `dart test` di mesinmu, dan catat setiap selisih.

---

## 10.1 Dari Spesifikasi ke Keputusan: Metodologi, Templat, dan Rubrik yang Dapat Diperiksa Mesin (TAMBAHAN)

*Motivasi: proyek akhir bukan ujian menghafal; ia tempat kamu membuktikan bahwa setiap klaimmu punya bukti.*

> **Mengapa ditambahkan.** Kurikulum hanya memberi lima pilihan proyek dan sebuah rubrik. Tanpa metodologi, pembelajar cenderung langsung menulis kode dan mengisi bukti belakangan, yaitu justru kebiasaan yang Fase 1–9 coba hapus. Modul ini menyediakan urutan kerja, templat dokumen, dan skrip yang memeriksa *keberadaan* bukti sebelum manusia menilai *mutunya*.

**Struktur pembelajaran (mini daftar isi):** (1) memilih proyek berdasarkan kesiapan · (2) spesifikasi tertulis dan kriteria penerimaan · (3) model tipe yang menutup keadaan ilegal · (4) enam sumbu dan artefak buktinya · (5) rubrik sebagai kode: `tool/cek_rubrik.dart` · (6) model ancaman satu halaman · (7) Catatan Keputusan Desain · (8) tata letak repositori dan `just cek` · (9) jadwal enam minggu.

**Isi modul:** A Deskripsi · B Konsep & filosofi · C Sintaks & contoh · D Opsi lain · E Terminologi · F Diagram · G Hubungan modul · H Tips · I Kesalahan umum · J Referensi

### A. Deskripsi Konkret & Peran dalam Kurikulum

Modul ini mengajarkan cara mengerjakan sebuah capstone dari awal sampai pertahanan: memilih proyek yang sesuai kesiapan, menulis spesifikasi dengan kriteria penerimaan yang dapat diuji, memodelkan domain, mengumpulkan bukti untuk keenam sumbu, menulis model ancaman satu halaman dan Catatan Keputusan Desain, serta menjalankan rubrik sebagai skrip. Perannya: 10.2 dan 10.3 memberi isi proyek; modul ini memberi kerangka kerja yang sama untuk kelimanya.

### B. Konsep Kunci & Filosofi Mendalam

- **Capstone adalah integrasi, bukan fitur.** Fitur hanyalah kendaraan; yang dinilai adalah keputusan dan buktinya. Proyek kecil yang dibuktikan lengkap lebih bernilai daripada proyek besar yang klaimnya tak berbukti.
- **Enam sumbu.** *Kebenaran* (sesuai spesifikasi), *keamanan* (tahan penyalahgunaan), *ketahanan* (pulih dari kegagalan), *kecepatan* (waktu), *efisiensi* (memori, CPU, disk), dan *keterawatan* (mudah dipahami dan diubah). Tak mungkin memaksimalkan semuanya; setiap proyek wajib menyebut sumbu mana yang dikorbankan, seberapa jauh, dan mengapa.
- **Spesifikasi lebih dulu.** Tulis masalah, **non-tujuan** (yang sengaja tidak dikerjakan), istilah, invarian, batas (ukuran maksimum, rentang), kegagalan yang dijanjikan (galat dan kode keluar), dan **kriteria penerimaan** yang dapat diuji. Spesifikasi yang tak dapat diuji bukan spesifikasi.
- **Model tipe menutup keadaan ilegal.** Gunakan `sealed`, record, dan *extension type* sehingga keadaan tak valid tak dapat dibuat; parse masukan di tepi menjadi tipe yang valid (Fase 3 dan 9.1) dan setelahnya domain tak lagi memeriksa.
- **Rubrik sebagai kode.** Butir yang dapat diperiksa mesin (adanya artefak, pola terlarang, ambang) diperiksa mesin; yang tak dapat (mutu penalaran) dinilai manusia lewat review dan evaluasi lisan. Mesin menjaga *keberadaan* bukti, manusia menilai *mutunya*. Hati-hati dengan hukum Goodhart: ukuran yang dijadikan target berhenti menjadi ukuran yang baik.
- **Model ancaman satu halaman.** Daftar aset yang dilindungi, aktor beserta kemampuannya, batas kepercayaan, ancaman per kategori (STRIDE: *spoofing*, *tampering*, *repudiation*, *information disclosure*, *denial of service*, *elevation of privilege*), mitigasi dengan bukti, dan risiko residual. Batas satu halaman memaksa prioritas.
- **Catatan Keputusan Desain bukan pembelaan.** Ia mencatat keputusan, alasan, bukti, dan *kapan keputusan itu perlu ditinjau ulang*. Mengaku “kecepatan dikorbankan sebagian demi ketahanan” dengan angka lebih berharga daripada klaim bahwa tak ada yang dikorbankan.
- **Keterulangan.** Seed dicatat, versi SDK dan flag dicantumkan, satu perintah (`just cek`) menjalankan semua bukti, dan angka tanpa konfigurasi tak dihitung.
- **Jadwal berlapis.** Minggu 1: spesifikasi, tipe, kerangka, dan tes pertama. Minggu 2–3: inti dan properti. Minggu 4: ketahanan dan keamanan. Minggu 5: pengukuran dan optimasi. Minggu 6: dokumen, rubrik, evaluasi diri, dan review.
- **Dampak desain.** Menulis bukti di akhir: celah ditemukan terlambat dan mahal. Tanpa non-tujuan: ruang lingkup merayap. Rubrik yang hanya dinilai manual: butir yang membosankan dilewati. Rubrik yang hanya dinilai mesin: mutu diabaikan demi centang.

### C. Sintaks Dasar & Contoh Inti Implementasi

**Contoh 1 — templat spesifikasi (`docs/SPEC.md`).**

```markdown
# SPEC: <nama proyek>

## Masalah dan non-tujuan
- Masalah: <satu paragraf: siapa butuh apa, dan mengapa>
- Non-tujuan (sengaja TIDAK dikerjakan): <daftar>

## Istilah
<definisi singkat istilah domain>

## Invarian
1. <sifat yang selalu benar, misalnya "jumlah entri tak pernah melebihi kapasitas">

## Batas
| Hal | Batas | Alasan |
| --- | --- | --- |
| Ukuran kunci maksimum | 1 KiB | mencegah penyalahgunaan memori |

## Kegagalan yang dijanjikan
| Kondisi | Galat atau kode keluar | Pesan untuk pengguna |
| --- | --- | --- |
| Berkas data korup | KvKorup, kode 65 | "data rusak pada offset N" |

## Kriteria penerimaan
| # | Diberikan | Ketika | Maka | Bukti (tes) |
| --- | --- | --- | --- | --- |
| 1 | store kosong | put("a", "1") lalu buka ulang | get("a") menghasilkan "1" | test/pemulihan_test.dart |
```

**Contoh 2 — templat model ancaman satu halaman (`docs/ANCAMAN.md`).**

```markdown
# Model Ancaman (satu halaman)

## Aset
<apa yang dilindungi: integritas data, kerahasiaan, ketersediaan>

## Aktor dan kemampuan
<pengguna sah, pengguna jahat lokal, proses lain di mesin, berkas rusak karena perangkat keras>

## Batas kepercayaan
<tempat data masuk dari luar: argumen CLI, berkas, jaringan, lingkungan>

## Ancaman (STRIDE ringkas)
| Kategori | Ancaman | Mitigasi | Bukti | Risiko residual |
| --- | --- | --- | --- | --- |
| Tampering | berkas WAL diubah | CRC mendeteksi rusak tak sengaja | test/korupsi_test.dart | modifikasi disengaja tak terdeteksi (CRC bukan MAC) |
| Denial of service | panjang rekaman raksasa memaksa alokasi besar | batas 64 MiB per rekaman | test/fuzz_dekoder_test.dart | - |
| Information disclosure | rahasia masuk log | log tak memuat nilai | tinjauan + tes redaksi | - |

## Di luar cakupan
<hal yang sengaja tidak dilindungi, beserta alasannya>
```

**Contoh 3 — templat Catatan Keputusan Desain (`docs/KEPUTUSAN.md`).**

```markdown
# Catatan Keputusan Desain

## Ringkasan
<tiga kalimat: apa yang dibangun dan sumbu mana yang paling dikorbankan>

## Tabel sumbu
| Sumbu | Status | Keputusan | Alasan | Bukti |
| --- | --- | --- | --- | --- |
| Kebenaran | dipertahankan | model tipe + properti + uji crash | inti proyek | test/ |
| Ketahanan | dipertahankan | WAL + CRC + pemulihan ekor | tak boleh kehilangan data terkonfirmasi | test/pemulihan_test.dart |
| Kecepatan | **dikorbankan sebagian** | flush per tulis | durabilitas lebih penting daripada throughput | docs/BENCHMARK.md |
| Efisiensi | **dikorbankan sebagian** | seluruh indeks di memori | kesederhanaan | docs/BENCHMARK.md (RSS) |
| Keterawatan | dipertahankan | paket berlapis, API publik minimal | tim lain akan memakai | tool/cek_arsitektur.dart |
| Keamanan | dipertahankan sebagian | batas ukuran, kunci berkas | lihat ANCAMAN.md | docs/ANCAMAN.md |

## Keputusan utama
### K1: Ekor WAL yang rusak dipotong, bukan ditolak
- Konteks: crash di tengah tulis meninggalkan rekaman setengah.
- Keputusan: pada pembukaan, berhenti di rekaman rusak pertama dan potong sisanya.
- Konsekuensi: (+) pemulihan otomatis; (-) korupsi di tengah log menghilangkan semua rekaman setelahnya.
- Alternatif ditolak: gagal-keras (ketersediaan buruk); pindai rekaman berikutnya (ambigu).
- Ditinjau ulang bila: ada kebutuhan replikasi atau verifikasi per rekaman yang lebih kuat.

## Optimasi: diterima dan ditolak
<ringkas dari docs/BENCHMARK.md dengan kriteria yang dipakai>
```

- **Spesifikasi:** bagian *Non-tujuan* adalah yang paling sering dilewati dan paling berguna: ia menjawab “mengapa tidak ada fitur X” sebelum ditanyakan. *Kriteria penerimaan* berbentuk tabel Diberikan-Ketika-Maka dengan kolom **Bukti** yang menunjuk berkas tes; baris tanpa bukti adalah janji kosong.
- **Model ancaman:** tabel dengan kolom *Risiko residual* memaksa kejujuran: setiap mitigasi punya batas. Satu halaman berarti memilih ancaman yang paling mungkin dan paling merusak, bukan menyalin daftar generik.
- **Catatan Keputusan Desain:** tabel sumbu memuat **status** (dipertahankan, dikorbankan sebagian, dikorbankan) dengan kolom bukti; setiap keputusan utama memuat konteks, konsekuensi (keduanya, positif dan negatif), alternatif yang ditolak, dan *kondisi tinjau ulang*.
- Ketiganya adalah dokumen hidup: ubah bersama kode, dan setiap perubahan perilaku yang menyentuh klaim harus tercermin di sini.

**Contoh 4 — jurnal galat dan tata letak repositori.**

```markdown
# docs/JURNAL_GALAT.md
| Tanggal | Gejala | Akar masalah | Pelajaran | Tes regresi |
| --- | --- | --- | --- | --- |
| 2026-12-03 | get setelah buka ulang mengembalikan nilai lama | checkpoint memangkas WAL sebelum rename snapshot | urutan: tulis, flush, rename, baru pangkas | test/checkpoint_crash_test.dart |
```

```text
proyek/
├─ pubspec.yaml  pubspec.lock  analysis_options.yaml  dart_test.yaml  justfile
├─ lib/
│  ├─ domain/        (murni: tipe, aturan, tanpa dart:io)
│  └─ infra/         (berkas, jam, log)
├─ bin/              (composition root)
├─ test/             (tabel, properti, model, crash, kontrak)
├─ tool/             (bench.dart, cek_arsitektur.dart, cek_rubrik.dart)
├─ docs/             (SPEC.md, ANCAMAN.md, KEPUTUSAN.md, BENCHMARK.md, JURNAL_GALAT.md)
└─ README.md         (cara jalan, keputusan penting, hasil ukur)
```

- Jurnal galat mencatat *akar masalah* dan *tes regresi*, bukan hanya gejala; baris tanpa tes regresi belum selesai.
- `lib/domain` dan `lib/infra` dalam satu paket cukup untuk capstone satu orang; bila ingin latihan 9.1 penuh, pecah menjadi workspace seperti 9.4.
- `pubspec.lock` **di-commit** untuk aplikasi agar rantai pasok terkunci (Fase Keamanan akan memperdalam).

**Contoh 5 — rubrik sebagai kode: `tool/cek_rubrik.dart`.**

```dart
// tool/cek_rubrik.dart
import 'dart:io';

class Butir {
  const Butir(this.sumbu, this.nama, this.lulus, [this.catatan = '']);
  final String sumbu;
  final String nama;
  final bool lulus;
  final String catatan;
}

String? _baca(String jalur) {
  final f = File(jalur);
  return f.existsSync() ? f.readAsStringSync() : null;
}

Iterable<File> _berkasDart(String dir) {
  final d = Directory(dir);
  if (!d.existsSync()) return const [];
  return d.listSync(recursive: true).whereType<File>().where((f) => f.path.endsWith('.dart'));
}

bool _memuat(String? isi, List<String> kata) => isi != null && kata.every(isi.contains);

bool _terkomit(String akar, String berkas) {
  try {
    return Process.runSync('git', ['-C', akar, 'ls-files', '--error-unmatch', berkas]).exitCode == 0;
  } on ProcessException {
    return false; // git tak ada: tak dapat memastikan
  }
}

/// Membuang literal string, komentar baris, dan operator `is!` secara kasar agar pemindaian tak salah mengira.
String _kodeSaja(String baris) {
  final tanpaString = baris
      .replaceAll(RegExp(r"'(?:[^'\\]|\\.)*'"), "''")
      .replaceAll(RegExp(r'"(?:[^"\\]|\\.)*"'), '""')
      .replaceAll('is!', 'is_');
  return tanpaString.split('//').first;
}

void main(List<String> args) {
  final akar = args.isNotEmpty ? args.first : '.';
  final butir = <Butir>[];
  void tambah(String sumbu, String nama, bool lulus, [String catatan = '']) =>
      butir.add(Butir(sumbu, nama, lulus, catatan));

  // KEBENARAN
  final spek = _baca('$akar/docs/SPEC.md');
  tambah('kebenaran', 'SPEC.md memuat non-tujuan dan kriteria penerimaan',
      _memuat(spek, ['Non-tujuan', 'Kriteria penerimaan']));

  var properti = 0;
  for (final f in _berkasDart('$akar/test')) {
    properti += RegExp(r'\b(?:property|properti|propertiAsinkron)\(')
        .allMatches(f.readAsStringSync())
        .length;
  }
  tambah('kebenaran', 'minimal tiga properti', properti >= 3, 'ditemukan $properti');

  final polaBang = RegExp(r'[\w\)\]]!(?!=)');
  final polaDynamic = RegExp(r'\bdynamic\b');
  var dyn = 0, bang = 0;
  for (final f in _berkasDart('$akar/lib/domain')) {
    for (final baris in f.readAsLinesSync()) {
      final kode = _kodeSaja(baris);
      dyn += polaDynamic.allMatches(kode).length;
      bang += polaBang.allMatches(kode).length;
    }
  }
  tambah('kebenaran', 'tanpa dynamic atau ! di lib/domain', dyn == 0 && bang == 0,
      'dynamic=$dyn, !=$bang (pemindaian pola, kasar)');

  // KEAMANAN
  final ancaman = _baca('$akar/docs/ANCAMAN.md');
  tambah('keamanan', 'ANCAMAN.md lengkap',
      _memuat(ancaman, ['Aset', 'Batas kepercayaan', 'Ancaman', 'Risiko residual']));
  tambah('keamanan', 'pubspec.lock ada dan ter-commit', _terkomit(akar, 'pubspec.lock'));

  // KETAHANAN
  tambah('ketahanan', 'SPEC.md memuat kegagalan yang dijanjikan', _memuat(spek, ['Kegagalan yang dijanjikan']));
  var tesPemulihan = 0;
  for (final f in _berkasDart('$akar/test')) {
    final isi = f.readAsStringSync().toLowerCase();
    if (isi.contains('pemulihan') || isi.contains('crash') || isi.contains('korup')) tesPemulihan++;
  }
  tambah('ketahanan', 'ada tes pemulihan atau kegagalan', tesPemulihan > 0, 'berkas tes: $tesPemulihan');

  // KECEPATAN DAN EFISIENSI
  final bench = _baca('$akar/docs/BENCHMARK.md');
  tambah('kecepatan', 'BENCHMARK.md memuat median, p95, dan RSS', _memuat(bench, ['median', 'p95', 'RSS']));
  tambah('kecepatan', 'ada satu optimasi Diterima dan satu Ditolak', _memuat(bench, ['Diterima', 'Ditolak']));

  // KETERAWATAN
  final opsi = _baca('$akar/analysis_options.yaml');
  tambah('keterawatan', 'analysis_options memuat tiga mode strict',
      _memuat(opsi, ['strict-casts', 'strict-inference', 'strict-raw-types']));
  tambah('keterawatan', 'KEPUTUSAN.md memuat tabel sumbu dan kondisi tinjau ulang',
      _memuat(_baca('$akar/docs/KEPUTUSAN.md'), ['Tabel sumbu', 'Ditinjau ulang']));
  tambah('keterawatan', 'README memuat cara menjalankan dan keputusan',
      _memuat(_baca('$akar/README.md'), ['just cek', 'Keputusan']));

  // KEBIASAAN BELAJAR
  final jurnal = _baca('$akar/docs/JURNAL_GALAT.md');
  final entri = jurnal == null
      ? 0
      : RegExp(r'^\| \d{4}-\d{2}-\d{2} ', multiLine: true).allMatches(jurnal).length;
  tambah('kebiasaan', 'jurnal galat berisi minimal 5 entri bertanggal', entri >= 5, 'entri: $entri');

  var gagal = 0;
  for (final b in butir) {
    if (!b.lulus) gagal++;
    final tanda = b.lulus ? 'LULUS' : 'GAGAL';
    final catatan = b.catatan.isEmpty ? '' : '  [${b.catatan}]';
    stdout.writeln('$tanda  ${b.sumbu.padRight(12)} ${b.nama}$catatan');
  }
  stdout.writeln('\n${butir.length - gagal}/${butir.length} butir lulus');
  stdout.writeln('Catatan: ini memeriksa KEBERADAAN bukti, bukan mutunya; mutu dinilai di review dan evaluasi diri (10.5).');
  if (gagal > 0) exit(1);
}
```

```text
# Bentuk keluaran (contoh; angka dan butir bergantung proyekmu)
LULUS  kebenaran    SPEC.md memuat non-tujuan dan kriteria penerimaan
LULUS  kebenaran    minimal tiga properti  [ditemukan 5]
GAGAL  kebenaran    tanpa dynamic atau ! di lib/domain  [dynamic=0, !=2 (pemindaian pola, kasar)]
...
12/14 butir lulus
```

- `Butir` adalah satu baris rubrik: sumbu, nama, lulus atau gagal, dan catatan. `tambah(...)` adalah fungsi lokal yang mengumpulkan butir sehingga setiap pemeriksaan hanya satu baris.
- `_memuat(isi, kata)` memeriksa berkas ada *dan* memuat setiap kata kunci; ia memeriksa *keberadaan struktur dokumen* (judul bagian), bukan kualitas isinya.
- `_kodeSaja` membuang literal string, komentar baris, dan operator `is!` sebelum memindai, supaya `'halo!'` atau `x is! Y` tak dihitung sebagai operator `!`. Meski begitu, pemindaian pola tetaplah kasar: pola `[\w\)\]]!(?!=)` bisa meleset pada kode yang tak lazim. Karena itu catatan butir menyatakan “kasar”, dan hasil gagal harus diperiksa manusia sebelum dipercaya, begitu pula hasil lulus pada kode yang rumit.
- `_terkomit` memanggil `git ls-files --error-unmatch pubspec.lock`: berhasil bila berkas dilacak git. Tanpa git, ia mengembalikan `false` (tak dapat memastikan) sehingga butir gagal secara aman.
- Skrip berakhir dengan kode keluar `1` bila ada butir gagal sehingga dapat dipasang di `just cek` dan CI; pesan penutup mengingatkan bahwa yang diperiksa hanya *keberadaan* bukti.
- Uji mutasi untuk skrip ini sendiri: hapus bagian `## Kriteria penerimaan` dari `SPEC.md` dan pastikan butir pertama menjadi GAGAL.

### D. Opsi Kode Lain untuk Logika yang Sama

| Keputusan | Pilihan | Kelebihan | Kekurangan |
| --- | --- | --- | --- |
| Pemeriksa rubrik | Skrip Dart (dipilih) | Satu bahasa; mudah dites; lintas-platform | Perlu `dart` terpasang |
| Pemeriksa rubrik | Skrip shell dan `grep` | Tanpa dependensi | Rapuh untuk pola kompleks |
| Pemeriksa rubrik | Aksi CI saja | Otomatis di tiap push | Tak bisa dijalankan lokal |
| Format kriteria | Tabel Diberikan-Ketika-Maka (dipilih) | Ringan; mudah dibaca | Tak dapat dieksekusi langsung |
| Format kriteria | Gherkin dengan alat BDD | Dapat dieksekusi | Alat tambahan; ekosistem Dart terbatas |
| Kerangka ancaman | STRIDE ringkas (dipilih) | Sederhana; kategori jelas | Tak menelusuri alur serangan |
| Kerangka ancaman | *Attack tree* | Menelusuri jalur serangan | Lebih lama menyusun |
| Kerangka ancaman | LINDDUN | Fokus privasi | Spesifik privasi |
| Pencatatan keputusan | Tabel sumbu + ADR ringkas dalam satu berkas (dipilih) | Satu tempat | Berkas dapat memanjang |
| Pencatatan keputusan | Satu berkas per ADR (9.4) | Riwayat rapi | Banyak berkas untuk proyek kecil |

Alternatif tanpa Dart: versi shell untuk butir dasar.

```bash
#!/usr/bin/env bash
# tool/cek_rubrik.sh: pemeriksaan dasar tanpa dependensi
set -euo pipefail

for f in docs/SPEC.md docs/ANCAMAN.md docs/KEPUTUSAN.md docs/BENCHMARK.md docs/JURNAL_GALAT.md README.md pubspec.lock; do
  [[ -f "$f" ]] || { echo "GAGAL: $f tidak ada"; exit 1; }
done

grep -q 'Kriteria penerimaan' docs/SPEC.md || { echo 'GAGAL: SPEC tanpa Kriteria penerimaan'; exit 1; }

if grep -rnE '\bdynamic\b' lib/domain; then
  echo 'GAGAL: dynamic ditemukan di lib/domain'
  exit 1
fi

echo 'rubrik dasar: lulus'
```

- `set -euo pipefail` menghentikan skrip pada perintah pertama yang gagal; pemeriksaan `[[ -f ... ]]` memastikan semua artefak ada.
- `grep -q` memeriksa keberadaan kata kunci; `grep -rnE` mencetak baris `dynamic` yang ditemukan (`-r` rekursif, `-n` nomor baris) dan kondisi `if` memicu kegagalan bila ada.
- Versi shell cukup untuk butir keberadaan dan pola sederhana; untuk penghitungan properti, tanggal jurnal, dan pembersihan string, versi Dart lebih bisa dipercaya.

### E. Terminologi Esensial

- **Capstone** — proyek akhir yang memadukan semua kompetensi. **Sumbu** — dimensi kualitas (kebenaran, keamanan, ketahanan, kecepatan, efisiensi, keterawatan). **Pengorbanan (*trade-off*)** — sumbu yang sengaja diturunkan demi sumbu lain.
- **Non-tujuan** — hal yang sengaja tidak dikerjakan. **Kriteria penerimaan** — kondisi teruji yang menentukan sebuah fitur diterima. **Invarian** — sifat yang selalu benar.
- **Model ancaman** — analisis terstruktur tentang apa yang dilindungi, dari siapa, dan bagaimana. **STRIDE** — enam kategori ancaman. **Batas kepercayaan** — garis tempat data dari luar harus divalidasi. **Risiko residual** — risiko yang tersisa setelah mitigasi.
- **Catatan Keputusan Desain** — dokumen yang mencatat keputusan, alasan, bukti, konsekuensi, dan kondisi tinjau ulang. **Hukum Goodhart** — ukuran yang dijadikan target berhenti menjadi ukuran yang baik.
- **Rubrik sebagai kode** — kriteria penerimaan yang sebagian diperiksa otomatis. **Keberadaan vs mutu bukti** — apakah artefak ada, vs seberapa baik ia membuktikan.

### F. Visualisasi (ASCII)

```text
spesifikasi ─► model tipe ─► tes pertama ─► inti ─► ketahanan + keamanan ─► ukur + optimasi ─► dokumen ─► rubrik ─► evaluasi diri
    │               │             │          │              │                       │              │         │            │
  SPEC.md        sealed,       tabel +     properti,     timeout, kode        BENCHMARK.md   KEPUTUSAN.md  cek_rubrik  10 menit
  ANCAMAN.md     record        properti    model         keluar, pemulihan    (min/med/p95)  JURNAL_GALAT  .dart       lisan
```

```text
   kebenaran ◄──────────► kecepatan          (cek tambahan menambah biaya CPU, mengurangi bug)
   keamanan  ◄──────────► kemudahan          (allow-list dan sandbox menambah gesekan)
   ketahanan ◄──────────► kompleksitas       (retry, breaker, idempotensi menambah bagian bergerak)
   efisiensi ◄──────────► keterawatan        (mikro-optimasi membuat kode sulit dipahami)
   Capstone: sebut sumbu yang dikorbankan, beserta angkanya.
```

```text
 minggu:           1      2      3      4      5      6
 spesifikasi      ████
 tipe + kerangka  ████
 inti + properti         ████   ████
 ketahanan/aman                        ████
 ukur + optimasi                              ████
 dokumen + rubrik                                    ████
 evaluasi + review                                   ░███
```

### G. Hubungan dengan Modul Lain

- **Memakai:** seluruh Fase 1–9, terutama 8 (bukti: properti, kontrak, mutasi, CI), 9 (batas, ketahanan, FFI), dan 6 (pengukuran).
- **Prasyarat bagi:** 10.2 hingga 10.5.
- **Dikembangkan di:** Fase Keamanan (model ancaman yang lebih dalam, hardening, rantai pasok) setelah ia dibuat.

### H. Tips & Praktik Terbaik

- Tulis `SPEC.md` dan `ANCAMAN.md` sebelum kode; revisi keduanya bersama kode, jangan di akhir.
- Pilih proyek berdasarkan peta kesiapan, bukan selera; catat alasan pilihan di `KEPUTUSAN.md`.
- Buat `tool/cek_rubrik.dart` gagal sejak hari pertama, lalu hijaukan butir demi butir; itu daftar kerjamu.
- Jaga satu perintah (`just cek`) untuk semua bukti, termasuk rubrik dan aturan arsitektur.
- Commit kecil dan sering; satu cabang per milestone mingguan; tulis pesan commit yang menyebut bukti, bukan hanya perubahan.
- Akui pengorbanan dengan angka; “kecepatan turun 40% demi durabilitas” lebih meyakinkan daripada “performanya cukup baik”.
- Jadikan setiap bug yang ditemukan baris jurnal galat lengkap dengan tes regresi.

### I. Potensi Kesalahan Umum & Solusi

| Kesalahan | Gejala | Solusi |
| --- | --- | --- |
| Menulis dokumen di akhir | Klaim tak berbukti; celah ditemukan terlambat | Templat sejak hari pertama; rubrik gagal sampai hijau |
| Tanpa non-tujuan | Ruang lingkup merayap | Bagian Non-tujuan wajib di `SPEC.md` |
| Mengejar centang rubrik | Dokumen kosong yang memuat kata kunci | Review manusia dan evaluasi lisan menilai mutu |
| Pemindaian `!` dianggap pasti | Positif palsu atau negatif palsu | Anggap kasar; tinjau manual |
| Model ancaman generik | Daftar panjang tanpa prioritas | Satu halaman; pilih yang paling mungkin dan merusak |
| Catatan keputusan tanpa konsekuensi negatif | Terbaca seperti iklan | Tulis kerugian dan kondisi tinjau ulang |
| Memilih proyek di luar kesiapan | Rubrik tak dapat dipenuhi | Ikuti peta kesiapan; catat risikonya |
| Angka benchmark tanpa konfigurasi | Tak dapat diulang atau dibandingkan | Catat SDK, mode AOT, flag, dan mesin |

### J. Sumber Referensi

- STRIDE dan pemodelan ancaman: https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats · Threat Modeling Manifesto: https://www.threatmodelingmanifesto.org/
- Martin Fowler, *GivenWhenThen*: https://martinfowler.com/bliki/GivenWhenThen.html · Hukum Goodhart: https://en.wikipedia.org/wiki/Goodhart%27s\_law
- Keputusan: https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions · https://adr.github.io/
- Dart: `Process.runSync`: https://api.dart.dev/dart-io/Process/runSync.html · `ProcessInfo`: https://api.dart.dev/dart-io/ProcessInfo-class.html · Lockfile: https://dart.dev/tools/pub/glossary#lockfile
- Buku: A. Shostack, *Threat Modeling: Designing for Security* · G. Adzic, *Specification by Example*.

---

## 10.2 Proyek Rujukan Lengkap: KV Store dengan WAL (TAMBAHAN)

*Motivasi: kamu belum memahami sebuah basis data sampai kamu memotong lognya di tengah rekaman dan memulihkannya.*

> **Mengapa ditambahkan.** Menurut peta kesiapan, Proyek 2 adalah satu-satunya yang seluruh prasyaratnya sudah tercakup di materi Fase 1–9. Modul ini mengerjakannya **lengkap** sebagai teladan: spesifikasi terisi, model tipe, format biner, pemulihan, tes model dan crash, model ancaman, dan keputusan desain. Proyek lain mengikuti kerangka yang sama (10.1) dan cetak birunya di 10.3.

**Struktur pembelajaran (mini daftar isi):** (1) spesifikasi terisi · (2) format rekaman biner: panjang, CRC, payload · (3) pembacaan dan pemulihan ekor yang rusak · (4) `KvStore`: write-ahead, TTL, LRU · (5) checkpoint atomik dan urutan aman terhadap crash · (6) kunci proses tunggal · (7) tes: model, prefiks terpotong, korupsi, TTL, LRU, checkpoint · (8) model ancaman · (9) keputusan desain dan rencana benchmark.

**Isi modul:** A Deskripsi · B Konsep & filosofi · C Sintaks & contoh · D Opsi lain · E Terminologi · F Diagram · G Hubungan modul · H Tips · I Kesalahan umum · J Referensi

### A. Deskripsi Konkret & Peran dalam Kurikulum

Kamu membangun penyimpan kunci-nilai tahan crash: setiap `put` dan `hapus` ditulis lebih dulu ke *write-ahead log* (WAL) lalu diterapkan ke memori; saat dibuka, keadaan dipulihkan dari *snapshot* ditambah putar ulang WAL; ekor log yang rusak akibat crash dipotong; `checkpoint` memadatkan keadaan menjadi snapshot baru secara atomik. Fitur tambahan: kedaluwarsa (TTL), pengusiran LRU, dan kunci agar hanya satu proses menulis. Perannya: semua sumbu bertemu di satu tempat kecil yang dapat dibuktikan.

### B. Konsep Kunci & Filosofi Mendalam

- **Write-ahead log.** Niat perubahan ditulis dan di-*flush* ke log **sebelum** memengaruhi keadaan memori. Setelah crash, memutar ulang log mengembalikan semua perubahan yang sudah dikonfirmasi. Kata “ahead” adalah urutannya: log lebih dulu, keadaan kemudian.
- **Durabilitas bukan gratis.** `flush` per tulis memaksa data ke perangkat dan itulah biaya terbesar. Pilihan: flush per tulis (aman, lambat), berkala (cepat, risiko kehilangan jendela terakhir), atau tanpa (cepat, tak tahan crash). Ini keputusan sumbu yang harus tercatat. Catatan jujur: Dart tak menyediakan *fsync* untuk direktori, sehingga durabilitas entri direktori setelah `rename` bergantung pada sistem berkas.
- **Rekaman berpanjang dengan CRC.** Format: panjang, CRC32, payload. Panjang memungkinkan melompat; CRC mendeteksi rekaman setengah tertulis (*torn write*) dan korupsi acak. **CRC bukan MAC**: ia tak melindungi dari orang yang sengaja mengubah berkas lalu menghitung ulang CRC.
- **Kebijakan ekor rusak.** Saat membuka, baca rekaman berurutan, berhenti di rekaman pertama yang tak utuh atau CRC-nya salah, dan potong sisanya. Konsekuensi yang harus diakui: korupsi di tengah log menghilangkan semua rekaman setelahnya. Alternatifnya (gagal keras, atau memindai ke depan) memiliki harga sendiri; pilihan ini dicatat sebagai keputusan K1.
- **Putar ulang idempoten.** `put` dan `hapus` bersifat *last-writer-wins*; menerapkan urutan rekaman yang sama dua kali menghasilkan keadaan akhir yang sama. Itulah yang membuat crash di antara langkah *checkpoint* aman.
- **Snapshot dan WAL.** Keadaan dibuka dari snapshot lalu WAL. *Checkpoint* menulis snapshot ke berkas sementara, mem-*flush*, me-*rename* atomik, baru memangkas WAL. Crash di titik mana pun menyisakan pasangan yang konsisten.
- **TTL deterministik.** Simpan waktu kedaluwarsa *absolut* (milidetik sejak epoch), bukan durasi; kedaluwarsa diperiksa malas saat dibaca, dan jam disuntikkan lewat `package:clock` agar dapat dites dengan waktu virtual. Entri kedaluwarsa dibuang saat checkpoint.
- **LRU lewat urutan peta.** `LinkedHashMap` menjaga urutan penyisipan; membaca memindahkan kunci ke ujung. Saat melampaui kapasitas, kunci tertua diusir dan sebuah rekaman `hapus` ditulis agar membuka ulang tetap konsisten.
- **Konkurensi.** Operasi tulis diserialkan (`Antrean`, 7.8) dan dikomit ke memori hanya setelah log berhasil; `get` bersifat sinkron dari memori sehingga selalu melihat keadaan terkomit.
- **Fail-stop.** Bila penulisan log gagal (disk penuh, galat I/O), ekor log mungkin setengah tertulis. Melanjutkan menulis di atasnya akan mengubur rekaman berikutnya; lebih aman menghentikan store dan melapor.
- **Kunci proses tunggal.** Kunci berkas eksklusif (advisory) pada WAL mencegah dua proses menulis log yang sama, sumber korupsi klasik. Kunci advisory hanya melindungi dari proses yang juga mematuhinya.
- **Batas keamanan.** Panjang rekaman maksimum 64 MiB (mencegah alokasi raksasa dari panjang yang rusak atau jahat), kunci maksimum 1 KiB, nilai maksimum 1 MiB, dan validasi di tepi.
- **Pengorbanan tipikal proyek ini.** Kecepatan (flush per tulis), efisiensi memori (seluruh indeks dan nilai di RAM), dan keamanan (CRC bukan MAC; tanpa enkripsi). Semuanya dicatat dengan angka di `KEPUTUSAN.md` dan `BENCHMARK.md`.
- **Dampak desain.** Menerapkan ke memori sebelum log: crash menghilangkan perubahan yang sudah dikonfirmasi. Tanpa CRC: log setengah tertulis dipercaya. Memangkas WAL sebelum snapshot atomik: crash menghilangkan data. Tanpa batas panjang: panjang rusak memicu alokasi raksasa. Tanpa kunci proses: dua penulis merusak log.

### C. Sintaks Dasar & Contoh Inti Implementasi

**Contoh 1 — spesifikasi terisi (`docs/SPEC.md`, ringkas).**

```markdown
# SPEC: kv_wal

## Masalah dan non-tujuan
- Masalah: penyimpan kunci-nilai lokal yang tak kehilangan perubahan terkonfirmasi setelah crash.
- Non-tujuan: jaringan, transaksi multi-kunci, enkripsi, replikasi, kompresi, nilai biner (v1: String UTF-8).

## Invarian
1. Keadaan memori sama dengan hasil snapshot ditambah putar ulang WAL.
2. Operasi yang dikonfirmasi tak hilang setelah crash (dalam mode durabel).
3. Bila kapasitas LRU diset, jumlah entri tak pernah melebihinya.
4. Putar ulang rekaman yang sama berulang kali menghasilkan keadaan yang sama (idempoten).

## Batas
| Hal | Batas | Alasan |
| --- | --- | --- |
| Panjang rekaman | 64 MiB | mencegah alokasi raksasa dari panjang rusak |
| Kunci | 1 KiB | memori dan keterbacaan |
| Nilai | 1 MiB | memori |

## Kegagalan yang dijanjikan
| Kondisi | Galat atau kode keluar | Pesan |
| --- | --- | --- |
| Snapshot rusak | KvKorup, kode 65 | "snapshot rusak pada offset N" |
| Proses lain memegang kunci | KvTerkunci, kode 75 | "direktori dipakai proses lain" |
| Penulisan log gagal | KvTerhenti | "store dihentikan setelah galat I/O" |
| Kunci atau nilai melebihi batas | ArgumentError | pesan jelas |

## Kriteria penerimaan
| # | Diberikan | Ketika | Maka | Bukti (tes) |
| --- | --- | --- | --- | --- |
| 1 | store kosong | put lalu tutup lalu buka | get mengembalikan nilai | test/pemulihan_test.dart |
| 2 | WAL terpotong di offset acak | buka | rekaman utuh pulih, ekor dibuang | test/pemulihan_test.dart |
| 3 | satu byte WAL rusak | buka | keadaan = rekaman sebelum yang rusak | test/korupsi_test.dart |
| 4 | put dengan ttl 10 s | detik ke-10 | get mengembalikan null | test/ttl_test.dart |
| 5 | kapasitas 2, tiga put | buka ulang | kunci tertua hilang | test/lru_test.dart |
| 6 | crash antara rename snapshot dan pangkas WAL | buka | keadaan sama | test/checkpoint_crash_test.dart |
| 7 | urutan operasi acak | bandingkan dengan Map | selalu sama | test/model_test.dart |
| 8 | byte acak sebagai log | buka | tak ada galat selain yang dijanjikan | test/fuzz_dekoder_test.dart |
```

**Contoh 2 — format rekaman biner dan pembacaan aman (`lib/domain/rekaman.dart`, murni tanpa `dart:io`).**

```dart
import 'dart:convert';
import 'dart:typed_data';

enum Op {
  put(1),
  hapus(2);

  const Op(this.kode);
  final int kode;

  static Op? dariKode(int kode) => switch (kode) {
        1 => put,
        2 => hapus,
        _ => null,
      };
}

const int batasRekaman = 64 * 1024 * 1024; // 64 MiB per rekaman
const int batasKunci = 1024; // 1 KiB
const int batasNilai = 1024 * 1024; // 1 MiB

final class Rekaman {
  const Rekaman(this.op, this.kunci, this.nilai, this.kedaluwarsaMs);
  final Op op;
  final String kunci;
  final String? nilai;
  final int kedaluwarsaMs; // 0 = tanpa kedaluwarsa
}

final _tabelCrc = () {
  final t = Uint32List(256);
  for (var n = 0; n < 256; n++) {
    var c = n;
    for (var k = 0; k < 8; k++) {
      c = (c & 1) != 0 ? 0xEDB88320 ^ (c >> 1) : c >> 1;
    }
    t[n] = c;
  }
  return t;
}();

int crc32(List<int> data) {
  var c = 0xFFFFFFFF;
  for (final b in data) {
    c = _tabelCrc[(c ^ b) & 0xFF] ^ (c >> 8);
  }
  return (c ^ 0xFFFFFFFF) & 0xFFFFFFFF;
}

/// Format: [panjang: uint32 LE][crc32 payload: uint32 LE][payload]
/// payload: [op: uint8][kedaluwarsaMs: int64 LE][panjangKunci: uint32 LE][kunci][nilai (sisa)]
Uint8List kodekanRekaman(Op op, String kunci, String? nilai, int kedaluwarsaMs) {
  final k = utf8.encode(kunci);
  final v = nilai == null ? const <int>[] : utf8.encode(nilai);
  if (k.length > batasKunci) {
    throw ArgumentError.value(k.length, 'kunci', 'melebihi $batasKunci byte');
  }
  if (v.length > batasNilai) {
    throw ArgumentError.value(v.length, 'nilai', 'melebihi $batasNilai byte');
  }

  final isi = 1 + 8 + 4 + k.length + v.length;
  final buf = Uint8List(8 + isi);
  final bd = ByteData.sublistView(buf);
  var p = 8;
  buf[p++] = op.kode;
  bd.setInt64(p, kedaluwarsaMs, Endian.little);
  p += 8;
  bd.setUint32(p, k.length, Endian.little);
  p += 4;
  buf.setRange(p, p + k.length, k);
  p += k.length;
  buf.setRange(p, p + v.length, v);

  bd.setUint32(0, isi, Endian.little);
  bd.setUint32(4, crc32(Uint8List.sublistView(buf, 8)), Endian.little);
  return buf;
}

/// Membaca rekaman berurutan; BERHENTI di rekaman pertama yang tak utuh atau rusak.
/// [akhirValid] adalah offset tepat setelah rekaman valid terakhir.
({List<Rekaman> rekaman, int akhirValid}) bacaRekaman(Uint8List data) {
  final bd = ByteData.sublistView(data);
  final hasil = <Rekaman>[];
  var pos = 0;
  while (pos + 8 <= data.length) {
    final panjang = bd.getUint32(pos, Endian.little);
    final crc = bd.getUint32(pos + 4, Endian.little);
    if (panjang < 13 || panjang > batasRekaman) break; // terlalu pendek atau mencurigakan besar
    final akhir = pos + 8 + panjang;
    if (akhir > data.length) break; // ekor terpotong
    final payload = Uint8List.sublistView(data, pos + 8, akhir);
    if (crc32(payload) != crc) break; // rusak
    final rekaman = _uraiPayload(payload);
    if (rekaman == null) break;
    hasil.add(rekaman);
    pos = akhir;
  }
  return (rekaman: hasil, akhirValid: pos);
}

Rekaman? _uraiPayload(Uint8List p) {
  final bd = ByteData.sublistView(p);
  final op = Op.dariKode(p[0]);
  if (op == null) return null;
  final kedaluwarsa = bd.getInt64(1, Endian.little);
  final panjangKunci = bd.getUint32(9, Endian.little);
  const awalKunci = 13;
  final akhirKunci = awalKunci + panjangKunci;
  if (panjangKunci > batasKunci || akhirKunci > p.length) return null;
  try {
    final kunci = utf8.decode(Uint8List.sublistView(p, awalKunci, akhirKunci));
    final nilai = op == Op.put ? utf8.decode(Uint8List.sublistView(p, akhirKunci)) : null;
    return Rekaman(op, kunci, nilai, kedaluwarsa);
  } on FormatException {
    return null; // UTF-8 tak valid: perlakukan sebagai rekaman rusak
  }
}
```

```dart
// lib/domain/entri.dart (murni)
import 'dart:collection';

import 'rekaman.dart';

final class Entri {
  const Entri(this.nilai, this.kedaluwarsaMs);
  final String nilai;
  final int kedaluwarsaMs;

  bool kedaluwarsa(int sekarangMs) => kedaluwarsaMs != 0 && sekarangMs >= kedaluwarsaMs;
}

/// Menerapkan satu rekaman. Urutan peta = urutan keterbaruan (untuk LRU). IDEMPOTEN untuk putar ulang.
void terapkan(LinkedHashMap<String, Entri> peta, Rekaman r) {
  peta.remove(r.kunci); // keluarkan lalu masukkan lagi = tandai terbaru
  if (r.op == Op.put) {
    final nilai = r.nilai;
    if (nilai != null) peta[r.kunci] = Entri(nilai, r.kedaluwarsaMs);
  }
}
```

- Rekaman = delapan byte kepala (`panjang` dan `crc32`) ditambah `payload`; `panjang` dan `crc` dibaca dengan `ByteData` berurutan *little-endian* agar format tak bergantung mesin.
- `kodekanRekaman` memvalidasi ukuran kunci dan nilai di tepi (`ArgumentError`), menghitung `isi`, mengisi `buf` lewat `ByteData`, lalu menulis `panjang` dan `crc32` terakhir karena CRC dihitung atas payload yang sudah lengkap.
- `bacaRekaman` memeriksa berlapis sebelum mempercayai apa pun: tersisa cukup byte untuk kepala; `panjang` wajar (≥ 13 byte payload minimum, ≤ 64 MiB); rekaman benar-benar utuh dalam data; CRC cocok; dan payload dapat diurai. Gagal di langkah mana pun berarti `break`: ia tak pernah melempar dan tak pernah mengalokasikan sebesar `panjang` yang belum divalidasi.
- `akhirValid` adalah offset tempat WAL harus dipotong; semua di atasnya dibuang.
- `crc32` adalah implementasi tabel standar (polinomial `0xEDB88320`); nilai uji bakunya, CRC32 dari `"123456789"`, adalah `0xCBF43926`. Kode ini diasumsikan berjalan di target native (aritmetika 32 bit tak ditargetkan untuk web).
- `Entri` dan `terapkan` murni: `terapkan` selalu menghapus lalu menyisipkan, sehingga `LinkedHashMap` menjadi daftar urutan keterbaruan (LRU) tanpa struktur tambahan, dan tak memakai `!` atau `dynamic` (rubrik 10.1).

**Contoh 3 — tes format: nilai standar, bolak-balik, prefiks terpotong, dan fuzz.** Memakai `properti(...)` dari 8.1/8.4.

```dart
import 'dart:convert';
import 'dart:math';
import 'dart:typed_data';

import 'package:kv_wal/domain/rekaman.dart';
import 'package:test/test.dart';

import 'properti.dart';

String _teksAcak(Random acak, {int maks = 12}) => String.fromCharCodes([
      for (var i = 0, n = acak.nextInt(maks + 1); i < n; i++)
        acak.nextInt(10) == 0 ? 0x1F600 : 0x61 + acak.nextInt(26), // huruf, sesekali emoji
    ]);

Rekaman _rekamanAcak(Random acak) {
  final put = acak.nextBool();
  return Rekaman(
    put ? Op.put : Op.hapus,
    'k${_teksAcak(acak, maks: 6)}',
    put ? _teksAcak(acak) : null,
    acak.nextBool() ? 0 : 1700000000000 + acak.nextInt(1 << 30),
  );
}

(Op, String, String?, int) _ringkas(Rekaman r) => (r.op, r.kunci, r.nilai, r.kedaluwarsaMs);

void main() {
  test('crc32 sesuai nilai uji standar', () {
    expect(crc32(utf8.encode('123456789')), 0xCBF43926);
  });

  properti('bolak-balik: kodekan lalu baca mengembalikan rekaman yang sama', (acak) {
    final n = 1 + acak.nextInt(20);
    final asli = [for (var i = 0; i < n; i++) _rekamanAcak(acak)];
    final bytes = BytesBuilder();
    for (final r in asli) {
      bytes.add(kodekanRekaman(r.op, r.kunci, r.nilai, r.kedaluwarsaMs));
    }

    final hasil = bacaRekaman(bytes.toBytes());

    expect(hasil.akhirValid, bytes.length);
    expect([for (final r in hasil.rekaman) _ringkas(r)], [for (final r in asli) _ringkas(r)]);
  });

  properti('prefiks apa pun: rekaman utuh dipulihkan, ekor rusak diabaikan', (acak) {
    final n = 1 + acak.nextInt(15);
    final bytes = BytesBuilder();
    final akhir = <int>[]; // offset akhir tiap rekaman: oracle INDEPENDEN dari pembaca
    for (var i = 0; i < n; i++) {
      final r = _rekamanAcak(acak);
      bytes.add(kodekanRekaman(r.op, r.kunci, r.nilai, r.kedaluwarsaMs));
      akhir.add(bytes.length);
    }
    final semua = bytes.toBytes();
    final potong = acak.nextInt(semua.length + 1);

    final hasil = bacaRekaman(Uint8List.sublistView(semua, 0, potong));

    final utuh = akhir.where((a) => a <= potong).length;
    expect(hasil.rekaman, hasLength(utuh), reason: 'potong=$potong');
    expect(hasil.akhirValid, utuh == 0 ? 0 : akhir[utuh - 1]);
  });

  properti('fuzz: byte acak dan log termutasi tak pernah membuat pembaca melempar', (acak) {
    final mentah = Uint8List.fromList([for (var i = 0, n = acak.nextInt(200); i < n; i++) acak.nextInt(256)]);
    bacaRekaman(mentah); // tak boleh melempar

    final r = _rekamanAcak(acak);
    final valid = kodekanRekaman(r.op, r.kunci, r.nilai, r.kedaluwarsaMs);
    valid[acak.nextInt(valid.length)] ^= 1 << acak.nextInt(8); // balik satu bit
    bacaRekaman(valid); // tak boleh melempar, apa pun hasilnya
  }, putaran: 5000);
}
```

- `_teksAcak` membangun string acak dengan huruf dan sesekali emoji (di luar BMP) agar jalur UTF-8 multibyte ikut diuji; `_rekamanAcak` menghasilkan `put` atau `hapus` dengan kunci dan kedaluwarsa acak.
- Tes standar `crc32('123456789') == 0xCBF43926` membuktikan implementasi CRC sama dengan CRC32 baku, sebelum kita memercayainya untuk mendeteksi korupsi.
- Properti bolak-balik membuktikan kodek dan pembaca saling berkebalikan; **oracle** pada properti prefiks tak memakai pembaca: offset akhir tiap rekaman dicatat saat menulis, sehingga hasil yang diharapkan untuk prefiks sepanjang `potong` adalah “rekaman yang `akhir`-nya ≤ `potong`”. Itulah relasi yang independen (8.4).
- Properti fuzz memberi pembaca byte acak dan rekaman valid yang satu bitnya dibalik; kontraknya: **tak pernah melempar**, apa pun hasilnya. Di sini `^=` membalik bit, dan `valid[...]` mengubah salinan yang baru dibuat sehingga tak merusak data lain.
- Seed dicatat oleh `properti(...)`; bila tes gagal, `SEED=... dart test` mengulang persis.

**Contoh 4 — galat domain dan `KvStore` (`lib/domain/galat.dart`, `lib/infra/kv_store.dart`).** `Antrean` disalin dari 7.8 ke `lib/infra/antrean.dart`; tambahkan `dart pub add clock`.

```dart
// lib/domain/galat.dart
class KvKorup implements Exception {
  const KvKorup(this.pesan);
  final String pesan;

  @override
  String toString() => 'KvKorup: $pesan';
}

class KvTerkunci implements Exception {
  const KvTerkunci(this.direktori);
  final String direktori;

  @override
  String toString() => 'KvTerkunci: $direktori dipakai proses lain';
}

class KvTerhenti implements Exception {
  const KvTerhenti(this.penyebab);
  final Object penyebab;

  @override
  String toString() => 'KvTerhenti: store dihentikan setelah galat I/O ($penyebab)';
}
```

```dart
// lib/infra/kv_store.dart
import 'dart:collection';
import 'dart:io';

import 'package:clock/clock.dart';

import '../domain/entri.dart';
import '../domain/galat.dart';
import '../domain/rekaman.dart';
import 'antrean.dart';

final class KvStore {
  KvStore._(
    this._dir,
    this._wal,
    this._data,
    this._durabel,
    this._kapasitasLru,
    this._ukuranWal,
    this.byteDipotong,
  );

  final String _dir;
  final RandomAccessFile _wal;
  final LinkedHashMap<String, Entri> _data;
  final bool _durabel;
  final int? _kapasitasLru;
  int _ukuranWal;
  final _antrean = Antrean();
  bool _tertutup = false;
  Object? _henti; // galat I/O yang menghentikan store (fail-stop)

  /// Jumlah byte ekor WAL rusak yang dipotong saat pembukaan (untuk log).
  final int byteDipotong;

  /// Jumlah entri di memori (dapat memuat entri kedaluwarsa yang belum disentuh).
  int get jumlah => _data.length;

  /// Ukuran WAL saat ini (byte); dasar kebijakan checkpoint otomatis (Latihan L3).
  int get ukuranWal => _ukuranWal;

  static Future<KvStore> buka(
    String direktori, {
    bool durabel = true,
    int? kapasitasLru,
  }) async {
    if (kapasitasLru != null && kapasitasLru <= 0) {
      throw ArgumentError.value(kapasitasLru, 'kapasitasLru', 'harus > 0');
    }
    await Directory(direktori).create(recursive: true);
    final data = LinkedHashMap<String, Entri>();

    // 1) Snapshot: ditulis atomik, jadi HARUS utuh.
    final snap = File('$direktori/data.snap');
    if (await snap.exists()) {
      final bytes = await snap.readAsBytes();
      final hasil = bacaRekaman(bytes);
      if (hasil.akhirValid != bytes.length) {
        throw KvKorup('snapshot rusak pada offset ${hasil.akhirValid}');
      }
      for (final r in hasil.rekaman) {
        terapkan(data, r);
      }
    }

    // 2) WAL: kunci eksklusif, putar ulang, potong ekor yang rusak.
    final wal = await File('$direktori/data.wal').open(mode: FileMode.append);
    try {
      await wal.lock(FileLock.exclusive);
    } on FileSystemException {
      await wal.close();
      throw KvTerkunci(direktori);
    }

    final panjang = await wal.length();
    await wal.setPosition(0);
    final bytes = await wal.read(panjang);
    final hasil = bacaRekaman(bytes);
    for (final r in hasil.rekaman) {
      terapkan(data, r);
    }
    var dipotong = 0;
    if (hasil.akhirValid < bytes.length) {
      dipotong = bytes.length - hasil.akhirValid;
      await wal.truncate(hasil.akhirValid);
      await wal.flush();
    }
    return KvStore._(direktori, wal, data, durabel, kapasitasLru, hasil.akhirValid, dipotong);
  }

  /// Sinkron dari memori; entri kedaluwarsa dibuang secara malas (deterministik, tanpa rekaman).
  String? get(String kunci) {
    final e = _data.remove(kunci);
    if (e == null) return null;
    if (e.kedaluwarsa(clock.now().millisecondsSinceEpoch)) return null;
    _data[kunci] = e; // tandai terbaru (LRU)
    return e.nilai;
  }

  Future<void> put(String kunci, String nilai, {Duration? ttl}) {
    if (ttl != null && ttl <= Duration.zero) {
      throw ArgumentError.value(ttl, 'ttl', 'harus positif');
    }
    return _antrean.jalankan(() async {
      _pastikanHidup();
      final kedaluwarsa = ttl == null ? 0 : clock.now().add(ttl).millisecondsSinceEpoch;
      final r = Rekaman(Op.put, kunci, nilai, kedaluwarsa);
      await _tulis(r); // WRITE-AHEAD: log dulu
      terapkan(_data, r); // baru memori
      await _usirBilaPenuh();
    });
  }

  Future<bool> hapus(String kunci) => _antrean.jalankan(() async {
        _pastikanHidup();
        final e = _data[kunci];
        if (e == null || e.kedaluwarsa(clock.now().millisecondsSinceEpoch)) {
          _data.remove(kunci); // bersihkan yang kedaluwarsa; tanpa rekaman
          return false;
        }
        final r = Rekaman(Op.hapus, kunci, null, 0);
        await _tulis(r);
        terapkan(_data, r);
        return true;
      });

  Future<void> checkpoint() => _antrean.jalankan(() async {
        _pastikanHidup();
        final sekarang = clock.now().millisecondsSinceEpoch;
        // Salin dulu: get() dapat mengubah urutan peta di sela await.
        final salinan = [
          for (final e in _data.entries)
            if (!e.value.kedaluwarsa(sekarang)) (e.key, e.value),
        ];

        final tmp = File('$_dir/data.snap.tmp');
        final raf = await tmp.open(mode: FileMode.write);
        try {
          for (final (kunci, entri) in salinan) {
            await raf.writeFrom(kodekanRekaman(Op.put, kunci, entri.nilai, entri.kedaluwarsaMs));
          }
          await raf.flush();
        } finally {
          await raf.close();
        }
        await tmp.rename('$_dir/data.snap'); // ATOMIK: snapshot lama diganti utuh
        await _wal.truncate(0); // baru kemudian WAL dipangkas
        await _wal.flush();
        _ukuranWal = 0;
      });

  Future<void> tutup() => _antrean.jalankan(() async {
        if (_tertutup) return;
        _tertutup = true;
        await _wal.unlock();
        await _wal.close();
      });

  Future<void> _tulis(Rekaman r) async {
    final bytes = kodekanRekaman(r.op, r.kunci, r.nilai, r.kedaluwarsaMs); // validasi sebelum menyentuh disk
    try {
      await _wal.writeFrom(bytes);
      if (_durabel) await _wal.flush();
      _ukuranWal += bytes.length;
    } on FileSystemException catch (e) {
      _henti = e; // FAIL-STOP: ekor log mungkin setengah tertulis
      throw KvTerhenti(e);
    }
  }

  Future<void> _usirBilaPenuh() async {
    final kapasitas = _kapasitasLru;
    if (kapasitas == null) return;
    while (_data.length > kapasitas) {
      final tertua = _data.keys.first;
      final r = Rekaman(Op.hapus, tertua, null, 0);
      await _tulis(r);
      terapkan(_data, r);
    }
  }

  void _pastikanHidup() {
    if (_tertutup) throw StateError('store sudah ditutup');
    final henti = _henti;
    if (henti != null) throw KvTerhenti(henti);
  }
}
```

- **Urutan di `put`** adalah inti sistem: validasi dan penyandian (di dalam `_tulis`, sebelum menyentuh disk), tulis dan flush ke WAL, *baru* `terapkan` ke memori, lalu usir bila perlu. Karena memori diubah hanya setelah log berhasil, setiap yang dilihat `get` pasti sudah tercatat.
- `buka` memuat snapshot (yang **harus** utuh: ditulis atomik, jadi rusak berarti kerusakan nyata dan dilaporkan `KvKorup`), membuka WAL dalam mode `append` dengan **kunci eksklusif** (`KvTerkunci` bila gagal), membaca seluruh isinya lewat handle yang sama, memutar ulang rekaman valid, dan memotong ekor rusak (`truncate`) sesuai kebijakan K1.
- `get` sinkron: `remove` lalu `[kunci] = e` memindahkan entri ke ujung (keterbaruan), dan entri kedaluwarsa dibuang tanpa menulis rekaman karena kedaluwarsa deterministik terhadap waktu absolut yang tersimpan.
- `hapus` hanya menulis rekaman bila kunci benar-benar ada dan belum kedaluwarsa; mengembalikan `false` bila tidak.
- `checkpoint` menyalin entri *sebelum* operasi `await` (agar `get` yang menyela tak merusak iterasi), menulis `data.snap.tmp`, mem-*flush*, **me-rename atomik**, dan baru memangkas WAL. Entri kedaluwarsa dibuang di sini (kompaksi), dan urutan keterbaruan (LRU) terjaga karena snapshot ditulis dari yang tertua ke terbaru.
- `_tulis` menandai store sebagai *fail-stop* bila penulisan gagal; operasi berikutnya melempar `KvTerhenti` daripada menumpuk rekaman di atas ekor yang mungkin setengah tertulis.
- `_usirBilaPenuh` mengusir kunci tertua (`_data.keys.first`) dan menulis rekaman `hapus` agar buka ulang konsisten; recency dari `get` tidak dipersist (batas yang dicatat sebagai K2).
- Semua operasi tulis melewati `Antrean`, sehingga `put`, `hapus`, dan `checkpoint` tak pernah berselang-seling.

**Contoh 5 — tes: model, crash, korupsi, TTL, LRU, dan checkpoint.** Memakai `direktoriSementara()` (8.3) dan `propertiAsinkron(...)` (8.4).

```
import 'dart:io';
import 'dart:math';
import 'dart:typed_data';

import 'package:clock/clock.dart';
import 'package:kv_wal/domain/galat.dart';
import 'package:kv_wal/domain/rekaman.dart';
import 'package:kv_wal/infra/kv_store.dart';
import 'package:test/test.dart';

import 'helper.dart'; // direktoriSementara()
import 'properti.dart'; // propertiAsinkron(), properti()

typedef Jejak = ({int akhir, Map<String, String> keadaan});

/// Menjalankan n operasi acak pada store durabel; mengembalikan (jejak keadaan model, isi WAL).
Future<(List<Jejak>, Uint8List)> _rekamAcak(Random acak, Directory dir) async {
  final store = await KvStore.buka(dir.path);
  final wal = File('${dir.path}/data.wal');
  final model = <String, String>{};
  final jejak = <Jejak>[];

  final n = 1 + acak.nextInt(30);
  for (var i = 0; i < n; i++) {
    final kunci = 'k${acak.nextInt(6)}';
    if (i > 0 && acak.nextInt(4) == 0) {
      await store.hapus(kunci);
      model.remove(kunci);
    } else {
      final nilai = 'v${acak.nextInt(100)}';
      await store.put(kunci, nilai);
      model[kunci] = nilai;
    }
    jejak.add((akhir: wal.lengthSync(), keadaan: Map.of(model)));
  }
  final semua = wal.readAsBytesSync();
  await store.tutup();
  return (jejak, semua);
}

Map<String, String> _keadaanDi(List<Jejak> jejak, int batas) => jejak
    .lastWhere((j) => j.akhir <= batas, orElse: () => (akhir: 0, keadaan: const <String, String>{}))
    .keadaan;

void main() {
  propertiAsinkron('urutan operasi acak setara model Map, termasuk checkpoint dan buka ulang', (acak) async {
    final dir = direktoriSementara();
    var store = await KvStore.buka(dir.path, durabel: false);
    addTearDown(() => store.tutup());
    final model = <String, String>{};

    for (var langkah = 0; langkah < 60; langkah++) {
      final kunci = 'k${acak.nextInt(8)}';
      switch (acak.nextInt(20)) {
        case < 9:
          final nilai = 'v${acak.nextInt(1000)}';
          await store.put(kunci, nilai);
          model[kunci] = nilai;
        case < 13:
          final ada = await store.hapus(kunci);
          expect(ada, model.containsKey(kunci), reason: 'langkah $langkah');
          model.remove(kunci);
        case < 17:
          expect(store.get(kunci), model[kunci], reason: 'langkah $langkah');
        case 17:
          await store.checkpoint();
        default:
          await store.tutup();
          store = await KvStore.buka(dir.path, durabel: false);
      }
    }
    for (var i = 0; i < 8; i++) {
      expect(store.get('k$i'), model['k$i'], reason: 'akhir, kunci k$i');
    }
  }, putaran: 100);

  propertiAsinkron('crash di offset acak: rekaman utuh pulih, ekor rusak dipotong', (acak) async {
    final (jejak, semua) = await _rekamAcak(acak, direktoriSementara());
    final potong = acak.nextInt(semua.length + 1);

    final uji = direktoriSementara();
    File('${uji.path}/data.wal').writeAsBytesSync(Uint8List.sublistView(semua, 0, potong));
    final pulih = await KvStore.buka(uji.path);

    final harapan = _keadaanDi(jejak, potong);
    for (var i = 0; i < 6; i++) {
      expect(pulih.get('k$i'), harapan['k$i'], reason: 'potong=$potong, kunci k$i');
    }
    await pulih.tutup();

    final akhirUtuh = jejak.where((j) => j.akhir <= potong).fold<int>(0, (m, j) => max(m, j.akhir));
    expect(File('${uji.path}/data.wal').lengthSync(), akhirUtuh, reason: 'WAL harus dipotong ke rekaman utuh terakhir');
  }, putaran: 150);

  propertiAsinkron('satu bit WAL rusak: keadaan = rekaman sebelum yang rusak', (acak) async {
    final (jejak, semua) = await _rekamAcak(acak, direktoriSementara());
    final b = acak.nextInt(semua.length);
    final rusak = Uint8List.fromList(semua)..[b] ^= 1 << acak.nextInt(8);

    final batas = ({0, ...jejak.map((j) => j.akhir)}).toList()..sort();
    final akhirRekamanRusak = batas.firstWhere((a) => a > b);
    final awalRekamanRusak = batas[batas.indexOf(akhirRekamanRusak) - 1];

    final uji = direktoriSementara();
    File('${uji.path}/data.wal').writeAsBytesSync(rusak);
    final pulih = await KvStore.buka(uji.path);

    final harapan = _keadaanDi(jejak, awalRekamanRusak);
    for (var i = 0; i < 6; i++) {
      expect(pulih.get('k$i'), harapan['k$i'], reason: 'byte=$b, kunci k$i');
    }
    expect(pulih.byteDipotong, semua.length - awalRekamanRusak);
    await pulih.tutup();
  }, putaran: 150);

  test('TTL: kedaluwarsa tepat pada batasnya, tak hidup lagi setelah buka ulang, dibuang saat checkpoint', () async {
    var sekarang = DateTime.utc(2026, 12, 1, 12);
    await withClock(Clock(() => sekarang), () async {
      final dir = direktoriSementara();
      var store = await KvStore.buka(dir.path, durabel: false);
      await store.put('sesi', 'abc', ttl: const Duration(seconds: 10));
      await store.put('tetap', 'xyz');

      sekarang = sekarang.add(const Duration(seconds: 9, milliseconds: 999));
      expect(store.get('sesi'), 'abc');
      sekarang = sekarang.add(const Duration(milliseconds: 1));
      expect(store.get('sesi'), isNull); // tepat 10 detik
      expect(store.get('tetap'), 'xyz');

      await store.tutup();
      store = await KvStore.buka(dir.path, durabel: false); // rekaman 'sesi' ada di log
      expect(store.get('sesi'), isNull); // tetap kedaluwarsa: waktu disimpan absolut

      await store.checkpoint();
      final snap = File('${dir.path}/data.snap').readAsBytesSync();
      expect([for (final r in bacaRekaman(snap).rekaman) r.kunci], ['tetap']);
      await store.tutup();
    });
  });

  test('LRU: kunci tertua diusir dan tetap hilang setelah buka ulang', () async {
    final dir = direktoriSementara();
    var store = await KvStore.buka(dir.path, durabel: false, kapasitasLru: 2);
    await store.put('a', '1');
    await store.put('b', '2');
    expect(store.get('a'), '1'); // 'a' terbaru; 'b' tertua
    await store.put('c', '3'); // melampaui kapasitas: 'b' diusir
    expect(store.jumlah, 2);
    expect(store.get('b'), isNull);

    await store.tutup();
    store = await KvStore.buka(dir.path, durabel: false, kapasitasLru: 2);
    expect([store.get('a'), store.get('b'), store.get('c')], ['1', null, '3']);
    await store.tutup();
  });

  test('crash antara rename snapshot dan pangkas WAL: putar ulang di atas snapshot tetap benar', () async {
    final dir = direktoriSementara();
    final store = await KvStore.buka(dir.path, durabel: false);
    await store.put('a', '1');
    await store.put('b', '2');
    await store.hapus('a');
    await store.put('c', '3');
    final walSebelum = File('${dir.path}/data.wal').readAsBytesSync(); // WAL penuh sebelum checkpoint

    await store.checkpoint();
    await store.tutup();

    // Simulasi crash SEBELUM pangkas: snapshot baru ada, WAL lama masih utuh.
    final uji = direktoriSementara();
    File('${dir.path}/data.snap').copySync('${uji.path}/data.snap');
    File('${uji.path}/data.wal').writeAsBytesSync(walSebelum);

    final pulih = await KvStore.buka(uji.path, durabel: false);
    expect([pulih.get('a'), pulih.get('b'), pulih.get('c')], [null, '2', '3']);
    await pulih.tutup();
  });

  test('masukan di luar batas ditolak sebelum menyentuh disk dan store tetap dapat dipakai', () async {
    final store = await KvStore.buka(direktoriSementara().path, durabel: false);
    await expectLater(store.put('k', 'x' * (batasNilai + 1)), throwsArgumentError);
    await expectLater(store.put('k' * (batasKunci + 1), 'v'), throwsArgumentError);
    expect(() => store.put('k', 'v', ttl: Duration.zero), throwsArgumentError);
    await store.put('k', 'v');
    expect(store.get('k'), 'v');
    await store.tutup();
  });

  propertiAsinkron('fuzz berkas: WAL sembarang membuka tanpa galat; snapshot sembarang hanya KvKorup', (acak) async {
    final dir = direktoriSementara();
    File('${dir.path}/data.wal').writeAsBytesSync([
      for (var i = 0, n = acak.nextInt(300); i < n; i++) acak.nextInt(256),
    ]);
    final store = await KvStore.buka(dir.path, durabel: false);
    await store.tutup();

    final dir2 = direktoriSementara();
    File('${dir2.path}/data.snap').writeAsBytesSync([
      for (var i = 0, n = acak.nextInt(300); i < n; i++) acak.nextInt(256),
    ]);
    try {
      final s = await KvStore.buka(dir2.path, durabel: false);
      await s.tutup();
    } on KvKorup {
      // sah: snapshot tak utuh dilaporkan dengan galat yang dijanjikan
    }
  }, putaran: 300);
}
```

- **Tes model** membandingkan `KvStore` dengan `Map` biasa pada 60 operasi acak (put, hapus, get, checkpoint, tutup-lalu-buka-ulang); `durabel: false` dipakai agar cepat karena proses yang sama membaca berkas dari cache sistem. Model sederhana inilah spesifikasi yang dapat dieksekusi (8.1).
- **Tes crash** memakai oracle independen seperti di 10.2 Contoh 3: `jejak` mencatat panjang WAL dan keadaan model sesudah tiap operasi; prefiks sepanjang `potong` harus menghasilkan keadaan terakhir yang `akhir`-nya ≤ `potong`, dan WAL harus dipotong tepat ke rekaman utuh terakhir. Memotong di *mana pun*, termasuk di tengah kepala rekaman, tak boleh menyebabkan galat.
- **Tes korupsi** membalik satu bit di posisi acak `b`; rekaman yang memuat `b` ditemukan lewat batas-batas rekaman (`batas`), dan keadaan yang diharapkan adalah keadaan *sebelum* rekaman itu; byte yang dipotong dihitung dan diperiksa. Konsekuensi kebijakan K1 terlihat: semua rekaman *setelah* yang rusak hilang.
- **Tes TTL** memakai `withClock(Clock(() => sekarang), ...)` agar waktu dapat dimajukan tanpa menunggu, dan *bukan* `fakeAsync`, karena `KvStore` memakai I/O berkas sungguhan yang tak dapat berjalan di dalam `fakeAsync` (7.7). Pasangan `9,999 s` dan `+1 ms` membuktikan batas tepat; setelah buka ulang entri kedaluwarsa tetap tak hidup, dan checkpoint membuangnya.
- **Tes LRU** membuktikan pengusiran dan bahwa kunci yang diusir tetap hilang setelah buka ulang (karena rekaman `hapus` ditulis).
- **Tes checkpoint** mensimulasikan crash *antara* `rename` snapshot dan pemangkasan WAL dengan menyalin snapshot baru dan WAL lama ke direktori baru; hasilnya tetap benar karena putar ulang idempoten.
- **Tes batas** membuktikan masukan di luar batas ditolak *sebelum* menyentuh disk dan store tetap sehat; **tes fuzz berkas** membuktikan WAL sembarang selalu bisa dibuka (ekor dipotong), dan snapshot sembarang hanya menghasilkan `KvKorup`.
- `KvTerkunci` (dua proses) butuh proses terpisah untuk diuji, karena kunci POSIX berlaku per proses dan tak saling mengunci di dalam satu proses; tekniknya dari 8.3 (`Process.start`) dan dijadikan latihan.

**Contoh 6 — peninjauan atas Contoh 4 dan 5: dua temuan, perbaikan, dan tes regresi.**

Sebelum menulis dokumen di atas kode, saya membaca ulang `KvStore` terhadap invarian di `SPEC.md` dan menemukan dua celah. Keduanya semula hasil pembacaan kode, lalu dikonfirmasi dengan menjalankannya (Dart 3.14.1, Linux x64): tanpa perbaikan T1, tes model Contoh 5 gagal pada putaran pertama; kedua tes regresi di bawah merah sebelum perbaikan pada `buka`; dan sesudah perbaikan T1 dan T2 seluruh 14 tes hijau. Tetap jalankan tes **sebelum** menerapkan perbaikan di mesinmu, catat hasilnya di `docs/JURNAL_GALAT.md`, lalu terapkan perbaikan dan pastikan semuanya hijau.

- **T1, posisi berkas setelah `truncate`.** `truncate` mengubah ukuran berkas, bukan posisi baca-tulis `RandomAccessFile`. Pada `buka`, setelah seluruh WAL dibaca, posisi berada di akhir lama; pada `checkpoint`, `truncate(0)` juga meninggalkan posisi di akhir lama. Dokumentasi File.open menyatakan bahwa mode `append` sama dengan mode tulis kecuali berkas tidak dipotong; itu bukan janji bahwa setiap tulis selalu jatuh di akhir setelah posisi dipindah atau berkas dipotong. Bila tulis berikutnya jatuh di offset lama, berkas memuat lubang berisi nol; saat dibuka lagi, pembaca berhenti di lubang itu (panjang 0) dan membuang semua rekaman sesudahnya, sehingga data terkonfirmasi hilang. Prinsipnya: jangan bergantung pada perilaku implisit; tetapkan posisi secara eksplisit setiap kali ukuran berubah.
- **T2, kapasitas LRU tak dipulihkan saat buka.** `put` menulis rekaman `put`, lalu rekaman `hapus` untuk pengusiran. Crash di antara keduanya meninggalkan WAL yang memuat `put` tanpa pengusirannya; setelah dibuka, `jumlah` melebihi kapasitas sampai `put` berikutnya, melanggar invarian 3 di SPEC. Hal yang sama terjadi bila store dibuka dengan kapasitas lebih kecil daripada sebelumnya. Perbaikannya: usir kelebihan saat `buka`, dan lepaskan handle (beserta kunci) bila pengusiran itu gagal.

```diff
--- a/lib/infra/kv_store.dart
+++ b/lib/infra/kv_store.dart
@@ KvStore.buka @@
     var dipotong = 0;
     if (hasil.akhirValid < bytes.length) {
       dipotong = bytes.length - hasil.akhirValid;
       await wal.truncate(hasil.akhirValid);
       await wal.flush();
     }
-    return KvStore._(direktori, wal, data, durabel, kapasitasLru, hasil.akhirValid, dipotong);
+    await wal.setPosition(hasil.akhirValid); // T1: posisi eksplisit di akhir rekaman valid
+    final store = KvStore._(direktori, wal, data, durabel, kapasitasLru, hasil.akhirValid, dipotong);
+    try {
+      await store._usirBilaPenuh(); // T2: pulihkan kapasitas (crash di sela put dan pengusiran, atau kapasitas diturunkan)
+    } catch (_) {
+      await wal.close(); // lepaskan kunci bila gagal
+      rethrow;
+    }
+    return store;
   }
@@ KvStore.checkpoint @@
         await tmp.rename('$_dir/data.snap');
         await _wal.truncate(0);
+        await _wal.setPosition(0); // T1
         await _wal.flush();
         _ukuranWal = 0;
```

```dart
// Tambahkan ke test/kv_store_test.dart (impor dan helper sama dengan Contoh 5)
test('menulis setelah ekor dipotong tetap terbaca setelah buka ulang (T1)', () async {
  final dir = direktoriSementara();
  final awal = await KvStore.buka(dir.path, durabel: false);
  await awal.put('a', '1');
  await awal.put('b', '2');
  await awal.tutup();

  final wal = File('${dir.path}/data.wal');
  wal.writeAsBytesSync([...wal.readAsBytesSync(), 1, 2, 3, 4, 5]); // ekor rusak: lima byte sampah

  var store = await KvStore.buka(dir.path, durabel: false);
  expect(store.byteDipotong, 5);
  await store.put('c', '3'); // ditulis SETELAH pemotongan
  await store.tutup();

  store = await KvStore.buka(dir.path, durabel: false);
  expect([store.get('a'), store.get('b'), store.get('c')], ['1', '2', '3']);
  await store.tutup();
});

test('kapasitas LRU dipulihkan saat buka: crash di sela put dan pengusiran (T2)', () async {
  final dir = direktoriSementara();
  final log = BytesBuilder()
    ..add(kodekanRekaman(Op.put, 'a', '1', 0))
    ..add(kodekanRekaman(Op.put, 'b', '2', 0))
    ..add(kodekanRekaman(Op.put, 'c', '3', 0)); // tanpa rekaman hapus pengusiran
  File('${dir.path}/data.wal').writeAsBytesSync(log.toBytes());

  var store = await KvStore.buka(dir.path, durabel: false, kapasitasLru: 2);
  expect(store.jumlah, 2);
  expect(store.get('a'), isNull);
  await store.tutup();

  store = await KvStore.buka(dir.path, durabel: false, kapasitasLru: 2);
  expect([store.get('a'), store.get('b'), store.get('c')], [null, '2', '3']);
  await store.tutup();
});
```

- `setPosition(hasil.akhirValid)` dipanggil di jalur normal maupun jalur pemotongan. Pada jalur tanpa pemotongan posisi memang sudah di sana, sehingga panggilan itu tak berbahaya dan tak ada cabang khusus yang bisa terlupa.
- `catch (_) { await wal.close(); rethrow; }` melepas kunci proses. Tanpa itu, galat I/O saat pengusiran membuat proses menahan kunci sampai berakhir; `rethrow` mempertahankan galat dan jejak tumpukan aslinya.
- Tes T1 menambahkan lima byte sampah di ekor, memastikan `byteDipotong` bernilai 5, menulis **setelah** pemotongan, lalu membuka ulang. **Terverifikasi:** pada Dart 3.14.1 di Linux x64 tes ini merah sebelum perbaikan (nilai ketiga hilang: `[1, 2, null]`) dan hijau sesudahnya, jadi mode `append` memang tidak menjamin penulisan di akhir setelah berkas dipotong; di platform lain hasilnya dapat berbeda, dan eksplisit tetap lebih baik daripada bergantung pada perilaku implementasi. Jalur `checkpoint` tercakup tes model (Contoh 5): tanpa `setPosition(0)` setelah `truncate(0)`, tes model gagal pada putaran pertama dengan gejala nilai lama muncul kembali setelah buka ulang (diharapkan `null`, didapat `v8`), karena rekaman sesudah checkpoint tertulis di balik lubang nol dan terbuang saat pembacaan.
- Tes T2 membuat WAL berisi tiga `put` tanpa rekaman pengusiran, teknik crash buatan tangan yang sama dengan Contoh 5. Sebelum perbaikan, tes ini pasti merah (`jumlah` bernilai 3, bukan 2); itu bukti deterministik bahwa invarian 3 sebelumnya tak terjaga setelah pemulihan.

**Contoh 7 — model ancaman terisi (`docs/ANCAMAN.md`, satu halaman).**

```markdown
# Model Ancaman: kv_wal

## Aset
1. Integritas dan durabilitas data terkonfirmasi: put yang sudah kembali tak boleh hilang.
2. Ketersediaan: store dapat dibuka kembali setelah crash.
3. Kerahasiaan nilai BUKAN aset yang dilindungi di v1 (lihat Di luar cakupan).

## Aktor dan kemampuan
- Pemanggil sah: memanggil API dengan kunci dan nilai apa pun.
- Pemanggil ceroboh atau terkompromi: mengirim kunci atau nilai sangat besar, ttl tak masuk akal.
- Proses lain milik pengguna yang sama: dapat membuka berkas data atau membuka store yang sama.
- Kegagalan lingkungan: daya mati, disk penuh, berkas terpotong atau rusak sebagian.

## Batas kepercayaan
1. Argumen API publik (kunci, nilai, ttl, kapasitas): tak tepercaya sampai divalidasi.
2. Isi data.wal dan data.snap saat dibuka: dapat rusak atau diubah.
3. Direktori data: dipercaya penuh; izin diatur pemanggil.

## Ancaman (STRIDE ringkas)
| Kategori | Ancaman | Mitigasi | Bukti | Risiko residual |
| --- | --- | --- | --- | --- |
| Tampering | ekor WAL setengah tertulis atau byte rusak | panjang dan CRC32 per rekaman; berhenti di rekaman rusak pertama dan potong sisanya (K1) | test/pemulihan_test.dart, test/korupsi_test.dart | korupsi di tengah log menghilangkan semua rekaman sesudahnya |
| Tampering | berkas diubah sengaja lalu CRC dihitung ulang | tidak ada: CRC bukan MAC (K6) | - | tak terdeteksi; butuh HMAC berkunci, di luar cakupan v1 |
| Tampering | snapshot rusak | ditulis atomik; bila rusak dilaporkan KvKorup dan tak diterapkan sebagian | test/fuzz_dekoder_test.dart (fuzz berkas) | tak ada salinan cadangan: snapshot rusak berarti data sebelum checkpoint hilang |
| Tampering | dua proses menulis WAL yang sama | kunci eksklusif advisory; KvTerkunci | belum ada (Latihan L1) | hanya melindungi dari proses yang mematuhi kunci |
| Denial of service | panjang rekaman rusak atau jahat memicu alokasi raksasa | batas 64 MiB; pembaca tak pernah mengalokasikan sebesar panjang yang belum divalidasi | test/fuzz_dekoder_test.dart | WAL dibaca utuh ke memori saat buka: memori puncak sebesar WAL (K4) |
| Denial of service | kunci atau nilai raksasa | batas 1 KiB dan 1 MiB divalidasi sebelum menyentuh disk | tes batas (Contoh 5) | tanpa LRU jumlah entri tak terbatas; RAM dapat habis |
| Denial of service | disk penuh atau galat I/O di tengah tulis | fail-stop: store berhenti dan melapor KvTerhenti (K3) | belum ada (Latihan L2) | store tak dapat dipakai sampai dibuka ulang; ekor setengah tertulis dipotong saat buka |
| Information disclosure | nilai terbaca langsung dari berkas | tidak ada: tanpa enkripsi (non-tujuan); izin direktori diatur pemanggil | - | siapa pun yang dapat membaca berkas membaca seluruh data |
| Information disclosure | rahasia bocor lewat pesan galat | pesan hanya memuat offset dan nama direktori, bukan kunci atau nilai | tinjauan kode | nama direktori dapat muncul di log |
| Repudiation | tak ada jejak siapa mengubah apa | tidak ada (non-tujuan) | - | tak ada audit |

## Di luar cakupan
- Enkripsi data diam, autentikasi pemanggil, replikasi, audit: non-tujuan v1.
- Penyerang berhak istimewa (root) dan penyerang yang mengendalikan direktori data, termasuk symlink race: direktori dianggap milik pemanggil dengan izin ketat.
- Spoofing dan elevation of privilege: tak berlaku, karena v1 tak punya identitas, jaringan, atau pembagian hak di dalam proses.
```

- Sepuluh baris cukup untuk satu halaman karena yang dipilih adalah ancaman yang paling mungkin (crash, korupsi, masukan besar) dan paling merusak (kehilangan data terkonfirmasi), bukan seluruh daftar STRIDE.
- Kolom **Bukti** ditulis jujur: dua baris bertanda *belum ada* menjadi Latihan L1 dan L2. Rubrik mesin tak memeriksa isi kolom ini; yang menjaganya adalah kebiasaanmu dan review.
- Baris panjang rekaman menunjukkan kehalusan yang sering terlewat: batas 64 MiB melindungi pembaca dari panjang yang rusak, tetapi memori puncak saat membuka tetap ditentukan ukuran WAL karena `buka` membacanya utuh. Itu risiko residual yang diakui, ditangani lewat K4 dan Latihan L4.
- Risiko residual terbesar proyek ini adalah dua baris pertama: korupsi di tengah log dan manipulasi sengaja. Keduanya sengaja diterima di v1 dan tercatat sebagai keputusan, bukan terlewat.

**Contoh 8 — Catatan Keputusan Desain terisi (`docs/KEPUTUSAN.md`).**

```markdown
# Catatan Keputusan Desain: kv_wal

## Ringkasan
kv_wal adalah penyimpan kunci-nilai lokal berbasis write-ahead log yang tak kehilangan perubahan terkonfirmasi setelah crash. Sumbu yang paling dikorbankan: kecepatan tulis (flush per tulis) dan efisiensi memori (seluruh data di RAM, WAL dibaca utuh saat buka). Keamanan hanya dipertahankan sebagian: tanpa enkripsi dan tanpa MAC.

## Alasan memilih proyek
Proyek 2 adalah satu-satunya yang seluruh prasyaratnya tercakup di materi Fase 1-9 (peta kesiapan, Fase 10 bagian 0). Risiko yang diterima: hardening keamanan lanjutan menunggu Fase Keamanan.

## Tabel sumbu
| Sumbu | Status | Keputusan | Alasan | Bukti |
| --- | --- | --- | --- | --- |
| Kebenaran | dipertahankan | domain murni, tes model, properti, fuzz | inti proyek | test/model_test.dart, test/fuzz_dekoder_test.dart |
| Ketahanan | dipertahankan | WAL dan CRC32, ekor dipotong, checkpoint atomik, putar ulang idempoten | perubahan terkonfirmasi tak boleh hilang | test/pemulihan_test.dart, test/checkpoint_crash_test.dart |
| Keamanan | dipertahankan sebagian | batas ukuran, kunci proses, fail-stop; tanpa enkripsi dan MAC | lihat ANCAMAN.md | docs/ANCAMAN.md |
| Kecepatan | **dikorbankan sebagian** | flush per tulis pada mode durabel | durabilitas lebih penting daripada throughput | docs/BENCHMARK.md (diisi di 10.4) |
| Efisiensi | **dikorbankan sebagian** | seluruh entri di RAM; WAL dibaca utuh saat buka | kesederhanaan | docs/BENCHMARK.md (RSS, diisi di 10.4) |
| Keterawatan | dipertahankan | lib/domain murni, lib/infra tipis | domain dapat dites tanpa disk | tool/cek_arsitektur.dart |

## Keputusan utama
### K1: ekor WAL yang rusak dipotong, bukan ditolak
- Konteks: crash di tengah tulis meninggalkan rekaman setengah.
- Keputusan: saat buka, berhenti di rekaman rusak pertama dan potong sisanya.
- Konsekuensi: (+) pemulihan otomatis; (-) korupsi di tengah log menghilangkan semua rekaman sesudahnya.
- Alternatif ditolak: gagal keras (ketersediaan buruk); pindai ke rekaman berikutnya (ambigu).
- Ditinjau ulang bila: ada kebutuhan replikasi atau verifikasi per rekaman yang lebih kuat.

### K2: keterbaruan dari get tidak dipersist
- Konteks: LRU memakai urutan peta; get memindahkan kunci ke ujung.
- Keputusan: hanya rekaman put dan hapus yang ditulis; setelah buka, urutan LRU = urutan tulis.
- Konsekuensi: (+) get murah, tanpa I/O; (-) setelah buka, kunci yang sering dibaca dapat diusir lebih dulu daripada kunci yang baru ditulis.
- Alternatif ditolak: rekaman sentuh per get (membuat membaca menulis).
- Ditinjau ulang bila: store dipakai terutama sebagai cache dengan pola baca berat.

### K3: galat I/O pada tulis menghentikan store (fail-stop)
- Konteks: tulis yang gagal dapat meninggalkan ekor log setengah tertulis.
- Keputusan: tandai store terhenti; semua operasi berikutnya melempar KvTerhenti.
- Konsekuensi: (+) tak ada rekaman yang terkubur di atas ekor rusak; (-) ketersediaan turun sampai dibuka ulang.
- Alternatif ditolak: coba lagi dan lanjut menulis (menanam korupsi senyap).
- Ditinjau ulang bila: galat sementara (misalnya disk penuh yang segera lega) menjadi kasus umum.

### K4: seluruh data di RAM; WAL dibaca utuh saat buka
- Konteks: kesederhanaan dan get O(1) tanpa I/O.
- Keputusan: peta penuh di memori; buka membaca seluruh WAL.
- Konsekuensi: (+) kode kecil dan dapat dibuktikan; (-) memori puncak saat buka tidak lebih kecil dari ukuran WAL, dan waktu buka linear.
- Alternatif ditolak: indeks offset ke berkas; pembaca streaming (Latihan L4).
- Ditinjau ulang bila: data mendekati sebagian besar memori, atau waktu buka melampaui anggaran di BENCHMARK.md.

### K5: durabel menjadi bawaan; mode non-durabel hanya untuk tes dan beban sekali pakai
- Konteks: flush per tulis adalah biaya terbesar.
- Keputusan: durabel bawaan; non-durabel harus diminta eksplisit.
- Konsekuensi: (+) aman secara bawaan; (-) throughput rendah.
- Alternatif ditolak: flush berkala; group commit (lihat 10.2 bagian D, dinilai di 10.4).
- Ditinjau ulang bila: hasil 10.4 menunjukkan group commit lolos kriteria penerimaan.

### K6: CRC32, bukan MAC
- Konteks: ancaman yang dibela adalah korupsi tak sengaja.
- Keputusan: CRC32 per rekaman.
- Konsekuensi: (+) murah dan cukup untuk korupsi acak; (-) manipulasi sengaja tak terdeteksi.
- Alternatif ditolak: HMAC berkunci (butuh pengelolaan kunci, materi Fase Keamanan).
- Ditinjau ulang bila: berkas data berada di tempat yang dapat ditulis pihak tak tepercaya.

## Optimasi: diterima dan ditolak
Diisi dari docs/BENCHMARK.md setelah 10.4, lengkap dengan kriteria yang dipakai. Jangan menulis angka sebelum mengukur.
```

- Ringkasan tiga kalimat menjawab pembaca yang hanya punya satu menit: apa ini, apa yang dikorbankan, apa yang tak dijanjikan.
- Setiap keputusan memuat konsekuensi **positif dan negatif**; entri tanpa sisi negatif terbaca seperti iklan. Kolom *Ditinjau ulang bila* mengubah keputusan dari vonis menjadi hipotesis yang punya tanggal kedaluwarsa.
- Baris Kecepatan dan Efisiensi merujuk `BENCHMARK.md` yang belum ada angkanya: itu disengaja. Keputusan boleh ditulis lebih dulu, tetapi klaim berangka menunggu pengukuran.

**Contoh 9 — perkakas proyek dan rencana pengukuran.** Kerangka ini yang membuat `tool/cek_rubrik.dart` (10.1) dapat lulus: ketiga mode strict, satu perintah `just cek`, dan README yang memuat cara menjalankan serta keputusan.

```bash
dart create -t console kv_wal && cd kv_wal
dart pub add clock
dart pub add --dev test lints
mkdir -p docs tool lib/domain lib/infra test
```

```yaml
# analysis_options.yaml
include: package:lints/recommended.yaml

analyzer:
  language:
    strict-casts: true
    strict-inference: true
    strict-raw-types: true

linter:
  rules:
    - avoid_dynamic_calls
    - unawaited_futures
```

```text
# justfile
set shell := ["bash", "-euo", "pipefail", "-c"]

cek: analisis uji rubrik

analisis:
    dart analyze --fatal-infos

uji:
    dart test

rubrik:
    dart run tool/cek_rubrik.dart

bench:
    mkdir -p build
    dart compile exe tool/bench.dart -o build/bench
    ./build/bench jalan --keluar=build/hasil.json
```

```markdown
# kv_wal
Penyimpan kunci-nilai lokal tahan crash (WAL dan snapshot).

## Menjalankan
- just cek: analisis, tes, dan rubrik
- just bench: benchmark AOT (dibuat di 10.4)

## Keputusan
Ringkasan di docs/KEPUTUSAN.md, model ancaman di docs/ANCAMAN.md, spesifikasi di docs/SPEC.md.

## Hasil ukur
Diisi dari docs/BENCHMARK.md setelah 10.4.
```

- `strict-casts`, `strict-inference`, dan `strict-raw-types` adalah tiga mode yang dicari rubrik. `avoid_dynamic_calls` menangani `dynamic`; seperti dicatat di audit, tak ada lint untuk operator `!`, jadi butir itu tetap dijaga `tool/cek_rubrik.dart`.
- `unawaited_futures` penting untuk store ini: `put` yang lupa di-`await` membuat pemanggil mengira data sudah tercatat padahal log belum ditulis.
- `cek` hanyalah rangkaian dependensi; `set shell` dengan `pipefail` membuat kegagalan di tengah perintah tak tertelan. Kode keluar 1 dari `cek_rubrik.dart` otomatis menggagalkan `just cek`.
- Kode 10.2 hanya memakai fitur bahasa yang ada sejak Dart 3.0 (record, pola, `final class`); batas bawah SDK di `pubspec.yaml` boleh diset mengikuti SDK yang kamu pakai.
- README memuat tepat kata yang diperiksa rubrik (`just cek`, `Keputusan`). Ingat hukum Goodhart: README yang hanya berisi kata kunci lulus rubrik tetapi gagal tujuannya; review manusia yang menilai mutu.

**Rencana pengukuran (diisi dan dijalankan di 10.4).** Tulis pertanyaan dan hipotesisnya **sebelum** mengukur; yang tak dapat dibantah oleh hasil bukan hipotesis.

| Pertanyaan | Skenario | Metrik | Hipotesis (tanpa angka) |
| --- | --- | --- | --- |
| Berapa harga durabilitas? | 10.000 put berurutan, durabel lawan non-durabel | median dan p95 per put; throughput | durabel jauh lebih lambat; selisihnya diukur dan dicatat |
| Berapa harga membuka store? | WAL dengan 10 ribu, 100 ribu, dan 1 juta rekaman | waktu buka; RSS puncak | linear terhadap ukuran WAL |
| Seberapa cepat get? | 1 juta get acak pada store 100 ribu entri | median dan p95 | stabil dan jauh di bawah put |
| Berapa harga checkpoint? | checkpoint pada 100 ribu dan 1 juta entri | waktu; RSS puncak | linear; RSS puncak naik di atas data karena salinan daftar entri |

Kandidat optimasi yang akan dinilai dengan kriteria tertulis di 10.4 (rubrik menuntut satu diterima dan satu ditolak): **O1** group commit (beberapa put berbagi satu flush); **O2** pembaca streaming saat buka agar WAL tak dimuat utuh; **O3** pemakaian ulang buffer penulisan untuk mengurangi alokasi per rekaman. Jangan memutuskan sebelum ada angka.

**Latihan terarah (L1–L5).** Kerjakan berurutan; tiap latihan ditutup dengan tes dan satu baris di jurnal galat.

- **L1, uji `KvTerkunci` lintas proses.** Buat skrip pembantu yang membuka store, mencetak `siap`, lalu menunggu masukan; jalankan dengan `Process.start` (8.3), tunggu `siap`, lalu buka direktori yang sama dari proses induk dan harapkan `KvTerkunci`. Setelah anak berakhir, buka harus berhasil. Mengapa harus dua proses? Kunci POSIX berlaku per proses.
- **L2, suntik kegagalan I/O untuk `KvTerhenti`.** Ekstrak antarmuka kecil untuk operasi berkas log (tulis, flush, potong, tutup), buat implementasi palsu yang melempar `FileSystemException` pada tulis ke-N, dan buktikan: setelah `KvTerhenti`, semua operasi berikutnya melempar `KvTerhenti`, dan membuka ulang memulihkan rekaman utuh terakhir. Ini penerapan port dan adapter dari 9.1.
- **L3, kebijakan checkpoint otomatis.** Tambahkan ambang ukuran WAL (memakai `_ukuranWal`). Tulis invarian barunya di SPEC lebih dulu, lalu tes, lalu ukur: put yang memicu checkpoint membentuk ekor panjang p95; catat sebagai pengorbanan.
- **L4, pembaca streaming.** Ganti pembacaan utuh saat `buka` dengan pembaca bertahap (kerangkanya ada di bagian D) dan ukur RSS sebelum dan sesudah memakai `ProcessInfo.maxRss`. Putuskan diterima atau ditolak dengan kriteria 10.4.
- **L5, nilai biner (v2).** Ubah nilai dari `String` menjadi `Uint8List`. Apa yang berubah di format, invarian, dan batas? Rancang byte versi di kepala berkas dan migrasi dari v1; catat di KEPUTUSAN.md.

### D. Opsi Kode Lain untuk Logika yang Sama

| Keputusan | Pilihan | Kelebihan | Kekurangan |
| --- | --- | --- | --- |
| Durabilitas | flush per tulis (dipilih) | tak ada jendela kehilangan | paling lambat |
| Durabilitas | flush berkala | cepat | tulisan di jendela terakhir bisa hilang |
| Durabilitas | group commit | tetap durabel dan lebih cepat pada beban bersamaan | tak cocok dengan antrean serial; butuh memisahkan tahap tulis dan konfirmasi |
| Durabilitas | tanpa flush | tercepat | tak tahan crash |
| Format rekaman | biner: panjang, CRC32, payload (dipilih) | ringkas; torn write terdeteksi | tak terbaca manusia |
| Format rekaman | JSON per baris dengan CRC | terbaca dan dapat di-grep | lebih besar; parse lebih mahal |
| Ekor rusak | potong (dipilih) | pemulihan otomatis | korupsi di tengah log membuang sisanya |
| Ekor rusak | gagal keras | tak ada data hilang diam-diam | store tak dapat dibuka tanpa campur tangan |
| Ekor rusak | pindai maju dengan penanda sinkronisasi | menyelamatkan rekaman sesudah yang rusak | penanda dapat muncul di dalam data; ambigu |
| Snapshot | tulis sementara, flush, rename (dipilih) | atomik di tingkat berkas | durabilitas entri direktori bergantung sistem berkas |
| Snapshot | tulis langsung ke berkas | sederhana | crash di tengah merusak snapshot |
| Snapshot | dua berkas bergantian (A/B) dengan penanda generasi | selalu ada salinan lama yang utuh | lebih rumit |
| Indeks | seluruh data di RAM (dipilih) | sederhana; get tanpa I/O | memori dan waktu buka linear |
| Indeks | kunci dan offset di RAM, nilai di berkas (gaya Bitcask) | nilai tak memenuhi RAM | membaca = I/O; butuh kompaksi |
| Konkurensi | antrean serial (dipilih) | mudah dibuktikan | satu penulis |
| Konkurensi | isolate pemilik tunggal | memisahkan beban kerja | biaya salin pesan; lebih rumit |
| Seluruh solusi | SQLite lewat FFI | transaksi dan WAL yang teruji, indeks | dependensi native; bukan latihan membangun |

Catatan jujur tentang baris terakhir: untuk produksi, memakai mesin yang sudah teruji hampir selalu lebih tepat daripada WAL buatan sendiri. Proyek ini ada untuk memahami *mengapa* mesin itu dirancang begitu, dan untuk membuktikan sumbu-sumbunya satu per satu.

**Alternatif 1 — pembaca bertahap (kerangka Latihan L4).** Logika validasinya sama dengan `bacaRekaman`; bedanya, rekaman dihasilkan satu per satu sehingga pemanggil dapat memprosesnya tanpa menampung semua hasil. Letakkan di `lib/domain/rekaman.dart` agar `_uraiPayload` dapat dipakai.

```dart
final class PembacaRekaman {
  PembacaRekaman(this._data);
  final Uint8List _data;

  /// Offset tepat setelah rekaman valid terakhir yang sudah dihasilkan.
  int akhirValid = 0;

  /// Sekali pakai: memanggil lagi melanjutkan dari akhirValid.
  Iterable<Rekaman> baca() sync* {
    final bd = ByteData.sublistView(_data);
    while (akhirValid + 8 <= _data.length) {
      final panjang = bd.getUint32(akhirValid, Endian.little);
      final crc = bd.getUint32(akhirValid + 4, Endian.little);
      if (panjang < 13 || panjang > batasRekaman) return;
      final akhir = akhirValid + 8 + panjang;
      if (akhir > _data.length) return;
      final payload = Uint8List.sublistView(_data, akhirValid + 8, akhir);
      if (crc32(payload) != crc) return;
      final rekaman = _uraiPayload(payload);
      if (rekaman == null) return;
      akhirValid = akhir; // maju HANYA setelah rekaman terbukti valid
      yield rekaman;
    }
  }
}
```

- `sync*` membuat `baca()` malas: tiap `yield` menyerahkan satu rekaman, dan pemanggil dapat berhenti kapan saja. `return;` di dalam `sync*` mengakhiri aliran, setara `break` pada versi awal.
- `akhirValid` bergeser sebelum `yield`, sehingga saat pemanggil memegang sebuah rekaman, offset itu sudah mencakupnya. Di akhir iterasi, nilainya persis offset pemotongan yang dibutuhkan `buka`.
- Perhatikan jebakan: objek ini menyimpan keadaan. Memanggil `baca()` dua kali tidak mengulang dari awal. Itu sebabnya dikomentari *sekali pakai*; versi fungsi murni `bacaRekaman` tak punya jebakan ini, harga dari kemampuan bertahap.

**Alternatif 2 — JSON per baris dengan CRC di awal baris.** Terbaca manusia dan dapat di-`grep`; baris tanpa akhir baris atau dengan CRC salah adalah rekaman rusak. `jsonEncode` meloloskan karakter baris baru di dalam nilai, sehingga satu rekaman selalu satu baris.

```dart
String kodekanBaris(Op op, String kunci, String? nilai, int kedaluwarsaMs) {
  final isi = jsonEncode({'op': op.name, 'k': kunci, 'v': nilai, 'e': kedaluwarsaMs});
  final crc = crc32(utf8.encode(isi)).toRadixString(16).padLeft(8, '0');
  return '$crc $isi\n';
}

Rekaman? uraiBaris(String baris) {
  if (baris.length < 10 || baris[8] != ' ') return null;
  final isi = baris.substring(9);
  final crc = crc32(utf8.encode(isi)).toRadixString(16).padLeft(8, '0');
  if (crc != baris.substring(0, 8)) return null;

  try {
    final json = jsonDecode(isi);
    if (json case {'op': String namaOp, 'k': String kunci, 'v': String? nilai, 'e': int kedaluwarsa}) {
      final op = Op.values.asNameMap()[namaOp];
      if (op != null) return Rekaman(op, kunci, nilai, kedaluwarsa);
    }
  } on FormatException {
    // JSON tak valid: perlakukan sebagai rekaman rusak
  }
  return null;
}
```

- Pola peta `{'op': String namaOp, ...}` memeriksa bentuk sekaligus mengikat variabel bertipe, jadi tak ada `dynamic` atau `!` (rubrik 10.1). Pola `'v': String? nilai` cocok untuk string maupun `null`, dan `kodekanBaris` selalu menyertakan kunci `v`.
- Harganya: log lebih besar (angka dan kunci JSON diulang di tiap rekaman) dan parse lebih mahal. Pilihan biner dipertahankan karena sumbu efisiensi; pilihan JSON menang di keterbacaan. Ini contoh pengorbanan antarsumbu yang bisa kamu ukur di 10.4.

**Alternatif 3 — group commit (tanpa kode, hanya syarat kebenaran).** Gagasannya: beberapa `put` yang datang bersamaan berbagi satu `flush`. Mengubah `_tulis` saja tak cukup, dan versi yang tampak mudah mudah salah. Syaratnya:

1. Penulisan ke `RandomAccessFile` tetap serial, karena operasi asinkron pada satu handle tak boleh tumpang tindih; yang dibagi hanya `flush`.
2. `put` baru kembali setelah `flush` yang mencakup rekamannya selesai; jika tidak, janji durabilitas (invarian 2) dilanggar.
3. Kegagalan `flush` menggagalkan **semua** `put` dalam kelompok dan memicu fail-stop (K3).
4. Memori diubah dalam urutan WAL, dan hanya setelah `flush` kelompoknya berhasil, agar `get` tak melihat data yang belum durabel.

Karena syarat 1 sampai 4 menyentuh `Antrean`, kelompok, dan penanganan galat sekaligus, group commit diperlakukan sebagai kandidat optimasi O1 yang dinilai di 10.4, bukan tambahan langsung.

### E. Terminologi Esensial

- **Write-ahead log (WAL)** — log tempat niat perubahan ditulis dan di-*flush* sebelum memengaruhi keadaan memori. **Putar ulang (*replay*)** — menerapkan rekaman log berurutan untuk membangun kembali keadaan.
- **Snapshot** — salinan lengkap keadaan pada satu titik. **Checkpoint** — menulis snapshot baru lalu memangkas WAL. **Kompaksi** — membuang entri usang (kedaluwarsa, tertimpa) saat checkpoint.
- **Torn write** — penulisan yang terputus sehingga rekaman hanya sebagian tertulis. **Ekor** — bagian akhir log, tempat torn write terjadi.
- **CRC32** — kode deteksi galat untuk korupsi acak; bukan MAC dan tak melindungi dari manipulasi sengaja.
- **Idempoten** — menerapkan operasi berulang memberi hasil sama dengan sekali. **Last-writer-wins** — nilai terakhir yang ditulis untuk sebuah kunci menang.
- **Fail-stop** — berhenti dan melapor saat keadaan tak lagi dapat dipercaya, bukan melanjutkan.
- **Kunci advisory** — kunci berkas yang hanya berlaku bagi proses yang memilih mematuhinya.
- **TTL** — umur hidup entri, disimpan sebagai waktu kedaluwarsa absolut. **LRU** — kebijakan mengusir entri yang paling lama tak disentuh.
- **Oracle (tes)** — sumber hasil harapan yang independen dari kode yang diuji. **Little-endian** — byte paling tak signifikan lebih dulu.
- **`flush`** — memaksa data dari buffer ke perangkat. **Group commit** — beberapa operasi berbagi satu `flush`.

### F. Visualisasi (ASCII)

```text
data/
├─ data.snap       snapshot: rekaman put berurutan (harus utuh; rusak = KvKorup)
├─ data.snap.tmp   sementara, hanya ada selama checkpoint
└─ data.wal        log: put dan hapus ditambahkan di ekor; dikunci eksklusif

satu rekaman:
 0         4         8                              8+panjang
 ├─────────┼─────────┼─────────────────────────────────┤
 │ panjang │  crc32  │ payload                         │
 │ u32 LE  │ u32 LE  │ op(1) kedaluwarsa(8) pjgKunci(4)│
 │         │         │ kunci(n) nilai(sisa)            │
 └─────────┴─────────┴─────────────────────────────────┘
 crc32 dihitung atas payload; panjang = ukuran payload (minimum 13)
```

```text
put(kunci, nilai, ttl)
  │ ttl tak positif ─► ArgumentError
  ▼
 Antrean (serial)
  ▼
 _tulis:  kodekan (kunci atau nilai melebihi batas ─► ArgumentError, disk belum tersentuh)
  │       tulis ke WAL ─► flush bila durabel
  │       galat I/O ─► tandai terhenti ─► KvTerhenti
  ▼
 terapkan ke memori          (baru setelah log berhasil)
  ▼
 usir bila melebihi kapasitas (rekaman hapus dulu, lalu memori)
```

```text
buka(direktori)
  ├─ data.snap ada? ─► baca ─► tak utuh ─► KvKorup
  │                          └─ utuh ─► terapkan semua rekaman
  ├─ data.wal: buka mode append ─► kunci eksklusif ─► gagal ─► KvTerkunci
  ├─ baca seluruh WAL ─► bacaRekaman ─► terapkan rekaman valid
  ├─ ekor rusak? ─► truncate ke akhirValid ─► setPosition(akhirValid)      (T1)
  └─ usir kelebihan kapasitas ─► store siap                                (T2)
```

```text
checkpoint:  [1] salin entri   [2] tulis tmp + flush   [3] rename tmp ke snap   [4] truncate WAL

crash setelah       keadaan berkas                               hasil buka
─────────────       ──────────────────────────────────────       ─────────────────────────────
[1] atau selama [2] snap lama + WAL penuh (+ tmp setengah)       benar (tmp diabaikan)
[3]                 snap baru + WAL penuh                        benar (putar ulang idempoten)
[4]                 snap baru + WAL kosong                       benar
```

### G. Hubungan dengan Modul Lain

- **Memakai:** Fase 5 (galat sebagai tipe domain), 6 (pengukuran), 7 (`Antrean` di 7.8, jam virtual di 7.7), 8 (properti dan oracle di 8.1 dan 8.4, `direktoriSementara` dan `Process.start` di 8.3), serta 9 (batas dan port-adapter di 9.1, ADR di 9.4); dan seluruh 10.1 sebagai kerangka dokumen.
- **Prasyarat bagi:** 10.4 (harness benchmark memakai K4, K5, dan kandidat O1 sampai O3 dari modul ini) dan 10.5 (evaluasi diri menilai proyek rujukan ini sebagai contoh).
- **Dikembangkan di:** Fase Keamanan (MAC berkunci, enkripsi data diam, hardening, rantai pasok) setelah ia dibuat; 10.3 memakai kerangka yang sama untuk empat proyek lain.

### H. Tips & Praktik Terbaik

- Tulis tes crash **sebelum** kode pemulihannya: potong WAL di offset acak, dengan oracle yang independen dari pembaca (Contoh 3 dan 5).
- Jangan menyimpulkan kecepatan atau ketahanan dari mode `durabel: false`; pakai hanya untuk tes logika yang perlu cepat.
- Setiap kali ukuran berkas berubah (`truncate`), atur posisi secara eksplisit. Jangan menggantungkan kebenaran pada perilaku implisit sebuah mode (T1).
- Tulis urutan checkpoint (tulis, flush, rename, baru pangkas) sebagai komentar di kode **dan** sebagai tes crash di tiap titik; urutan yang benar harus terlihat dari tesnya.
- Setiap invarian di SPEC wajib punya setidaknya satu tes yang gagal bila invarian itu dilanggar. Invarian 3 lolos tanpa tes pemulihan sampai T2; itu pelajarannya.
- Kecurigaan dari membaca kode dijadikan tes merah lebih dulu, baru diperbaiki. Tes yang tak pernah merah belum terbukti mampu menangkap apa pun.
- Uji mutasi manual: hapus `flush`, balik urutan tulis dan terapkan, matikan pemeriksaan CRC, geser `truncate` sebelum `rename`; pastikan masing-masing membuat minimal satu tes gagal.
- Ukur sebelum mengoptimasi, dan tulis hipotesis sebelum mengukur (Contoh 9).

### I. Potensi Kesalahan Umum & Solusi

| Kesalahan | Gejala | Solusi |
| --- | --- | --- |
| Menerapkan ke memori sebelum menulis log | crash menghilangkan perubahan yang sudah dikonfirmasi | log dulu, baru memori; tes crash di tiap titik |
| Tanpa CRC atau tanpa batas panjang | torn write dipercaya; alokasi raksasa dari panjang rusak | CRC dan batas; properti fuzz pada pembaca |
| Memangkas WAL sebelum snapshot di-rename | data hilang saat crash di antara keduanya | tulis, flush, rename, baru pangkas |
| Posisi berkas tak diatur setelah `truncate` (T1) | tulis berikutnya meninggalkan lubang nol; data hilang saat buka ulang | `setPosition` eksplisit; tes tulis-setelah-potong |
| Invarian kapasitas hanya dijaga di jalur `put` (T2) | `jumlah` melebihi kapasitas setelah pemulihan | pulihkan saat `buka`; tes crash buatan tangan |
| Mengiterasi peta sambil `get` mengubah urutannya | galat modifikasi saat iterasi atau urutan tak menentu | salin daftar entri sebelum `await`, seperti di `checkpoint` |
| Melanjutkan menulis setelah galat I/O | rekaman terkubur di atas ekor setengah tertulis | fail-stop (K3) |
| Menganggap kunci proses melindungi dari segalanya | proses yang tak mematuhi kunci tetap dapat menulis | catat sebagai risiko residual di ANCAMAN.md |
| Tes TTL memakai waktu nyata atau `fakeAsync` dengan I/O sungguhan | tes lambat, rapuh, atau macet | `withClock` dengan jam yang dimajukan manual (Contoh 5) |
| Mengukur dengan JIT dan mode non-durabel | angka tak mewakili pemakaian sebenarnya | AOT dan mode durabel, dengan konfigurasi tercatat (10.4) |

### J. Sumber Referensi

- Dart, **✔** `File.open` (mode `append` sama dengan `write` tanpa memotong berkas): https://api.dart.dev/dart-io/File/open.html
- Dart, **✔** `RandomAccessFile` (`truncate`, `setPosition`, `lock`, `flush`; satu operasi asinkron tertunda per instans): https://api.dart.dev/dart-io/RandomAccessFile-class.html
- Dart: `FileMode`: https://api.dart.dev/dart-io/FileMode-class.html · `LinkedHashMap`: https://api.dart.dev/dart-collection/LinkedHashMap-class.html
- Paket: `clock`: https://pub.dev/packages/clock · `test`: https://pub.dev/packages/test
- Konsep: SQLite WAL: https://www.sqlite.org/wal.html · Bitcask: https://riak.com/assets/bitcask-intro.pdf · Dan Luu, *Files are hard*: https://danluu.com/file-consistency/
- Ditandai **✔** hanya tautan yang halamannya terbuka di sesi penyusunan (24 November 2026). Pernyataan bahwa satu operasi asinkron tertunda per instans terlihat pada dokumentasi versi 2.4 dan belum dicek pada versi terkini. Tautan lain diambil dari ingatan dan belum diverifikasi.

**Kriteria selesai Modul 10.2.** Kamu selesai bila:

1. `SPEC.md` memuat delapan kriteria penerimaan dan setiap baris menunjuk berkas tes yang benar-benar ada;
2. `just cek` hijau: analisis bersih dengan tiga mode strict, seluruh tes lulus, dan `cek_rubrik.dart` melaporkan butir yang relevan lulus;
3. tes T1 dan T2 sudah dijalankan sebelum dan sesudah perbaikan, dan hasilnya tercatat di `JURNAL_GALAT.md` (termasuk bila T1 ternyata langsung hijau);
4. `ANCAMAN.md` dan `KEPUTUSAN.md` ditulis ulang dengan temuanmu sendiri, bukan disalin dari Contoh 7 dan 8;
5. Latihan L1 dan L2 selesai sehingga dua baris *belum ada* di kolom Bukti berisi nama berkas tes.

---

## 10.3 Cetak Biru Proyek 1, 3, 4, dan 5 (TAMBAHAN)

*Motivasi: proyek yang baik dimulai sebelum baris kode pertama, dengan tahu apa yang sudah kamu kuasai, apa yang belum, dan apa yang akan kamu buktikan.*

> **Mengapa ditambahkan.** Peta kesiapan di bagian 0 menunjukkan hanya Proyek 2 yang seluruh prasyaratnya tercakup. Keempat proyek lain tetap sah dipilih, tetapi masing-masing membutuhkan cetak biru: spesifikasi awal, model tipe, pembagian domain dan infrastruktur, strategi bukti untuk keenam sumbu, dan daftar jujur materi yang masih harus dipelajari. Modul ini memberinya, lengkap dengan kode inti yang dapat dikerjakan sekarang bila prasyaratnya ada, dan hanya kerangka (tanpa kode kriptografi) bila belum.

**Struktur pembelajaran (mini daftar isi):** (1) anatomi cetak biru dan cara memutuskan kesiapan · (2) Proyek 5, TUI Game of Life (siap) · (3) Proyek 1, interpreter mini (sebagian) · (4) Proyek 3, penjadwal berbasis graf (sebagian) · (5) Proyek 4, brankas rahasia CLI (belum siap: yang dapat dikerjakan sekarang dan yang menunggu) · (6) membandingkan keempatnya. Urutannya dari yang paling siap, bukan urutan kurikulum.

**Isi modul:** A Deskripsi · B Konsep & filosofi · C Sintaks & contoh · D Opsi lain · E Terminologi · F Diagram · G Hubungan modul · H Tips · I Kesalahan umum · J Referensi

### A. Deskripsi Konkret & Peran dalam Kurikulum

Modul ini mengajarkan cara membaca sebuah proyek sebagai **rancangan yang dapat dibuktikan**, bukan daftar fitur. Untuk tiap proyek kamu mendapat: spesifikasi awal yang siap diisi, model tipe yang menutup keadaan ilegal, kode inti yang murni dan dapat dites, strategi bukti per sumbu, pengorbanan yang patut diantisipasi, serta jam kerja dan materi yang masih kurang. Perannya: 10.2 memperlihatkan satu proyek selesai; 10.3 memberi jalan masuk yang sama untuk empat proyek lainnya, dengan kejujuran tentang seberapa siap kamu.

### B. Konsep Kunci & Filosofi Mendalam

- **Anatomi cetak biru.** Sembilan bagian, semuanya ditulis sebelum kode: (1) masalah dan non-tujuan; (2) invarian; (3) batas; (4) kegagalan yang dijanjikan; (5) model tipe; (6) pembagian domain dan infrastruktur; (7) strategi bukti untuk tiap sumbu; (8) pengorbanan yang diantisipasi; (9) celah materi dan perkiraan jam. Bagian 1 sampai 4 membentuk `SPEC.md`, bagian 7 dan 8 membentuk `KEPUTUSAN.md`.
- **Kesiapan bukan kemampuan.** Peta kesiapan menilai *materi*, bukan dirimu. Untuk proyek berstatus *sebagian*, kerjakan **spike** terbatas waktu (4 sampai 10 jam) pada materi yang kurang sebelum menulis spesifikasi final; hasil spike dicatat di jurnal galat dan menentukan apakah proyek tetap dipilih.
- **Domain murni lebih dulu.** Pada keempat proyek, inti logika ditulis sebagai fungsi atau tipe murni tanpa `dart:io`, jam, atau acak. Waktu, acak, dan terminal masuk lewat parameter atau port (9.1), sehingga inti dapat dites dengan oracle independen dan waktu virtual.
- **Setiap proyek punya sumbu yang menonjol.** Itu yang paling perlu dibuktikan, dan yang paling mungkin dikorbankan sumbu lain:

| Proyek | Sumbu menonjol | Pengorbanan lazim | Bukti utama | Risiko terbesar |
| --- | --- | --- | --- | --- |
| 5. TUI Game of Life | kebenaran (determinisme), efisiensi | keterbacaan demi kecepatan (larik bit), fitur terminal | properti metamorfik, oracle himpunan, pemulihan terminal | terminal tertinggal dalam mode mentah setelah crash |
| 1. Interpreter mini | kebenaran, keamanan (masukan tak tepercaya) | kecepatan (pemeriksaan batas tiap langkah), fitur bahasa | fuzz, uji diferensial, tes batas | rekursi tak terbatas dan alokasi tak terkendali |
| 3. Penjadwal graf | ketahanan, kecepatan (paralelisme) | kompleksitas kode, kemudahan | properti DAG, waktu virtual, pembatalan | siklus, balapan, dan kegagalan menjalar |
| 4. Brankas rahasia CLI | keamanan | kemudahan, kecepatan (KDF sengaja lambat) | vektor uji baku, tes negatif, model ancaman | salah memakai primitif; rahasia bocor lewat log atau argumen |

- **Keputusan bersama.** Keempatnya memilih target native dan AOT untuk pengukuran; menaruh batas pada setiap masukan; menjadikan galat bagian dari tipe; menyuntikkan waktu, acak, dan terminal; dan mencatat sumbu yang dikorbankan dengan angka.
- **Kejujuran tentang celah.** Rubrik Keamanan pada Proyek 1 dan 4 tak dapat dibuktikan penuh sebelum Fase Keamanan dibuat. Itu bukan alasan menyembunyikannya: catat di `KEPUTUSAN.md` butir mana yang *belum terbukti*, dan mengapa.
- **Estimasi jam adalah perkiraan penyusun**, bukan hasil ukur, dan ditulis ulang setelah spike:

| Proyek | Perkiraan inti | Spike atau materi tambahan | Total perkiraan |
| --- | --- | --- | --- |
| 5. TUI Game of Life | ±45 jam | tak ada | ±45 jam |
| 1. Interpreter mini | ±60 jam | 8 sampai 10 jam (rekursi dan parser, Modul 2.2) | ±70 jam |
| 3. Penjadwal graf | ±60 jam | 6 sampai 8 jam (graf dan urut topologis, Modul 2.3) | ±68 jam |
| 4. Brankas rahasia CLI | ±65 jam | seluruh Fase Keamanan (belum dibuat; belum diperkirakan) | belum dapat diperkirakan |

- **Dampak desain.** Memilih proyek tanpa cetak biru: ruang lingkup merayap dan bukti ditulis belakangan. Memilih proyek di luar kesiapan tanpa spike: kejutan di minggu ke-4. Menyembunyikan celah: rubrik dikejar dengan centang kosong (hukum Goodhart).

### C. Sintaks Dasar & Contoh Inti Implementasi

Setiap proyek di bawah memakai kerangka dokumen 10.1 dan dikerjakan dengan urutan yang sama: spesifikasi awal, domain murni, tes, adaptor (terminal, berkas, proses), lalu pengukuran. Nama berkas mengikuti tata letak repositori 10.1. Domain murni dan tesnya (papan, interpreter, graf dan executor, format brankas) **sudah dijalankan** oleh penyusun dengan Dart 3.14.1, termasuk uji mutasi (lihat Status verifikasi di bagian 0). Yang hanya dianalisis dan belum dijalankan adalah adaptor terminal interaktif Proyek 5 dan Proyek 4 di luar kerangkanya. Jalankan `dart analyze` dan `dart test` di mesinmu dan catat setiap selisih di jurnal galat.

**P5.1 — Proyek 5, TUI Game of Life: spesifikasi awal (`docs/SPEC.md`).**

```markdown
# SPEC: hidup (TUI Game of Life)

## Masalah dan non-tujuan
- Masalah: simulasi Game of Life interaktif di terminal, deterministik dan dapat diulang dari seed.
- Non-tujuan: GUI, jaringan, penyimpanan sesi, pola sangat besar (Hashlife), dukungan Windows (v1 menargetkan terminal POSIX).

## Invarian
1. langkah() murni: hasilnya hanya bergantung pada papan masukan.
2. Papan adalah torus (tepi menyambung) berukuran 3 sampai 500 per sisi; minimum 3 menjamin tetangga tak terhitung ganda.
3. Satu generasi mengikuti aturan B3/S23: sel mati dengan tepat 3 tetangga hidup menjadi hidup; sel hidup dengan 2 atau 3 tetangga tetap hidup; selainnya mati.
4. Generasi tak pernah negatif dan bertambah tepat 1 per langkah; jeda selalu dalam rentang 10 sampai 2000 ms.
5. Seed dan ukuran yang sama menghasilkan urutan papan yang sama.
6. Saat program berakhir (normal, galat, SIGINT, atau SIGTERM) mode terminal dikembalikan ke keadaan semula.
7. Keadaan selesai bersifat final: setelah keluar, tak ada perintah yang mengubah sesi.

## Batas
| Hal | Batas | Alasan |
| --- | --- | --- |
| Ukuran papan | 3 sampai 500 per sisi | tetangga unik; memori terkendali (paling banyak 250 000 sel) |
| Jeda | 10 sampai 2000 ms | mencegah putaran sibuk dan tampilan yang tak terbaca |
| Masukan tombol | satu byte, satu perintah | urutan escape (panah) diabaikan di v1 |

## Kegagalan yang dijanjikan
| Kondisi | Hasil | Pesan |
| --- | --- | --- |
| stdin atau stdout bukan terminal | kode 69 | hidup: butuh terminal interaktif |
| terminal lebih kecil dari 3 kolom dan 4 baris | kode 64 | hidup: terminal terlalu kecil |
| SIGINT | kode 130, terminal dipulihkan | - |

## Kriteria penerimaan
| # | Diberikan | Ketika | Maka | Bukti (tes) |
| --- | --- | --- | --- | --- |
| 1 | blok 2x2 pada papan 6x6 | langkah | papan tak berubah | test/pola_test.dart |
| 2 | blinker pada papan 5x5 | dua langkah | kembali ke awal; satu langkah berbeda | test/pola_test.dart |
| 3 | glider pada torus 10x10 | empat langkah | bergeser satu kolom dan satu baris | test/pola_test.dart |
| 4 | papan acak | langkah | sama dengan oracle berbasis himpunan | test/model_test.dart |
| 5 | papan acak yang digeser atau ditranspos | langkah | hasilnya digeser atau ditranspos pula (metamorfik) | test/metamorfik_test.dart |
| 6 | seed dan ukuran sama | 100 generasi, dua kali | papan identik | test/determinisme_test.dart |
| 7 | urutan perintah acak | terapkan berturut-turut | invarian 4 dan 7 selalu benar | test/sesi_test.dart |
| 8 | keluar normal, galat, atau sinyal | pulihkan terminal | mode awal kembali; dua kali pulihkan aman | test/terminal_test.dart |
```

- Invarian 2 adalah contoh batas sebagai bagian spesifikasi: pada papan selebar 1 atau 2 sel, pembungkus torus membuat sel yang sama terhitung sebagai tetangga lebih dari sekali, sehingga aturan B3/S23 kehilangan arti. Daripada menambal perilaku aneh itu, spesifikasi melarangnya.
- Invarian 6 dan 7 menyangkut *keadaan di luar domain murni* (terminal) dan *keadaan terminal* (sesi); keduanya punya bukti berbeda: tes pemulihan dengan port palsu dan tes keadaan akhir.
- Kolom **Bukti** menunjuk berkas tes yang harus ada sebelum kamu menyebut proyek selesai; baris tanpa berkas adalah janji kosong.

**P5.2 — domain murni: `Papan` dan `langkah` (`lib/domain/papan.dart`).** Tak ada `dart:io`, jam, atau acak global; acak masuk lewat parameter.

```dart
import 'dart:math';
import 'dart:typed_data';

const int ukuranMin = 3;
const int ukuranMaks = 500;

/// Papan torus tak berubah: sel hidup = 1, mati = 0.
final class Papan {
  Papan._(this.lebar, this.tinggi, this._sel);

  factory Papan.kosong(int lebar, int tinggi) {
    _periksa(lebar, tinggi);
    return Papan._(lebar, tinggi, Uint8List(lebar * tinggi));
  }

  /// Seluruh isi papan ditentukan oleh [acak] (determinisme lewat injeksi).
  factory Papan.acak(int lebar, int tinggi, Random acak, {double kepadatan = 0.3}) {
    _periksa(lebar, tinggi);
    final sel = Uint8List(lebar * tinggi);
    for (var i = 0; i < sel.length; i++) {
      sel[i] = acak.nextDouble() < kepadatan ? 1 : 0;
    }
    return Papan._(lebar, tinggi, sel);
  }

  /// Membangun papan dari fungsi (x, y) menjadi hidup atau mati; dipakai tes dan pembuat pola.
  factory Papan.dari(int lebar, int tinggi, bool Function(int x, int y) hidup) {
    _periksa(lebar, tinggi);
    final sel = Uint8List(lebar * tinggi);
    for (var y = 0; y < tinggi; y++) {
      for (var x = 0; x < lebar; x++) {
        if (hidup(x, y)) sel[y * lebar + x] = 1;
      }
    }
    return Papan._(lebar, tinggi, sel);
  }

  /// '#' hidup, '.' mati, baris dipisah newline. null bila bukan persegi panjang,
  /// ada karakter lain, atau ukuran di luar batas.
  static Papan? dariTeks(String teks) {
    final baris = teks.trim().split('\n');
    final tinggi = baris.length;
    final lebar = baris.first.length;
    if (!_sah(lebar, tinggi) || baris.any((b) => b.length != lebar)) return null;
    final sel = Uint8List(lebar * tinggi);
    for (var y = 0; y < tinggi; y++) {
      for (var x = 0; x < lebar; x++) {
        switch (baris[y][x]) {
          case '#':
            sel[y * lebar + x] = 1;
          case '.':
            break;
          default:
            return null;
        }
      }
    }
    return Papan._(lebar, tinggi, sel);
  }

  final int lebar;
  final int tinggi;
  final Uint8List _sel; // tak pernah dibocorkan: Papan tak berubah

  static bool _sah(int lebar, int tinggi) =>
      lebar >= ukuranMin && lebar <= ukuranMaks && tinggi >= ukuranMin && tinggi <= ukuranMaks;

  static void _periksa(int lebar, int tinggi) {
    if (!_sah(lebar, tinggi)) {
      throw ArgumentError('ukuran $lebar x $tinggi di luar $ukuranMin..$ukuranMaks');
    }
  }

  /// Torus: koordinat di luar papan menyambung ke sisi seberang (operator % di Dart tak pernah negatif).
  bool hidup(int x, int y) => _sel[(y % tinggi) * lebar + (x % lebar)] == 1;

  int get populasi {
    var n = 0;
    for (final s in _sel) {
      n += s;
    }
    return n;
  }

  /// Satu generasi aturan B3/S23. Murni: papan ini tak berubah.
  Papan langkah() {
    final baru = Uint8List(_sel.length);
    for (var y = 0; y < tinggi; y++) {
      for (var x = 0; x < lebar; x++) {
        var tetangga = 0;
        for (var dy = -1; dy <= 1; dy++) {
          for (var dx = -1; dx <= 1; dx++) {
            if ((dx != 0 || dy != 0) && hidup(x + dx, y + dy)) tetangga++;
          }
        }
        baru[y * lebar + x] = (tetangga == 3 || (tetangga == 2 && hidup(x, y))) ? 1 : 0;
      }
    }
    return Papan._(lebar, tinggi, baru);
  }

  @override
  bool operator ==(Object other) {
    if (other is! Papan || other.lebar != lebar || other.tinggi != tinggi) return false;
    for (var i = 0; i < _sel.length; i++) {
      if (_sel[i] != other._sel[i]) return false;
    }
    return true;
  }

  @override
  int get hashCode => Object.hash(lebar, tinggi, Object.hashAll(_sel));

  @override
  String toString() {
    final b = StringBuffer();
    for (var y = 0; y < tinggi; y++) {
      for (var x = 0; x < lebar; x++) {
        b.write(hidup(x, y) ? '#' : '.');
      }
      if (y < tinggi - 1) b.writeln();
    }
    return b.toString();
  }
}
```

- `Papan._` bersifat privat dan semua pembuat publik memeriksa ukuran, sehingga **papan berukuran ilegal tak dapat dibuat** (model tipe menutup keadaan ilegal). `_sel` tak pernah keluar dari kelas; tanpa pengubah publik, `Papan` tak berubah sehingga `langkah` benar-benar murni.
- `%` pada Dart menghasilkan hasil tak negatif untuk pembagi positif, jadi `(-1) % 5` bernilai 4. Itulah yang membuat pembungkus torus cukup satu baris; di bahasa lain, ini sumber bug klasik.
- `dariTeks` mengembalikan `null` (bukan melempar) untuk masukan tak sah: masukan dari luar adalah kejadian biasa, dan pemanggil memutuskan. Pola `switch` pada karakter menolak apa pun selain `#` dan `.`.
- `langkah` mengalokasikan satu larik baru per generasi. Itu pengorbanan sadar antara kemurnian (papan lama tetap utuh, mudah dites) dan efisiensi (tekanan GC pada papan besar); dicatat sebagai K-keputusan dan diukur di 10.4.

**P5.3 — tes: pola baku, oracle independen, dan relasi metamorfik.** Memakai `properti(...)` dari 8.1 dan 8.4.

```dart
import 'dart:math';

import 'package:hidup/domain/papan.dart';
import 'package:test/test.dart';

import 'properti.dart';

Papan _dari(String teks) => Papan.dariTeks(teks) ?? (throw ArgumentError('pola tak sah'));

Set<(int, int)> _himpunan(Papan p) => {
      for (var y = 0; y < p.tinggi; y++)
        for (var x = 0; x < p.lebar; x++)
          if (p.hidup(x, y)) (x, y),
    };

/// ORACLE: implementasi independen berbasis himpunan koordinat (tanpa larik, tanpa kode Papan).
Set<(int, int)> _langkahModel(Set<(int, int)> hidup, int lebar, int tinggi) {
  final hitung = <(int, int), int>{};
  for (final (x, y) in hidup) {
    for (var dy = -1; dy <= 1; dy++) {
      for (var dx = -1; dx <= 1; dx++) {
        if (dx == 0 && dy == 0) continue;
        final k = ((x + dx) % lebar, (y + dy) % tinggi);
        hitung[k] = (hitung[k] ?? 0) + 1;
      }
    }
  }
  return {
    for (final MapEntry(key: k, value: n) in hitung.entries)
      if (n == 3 || (n == 2 && hidup.contains(k))) k,
  };
}

Papan _geser(Papan p, int dx, int dy) => Papan.dari(p.lebar, p.tinggi, (x, y) => p.hidup(x - dx, y - dy));

Papan _transpos(Papan p) => Papan.dari(p.tinggi, p.lebar, (x, y) => p.hidup(y, x));

void main() {
  group('pola baku', () {
    test('blok 2x2 adalah pola mati (still life)', () {
      final blok = _dari('......\n......\n..##..\n..##..\n......\n......');
      expect(blok.langkah(), blok);
    });

    test('blinker berperiode 2', () {
      final a = _dari('.....\n.....\n.###.\n.....\n.....');
      expect(a.langkah(), isNot(a));
      expect(a.langkah().langkah(), a);
    });

    test('glider bergeser (1, 1) setiap empat generasi pada torus', () {
      const sel = {(1, 0), (2, 1), (0, 2), (1, 2), (2, 2)};
      final awal = Papan.dari(10, 10, (x, y) => sel.contains((x, y)));
      var p = awal;
      for (var i = 0; i < 4; i++) {
        p = p.langkah();
      }
      expect(p, _geser(awal, 1, 1));
    });

    test('bolak-balik teks: dariTeks(toString()) mengembalikan papan yang sama', () {
      final p = Papan.acak(7, 5, Random(1));
      expect(Papan.dariTeks(p.toString()), p);
    });
  });

  group('properti', () {
    properti('langkah sama dengan oracle himpunan (torus)', (acak) {
      final lebar = ukuranMin + acak.nextInt(12);
      final tinggi = ukuranMin + acak.nextInt(12);
      final p = Papan.acak(lebar, tinggi, acak, kepadatan: acak.nextDouble());
      expect(_himpunan(p.langkah()), _langkahModel(_himpunan(p), lebar, tinggi), reason: '$p');
    });

    properti('metamorfik: translasi komuter dengan langkah', (acak) {
      final p = Papan.acak(ukuranMin + acak.nextInt(10), ukuranMin + acak.nextInt(10), acak);
      final dx = acak.nextInt(20) - 10;
      final dy = acak.nextInt(20) - 10;
      expect(_geser(p, dx, dy).langkah(), _geser(p.langkah(), dx, dy), reason: 'dx=$dx dy=$dy\n$p');
    });

    properti('metamorfik: transposisi komuter dengan langkah (papan bujur sangkar)', (acak) {
      final n = ukuranMin + acak.nextInt(10);
      final p = Papan.acak(n, n, acak);
      expect(_transpos(p).langkah(), _transpos(p.langkah()), reason: '$p');
    });

    properti('determinisme: seed dan ukuran sama menghasilkan urutan sama', (acak) {
      final seed = acak.nextInt(1 << 30);
      Papan jalankan() {
        var p = Papan.acak(12, 9, Random(seed));
        for (var i = 0; i < 100; i++) {
          p = p.langkah();
        }
        return p;
      }

      expect(jalankan(), jalankan(), reason: 'seed=$seed');
    });
  });
}
```

- **Dua implementasi yang tak berbagi kode.** Oracle bekerja pada himpunan koordinat dan menghitung tetangga dengan menyebarkan hitungan dari sel hidup; `Papan.langkah` memindai larik. Bug yang sama di keduanya sangat tak mungkin (8.4). Sel hidup tanpa tetangga tak muncul di `hitung`, yang justru benar: ia mati.
- **Relasi metamorfik** menguji tanpa perlu tahu jawabannya: pada torus, menggeser papan lalu melangkah harus sama dengan melangkah lalu menggeser; pada papan bujur sangkar, aturan simetris terhadap transposisi. Bug pembungkus tepi (mis. `x % lebar` tertukar dengan `y % tinggi`) ketahuan oleh oracle dan relasi translasi, tetapi **tidak** oleh relasi transposisi: pada papan bujur sangkar tukar-tempat itu simetris sehingga lolos. Ini terverifikasi dengan uji mutasi (tes oracle dan translasi gagal, tes transposisi tetap lulus), dan itu alasan ketiganya dibutuhkan.
- Pada tes glider, `const sel = {...}` dengan rekaman sebagai elemen adalah himpunan konstan; pola glider kanonik bergerak ke kanan-bawah, jadi geseran yang diharapkan adalah `(1, 1)`.
- Tes determinisme membandingkan dua pelarian dalam SDK yang sama. Jangan menyimpan papan hasil seed tertentu sebagai *golden file* lintas versi SDK: kestabilan urutan `Random(seed)` lintas versi tidak kamu pegang.

**P5.4 — mesin keadaan sesi, gambar, dan pemetaan tombol (murni).** Semua yang memutuskan *apa yang terjadi* tinggal di domain; terminal hanya mengirim byte dan menerima teks.

```dart
// lib/domain/sesi.dart
import 'dart:math';

import 'papan.dart';

const int jedaMin = 10;
const int jedaMaks = 2000;

enum Perintah { tik, satuLangkah, jedaLanjut, lebihCepat, lebihLambat, acakUlang, keluar }

final class Sesi {
  const Sesi._(this.papan, this.generasi, this.berjalan, this.jedaMs, this.selesai);

  /// Satu-satunya cara membuat sesi dari luar: jeda dipaksa masuk rentang (invarian 4).
  factory Sesi.awal(Papan papan, {int jedaMs = 100}) =>
      Sesi._(papan, 0, true, max(jedaMin, min(jedaMaks, jedaMs)), false);

  final Papan papan;
  final int generasi;
  final bool berjalan;
  final int jedaMs;
  final bool selesai;

  Sesi salin({Papan? papan, int? generasi, bool? berjalan, int? jedaMs, bool? selesai}) => Sesi._(
        papan ?? this.papan,
        generasi ?? this.generasi,
        berjalan ?? this.berjalan,
        jedaMs ?? this.jedaMs,
        selesai ?? this.selesai,
      );
}

/// Murni: tanpa jam, acak global, atau terminal. [papanBaru] disuntikkan untuk acakUlang.
Sesi terapkan(Sesi s, Perintah p, Papan Function() papanBaru) {
  if (s.selesai) return s; // keadaan akhir bersifat final (invarian 7)
  return switch (p) {
    Perintah.tik => s.berjalan ? s.salin(papan: s.papan.langkah(), generasi: s.generasi + 1) : s,
    Perintah.satuLangkah => s.salin(papan: s.papan.langkah(), generasi: s.generasi + 1, berjalan: false),
    Perintah.jedaLanjut => s.salin(berjalan: !s.berjalan),
    Perintah.lebihCepat => s.salin(jedaMs: max(jedaMin, s.jedaMs ~/ 2)),
    Perintah.lebihLambat => s.salin(jedaMs: min(jedaMaks, s.jedaMs * 2)),
    Perintah.acakUlang => Sesi._(papanBaru(), 0, false, s.jedaMs, false),
    Perintah.keluar => s.salin(selesai: true),
  };
}

// lib/domain/tombol.dart (tambahkan: import 'sesi.dart';)
Perintah? petaTombol(int byte) => switch (byte) {
      0x20 => Perintah.jedaLanjut, // spasi
      0x6E => Perintah.satuLangkah, // n
      0x2B => Perintah.lebihCepat, // +
      0x2D => Perintah.lebihLambat, // -
      0x72 => Perintah.acakUlang, // r
      0x71 || 0x03 => Perintah.keluar, // q atau Ctrl-C
      _ => null,
    };

// lib/domain/gambar.dart (tambahkan: import 'sesi.dart';)
String gambar(Sesi s) {
  final status = 'gen ${s.generasi}  pop ${s.papan.populasi}  jeda ${s.jedaMs}ms  '
      '${s.berjalan ? 'jalan' : 'jeda'}  [spasi] [n] [+/-] [r] [q]';
  final b = StringBuffer('\x1B[H'); // kursor ke pojok kiri atas
  b.write(status.length > s.papan.lebar ? status.substring(0, s.papan.lebar) : status);
  b.write('\x1B[K\n'); // hapus sisa baris
  for (var y = 0; y < s.papan.tinggi; y++) {
    for (var x = 0; x < s.papan.lebar; x++) {
      b.write(s.papan.hidup(x, y) ? '#' : ' ');
    }
    if (y < s.papan.tinggi - 1) b.write('\n');
  }
  return b.toString();
}
```

```dart
// test/sesi_test.dart (potongan)
properti('urutan perintah acak menjaga invarian sesi', (acak) {
  Papan baru() => Papan.acak(8, 6, acak);
  var s = Sesi.awal(baru(), jedaMs: 10 + acak.nextInt(2000)); // dapat di atas batas: harus dipaksa masuk
  for (var i = 0; i < 200; i++) {
    final p = Perintah.values[acak.nextInt(Perintah.values.length)];
    final sebelum = s;
    s = terapkan(s, p, baru);
    expect(s.jedaMs, inInclusiveRange(jedaMin, jedaMaks));
    expect(s.generasi, greaterThanOrEqualTo(0));
    if (sebelum.selesai) {
      expect(identical(s, sebelum), isTrue, reason: 'keadaan akhir final');
    } else if (p != Perintah.acakUlang) {
      expect(s.generasi - sebelum.generasi, inInclusiveRange(0, 1));
    }
  }
});
```

- `Sesi._` privat dan `Sesi.awal` memaksa jeda masuk rentang, jadi sesi dengan jeda ilegal **tak dapat dibuat**; setiap transisi menjaga rentang itu dengan `min` dan `max`. Invarian 4 dan 7 menjadi sifat tipe plus satu properti.
- `switch` pada `enum Perintah` bersifat *exhaustive*: menambah perintah baru tanpa menanganinya adalah galat kompilasi, bukan celah diam-diam. Itulah manfaat `enum` dan `sealed` dibanding rantai `if`.
- `petaTombol` hanya memetakan satu byte. Urutan escape (panah) menghasilkan beberapa byte (`ESC`, `[`, lalu `A` sampai `D`) yang tak dipetakan dan diabaikan; berhati-hatilah bila kelak memetakan huruf yang juga muncul di dalam urutan escape. `0x03` adalah Ctrl-C bila terminal mengirimkannya sebagai byte, sebagai cadangan di samping penangan SIGINT.
- `gambar` mengembalikan *string*, bukan menulis ke layar: dapat dites dengan perbandingan teks pada papan kecil (golden kecil yang kamu tulis sendiri, bukan hasil seed). Status dipotong sampai lebar papan agar tak membungkus dan menggeser seluruh tata letak.

**P5.5 — adaptor terminal dan akar komposisi (`lib/infra/terminal.dart`, `bin/hidup.dart`).**

```dart
// lib/infra/terminal.dart
import 'dart:io';

final class TerminalMentah {
  TerminalMentah._(this._lineAwal, this._echoAwal);

  static bool get tersedia => stdin.hasTerminal && stdout.hasTerminal;

  /// Pemanggil wajib memeriksa [tersedia] lebih dulu.
  static TerminalMentah masuk() {
    final t = TerminalMentah._(stdin.lineMode, stdin.echoMode);
    stdout.write('\x1B[?1049h\x1B[?25l'); // layar alternatif, sembunyikan kursor
    stdin.echoMode = false; // matikan echo LEBIH DULU (aturan Windows pada dokumentasi)
    stdin.lineMode = false;
    return t;
  }

  final bool _lineAwal;
  final bool _echoAwal;
  bool _pulih = false;

  void tulis(String teks) => stdout.write(teks);

  /// Idempoten: aman dipanggil dari finally, penangan sinyal, dan zona galat sekaligus.
  void pulihkan() {
    if (_pulih) return;
    _pulih = true;
    stdin.lineMode = _lineAwal; // lineMode lebih dulu: echo hanya dapat dinyalakan bila lineMode nyala (Windows)
    stdin.echoMode = _echoAwal;
    stdout.write('\x1B[?25h\x1B[?1049l'); // tampilkan kursor, kembali ke layar utama
  }
}
```

```dart
// bin/hidup.dart (akar komposisi)
import 'dart:async';
import 'dart:io';
import 'dart:math';

import 'package:hidup/domain/gambar.dart';
import 'package:hidup/domain/papan.dart';
import 'package:hidup/domain/sesi.dart';
import 'package:hidup/domain/tombol.dart';
import 'package:hidup/infra/terminal.dart';

/// Nilai balik main DIABAIKAN oleh Dart: kode keluar harus diatur lewat exitCode (atau exit()).
Future<void> main(List<String> args) async {
  exitCode = await _hidup(args);
}

Future<int> _hidup(List<String> args) async {
  if (!TerminalMentah.tersedia) {
    stderr.writeln('hidup: butuh terminal interaktif');
    return 69;
  }
  final kolom = stdout.terminalColumns;
  final baris = stdout.terminalLines;
  if (kolom < ukuranMin || baris - 1 < ukuranMin) {
    stderr.writeln('hidup: terminal terlalu kecil');
    return 64;
  }
  final lebar = min(kolom, ukuranMaks);
  final tinggi = min(baris - 1, ukuranMaks); // satu baris untuk status

  var seed = 1;
  Papan baru() => Papan.acak(lebar, tinggi, Random(seed++));
  var sesi = Sesi.awal(baru());

  final terminal = TerminalMentah.masuk();
  final perintah = StreamController<Perintah>();
  final langganan = <StreamSubscription<Object?>>[];
  Timer? jam;
  var kode = 0;

  void aturJam() {
    jam?.cancel();
    jam = Timer.periodic(Duration(milliseconds: sesi.jedaMs), (_) => perintah.add(Perintah.tik));
  }

  try {
    langganan.addAll([
      stdin.listen((bytes) {
        for (final b in bytes) {
          final p = petaTombol(b);
          if (p != null) perintah.add(p);
        }
      }),
      ProcessSignal.sigint.watch().listen((_) {
        kode = 130;
        perintah.add(Perintah.keluar);
      }),
      ProcessSignal.sigterm.watch().listen((_) => perintah.add(Perintah.keluar)),
    ]);
    aturJam();
    terminal.tulis(gambar(sesi));
    await for (final p in perintah.stream) {
      final jedaLama = sesi.jedaMs;
      sesi = terapkan(sesi, p, baru);
      if (sesi.jedaMs != jedaLama) aturJam();
      terminal.tulis(gambar(sesi));
      if (sesi.selesai) break;
    }
  } finally {
    jam?.cancel();
    for (final l in langganan) {
      await l.cancel();
    }
    await perintah.close();
    terminal.pulihkan(); // selalu: normal, galat, maupun sinyal
  }
  return kode;
}
```

- Urutan yang menjaga invarian 6: **masuk** (catat mode awal, ubah), lalu seluruh pekerjaan di dalam `try`, dan `pulihkan()` di `finally`. Karena `pulihkan` idempoten, ia juga aman dipanggil dari tempat lain. Pemulihan membalik urutan masuk: lineMode dulu, baru echo. Dokumentasi `Stdin` menyebut di Windows echo hanya bisa dinyalakan bila lineMode nyala dan lineMode hanya bisa dimatikan bila echo mati; urutan ini mematuhi keduanya.
- Pemeriksaan terminal dan ukuran dilakukan **sebelum** masuk mode mentah, sehingga pesan galat tertulis di layar biasa. Pesan yang ditulis saat layar alternatif aktif akan hilang ketika layar itu ditutup.
- Tiga sumber kejadian (tombol, jam, sinyal) disatukan menjadi satu aliran `Perintah`; semua perubahan keadaan lewat satu fungsi murni `terapkan`. Itu yang membuat mesin keadaan dapat dites tanpa terminal.
- Residual yang diakui: SIGKILL tak dapat ditangkap, sehingga terminal dapat tertinggal dalam mode mentah. Pemulihan manual: ketik `reset` atau `stty sane`. Catat sebagai risiko di `KEPUTUSAN.md`.
- Menulis sel di kolom terakhir baris terakhir dapat menggulirkan layar pada sebagian terminal. Bila itu terjadi, kurangi lebar papan satu kolom.

**P5.6 — pengorbanan, rencana ukur, dan latihan Proyek 5.**

| Sumbu | Status yang diantisipasi | Keputusan | Bukti |
| --- | --- | --- | --- |
| Kebenaran | dipertahankan | domain murni, oracle himpunan, relasi metamorfik | test/model\_test.dart, test/metamorfik\_test.dart |
| Ketahanan | dipertahankan sebagian | pulihkan terminal di `finally` dan pada SIGINT atau SIGTERM; SIGKILL tak tertangani | test/terminal\_test.dart (Latihan) |
| Kecepatan | dikorbankan sebagian | `langkah` memakai modulo per tetangga demi kesederhanaan | docs/BENCHMARK.md |
| Efisiensi | dikorbankan sebagian | satu larik baru per generasi; gambar penuh tiap bingkai | docs/BENCHMARK.md (RSS) |
| Keamanan | tak relevan, dengan batas | batas ukuran dan satu byte per tombol | docs/SPEC.md |
| Keterawatan | dipertahankan | domain murni, infra tipis | tool/cek\_arsitektur.dart |

Rencana ukur (hipotesis tanpa angka): (1) waktu per generasi pada 200x60 dan 500x500, hipotesis linear terhadap jumlah sel; (2) RSS puncak setelah 10 ribu generasi pada 500x500, hipotesis datar karena GC mengambil kembali larik lama; (3) waktu membangun string bingkai penuh pada 200x60. Kandidat optimasi: **O1** indeks tetangga terbungkus tanpa modulo di dalam loop, **O2** menggambar hanya sel yang berubah, **O3** larik bit dengan operasi bitwise. Putuskan dengan kriteria 10.4 (rubrik meminta satu diterima dan satu ditolak): O3 kandidat kuat untuk ditolak bila keterawatan turun jauh dibanding selisih waktunya.

- **L-P5-1.** Ekstrak antarmuka kecil `ModeTerminal` (`lineMode`, `echoMode`) dan buat implementasi palsu; buktikan bahwa `masuk` lalu `pulihkan` mengembalikan mode awal, dan bahwa memanggil `pulihkan` dua kali aman (kriteria penerimaan 8).
- **L-P5-2.** Tangani perubahan ukuran terminal lewat `ProcessSignal.sigwinch` (POSIX): hitung ulang papan tanpa mengubah invarian ukuran. Putuskan apa yang terjadi pada sel yang terpotong, lalu catat di KEPUTUSAN.md.
- **L-P5-3.** Tambahkan mode edit: kursor yang digerakkan tombol panah (perlu mengurai urutan escape) dan tombol untuk membalik satu sel. Perluas `Perintah` dan invarian sesi, dan tulis tes yang gagal bila invarian dilanggar.
- **L-P5-4, varian Snake.** Ganti domain menjadi permainan ular: tipe `Arah` bersegel, ular sebagai daftar sel, makanan ditempatkan lewat `Random` yang disuntikkan. Invarian yang perlu kamu tulis sendiri: ular tak pernah memuat sel ganda kecuali sesi `selesai`; makanan tak pernah berada di tubuh ular; putar balik 180 derajat ditolak; panjang sama dengan panjang awal ditambah jumlah makanan yang dimakan. Properti dan oracle-nya kamu rancang sendiri berdasarkan pola P5.3.

**P1.1 — Proyek 1, interpreter mini: status kesiapan dan spesifikasi awal.** Status: **sebagian**. Rekursi dan parser (Modul 2.2) belum dipastikan tercakup, jadi kerjakan spike 8 sampai 10 jam lebih dulu: tulis parser turun-rekursif untuk `1 + 2 * 3` dengan tangan, dan buktikan bahwa kedalaman rekursinya dapat kamu batasi. Cetak biru di bawah memuat v1 yang lengkap (ekspresi bilangan bulat dan `let`) dan v2 (fungsi dan rekursi) sebagai tabel.

```markdown
# SPEC: mini (interpreter ekspresi bilangan bulat)

## Masalah dan non-tujuan
- Masalah: mengevaluasi ekspresi bilangan bulat dari teks TAK TEPERCAYA dengan batas sumber daya yang eksplisit; hasilnya nilai atau galat bertipe, tak pernah crash.
- Non-tujuan: string, bilangan pecahan, I/O, modul, pengumpul sampah sendiri, kinerja tingkat produksi, dukungan kompilasi ke web (v1 menargetkan Dart native: aritmetika 64-bit).

## Tata bahasa (v1)
program  = ekspresi EOF ;
ekspresi = 'let' IDENT '=' ekspresi 'in' ekspresi | tambah ;
tambah   = kali { ('+' | '-') kali } ;
kali     = unary { ('*' | '/' | '%') unary } ;
unary    = '-' unary | primer ;
primer   = INT | IDENT | '(' ekspresi ')' ;
Asosiatif kiri. let berada di tingkat terendah; badannya meluas sejauh mungkin.
IDENT = huruf ASCII atau garis bawah, diikuti huruf, angka, atau garis bawah; let dan in dicadangkan.

## Invarian
1. jalankan(teks) selalu mengembalikan Sukses atau Gagal bertipe; tak melempar dan tak pernah menyebabkan StackOverflowError.
2. Setiap Gagal membawa posisi dalam rentang 0 sampai panjang teks.
3. Aritmetika 64-bit DICEK: overflow, bagi nol, dan sisa nol menjadi GalatRuntime, tak pernah hasil terbungkus. / memotong ke nol; % tak pernah negatif untuk pembagi bukan nol.
4. Evaluasi deterministik dan tanpa efek samping.
5. Batas dipatuhi: panjang masukan, kedalaman rekursi parser, tinggi pohon, jumlah langkah evaluasi. Pelanggaran menjadi GalatBatas.
6. let bersifat lexical dan tak rekursif: variabel hanya terlihat di badan; variabel tak terikat menjadi GalatRuntime.
7. cetak lalu parse mengembalikan struktur pohon yang sama.

## Batas
| Hal | Batas | Alasan |
| --- | --- | --- |
| Panjang masukan | 10 000 karakter | memori dan waktu pemindaian terkendali |
| Rekursi parser | 200 tingkat (kurung, let, minus beruntun) | mencegah StackOverflowError |
| Tinggi pohon | 1 000 | evaluator rekursif; rantai operator juga dihitung |
| Langkah evaluasi | 100 000 | bahan bakar: kelak wajib untuk rekursi fungsi (v2) |

## Kegagalan yang dijanjikan
| Galat | Contoh | Kode keluar CLI |
| --- | --- | --- |
| GalatLeksikal | karakter tak dikenal; bilangan di luar 64-bit | 65 |
| GalatSintaks | token tak terduga; kurung tak berpasangan | 65 |
| GalatBatas | pelanggaran batas di atas | 65 |
| GalatRuntime | overflow; bagi nol; variabel tak terikat | 65 |

## Kriteria penerimaan
| # | Diberikan | Ketika | Maka | Bukti (tes) |
| --- | --- | --- | --- | --- |
| 1 | 1 + 2 * 3 dan (1 + 2) * 3 | jalankan | 7 dan 9 | test/evaluasi_test.dart |
| 2 | let x = 5 in x * x | jalankan | 25 | test/evaluasi_test.dart |
| 3 | 1 / 0 | jalankan | GalatRuntime di posisi operator | test/evaluasi_test.dart |
| 4 | 9223372036854775807 + 1 dan literal 9223372036854775808 | jalankan | GalatRuntime dan GalatLeksikal | test/evaluasi_test.dart |
| 5 | teks acak atau ekspresi valid yang dirusak | jalankan | selalu Hasil; posisi galat dalam teks | test/fuzz_test.dart |
| 6 | kurung 4000 tingkat, minus 5000 beruntun, rantai 4000 suku | jalankan | GalatBatas, bukan StackOverflowError | test/batas_test.dart |
| 7 | ast acak dicetak lalu dijalankan | bandingkan dengan acuan BigInt | sama, termasuk kasus overflow dan bagi nol | test/diferensial_test.dart |
| 8 | ast acak | cetak lalu parse | struktur sama | test/roundtrip_test.dart |
```

- Spesifikasi menegaskan **semantik yang dapat salah paham** sebelum ditulis: arah pembulatan `/`, tanda hasil `%`, dan bahwa overflow adalah galat, bukan pembungkusan. Keputusan ini tak dapat ditemukan belakangan lewat tes; ia harus dipilih, dan dites terhadap acuan yang berbeda (BigInt).
- **Literal 9223372036854775808** tak muat int 64-bit; `int.tryParse` mengembalikan `null` pada native. Bila di mesinmu ternyata menghasilkan nilai terbungkus, itu temuan: catat dan perbaiki lexer. Itulah gunanya baris 4.
- Batas dipilih berpasangan dengan **alat penegaknya**: rekursi parser dan tinggi pohon melindungi tumpukan, langkah melindungi waktu, panjang melindungi memori. Satu batas tanpa penegak (angka di dokumen saja) adalah niat, bukan jaminan.

**P1.2 — galat, hasil, token, dan AST (domain murni).**

```dart
// lib/domain/galat.dart  (Berhenti tak diekspor di barrel lib/mini.dart)
sealed class Galat {
  const Galat(this.pesan, this.posisi);
  final String pesan;
  final int posisi; // offset 0..panjang teks
}

final class GalatLeksikal extends Galat { const GalatLeksikal(super.pesan, super.posisi); }
final class GalatSintaks extends Galat { const GalatSintaks(super.pesan, super.posisi); }
final class GalatBatas extends Galat { const GalatBatas(super.pesan, super.posisi); }
final class GalatRuntime extends Galat { const GalatRuntime(super.pesan, super.posisi); }

sealed class Hasil<T> {
  const Hasil();
}

final class Sukses<T> extends Hasil<T> {
  const Sukses(this.nilai);
  final T nilai;
}

final class Gagal<T> extends Hasil<T> {
  const Gagal(this.galat);
  final Galat galat;
}

/// Pengecualian INTERNAL: dilempar di dalam lexer, parser, dan evaluator, lalu diubah
/// menjadi Gagal tepat di tepi (parse dan jalankan). Tak pernah keluar dari paket.
final class Berhenti implements Exception {
  Berhenti(this.galat);
  final Galat galat;
}

/// Baris dan kolom (mulai 1) dari offset; untuk pesan galat yang manusiawi.
({int baris, int kolom}) lokasi(String teks, int posisi) {
  var baris = 1;
  var kolom = 1;
  final akhir = posisi < teks.length ? posisi : teks.length;
  for (var i = 0; i < akhir; i++) {
    if (teks.codeUnitAt(i) == 0x0A) {
      baris++;
      kolom = 1;
    } else {
      kolom++;
    }
  }
  return (baris: baris, kolom: kolom);
}
```

```dart
// lib/domain/token.dart
import 'galat.dart';

enum Jenis { bilangan, ident, plus, minus, bintang, garis, persen, kurungBuka, kurungTutup, sama, kwLet, kwIn, akhir }

final class Token {
  const Token(this.jenis, this.posisi, {this.nilai = 0, this.teks = ''});
  final Jenis jenis;
  final int posisi;
  final int nilai; // untuk bilangan
  final String teks; // untuk ident
}

bool _spasi(int c) => c == 0x20 || c == 0x09 || c == 0x0A || c == 0x0D;
bool _digit(int c) => c >= 0x30 && c <= 0x39;
bool _hurufAwal(int c) => (c >= 0x41 && c <= 0x5A) || (c >= 0x61 && c <= 0x7A) || c == 0x5F;
bool _hurufAtauDigit(int c) => _hurufAwal(c) || _digit(c);

/// Memindai teks menjadi token; melempar [Berhenti] bila ada karakter atau bilangan tak sah.
List<Token> pindai(String teks) {
  final hasil = <Token>[];
  var i = 0;
  while (i < teks.length) {
    final c = teks.codeUnitAt(i);
    if (_spasi(c)) {
      i++;
      continue;
    }
    if (_digit(c)) {
      final awal = i;
      while (i < teks.length && _digit(teks.codeUnitAt(i))) {
        i++;
      }
      final n = int.tryParse(teks.substring(awal, i));
      if (n == null) throw Berhenti(GalatLeksikal('bilangan di luar rentang 64-bit', awal));
      hasil.add(Token(Jenis.bilangan, awal, nilai: n));
      continue;
    }
    if (_hurufAwal(c)) {
      final awal = i;
      while (i < teks.length && _hurufAtauDigit(teks.codeUnitAt(i))) {
        i++;
      }
      final kata = teks.substring(awal, i);
      hasil.add(switch (kata) {
        'let' => Token(Jenis.kwLet, awal),
        'in' => Token(Jenis.kwIn, awal),
        _ => Token(Jenis.ident, awal, teks: kata),
      });
      continue;
    }
    final jenis = switch (c) {
      0x2B => Jenis.plus,
      0x2D => Jenis.minus,
      0x2A => Jenis.bintang,
      0x2F => Jenis.garis,
      0x25 => Jenis.persen,
      0x28 => Jenis.kurungBuka,
      0x29 => Jenis.kurungTutup,
      0x3D => Jenis.sama,
      _ => null,
    };
    if (jenis == null) throw Berhenti(GalatLeksikal('karakter tak dikenal', i));
    hasil.add(Token(jenis, i));
    i++;
  }
  hasil.add(Token(Jenis.akhir, teks.length));
  return hasil;
}
```

```dart
// lib/domain/ast.dart
import 'dart:math';

enum Op { tambah, kurang, kali, bagi, sisa }

sealed class Ekspresi {
  Ekspresi(this.posisi, this.kedalaman);
  final int posisi; // offset awal di teks sumber (untuk Biner: posisi operatornya)
  final int kedalaman; // tinggi pohon, dihitung saat dibangun
}

final class Angka extends Ekspresi {
  Angka(int posisi, this.nilai) : super(posisi, 1);
  final int nilai; // selalu >= 0: tak ada literal negatif; minus adalah Negasi
}

final class Variabel extends Ekspresi {
  Variabel(int posisi, this.nama) : super(posisi, 1);
  final String nama;
}

final class Negasi extends Ekspresi {
  Negasi(int posisi, this.operan) : super(posisi, 1 + operan.kedalaman);
  final Ekspresi operan;
}

final class Biner extends Ekspresi {
  Biner(int posisi, this.op, this.kiri, this.kanan)
      : super(posisi, 1 + max(kiri.kedalaman, kanan.kedalaman));
  final Op op;
  final Ekspresi kiri;
  final Ekspresi kanan;
}

final class Ikat extends Ekspresi {
  Ikat(int posisi, this.nama, this.nilai, this.badan)
      : super(posisi, 1 + max(nilai.kedalaman, badan.kedalaman));
  final String nama;
  final Ekspresi nilai;
  final Ekspresi badan;
}

/// Bentuk kanonik berkurung penuh: perbandingan struktur yang mengabaikan posisi.
String kanonik(Ekspresi e) => switch (e) {
      Angka(:final nilai) => '$nilai',
      Variabel(:final nama) => nama,
      Negasi(:final operan) => '(neg ${kanonik(operan)})',
      Biner(:final op, :final kiri, :final kanan) => '(${op.name} ${kanonik(kiri)} ${kanonik(kanan)})',
      Ikat(:final nama, :final nilai, :final badan) => '(let $nama ${kanonik(nilai)} ${kanonik(badan)})',
    };

/// Pencetak infiks dengan kurung seminimal mungkin. Tingkat: let 0, tambah dan kurang 1, kali dan bagi dan sisa 2, minus 3, atom 4.
String cetak(Ekspresi e) => _cetak(e, 0);

String _simbol(Op op) => switch (op) {
      Op.tambah => '+',
      Op.kurang => '-',
      Op.kali => '*',
      Op.bagi => '/',
      Op.sisa => '%',
    };

String _cetak(Ekspresi e, int tingkatMin) {
  final (teks, tingkat) = switch (e) {
    Angka(:final nilai) => ('$nilai', 4),
    Variabel(:final nama) => (nama, 4),
    Negasi(:final operan) => ('-${_cetak(operan, 3)}', 3),
    Biner(:final op, :final kiri, :final kanan) => _cetakBiner(op, kiri, kanan),
    Ikat(:final nama, :final nilai, :final badan) => ('let $nama = ${_cetak(nilai, 0)} in ${_cetak(badan, 0)}', 0),
  };
  return tingkat < tingkatMin ? '($teks)' : teks;
}

(String, int) _cetakBiner(Op op, Ekspresi kiri, Ekspresi kanan) {
  final t = (op == Op.tambah || op == Op.kurang) ? 1 : 2;
  // asosiatif kiri: anak kanan dengan tingkat sama HARUS berkurung
  return ('${_cetak(kiri, t)} ${_simbol(op)} ${_cetak(kanan, t + 1)}', t);
}
```

- **Pengecualian internal, hasil di tepi.** Di dalam, `Berhenti` menghentikan pemindaian, parsing, dan evaluasi tanpa menyeret tipe `Hasil` ke setiap fungsi; di tepi (`parse` dan `jalankan`, P1.3) ia diubah menjadi `Gagal`. Pengecualian yang bocor keluar adalah bug, dan properti fuzz akan menangkapnya. Alternatif murni-`Hasil` dibahas di bagian D.
- `Ekspresi.kedalaman` dihitung oleh konstruktor, sehingga tinggi pohon tak pernah perlu dihitung ulang dan parser dapat menolak pohon yang terlalu tinggi **sebelum** evaluator menyentuhnya.
- Pada `Biner`, `posisi` adalah posisi operator: pesan *pembagian dengan nol* menunjuk ke `/`, bukan ke awal ekspresi.
- `Angka.nilai` selalu tak negatif karena tak ada literal negatif; `-5` adalah `Negasi(Angka(5))`. Itu juga membuat `-9223372036854775808` tak dapat ditulis langsung (literal 9223372036854775808 ditolak), dan harus dicapai lewat `-9223372036854775807 - 1`.
- Pencetak memakai kurung seminimal mungkin dan hanya benar bila **setiap tingkat** ditangani: anak kanan operator asosiatif-kiri bertingkat sama wajib berkurung (`1 - (2 - 3)`), dan `let` sebagai operan wajib berkurung. Properti round-trip di P1.4 akan menangkap kesalahan di sini.

**P1.3 — parser turun-rekursif dengan batas, evaluator berhitung-cek, dan tepi.**

```dart
// lib/domain/parser.dart
import 'ast.dart';
import 'galat.dart';
import 'token.dart';

const int batasPanjang = 10000;
const int batasBersarang = 200;
const int batasPohon = 1000;

final class _Parser {
  _Parser(this._t);
  final List<Token> _t;
  var _i = 0;
  var _dalam = 0;

  Token get _kini => _t[_i];

  Token _maju() {
    final t = _t[_i];
    if (t.jenis != Jenis.akhir) _i++; // tak pernah melewati token akhir
    return t;
  }

  Never _sintaks(String pesan) => throw Berhenti(GalatSintaks(pesan, _kini.posisi));

  Token _harap(Jenis j, String apa) {
    if (_kini.jenis != j) _sintaks('diharapkan $apa');
    return _maju();
  }

  /// Menghitung kedalaman REKURSI parser (bukan tinggi pohon); dipasang di setiap titik yang dapat berulang tanpa batas.
  T _masuk<T>(T Function() isi) {
    if (++_dalam > batasBersarang) {
      throw Berhenti(GalatBatas('bersarang lebih dari $batasBersarang tingkat', _kini.posisi));
    }
    final hasil = isi();
    _dalam--;
    return hasil;
  }

  /// Menolak pohon yang terlalu tinggi SEBELUM evaluator menyentuhnya.
  Ekspresi _periksa(Ekspresi e) {
    if (e.kedalaman > batasPohon) {
      throw Berhenti(GalatBatas('pohon lebih tinggi dari $batasPohon', e.posisi));
    }
    return e;
  }

  Ekspresi program() {
    final e = _ekspresi();
    if (_kini.jenis != Jenis.akhir) _sintaks('diharapkan akhir masukan');
    return e;
  }

  Ekspresi _ekspresi() => _masuk(() {
        if (_kini.jenis == Jenis.kwLet) {
          final awal = _maju().posisi;
          final nama = _harap(Jenis.ident, 'nama variabel').teks;
          _harap(Jenis.sama, '=');
          final nilai = _ekspresi();
          _harap(Jenis.kwIn, 'in');
          final badan = _ekspresi();
          return _periksa(Ikat(awal, nama, nilai, badan));
        }
        return _tambah();
      });

  Ekspresi _tambah() {
    var kiri = _kali();
    while (_kini.jenis == Jenis.plus || _kini.jenis == Jenis.minus) {
      final op = _maju();
      final kanan = _kali();
      kiri = _periksa(Biner(op.posisi, op.jenis == Jenis.plus ? Op.tambah : Op.kurang, kiri, kanan));
    }
    return kiri;
  }

  Ekspresi _kali() {
    var kiri = _unary();
    while (_kini.jenis == Jenis.bintang || _kini.jenis == Jenis.garis || _kini.jenis == Jenis.persen) {
      final op = _maju();
      final kanan = _unary();
      final o = switch (op.jenis) {
        Jenis.bintang => Op.kali,
        Jenis.garis => Op.bagi,
        _ => Op.sisa,
      };
      kiri = _periksa(Biner(op.posisi, o, kiri, kanan));
    }
    return kiri;
  }

  Ekspresi _unary() {
    if (_kini.jenis != Jenis.minus) return _primer();
    return _masuk(() {
      final awal = _maju().posisi;
      return _periksa(Negasi(awal, _unary()));
    });
  }

  Ekspresi _primer() {
    final t = _kini;
    switch (t.jenis) {
      case Jenis.bilangan:
        _maju();
        return Angka(t.posisi, t.nilai);
      case Jenis.ident:
        _maju();
        return Variabel(t.posisi, t.teks);
      case Jenis.kurungBuka:
        _maju();
        final e = _ekspresi();
        _harap(Jenis.kurungTutup, ')');
        return e;
      default:
        _sintaks('diharapkan bilangan, nama, atau (');
    }
  }
}

/// Tepi parser: Berhenti menjadi Gagal.
Hasil<Ekspresi> parse(String teks) {
  if (teks.length > batasPanjang) {
    return Gagal(GalatBatas('masukan lebih panjang dari $batasPanjang karakter', batasPanjang));
  }
  try {
    return Sukses(_Parser(pindai(teks)).program());
  } on Berhenti catch (b) {
    return Gagal(b.galat);
  }
}
```

```dart
// lib/domain/evaluasi.dart
import 'ast.dart';
import 'galat.dart';

const int batasLangkah = 100000;
const int _min = -9223372036854775808; // sah sebagai literal hanya di Dart native (64-bit)

Berhenti _runtime(String pesan, int posisi) => Berhenti(GalatRuntime(pesan, posisi));

int _tambah(int a, int b, int pos) {
  final r = a + b;
  // overflow bila a dan b bertanda sama tetapi hasilnya berbeda tanda
  if ((a >= 0) == (b >= 0) && (r >= 0) != (a >= 0)) throw _runtime('overflow pada +', pos);
  return r;
}

int _kurang(int a, int b, int pos) {
  final r = a - b;
  if ((a >= 0) != (b >= 0) && (r >= 0) != (a >= 0)) throw _runtime('overflow pada -', pos);
  return r;
}

int _kali(int a, int b, int pos) {
  if ((a == -1 && b == _min) || (b == -1 && a == _min)) throw _runtime('overflow pada *', pos);
  final r = a * b;
  if (a != 0 && r ~/ a != b) throw _runtime('overflow pada *', pos);
  return r;
}

int _negasi(int a, int pos) {
  if (a == _min) throw _runtime('overflow pada negasi', pos);
  return -a;
}

int _bagi(int a, int b, int pos) {
  if (b == 0) throw _runtime('pembagian dengan nol', pos);
  if (b == -1) return _negasi(a, pos); // hindari min ~/ -1 yang bergantung platform
  return a ~/ b;
}

int _sisa(int a, int b, int pos) {
  if (b == 0) throw _runtime('sisa dengan pembagi nol', pos);
  if (b == -1) return 0;
  return a % b;
}

int _biner(Op op, int a, int b, int pos) => switch (op) {
      Op.tambah => _tambah(a, b, pos),
      Op.kurang => _kurang(a, b, pos),
      Op.kali => _kali(a, b, pos),
      Op.bagi => _bagi(a, b, pos),
      Op.sisa => _sisa(a, b, pos),
    };

final class _Evaluator {
  _Evaluator(this._langkahMaks);
  final int _langkahMaks;
  var _langkah = 0;

  int hitung(Ekspresi e, Map<String, int> lingkungan) {
    if (++_langkah > _langkahMaks) {
      throw Berhenti(GalatBatas('langkah evaluasi melebihi $_langkahMaks', e.posisi));
    }
    return switch (e) {
      Angka(:final nilai) => nilai,
      Variabel(:final nama, :final posisi) =>
        lingkungan[nama] ?? (throw _runtime('variabel tak terikat: $nama', posisi)),
      Negasi(:final operan, :final posisi) => _negasi(hitung(operan, lingkungan), posisi),
      Biner(:final op, :final kiri, :final kanan, :final posisi) =>
        _biner(op, hitung(kiri, lingkungan), hitung(kanan, lingkungan), posisi),
      Ikat(:final nama, :final nilai, :final badan) =>
        hitung(badan, {...lingkungan, nama: hitung(nilai, lingkungan)}),
    };
  }
}

/// Tepi evaluator: Berhenti menjadi Gagal.
Hasil<int> evaluasi(Ekspresi e, {int langkahMaks = batasLangkah}) {
  try {
    return Sukses(_Evaluator(langkahMaks).hitung(e, const {}));
  } on Berhenti catch (b) {
    return Gagal(b.galat);
  }
}

// lib/mini.dart (barrel; JANGAN mengekspor Berhenti)
import 'domain/evaluasi.dart';
import 'domain/galat.dart';
import 'domain/parser.dart';

export 'domain/galat.dart' hide Berhenti;

Hasil<int> jalankan(String teks, {int langkahMaks = batasLangkah}) => switch (parse(teks)) {
      Gagal(:final galat) => Gagal(galat),
      Sukses(:final nilai) => evaluasi(nilai, langkahMaks: langkahMaks),
    };
```

- Aturan emas parser rekursif untuk masukan tak tepercaya: **setiap jalur rekursi tak terbatas melewati penghitung kedalaman**. Di sini jalurnya dua: tanda kurung dan `let` (lewat `_ekspresi`), dan minus beruntun (lewat `_unary`). Rantai operator `+` dan `*` berupa *loop*, bukan rekursi, jadi tak menambah kedalaman parser, tetapi menambah tinggi pohon, yang dijaga `_periksa`.
- Karena kedalaman diperiksa sebelum rekursi berikutnya, memanggil `jalankan` dengan 4000 kurung gagal dengan `GalatBatas` pada tingkat ke-201. Jangan menjadikan *menangkap* `StackOverflowError` sebagai strategi: ia adalah `Error`, tak menjamin keadaan program sesudahnya, dan perilakunya dapat berbeda pada kompilasi AOT. Tetapkan batas lebih dulu.
- Deteksi overflow tanpa tipe yang lebih lebar: penjumlahan melimpah hanya bila kedua operan bertanda sama tetapi hasilnya berbeda tanda; perkalian dicek dengan membagi balik (`r ~/ a != b`) setelah dua kasus pojok (`min * -1`) ditangani lebih dulu. Pembagian dan sisa dengan `-1` dialihkan ke `_negasi` dan `0` agar tak bergantung pada perilaku `min ~/ -1` pada platform.
- Lingkungan disalin per `let` (`{...lingkungan, nama: ...}`). Itu sederhana dan menjaga cakupan lexical, dengan biaya salinan yang dibatasi oleh batas pohon; alternatifnya (daftar bertaut) menjadi kandidat optimasi.
- `jalankan` menerima `langkahMaks` agar batas langkah dapat dites. Pada v1 jumlah langkah paling banyak sama dengan jumlah simpul (maksimum beberapa ribu), jadi batas 100 000 baru bermakna setelah v2 menambah fungsi rekursif.

**P1.4 — tes: tabel, fuzz, batas, diferensial, dan round-trip.**

```dart
// test/evaluasi_test.dart dan test/batas_test.dart (digabung di sini)
import 'package:mini/mini.dart';
import 'package:test/test.dart';

int? _nilai(String t, {int langkahMaks = 100000}) => switch (jalankan(t, langkahMaks: langkahMaks)) {
      Sukses(:final nilai) => nilai,
      Gagal() => null,
    };

Galat? _galat(String t, {int langkahMaks = 100000}) => switch (jalankan(t, langkahMaks: langkahMaks)) {
      Gagal(:final galat) => galat,
      Sukses() => null,
    };

void main() {
  group('evaluasi', () {
    const kasus = <(String, int)>[
      ('1 + 2 * 3', 7),
      ('(1 + 2) * 3', 9),
      ('10 - 3 - 2', 5), // asosiatif kiri
      ('-2 * 3', -6),
      ('- -4', 4),
      ('7 / 2', 3),
      ('-7 / 2', -3), // memotong ke nol
      ('-7 % 3', 2), // sisa tak negatif
      ('let x = 5 in x * x', 25),
      ('let x = 1 in let x = 2 in x', 2), // bayangan
      ('let x = 2 in let y = x * 3 in x + y', 8),
      ('-9223372036854775807 - 1', -9223372036854775808),
    ];
    for (final (teks, harapan) in kasus) {
      test(teks, () => expect(_nilai(teks), harapan));
    }

    test('bagi nol menunjuk ke operator', () {
      final g = _galat('1 / 0');
      expect(g, isA<GalatRuntime>());
      expect(g?.posisi, 2);
    });

    test('overflow dan literal di luar rentang', () {
      expect(_galat('9223372036854775807 + 1'), isA<GalatRuntime>());
      expect(_galat('-9223372036854775807 - 2'), isA<GalatRuntime>());
      expect(_galat('3037000500 * 3037000500'), isA<GalatRuntime>());
      expect(_galat('-(-9223372036854775807 - 1)'), isA<GalatRuntime>());
      expect(_galat('9223372036854775808'), isA<GalatLeksikal>());
    });

    test('galat sintaks dan nama', () {
      expect(_galat('1 +'), isA<GalatSintaks>());
      expect(_galat('(1'), isA<GalatSintaks>());
      expect(_galat('let x = 1 x'), isA<GalatSintaks>());
      expect(_galat('y'), isA<GalatRuntime>());
      expect(_galat('1 # 2'), isA<GalatLeksikal>());
    });
  });

  group('batas', () {
    test('kurung 4000 tingkat: GalatBatas, bukan StackOverflowError', () {
      expect(_galat('(' * 4000 + '1' + ')' * 4000), isA<GalatBatas>());
    });
    test('minus beruntun 5000: GalatBatas', () => expect(_galat('-' * 5000 + '1'), isA<GalatBatas>()));
    test('rantai 4000 suku: GalatBatas (tinggi pohon)', () => expect(_galat('1' + '+1' * 4000), isA<GalatBatas>()));
    test('masukan terlalu panjang', () => expect(_galat('1' * 10001), isA<GalatBatas>()));
    test('batas langkah dapat dipicu lewat parameter', () {
      expect(_galat('1+1+1+1+1', langkahMaks: 3), isA<GalatBatas>());
      expect(_nilai('1+1+1+1+1', langkahMaks: 9), 5);
    });
  });
}
```

```dart
// test/diferensial_test.dart dan test/roundtrip_test.dart (generator dan acuan bersama)
import 'dart:math';

import 'package:mini/domain/ast.dart';
import 'package:mini/domain/parser.dart';
import 'package:mini/mini.dart';
import 'package:test/test.dart';

import 'properti.dart';

int _besar(Random r) => r.nextBool() ? r.nextInt(1000) : (r.nextInt(1 << 31) << 31) | r.nextInt(1 << 31); // sampai 62 bit

Ekspresi acakEkspresi(Random r, int sisa, List<String> terikat) {
  if (sisa <= 0 || r.nextInt(5) == 0) {
    if (terikat.isNotEmpty && r.nextBool()) return Variabel(0, terikat[r.nextInt(terikat.length)]);
    return Angka(0, _besar(r));
  }
  switch (r.nextInt(4)) {
    case 0:
      return Negasi(0, acakEkspresi(r, sisa - 1, terikat));
    case 1:
      final nama = 'v${r.nextInt(3)}';
      return Ikat(0, nama, acakEkspresi(r, sisa - 1, terikat), acakEkspresi(r, sisa - 1, [...terikat, nama]));
    default:
      return Biner(0, Op.values[r.nextInt(Op.values.length)], acakEkspresi(r, sisa - 1, terikat),
          acakEkspresi(r, sisa - 1, terikat));
  }
}

final _lo = BigInt.parse('-9223372036854775808');
final _hi = BigInt.parse('9223372036854775807');

/// ACUAN independen dengan BigInt. null berarti galat runtime: bagi nol, atau hasil
/// antara MANA PUN di luar rentang 64-bit (sama dengan semantik interpreter yang dicek).
BigInt? _acuan(Ekspresi e, Map<String, BigInt> env) {
  BigInt? dalamRentang(BigInt v) => (v < _lo || v > _hi) ? null : v;
  switch (e) {
    case Angka(:final nilai):
      return BigInt.from(nilai);
    case Variabel(:final nama):
      return env[nama];
    case Negasi(:final operan):
      final v = _acuan(operan, env);
      return v == null ? null : dalamRentang(-v);
    case Biner(:final op, :final kiri, :final kanan):
      final a = _acuan(kiri, env);
      final b = _acuan(kanan, env);
      if (a == null || b == null) return null;
      return switch (op) {
        Op.tambah => dalamRentang(a + b),
        Op.kurang => dalamRentang(a - b),
        Op.kali => dalamRentang(a * b),
        Op.bagi => b == BigInt.zero ? null : dalamRentang(a ~/ b),
        Op.sisa => b == BigInt.zero ? null : dalamRentang(a % b),
      };
    case Ikat(:final nama, :final nilai, :final badan):
      final v = _acuan(nilai, env);
      return v == null ? null : _acuan(badan, {...env, nama: v});
  }
}

void main() {
  properti('diferensial: interpreter sama dengan acuan BigInt', (acak) {
    final ast = acakEkspresi(acak, 6, const []);
    final teks = cetak(ast);
    final harapan = _acuan(ast, const {});
    switch (jalankan(teks)) {
      case Sukses(:final nilai):
        expect(harapan, isNotNull, reason: 'interpreter berhasil, acuan galat: $teks');
        expect(BigInt.from(nilai), harapan, reason: teks);
      case Gagal(:final galat):
        expect(harapan, isNull, reason: '$teks -> ${galat.pesan}');
    }
  }, putaran: 5000);

  properti('roundtrip: cetak lalu parse mengembalikan struktur yang sama', (acak) {
    final ast = acakEkspresi(acak, 7, const []);
    final teks = cetak(ast);
    switch (parse(teks)) {
      case Sukses(:final nilai):
        expect(kanonik(nilai), kanonik(ast), reason: teks);
      case Gagal(:final galat):
        fail('gagal mengurai hasil cetak: ${galat.pesan} pada $teks');
    }
  }, putaran: 5000);

  properti('fuzz mutasi: ekspresi valid yang dirusak satu karakter tetap menghasilkan Hasil', (acak) {
    final teks = cetak(acakEkspresi(acak, 5, const []));
    final i = acak.nextInt(teks.length + 1);
    const sisip = '()+-*/% =x9\n';
    final s = sisip[acak.nextInt(sisip.length)];
    final rusak = switch (acak.nextInt(3)) {
      0 => teks.replaceRange(i, i, s),
      1 => i < teks.length ? teks.replaceRange(i, i + 1, '') : teks,
      _ => i < teks.length ? teks.replaceRange(i, i + 1, s) : teks,
    };
    final hasil = jalankan(rusak); // tak boleh melempar
    if (hasil case Gagal(:final galat)) {
      expect(galat.posisi, inInclusiveRange(0, rusak.length), reason: rusak);
    }
  }, putaran: 20000);
}
```

- **Acuan BigInt independen dari kode yang diuji**: tak berbagi fungsi `_tambah`, `_kali`, dan seterusnya. Ia menganggap galat bila *hasil antara mana pun* keluar dari 64-bit, persis semantik interpreter yang dicek; bila acuan hanya menilai hasil akhir, ia akan menyimpulkan interpreter salah padahal hanya semantik overflow-nya berbeda. Itu pelajaran tentang menyatakan semantik di spesifikasi sebelum menulis oracle.
- Pembangkit memadukan angka kecil (hasil tak overflow) dan angka hingga 62 bit (overflow sering terjadi) agar kedua sisi, sukses dan galat, sama-sama teruji. Angka 62-bit dirangkai dari dua `nextInt` karena `Random.nextInt` dibatasi 2^32.
- Properti round-trip membandingkan **bentuk kanonik**, bukan teks: struktur pohon yang sama dapat dicetak dengan spasi atau kurung berbeda, dan posisi sumber memang berbeda. Properti ini sekaligus menguji pencetak (kurung minimal) dan parser.
- Fuzz mutasi lebih tajam daripada teks acak murni: sebagian besar teks acak ditolak lexer di karakter pertama, sedangkan satu karakter rusak pada program valid menjangkau jauh ke dalam parser. Sebaliknya, teks acak murni baik untuk lexer; pakai keduanya.

**P1.5 — v2 (fungsi dan rekursi), pengorbanan, rencana ukur, dan latihan.**

| Fitur v2 | Aturan | Invarian baru | Bukti yang diharapkan |
| --- | --- | --- | --- |
| if c then a else b | 0 berarti salah, selain 0 benar; hanya cabang terpilih dievaluasi | cabang tak terpilih tak pernah menghasilkan galat | if 1 then 5 else 1 / 0 bernilai 5 |
| fn f(x) = e in rest | satu parameter; f terlihat di e (rekursi) dan di rest; e hanya melihat x dan fungsi, tanpa closure atas let | variabel luar tak terlihat di badan fungsi | tes lingkup: badan yang memakai variabel luar menjadi GalatRuntime |
| panggilan f(e) | argumen dievaluasi lebih dulu | kedalaman panggilan paling banyak 200 | fn f(x) = f(x) in f(1) menjadi GalatBatas, bukan StackOverflowError |
| bahan bakar | setiap simpul dihitung, batas 100 000 | waktu evaluasi terbatas | fn f(x) = if x then f(x - 1) + f(x - 1) else 0 in f(30) menjadi GalatBatas (bahan bakar habis; kedalaman hanya 30) |
| rekursi berguna | fib dengan if bersarang | hasil benar dalam batas | fn fib(n) = if n then (if n - 1 then fib(n - 1) + fib(n - 2) else 1) else 0 in fib(15) bernilai 610 (perkirakan puluhan ribu langkah; ukur di mesinmu) |

Kedalaman panggilan membatasi **tumpukan**; bahan bakar membatasi **waktu**. Keduanya dibutuhkan: rekursi eksponensial tak pernah dalam tetapi tak pernah selesai, dan rekursi ekor tak terbatas selesai cepat per langkah tetapi menghabiskan tumpukan. Menambahkan v2 mengubah SPEC (invarian dan batas baru) **sebelum** kode, bukan sesudahnya.

| Sumbu | Status yang diantisipasi | Keputusan | Bukti |
| --- | --- | --- | --- |
| Kebenaran | dipertahankan | semantik tertulis; acuan BigInt; round-trip | test/diferensial\_test.dart, test/roundtrip\_test.dart |
| Keamanan | dipertahankan sebagian | empat batas bertegak; tanpa I/O dan tanpa akses sistem di bahasa; tanpa sandbox proses | test/batas\_test.dart, docs/ANCAMAN.md |
| Kecepatan | dikorbankan sebagian | tree-walking, salinan lingkungan per let, penghitung langkah di tiap simpul | docs/BENCHMARK.md |
| Efisiensi | dikorbankan sebagian | pohon dialokasikan penuh; tinggi dan panjang dibatasi, bukan memori | docs/BENCHMARK.md (RSS) |
| Keterawatan | dipertahankan | `sealed` dengan `switch` exhaustive: node baru tak bisa terlewat | tool/cek\_arsitektur.dart |

Rencana ukur (hipotesis tanpa angka): (1) waktu pindai dan parse terhadap panjang masukan 1 000 sampai 10 000 karakter, linear; (2) waktu evaluasi terhadap jumlah langkah, linear; (3) biaya salinan lingkungan pada `let` bersarang 200 tingkat, kuadrat dalam kedalaman tetapi kecil secara mutlak. Kandidat optimasi: **O1** lingkungan berupa daftar bertaut persisten alih-alih salinan peta, **O2** mengompilasi pohon menjadi closure Dart sekali lalu menjalankannya berulang, **O3** menaruh penghitung langkah hanya di titik yang dapat berulang (panggilan), bukan di tiap simpul. O3 mengubah semantik batas langkah; putuskan dengan kriteria 10.4 dan perbarui SPEC bila diterima.

- **L-P1-1.** Implementasikan v2 sesuai tabel: tambah invarian dan batas ke SPEC dulu, lalu tes merah, lalu kode. Hati-hati dengan lingkup fungsi tanpa closure dan dengan kedalaman panggilan.
- **L-P1-2.** Ratakan rantai operator asosiatif-kiri menjadi evaluasi iteratif sehingga rantai 4000 suku tak lagi `GalatBatas`; catat bagaimana batas tinggi pohon berubah dan mengapa jawabannya tetap perlu batas.
- **L-P1-3.** Buat pesan galat yang manusiawi dengan cuplikan baris dan tanda `^` memakai `lokasi`. Tes dengan keluaran yang kamu tulis sendiri, bukan hasil tempel.
- **L-P1-4.** Bungkus dengan CLI `bin/mini.dart`: baca satu ekspresi dari argumen atau dari stdin, kode keluar 0 bila sukses dan 65 untuk semua galat. **Batasi pembacaan stdin** sampai `batasPanjang + 1` karakter sebelum memanggil `jalankan`: membaca masukan tanpa batas adalah vektor DoS tersendiri, dan batas di `parse` baru berlaku setelah semua masukan terbaca.

**P3.1 — Proyek 3, penjadwal tugas berbasis graf: status kesiapan dan spesifikasi awal.** Status: **sebagian**. Graf dan urut topologis (Modul 2.3) belum dipastikan tercakup. Spike 6 sampai 8 jam: urutkan topologis lima simpul dengan tangan memakai algoritma Kahn (ulangi: ambil simpul tanpa prasyarat tersisa, keluarkan, kurangi hitungan penunggunya), lalu tunjukkan bagaimana simpul yang tersisa membuktikan adanya siklus.

```markdown
# SPEC: jadwal (penjadwal tugas berbasis DAG)

## Masalah dan non-tujuan
- Masalah: menjalankan sekumpulan tugas asinkron yang saling bergantung; menghormati urutan, membatasi paralelisme, dan melaporkan status akhir tiap tugas; urutan mulai deterministik untuk masukan yang sama.
- Non-tujuan: persistensi antar proses, terdistribusi, prioritas dinamis, penjadwalan berbasis jam (cron), eksekusi lintas isolate (v1 hanya satu isolate; tugas CPU berat adalah latihan).

## Invarian
1. Graf valid: setiap prasyarat merujuk simpul yang ada; tanpa siklus. Graf bersiklus ditolak SEBELUM tugas apa pun berjalan, dengan menyebut siklusnya.
2. urutTopologis deterministik: di antara simpul yang siap, yang dipilih adalah id terkecil secara leksikografis; hasilnya menghormati setiap sisi.
3. Tiap tugas dijalankan paling banyak sekali.
4. Tugas dimulai hanya setelah semua prasyaratnya sukses.
5. Tugas yang berjalan bersamaan paling banyak sebanyak paralel (1 sampai 64).
6. Bila tugas gagal, seluruh turunan transitifnya berstatus dilewati dan tak pernah berjalan; tugas yang tak bergantung padanya tetap dijalankan sampai selesai (kebijakan lanjutkan).
7. jalankan selesai hanya setelah tak ada tugas berjalan, dan setiap simpul berstatus akhir: sukses, gagal, atau dilewati.

## Batas
| Hal | Batas | Alasan |
| --- | --- | --- |
| Simpul | 10 000 | memori dan waktu validasi |
| Sisi | 100 000 | idem |
| Panjang id | 1 sampai 64 karakter | pesan galat dan pengurutan terkendali |
| Paralelisme | 1 sampai 64 | mencegah ledakan tugas bersamaan |

## Kegagalan yang dijanjikan
| Kondisi | Hasil | Kode keluar CLI |
| --- | --- | --- |
| prasyarat tak dikenal, id tak sah, batas dilanggar, atau siklus | GrafTakValid dengan alasan | 65 |
| satu tugas atau lebih gagal | laporan status per tugas | 1 |
| semua sukses | laporan status per tugas | 0 |

## Kriteria penerimaan
| # | Diberikan | Ketika | Maka | Bukti (tes) |
| --- | --- | --- | --- | --- |
| 1 | graf bersiklus (termasuk simpul yang bergantung pada dirinya) | bangun dan urutkan | Berputar dengan siklus yang setiap sisinya ada | test/graf_test.dart |
| 2 | DAG acak | urutTopologis | setiap sisi dihormati; setiap simpul tepat sekali; sama untuk urutan sisip berbeda | test/graf_test.dart |
| 3 | DAG acak berukuran paling banyak 6 | urutTopologis | sama dengan urutan sah terkecil hasil brute force | test/graf_test.dart |
| 4 | DAG acak dan durasi acak, paralel acak (waktu virtual) | jalankan | berjalan bersamaan tak melebihi paralel; tiap tugas sekali; prasyarat selesai sebelum dependen mulai | test/executor_test.dart |
| 5 | paralelisme tak terbatas | jalankan | total waktu sama dengan jalur kritis (acuan DP) | test/executor_test.dart |
| 6 | beberapa tugas gagal sengaja | jalankan | status sama dengan acuan; turunan tak pernah berjalan | test/executor_test.dart |
| 7 | graf kosong | jalankan | selesai segera dengan peta kosong | test/executor_test.dart |
```

- Perhatikan invarian 2: **pilihan id terkecil** adalah keputusan spesifikasi, bukan kebetulan implementasi. Tanpa itu, urutan mulai bergantung pada urutan sisip peta dan tes menjadi rapuh.
- Kebijakan kegagalan (invarian 6) adalah pilihan produk yang harus ditulis: *lanjutkan yang independen* versus *hentikan semuanya*. Pilihan lain (L-P3-2) mengubah invarian dan tes.
- Tugas adalah kode pemanggil: penjadwal tak dapat menjamin tugas itu berhenti. Ini menjadi ancaman terbesar proyek (tugas macet menahan slot), dicatat di ANCAMAN.md dan ditangani lewat timeout kooperatif di v1.1.

**P3.2 — domain murni: graf dan urut topologis (`lib/domain/graf.dart`).**

```dart
import 'dart:collection';

const int batasSimpul = 10000;
const int batasSisi = 100000;

final class GrafTakValid implements Exception {
  GrafTakValid(this.alasan);
  final String alasan;
  @override
  String toString() => 'GrafTakValid: $alasan';
}

sealed class HasilUrut {
  const HasilUrut();
}

final class Berurut extends HasilUrut {
  const Berurut(this.urutan);
  final List<String> urutan;
}

/// [siklus]: setiap elemen bergantung pada elemen berikutnya, dan elemen terakhir bergantung pada yang pertama.
final class Berputar extends HasilUrut {
  const Berputar(this.siklus);
  final List<String> siklus;
}

final class Graf {
  Graf._(this._prasyarat, this._dependen);

  final Map<String, Set<String>> _prasyarat; // simpul -> yang harus selesai lebih dulu
  final Map<String, Set<String>> _dependen; // simpul -> yang menunggunya (kebalikan)

  /// Validasi struktur (bukan siklus): id, prasyarat tak dikenal, dan batas ukuran.
  factory Graf.dari(Map<String, Iterable<String>> prasyarat) {
    if (prasyarat.length > batasSimpul) throw GrafTakValid('simpul melebihi $batasSimpul');
    final dependen = <String, Set<String>>{};
    for (final s in prasyarat.keys) {
      if (s.isEmpty || s.length > 64) throw GrafTakValid('id tak sah: panjang harus 1..64');
      dependen[s] = <String>{};
    }
    final hasil = <String, Set<String>>{};
    var sisi = 0;
    for (final MapEntry(key: s, value: daftar) in prasyarat.entries) {
      final unik = daftar.toSet();
      for (final x in unik) {
        final penunggu = dependen[x];
        if (penunggu == null) throw GrafTakValid('$s bergantung pada simpul tak dikenal: $x');
        penunggu.add(s);
        if (++sisi > batasSisi) throw GrafTakValid('sisi melebihi $batasSisi');
      }
      hasil[s] = unik;
    }
    return Graf._(hasil, dependen);
  }

  List<String> get simpul => _prasyarat.keys.toList()..sort();
  Iterable<String> prasyarat(String s) => _prasyarat[s] ?? const <String>{};
  Iterable<String> dependen(String s) => _dependen[s] ?? const <String>{};

  /// Algoritma Kahn dengan himpunan siap terurut: selalu mengambil id terkecil (invarian 2).
  HasilUrut urutTopologis() {
    final sisa = {for (final e in _prasyarat.entries) e.key: e.value.length};
    final siap = SplayTreeSet<String>()..addAll([for (final e in sisa.entries) if (e.value == 0) e.key]);
    final urutan = <String>[];
    while (siap.isNotEmpty) {
      final s = siap.first;
      siap.remove(s);
      urutan.add(s);
      for (final t in dependen(s)) {
        final n = (sisa[t] ?? 1) - 1;
        sisa[t] = n;
        if (n == 0) siap.add(t);
      }
    }
    if (urutan.length == _prasyarat.length) return Berurut(urutan);
    final tersisa = SplayTreeSet<String>()..addAll([for (final e in sisa.entries) if (e.value > 0) e.key]);
    return Berputar(_cariSiklus(tersisa));
  }

  /// Setiap simpul tersisa punya setidaknya satu prasyarat yang juga tersisa (jika tidak,
  /// ia sudah keluar). Menelusuri prasyarat itu pasti berulang: simpul pertama yang berulang
  /// menandai siklus.
  List<String> _cariSiklus(SplayTreeSet<String> tersisa) {
    final jejak = <String>[];
    var sekarang = tersisa.first;
    while (true) {
      final i = jejak.indexOf(sekarang);
      if (i >= 0) return jejak.sublist(i);
      jejak.add(sekarang);
      final berikut = prasyarat(sekarang).where(tersisa.contains).toList()..sort();
      if (berikut.isEmpty) throw StateError('pelanggaran invarian internal: simpul tersisa tanpa prasyarat tersisa');
      sekarang = berikut.first;
    }
  }
}
```

- **Dua peta, dua arah.** `_prasyarat` menjawab *siapa yang harus selesai lebih dulu*; `_dependen` (kebalikannya) menjawab *siapa yang menunggu saya*. Kahn dan executor sama-sama butuh arah kedua agar O(V + E); tanpa itu, tiap penyelesaian memindai seluruh graf.
- Siklus tak dideteksi saat membangun graf, melainkan oleh `urutTopologis`: sisa Kahn adalah bukti siklus, dan `_cariSiklus` mengubah bukti itu menjadi daftar simpul yang dapat dibaca manusia. Pencarian dimulai dari simpul terkecil yang tersisa dan memilih prasyarat terkecil, sehingga hasilnya juga deterministik.
- `StateError` di `_cariSiklus` menandai **bug**, bukan masukan buruk: kalau invarian internal terlanggar, lebih baik berhenti keras daripada mengembalikan siklus palsu. Masukan buruk selalu berupa `GrafTakValid` atau `Berputar`.
- `jejak.indexOf` membuat pencarian siklus O(n^2) pada kasus terburuk; cukup untuk batas 10 000 simpul tetapi layak dicatat sebagai kandidat optimasi memakai peta posisi.

**P3.3 — executor: paralelisme terbatas dengan isolasi kegagalan (`lib/domain/executor.dart`).**

```dart
import 'dart:async';
import 'dart:collection';

import 'graf.dart';

enum Status { menunggu, berjalan, sukses, gagal, dilewati }

/// true bila sukses; galat apa pun, termasuk Error, menjadi false.
Future<bool> _jalankanSatu(Future<void> Function() fungsi) async {
  try {
    await fungsi();
    return true;
  } catch (_) {
    return false;
  }
}

Future<Map<String, Status>> jalankan(
  Graf graf,
  Map<String, Future<void> Function()> kerja, {
  int paralel = 4,
}) async {
  if (paralel < 1 || paralel > 64) throw RangeError.range(paralel, 1, 64, 'paralel');
  if (graf.urutTopologis() case Berputar(:final siklus)) {
    throw GrafTakValid('siklus: ${siklus.join(' -> ')}');
  }
  for (final s in graf.simpul) {
    if (!kerja.containsKey(s)) throw ArgumentError.value(s, 'kerja', 'tak ada pekerjaan untuk simpul ini');
  }

  final status = {for (final s in graf.simpul) s: Status.menunggu};
  final sisa = {for (final s in graf.simpul) s: graf.prasyarat(s).length};
  final siap = SplayTreeSet<String>()..addAll([for (final e in sisa.entries) if (e.value == 0) e.key]);
  var berjalan = 0;
  final selesai = Completer<void>();

  void lewatiTurunan(String asal) {
    final tumpukan = [asal];
    while (tumpukan.isNotEmpty) {
      final u = tumpukan.removeLast();
      for (final v in graf.dependen(u)) {
        if (status[v] == Status.menunggu) {
          status[v] = Status.dilewati;
          tumpukan.add(v);
        }
      }
    }
  }

  void mulai() {
    while (berjalan < paralel && siap.isNotEmpty) {
      final s = siap.first;
      siap.remove(s);
      final fungsi = kerja[s];
      if (fungsi == null) continue; // tak mungkin: sudah divalidasi di atas
      status[s] = Status.berjalan;
      berjalan++;
      unawaited(_jalankanSatu(fungsi).then((ok) {
        berjalan--;
        if (ok) {
          status[s] = Status.sukses;
          for (final v in graf.dependen(s)) {
            final n = (sisa[v] ?? 1) - 1;
            sisa[v] = n;
            if (n == 0 && status[v] == Status.menunggu) siap.add(v);
          }
        } else {
          status[s] = Status.gagal;
          lewatiTurunan(s);
        }
        mulai();
      }));
    }
    if (berjalan == 0 && siap.isEmpty && !selesai.isCompleted) selesai.complete();
  }

  mulai();
  await selesai.future;
  return status;
}
```

- **Mesin keadaan eksplisit.** `Status` plus dua peta (`sisa` hitungan prasyarat, `siap` himpunan terurut) adalah seluruh keadaan; tidak ada keadaan tersembunyi di dalam closure. Setiap transisi terjadi di satu tempat: `mulai` (siap menjadi berjalan) dan `.then` (berjalan menjadi sukses atau gagal).
- Penyelesaian terdeteksi lewat `berjalan == 0 && siap.isEmpty`. Mengapa pasti tak ada simpul `menunggu` yang tertinggal? Simpul yang masih menunggu punya prasyarat yang belum sukses; prasyarat itu berjalan (maka `berjalan > 0`), atau menunggu (rekursi), atau gagal. Bila gagal, `lewatiTurunan` sudah menandai seluruh turunan transitif yang masih menunggu sebagai dilewati. Argumen seperti ini yang membuat invarian 7 bukan sekadar harapan.
- `_jalankanSatu` menangkap `catch (_)` yang juga menangkap `Error`. Itu disengaja di *batas* antara penjadwal dan kode tugas: kegagalan tugas tak boleh menjatuhkan penjadwal. Di tempat lain di kode ini, menangkap `Error` adalah bau.
- `unawaited(...)` menyatakan bahwa future itu sengaja tak ditunggu; penyelesaian dikomunikasikan lewat `Completer`. Tanpa `unawaited`, lint `unawaited_futures` (10.2 Contoh 9) akan menandainya.
- Penjadwal ini berjalan di **satu isolate**: asinkron berarti tugas yang menunggu I/O atau timer berjalan bersamaan, tetapi tugas CPU berat tetap bergiliran. Itu batas yang harus ditulis di KEPUTUSAN.md, bukan kejutan di benchmark.

**P3.4 — tes: properti graf dan executor dengan waktu virtual.** Memakai `properti(...)` (8.1) dan `fakeAsync` (7.7).

```dart
// test/graf_test.dart
import 'dart:math';

import 'package:jadwal/domain/graf.dart';
import 'package:test/test.dart';

import 'properti.dart';

String _nama(int i) => 'n$i';

/// DAG acak: simpul diberi peringkat 0..k-1 lalu id diacak; sisi hanya dari peringkat lebih kecil.
/// Urutan entri peta = peringkat topologis (dipakai sebagai acuan oleh tes executor).
Map<String, List<String>> acakDag(Random r, int k, {String Function(int) nama = _nama}) {
  final id = List.generate(k, nama)..shuffle(r);
  return {
    for (var j = 0; j < k; j++)
      id[j]: [for (var i = 0; i < j; i++) if (r.nextDouble() < 0.25) id[i]],
  };
}

List<String>? _urutan(Graf g) => switch (g.urutTopologis()) {
      Berurut(:final urutan) => urutan,
      Berputar() => null,
    };

Iterable<List<String>> _permutasi(List<String> a) sync* {
  if (a.length <= 1) {
    yield [...a];
    return;
  }
  for (var i = 0; i < a.length; i++) {
    final sisa = [...a]..removeAt(i);
    for (final p in _permutasi(sisa)) {
      yield [a[i], ...p];
    }
  }
}

int _banding(List<String> a, List<String> b) {
  for (var i = 0; i < a.length && i < b.length; i++) {
    final c = a[i].compareTo(b[i]);
    if (c != 0) return c;
  }
  return a.length.compareTo(b.length);
}

bool _sah(List<String> urutan, Map<String, List<String>> d) {
  final pos = {for (var i = 0; i < urutan.length; i++) urutan[i]: i};
  return d.entries.every((e) => e.value.every((p) => (pos[p] ?? 1 << 30) < (pos[e.key] ?? -1)));
}

void main() {
  properti('urutTopologis: tiap sisi dihormati, tiap simpul sekali, tak bergantung urutan sisip', (acak) {
    final d = acakDag(acak, 1 + acak.nextInt(30));
    final urutan = _urutan(Graf.dari(d));
    expect(urutan, isNotNull, reason: 'DAG dilaporkan bersiklus: $d');
    final u = urutan ?? const <String>[];
    expect(u.length, d.length);
    expect(u.toSet(), d.keys.toSet());
    expect(_sah(u, d), isTrue, reason: '$u untuk $d');

    final entri = d.entries.toList()..shuffle(acak);
    final acakUlang = {for (final e in entri) e.key: e.value.reversed.toList()};
    expect(_urutan(Graf.dari(acakUlang)), u);
  });

  properti('urutTopologis sama dengan urutan sah terkecil (brute force, k <= 6)', (acak) {
    final d = acakDag(acak, 1 + acak.nextInt(6), nama: (i) => String.fromCharCode(97 + i));
    final sah = _permutasi(d.keys.toList()..sort()).where((p) => _sah(p, d)).toList()..sort(_banding);
    expect(_urutan(Graf.dari(d)), sah.first, reason: '$d');
  });

  properti('siklus yang disisipkan terdeteksi dan siklus yang dilaporkan sungguh siklus', (acak) {
    final d = acakDag(acak, 1 + acak.nextInt(20));
    final sisi = [for (final e in d.entries) for (final p in e.value) (e.key, p)];
    if (sisi.isEmpty) {
      final s = d.keys.elementAt(acak.nextInt(d.length));
      d[s] = [s]; // bergantung pada dirinya
    } else {
      final (anak, induk) = sisi[acak.nextInt(sisi.length)];
      d[induk] = [...?d[induk], anak]; // sisi balik: siklus sepanjang 2 atau lebih
    }
    switch (Graf.dari(d).urutTopologis()) {
      case Berurut(:final urutan):
        fail('siklus tak terdeteksi: $urutan untuk $d');
      case Berputar(:final siklus):
        expect(siklus, isNotEmpty);
        expect(siklus.toSet().length, siklus.length, reason: 'simpul berulang: $siklus');
        for (var i = 0; i < siklus.length; i++) {
          expect(d[siklus[i]] ?? const <String>[], contains(siklus[(i + 1) % siklus.length]), reason: '$siklus');
        }
    }
  });

  test('prasyarat tak dikenal dan id tak sah ditolak', () {
    expect(() => Graf.dari({'a': ['x']}), throwsA(isA<GrafTakValid>()));
    expect(() => Graf.dari({'': <String>[]}), throwsA(isA<GrafTakValid>()));
  });
}
```

```dart
// test/executor_test.dart
import 'dart:async';
import 'dart:math';

import 'package:fake_async/fake_async.dart';
import 'package:jadwal/domain/executor.dart';
import 'package:jadwal/domain/graf.dart';
import 'package:test/test.dart';

import 'graf_test.dart' show acakDag;
import 'properti.dart';

final class Rekam {
  final status = <String, Status>{};
  final mulai = <String, Duration>{};
  final akhir = <String, Duration>{};
  final kali = <String, int>{};
  var aktif = 0;
  var maksAktif = 0;
  var total = Duration.zero;
}

Rekam _lari(Map<String, List<String>> d, Map<String, int> durasi, {required int paralel, Set<String> gagal = const {}}) {
  final r = Rekam();
  fakeAsync((async) {
    final kerja = {
      for (final s in d.keys)
        s: () async {
          r.kali[s] = (r.kali[s] ?? 0) + 1;
          r.mulai[s] = async.elapsed;
          r.aktif++;
          if (r.aktif > r.maksAktif) r.maksAktif = r.aktif;
          await Future<void>.delayed(Duration(milliseconds: durasi[s] ?? 1));
          r.aktif--;
          r.akhir[s] = async.elapsed;
          if (gagal.contains(s)) throw StateError('gagal sengaja');
        },
    };
    unawaited(jalankan(Graf.dari(d), kerja, paralel: paralel).then((h) {
      r.status.addAll(h);
      r.total = async.elapsed;
    }));
    async.elapse(const Duration(hours: 1));
  });
  return r;
}

void main() {
  properti('paralelisme tak melebihi batas; tiap tugas sekali; prasyarat selesai sebelum dependen mulai', (acak) {
    final k = 1 + acak.nextInt(25);
    final d = acakDag(acak, k);
    final durasi = {for (final s in d.keys) s: 1 + acak.nextInt(20)};
    final paralel = 1 + acak.nextInt(5);
    final r = _lari(d, durasi, paralel: paralel);
    expect(r.maksAktif, lessThanOrEqualTo(paralel));
    expect(r.kali.length, k);
    expect(r.kali.values.every((n) => n == 1), isTrue);
    expect(r.status.values.every((s) => s == Status.sukses), isTrue);
    for (final e in d.entries) {
      for (final p in e.value) {
        final selesaiP = r.akhir[p] ?? const Duration(days: 999);
        final mulaiC = r.mulai[e.key] ?? Duration.zero;
        expect(selesaiP <= mulaiC, isTrue, reason: '$p harus selesai sebelum ${e.key} mulai');
      }
    }
  });

  properti('paralelisme tak terbatas: total waktu sama dengan jalur kritis', (acak) {
    final k = 1 + acak.nextInt(25);
    final d = acakDag(acak, k);
    final durasi = {for (final s in d.keys) s: 1 + acak.nextInt(20)};
    final r = _lari(d, durasi, paralel: 64);

    // ACUAN: DP jalur terpanjang, tanpa memakai kode Graf atau executor.
    final memo = <String, int>{};
    int selesai(String s) =>
        memo[s] ??= (durasi[s] ?? 0) + (d[s] ?? const <String>[]).fold(0, (m, p) => max(m, selesai(p)));
    final harapan = d.keys.map(selesai).fold(0, max);
    expect(r.total.inMilliseconds, harapan);
  });

  properti('kegagalan: turunan dilewati, yang independen tetap sukses, dan sesuai acuan', (acak) {
    final k = 1 + acak.nextInt(25);
    final d = acakDag(acak, k);
    final durasi = {for (final s in d.keys) s: 1 + acak.nextInt(20)};
    final gagal = {for (final s in d.keys) if (acak.nextDouble() < 0.2) s};
    final r = _lari(d, durasi, paralel: 1 + acak.nextInt(4), gagal: gagal);

    // ACUAN memakai urutan entri peta (= peringkat topologis dari pembangkit).
    final harapan = <String, Status>{};
    for (final e in d.entries) {
      final cacat = e.value.any((p) => harapan[p] == Status.gagal || harapan[p] == Status.dilewati);
      harapan[e.key] = cacat ? Status.dilewati : (gagal.contains(e.key) ? Status.gagal : Status.sukses);
    }
    expect(r.status, harapan);
    for (final e in harapan.entries) {
      expect(r.kali[e.key] ?? 0, e.value == Status.dilewati ? 0 : 1, reason: e.key);
    }
  });

  test('graf kosong selesai segera', () {
    final r = _lari(const {}, const {}, paralel: 4);
    expect(r.status, isEmpty);
    expect(r.total, Duration.zero);
  });
}
```

- **Waktu virtual membuat tes paralelisme deterministik dan cepat.** `fakeAsync` menggerakkan `Future.delayed` tanpa menunggu jam dinding; `async.elapsed` memberi cap waktu yang dapat dibandingkan persis. Tes serupa dengan jam nyata akan lambat dan acak.
- **Tiga acuan independen.** Brute force permutasi untuk urutan terkecil (hanya untuk k kecil, karena n!), DP jalur terpanjang untuk total waktu, dan penurunan status per simpul menurut peringkat untuk kegagalan. Tak satu pun memakai `Graf` atau `jalankan`; itulah yang membuatnya oracle, bukan salinan.
- Pembangkit menyisipkan peta menurut **peringkat topologis** sehingga urutan entri peta dapat dipakai sebagai urutan evaluasi acuan; komentar di pembangkit mencatat ketergantungan ini agar tak rusak saat pembangkit diubah.
- Pada tes siklus, sisi balik dibuat dari sisi yang ada (anak menjadi prasyarat induknya), yang pasti membentuk siklus; bila tak ada sisi, simpul dibuat bergantung pada dirinya, kasus tepi yang sering terlupa.
- Pada tes jalur kritis, durasi bilangan bulat milidetik membuat perbandingan persis; durasi pecahan akan memaksa toleransi dan melemahkan tes.

**P3.5 — v1.1, pengorbanan, rencana ukur, dan latihan Proyek 3.**

| Fitur v1.1 | Aturan | Invarian baru atau berubah | Bukti yang diharapkan |
| --- | --- | --- | --- |
| Timeout per tugas | `Future.timeout` melepas *penantian* tetapi tidak menghentikan kerja yang sedang berjalan; tugas yang lewat batas berstatus gagal dan slot dibebaskan | jaminan paralelisme hanya berlaku untuk tugas yang kooperatif: dokumentasikan, jangan dijanjikan lebih | waktu virtual: tugas melewati batas menjadi gagal dan turunannya dilewati |
| Pembatalan kooperatif | token yang diperiksa tugas; setelah dibatalkan tak ada tugas baru dimulai | `jalankan` selesai segera setelah tugas yang sedang berjalan selesai; sisanya dilewati | tes dengan token dibatalkan di tengah |
| Percobaan ulang | N kali dengan jeda; hanya kegagalan akhir yang menjalar | invarian 3 menjadi: paling banyak 1 + N kali | waktu virtual menghitung percobaan dan jeda |
| Fail-fast | satu kegagalan membatalkan semua tugas | invarian 6 diganti sepenuhnya | acuan status diganti pula |

Perhatikan baris pertama: ini jebakan klasik. `Future.timeout` membuat *kode yang menunggu* melanjutkan, bukan menghentikan pekerjaan di latar. Tugas yang macet tetap berjalan dan menahan sumber dayanya (soket, berkas), sehingga angka paralelisme di spesifikasi menjadi kosong. Itu sebabnya timeout dipasangkan dengan pembatalan kooperatif, dan ancaman *tugas macet* dicatat sebagai residual.

| Sumbu | Status yang diantisipasi | Keputusan | Bukti |
| --- | --- | --- | --- |
| Kebenaran | dipertahankan | tiga acuan independen; status sebagai mesin keadaan | test/graf\_test.dart, test/executor\_test.dart |
| Ketahanan | dipertahankan sebagian | kegagalan terisolasi; tugas macet hanya tertangani kooperatif | docs/ANCAMAN.md |
| Kecepatan | dikorbankan sebagian | satu isolate: tugas CPU berat tidak paralel; himpunan siap terurut (log n) demi determinisme | docs/BENCHMARK.md |
| Efisiensi | dipertahankan | memori O(V + E) | docs/BENCHMARK.md (RSS) |
| Keamanan | dipertahankan sebagian | batas simpul dan sisi; tugas adalah kode pemanggil, tak disandbox | docs/ANCAMAN.md |
| Keterawatan | dipertahankan | graf murni terpisah dari executor | tool/cek\_arsitektur.dart |

Rencana ukur (hipotesis tanpa angka): (1) waktu `urutTopologis` untuk graf 10 000 simpul dan 100 000 sisi, kira-kira O((V + E) log V); (2) overhead executor per tugas kosong (10 000 tugas tanpa kerja, paralel 64), konstan per tugas; (3) percepatan terhadap paralelisme 1 sampai 16 pada graf lebar sintetis, jenuh di sekitar lebar graf dan jalur kritis. Kandidat optimasi: **O1** id bilangan bulat (indeks) menggantikan `String` pada peta dan himpunan, **O2** antrean FIFO menggantikan himpunan terurut (menghapus pemilihan id terkecil; mengubah invarian 2 dan karenanya SPEC), **O3** pool isolate untuk tugas CPU. O2 dan O3 mengubah kontrak; hitung biayanya dengan jujur sebelum memutuskan.

- **L-P3-1.** Tambahkan timeout dan pembatalan kooperatif sesuai tabel. Tulis invarian baru di SPEC lebih dulu; uji dengan tugas kooperatif dan tugas yang sengaja mengabaikan token.
- **L-P3-2.** Tambahkan kebijakan fail-fast sebagai pilihan. Ganti acuan status di tes dan jelaskan mengapa acuan baru tetap independen dari implementasi.
- **L-P3-3.** Percobaan ulang dengan jeda eksponensial memakai waktu virtual. Pastikan total waktu pada tes dapat dihitung persis.
- **L-P3-4.** Simpan kemajuan agar eksekusi dapat dilanjutkan setelah crash, memakai teknik WAL dari 10.2. Apa yang terjadi pada tugas yang sedang berjalan saat crash? Tulis keputusanmu (ulang atau tandai tak pasti) dan konsekuensinya bagi invarian 3.
- **L-P3-5.** Jalankan tugas CPU berat di `Isolate.run` dan ukur percepatan terhadap jumlah inti. Catat bahwa batas 64 paralel kini bertemu batas inti fisik.

**P4.1 — Proyek 4, brankas rahasia CLI: status kesiapan.** Status: **belum siap**. Proyek ini menuntut materi yang belum ada (Fase Keamanan). Bukan berarti mustahil: sebagian besar *kerangka* dapat dikerjakan sekarang dengan aman, asalkan kamu **tak menebak kriptografi**. Pegangan utamanya: jangan merancang primitif atau protokol sendiri; pilih pustaka yang teraudit, pakai persis sesuai dokumentasinya, dan buktikan dengan vektor uji baku.

| Dapat dikerjakan sekarang (materi sudah ada) | Menunggu Fase Keamanan (jangan ditebak) |
| --- | --- |
| spesifikasi, model ancaman, batas, kode keluar | memilih dan menilai pustaka kriptografi (pemeliharaan, lisensi, dependensi native, riwayat kerentanan) |
| format berkas dan penguraiannya (murni, dapat di-fuzz) | menetapkan parameter KDF lewat pengukuran pada perangkat target |
| pembungkus rahasia yang menolak tercetak | vektor uji baku (KAT) dan tes negatif pada pustaka asli |
| port `Penyandi` beserta peniru untuk tes alur | penghapusan memori dan batasan pengumpul sampah |
| penulisan atomik berkas (teknik 10.2) | izin berkas sejak pembuatan; kunci; sandbox proses |
| kata sandi tanpa gema dan batas masukan | rantai pasok: kunci versi, audit, daftar bahan |

```markdown
# SPEC: brankas (penyimpan rahasia CLI)

## Masalah dan non-tujuan
- Masalah: menyimpan satu berkas rahasia yang terenkripsi dan terautentikasi dengan kata sandi; operasi: simpan, buka, ganti kata sandi.
- Non-tujuan: banyak pengguna, sinkronisasi, pemulihan kata sandi yang hilang (tak mungkin), perlindungan dari root atau malware pada mesin yang sama, perlindungan dari dump memori proses, kriptografi buatan sendiri.

## Invarian
1. Rahasia dan kata sandi tak pernah tertulis ke log, pesan galat, argumen proses, variabel lingkungan, atau berkas selain berkas brankas.
2. Berkas memuat header berformat tetap (versi, algoritma, parameter KDF, garam, nonce, panjang) yang SELURUHNYA diautentikasi sebagai data tambahan (AAD).
3. Setiap penyimpanan memakai garam dan nonce baru dari generator acak yang aman secara kriptografis.
4. Kegagalan membuka yang bergantung pada kata sandi atau isi (kata sandi salah, data berubah) menghasilkan satu hasil yang tak dapat dibedakan. Hanya kegagalan format yang tak bergantung pada kata sandi (bukan brankas, versi tak dikenal, terpotong) yang boleh dibedakan.
5. Parameter KDF yang dibaca dari berkas dibatasi; berkas dengan parameter di luar batas ditolak SEBELUM KDF dijalankan.
6. Penulisan berkas atomik (tulis sementara, flush, rename) dengan izin hanya-pemilik sejak berkas sementara dibuat; berkas lama tak rusak bila crash.
7. Kunci turunan dihapus sebaik mungkin setelah dipakai (upaya terbaik; batas pengumpul sampah dicatat sebagai risiko residual).
8. Parameter KDF tersimpan di berkas, sehingga dapat dinaikkan tanpa memecahkan berkas lama.

## Batas
| Hal | Batas | Alasan |
| --- | --- | --- |
| Isi | 1 MiB | memori dan waktu terkendali |
| Kata sandi | 1 sampai 1024 byte | mencegah masukan raksasa |
| Memori KDF dari berkas | 8 MiB sampai 1 GiB (angka contoh; ditetapkan di Fase Keamanan) | berkas jahat tak boleh memaksa memori tak terbatas |
| Iterasi KDF | 1 sampai 10 | idem waktu |
| Paralelisme KDF | 1 sampai 8 | idem |

## Kode keluar
| Kondisi | Kode |
| --- | --- |
| sukses | 0 |
| argumen salah | 64 |
| format berkas rusak | 65 |
| gagal I/O | 74 |
| tak dapat dibuka (kata sandi salah atau data berubah) | 77 |

## Kriteria penerimaan
| # | Diberikan | Ketika | Maka | Bukti | Kesiapan |
| --- | --- | --- | --- | --- | --- |
| 1 | isi dan kata sandi | simpan lalu buka | isi sama | test/brankas_test.dart | sekarang (dengan peniru) |
| 2 | berkas hasil simpan | satu byte di mana pun diubah | tak pernah terbuka | test/brankas_test.dart | sekarang; ulangi dengan pustaka asli |
| 3 | kata sandi salah, dan data berubah | buka | hasil sama persis | test/brankas_test.dart | sekarang |
| 4 | byte acak dan header dengan parameter ekstrem | uraiBerkas | tak melempar; parameter di luar batas ditolak | test/format_test.dart | sekarang |
| 5 | vektor uji baku pustaka | segel dan buka | cocok persis; tes negatif gagal sebagaimana mestinya | test/kat_test.dart | menunggu Fase Keamanan |
| 6 | perangkat target | turunkanKunci | waktu dalam anggaran tertulis | docs/BENCHMARK.md | menunggu |
| 7 | berkas hasil simpan | periksa izin | hanya pemilik, sejak pembuatan | test/izin_test.dart | menunggu (butuh keputusan cara membuat berkas dengan izin ketat) |
| 8 | rahasia penanda | jalankan CLI | penanda tak muncul di stdout, stderr, log, dan daftar proses | test/kebocoran_test.dart | sebagian (daftar proses menunggu) |
```

- Kolom **Kesiapan** adalah kejujuran yang dibahas di bagian B: baris yang belum dapat dibuktikan ditulis sebagai *menunggu*, bukan dihapus dan bukan dicentang. Rubrik 10.1 tetap tak bisa lulus penuh sebelum Fase Keamanan; yang kamu serahkan adalah proyek dengan celah yang tercatat dan terukur.
- Invarian 4 adalah pelajaran inti: bila pesan galat berbeda untuk kata sandi salah dan data berubah, penyerang memakai perbedaan itu sebagai *oracle*. Perbedaan untuk kegagalan format tak berbahaya karena tak bergantung pada kata sandi.
- Invarian 5 memperlakukan **parameter di dalam berkas sebagai masukan tak tepercaya**. Berkas yang menuntut KDF memakai puluhan gigabyte adalah serangan penolakan layanan yang murah bila batas tak ditegakkan sebelum KDF berjalan.

**P4.2 — model ancaman ringkas (`docs/ANCAMAN.md`).**

| Kategori | Ancaman | Mitigasi | Bukti | Risiko residual |
| --- | --- | --- | --- | --- |
| Information disclosure | pencuri berkas membaca isi | AEAD dengan kunci dari KDF yang mahal | KAT dan tes negatif (menunggu) | kata sandi lemah dapat ditebak secara luring |
| Tampering | berkas diubah (header atau ciphertext) | seluruh header sebagai AAD; satu hasil gagal | test/brankas\_test.dart | berkas lama yang sah dapat diputar balik (rollback) tanpa terdeteksi |
| Denial of service | berkas dengan parameter KDF raksasa | batas parameter sebelum KDF | test/format\_test.dart | batas atas masih memakai banyak memori |
| Information disclosure | rahasia di argumen proses atau riwayat shell | tak ada opsi kata sandi di argumen; masukan lewat prompt tanpa gema | test/kebocoran\_test.dart | masukan dari pipa dapat tercatat oleh pembuat pipa |
| Information disclosure | rahasia di log atau pesan galat | pembungkus yang tak dapat dicetak; galat tak memuat isi | review dan tes penanda | penambahan log baru oleh pengembang |
| Information disclosure | berkas sementara terbaca saat penulisan atomik | izin hanya-pemilik sejak pembuatan | menunggu (butuh FFI atau umask) | jendela singkat bila izin dibuat setelah berkas ada |
| Information disclosure | memori proses, swap, core dump | penghapusan upaya terbaik | - | pengumpul sampah dapat menyalin; diterima dan dicatat |
| Tampering (rantai pasok) | pustaka kriptografi terkontaminasi | versi dikunci, audit, daftar bahan | proses (menunggu) | kepercayaan pada pemelihara pustaka |

- **Rollback** (memutar balik ke versi lama yang sah) tak dilawan oleh AEAD dan tak punya penangkal murah tanpa penyimpan status luar; menyatakannya sebagai residual lebih jujur daripada diam.
- Ancaman memori adalah contoh batas bahasa: Dart tak menjamin lokasi atau jumlah salinan objek, jadi `hapus()` hanya upaya terbaik. Jangan menuliskan jaminan yang tak dapat ditegakkan.

**P4.3 — bagian yang dapat dikerjakan sekarang: pembungkus rahasia, format berkas, dan port `Penyandi`.** Tak satu baris pun di bawah ini mengimplementasikan primitif kriptografi; semuanya adalah *struktur di sekitar* primitif yang kelak diambil dari pustaka teraudit.

```dart
// lib/domain/rahasia.dart
import 'dart:typed_data';

/// Pembungkus byte rahasia: tak pernah tercetak, dan byte hanya tersedia di dalam [gunakan].
final class Rahasia {
  Rahasia(Uint8List byte) : _byte = byte;

  final Uint8List _byte;
  bool _dihapus = false;

  T gunakan<T>(T Function(Uint8List byte) isi) {
    if (_dihapus) throw StateError('rahasia sudah dihapus');
    return isi(_byte);
  }

  /// Upaya terbaik: menimpa byte dengan nol. TIDAK menjamin salinan yang mungkin dibuat pengumpul sampah.
  void hapus() {
    _byte.fillRange(0, _byte.length, 0);
    _dihapus = true;
  }

  @override
  String toString() => 'Rahasia(***)';
}
```

```dart
// lib/domain/format.dart
import 'dart:typed_data';

const List<int> _magic = [0x42, 0x52, 0x4B, 0x53]; // BRKS
const int versiSaatIni = 1;
const int panjangGaram = 16;
const int panjangTag = 16;
const int batasIsi = 1 << 20; // 1 MiB
// Batas untuk parameter yang dibaca dari BERKAS (tak tepercaya). Angka contoh; ditetapkan di Fase Keamanan.
const int memoriKiBMin = 8 * 1024;
const int memoriKiBMaks = 1024 * 1024;

enum IdAead {
  xchacha20Poly1305(1, 24),
  aes256Gcm(2, 12);

  const IdAead(this.kode, this.panjangNonce);
  final int kode;
  final int panjangNonce;

  static IdAead? dariKode(int kode) {
    for (final a in values) {
      if (a.kode == kode) return a;
    }
    return null;
  }
}

final class Header {
  const Header({
    required this.aead,
    required this.memoriKiB,
    required this.iterasi,
    required this.paralelisme,
    required this.garam,
    required this.nonce,
  });
  final IdAead aead;
  final int memoriKiB;
  final int iterasi;
  final int paralelisme;
  final Uint8List garam;
  final Uint8List nonce;
}

enum GalatFormat { terpotong, bukanBrankas, versiTakDikenal, aeadTakDikenal, parameterDiLuarBatas, panjangTakSesuai }

sealed class HasilFormat {
  const HasilFormat();
}

final class FormatValid extends HasilFormat {
  const FormatValid(this.header, this.aad, this.ciphertext);
  final Header header;
  final Uint8List aad; // seluruh byte sebelum ciphertext: diautentikasi AEAD
  final Uint8List ciphertext; // termasuk tag
}

final class FormatRusak extends HasilFormat {
  const FormatRusak(this.alasan);
  final GalatFormat alasan;
}

bool _parameterSah(int memoriKiB, int iterasi, int paralelisme) =>
    memoriKiB >= memoriKiBMin &&
    memoriKiB <= memoriKiBMaks &&
    iterasi >= 1 &&
    iterasi <= 10 &&
    paralelisme >= 1 &&
    paralelisme <= 8;

int _panjangHeader(IdAead a) => 4 + 1 + 1 + 4 + 4 + 1 + panjangGaram + a.panjangNonce + 4;

/// Header + bidang panjang ciphertext. Hasil ini adalah AAD.
Uint8List kodekanHeader(Header h, int panjangCiphertext) {
  if (h.garam.length != panjangGaram || h.nonce.length != h.aead.panjangNonce) {
    throw ArgumentError('panjang garam atau nonce salah');
  }
  if (!_parameterSah(h.memoriKiB, h.iterasi, h.paralelisme)) throw ArgumentError('parameter KDF di luar batas');
  final n = _panjangHeader(h.aead);
  final buf = Uint8List(n);
  final bd = ByteData.sublistView(buf);
  buf.setRange(0, 4, _magic);
  buf[4] = versiSaatIni;
  buf[5] = h.aead.kode;
  bd.setUint32(6, h.memoriKiB, Endian.little);
  bd.setUint32(10, h.iterasi, Endian.little);
  buf[14] = h.paralelisme;
  buf.setRange(15, 15 + panjangGaram, h.garam);
  buf.setRange(15 + panjangGaram, n - 4, h.nonce);
  bd.setUint32(n - 4, panjangCiphertext, Endian.little);
  return buf;
}

Uint8List kodekanBerkas(Header h, Uint8List ciphertext) =>
    Uint8List.fromList([...kodekanHeader(h, ciphertext.length), ...ciphertext]);

/// Murni dan total: tak pernah melempar untuk masukan apa pun. Setiap byte berkas jatuh ke
/// aad atau ciphertext, atau berkas ditolak; tak ada byte yang lolos dari autentikasi.
HasilFormat uraiBerkas(Uint8List data) {
  if (data.length < 15) return const FormatRusak(GalatFormat.terpotong);
  for (var i = 0; i < 4; i++) {
    if (data[i] != _magic[i]) return const FormatRusak(GalatFormat.bukanBrankas);
  }
  if (data[4] != versiSaatIni) return const FormatRusak(GalatFormat.versiTakDikenal);
  final aead = IdAead.dariKode(data[5]);
  if (aead == null) return const FormatRusak(GalatFormat.aeadTakDikenal);
  final n = _panjangHeader(aead);
  if (data.length < n) return const FormatRusak(GalatFormat.terpotong);

  final bd = ByteData.sublistView(data);
  final memori = bd.getUint32(6, Endian.little);
  final iterasi = bd.getUint32(10, Endian.little);
  final paralel = data[14];
  // Parameter dari berkas diperiksa SEBELUM apa pun yang mahal dijalankan (invarian 5).
  if (!_parameterSah(memori, iterasi, paralel)) return const FormatRusak(GalatFormat.parameterDiLuarBatas);

  final panjang = bd.getUint32(n - 4, Endian.little);
  if (panjang < panjangTag || panjang > batasIsi + panjangTag || data.length != n + panjang) {
    return const FormatRusak(GalatFormat.panjangTakSesuai);
  }
  return FormatValid(
    Header(
      aead: aead,
      memoriKiB: memori,
      iterasi: iterasi,
      paralelisme: paralel,
      garam: data.sublist(15, 15 + panjangGaram),
      nonce: data.sublist(15 + panjangGaram, n - 4),
    ),
    data.sublist(0, n),
    data.sublist(n),
  );
}
```

```dart
// lib/domain/penyandi.dart (port) dan lib/domain/brankas.dart (layanan)
import 'dart:typed_data';

import 'format.dart';
import 'rahasia.dart';

abstract interface class Penyandi {
  /// Menurunkan kunci dari kata sandi, garam, dan parameter KDF di [header].
  Future<Rahasia> turunkanKunci(Rahasia kataSandi, Header header);

  /// Hasil = ciphertext + tag. [aad] ikut diautentikasi.
  Future<Uint8List> segel(Rahasia kunci, Uint8List nonce, Uint8List teksTerang, Uint8List aad);

  /// null bila autentikasi GAGAL (kunci salah ATAU data berubah): pemanggil tak boleh dapat membedakan keduanya.
  Future<Uint8List?> buka(Rahasia kunci, Uint8List nonce, Uint8List ciphertext, Uint8List aad);
}

final class ParameterKdf {
  const ParameterKdf({required this.memoriKiB, required this.iterasi, required this.paralelisme});
  final int memoriKiB;
  final int iterasi;
  final int paralelisme;
}

enum SebabGagal { formatRusak, autentikasiGagal } // sengaja tak ada "kata sandi salah" tersendiri

sealed class HasilBuka {
  const HasilBuka();
}

final class Terbuka extends HasilBuka {
  const Terbuka(this.isi);
  final Rahasia isi;
}

final class TakDapatDibuka extends HasilBuka {
  const TakDapatDibuka(this.sebab);
  final SebabGagal sebab;
}

final class Brankas {
  /// [acak] menghasilkan n byte acak. Produksi: Random.secure(); tes: deret deterministik.
  Brankas(this._penyandi, this._acak);
  final Penyandi _penyandi;
  final Uint8List Function(int n) _acak;

  Future<Uint8List> simpan(Rahasia kataSandi, Rahasia isi, ParameterKdf p) async {
    const aead = IdAead.xchacha20Poly1305;
    final header = Header(
      aead: aead,
      memoriKiB: p.memoriKiB,
      iterasi: p.iterasi,
      paralelisme: p.paralelisme,
      garam: _acak(panjangGaram), // baru di setiap penyimpanan (invarian 3)
      nonce: _acak(aead.panjangNonce),
    );
    final kunci = await _penyandi.turunkanKunci(kataSandi, header);
    try {
      return await isi.gunakan((teks) async {
        if (teks.length > batasIsi) throw ArgumentError('isi melebihi $batasIsi byte');
        final aad = kodekanHeader(header, teks.length + panjangTag);
        final ciphertext = await _penyandi.segel(kunci, header.nonce, teks, aad);
        return kodekanBerkas(header, ciphertext);
      });
    } finally {
      kunci.hapus();
    }
  }

  Future<HasilBuka> buka(Rahasia kataSandi, Uint8List berkas) async {
    switch (uraiBerkas(berkas)) {
      case FormatRusak():
        return const TakDapatDibuka(SebabGagal.formatRusak);
      case FormatValid(:final header, :final aad, :final ciphertext):
        final kunci = await _penyandi.turunkanKunci(kataSandi, header);
        try {
          final isi = await _penyandi.buka(kunci, header.nonce, ciphertext, aad);
          return isi == null ? const TakDapatDibuka(SebabGagal.autentikasiGagal) : Terbuka(Rahasia(isi));
        } finally {
          kunci.hapus();
        }
    }
  }
}
```

- **`Rahasia` mengubah akses ceroboh menjadi akses eksplisit.** Karena `toString` tak membocorkan isi dan byte hanya tersedia lewat `gunakan`, kode seperti `print('kata sandi: $kataSandi')` mencetak `Rahasia(***)`, bukan rahasianya. `gunakan` tak dapat mencegah pemanggil menyalin byte keluar (menyimpan hasilnya); itu batas tipe yang dicatat, dan karenanya aturan review bahwa rahasia tak boleh keluar dari blok `gunakan` tetap perlu.
- **Keseluruhan berkas dicakup autentikasi.** `uraiBerkas` membagi berkas menjadi `aad` (awalan) dan `ciphertext` (sisa) tanpa celah dan menolak ekor berlebih; maka tak ada byte yang tak diautentikasi. Invarian ini diuji sebagai properti di P4.4 karena dialah yang membuat pengubahan satu byte pun terdeteksi.
- **Batas parameter di tepi format.** `parameterDiLuarBatas` ditolak sebelum `turunkanKunci` dipanggil. Pemeriksaan setelah KDF berjalan akan sia-sia: biayanya sudah dibayar.
- **Satu hasil gagal untuk dua sebab.** `Penyandi.buka` mengembalikan `null` untuk kata sandi salah maupun data berubah, dan `Brankas.buka` hanya memetakannya menjadi `autentikasiGagal`. Memisahkan keduanya akan menjadi *oracle*.
- `acak` disuntikkan: produksi memakai `Random.secure()`, tes memakai deret deterministik. Memakai `Random()` biasa untuk garam atau nonce adalah salah fatal; spesifikasi (invarian 3) menyebut *generator acak yang aman secara kriptografis*, dan satu tes kelak memastikan adaptor produksi tak memakai yang lain.
- Format memakai id algoritma di dalam berkas (`IdAead`) agar kelak dapat berganti algoritma tanpa memecahkan berkas lama; panjang nonce mengikuti algoritma. Angka 24 dan 12 byte adalah panjang nonce yang lazim untuk XChaCha20-Poly1305 dan AES-GCM, dan wajib diverifikasi terhadap spesifikasi pustaka yang dipilih di Fase Keamanan.

**P4.4 — tes dengan peniru (hanya untuk menguji alur) dan properti format.**

```dart
// test/peniru.dart
import 'dart:typed_data';

import 'package:brankas/domain/format.dart';
import 'package:brankas/domain/penyandi.dart';
import 'package:brankas/domain/rahasia.dart';

/// HANYA UNTUK MENGUJI ALUR. Sama sekali tidak aman dan tak waktu-konstan. Jangan pernah dipakai di bin/.
final class PenyandiPalsu implements Penyandi {
  Uint8List _tag(Rahasia kunci, Uint8List aad, Uint8List isi) {
    final t = Uint8List(panjangTag);
    var i = 0;
    void campur(Iterable<int> bytes) {
      for (final b in bytes) {
        t[i % panjangTag] = (t[i % panjangTag] * 31 + b + 7) & 0xFF;
        i++;
      }
    }

    kunci.gunakan(campur);
    campur(aad);
    campur(isi);
    return t;
  }

  @override
  Future<Rahasia> turunkanKunci(Rahasia kataSandi, Header header) async =>
      Rahasia(kataSandi.gunakan((b) => Uint8List.fromList([...b, ...header.garam])));

  @override
  Future<Uint8List> segel(Rahasia kunci, Uint8List nonce, Uint8List teksTerang, Uint8List aad) async =>
      Uint8List.fromList([...teksTerang, ..._tag(kunci, aad, teksTerang)]);

  @override
  Future<Uint8List?> buka(Rahasia kunci, Uint8List nonce, Uint8List ciphertext, Uint8List aad) async {
    if (ciphertext.length < panjangTag) return null;
    final isi = Uint8List.sublistView(ciphertext, 0, ciphertext.length - panjangTag);
    final tag = Uint8List.sublistView(ciphertext, ciphertext.length - panjangTag);
    final harapan = _tag(kunci, aad, isi);
    for (var i = 0; i < panjangTag; i++) {
      if (harapan[i] != tag[i]) return null;
    }
    return Uint8List.fromList(isi);
  }
}
```

```dart
// test/brankas_test.dart dan test/format_test.dart (digabung di sini)
import 'dart:convert';
import 'dart:math';
import 'dart:typed_data';

import 'package:brankas/domain/brankas.dart';
import 'package:brankas/domain/format.dart';
import 'package:brankas/domain/penyandi.dart';
import 'package:brankas/domain/rahasia.dart';
import 'package:test/test.dart';

import 'peniru.dart';
import 'properti.dart';

Uint8List _byteAcak(Random r, int n) => Uint8List.fromList([for (var i = 0; i < n; i++) r.nextInt(256)]);
Uint8List Function(int) _acakDeterministik(int seed) {
  final r = Random(seed);
  return (n) => _byteAcak(r, n);
}

Rahasia _r(String s) => Rahasia(Uint8List.fromList(utf8.encode(s)));
const _p = ParameterKdf(memoriKiB: 8192, iterasi: 1, paralelisme: 1);

SebabGagal? _sebab(HasilBuka h) => switch (h) {
      TakDapatDibuka(:final sebab) => sebab,
      Terbuka() => null,
    };

Header _headerAcak(Random r) {
  final aead = IdAead.values[r.nextInt(IdAead.values.length)];
  return Header(
    aead: aead,
    memoriKiB: memoriKiBMin + r.nextInt(memoriKiBMaks - memoriKiBMin + 1),
    iterasi: 1 + r.nextInt(10),
    paralelisme: 1 + r.nextInt(8),
    garam: _byteAcak(r, panjangGaram),
    nonce: _byteAcak(r, aead.panjangNonce),
  );
}

void main() {
  group('format', () {
    properti('kodekan lalu urai mengembalikan semua bidang; aad adalah header', (acak) {
      final h = _headerAcak(acak);
      final ct = _byteAcak(acak, panjangTag + acak.nextInt(200));
      switch (uraiBerkas(kodekanBerkas(h, ct))) {
        case FormatRusak(:final alasan):
          fail('gagal: $alasan');
        case FormatValid(:final header, :final aad, :final ciphertext):
          expect(header.aead, h.aead);
          expect(header.memoriKiB, h.memoriKiB);
          expect(header.iterasi, h.iterasi);
          expect(header.paralelisme, h.paralelisme);
          expect(header.garam, h.garam);
          expect(header.nonce, h.nonce);
          expect(ciphertext, ct);
          expect(aad, kodekanHeader(h, ct.length));
      }
    });

    properti('tak ada byte yang lolos dari autentikasi: aad + ciphertext = berkas, apa pun mutasinya', (acak) {
      final berkas = kodekanBerkas(_headerAcak(acak), _byteAcak(acak, panjangTag + acak.nextInt(100)));
      final rusak = Uint8List.fromList(berkas);
      for (var k = 1 + acak.nextInt(3); k > 0; k--) {
        rusak[acak.nextInt(rusak.length)] ^= 1 + acak.nextInt(255);
      }
      if (uraiBerkas(rusak) case FormatValid(:final aad, :final ciphertext)) {
        expect([...aad, ...ciphertext], rusak);
      }
    });

    properti('fuzz: byte acak tak pernah membuat uraiBerkas melempar', (acak) {
      uraiBerkas(_byteAcak(acak, acak.nextInt(200)));
    }, putaran: 20000);

    test('parameter KDF ekstrem ditolak sebelum yang lain', () {
      final berkas = kodekanBerkas(_headerAcak(Random(3)), _byteAcak(Random(4), 40));
      final rusak = Uint8List.fromList(berkas)..setRange(6, 10, const [0xFF, 0xFF, 0xFF, 0xFF]);
      expect(uraiBerkas(rusak), isA<FormatRusak>().having((f) => f.alasan, 'alasan', GalatFormat.parameterDiLuarBatas));
    });

    test('ekor berlebih ditolak', () {
      final berkas = kodekanBerkas(_headerAcak(Random(5)), _byteAcak(Random(6), 40));
      final lebih = Uint8List.fromList([...berkas, 0]);
      expect(uraiBerkas(lebih), isA<FormatRusak>().having((f) => f.alasan, 'alasan', GalatFormat.panjangTakSesuai));
    });
  });

  group('brankas (dengan peniru)', () {
    test('simpan lalu buka dengan kata sandi benar', () async {
      final b = Brankas(PenyandiPalsu(), _acakDeterministik(1));
      final berkas = await b.simpan(_r('kata-sandi'), _r('rahasia saya'), _p);
      switch (await b.buka(_r('kata-sandi'), berkas)) {
        case Terbuka(:final isi):
          expect(utf8.decode(isi.gunakan((x) => x)), 'rahasia saya');
        case TakDapatDibuka(:final sebab):
          fail('gagal membuka: $sebab');
      }
    });

    test('kata sandi salah dan data berubah menghasilkan sebab yang sama', () async {
      final b = Brankas(PenyandiPalsu(), _acakDeterministik(1));
      final berkas = await b.simpan(_r('kata-sandi'), _r('rahasia'), _p);
      final rusak = Uint8List.fromList(berkas);
      rusak[rusak.length - 1] ^= 1;
      expect(_sebab(await b.buka(_r('salah'), berkas)), SebabGagal.autentikasiGagal);
      expect(_sebab(await b.buka(_r('kata-sandi'), rusak)), SebabGagal.autentikasiGagal);
    });

    test('mengubah satu byte di posisi mana pun tak pernah membuka (eksaustif untuk berkas kecil)', () async {
      final b = Brankas(PenyandiPalsu(), _acakDeterministik(2));
      final berkas = await b.simpan(_r('kata-sandi'), _r('rahasia'), _p);
      for (var i = 0; i < berkas.length; i++) {
        for (final mask in const [0x01, 0x80]) {
          final rusak = Uint8List.fromList(berkas)..[i] ^= mask;
          expect(await b.buka(_r('kata-sandi'), rusak), isA<TakDapatDibuka>(), reason: 'posisi $i mask $mask');
        }
      }
    });

    test('garam dan nonce baru di setiap penyimpanan; deterministik bila acak disuntik sama', () async {
      final b = Brankas(PenyandiPalsu(), _acakDeterministik(9));
      final a1 = await b.simpan(_r('k'), _r('x'), _p);
      final a2 = await b.simpan(_r('k'), _r('x'), _p);
      expect(a1, isNot(a2)); // acak berjalan maju: garam dan nonce berbeda
      final b2 = Brankas(PenyandiPalsu(), _acakDeterministik(9));
      expect(await b2.simpan(_r('k'), _r('x'), _p), a1); // reproduksi persis dengan seed sama
    });

    test('rahasia tak tercetak dan dapat dihapus', () {
      final byte = Uint8List.fromList([1, 2, 3]);
      final r = Rahasia(byte);
      expect('$r', isNot(contains('1')));
      r.hapus();
      expect(byte, [0, 0, 0]);
      expect(() => r.gunakan((_) {}), throwsStateError);
    });
  });
}
```

- **Peniru bukan keamanan, melainkan perancah.** `PenyandiPalsu` hanya membuktikan alur: header ikut diautentikasi, kata sandi memengaruhi kunci, satu hasil gagal. Ia sengaja ditandai tak aman dan hidup di `test/`, sehingga tak dapat terbawa ke `bin/` tanpa kentara; tes arsitektur dapat menolak impor `peniru.dart` dari `lib/` atau `bin/`.
- **Eksaustif lebih kuat daripada acak bila ruangnya kecil.** Berkas hasil simpan hanya beberapa puluh byte, jadi seluruh posisi dengan dua topeng bit dapat diperiksa; tak ada celah probabilistik. Untuk pustaka asli, tes yang sama menjadi bukti bahwa header dan ciphertext sama-sama diautentikasi.
- Properti ke-2 pada grup format menyatakan sifat yang bukan milik AEAD melainkan milik *penguraian*: berkas yang lolos parse tak menyembunyikan byte di luar `aad` dan `ciphertext`.
- Dua tes terakhir pada grup format memakai `having(...)` untuk memeriksa alasan galat secara spesifik; tes yang hanya memeriksa `isA<FormatRusak>()` akan lulus bahkan bila alasannya salah.

**P4.5 — serah terima ke Fase Keamanan, rencana ukur, dan latihan Proyek 4.** Setelah Fase Keamanan tersedia, daftar ini adalah pekerjaan yang tersisa (semuanya *menggantikan tebakan dengan bukti*):

| Butir | Yang harus dilakukan | Bukti yang harus ada |
| --- | --- | --- |
| Pemilihan pustaka | nilai pemeliharaan, lisensi, dependensi native, riwayat kerentanan; kunci versi di `pubspec.lock` | ADR pemilihan pustaka, bukan sekadar nama paket |
| KDF | tetapkan parameter dengan **mengukur** pada perangkat target; simpan di header | angka dan alasan di BENCHMARK.md; tes batas parameter |
| AEAD | adaptor `Penyandi` ke pustaka; verifikasi panjang nonce dan tag terhadap dokumentasi | vektor uji baku (KAT) dari spesifikasi; tes negatif: tag, nonce, AAD, atau kata sandi diubah, semuanya gagal dengan hasil yang sama |
| Pembanding waktu konstan | verifikasi tag dilakukan di dalam pustaka; jangan membandingkan tag dengan `==` | tinjauan kode dan tes yang memastikan tak ada pembandingan tag manual |
| Acak | adaptor produksi memakai `Random.secure()`; tak ada `Random()` biasa | tes arsitektur yang melarang `Random()` di `lib/` dan `bin/` selain di tes |
| Izin berkas | buat berkas dengan izin hanya-pemilik **sejak pembuatan** | ADR perbandingan cara (`chmod` sesudah pembuatan memiliki jendela; FFI `open` dengan mode ketat atau pengaturan umask menutupnya); tes izin |
| Kebocoran | tak ada rahasia di argumen proses, lingkungan, log | tes proses anak dengan penanda unik; periksa daftar proses saat berjalan |
| Rantai pasok | kunci versi, audit, daftar bahan | keluaran `dart pub deps` dan bukti audit tercatat |

Rencana ukur: (1) waktu dan memori `uraiBerkas` untuk berkas 1 MiB (tanpa kriptografi), linear dan tanpa alokasi berlebih selain salinan `sublist`; (2) setelah ada pustaka, waktu `turunkanKunci` pada perangkat target sebagai fungsi parameter, hipotesis: kenaikan memori atau iterasi menaikkan waktu secara proporsional; (3) RSS puncak saat membuka berkas dengan parameter terbesar yang diizinkan, sebagai bukti batas atas masih dapat ditanggung. Kandidat optimasi pada bagian non-kripto: **O1** menghindari salinan `sublist` dengan `Uint8List.sublistView`, **O2** menulis berkas dalam satu alokasi (tanpa `fromList([...a, ...b])`). Kecepatan KDF **tidak dioptimasi**: ia sengaja lambat; mengoptimasinya adalah melemahkan keamanan.

- **L-P4-1.** Bangun CLI `bin/brankas.dart` (perintah simpan, buka, ganti): kata sandi dibaca dari terminal tanpa gema (`stdin.echoMode = false`, pulihkan di `finally` seperti P5.5), **tak ada opsi kata sandi di argumen**, isi dibatasi sampai 1 MiB saat dibaca, dan kode keluar sesuai SPEC.
- **L-P4-2.** Tulis atomik berkas brankas (sementara, flush, rename) dengan teknik 10.2. Putuskan cara mendapatkan izin hanya-pemilik sejak pembuatan; tulis ADR yang membandingkan `chmod` sesudah pembuatan dengan alternatif lain, termasuk jendela waktunya.
- **L-P4-3.** Tes kebocoran: jalankan CLI sebagai proses anak dengan penanda unik pada kata sandi dan isi, tangkap stdout dan stderr, dan pastikan penanda tak muncul. Pada Linux, periksa pula `/proc/<pid>/cmdline` saat proses berjalan dan jelaskan mengapa desainmu tak membutuhkannya.
- **L-P4-4.** Ganti kata sandi: buka lalu simpan ulang dengan garam dan nonce baru. Apa yang harus benar bila crash terjadi di tengah, dan bagaimana tulis atomik menjaganya?
- **L-P4-5 (setelah Fase Keamanan).** Ganti `PenyandiPalsu` dengan adaptor ke pustaka terpilih, jalankan ulang seluruh tes (termasuk eksaustif per byte), tambah KAT, ukur KDF di perangkat targetmu, dan tutup baris *menunggu* di SPEC satu per satu dengan bukti.

**C6 — membandingkan keempatnya dan memutuskan.** Proyek 2 (10.2) tetap rujukan yang paling lengkap; tabel ini membantu memilih satu dari empat lainnya, atau tetap pada Proyek 2.

| Proyek | Sumbu dominan | Kesiapan | Perkiraan jam | Cocok bila | Hasil untuk portofolio |
| --- | --- | --- | --- | --- | --- |
| 5. TUI Game of Life | kebenaran, efisiensi | siap | ±45 | ingin selesai cepat dan mendalami pengujian metamorfik dan pemulihan sumber daya | simulasi interaktif dengan bukti pola, oracle, dan pemulihan terminal |
| 1. Interpreter mini | kebenaran, keamanan masukan | sebagian (spike Modul 2.2) | ±70 | ingin menguasai parsing, rekursi, dan masukan tak tepercaya | interpreter dengan batas bertegak dan acuan diferensial |
| 3. Penjadwal graf | ketahanan, konkurensi | sebagian (spike Modul 2.3) | ±68 | ingin menguasai graf, asinkron, dan pengujian dengan waktu virtual | executor dengan tiga acuan independen |
| 4. Brankas rahasia CLI | keamanan | belum siap | belum dapat diperkirakan | setelah Fase Keamanan tersedia | kerangka dengan celah yang tercatat dan terukur |

Lima pertanyaan untuk memutuskan, ditulis di `KEPUTUSAN.md` bagian *Alasan memilih proyek*: (1) berapa jam yang benar-benar tersedia? (2) sumbu mana yang ingin kamu buktikan paling dalam? (3) apakah spike prasyaratnya sanggup kamu selesaikan dalam batas waktunya? (4) apa yang dapat kamu peragakan kepada orang lain? (5) sumbu mana yang akan kamu korbankan secara sadar, dan dengan angka apa? Aturannya: pilih **tepat satu**, kerjakan **v1 saja**, dan tulis alasan sebelum kode pertama. Proyek lain boleh dibaca sebagai pembanding, tetapi dikerjakan bersamaan hanya akan menyebar bukti menjadi tipis.

### D. Opsi Kode Lain untuk Logika yang Sama

| Proyek | Keputusan | Pilihan (dipilih) | Alternatif | Pertimbangan |
| --- | --- | --- | --- | --- |
| 5 | representasi papan | larik torus tak berubah | himpunan koordinat jarang; larik bit | himpunan: pola jarang dan tak terbatas, lambat pada papan padat; larik bit: cepat, tak terbaca |
| 5 | tepi papan | torus | tepi mati; ruang tak terbatas (jarang) | torus membuat tes translasi komuter; tepi mati memecahkan simetri itu |
| 5 | menggambar | bingkai penuh tiap tik | hanya sel yang berubah | diff mengurangi keluaran tetapi menambah keadaan dan rumit dites |
| 1 | parser | turun-rekursif berlapis | Pratt (precedence climbing); generator parser | Pratt menambah operator dengan satu baris tabel; berlapis lebih eksplisit |
| 1 | pelaporan galat | pengecualian internal, Hasil di tepi | Hasil di setiap fungsi | Hasil di mana-mana eksplisit tetapi verbose |
| 1 | evaluasi | tree-walking | kompilasi ke closure; bytecode | closure menghilangkan pembongkaran node; bytecode paling cepat dan paling rumit |
| 1 | lingkungan | peta disalin per let | daftar bertaut persisten; indeks de Bruijn | daftar bertaut menghindari salinan; indeks menghilangkan nama |
| 3 | urut topologis | Kahn | DFS tiga warna | DFS mendeteksi siklus secara alami tetapi rekursinya dapat dalam |
| 3 | executor | mesin keadaan dengan `.then` | `StreamQueue` atau pool pekerja; pool isolate | pool isolate untuk tugas CPU, dengan biaya salin pesan |
| 3 | kebijakan gagal | lanjutkan yang independen | fail-fast | pilihan produk; mengganti invarian 6 |
| 4 | pembungkus rahasia | kelas biasa | extension type | extension type tanpa biaya runtime, tetapi perilaku `toString` pada interpolasi harus diverifikasi dulu sebelum dijadikan pelindung |
| 4 | kriptografi | pustaka Dart teraudit di balik port | FFI ke pustaka C teraudit; proses eksternal | tiap pilihan mengubah rantai pasok dan batas kepercayaan; putuskan lewat ADR |

Beberapa alternatif dapat dituliskan ulang sebagai pengganti langsung. Karena tiap proyek punya oracle independen (P5.3, P1.4, P3.4), mengganti implementasi aman *selama seluruh tes tetap hijau*; itulah manfaat nyata oracle.

**Alternatif 1 (P5) — `langkah` tanpa modulo di dalam loop.** Pengganti langsung untuk `Papan.langkah` (kandidat optimasi O1). Seluruh tes P5.3 harus tetap hijau tanpa diubah.

```dart
Papan langkah() {
  final baru = Uint8List(_sel.length);
  for (var y = 0; y < tinggi; y++) {
    // tiga baris yang terlibat, dibungkus SEKALI per baris, bukan per tetangga
    final atas = ((y - 1 + tinggi) % tinggi) * lebar;
    final tengah = y * lebar;
    final bawah = ((y + 1) % tinggi) * lebar;
    for (var x = 0; x < lebar; x++) {
      final kiri = x == 0 ? lebar - 1 : x - 1;
      final kanan = x == lebar - 1 ? 0 : x + 1;
      final n = _sel[atas + kiri] + _sel[atas + x] + _sel[atas + kanan] +
          _sel[tengah + kiri] + _sel[tengah + kanan] +
          _sel[bawah + kiri] + _sel[bawah + x] + _sel[bawah + kanan];
      baru[tengah + x] = (n == 3 || (n == 2 && _sel[tengah + x] == 1)) ? 1 : 0;
    }
  }
  return Papan._(lebar, tinggi, baru);
}
```

- Modulo dihitung dua kali per baris (bukan sembilan kali per sel) dan tepi kolom ditangani dengan perbandingan. Hasil harus identik bit demi bit; bila tes oracle atau metamorfik merah, cari kesalahan pada kolom atau baris tepi dulu.
- Kecepatan tak boleh diklaim dari bacaan kode: ukur dengan rencana P5.6, lalu terima atau tolak O1 dengan kriteria 10.4.

**Alternatif 2 (P1) — parser Pratt untuk operator biner.** Pengganti `_tambah` dan `_kali`; `_ekspresi` memanggil `_binerMulai(1)` alih-alih `_tambah()`.

```dart
const _prioritas = {
  Jenis.plus: (1, Op.tambah),
  Jenis.minus: (1, Op.kurang),
  Jenis.bintang: (2, Op.kali),
  Jenis.garis: (2, Op.bagi),
  Jenis.persen: (2, Op.sisa),
};

// di dalam kelas _Parser
Ekspresi _binerMulai(int prioritasMin) {
  var kiri = _unary();
  while (true) {
    final info = _prioritas[_kini.jenis];
    if (info == null || info.$1 < prioritasMin) return kiri;
    final op = _maju();
    final kanan = _binerMulai(info.$1 + 1); // asosiatif kiri: sisi kanan harus lebih tinggi
    kiri = _periksa(Biner(op.posisi, info.$2, kiri, kanan));
  }
}
```

- Menambah operator kini cukup satu baris di `_prioritas`; operator asosiatif-kanan (misalnya pangkat) cukup memakai `info.$1` alih-alih `info.$1 + 1` untuknya. Itulah daya tarik Pratt.
- Kedalaman rekursi `_binerMulai` dibatasi oleh jumlah tingkat prioritas (di sini 2), bukan oleh panjang rantai, karena prioritas minimum selalu naik pada panggilan rekursif. Itu sebabnya ia tak perlu penghitung `_masuk`. Bila kelak ada operator asosiatif-kanan, argumen ini tak lagi berlaku dan penghitung harus dipasang.
- Seluruh tes P1.4, terutama properti round-trip dan diferensial, harus tetap hijau.

**Alternatif 3 (P3) — urut topologis dengan DFS tiga warna.** Menghasilkan urutan sah (bukan yang leksikografis terkecil) dan menemukan siklus lewat jejak penelusuran.

```dart
HasilUrut urutDfs(Graf g) {
  final warna = <String, int>{}; // 0 (tak ada) putih, 1 abu: sedang ditelusuri, 2 hitam: selesai
  final urutan = <String>[];
  final jalur = <String>[];
  List<String>? siklus;

  void kunjungi(String s) {
    warna[s] = 1;
    jalur.add(s);
    for (final p in g.prasyarat(s).toList()..sort()) {
      final w = warna[p] ?? 0;
      if (w == 1) {
        siklus = jalur.sublist(jalur.indexOf(p)); // kembali ke simpul yang sedang ditelusuri
        return;
      }
      if (w == 0) {
        kunjungi(p);
        if (siklus != null) return;
      }
    }
    jalur.removeLast();
    warna[s] = 2;
    urutan.add(s); // pasca-urutan: semua prasyarat sudah lebih dulu masuk
  }

  for (final s in g.simpul) {
    if ((warna[s] ?? 0) == 0) kunjungi(s);
    if (siklus != null) break;
  }
  final c = siklus;
  return c != null ? Berputar(c) : Berurut(urutan);
}
```

- Urutan ini sah tetapi **bukan** yang terkecil secara leksikografis, jadi invarian 2 dan tes brute force (kriteria 3) tidak berlaku untuknya; tes yang berlaku adalah tes sisi dan simpul tunggal. Ini contoh bahwa mengganti algoritma sering berarti mengubah kontrak.
- Rekursinya sedalam jalur terpanjang, hingga 10 000 pada batas simpul. Itu bukti mengapa Kahn dipilih: iteratif, tak punya risiko tumpukan, dan deterministik. Bila memakai DFS, tulis versi dengan tumpukan eksplisit.
- Jejak penelusuran di sini mengikuti prasyarat, sehingga siklus yang dilaporkan tetap berarti *setiap elemen bergantung pada elemen berikutnya*, sama dengan versi Kahn.

### E. Terminologi Esensial

- **Proyek 5.** **Game of Life** — automaton sel dengan aturan B3/S23 (lahir pada 3 tetangga, bertahan pada 2 atau 3). **Torus** — papan yang tepinya menyambung. **Pola mati (still life)**, **osilator**, **glider** — pola yang diam, berulang, atau bergeser. **Relasi metamorfik** — sifat yang menghubungkan beberapa masukan tanpa perlu tahu jawaban pastinya. **Mode mentah (raw mode)** — terminal tanpa gema dan tanpa buffering baris. **Urutan escape ANSI** — deretan byte yang mengendalikan kursor, warna, dan layar. **Layar alternatif** — layar terpisah yang dikembalikan saat keluar.
- **Proyek 1.** **Lexer**, **parser**, **AST** — pemindai token, pengurai tata bahasa, dan pohon sintaks. **EBNF** — notasi tata bahasa. **Asosiatif kiri** — `a - b - c` dibaca `(a - b) - c`. **Tree-walking** — evaluasi dengan menelusuri pohon. **Bahan bakar (fuel)** — penghitung langkah yang membatasi waktu evaluasi. **Uji diferensial** — membandingkan dua implementasi independen pada masukan yang sama. **Aritmetika dicek** — overflow menjadi galat, bukan pembungkusan.
- **Proyek 3.** **DAG** — graf berarah tanpa siklus. **Urut topologis** — urutan simpul yang menghormati semua sisi. **Algoritma Kahn** — urut topologis dengan menarik simpul tanpa prasyarat tersisa. **Jalur kritis** — jalur terpanjang (berbobot waktu) yang menentukan total waktu minimum. **Makespan** — total waktu penyelesaian. **Pembatalan kooperatif** — pembatalan yang bergantung pada tugas yang memeriksa token.
- **Proyek 4.** **KDF** — fungsi penurun kunci dari kata sandi, sengaja mahal. **AEAD** — enkripsi terautentikasi dengan data tambahan. **AAD** — data tambahan yang diautentikasi tetapi tak dienkripsi. **Nonce** dan **garam** — nilai sekali pakai dan nilai acak per penyimpanan. **KAT** — vektor uji jawaban-diketahui dari spesifikasi. **CSPRNG** — generator acak yang aman secara kriptografis. **Waktu konstan** — perbandingan yang waktunya tak bergantung pada isi. **Oracle (serangan)** — perbedaan perilaku yang membocorkan informasi. **Rollback** — memutar balik ke versi lama yang sah.

### F. Visualisasi (ASCII)

```text
Proyek 5: arsitektur (domain murni, tepi tipis)

 bin/hidup.dart (akar komposisi: menyatukan tiga sumber kejadian menjadi satu aliran Perintah)
   ├─ stdin (byte) ───► petaTombol ──┐
   ├─ Timer.periodic ─ tik ──────────┼─► terapkan(sesi, perintah) ─► Sesi baru   (murni, tanpa I/O)
   └─ SIGINT / SIGTERM ─ keluar ─────┘                                  │
                                                                        ▼
                                           gambar(sesi) ─► String ─► TerminalMentah.tulis

 lib/domain: Papan, langkah, Sesi, terapkan, petaTombol, gambar   (dites tanpa terminal)
 lib/infra : TerminalMentah (masuk, pulihkan idempoten)
```

```text
Proyek 1: jalur data dan titik penegakan batas

 teks ─► panjang <= 10 000? ─ tidak ─► Gagal(GalatBatas)
           │ ya
           ▼
        pindai ─► token ─► parse ─────────────► AST
                    │       rekursi <= 200       │
                    │       pohon   <= 1 000     ▼
                    ▼                        evaluasi (langkah <= 100 000, aritmetika dicek)
          Berhenti(Galat...)                     │
                    │                            ├─ Berhenti(GalatRuntime atau GalatBatas)
                    ▼                            ▼
            Gagal(Galat...)                  Sukses(int)  atau  Gagal(Galat...)
```

```text
Proyek 3: DAG dan jadwal pada waktu virtual (paralel 2)

 a(3) ──► b(2) ──┐
  └─────► c(4) ──┴──► d(1)

 waktu (ms)   0  1  2  3  4  5  6  7   (selesai di 8)
 slot 1       a  a  a  b  b  .  .  d
 slot 2       .  .  .  c  c  c  c  .

 b dan c mulai di 3 (setelah a); c selesai di 7; d mulai di 7 dan selesai di 8
 total 8 ms = jalur kritis a ─► c ─► d (3 + 4 + 1)
```

```text
Proyek 4: format berkas dan alur buka

 offset  0     4  5     6       10       14    15     31      31+m (= H-4)   H
 isi     BRKS  v  aead  memKiB  iterasi  par   garam  nonce(m)  panjang       ciphertext + tag(16)
         H = 35 + m = panjang header; m = panjang nonce menurut algoritma (24 atau 12)
 └──── header + bidang panjang = AAD (diautentikasi) ─────────────────┘└─ diautentikasi oleh AEAD ─┘

 buka(kataSandi, berkas)
   uraiBerkas ─ rusak ─► TakDapatDibuka(formatRusak)        (tak bergantung kata sandi)
      │ valid: parameter dalam batas, panjang pas
      ▼
   turunkanKunci (mahal) ─► AEAD.buka(aad = header)
      │ gagal: kata sandi salah ATAU data berubah ─► TakDapatDibuka(autentikasiGagal)   [satu hasil]
      ▼ berhasil
   Terbuka(Rahasia)           kunci.hapus() dijalankan di finally
```

### G. Hubungan dengan Modul Lain

- **Memakai:** seluruh 10.1 (kerangka dokumen, rubrik, jurnal galat) dan 10.2 (proyek rujukan: spesifikasi terisi, pembagian domain dan infrastruktur, tes crash, `justfile`). Per proyek: Fase 5 (galat sebagai tipe), 6 (pengukuran), 7 (asinkron dan waktu virtual untuk Proyek 3, aliran untuk Proyek 5), 8 (properti, oracle, fuzz, uji diferensial), 9 (port dan adaptor, ADR).
- **Spike pada materi yang belum dipastikan:** Modul 2.2 (rekursi dan parser) untuk Proyek 1; Modul 2.3 (graf dan urut topologis) untuk Proyek 3; Fase Keamanan (belum dibuat) untuk Proyek 4.
- **Prasyarat bagi:** 10.4 (harness benchmark untuk proyek yang kamu pilih memakai rencana ukur dan kandidat O1 sampai O3 dari modul ini) dan 10.5 (evaluasi diri menilai proyekmu dengan rubrik yang sama).
- **Dikembangkan di:** Fase Keamanan, yang menutup baris *menunggu* pada Proyek 4 dan memperdalam bagian keamanan Proyek 1 (misalnya sandbox proses).

### H. Tips & Praktik Terbaik

- Pilih **satu** proyek dan kerjakan **v1** sampai bukti lengkap; v2 dan latihan adalah perluasan setelahnya, bukan syarat.
- Urutan kerja tetap: spesifikasi, tes yang merah, kode, lalu pengukuran. Menulis kode dulu membuat spesifikasi menjadi pembenaran, bukan rancangan.
- Spike dibatasi waktu dan dicatat: berapa jam yang benar-benar terpakai, apa yang ternyata sulit. Hasilnya menggantikan perkiraan jam di modul ini.
- Setiap proyek punya **oracle independen** (himpunan koordinat, BigInt, brute force dan DP, peniru dengan eksaustif). Bila tes lulus hanya karena ia memakai kode yang sama dengan yang diuji, ia bukan bukti.
- Setiap batas di SPEC punya satu tes yang menegakkannya (4000 kurung, 10 001 karakter, parameter KDF ekstrem). Batas tanpa tes adalah niat.
- Kode contoh di modul ini sudah dijalankan oleh penyusun (kecuali adaptor terminal interaktif dan registri skenario), tetapi lingkunganmu berbeda: salin, jalankan `dart analyze` dan `dart test`, dan catat setiap kegagalan kompilasi atau tes sebagai baris jurnal galat. Itu bagian dari pekerjaan, bukan gangguan.
- Jangan mengejar rubrik dengan centang kosong. Baris yang belum terbukti ditulis *menunggu* dengan alasan; itu justru yang diharapkan pada Proyek 4.
- Pada Proyek 4, jangan menulis atau memodifikasi primitif kriptografi, dan jangan memakai peniru di luar `test/`.

### I. Potensi Kesalahan Umum & Solusi

| Kesalahan | Gejala | Solusi |
| --- | --- | --- |
| Parser rekursif tanpa batas kedalaman | `StackOverflowError` pada masukan jahat | penghitung kedalaman di setiap jalur rekursi tak terbatas; tes dengan ribuan kurung |
| Menangkap `StackOverflowError` sebagai strategi | keadaan program tak terjamin; perilaku dapat berbeda pada AOT | tetapkan batas sebelum rekursi; jangan mengandalkan penangkapan |
| Overflow 64-bit senyap | hasil terbungkus yang salah tanpa galat | aritmetika dicek; acuan BigInt di tes diferensial |
| Acuan yang hanya menilai hasil akhir | tes diferensial gagal pada kasus yang sebenarnya benar | nyatakan semantik overflow di SPEC; acuan memeriksa setiap hasil antara |
| Terminal tertinggal dalam mode mentah | gema mati setelah program crash | `finally` dan penangan sinyal; pemulihan manual `reset` atau `stty sane` |
| Urutan mematikan atau menyalakan echo dan mode baris terbalik | galat atau perilaku aneh (terutama di Windows) | matikan echo lebih dulu, pulihkan mode baris lebih dulu |
| Mengira timeout menghentikan tugas | sumber daya bocor di latar; batas paralel palsu | pembatalan kooperatif; catat sebagai residual |
| Executor tanpa argumen penyelesaian | menggantung pada graf kosong atau semua tugas gagal | invarian 7 dan tes graf kosong dan semua gagal |
| Urutan mulai bergantung pada urutan sisip peta | tes rapuh dan tak dapat diulang | aturan pemilihan eksplisit (id terkecil) dan tes urutan sisip diacak |
| Pembangkit acak memasukkan bias ke acuan | oracle lulus karena pembangkit dan implementasi sepakat | acuan tak boleh memakai kode atau struktur yang sama dengan yang diuji |
| Rahasia tercetak atau masuk log | kebocoran lewat pesan galat | pembungkus yang tak dapat dicetak; tes penanda unik |
| Pesan berbeda untuk kata sandi salah dan data berubah | *oracle* bagi penyerang | satu hasil gagal untuk keduanya |
| Mempercayai parameter di dalam berkas | penolakan layanan lewat parameter KDF raksasa | batas diperiksa sebelum KDF berjalan |
| Menulis atau mengubah kriptografi sendiri | kerapuhan yang tak terlihat oleh tes biasa | pustaka teraudit dan vektor uji baku |
| Peniru kriptografi terbawa ke produksi | berkas terlihat terenkripsi tetapi tidak aman | simpan di `test/` dan tolak impornya dari `lib/` dan `bin/` lewat tes arsitektur |
| Menyatakan proyek *aman* di README tanpa bukti | klaim yang tak dapat dipertanggungjawabkan | tabel kesiapan dan kolom bukti yang jujur |

### J. Sumber Referensi

- Dart, **✔** `Future.timeout` (menghentikan penantian; future sumber dapat selesai kemudian): https://api.dart.dev/dart-async/Future/timeout.html
- Dart, **✔** sumber SDK `Stdin` (`lineMode`, `echoMode`, batasan di Windows; versi 2.18, periksa perilaku pada versi terkini): https://dart.googlesource.com/sdk.git/+/refs/tags/2.18.0-218.0.dev/sdk/lib/io/stdio.dart
- Dart: `RandomAccessFile` dan `File.open` (lihat daftar rujukan 10.2).
- Paket: `fake_async`: https://pub.dev/packages/fake\_async
- Proyek 5: Conway's Game of Life: https://en.wikipedia.org/wiki/Conway%27s\_Game\_of\_Life · ANSI escape code: https://en.wikipedia.org/wiki/ANSI\_escape\_code
- Proyek 1: Robert Nystrom, *Crafting Interpreters*: https://craftinginterpreters.com
- Proyek 3: Topological sorting (algoritma Kahn dan DFS): https://en.wikipedia.org/wiki/Topological\_sorting
- Proyek 4: Argon2, RFC 9106: https://www.rfc-editor.org/rfc/rfc9106 · ChaCha20-Poly1305, RFC 8439: https://www.rfc-editor.org/rfc/rfc8439 · OWASP, *Password Storage Cheat Sheet*: https://cheatsheetseries.owasp.org/cheatsheets/Password\_Storage\_Cheat\_Sheet.html
- Kode keluar: `sysexits`: https://man.freebsd.org/cgi/man.cgi?query=sysexits
- Ditandai **✔** hanya halaman yang terbuka di sesi penyusunan (25 November 2026). Tautan lain diambil dari ingatan dan belum diverifikasi; angka dan nama algoritma di Proyek 4 (panjang nonce, rentang parameter KDF) adalah contoh format dan wajib dicocokkan dengan spesifikasi dan dokumentasi pustaka yang kamu pilih.

**Kriteria selesai Modul 10.3.** Kamu selesai bila:

1. kamu memilih **tepat satu** proyek dan menulis alasannya di `KEPUTUSAN.md` dengan menjawab lima pertanyaan di C6;
2. untuk proyek berstatus *sebagian*, spike selesai dan jam yang benar-benar terpakai tercatat di jurnal;
3. `SPEC.md` awal proyekmu ditulis dengan tabel kriteria penerimaan yang setiap barisnya menunjuk berkas tes, dan baris yang menunggu ditandai terang-terangan;
4. domain murni proyekmu dan tes oracle atau properti utamanya sudah hijau lewat `just cek`;
5. perkiraan jam di modul ini kamu ganti dengan jam nyata, dan satu paragraf menjelaskan selisihnya;
6. bila kamu memilih Proyek 4, semua baris *menunggu* tercatat dan tak ada kode kriptografi buatan sendiri di repositori.

---

## 10.4 Mengukur dan Melaporkan: Harness Benchmark AOT dan Keputusan Optimasi (TAMBAHAN)

*Motivasi: optimasi tanpa pengukuran adalah tebakan, dan pengukuran tanpa kriteria keputusan adalah dekorasi. Modul ini membuat keduanya menjadi satu prosedur yang dapat diulang.*

> **Mengapa ditambahkan.** Rubrik 10.1 menuntut `docs/BENCHMARK.md` berisi median, p95, RSS, dan sekurang-kurangnya satu optimasi **Diterima** dan satu **Ditolak** dengan kriteria yang tertulis. Audit menambahkan syarat bahwa kriteria itu memuat ambang efek, stabilitas antar-ulangan, dan biaya keterawatan, dan bahwa ia ditulis **sebelum** mengukur. 10.2 dan 10.3 sudah memberi rencana ukur dan kandidat optimasi (O1 sampai O3) untuk tiap proyek; modul ini memberi alat dan aturan untuk menjalankannya.

> **Status verifikasi kode.** Berbeda dengan modul sebelumnya, kode pengukuran di sini **sudah dikompilasi dan dijalankan** oleh penyusun: Dart 3.14.1 (build conda-forge) pada Linux x64, dengan `dart analyze` bersih di bawah tiga mode strict, harness dikompilasi AOT dan dijalankan pada `KvStore` dari 10.2 serta pada keempat proyek di 10.3, dan 25 tes lulus. Catatan jujur: tes dijalankan dengan *shim* kecil pengganti `package:test` karena `pub.dev` tak dapat dijangkau dari lingkungan penyusun (API yang dipakai standar: `test`, `group`, `expect`, `expectLater`, `isA`, `throwsA`, `closeTo`, `contains`). Angka dari lingkungan penyusun hanya dimuat sebagai contoh kerja berlabel di M9; yang berlaku adalah angka mesinmu.

**Struktur pembelajaran (mini daftar isi):** (1) pertanyaan dan hipotesis lebih dulu · (2) protokol dan konfigurasi · (3) statistik: min, median, p95, sebaran · (4) memori puncak dan isolasi proses · (5) harness: skenario, proses anak, keluaran JSON · (6) kriteria keputusan tertulis dan fungsi `putuskan` · (7) membandingkan, uji A/A, dan melaporkan di `BENCHMARK.md` · (8) menerapkan pada empat proyek.

**Isi modul:** A Deskripsi · B Konsep & filosofi · C Sintaks & contoh · D Opsi lain · E Terminologi · F Diagram · G Hubungan modul · H Tips · I Kesalahan umum · J Referensi

### A. Deskripsi Konkret & Peran dalam Kurikulum

Modul ini mengubah pengukuran dari kegiatan sekali jalan menjadi **prosedur eksperimen**: tulis pertanyaan dan hipotesis, tulis kriteria keputusan, ukur pada AOT dengan banyak proses, bandingkan versi lama dan baru, lalu laporkan keputusan beserta alasannya, termasuk keputusan *tidak tahu*. Kamu mendapat: pustaka statistik dan keputusan yang murni dan dites, harness yang menjalankan tiap skenario di proses terpisah, alat pembanding, uji A/A untuk mengukur kebisingan mesinmu, dan templat `BENCHMARK.md`. Perannya: sumbu *kecepatan* dan *efisiensi* di `KEPUTUSAN.md` hanya sah bila ada bukti di sini.

### B. Konsep Kunci & Filosofi Mendalam

- **Ukur untuk memutuskan, bukan untuk menghias.** Setiap pengukuran menjawab satu pertanyaan keputusan (*apakah O1 layak dipertahankan?*). Pertanyaan, hipotesis, dan kriteria ditulis dan di-*commit* sebelum angka pertama dilihat; kalau kriteria boleh diubah setelah melihat hasil, kamu sedang memilih angka, bukan mengukur.
- **AOT, bukan JIT.** `dart run` memanaskan kode secara dinamis sehingga hasilnya bercampur dengan perilaku kompilasi; `dart compile exe` menghasilkan kode native yang dipakai produksi. Catat mode di konfigurasi. Paket `benchmark_harness` mengakui hal yang sama dan menyediakan mode AOT, tetapi ia melaporkan satu rata-rata per skenario sehingga tak cukup untuk median, p95, dan sebaran (lihat bagian D).
- **Satu angka tak cukup.** *Minimum* mendekati batas bawah tanpa gangguan (optimistis). *Median* adalah nilai tipikal dan tahan pencilan. *p95* adalah ekor: pengalaman terburuk yang masih wajar (pada `put` durabel, ekornya adalah `fsync` yang lambat). *Rerata* sensitif pencilan sehingga hanya pelengkap. *Koefisien variasi* (simpangan baku dibagi rerata) mengukur seberapa bising pengukuran itu sendiri.
- **Sumber kebisingan** yang harus dikendalikan atau dicatat: frekuensi CPU yang naik-turun, proses lain, suhu, pengumpul sampah, cache berkas milik OS, urutan skenario, dan jenis penyimpanan. Penawar umum: banyak proses terpisah, **median antar-proses**, mesin yang tenang, dan konfigurasi yang tercatat lengkap.
- **Penyimpanan yang diukur harus yang dimaksud.** `Directory.systemTemp` di banyak distribusi Linux berada di `tmpfs` (memori): `flush` di sana nyaris gratis, sehingga skenario durabel tampak cepat secara menyesatkan. Pakai direktori di disk sungguhan (opsi `--kerja`) dan catat jenis dan sistem berkasnya.
- **Pemanasan dan pencegahan optimasi kompilator.** Sampel awal dibuang. Hasil operasi dikonsumsi ke penampung (`sink`) agar kompilator tak membuang komputasi yang hasilnya tak dipakai. Operasi yang sangat cepat dibatch (`operasiPerSampel`) supaya satu sampel jauh lebih lama daripada resolusi pewaktu; harness memberi peringatan bila sampel median di bawah 100 mikrodetik.
- **Biaya kerangka.** Skenario `kosong` mengukur harga memanggil dan menunggu operasi tanpa isi; laporkan di samping hasil lain agar pembaca tahu lantai pengukuran.
- **Memori puncak: `ProcessInfo.maxRss` adalah titik tertinggi sepanjang umur proses**, tak pernah turun. Konsekuensinya: (a) satu skenario per proses, (b) fase persiapan data harus berjalan di proses lain agar puncaknya tak mencemari, dan (c) laporkan RSS puncak *dan* kenaikannya di atas RSS awal proses. RSS juga bukan ukuran heap Dart: ia mencakup runtime, kode, dan pemetaan memori.
- **Kriteria keputusan memuat empat hal**, dan semuanya tertulis lebih dulu: **ambang efek** (perbaikan minimum pada median antar-proses), **stabilitas** (koefisien variasi antar-proses maksimum; kebisingan di atas batas hanya boleh diabaikan bila efek terpisah dan jauh melampaui kebisingan), **biaya keterawatan** (skor 0 sampai 5, di bagian C), dan **metrik penjaga** (sumbu lain yang tak boleh memburuk, misalnya memori saat mengejar waktu). Ditambah satu syarat mutlak: seluruh tes tetap hijau.
- **Tiga keputusan, bukan dua.** *Diterima*, *Ditolak*, dan *TakTentu*. Bila data terlalu bising atau terlalu sedikit, jawabannya mengukur ulang, bukan memilih yang kamu sukai. Menyembunyikan *TakTentu* adalah cara paling umum menipu diri sendiri.
- **Uji A/A.** Bandingkan build yang sama dengan dirinya sendiri. Bila hasilnya Diterima, alat atau mesinmu menghasilkan perbedaan palsu; bila hasilnya TakTentu, mesinmu terlalu bising untuk ambang yang kamu tetapkan. Uji ini mengukur *kebisingan dasar* dan menentukan ambang yang jujur.
- **Jangan memilih pemenang dari banyak kandidat tanpa mencatat semuanya.** Menguji sepuluh optimasi dan melaporkan hanya yang tampak menang adalah *p-hacking*. Laporkan setiap kandidat yang diuji, termasuk yang Ditolak; itulah isi bagian *Optimasi: diterima dan ditolak* di `KEPUTUSAN.md`.
- **Dampak desain.** Tanpa kriteria tertulis: keputusan mengikuti selera. Tanpa isolasi proses: RSS dan efek urutan mencemari angka. Tanpa A/A: kebisingan terbaca sebagai perbaikan. Tanpa penjaga: kecepatan dibeli dengan memori tanpa disadari.

### C. Sintaks Dasar & Contoh Inti Implementasi

Semua contoh memakai tata letak 10.1: bagian murni dan dites di `lib/ukur/`, perkakas yang berinteraksi dengan sistem di `tool/`. Kode di bagian ini sudah dijalankan (lihat catatan verifikasi di awal modul); registri skenario untuk kelima proyek juga sudah dikompilasi dan dijalankan (pada KvStore sungguhan untuk Proyek 2).

**M1 — protokol pengukuran (tulis sebelum menjalankan apa pun).** Tempatkan di `docs/BENCHMARK.md` bagian *Protokol*, dan *commit* sebelum hasil pertama.

```markdown
## Protokol
1. Mode: AOT (dart compile exe). Hasil dari dart run tidak dipakai.
2. Satu skenario per proses; persiapan data di proses terpisah; setiap proses memulai dari salinan data yang sama.
3. Per skenario: 7 proses, 30 sampel per proses, 5 sampel pemanasan dibuang. Operasi cepat dibatch hingga satu sampel paling sedikit 100 mikrodetik.
4. Direktori kerja berada di disk sungguhan (bukan tmpfs); jenis dan sistem berkasnya dicatat.
5. Mesin dalam keadaan tenang: tanpa pekerjaan berat lain, daya tersambung, frekuensi CPU tak diubah selama sesi.
6. Uji A/A dijalankan lebih dulu; bila A/A menghasilkan Diterima, pengukuran dihentikan dan alat diperiksa.
7. Metrik utama per keputusan ditetapkan di bawah; metrik lain menjadi penjaga.

## Kriteria keputusan (ditetapkan sebelum mengukur; tak boleh diubah setelah melihat hasil)
| Kriteria | Nilai | Alasan |
| --- | --- | --- |
| Ambang efek | perbaikan median antar-proses paling sedikit 10% | lebih kecil dari ini sulit dibedakan dari kebisingan pada mesin ini (diperiksa dengan A/A) |
| Stabilitas | koefisien variasi antar-proses paling banyak 5% | di atas ini keputusan ditunda (TakTentu), kecuali efek terpisah dan paling sedikit 5 kali lebih besar daripada kebisingan |
| Rentang | rentang median antar-proses versi baru tak boleh tumpang tindih dengan versi lama | efek harus terpisah, bukan hanya median yang bergeser |
| Penjaga | metrik lain tak boleh memburuk lebih dari 5% | kecepatan tak boleh dibeli dengan memori tanpa disadari |
| Biaya keterawatan | skor paling banyak 2 dari 5 | perbaikan kecil tak sepadan dengan kode yang jauh lebih rumit |
| Tes | seluruh tes hijau (just cek) | kebenaran tak boleh dikorbankan |
```

- Angka di tabel adalah **contoh titik awal**, bukan standar. Tetapkan angkamu sendiri setelah uji A/A di mesinmu, tulis alasannya, lalu bekukan. Kolom *Alasan* wajib diisi: ambang tanpa alasan tak dapat diperiksa.
- *Rentang tak tumpang tindih* adalah syarat sederhana dan konservatif yang tak mengandaikan distribusi tertentu: bila median-median antar-proses versi baru semuanya lebih kecil daripada yang terkecil versi lama, perbedaan itu bukan kebetulan satu-dua proses.

**M2 — statistik murni (`lib/ukur/statistik.dart`).**

```dart
import 'dart:math';

/// Persentil metode peringkat-terdekat: nilai pada peringkat ceil(p * n / 100), dari 1 sampai n.
/// [terurut] HARUS sudah terurut naik. p = 0 menghasilkan nilai terkecil, p = 100 nilai terbesar.
double persentil(List<double> terurut, double p) {
  if (terurut.isEmpty) throw ArgumentError.value(terurut, 'terurut', 'tidak boleh kosong');
  if (p.isNaN || p < 0 || p > 100) throw ArgumentError.value(p, 'p', 'harus di rentang 0..100');
  final peringkat = max(1, (p * terurut.length / 100).ceil());
  return terurut[peringkat - 1];
}

double median(Iterable<double> sampel) {
  final s = sampel.toList()..sort();
  if (s.isEmpty) throw ArgumentError.value(sampel, 'sampel', 'tidak boleh kosong');
  final n = s.length;
  return n.isOdd ? s[n ~/ 2] : (s[n ~/ 2 - 1] + s[n ~/ 2]) / 2;
}

final class Ringkasan {
  const Ringkasan({
    required this.n,
    required this.minimum,
    required this.median,
    required this.p95,
    required this.maksimum,
    required this.rerata,
    required this.simpanganBaku,
  });

  final int n;
  final double minimum;
  final double median;
  final double p95;
  final double maksimum;
  final double rerata;
  final double simpanganBaku; // simpangan baku sampel (pembagi n - 1); 0 bila n < 2

  /// Koefisien variasi: sebaran relatif terhadap rerata.
  double get cv => rerata == 0 ? 0 : simpanganBaku / rerata;

  Map<String, Object> toJson() => {
        'n': n,
        'minimum': minimum,
        'median': median,
        'p95': p95,
        'maksimum': maksimum,
        'rerata': rerata,
        'simpanganBaku': simpanganBaku,
      };
}

Ringkasan ringkas(Iterable<double> sampel) {
  final s = sampel.toList()..sort();
  if (s.isEmpty) throw ArgumentError.value(sampel, 'sampel', 'tidak boleh kosong');
  final n = s.length;
  final rerata = s.fold(0.0, (a, b) => a + b) / n;
  final jumlahKuadrat = s.fold(0.0, (a, b) => a + (b - rerata) * (b - rerata));
  final varian = n < 2 ? 0.0 : jumlahKuadrat / (n - 1);
  return Ringkasan(
    n: n,
    minimum: s.first,
    median: median(s),
    p95: persentil(s, 95),
    maksimum: s.last,
    rerata: rerata,
    simpanganBaku: sqrt(varian),
  );
}
```

```dart
// test/statistik_test.dart
import 'package:kv_wal/ukur/statistik.dart';
import 'package:test/test.dart';

void main() {
  group('persentil (peringkat-terdekat)', () {
    test('batas: p0 terkecil, p100 terbesar', () {
      const s = [1.0, 2.0, 3.0, 4.0, 5.0];
      expect(persentil(s, 0), 1.0);
      expect(persentil(s, 100), 5.0);
    });

    test('p95 pada 20 sampel adalah sampel ke-19; pada 21 sampel ke-20', () {
      final dua0 = [for (var i = 1; i <= 20; i++) i.toDouble()];
      final dua1 = [for (var i = 1; i <= 21; i++) i.toDouble()];
      expect(persentil(dua0, 95), 19.0);
      expect(persentil(dua1, 95), 20.0);
    });

    test('satu sampel: semua persentil sama', () {
      expect(persentil(const [7.0], 0), 7.0);
      expect(persentil(const [7.0], 50), 7.0);
      expect(persentil(const [7.0], 95), 7.0);
    });

    test('masukan tak sah ditolak', () {
      expect(() => persentil(const [], 50), throwsArgumentError);
      expect(() => persentil(const [1.0], -1), throwsArgumentError);
      expect(() => persentil(const [1.0], 100.5), throwsArgumentError);
      expect(() => persentil(const [1.0], double.nan), throwsArgumentError);
    });
  });

  group('median dan ringkasan', () {
    test('median ganjil dan genap, tak bergantung urutan masukan', () {
      expect(median(const [3.0, 1.0, 2.0]), 2.0);
      expect(median(const [4.0, 1.0, 3.0, 2.0]), 2.5);
    });

    test('ringkas: nilai-nilai yang dapat dihitung dengan tangan', () {
      final r = ringkas(const [2.0, 4.0, 4.0, 4.0, 5.0, 5.0, 7.0, 9.0]);
      expect(r.n, 8);
      expect(r.minimum, 2.0);
      expect(r.maksimum, 9.0);
      expect(r.median, 4.5);
      expect(r.rerata, 5.0);
      // jumlah kuadrat selisih = 32; simpangan baku sampel = sqrt(32 / 7)
      expect(r.simpanganBaku, closeTo(2.13809, 1e-5));
      expect(r.cv, closeTo(2.13809 / 5.0, 1e-5));
    });

    test('satu sampel: simpangan baku 0 dan CV 0', () {
      final r = ringkas(const [3.0]);
      expect(r.simpanganBaku, 0.0);
      expect(r.cv, 0.0);
    });

    test('ringkas tak mengubah masukan', () {
      final asli = [3.0, 1.0, 2.0];
      ringkas(asli);
      expect(asli, [3.0, 1.0, 2.0]);
    });
  });
}
```

- **Metode persentil harus disebut.** Ada beberapa definisi persentil (peringkat-terdekat, interpolasi linear, dan lain-lain) yang memberi angka sedikit berbeda pada sampel kecil. Di sini dipakai peringkat-terdekat: hasilnya selalu salah satu sampel yang benar-benar teramati. Pada 20 sampel, p95 adalah sampel ke-19, bukan ke-20; pada 21 sampel baru sampel ke-20.
- Perhitungan peringkat memakai `p * n / 100`, bukan `p / 100 * n`: `95 * 20 / 100` tepat 19, sedangkan urutan lain berisiko menghasilkan 19,000000000000004 yang akan dibulatkan ke atas menjadi 20. Kehalusan seperti ini adalah alasan fungsi statistik dites dengan angka yang dapat dihitung dengan tangan.
- `simpanganBaku` memakai pembagi `n - 1` (simpangan baku *sampel*), dan nilai 2,13809 pada tes berasal dari `sqrt(32 / 7)`: kamu dapat memeriksanya di kertas. Tes yang angkanya hanya dapat diperiksa dengan menjalankan kodenya sendiri bukan tes.

**M3 — fungsi keputusan murni (`lib/ukur/keputusan.dart`).** Keputusan adalah **fungsi**, bukan firasat: masukan yang sama selalu memberi jawaban yang sama, dan fungsi itu sendiri dites.

```dart
import 'dart:math';

import 'statistik.dart';

/// Kriteria yang DITULIS SEBELUM mengukur. Angka bukan standar: tetapkan sendiri, catat alasannya.
final class Kriteria {
  const Kriteria({
    required this.ambangEfek,
    required this.cvMaks,
    required this.biayaKeterawatanMaks,
    this.prosesMin = 5,
    this.faktorEfek = 5,
  });

  /// Perbaikan minimum pada median antar-proses, sebagai pecahan (0,10 = 10%).
  final double ambangEfek;

  /// Koefisien variasi maksimum antar-proses yang masih dianggap stabil.
  final double cvMaks;

  /// Bila kebisingan melampaui [cvMaks], keputusan tetap boleh diambil asalkan perbaikan paling sedikit
  /// [faktorEfek] kali kebisingan (CV) dan rentang antar-proses kedua versi terpisah.
  final double faktorEfek;

  /// Skor biaya keterawatan maksimum yang diterima (skala 0 sampai 5, lihat rubrik di bawah).
  final int biayaKeterawatanMaks;

  /// Jumlah proses minimum agar sebuah perbandingan layak diputuskan.
  final int prosesMin;
}

/// Metrik penjaga: sumbu lain yang tak boleh memburuk melebihi [toleransiRegresi] (pecahan).
/// Semua metrik adalah BIAYA (makin kecil makin baik): waktu, memori. Untuk throughput, balikkan.
final class Penjaga {
  const Penjaga({required this.nama, required this.lama, required this.baru, required this.toleransiRegresi});
  final String nama;
  final List<double> lama;
  final List<double> baru;
  final double toleransiRegresi;
}

sealed class Keputusan {
  const Keputusan(this.alasan);
  final String alasan;
}

final class Diterima extends Keputusan {
  const Diterima(super.alasan);
}

final class Ditolak extends Keputusan {
  const Ditolak(super.alasan);
}

/// Bukan "ya" dan bukan "tidak": data belum cukup atau terlalu bising. Tindakannya mengukur ulang.
final class TakTentu extends Keputusan {
  const TakTentu(super.alasan);
}

String _persen(double x) => '${(x * 100).toStringAsFixed(1)}%';

/// [lama] dan [baru]: satu angka per PROSES (median sampel di proses itu) untuk metrik utama.
Keputusan putuskan({
  required List<double> lama,
  required List<double> baru,
  required int biayaKeterawatan,
  required bool tesHijau,
  required Kriteria kriteria,
  List<Penjaga> penjaga = const [],
}) {
  if (!tesHijau) {
    return const Ditolak('tes gagal setelah perubahan: kebenaran tak boleh dikorbankan diam-diam');
  }
  if (lama.length < kriteria.prosesMin || baru.length < kriteria.prosesMin) {
    return TakTentu('proses terlalu sedikit: lama ${lama.length}, baru ${baru.length}, minimum ${kriteria.prosesMin}');
  }
  final medianLama = median(lama);
  final medianBaru = median(baru);
  if (medianLama <= 0 || medianBaru < 0) {
    throw ArgumentError('median tak sah: lama $medianLama, baru $medianBaru');
  }
  final perbaikan = 1 - medianBaru / medianLama;
  final terpisah = baru.reduce(max) < lama.reduce(min);

  final cvLama = ringkas(lama).cv;
  final cvBaru = ringkas(baru).cv;
  final bising = max(cvLama, cvBaru);
  final lewatBatas = bising > kriteria.cvMaks;
  if (lewatBatas && !(terpisah && perbaikan >= kriteria.faktorEfek * bising)) {
    return TakTentu('tak stabil: CV lama ${_persen(cvLama)}, baru ${_persen(cvBaru)}, batas ${_persen(kriteria.cvMaks)}, '
        'dan efek ${_persen(perbaikan)} belum melampaui ${kriteria.faktorEfek}x kebisingan; '
        'ukur ulang pada mesin yang lebih tenang');
  }
  if (perbaikan < kriteria.ambangEfek) {
    return Ditolak('efek ${_persen(perbaikan)} di bawah ambang ${_persen(kriteria.ambangEfek)}');
  }
  if (!terpisah) {
    return Ditolak('perbaikan ${_persen(perbaikan)} memenuhi ambang, tetapi rentang antar-proses lama dan baru tumpang tindih');
  }
  for (final p in penjaga) {
    if (p.lama.length < kriteria.prosesMin || p.baru.length < kriteria.prosesMin) {
      return TakTentu('data penjaga ${p.nama} terlalu sedikit');
    }
    final regresi = median(p.baru) / median(p.lama) - 1;
    if (regresi > p.toleransiRegresi) {
      return Ditolak('penjaga ${p.nama} memburuk ${_persen(regresi)}, toleransi ${_persen(p.toleransiRegresi)}');
    }
  }
  if (biayaKeterawatan > kriteria.biayaKeterawatanMaks) {
    return Ditolak('perbaikan ${_persen(perbaikan)} tak sebanding dengan biaya keterawatan '
        '$biayaKeterawatan (maksimum ${kriteria.biayaKeterawatanMaks})');
  }
  final catatan = lewatBatas
      ? ', CV ${_persen(bising)} di atas batas tetapi efek jauh melampaui kebisingan'
      : '';
  return Diterima('efek ${_persen(perbaikan)} terpisah dan penjaga aman, biaya keterawatan $biayaKeterawatan$catatan');
}
```

**Rubrik biaya keterawatan (skor 0 sampai 5, satu poin untuk setiap butir yang berlaku):** (1) menambah lebih dari kira-kira 30 baris kode non-tes; (2) menambah invarian atau aturan baru di `SPEC.md`; (3) mengubah kontrak atau perilaku yang dapat diamati pemanggil; (4) menambah keadaan tersembunyi (cache, buffer yang dipakai ulang, konkurensi, dependensi baru); (5) membutuhkan tes baru yang khusus dan sulit (misalnya tes crash tambahan). Skor ditulis beserta butir-butir yang menyumbangnya, sebelum melihat angka kecepatan.

```dart
// test/keputusan_test.dart
import 'package:kv_wal/ukur/keputusan.dart';
import 'package:test/test.dart';

const _k = Kriteria(ambangEfek: 0.10, cvMaks: 0.05, biayaKeterawatanMaks: 2);

// ANGKA ILUSTRASI untuk menguji LOGIKA keputusan; bukan hasil ukur proyek mana pun.
const _lama = [100.0, 101.0, 99.0, 100.0, 102.0];

Keputusan _uji({
  List<double> lama = _lama,
  required List<double> baru,
  int biaya = 1,
  bool hijau = true,
  List<Penjaga> penjaga = const [],
}) =>
    putuskan(lama: lama, baru: baru, biayaKeterawatan: biaya, tesHijau: hijau, kriteria: _k, penjaga: penjaga);

void main() {
  test('Diterima: efek besar, stabil, terpisah, biaya wajar', () {
    final k = _uji(baru: const [80.0, 79.0, 81.0, 80.0, 82.0]);
    expect(k, isA<Diterima>());
  });

  test('Ditolak: efek di bawah ambang', () {
    final k = _uji(baru: const [96.0, 95.0, 97.0, 96.0, 98.0]);
    expect(k, isA<Ditolak>());
    expect(k.alasan, contains('di bawah ambang'));
  });

  test('Ditolak: lebih buruk daripada sebelumnya (efek negatif)', () {
    expect(_uji(baru: const [120.0, 121.0, 119.0, 120.0, 122.0]), isA<Ditolak>());
  });

  test('TakTentu: terlalu bising, bukan "ya" dan bukan "tidak"', () {
    final k = _uji(lama: const [100.0, 140.0, 90.0, 160.0, 100.0], baru: const [80.0, 80.0, 80.0, 80.0, 80.0]);
    expect(k, isA<TakTentu>());
    expect(k.alasan, contains('tak stabil'));
  });

  test('TakTentu: proses kurang dari minimum', () {
    expect(_uji(baru: const [80.0, 79.0, 81.0, 80.0]), isA<TakTentu>());
  });

  test('Ditolak: tes gagal mengalahkan segalanya, termasuk data yang bagus', () {
    final k = _uji(baru: const [80.0, 79.0, 81.0, 80.0, 82.0], hijau: false);
    expect(k, isA<Ditolak>());
    expect(k.alasan, contains('tes gagal'));
  });

  test('Ditolak: efek memenuhi ambang tetapi rentang antar-proses tumpang tindih', () {
    final k = _uji(
      lama: const [100.0, 100.0, 100.0, 100.0, 100.0],
      baru: const [89.9, 89.9, 89.9, 89.9, 100.0],
    );
    expect(k, isA<Ditolak>());
    expect(k.alasan, contains('tumpang tindih'));
  });

  test('Ditolak: penjaga memori memburuk melebihi toleransi walau waktu membaik', () {
    final k = _uji(
      baru: const [80.0, 79.0, 81.0, 80.0, 82.0],
      penjaga: const [
        Penjaga(
          nama: 'RSS',
          lama: [100.0, 100.0, 101.0, 99.0, 100.0],
          baru: [130.0, 131.0, 129.0, 130.0, 130.0],
          toleransiRegresi: 0.05,
        ),
      ],
    );
    expect(k, isA<Ditolak>());
    expect(k.alasan, contains('RSS'));
  });

  test('Diterima: penjaga dalam toleransi', () {
    final k = _uji(
      baru: const [80.0, 79.0, 81.0, 80.0, 82.0],
      penjaga: const [
        Penjaga(
          nama: 'RSS',
          lama: [100.0, 100.0, 101.0, 99.0, 100.0],
          baru: [102.0, 103.0, 101.0, 102.0, 102.0],
          toleransiRegresi: 0.05,
        ),
      ],
    );
    expect(k, isA<Diterima>());
  });

  test('Ditolak: biaya keterawatan melebihi batas', () {
    final k = _uji(baru: const [80.0, 79.0, 81.0, 80.0, 82.0], biaya: 5);
    expect(k, isA<Ditolak>());
    expect(k.alasan, contains('keterawatan'));
  });

  test('Diterima: efek sangat besar melampaui kebisingan walau CV di atas batas', () {
    final k = _uji(
      lama: const [1000.0, 1100.0, 900.0, 1050.0, 950.0],
      baru: const [50.0, 52.0, 48.0, 51.0, 49.0],
    );
    expect(k, isA<Diterima>());
    expect(k.alasan, contains('di atas batas'));
  });

  test('TakTentu: efek menengah tidak cukup melampaui kebisingan yang di atas batas', () {
    final k = _uji(
      lama: const [100.0, 110.0, 90.0, 105.0, 95.0],
      baru: const [85.0, 90.0, 80.0, 88.0, 82.0],
    );
    expect(k, isA<TakTentu>());
    expect(k.alasan, contains('kebisingan'));
  });

  test('TakTentu: bising dan rentang tumpang tindih meski median tampak jauh berbeda', () {
    final k = _uji(
      lama: const [100.0, 140.0, 90.0, 160.0, 100.0],
      baru: const [20.0, 150.0, 20.0, 20.0, 20.0],
    );
    expect(k, isA<TakTentu>());
  });

  test('median tak sah dilaporkan sebagai galat pemrograman, bukan keputusan', () {
    expect(
      () => _uji(lama: const [0.0, 0.0, 0.0, 0.0, 0.0], baru: const [0.0, 0.0, 0.0, 0.0, 0.0]),
      throwsArgumentError,
    );
  });
}
```

- **Urutan pemeriksaan adalah isi kebijakannya.** (1) Tes gagal, ditolak tanpa melihat angka; (2) data kurang, *TakTentu*; (3) kebisingan di atas batas, *TakTentu* kecuali efek terpisah dan paling sedikit `faktorEfek` kali lebih besar daripada kebisingan; (4) efek di bawah ambang atau rentang tumpang tindih, ditolak; (5) penjaga memburuk, ditolak; (6) biaya keterawatan terlalu mahal, ditolak; baru kemudian diterima. Memindahkan stabilitas ke belakang akan membuat data bising tampak sebagai penolakan yang meyakinkan. Alasan di balik `faktorEfek` (pelajaran dari data nyata) dijelaskan di contoh kerja M9.
- Tes *tumpang tindih* memakai angka yang disusun dengan hati-hati: CV baru sengaja di bawah 5% (sehingga bukan TakTentu) dan perbaikan 10,1% (sehingga lolos ambang), namun satu proses terburuk versi baru menyentuh nilai terkecil versi lama. Syarat rentang adalah `baru.reduce(max) < lama.reduce(min)` dengan tanda *lebih kecil ketat*; nilai yang tepat sama dianggap tumpang tindih.
- *Penjaga* menangkap pola yang sering: optimasi waktu yang diam-diam menaikkan RSS (misalnya menyimpan hasil antara). Tes dengan penjaga memori 30% lebih buruk memastikan fungsi menolak walau waktu membaik 20%.
- Pada tes terakhir, median nol dilaporkan sebagai `ArgumentError`, bukan Ditolak: itu tanda skenario yang terlalu cepat untuk diukur (kesalahan *pengukuran*, bukan hasil), dan keputusan di atasnya tak bermakna. `tool/bandingkan.dart` menangkap kasus ini lebih awal dan menyarankan menaikkan `operasiPerSampel`.

**M4 — skenario dan pengukur sampel (`lib/ukur/skenario.dart`).**

```dart
import 'dart:async';
import 'dart:io';

/// Hasil [Skenario.buat]: operasi yang diukur dan cara membersihkannya.
final class Terukur {
  const Terukur(this.jalankan, [this.tutup]);
  final FutureOr<void> Function() jalankan;
  final FutureOr<void> Function()? tutup;
}

final class Skenario {
  const Skenario({
    required this.nama,
    required this.siapkanData,
    required this.buat,
    this.operasiPerSampel = 1,
  });

  final String nama;

  /// Dijalankan di PROSES TERPISAH sebelum pengukuran, agar puncak RSS fase persiapan
  /// (mis. membangun 1 juta entri) tak mencemari RSS pengukuran.
  final Future<void> Function(Directory kerja) siapkanData;

  /// Dijalankan di proses pengukuran: membuat objek yang diukur di atas direktori kerja.
  final Future<Terukur> Function(Directory kerja) buat;

  /// Batch untuk operasi sangat cepat: satu sampel = waktu [operasiPerSampel] operasi dibagi jumlahnya.
  final int operasiPerSampel;
}

/// Hasil: waktu per operasi dalam mikrodetik, satu angka per sampel. [hangat] sampel pertama dibuang.
Future<List<double>> ukurSampel(
  Terukur t,
  int operasiPerSampel, {
  required int hangat,
  required int sampel,
}) async {
  if (operasiPerSampel < 1 || hangat < 0 || sampel < 1) {
    throw ArgumentError('parameter ukur tak sah: ops=$operasiPerSampel hangat=$hangat sampel=$sampel');
  }
  for (var i = 0; i < hangat * operasiPerSampel; i++) {
    await t.jalankan();
  }
  final hasil = <double>[];
  final jam = Stopwatch();
  for (var i = 0; i < sampel; i++) {
    jam
      ..reset()
      ..start();
    for (var k = 0; k < operasiPerSampel; k++) {
      await t.jalankan();
    }
    jam.stop();
    hasil.add(jam.elapsedMicroseconds / operasiPerSampel);
  }
  return hasil;
}
```

```dart
// test/skenario_test.dart
import 'package:kv_wal/ukur/skenario.dart';
import 'package:test/test.dart';

void main() {
  test('ukurSampel: jumlah panggilan = (hangat + sampel) * operasiPerSampel; hasil sebanyak sampel', () async {
    var n = 0;
    final hasil = await ukurSampel(Terukur(() => n++), 10, hangat: 2, sampel: 5);
    expect(n, (2 + 5) * 10);
    expect(hasil.length, 5);
    expect(hasil.every((x) => x >= 0), isTrue);
  });

  test('operasi asinkron ditunggu sebelum sampel berikutnya', () async {
    var selesai = 0;
    await ukurSampel(
      Terukur(() async {
        await Future<void>.delayed(const Duration(milliseconds: 1));
        selesai++;
      }),
      3,
      hangat: 0,
      sampel: 4,
    );
    expect(selesai, 12);
  });

  test('parameter tak sah ditolak', () async {
    final t = Terukur(() {});
    await expectLater(ukurSampel(t, 0, hangat: 0, sampel: 1), throwsA(isA<ArgumentError>()));
    await expectLater(ukurSampel(t, 1, hangat: -1, sampel: 1), throwsA(isA<ArgumentError>()));
    await expectLater(ukurSampel(t, 1, hangat: 0, sampel: 0), throwsA(isA<ArgumentError>()));
  });
}
```

- **Pemisahan `siapkanData` dan `buat` menyelesaikan masalah RSS.** Persiapan (misalnya mengisi sejuta entri) berjalan di proses yang sudah berakhir saat pengukuran dimulai; hanya `buat` dan operasi yang diukur berada di proses pengukuran. Tanpa pemisahan ini, `maxRss` mencatat puncak persiapan dan skenario *buka* tampak memakai memori sebanyak *membangun* datanya.
- `Terukur.jalankan` bertipe `FutureOr<void>`: operasi sinkron (seperti `langkah()` pada Proyek 5) dan asinkron (seperti `put`) memakai satu jalur. Harganya, `await` menambah satu putaran antrean mikro per operasi; itu biaya kerangka yang diukur oleh skenario `kosong` dan diamortisasi oleh `operasiPerSampel`.
- Waktu per operasi dihitung `elapsedMicroseconds / operasiPerSampel` sebagai `double`: pembagian bilangan bulat akan membuang pecahan mikrodetik pada operasi yang sangat cepat.

**M5 — harness: satu skenario, satu proses (`tool/bench.dart`).** Induk mengorkestrasi; anak mengukur. Proses induk menjalankan *dirinya sendiri* (`Platform.resolvedExecutable`) dengan subperintah, sehingga **harus berupa executable AOT**.

```dart
import 'dart:convert';
import 'dart:io';

import 'package:kv_wal/ukur/skenario.dart';
import 'package:kv_wal/ukur/statistik.dart';

import 'skenario_proyek.dart' show daftarSkenario;

/// Nilai balik main DIABAIKAN oleh Dart: kode keluar harus diatur lewat exitCode (atau exit()).
Future<void> main(List<String> args) async {
  exitCode = await _utama(args);
}

Future<int> _utama(List<String> args) async {
  if (args.isEmpty) return _bantuan();
  switch (args.first) {
    case 'daftar':
      daftarSkenario.keys.forEach(stdout.writeln);
      return 0;
    case 'siapkan':
      return _siapkan(args);
    case 'anak':
      return _anak(args);
    case 'jalan':
      return _jalan(args.sublist(1));
    default:
      return _bantuan();
  }
}

int _bantuan() {
  stderr.writeln('''
pemakaian:
  bench daftar
  bench jalan [NAMA...] [--proses=7] [--sampel=30] [--hangat=5] [--kerja=DIR] [--keluar=berkas.json] [--izinkan-jit]
  (internal) bench siapkan NAMA DIR  |  bench anak NAMA DIR SAMPEL HANGAT''');
  return 64;
}

// ---------------------------------------------------------------- mode anak: SATU skenario, SATU proses

Future<int> _siapkan(List<String> a) async {
  if (a.length != 3) return _bantuan();
  final s = daftarSkenario[a[1]];
  if (s == null) return _bantuan();
  final dir = Directory(a[2])..createSync(recursive: true);
  await s.siapkanData(dir);
  return 0;
}

Future<int> _anak(List<String> a) async {
  if (a.length != 5) return _bantuan();
  final s = daftarSkenario[a[1]];
  final sampel = int.tryParse(a[3]);
  final hangat = int.tryParse(a[4]);
  if (s == null || sampel == null || hangat == null) return _bantuan();

  final rssAwal = ProcessInfo.currentRss; // baseline: sebelum apa pun dibuat
  final terukur = await s.buat(Directory(a[2]));
  try {
    final us = await ukurSampel(terukur, s.operasiPerSampel, hangat: hangat, sampel: sampel);
    // maxRss = titik tertinggi RSS sepanjang umur proses ini; dibaca SETELAH pengukuran.
    stdout.writeln(jsonEncode({'sampelUs': us, 'rssAwalB': rssAwal, 'rssPuncakB': ProcessInfo.maxRss}));
  } finally {
    await terukur.tutup?.call();
  }
  return 0;
}

// ---------------------------------------------------------------- mode induk: orkestrasi banyak proses

final class _HasilAnak {
  const _HasilAnak(this.sampelUs, this.rssAwal, this.rssPuncak);
  final List<double> sampelUs;
  final int rssAwal;
  final int rssPuncak;
}

bool get _tampakJit =>
    Platform.resolvedExecutable.split(Platform.pathSeparator).last.toLowerCase().startsWith('dart');

int _opsiAngka(List<String> a, String kunci, int bawaan) {
  for (final x in a) {
    if (x.startsWith('--$kunci=')) return int.tryParse(x.substring(kunci.length + 3)) ?? bawaan;
  }
  return bawaan;
}

String? _opsiTeks(List<String> a, String kunci) {
  for (final x in a) {
    if (x.startsWith('--$kunci=')) return x.substring(kunci.length + 3);
  }
  return null;
}

String _git(List<String> args) {
  try {
    final r = Process.runSync('git', args);
    return r.exitCode == 0 ? (r.stdout as String).trim() : '';
  } on ProcessException {
    return '';
  }
}

String _namaCpu() {
  try {
    for (final baris in File('/proc/cpuinfo').readAsLinesSync()) {
      if (baris.startsWith('model name')) return baris.split(':').last.trim();
    }
  } on FileSystemException {
    // bukan Linux, atau tak dapat dibaca: kosongkan
  }
  return '';
}

void _salin(Directory dari, Directory ke) {
  ke.createSync(recursive: true);
  for (final e in dari.listSync(followLinks: false)) {
    final nama = e.uri.pathSegments.where((s) => s.isNotEmpty).last;
    if (e is File) {
      e.copySync('${ke.path}/$nama');
    } else if (e is Directory) {
      _salin(e, Directory('${ke.path}/$nama'));
    }
  }
}

Future<String> _proses(List<String> args) async {
  final r = await Process.run(Platform.resolvedExecutable, args);
  if (r.exitCode != 0) throw StateError('proses ${args.first} gagal (kode ${r.exitCode}): ${r.stderr}');
  return r.stdout as String;
}

_HasilAnak _urai(String keluar) {
  final baris = keluar.trim().split('\n').last;
  final json = jsonDecode(baris);
  if (json case {'sampelUs': List<Object?> s, 'rssAwalB': int awal, 'rssPuncakB': int puncak}) {
    return _HasilAnak([for (final x in s) if (x is num) x.toDouble()], awal, puncak);
  }
  throw FormatException('keluaran proses anak tak dikenal: $baris');
}

Future<int> _jalan(List<String> a) async {
  final proses = _opsiAngka(a, 'proses', 7);
  final sampel = _opsiAngka(a, 'sampel', 30);
  final hangat = _opsiAngka(a, 'hangat', 5);
  final dasar = _opsiTeks(a, 'kerja') ?? Directory.systemTemp.path;
  final keluar = _opsiTeks(a, 'keluar') ?? 'build/hasil.json';
  final nama = a.where((x) => !x.startsWith('--')).toList();
  final dipilih = nama.isEmpty ? daftarSkenario.keys.toList() : nama;

  if (_tampakJit && !a.contains('--izinkan-jit')) {
    stderr.writeln('bench: tampaknya berjalan di JIT (dart run). Kompilasi dulu agar mengukur AOT: just bench');
    return 64;
  }
  for (final n in dipilih) {
    if (!daftarSkenario.containsKey(n)) {
      stderr.writeln('bench: skenario tak dikenal: $n');
      return 64;
    }
  }
  if (proses < 5) stderr.writeln('peringatan: --proses < 5; fungsi putuskan akan menjawab TakTentu');

  final akar = Directory(dasar).createTempSync('bench_');
  final hasil = <String, Object?>{};
  try {
    for (final n in dipilih) {
      final master = Directory('${akar.path}/$n-master')..createSync();
      await _proses(['siapkan', n, master.path]); // persiapan di proses TERPISAH
      final medianProses = <double>[];
      final semua = <double>[];
      final rssPuncak = <double>[];
      final rssTambah = <double>[];
      for (var p = 0; p < proses; p++) {
        final kerja = Directory('${akar.path}/$n-$p');
        _salin(master, kerja); // setiap proses mulai dari keadaan data yang sama
        final r = _urai(await _proses(['anak', n, kerja.path, '$sampel', '$hangat']));
        medianProses.add(median(r.sampelUs));
        semua.addAll(r.sampelUs);
        rssPuncak.add(r.rssPuncak.toDouble());
        rssTambah.add((r.rssPuncak - r.rssAwal).toDouble());
        kerja.deleteSync(recursive: true);
      }
      final ring = ringkas(semua);
      final ops = daftarSkenario[n]?.operasiPerSampel ?? 1;
      if (ring.median * ops < 100) {
        stderr.writeln('peringatan: $n: satu sampel median ${(ring.median * ops).toStringAsFixed(1)} us (< 100 us), '
            'terlalu dekat ke resolusi pewaktu; naikkan operasiPerSampel');
      }
      hasil[n] = {
        'mediansProsesUs': medianProses,
        'ringkasanUs': ring.toJson(),
        'cvAntarProses': ringkas(medianProses).cv,
        'rssPuncakB': rssPuncak,
        'rssTambahB': rssTambah,
      };
      stdout.writeln('${n.padRight(18)} min ${ring.minimum.toStringAsFixed(2).padLeft(10)} us'
          '  median ${ring.median.toStringAsFixed(2).padLeft(10)} us'
          '  p95 ${ring.p95.toStringAsFixed(2).padLeft(10)} us'
          '  CV-proses ${(ringkas(medianProses).cv * 100).toStringAsFixed(1).padLeft(5)}%'
          '  RSS puncak (median) ${(median(rssPuncak) / 1048576).toStringAsFixed(1)} MiB');
    }
  } finally {
    akar.deleteSync(recursive: true);
  }

  final konfigurasi = {
    'tanggalUtc': DateTime.now().toUtc().toIso8601String(),
    'dartSdk': Platform.version,
    'sistemOperasi': '${Platform.operatingSystem} ${Platform.operatingSystemVersion}',
    'prosesor': Platform.numberOfProcessors,
    'cpu': _namaCpu(),
    'berkasEksekusi': Platform.resolvedExecutable,
    'aot': !_tampakJit,
    'proses': proses,
    'sampel': sampel,
    'hangat': hangat,
    'direktoriKerja': dasar,
    'commit': _git(['rev-parse', '--short', 'HEAD']),
    'pohonKotor': _git(['status', '--porcelain']).isNotEmpty,
  };
  File(keluar)
    ..createSync(recursive: true)
    ..writeAsStringSync(const JsonEncoder.withIndent('  ').convert({'konfigurasi': konfigurasi, 'skenario': hasil}));
  stdout.writeln('ditulis: $keluar');
  return 0;
}
```

- **Dua temuan nyata saat harness ini dijalankan pertama kali**, dan keduanya akan mengenaimu juga: (1) nilai balik `main` **diabaikan** oleh Dart, sehingga `return 64;` tak pernah sampai ke shell; kode keluar harus diatur lewat `exitCode` (atau `exit()`), dan itu sebabnya `main` hanyalah pembungkus tipis untuk `_utama`. (2) Skenario yang terlalu cepat menghasilkan median 0 mikrodetik; kini harness memperingatkan bila satu sampel median di bawah 100 mikrodetik.
- Pagar AOT memakai **nama berkas executable**, bukan bendera kompilasi: bila `Platform.resolvedExecutable` diawali `dart` (biner `dart` milik SDK), proses itu pasti JIT. Itu heuristik sederhana namun andal selama executable-mu tak bernama berawalan `dart`; ia dapat dimatikan dengan `--izinkan-jit` untuk uji cepat.
- Setiap proses anak memulai dari **salinan data yang sama** (`_salin`), karena skenario seperti `put` mengubah isi direktori; tanpa salinan, proses ke-7 melihat data milik proses ke-6.
- `rssAwalB` dibaca **sebelum** `buat` dan `rssPuncakB` **sesudah** pengukuran, sehingga laporan memuat puncak absolut (`rssPuncakB`) dan kenaikannya (`rssTambahB`, dihitung di induk). Proses awal Dart sendiri sudah menempati beberapa MiB; itu sebabnya selisih yang dibandingkan, bukan angka mentah antarproyek.
- Berkas hasil memuat **konfigurasi lengkap** (SDK, OS, CPU, commit, apakah pohon kotor, jumlah proses, sampel, dan pemanasan). Angka tanpa konfigurasi tak dapat diulang dan karenanya tak dapat dipercaya. Nama host tak dicatat dengan sengaja.

**M6 — pembanding yang menerapkan kriteria (`tool/bandingkan.dart`).**

```dart
import 'dart:convert';
import 'dart:io';

import 'package:kv_wal/ukur/keputusan.dart';
import 'package:kv_wal/ukur/statistik.dart';

/// dart run tool/bandingkan.dart lama.json baru.json NAMA --biaya=1 --tes-hijau
///   [--utama=waktu|rss] [--ambang=0.10] [--cv=0.05] [--faktor-efek=5] [--biaya-maks=2] [--penjaga-toleransi=0.05]
/// Kode keluar: 0 Diterima, 1 Ditolak, 2 TakTentu, 64 pemakaian salah.
void main(List<String> args) {
  exitCode = _utama(args); // nilai balik main diabaikan Dart; gunakan exitCode
}

int _utama(List<String> args) {
  final posisi = args.where((x) => !x.startsWith('--')).toList();
  if (posisi.length != 3) {
    stderr.writeln('pemakaian: bandingkan LAMA.json BARU.json NAMA [--utama=waktu|rss] [--biaya=N] [--tes-hijau] '
        '[--ambang= --cv= --faktor-efek= --biaya-maks= --penjaga-toleransi=]');
    return 64;
  }
  final utama = args.contains('--utama=rss') ? 'rss' : 'waktu';
  double pecahan(String k, double bawaan) {
    for (final x in args) {
      if (x.startsWith('--$k=')) return double.tryParse(x.substring(k.length + 3)) ?? bawaan;
    }
    return bawaan;
  }

  final kriteria = Kriteria(
    ambangEfek: pecahan('ambang', 0.10),
    cvMaks: pecahan('cv', 0.05),
    faktorEfek: pecahan('faktor-efek', 5),
    biayaKeterawatanMaks: pecahan('biaya-maks', 2).round(),
  );
  final lama = _muat(posisi[0], posisi[2]);
  final baru = _muat(posisi[1], posisi[2]);
  if (lama == null || baru == null) {
    stderr.writeln('skenario ${posisi[2]} tak ditemukan pada salah satu berkas');
    return 64;
  }
  final lamaUtama = utama == 'rss' ? lama.rss : lama.waktu;
  final baruUtama = utama == 'rss' ? baru.rss : baru.waktu;
  if (median(lamaUtama) <= 0 || median(baruUtama) <= 0) {
    stderr.writeln('metrik utama ($utama) bernilai 0: skenario terlalu cepat untuk diukur; naikkan operasiPerSampel');
    return 64;
  }
  final k = putuskan(
    lama: lamaUtama,
    baru: baruUtama,
    biayaKeterawatan: pecahan('biaya', 0).round(),
    tesHijau: args.contains('--tes-hijau'),
    kriteria: kriteria,
    penjaga: [
      // penjaga = metrik LAIN daripada yang utama
      Penjaga(
        nama: utama == 'rss' ? 'waktu' : 'RSS puncak',
        lama: utama == 'rss' ? lama.waktu : lama.rss,
        baru: utama == 'rss' ? baru.waktu : baru.rss,
        toleransiRegresi: pecahan('penjaga-toleransi', 0.05),
      ),
    ],
  );
  final label = switch (k) {
    Diterima() => 'Diterima',
    Ditolak() => 'Ditolak',
    TakTentu() => 'TakTentu',
  };
  stdout.writeln('${posisi[2]}: $label: ${k.alasan}');
  return switch (k) {
    Diterima() => 0,
    Ditolak() => 1,
    TakTentu() => 2,
  };
}

typedef _Metrik = ({List<double> waktu, List<double> rss});

_Metrik? _muat(String berkas, String nama) {
  final json = jsonDecode(File(berkas).readAsStringSync());
  if (json case {'skenario': Map<String, Object?> semua}) {
    if (semua[nama] case {'mediansProsesUs': List<Object?> w, 'rssPuncakB': List<Object?> r}) {
      return (waktu: _angka(w), rss: _angka(r));
    }
  }
  return null;
}

List<double> _angka(List<Object?> xs) => [for (final x in xs) if (x is num) x.toDouble()];
```

- **Metrik utama dapat dipilih.** Optimasi yang menyasar waktu memakai `--utama=waktu` dengan RSS sebagai penjaga; optimasi yang menyasar memori memakai `--utama=rss` dengan waktu sebagai penjaga. Skenario yang menyasar memori sering memiliki waktu per operasi nyaris nol, sehingga median waktunya tak dapat dijadikan dasar keputusan; pembanding menolak dengan pesan yang jelas, bukan membagi dengan nol.
- Kode keluar `0`, `1`, dan `2` untuk Diterima, Ditolak, dan TakTentu membuat pembanding dapat dipakai di skrip atau CI: sebuah *pull request* optimasi dapat dikaitkan dengan hasilnya tanpa menafsirkan teks.
- Biaya keterawatan dan status tes **diberikan oleh manusia** (`--biaya`, `--tes-hijau`): keduanya bukan hasil ukur. Bendera `--tes-hijau` sengaja tak punya nilai bawaan; lupa memberikannya menghasilkan Ditolak, bukan Diterima.

**M7 — registri skenario per proyek (`tool/skenario_proyek.dart`).** Harness mengimpor satu berkas yang menyediakan `daftarSkenario`; tiap proyek menulis miliknya. Kelima registri di bawah sudah dikompilasi dan dijalankan oleh penyusun (Proyek 2 pada `KvStore` sungguhan dari 10.2). Aturan yang berlaku untuk semuanya: masukan dibuat **di luar** operasi yang diukur, hasil dikonsumsi ke `sink`, dan skenario `kosong` selalu ada sebagai lantai pengukuran.

```dart
// Proyek 2: kv_wal
import 'dart:io';
import 'dart:math';

import 'package:kv_wal/infra/kv_store.dart';
import 'package:kv_wal/ukur/skenario.dart';

Object? sink; // konsumsi hasil agar kompilator tak dapat membuang komputasi

Future<void> _tanpa(Directory _) async {}

/// Mengisi [n] entri di [kerja] lalu menutup. Dijalankan di proses PERSIAPAN yang terpisah.
Future<void> _isi(Directory kerja, int n) async {
  final s = await KvStore.buka(kerja.path, durabel: false);
  for (var i = 0; i < n; i++) {
    await s.put('k$i', 'nilai-$i');
  }
  await s.tutup();
}

Skenario _put({required bool durabel}) => Skenario(
      nama: durabel ? 'put_durabel' : 'put_nondurabel',
      siapkanData: _tanpa,
      buat: (kerja) async {
        final s = await KvStore.buka(kerja.path, durabel: durabel);
        var i = 0;
        return Terukur(() => s.put('k${i++ % 1000}', 'nilai-$i'), s.tutup);
      },
      operasiPerSampel: durabel ? 1 : 200,
    );

Skenario _get() => Skenario(
      nama: 'get_100k',
      siapkanData: (kerja) => _isi(kerja, 100000),
      buat: (kerja) async {
        final s = await KvStore.buka(kerja.path, durabel: false);
        final acak = Random(42);
        final kunci = [for (var i = 0; i < 1024; i++) 'k${acak.nextInt(100000)}']; // dihitung SEBELUM pengukuran
        var j = 0;
        return Terukur(() => sink = s.get(kunci[j++ & 1023]), s.tutup);
      },
      operasiPerSampel: 20000,
    );

Skenario _buka(int n, String nama) => Skenario(
      nama: nama,
      siapkanData: (kerja) => _isi(kerja, n),
      buat: (kerja) async => Terukur(() async {
        final s = await KvStore.buka(kerja.path, durabel: false);
        sink = s.jumlah;
        await s.tutup();
      }),
    );

Skenario _checkpoint(int n, String nama) => Skenario(
      nama: nama,
      siapkanData: (kerja) => _isi(kerja, n),
      buat: (kerja) async {
        final s = await KvStore.buka(kerja.path, durabel: true);
        return Terukur(s.checkpoint, s.tutup);
      },
    );

final Map<String, Skenario> daftarSkenario = {
  'kosong': Skenario(
    nama: 'kosong',
    siapkanData: _tanpa,
    buat: (_) async => Terukur(() {}),
    operasiPerSampel: 20000,
  ),
  'put_durabel': _put(durabel: true),
  'put_nondurabel': _put(durabel: false),
  'get_100k': _get(),
  'buka_10k': _buka(10000, 'buka_10k'),
  'buka_100k': _buka(100000, 'buka_100k'),
  'buka_1m': _buka(1000000, 'buka_1m'),
  'checkpoint_100k': _checkpoint(100000, 'checkpoint_100k'),
};
```

```dart
// Proyek 5: hidup (fungsi murni: masukan dibuat sekali, operasi yang sama diulang)
import 'dart:io';
import 'dart:math';

import 'package:hidup/domain/gambar.dart';
import 'package:hidup/domain/papan.dart';
import 'package:hidup/domain/sesi.dart';
import 'package:hidup/ukur/skenario.dart';

Object? sink;

Future<void> _tanpa(Directory _) async {}

Skenario _langkah(int lebar, int tinggi, int ops) => Skenario(
      nama: 'langkah_${lebar}x$tinggi',
      siapkanData: _tanpa,
      buat: (_) async {
        final p = Papan.acak(lebar, tinggi, Random(1));
        return Terukur(() => sink = p.langkah());
      },
      operasiPerSampel: ops,
    );

Skenario _gambar(int lebar, int tinggi, int ops) => Skenario(
      nama: 'gambar_${lebar}x$tinggi',
      siapkanData: _tanpa,
      buat: (_) async {
        final s = Sesi.awal(Papan.acak(lebar, tinggi, Random(1)));
        return Terukur(() => sink = gambar(s));
      },
      operasiPerSampel: ops,
    );

final Map<String, Skenario> daftarSkenario = {
  'kosong': Skenario(nama: 'kosong', siapkanData: _tanpa, buat: (_) async => Terukur(() {}), operasiPerSampel: 20000),
  'langkah_200x60': _langkah(200, 60, 20),
  'langkah_500x500': _langkah(500, 500, 1),
  'gambar_200x60': _gambar(200, 60, 20),
};
```

```dart
// Proyek 1: mini (ekspresi seimbang: tinggi pohon logaritmik, tetap di bawah batas)
import 'dart:io';

import 'package:mini/domain/parser.dart';
import 'package:mini/mini.dart';
import 'package:mini/ukur/skenario.dart';

Object? sink;

Future<void> _tanpa(Directory _) async {}

/// 1 000 daun menghasilkan sekitar 7 000 karakter dan tinggi pohon sekitar 11.
String _seimbang(int n) => n == 1 ? '1' : '(${_seimbang(n ~/ 2)} + ${_seimbang(n - n ~/ 2)})';

Skenario _parse(int daun, String nama) => Skenario(
      nama: nama,
      siapkanData: _tanpa,
      buat: (_) async {
        final teks = _seimbang(daun);
        return Terukur(() => sink = parse(teks));
      },
      operasiPerSampel: 20,
    );

Skenario _jalankan(int daun, String nama) => Skenario(
      nama: nama,
      siapkanData: _tanpa,
      buat: (_) async {
        final teks = _seimbang(daun);
        return Terukur(() => sink = jalankan(teks));
      },
      operasiPerSampel: 20,
    );

final Map<String, Skenario> daftarSkenario = {
  'kosong': Skenario(nama: 'kosong', siapkanData: _tanpa, buat: (_) async => Terukur(() {}), operasiPerSampel: 20000),
  'parse_1000_daun': _parse(1000, 'parse_1000_daun'),
  'jalankan_1000_daun': _jalankan(1000, 'jalankan_1000_daun'),
};
```

```dart
// Proyek 3: jadwal
import 'dart:io';
import 'dart:math';

import 'package:jadwal/domain/executor.dart';
import 'package:jadwal/domain/graf.dart';
import 'package:jadwal/ukur/skenario.dart';

Object? sink;

Future<void> _tanpa(Directory _) async {}

/// DAG deterministik: simpul n0..n(k-1); tiap simpul bergantung pada paling banyak [per] simpul sebelumnya.
Map<String, List<String>> _dag(int k, int per, int seed) {
  final r = Random(seed);
  return {
    for (var j = 0; j < k; j++)
      'n$j': [if (j > 0) for (var i = 0; i < per; i++) 'n${r.nextInt(j)}'],
  };
}

Skenario _urut(int k, int per, String nama) => Skenario(
      nama: nama,
      siapkanData: _tanpa,
      buat: (_) async {
        final g = Graf.dari(_dag(k, per, 1)); // dibangun SEBELUM pengukuran
        return Terukur(() => sink = g.urutTopologis());
      },
    );

/// Overhead executor per tugas: tugas tanpa isi, paralel 64.
Skenario _executorKosong(int k, String nama) => Skenario(
      nama: nama,
      siapkanData: _tanpa,
      buat: (_) async {
        final d = _dag(k, 3, 1);
        final g = Graf.dari(d);
        final kerja = <String, Future<void> Function()>{for (final s in d.keys) s: () async {}};
        return Terukur(() async => sink = await jalankan(g, kerja, paralel: 64));
      },
    );

final Map<String, Skenario> daftarSkenario = {
  'kosong': Skenario(nama: 'kosong', siapkanData: _tanpa, buat: (_) async => Terukur(() {}), operasiPerSampel: 20000),
  'urut_10k_100k': _urut(10000, 10, 'urut_10k_100k'),
  'executor_kosong_10k': _executorKosong(10000, 'executor_kosong_10k'),
};
```

```dart
// Proyek 4: brankas (hanya bagian non-kripto; KDF sengaja tidak dioptimasi)
import 'dart:io';
import 'dart:typed_data';

import 'package:brankas/domain/format.dart';
import 'package:brankas/ukur/skenario.dart';

Object? sink;

Future<void> _tanpa(Directory _) async {}

Skenario _urai(int panjangCiphertext, String nama) => Skenario(
      nama: nama,
      siapkanData: _tanpa,
      buat: (_) async {
        final header = Header(
          aead: IdAead.xchacha20Poly1305,
          memoriKiB: memoriKiBMin,
          iterasi: 1,
          paralelisme: 1,
          garam: Uint8List(panjangGaram),
          nonce: Uint8List(IdAead.xchacha20Poly1305.panjangNonce),
        );
        final berkas = kodekanBerkas(header, Uint8List(panjangCiphertext));
        return Terukur(() => sink = uraiBerkas(berkas));
      },
      operasiPerSampel: 5,
    );

final Map<String, Skenario> daftarSkenario = {
  'kosong': Skenario(nama: 'kosong', siapkanData: _tanpa, buat: (_) async => Terukur(() {}), operasiPerSampel: 20000),
  'urai_1mib': _urai(batasIsi + panjangTag, 'urai_1mib'),
};
```

- **Fungsi murni sangat enak diukur**: `Papan.langkah` dan `parse` menerima masukan tetap dan menghasilkan hasil yang sama setiap kali, jadi sampel tak saling memengaruhi. Itu manfaat langsung dari desain domain murni di 10.1: kemurnian bukan hanya memudahkan tes, tetapi juga pengukuran.
- `operasiPerSampel` dipilih agar satu sampel paling sedikit 100 mikrodetik: `langkah_500x500` memakai 1 karena satu langkah sudah beberapa milidetik, sedangkan `gambar_200x60` memakai 20. Bila harness memperingatkan *sampel di bawah 100 us*, naikkan angka itu.
- Pada Proyek 3, `executor_kosong_10k` mengukur **overhead penjadwal per tugas** (tugas tanpa isi), bukan kecepatan tugas sungguhan; hasilnya baru bermakna bila dibaca bersama jumlah tugas. Pada Proyek 4, hanya `uraiBerkas` yang diukur: waktu KDF sengaja tak dioptimasi, karena melambatkan penyerang adalah tujuannya.
- Registri Proyek 3 dan 1 menunjukkan pola yang berguna: pembangkit masukan deterministik (`Random(seed)`) di dalam `buat`, sehingga setiap proses mengukur masukan yang sama persis.

**M8 — alur kerja: membangun versi lama dan baru, A/A, lalu membandingkan.** Harness `bench` dan `bandingkan` harus sudah ada di *commit* **sebelum** optimasi, agar versi lama dapat dibangun dengan alat yang sama persis.

```text
# justfile (tambahan atau pengganti resep bench dari 10.2; just belum terpasang di lingkungan penyusun, jadi resep ini belum dijalankan)
bench:
    mkdir -p build
    dart compile exe tool/bench.dart -o build/bench
    ./build/bench jalan --keluar=build/hasil.json

bench-asap:
    mkdir -p build
    dart compile exe tool/bench.dart -o build/bench
    ./build/bench jalan kosong --proses=5 --sampel=5 --hangat=1 --keluar=build/asap.json

# uji A/A: dua pelarian dari build yang sama; semua baris SEHARUSNYA Ditolak, bukan Diterima
aa: bench
    cp build/hasil.json build/aa1.json
    ./build/bench jalan --keluar=build/aa2.json
    for n in $(./build/bench daftar); do dart run tool/bandingkan.dart build/aa1.json build/aa2.json $n --biaya=0 --tes-hijau || true; done
```

```bash
# membandingkan versi lama (commit L) dan baru (commit kerja)
git worktree add ../lama <commit-lama>          # harness harus sudah ada di commit-lama
(cd ../lama && dart pub get && dart compile exe tool/bench.dart -o ../kv_wal/build/bench-lama)
dart compile exe tool/bench.dart -o build/bench-baru
./build/bench-lama jalan NAMA --keluar=build/lama.json
./build/bench-baru jalan NAMA --keluar=build/baru.json
# ambang dan kriteria sudah ditulis di BENCHMARK.md SEBELUM dua baris di atas dijalankan
dart run tool/bandingkan.dart build/lama.json build/baru.json NAMA --biaya=1 --tes-hijau
```

- **Uji A/A dijalankan dulu dan hasilnya dicatat.** Pada pengujian penyusun, membandingkan satu berkas hasil dengan dirinya sendiri menghasilkan *Ditolak, efek 0,0%*, dan dua pelarian terpisah dari build yang sama berbeda sekitar 1% pada median antar-proses, juga Ditolak, sebagaimana mestinya. Jika A/A-mu menghasilkan Diterima atau efek yang mendekati ambang, mesinmu atau alatmu bermasalah: perbaiki sebelum mengukur apa pun.
- Dua `bench` yang dibandingkan harus **dikompilasi dari harness yang sama** dan dijalankan pada **mesin dan kondisi yang sama**, satu demi satu (jangan bersamaan). Jalankan keduanya dalam satu sesi, bukan di hari yang berbeda.
- Kriteria dan ambang ditulis di `BENCHMARK.md` dan di-*commit* sebelum dua pelarian dilakukan. Itu satu-satunya hal yang mencegah ambang bergeser mengikuti hasil.

**M9 — contoh kerja lengkap pada `KvStore`: satu optimasi Diterima, satu Ditolak.** Ini rangkaian yang benar-benar dijalankan penyusun (Dart 3.14.1, AOT, Linux x64 pada mesin virtual, direktori kerja di ext4, bukan tmpfs). **Angka di bawah milik mesin itu dan hanya ilustrasi prosedur**; mesinmu akan berbeda, dan yang kamu ambil adalah urutan langkah dan jenis keputusannya.

**1. Pengamatan dan hipotesis (ditulis sebelum membandingkan).** Pengukuran dasar `checkpoint_100k` menunjukkan sekitar 1,3 detik untuk 100 ribu entri, kira-kira 13 mikrodetik per entri, jauh lebih mahal daripada yang dapat dijelaskan oleh salinan memori. Pembacaan kode `checkpoint` memberi dugaan: tiap rekaman ditulis dengan satu `writeFrom` asinkron. *Hipotesis:* menulis per blok 64 KiB menurunkan waktu secara drastis tanpa menaikkan RSS. Dua kandidat: **O-blok** (kumpulkan rekaman, tulis per blok 64 KiB) dan **O-penuh** (kumpulkan seluruh snapshot di memori, tulis sekali).

**2. Kriteria (ditulis dan di-commit sebelum mengukur kandidat).** Ambang efek 10% pada median antar-proses; CV antar-proses paling banyak 5% dengan `faktorEfek` 5; penjaga RSS puncak toleransi 5%; biaya keterawatan paling banyak 2; seluruh tes hijau. Skor biaya keterawatan: keduanya 1 (butir 4: keadaan penampung dan, untuk O-blok, konstanta ukuran blok yang baru).

```diff
--- a/lib/infra/kv_store.dart
+++ b/lib/infra/kv_store.dart
@@ imports @@
 import 'dart:io';
+import 'dart:typed_data';
@@ KvStore.checkpoint (O-blok) @@
-          for (final (kunci, entri) in salinan) {
-            await raf.writeFrom(kodekanRekaman(Op.put, kunci, entri.nilai, entri.kedaluwarsaMs));
-          }
-          await raf.flush();
+          // kumpulkan rekaman, tulis per blok 64 KiB (bukan satu panggilan asinkron per rekaman)
+          final penampung = BytesBuilder(copy: false);
+          for (final (kunci, entri) in salinan) {
+            penampung.add(kodekanRekaman(Op.put, kunci, entri.nilai, entri.kedaluwarsaMs));
+            if (penampung.length >= 64 * 1024) await raf.writeFrom(penampung.takeBytes());
+          }
+          if (penampung.isNotEmpty) await raf.writeFrom(penampung.takeBytes());
+          await raf.flush();
```

Pada O-penuh, loop yang sama hanya mengumpulkan ke `penampung` tanpa pemeriksaan ukuran, lalu satu `writeFrom(penampung.takeBytes())` sebelum `flush`. Urutan checkpoint yang menjaga kebenaran (tulis sementara, flush, rename, baru pangkas WAL) tidak berubah pada keduanya.

**3. Tes lebih dulu.** `dart analyze` bersih dan seluruh 14 tes 10.2 (termasuk tes model, crash di tiap titik checkpoint, T1, dan T2) hijau pada **kedua** varian. Tanpa itu, kecepatan tak dihitung.

**4. Hasil ukur** (7 proses, 8 sampel per proses, 1 pemanasan; angka per proses adalah median sampel di proses itu):

| Varian | Median antar-proses | Rentang antar-proses | CV antar-proses | RSS puncak (median) |
| --- | --- | --- | --- | --- |
| lama | 1,33 s | 1,23 s sampai 1,42 s | 4,8% | 77 MiB |
| O-blok | 75,9 ms | 73,9 ms sampai 91,8 ms | 7,9% | 78 MiB |
| O-penuh | 79,0 ms | 75,9 ms sampai 111,6 ms | 15,1% | 185 MiB |

**5. Keputusan** (keluaran asli `tool/bandingkan.dart`):

```text
checkpoint_100k: Diterima: efek 94.3% terpisah dan penjaga aman, biaya keterawatan 1, CV 7.9% di atas batas tetapi efek jauh melampaui kebisingan        (O-blok, kode keluar 0)
checkpoint_100k: Ditolak: penjaga RSS puncak memburuk 139.4%, toleransi 5.0%                                                                          (O-penuh, kode keluar 1)
checkpoint_100k: Ditolak: efek 0.0% di bawah ambang 10.0%                                                                                              (uji A/A, kode keluar 1)
```

- **O-blok Diterima** meski CV 7,9% melewati batas 5%: efeknya 94% (lebih dari 17 kali lebih cepat), rentang antar-proses kedua versi sama sekali terpisah (terburuk O-blok 91,8 ms jauh di bawah terbaik lama 1 225 ms), dan efek jauh melampaui lima kali CV. Pengukuran diulang dua kali lagi dengan 9 proses dan 25 sampel; hasilnya konsisten (94,0% dan 94,3%).
- **O-penuh Ditolak oleh penjaga, bukan oleh kecepatan.** Waktunya sama bagusnya, tetapi RSS puncak naik dari 77 ke 185 MiB karena seluruh snapshot menjadi satu penampung besar. Tanpa metrik penjaga, varian ini terlihat menang dan akan lolos.
- **Uji A/A** (versi lama dibandingkan dengan dirinya sendiri) ditolak dengan efek 0,0%: alat tak menghasilkan perbedaan palsu.

**6. Pelajaran dari data nyata: mengapa ada `faktorEfek`.** Versi pertama `putuskan` menjawab *TakTentu* setiap kali CV melewati batas. Pada data di atas, perbaikan 94% yang terpisah total dinyatakan *TakTentu* hanya karena CV 5 sampai 8% (operasi I/O yang berlangsung puluhan milidetik memang bising). Itu cacat rancangan, bukan cacat data: kebisingan hanya relevan bila ia dapat menjelaskan efeknya. Aturan yang berlaku sekarang menilai kebisingan terhadap efek: bila rentang terpisah dan efek paling sedikit `faktorEfek` kali CV, keputusan boleh diambil; bila tidak (efek menengah di tengah kebisingan, atau rentang tumpang tindih), tetap *TakTentu*. Tiga tes menguncinya. Pelajaran umumnya: ketika alatmu menolak kesimpulan yang jelas di depan mata, periksa alatnya, tetapi jangan melonggarkan kriteria setelah melihat hasil; ubah aturan lewat tes, lalu ulangi keputusan pada data yang sama.

**7. Entri untuk `KEPUTUSAN.md` bagian Optimasi: diterima dan ditolak.**

```markdown
## Optimasi: diterima dan ditolak
Kriteria (ditetapkan sebelum mengukur, lihat BENCHMARK.md): ambang efek 10%, CV 5% dengan faktor efek 5, penjaga RSS 5%, biaya keterawatan paling banyak 2, tes hijau.

### O-blok: checkpoint menulis per blok 64 KiB (Diterima)
- Hipotesis: satu writeFrom per rekaman mendominasi waktu checkpoint.
- Hasil: median antar-proses turun dari 1,33 s ke 75,9 ms (efek 94,3%), RSS puncak tak berubah (77 ke 78 MiB). Diulang tiga kali; efek 94,0 sampai 94,3%.
- Biaya keterawatan: 1 (konstanta ukuran blok). Tes: 14 hijau. Urutan tulis, flush, rename, pangkas tak berubah.
- Keputusan: Diterima.

### O-penuh: seluruh snapshot dikumpulkan lalu ditulis sekali (Ditolak)
- Hasil: waktu setara O-blok (79,0 ms), tetapi RSS puncak naik 139,4% (77 ke 185 MiB) melampaui toleransi penjaga 5%.
- Keputusan: Ditolak. Alasan: kecepatan dibeli dengan memori; O-blok mencapai efek yang sama tanpa itu.
```

- Pasangan Diterima dan Ditolak ini memenuhi rubrik 10.1 dengan bukti yang dapat diulang, dan menunjukkan mengapa *Ditolak* bukan kegagalan: ia adalah hasil yang melindungi sumbu lain.
- Perhatikan bahwa hipotesis ditulis *sesudah* pengukuran dasar dan pembacaan kode, tetapi *sebelum* mengukur kandidat. Mengukur dasar lebih dulu memang bagian dari prosedur; yang dilarang adalah mengubah kriteria setelah melihat hasil kandidat.

**M10 — templat `docs/BENCHMARK.md`.** Kolom bertanda `…` kamu isi dari keluaran `bench` dan `bandingkan`; jangan menulis angka dari ingatan atau dari mesin lain.

```markdown
# BENCHMARK: nama-proyek

## Konfigurasi (disalin dari konfigurasi di berkas hasil; tanpa ini angka tak berlaku)
| Hal | Nilai |
| --- | --- |
| SDK Dart | … |
| Mode | AOT (dart compile exe) |
| Mesin | CPU, jumlah inti, RAM, OS |
| Penyimpanan | jenis dan sistem berkas direktori kerja (bukan tmpfs bila menguji durabilitas) |
| Commit lama dan baru | … dan … (pohon kotor: tidak) |
| Proses, sampel, pemanasan | 7, 30, 5 |
| Tanggal (UTC) | … |

## Protokol dan kriteria keputusan (ditetapkan sebelum mengukur)
(salin dari M1 dengan angkamu sendiri dan alasannya)

## Uji A/A (kebisingan dasar)
| Skenario | Hasil A/A | CV antar-proses |
| --- | --- | --- |
| … | Ditolak, efek …% | …% |

## Hasil dasar
| Skenario | min (us) | median (us) | p95 (us) | CV antar-proses | RSS puncak (median, MiB) |
| --- | --- | --- | --- | --- | --- |
| kosong (lantai pengukuran) | … | … | … | … | … |
| … | … | … | … | … | … |

## Hipotesis dan hasil
| # | Hipotesis (tanpa angka, ditulis sebelum mengukur) | Hasil | Cocok? |
| --- | --- | --- | --- |
| H1 | … | … | ya atau tidak |

## Optimasi
### O1: … (Diterima atau Ditolak)
- Perubahan: (tautan commit)
- Metrik utama dan penjaga: lama … baru … perubahan …%
- Biaya keterawatan: … (butir yang menyumbang)
- Tes: hijau (just cek)
- Keluaran bandingkan: (tempel baris keluaran apa adanya)
### O2: … (Ditolak)
(…)

## Ancaman terhadap validitas
- Satu mesin dan satu SDK; beban sintetis yang belum tentu mewakili pemakaian nyata.
- (tambahkan yang spesifik: tmpfs, frekuensi CPU, proses lain, ukuran data)

## Cara mengulang
just bench, lalu jalankan bandingkan seperti di M8.
```

- Templat ini memuat tepat kata yang diperiksa rubrik (`median`, `p95`, `RSS`, `Diterima`, `Ditolak`). Seperti biasa, kata kunci tanpa isi lulus rubrik tetapi gagal tujuannya; yang menilai mutu adalah review manusia.
- Bagian *Ancaman terhadap validitas* wajib spesifik: kalimat generik seperti *hasil dapat berbeda* tak membantu pembaca. Tulis hal yang sungguh mungkin menyesatkan di proyekmu.

**M11 — latihan.**

- **L-U1.** Jalankan uji A/A pada semua skenario proyekmu dan catat kebisingan dasar tiap skenario. Tetapkan ambang efek dan CV *per skenario* dari hasilnya, tulis alasannya, lalu bekukan.
- **L-U2.** Tulis registri skenario untuk proyekmu (M7). Pastikan masukan dibuat di luar operasi yang diukur, hasil dikonsumsi ke `sink`, dan tak ada sampel di bawah 100 mikrodetik.
- **L-U3.** Pilih dua kandidat dari O1 sampai O3 proyekmu. Tulis hipotesisnya tanpa angka, terapkan keduanya di cabang terpisah, pastikan tes hijau, ukur, dan putuskan dengan `bandingkan`. Salah satunya akan Ditolak: itu hasil yang bagus, bukan kegagalan.
- **L-U4.** Tambahkan satu metrik penjaga baru ke harness (misalnya jumlah alokasi atau ukuran berkas keluaran) dan ubah `bandingkan` agar menerimanya. Tulis tes untuk perilaku barunya.
- **L-U5.** Ulangi satu keputusan pada hari yang berbeda atau kondisi mesin yang berbeda (misalnya dengan proses berat lain berjalan). Apakah keputusannya sama? Bila tidak, apa yang sebenarnya diukur?

### D. Opsi Kode Lain untuk Logika yang Sama

| Keputusan | Pilihan (dipilih) | Alternatif | Pertimbangan |
| --- | --- | --- | --- |
| Alat ukur | harness kustom | `package:benchmark_harness`; `hyperfine` untuk CLI | benchmark\_harness melaporkan satu rata-rata per skenario (tanpa median, p95, atau sebaran); hyperfine mengukur proses utuh dari luar |
| Isolasi | satu skenario per proses | semua skenario dalam satu proses | satu proses membuat RSS dan efek urutan saling mencemari; harganya waktu pengukuran lebih lama |
| Persentil | peringkat-terdekat | interpolasi linear | peringkat-terdekat selalu mengembalikan sampel yang teramati; linear lebih halus pada sampel kecil |
| Pembanding | rentang terpisah dan efek melampaui kebisingan | selang kepercayaan bootstrap; uji Mann-Whitney U | bootstrap tak mengandaikan distribusi tetapi lebih rumit dijelaskan; Mann-Whitney menjawab *apakah berbeda* bukan *seberapa besar* |
| Memori | `maxRss` per proses | pengambilan sampel `currentRss`; profil alokasi di DevTools | RSS puncak murah dan jujur tentang biaya sistem; profil alokasi menjawab *siapa* yang mengalokasikan |
| Pewaktu | `Stopwatch` mikrodetik | `DateTime.now()` | `Stopwatch` dirancang untuk mengukur selang; periksa `Stopwatch.frequency` untuk resolusi di platformmu |

**Alternatif 1 — persentil dengan interpolasi linear.** Sudah dikompilasi dan dijalankan; berbeda dari versi peringkat-terdekat pada sampel kecil.

```dart
/// Persentil dengan interpolasi linear: peringkat = p/100 * (n - 1), berbasis nol.
double persentilLinear(List<double> terurut, double p) {
  if (terurut.isEmpty) throw ArgumentError.value(terurut, 'terurut', 'tidak boleh kosong');
  if (p.isNaN || p < 0 || p > 100) throw ArgumentError.value(p, 'p', 'harus di rentang 0..100');
  final peringkat = p * (terurut.length - 1) / 100;
  final bawah = peringkat.floor();
  final atas = peringkat.ceil();
  return terurut[bawah] + (terurut[atas] - terurut[bawah]) * (peringkat - bawah);
}
```

- Pada 1 sampai 20, p95 versi ini 19,05 (di antara sampel ke-19 dan ke-20), sedangkan peringkat-terdekat 19,0; p0 dan p100 tetap terkecil dan terbesar. Pilih satu, **tulis namanya di `BENCHMARK.md`**, dan jangan membandingkan angka dari dua metode.

**Alternatif 2 — selang kepercayaan bootstrap untuk perbaikan.** Mengganti aturan *rentang terpisah* dengan pertanyaan yang lebih langsung: dari data ini, rentang perbaikan median yang masuk akal itu berapa? Sudah dijalankan.

```dart
import 'dart:math';

double _median(List<double> xs) {
  final s = [...xs]..sort();
  final n = s.length;
  return n.isOdd ? s[n ~/ 2] : (s[n ~/ 2 - 1] + s[n ~/ 2]) / 2;
}

/// Selang 95% untuk perbaikan median, 1 - median(baru) / median(lama), dengan sampel ulang.
/// [acak] disuntikkan agar hasilnya dapat diulang.
(double bawah, double atas) selangPerbaikan(List<double> lama, List<double> baru, Random acak, {int ulang = 2000}) {
  List<double> sampelUlang(List<double> xs) => [for (var i = 0; i < xs.length; i++) xs[acak.nextInt(xs.length)]];
  final hasil = <double>[
    for (var i = 0; i < ulang; i++) 1 - _median(sampelUlang(baru)) / _median(sampelUlang(lama)),
  ]..sort();
  return (hasil[(0.025 * ulang).floor()], hasil[(0.975 * ulang).ceil() - 1]);
}
```

- Pada data O-blok di M9 selangnya sekitar 93,7% sampai 94,5%; pada A/A (lama melawan lama) sekitar minus 6,6% sampai 6,2%, yang mencakup nol sebagaimana mestinya. Keputusan *Diterima* berarti seluruh selang berada di atas ambang efek.
- Harganya: 7 proses hanya memberi 7 titik, sehingga selang bootstrap pada sampel sekecil itu optimistis. Itu alasan aturan *rentang terpisah* dipertahankan sebagai syarat utama dan bootstrap sebagai pelengkap.

**Alternatif 3 — `benchmark_harness` untuk pengukuran cepat (belum dijalankan: paket tak terjangkau dari lingkungan penyusun).**

```dart
import 'dart:math';

import 'package:benchmark_harness/benchmark_harness.dart';
import 'package:hidup/domain/papan.dart';

Object? sink;

class LangkahBenchmark extends BenchmarkBase {
  LangkahBenchmark() : super('langkah_200x60');
  late final Papan p;

  @override
  void setup() => p = Papan.acak(200, 60, Random(1));

  @override
  void run() => sink = p.langkah();
}

void main() => LangkahBenchmark().report();
```

- Hasilnya satu angka rata-rata (mikrodetik per `run`) tanpa sebaran, jadi cocok untuk pengecekan kasar atau menyorot regresi besar, tetapi tak cukup untuk keputusan Diterima atau Ditolak yang menuntut median, p95, dan stabilitas antar-proses.

### E. Terminologi Esensial

- **AOT** — kompilasi lebih dulu menjadi kode native (`dart compile exe`); **JIT** — kompilasi saat berjalan (`dart run`), dengan fase pemanasan yang memengaruhi angka.
- **Pemanasan (*warm-up*)** — sampel awal yang dibuang karena dipengaruhi cache, alokasi awal, dan kompilasi.
- **Median**, **p95**, **minimum** — nilai tengah, nilai pada peringkat 95%, dan nilai terkecil. **Peringkat-terdekat** — metode persentil yang mengembalikan sampel nyata.
- **Koefisien variasi (CV)** — simpangan baku dibagi rerata; ukuran kebisingan relatif.
- **RSS (*resident set size*)** — memori fisik yang ditempati proses. **`maxRss`** — titik tertinggi RSS sepanjang umur proses.
- **Uji A/A** — membandingkan versi dengan dirinya sendiri untuk mengukur kebisingan dasar dan memeriksa alat.
- **Metrik penjaga** — sumbu lain yang tak boleh memburuk saat mengoptimasi sumbu utama.
- **Ambang efek**, **rentang terpisah**, **efek melampaui kebisingan** — tiga bagian aturan yang membedakan perbaikan nyata dari kebetulan.
- **TakTentu** — keputusan sah yang berarti *ukur ulang*, bukan *belum diputuskan karena malas*.
- **Pencegahan optimasi kompilator** — mengonsumsi hasil operasi agar tak dibuang sebagai kode mati. **Biaya kerangka** — harga memanggil dan menunggu operasi kosong.
- ***p-hacking*** — menguji banyak kandidat atau kriteria lalu melaporkan hanya yang tampak menang.

### F. Visualisasi (ASCII)

```text
Pipeline pengukuran: satu skenario, banyak proses

 bench jalan NAMA
   │
   ├─ proses PERSIAPAN (terpisah) ─► data master          [RSS persiapan tak mencemari]
   │
   └─ ulangi R kali (R = 7):
        salin data master ─► kerja_i
        proses ANAK i:  RSS awal ─► buat(kerja_i) ─► pemanasan ─► N sampel (Stopwatch) ─► maxRss
        keluaran: satu baris JSON (sampelUs, rssAwalB, rssPuncakB)
   │
   ▼
 median per proses (R angka) ──► ringkasan: min, median, p95, CV antar-proses; RSS puncak per proses
   ▼
 berkas hasil JSON  (+ konfigurasi: SDK, OS, CPU, commit, pohon kotor, parameter)
```

```text
Aliran keputusan putuskan(lama, baru, ...)

 tes hijau? ─ tidak ─► Ditolak
    │ ya
    ▼
 proses cukup (>= 5)? ─ tidak ─► TakTentu
    │ ya
    ▼
 hitung: perbaikan = 1 - median(baru)/median(lama);  terpisah = max(baru) < min(lama);  bising = max(CV)
    ▼
 bising > batas CV?
    ├─ ya ─► (terpisah dan perbaikan >= faktorEfek x bising)? ─ tidak ─► TakTentu
    │                                                           │ ya
    └─ tidak ───────────────────────────────────────────────────┤
                                                                ▼
                          perbaikan < ambang? ─ ya ─► Ditolak
                                │ tidak
                          terpisah? ─ tidak ─► Ditolak
                                │ ya
                          ada penjaga memburuk > toleransi? ─ ya ─► Ditolak
                                │ tidak
                          biaya keterawatan > batas? ─ ya ─► Ditolak
                                │ tidak
                                ▼
                            Diterima
```

```text
Mengapa RSS dan persiapan dipisah proses

 satu proses:   [persiapan 1 juta entri ████████ puncak 400 MiB][ukur buka ▂▂▂]  maxRss = 400 MiB (tercemar)
 dua proses:    [persiapan ... selesai, proses berakhir]  [ukur buka ▂▂▂]          maxRss = hanya milik pengukuran
```

### G. Hubungan dengan Modul Lain

- **Memakai:** Fase 6 (konsep pengukuran dan profil), Fase 8 (kemurnian fungsi memudahkan pengukuran; properti dan tes menjaga kebenaran tiap kandidat), Fase 9 (domain murni yang dapat diukur terpisah dari I/O), serta 10.1 (rubrik BENCHMARK.md dan KEPUTUSAN.md), 10.2 dan 10.3 (rencana ukur dan kandidat O1 sampai O3 tiap proyek).
- **Prasyarat bagi:** 10.5 (evaluasi diri menilai apakah keputusan optimasimu berbasis bukti yang dapat diulang).
- **Dikembangkan di:** modul kinerja dan observabilitas lanjutan (profil alokasi, pengukuran di produksi) bila dibuat.

### H. Tips & Praktik Terbaik

- Tulis pertanyaan, hipotesis, dan kriteria di `BENCHMARK.md` lalu *commit* **sebelum** mengukur kandidat. Itu satu-satunya hal yang mencegah kriteria bergeser mengikuti hasil.
- Ukur dasar dulu dan baca hasilnya dengan teliti: pengukuran dasar `checkpoint` di M9 sendiri yang menunjukkan di mana waktunya habis. Mengoptimasi tanpa mengetahui di mana waktu habis hampir selalu salah sasaran.
- Jalankan uji A/A pada mesinmu sebelum percaya pada ambang apa pun, dan ulangi bila kondisi mesin berubah (daya, suhu, proses lain).
- Jalankan dua versi yang dibandingkan **dalam satu sesi, satu per satu**, dengan harness yang dikompilasi dari kode yang sama. Hindari membandingkan angka dari hari atau mesin yang berbeda.
- Pilih direktori kerja di disk sungguhan untuk skenario berkas, dan catat sistem berkasnya. `tmpfs` membuat durabilitas tampak gratis.
- Tutup aplikasi berat, sambungkan daya, dan jangan mengubah pengaturan frekuensi CPU di tengah sesi. Pada Linux, mode performa pada penata frekuensi CPU mengurangi kebisingan; catat bila kamu mengubahnya.
- Tolak kandidat lewat metrik penjaga tanpa ragu: kecepatan yang dibeli dengan memori adalah pengorbanan sumbu yang harus tertulis, bukan kemenangan.
- Jangan mengoptimasi apa yang memang harus lambat (KDF pada Proyek 4). Mengukur dan melaporkannya sebagai biaya sengaja lebih jujur daripada mempercepatnya.
- Laporkan kandidat yang Ditolak sama lengkapnya dengan yang Diterima; keduanya adalah bukti.

### I. Potensi Kesalahan Umum & Solusi

| Kesalahan | Gejala | Solusi |
| --- | --- | --- |
| Mengukur dengan `dart run` (JIT) | angka bercampur dengan perilaku kompilasi dan tak mewakili produksi | kompilasi dengan `dart compile exe`; pagar AOT di harness |
| Mengira `return` dari `main` menjadi kode keluar | skrip dan CI selalu melihat kode 0 walau program menolak | atur `exitCode` atau panggil `exit()`; temuan nyata saat harness ini dijalankan |
| Skenario terlalu cepat | median 0 mikrodetik dan pembagian dengan nol di pembanding | naikkan `operasiPerSampel` hingga sampel paling sedikit 100 mikrodetik |
| Persiapan data dalam proses pengukuran | RSS puncak memuat puncak persiapan | `siapkanData` di proses terpisah |
| Direktori kerja di `tmpfs` | skenario durabel tampak sangat cepat | pakai disk sungguhan (`--kerja`) dan catat sistem berkasnya |
| Hasil operasi tak dipakai | kompilator membuang komputasi dan waktu mendekati nol | konsumsi hasil ke `sink` |
| Mengubah kriteria setelah melihat hasil | pemenang yang disukai selalu menang | tulis dan *commit* kriteria sebelum mengukur; ubah aturan lewat tes lalu ulangi keputusan |
| Menolak efek raksasa karena CV melewati batas | perbaikan 94% yang jelas dinyatakan TakTentu | nilai kebisingan terhadap efek (`faktorEfek`), bukan sebagai pagar mutlak |
| Menerima efek tipis di tengah kebisingan | optimasi yang tak nyata lolos | rentang terpisah dan efek melampaui kebisingan; uji A/A |
| Tanpa metrik penjaga | kecepatan dibeli dengan memori tanpa disadari | penjaga RSS (dan metrik lain bila relevan) |
| Menguji banyak kandidat dan melaporkan pemenang saja | *p-hacking* | laporkan semua kandidat yang diuji, termasuk yang Ditolak |
| Membandingkan build dari harness berbeda | selisih berasal dari alat, bukan dari kode | harness di-*commit* sebelum optimasi dan dikompilasi dari sumber yang sama |
| Tes tak dijalankan pada kandidat | kecepatan dibeli dengan kebenaran | `--tes-hijau` wajib diberikan sadar; tes dijalankan pada tiap kandidat |
| Mengoptimasi KDF | keamanan melemah | KDF sengaja lambat; ukur dan laporkan sebagai biaya |

### J. Sumber Referensi

- Dart, **✔** `ProcessInfo` (`maxRss`: titik tertinggi RSS proses, dalam byte; `currentRss`): https://api.dart.dev/dart-io/ProcessInfo-class.html
- Paket, **✔** `benchmark_harness` (`BenchmarkBase`: `setup`, `run`, `teardown`, `measure` menghasilkan skor rata-rata; mendukung mode AOT): https://pub.dev/documentation/benchmark\_harness/latest/
- Dart: `dart compile` (executable AOT): https://dart.dev/tools/dart-compile · `Stopwatch`: https://api.dart.dev/dart-core/Stopwatch-class.html
- Alat eksternal: `hyperfine`: https://github.com/sharkdp/hyperfine
- Bacaan metodologi (cari judulnya): Georges, Buytaert, dan Eeckhout, *Statistically Rigorous Java Performance Evaluation* (OOPSLA 2007); Mytkowicz dkk., *Producing Wrong Data Without Doing Anything Obviously Wrong!* (ASPLOS 2009).
- Ditandai **✔** hanya halaman yang terbuka di sesi penyusunan (25 November 2026). Tautan dan judul lain diambil dari ingatan dan belum diverifikasi. Perilaku `Stopwatch` pada platformmu (resolusi, jam monotonik) perlu dicek lewat `Stopwatch.frequency` dan dokumentasinya.

**Kriteria selesai Modul 10.4.** Kamu selesai bila:

1. `docs/BENCHMARK.md` memuat konfigurasi lengkap (SDK, mode AOT, mesin, penyimpanan, commit lama dan baru, proses, sampel, pemanasan), dan bagian *Protokol dan kriteria keputusan* ada di commit yang **lebih awal** daripada commit hasil;
2. uji A/A sudah dijalankan dan kebisingan dasar tiap skenario tercatat, termasuk skenario `kosong` sebagai lantai pengukuran;
3. tabel hasil dasar memuat min, median, p95, CV antar-proses, dan RSS puncak, tanpa sampel di bawah 100 mikrodetik yang diabaikan;
4. sekurang-kurangnya **satu optimasi Diterima dan satu Ditolak**, masing-masing dengan keluaran `bandingkan` yang ditempel apa adanya, biaya keterawatan beserta butir penyumbangnya, dan bukti tes hijau; bagian *Optimasi: diterima dan ditolak* di `KEPUTUSAN.md` terisi dari sana;
5. `lib/ukur/` beserta tesnya lulus lewat `just cek`, dan harness dikompilasi dari commit yang sama untuk kedua versi;
6. *Ancaman terhadap validitas* ditulis spesifik untuk proyekmu, bukan kalimat generik.

---

## 10.5 Evaluasi Diri Akhir dan Jalur Kembali (TAMBAHAN)

*Motivasi: menilai diri sendiri adalah keterampilan yang paling mudah dikira sudah dikuasai. Modul ini membuatnya prosedur yang dapat diperiksa: skor menilai bukti, bukan usaha, dan skor yang rendah punya jalan pulang yang konkret.*

> **Mengapa ditambahkan.** Audit mencatat bahwa evaluasi diri akhir hanya berupa imbauan: tanpa skala, tanpa protokol, dan tanpa tindak lanjut bila hasilnya buruk. Rubrik mesin di 10.1 hanya memeriksa **keberadaan** bukti; mutunya dinilai manusia. Modul ini menambahkan skala 0 sampai 3 dengan jangkar yang jelas untuk tujuh sumbu, protokol 45 menit, pertahanan lisan, alat yang menghitung tingkat dan menunjuk jalur kembali, dan penilaian contoh atas proyek rujukan agar skalamu terkalibrasi.

> **Status verifikasi kode.** Alat evaluasi (`lib/evaluasi/`, `tool/evaluasi_diri.dart`) sudah dikompilasi dan dijalankan oleh penyusun dengan Dart 3.14.1: `dart analyze` bersih di bawah tiga mode strict, 14 tes lulus (dengan shim pengganti `package:test`, seperti di 10.4), dan keluaran nyata `tool/cek_rubrik.dart` dipakai untuk menguji pembatasan skor oleh butir mesin. Penilaian proyek rujukan di bagian C adalah penilaian penyusun atas proyek sebagaimana dikerjakan di 10.2 sampai 10.4, bukan atas repositori yang benar-benar ada, dan diberi label demikian.

**Struktur pembelajaran (mini daftar isi):** (1) mengapa penilaian diri cenderung bengkok · (2) tujuh sumbu dan skala 0 sampai 3 dengan jangkar · (3) protokol 45 menit · (4) alat `evaluasi_diri` dan batas yang dipasang butir mesin · (5) pertahanan lisan dan bank pertanyaan · (6) kalibrasi: menilai proyek rujukan · (7) jalur kembali · (8) retrospektif dan penutup fase.

**Isi modul:** A Deskripsi · B Konsep & filosofi · C Sintaks & contoh · D Opsi lain · E Terminologi · F Diagram · G Hubungan modul · H Tips · I Kesalahan umum · J Referensi

### A. Deskripsi Konkret & Peran dalam Kurikulum

Modul ini menutup Fase 10 dengan satu keluaran: berkas `docs/EVALUASI.md` yang berisi skor tujuh sumbu, bukti yang ditunjuk untuk tiap skor, alasan singkat, dan ringkasan pertahanan lisan; ditambah daftar jalur kembali untuk setiap sumbu yang masih lemah. Perannya bukan memberi nilai, melainkan memberi **arah**: sumbu mana yang perlu diulang, di modul mana, dengan latihan apa, dan bukti apa yang membuktikan sumbu itu kini layak dinilai ulang.

### B. Konsep Kunci & Filosofi Mendalam

- **Mengapa penilaian diri bengkok.** Orang cenderung menilai *usaha* (berapa lama aku mengerjakannya), *niat* (aku tahu seharusnya begitu), atau *keakraban* (kodenya terasa familier) sebagai kemampuan. Ditambah hukum Goodhart: ukuran yang menjadi target berhenti menjadi ukuran yang baik. Penawarnya satu aturan: **satu skor, satu artefak yang dapat ditunjuk**. Skor tanpa bukti yang dapat dibuka orang lain tak berlaku.
- **Jangkar skala 0 sampai 3 (berlaku untuk semua sumbu).** **0**: tak ada bukti, atau klaim tanpa artefak. **1**: artefak ada tetapi hanya menutup kasus mudah, atau tak dapat diulang orang lain. **2**: bukti dapat diulang dan menutup kasus utama; celah yang diketahui tercatat. **3**: bukti dapat diulang, **independen** dari kode yang dinilai (oracle, uji mutasi, uji A/A, atau review orang lain), menutup kasus tepi, dan kamu pernah menemukan masalah nyata dengannya; celah yang tersisa tertulis beserta alasan menerimanya.
- **Mulai dari 0 dan naik hanya dengan bukti.** Memulai dari 3 dan menurunkan saat ragu menghasilkan nilai yang lebih tinggi pada orang yang sama; arahnya mengubah hasil.
- **Mesin membatasi, manusia menaikkan, tetapi tak melampaui mesin.** Bila `cek_rubrik.dart` melaporkan butir yang gagal untuk sebuah sumbu, skor sumbu itu tak boleh 3 (dibatasi menjadi 2). Mesin tak pernah menaikkan skor. Efisiensi berbagi butir mesin dengan kecepatan.
- **Tujuh sumbu, dengan jangkar khusus:**

| Sumbu | Skor 3 berarti | Skor 1 sering berarti | Artefak yang ditunjuk |
| --- | --- | --- | --- |
| Kebenaran | tiap invarian di SPEC punya tes; ada oracle atau acuan independen, properti, dan fuzz; uji mutasi manual membunuh bug yang disisipkan; kamu pernah menemukan bug dengan tes | hanya tes contoh (kasus senang); oracle memakai kode yang sama dengan yang diuji | `SPEC.md`, `test/`, tabel mutasi di jurnal |
| Keamanan | model ancaman dengan kolom Bukti terisi jujur; masukan tak tepercaya divalidasi dan di-fuzz; dependensi dikunci; residual tertulis | model ancaman ada tetapi kolom Bukti kosong atau generik; batas hanya di dokumen | `ANCAMAN.md`, tes fuzz, `pubspec.lock` |
| Ketahanan | kegagalan di tiap titik penting disimulasikan dan keadaan sesudahnya dibuktikan; kegagalan I/O terisolasi | hanya jalur bahagia; pemulihan dikerjakan tetapi tak pernah diuji | tes crash dan tes pemulihan |
| Kecepatan | harness AOT, uji A/A, hipotesis, dan keputusan dengan kriteria tertulis sebelum mengukur; ada yang Diterima dan Ditolak | satu angka dari `dart run`; tanpa A/A; kriteria ditulis sesudah melihat hasil | `BENCHMARK.md`, keluaran `bandingkan` |
| Efisiensi | RSS puncak diukur dengan persiapan terpisah; pengorbanan memori tertulis dengan angka; ada penjaga | memori terasa cukup | RSS di `BENCHMARK.md`, `KEPUTUSAN.md` |
| Keterawatan | domain murni; keputusan dengan kondisi tinjau ulang; tiga skenario perubahan ditelusuri; tiga mode strict dan analisis bersih | semua di satu berkas; keputusan tak tertulis | `KEPUTUSAN.md`, struktur `lib/` |
| Kebiasaan belajar | jurnal dengan lima galat nyata atau lebih beserta tes regresi; jadwal dijalankan; kamu mengubah cara kerja karena jurnal | jurnal berisi ringkasan umum atau diisi di akhir | `JURNAL_GALAT.md` |

- **Tingkat dihitung dari aturan, bukan perasaan.** **Mahir**: total paling sedikit 18 dari 21 dan semua sumbu paling sedikit 2. **Cakap**: total paling sedikit 15, Kebenaran paling sedikit 2, dan tak ada sumbu bernilai 0. **Berkembang**: total paling sedikit 10. **Perlu mengulang**: di bawahnya. Kebenaran tak dapat ditawar: total tinggi dengan Kebenaran 1 tak pernah Cakap.
- **Kejujuran tentang celah materi.** Pada Proyek 1 dan 4, skor Keamanan 3 tak dapat dicapai sebelum Fase Keamanan dibuat; skor 2 adalah batas jujur, dan kekurangan itu dicatat, bukan ditutup dengan centang.
- **Jalur kembali bukan hukuman.** Sumbu dengan skor efektif 0 atau 1 mendapat satu jalur: modul yang ditinjau ulang, latihan perbaikan yang konkret, dan bukti yang membuktikan perbaikannya. Setelah latihan, nilai ulang sumbu itu saja; dua putaran biasanya cukup.
- **Skor boleh turun setelah pertahanan lisan, tak boleh naik tanpa bukti baru.** Aturan satu arah ini mencegah menaikkan skor dengan kemampuan berbicara.
- **Dampak desain.** Tanpa jangkar, skor berarti perasaan. Tanpa batas dari mesin, skor tinggi dapat berdiri di atas centang kosong. Tanpa jalur kembali, skor rendah hanyalah vonis.

### C. Sintaks Dasar & Contoh Inti Implementasi

**E1 — protokol 45 menit.** Jalankan dalam satu sesi, tanpa menyunting kode di tengahnya. Menyunting kode saat menilai adalah cara paling halus untuk menilai usaha, bukan bukti.

| Langkah | Durasi | Keluaran |
| --- | --- | --- |
| 1. Mesin | 5 menit | `just cek`; simpan keluaran rubrik ke `build/rubrik.txt` (`dart run tool/cek_rubrik.dart > build/rubrik.txt`); catat butir yang GAGAL |
| 2. Skor | 15 menit | tabel `docs/EVALUASI.md` terisi: skor, bukti (berkas yang dapat dibuka), alasan satu sampai dua kalimat; mulai dari 0 dan naik hanya bila dapat menunjuk artefak |
| 3. Pertahanan lisan | 20 menit | jawab dua pertanyaan tiap sumbu (bank pertanyaan di E4), direkam atau bersama rekan; skor boleh turun, tak boleh naik tanpa bukti baru |
| 4. Alat dan jalur kembali | 5 menit | `dart run tool/evaluasi_diri.dart docs/EVALUASI.md --rubrik=build/rubrik.txt`; salin jalur kembali untuk sumbu yang lemah ke jadwalmu |

Opsional tetapi sangat dianjurkan: **review sejawat** 30 menit, ketika orang lain mengisi tabel yang sama atas proyekmu tanpa melihat tabelmu, lalu kalian membandingkan selisih skor. Selisih dua poin atau lebih pada satu sumbu hampir selalu menunjuk bukti yang tak dapat dibaca orang lain.

**E2 — berkas `docs/EVALUASI.md`.** Alat membaca hanya bagian `## Skor`; bagian lain bebas.

```markdown
# Evaluasi Diri Akhir: nama-proyek

## Konteks
(proyek, tanggal, commit yang dinilai, jam nyata dibandingkan perkiraan)

## Skor
| Sumbu | Skor (0-3) | Bukti | Alasan |
| --- | --- | --- | --- |
| Kebenaran | 0 | berkas atau tautan | paling sedikit 20 karakter yang menjelaskan mengapa skor ini |
| Keamanan | 0 | | |
| Ketahanan | 0 | | |
| Kecepatan | 0 | | |
| Efisiensi | 0 | | |
| Keterawatan | 0 | | |
| Kebiasaan belajar | 0 | | |

## Pertahanan lisan
(ringkasan jawabanmu atas pertanyaan tiap sumbu, dan skor yang turun karenanya)

## Jalur kembali
(salin dari keluaran alat; beri tenggat)
```

**E3 — alat: rubrik sebagai kode.** Pembacaan tabel, pembatasan oleh butir mesin, dan penentuan tingkat adalah fungsi murni yang dites; CLI hanyalah pembungkus tipis.

```dart
// lib/evaluasi/rubrik.dart
/// Tujuh sumbu yang dinilai pada evaluasi diri akhir.
enum Sumbu {
  kebenaran('Kebenaran'),
  keamanan('Keamanan'),
  ketahanan('Ketahanan'),
  kecepatan('Kecepatan'),
  efisiensi('Efisiensi'),
  keterawatan('Keterawatan'),
  kebiasaan('Kebiasaan belajar');

  const Sumbu(this.label);
  final String label;

  /// Kunci yang dipakai tool/cek_rubrik.dart; efisiensi berbagi butir mesin dengan kecepatan.
  String get kunciMesin => this == efisiensi ? 'kecepatan' : name;

  static Sumbu? dariLabel(String teks) {
    final t = teks.trim().toLowerCase();
    for (final s in values) {
      if (s.label.toLowerCase() == t) return s;
    }
    return null;
  }
}

final class Skor {
  const Skor(this.sumbu, this.nilai, this.bukti, this.alasan);
  final Sumbu sumbu;
  final int nilai; // 0..3
  final String bukti;
  final String alasan;
}

const int alasanMinimum = 20;
const Set<String> _buktiKosong = {'', '-', '...', '…', 'todo', 'tbd'};

String? _ambilBagian(String markdown, String judul) {
  final baris = markdown.split('\n');
  final awal = baris.indexWhere((b) => b.trim().toLowerCase() == '## ${judul.toLowerCase()}');
  if (awal < 0) return null;
  final akhir = baris.indexWhere((b) => b.startsWith('## '), awal + 1);
  return baris.sublist(awal + 1, akhir < 0 ? baris.length : akhir).join('\n');
}

List<String> _sel(String baris) {
  final t = baris.trim();
  final isi = t.substring(1, t.endsWith('|') ? t.length - 1 : t.length);
  return isi.split('|').map((s) => s.trim()).toList();
}

/// Membaca tabel pada bagian "## Skor": kolom Sumbu, Skor (0-3), Bukti, Alasan.
/// Mengembalikan skor yang valid dan daftar masalah (kosong bila berkas layak dinilai).
({List<Skor> skor, List<String> masalah}) bacaEvaluasi(String markdown) {
  final masalah = <String>[];
  final skor = <Skor>[];
  final bagian = _ambilBagian(markdown, 'Skor');
  if (bagian == null) return (skor: skor, masalah: const ['bagian "## Skor" tidak ditemukan']);

  for (final baris in bagian.split('\n')) {
    if (!baris.trim().startsWith('|')) continue;
    final sel = _sel(baris);
    if (sel.isEmpty || sel.first.toLowerCase() == 'sumbu' || sel.first.startsWith('-')) continue;
    if (sel.length != 4) {
      masalah.add('baris tak berkolom empat: $baris');
      continue;
    }
    final sumbu = Sumbu.dariLabel(sel[0]);
    if (sumbu == null) {
      masalah.add('sumbu tak dikenal: ${sel[0]}');
      continue;
    }
    final nilai = int.tryParse(sel[1]);
    if (nilai == null || nilai < 0 || nilai > 3) {
      masalah.add('${sumbu.label}: skor harus bilangan bulat 0 sampai 3, bukan "${sel[1]}"');
      continue;
    }
    if (nilai >= 1 && _buktiKosong.contains(sel[2].toLowerCase())) {
      masalah.add('${sumbu.label}: skor $nilai tanpa bukti');
    }
    if (sel[3].length < alasanMinimum) {
      masalah.add('${sumbu.label}: alasan kurang dari $alasanMinimum karakter');
    }
    if (skor.any((s) => s.sumbu == sumbu)) {
      masalah.add('${sumbu.label}: muncul lebih dari sekali');
      continue;
    }
    skor.add(Skor(sumbu, nilai, sel[2], sel[3]));
  }
  for (final s in Sumbu.values) {
    if (!skor.any((x) => x.sumbu == s)) masalah.add('${s.label}: belum dinilai');
  }
  return (skor: skor, masalah: masalah);
}

enum Tingkat { mahir, cakap, berkembang, perluMengulang }

final class Penilaian {
  const Penilaian({
    required this.efektif,
    required this.dibatasi,
    required this.total,
    required this.tingkat,
    required this.jalurKembali,
  });

  /// Skor setelah dibatasi butir mesin yang gagal.
  final Map<Sumbu, int> efektif;

  /// Sumbu yang skornya diturunkan menjadi 2 karena ada butir mesin yang gagal.
  final List<Sumbu> dibatasi;
  final int total;
  final Tingkat tingkat;

  /// Sumbu dengan skor efektif 0 atau 1: wajib ditinjau lewat jalur kembali.
  final List<Sumbu> jalurKembali;
}

/// [sumbuMesinGagal]: kunci sumbu dari butir GAGAL pada keluaran tool/cek_rubrik.dart.
/// Aturan: sumbu yang butir mesinnya gagal tak boleh bernilai 3 (dibatasi menjadi 2).
Penilaian nilai(List<Skor> skor, {Set<String> sumbuMesinGagal = const {}}) {
  final efektif = <Sumbu, int>{};
  final dibatasi = <Sumbu>[];
  for (final s in skor) {
    var n = s.nilai;
    if (n > 2 && sumbuMesinGagal.contains(s.sumbu.kunciMesin)) {
      n = 2;
      dibatasi.add(s.sumbu);
    }
    efektif[s.sumbu] = n;
  }
  final total = efektif.values.fold(0, (a, b) => a + b);
  final kebenaran = efektif[Sumbu.kebenaran] ?? 0;
  final adaNol = efektif.values.any((n) => n == 0);
  final semuaDuaKeAtas = efektif.values.every((n) => n >= 2);

  final Tingkat tingkat;
  if (total >= 18 && semuaDuaKeAtas) {
    tingkat = Tingkat.mahir;
  } else if (total >= 15 && kebenaran >= 2 && !adaNol) {
    tingkat = Tingkat.cakap;
  } else if (total >= 10) {
    tingkat = Tingkat.berkembang;
  } else {
    tingkat = Tingkat.perluMengulang;
  }
  return Penilaian(
    efektif: efektif,
    dibatasi: dibatasi,
    total: total,
    tingkat: tingkat,
    jalurKembali: [for (final s in Sumbu.values) if ((efektif[s] ?? 0) <= 1) s],
  );
}

/// Membaca keluaran tool/cek_rubrik.dart dan mengembalikan kunci sumbu yang memiliki butir GAGAL.
Set<String> sumbuGagalDariKeluaran(String keluaran) => {
      for (final m in RegExp(r'^GAGAL\s+(\w+)', multiLine: true).allMatches(keluaran)) m.group(1) ?? '',
    }..remove('');
```

```dart
// lib/evaluasi/jalur_kembali.dart
import 'rubrik.dart';

final class Jalur {
  const Jalur({required this.modul, required this.latihan, required this.buktiUlang});

  /// Modul yang ditinjau ulang (nomor mengikuti materi, bukan kurikulum).
  final String modul;

  /// Latihan perbaikan yang konkret dan dapat diperiksa.
  final String latihan;

  /// Bukti yang membuktikan sumbu itu kini layak dinilai ulang.
  final String buktiUlang;
}

const Map<Sumbu, Jalur> jalurKembali = {
  Sumbu.kebenaran: Jalur(
    modul: 'Fase 8 (properti, oracle, uji diferensial, mutasi); Fase 3 dan 4 (model tipe)',
    latihan: 'Sisipkan tiga bug sengaja ke kode domain (tukar operator, hapus pemeriksaan batas, balik urutan). '
        'Tiap bug harus membuat sekurangnya satu tes gagal; tulis tes baru untuk bug yang lolos.',
    buktiUlang: 'tabel mutasi di JURNAL_GALAT.md: bug, tes yang membunuhnya',
  ),
  Sumbu.keamanan: Jalur(
    modul: 'Fase Keamanan (belum dibuat); sementara 10.1 (model ancaman), 9.1 (batas dan validasi di tepi), Fase 8 (fuzz)',
    latihan: 'Tulis ulang ANCAMAN.md dengan sepuluh baris ancaman; isi kolom Bukti dengan berkas tes yang ada atau tandai '
        'menunggu; tambahkan satu tes fuzz pada pembaca masukan tak tepercaya.',
    buktiUlang: 'tak ada baris Bukti kosong tanpa penanda menunggu; satu tes fuzz hijau',
  ),
  Sumbu.ketahanan: Jalur(
    modul: 'Fase 5 (galat dan ketahanan); Fase 7 (asinkron, pembatalan); 10.2 (WAL dan crash)',
    latihan: 'Pilih tiga titik tempat proses dapat mati (sebelum tulis, di tengah tulis, sebelum rename). Simulasikan '
        'tiap titik dengan berkas buatan tangan dan tulis tes pemulihan yang menegaskan keadaan setelah buka ulang.',
    buktiUlang: 'tiga tes crash hijau, masing-masing menyebut titiknya',
  ),
  Sumbu.kecepatan: Jalur(
    modul: 'Fase 6 (kinerja); 10.4 (harness AOT dan keputusan optimasi)',
    latihan: 'Jalankan uji A/A, ukur dasar skenario utamamu, tulis satu hipotesis tanpa angka, lalu putuskan satu '
        'optimasi dengan bandingkan.',
    buktiUlang: 'BENCHMARK.md memuat A/A, tabel dasar, dan satu keputusan dengan keluaran bandingkan',
  ),
  Sumbu.efisiensi: Jalur(
    modul: 'Fase 6 (memori dan alokasi); 10.4 (isolasi proses untuk RSS)',
    latihan: 'Ukur RSS puncak dan kenaikannya untuk skenario terberatmu dengan persiapan di proses terpisah; tulis satu '
        'paragraf tentang pengorbanan memori yang kamu terima dan alasannya.',
    buktiUlang: 'tabel RSS di BENCHMARK.md dan paragraf pengorbanan di KEPUTUSAN.md',
  ),
  Sumbu.keterawatan: Jalur(
    modul: 'Fase 9 (arsitektur, port dan adaptor); 10.1 (Catatan Keputusan Desain)',
    latihan: 'Tulis tiga skenario perubahan (tambah fitur, ganti penyimpanan, ganti pustaka) dan telusuri berkas apa saja '
        'yang berubah; refaktor satu ketergantungan yang menyebar menjadi satu port.',
    buktiUlang: 'KEPUTUSAN.md memuat tiga skenario dan satu keputusan dengan kondisi tinjau ulang',
  ),
  Sumbu.kebiasaan: Jalur(
    modul: '10.1 (jurnal galat dan jadwal enam minggu)',
    latihan: 'Tulis ulang JURNAL_GALAT.md dengan kolom gejala, penyebab, tes regresi, dan pelajaran untuk sekurangnya '
        'lima galat nyata dari proyekmu.',
    buktiUlang: 'lima entri bertanggal; tiap entri menunjuk satu tes regresi',
  ),
};
```

```dart
// tool/evaluasi_diri.dart
import 'dart:io';

import 'package:kv_wal/evaluasi/jalur_kembali.dart';
import 'package:kv_wal/evaluasi/rubrik.dart';

/// dart run tool/evaluasi_diri.dart [docs/EVALUASI.md] [--rubrik=build/rubrik.txt]
///   build/rubrik.txt = keluaran dart run tool/cek_rubrik.dart; butir GAGAL membatasi skor sumbunya menjadi 2.
/// Kode keluar: 0 tingkat Cakap atau Mahir; 1 di bawahnya; 64 berkas belum layak dinilai.
void main(List<String> args) {
  exitCode = _utama(args);
}

String? _opsi(List<String> args, String kunci) {
  for (final a in args) {
    if (a.startsWith('--$kunci=')) return a.substring(kunci.length + 3);
  }
  return null;
}

String _label(Tingkat t) => switch (t) {
      Tingkat.mahir => 'Mahir',
      Tingkat.cakap => 'Cakap',
      Tingkat.berkembang => 'Berkembang',
      Tingkat.perluMengulang => 'Perlu mengulang',
    };

int _utama(List<String> args) {
  final berkas = args.firstWhere((a) => !a.startsWith('--'), orElse: () => 'docs/EVALUASI.md');
  final f = File(berkas);
  if (!f.existsSync()) {
    stderr.writeln('evaluasi_diri: $berkas tidak ditemukan');
    return 64;
  }
  final (:skor, :masalah) = bacaEvaluasi(f.readAsStringSync());
  if (masalah.isNotEmpty) {
    stderr.writeln('Berkas belum layak dinilai:');
    for (final m in masalah) {
      stderr.writeln('  - $m');
    }
    return 64;
  }

  var gagalMesin = <String>{};
  final berkasMesin = _opsi(args, 'rubrik');
  if (berkasMesin != null) {
    final m = File(berkasMesin);
    if (!m.existsSync()) {
      stderr.writeln('evaluasi_diri: $berkasMesin tidak ditemukan');
      return 64;
    }
    gagalMesin = sumbuGagalDariKeluaran(m.readAsStringSync());
  }

  final p = nilai(skor, sumbuMesinGagal: gagalMesin);
  stdout.writeln('${'Sumbu'.padRight(18)} Skor  Efektif');
  for (final s in skor) {
    final e = p.efektif[s.sumbu] ?? 0;
    final tanda = p.dibatasi.contains(s.sumbu) ? '  (dibatasi butir mesin yang gagal)' : '';
    stdout.writeln('${s.sumbu.label.padRight(18)} ${'${s.nilai}'.padLeft(4)}  ${'$e'.padLeft(7)}$tanda');
  }
  stdout.writeln('\nTotal: ${p.total}/21   Tingkat: ${_label(p.tingkat)}');
  if (p.jalurKembali.isNotEmpty) {
    stdout.writeln('\nJalur kembali (skor efektif 0 atau 1):');
    for (final s in p.jalurKembali) {
      final j = jalurKembali[s];
      if (j == null) continue;
      stdout.writeln('- ${s.label}\n    modul   : ${j.modul}\n    latihan : ${j.latihan}\n    bukti   : ${j.buktiUlang}');
    }
  }
  stdout.writeln('\nCatatan: skor adalah penilaianmu; mutu penalaran dinilai di review dan pertahanan lisan (10.5).');
  return switch (p.tingkat) {
    Tingkat.mahir || Tingkat.cakap => 0,
    _ => 1,
  };
}
```

- **Pembacaan tabel yang cerewet itu disengaja.** Skor positif tanpa bukti, alasan di bawah 20 karakter, sumbu ganda, dan sumbu yang belum dinilai semuanya ditolak dengan pesan spesifik (kode keluar 64): berkas yang belum layak dinilai tak boleh menghasilkan tingkat. Skor 0 tanpa bukti sah, karena *tak ada bukti* adalah isi skor 0.
- Alat hanya memeriksa **bentuk** penilaian, bukan kebenaran isinya. Itu sebabnya catatan di akhir keluaran mengingatkan bahwa mutu penalaran dinilai di review dan pertahanan lisan, sama seperti catatan di `cek_rubrik.dart`.
- `sumbuGagalDariKeluaran` membaca baris `GAGAL  <sumbu>` dari keluaran `cek_rubrik.dart` apa adanya (diuji pada keluaran nyata skrip itu), sehingga pembatasan oleh mesin tak butuh format perantara. Nilai balik `main` diabaikan Dart, jadi kode keluar lagi-lagi diatur lewat `exitCode`.
- Tipe `Penilaian` memisahkan skor yang kamu tulis (`Skor.nilai`) dari skor **efektif**: keduanya dilaporkan, sehingga pembatasan oleh mesin terlihat, tidak diam-diam mengubah angka.

```dart
// test/rubrik_test.dart
import 'package:kv_wal/evaluasi/jalur_kembali.dart';
import 'package:kv_wal/evaluasi/rubrik.dart';
import 'package:test/test.dart';

const _alasan = 'alasan yang cukup panjang untuk lolos';

String _tabel(Map<Sumbu, int> nilai, {String bukti = 'test/x_test.dart'}) {
  final b = StringBuffer('# Evaluasi\n\n## Skor\n| Sumbu | Skor (0-3) | Bukti | Alasan |\n| --- | --- | --- | --- |\n');
  for (final e in nilai.entries) {
    b.writeln('| ${e.key.label} | ${e.value} | $bukti | $_alasan |');
  }
  b.writeln('\n## Pertahanan lisan\n| Sumbu | Skor | Bukti | Alasan |\n| Kebenaran | 9 | x | y |');
  return b.toString();
}

Map<Sumbu, int> _semua(int n) => {for (final s in Sumbu.values) s: n};

List<Skor> _skor(Map<Sumbu, int> nilai) => bacaEvaluasi(_tabel(nilai)).skor;

void main() {
  group('bacaEvaluasi', () {
    test('tabel lengkap terbaca tanpa masalah, dan bagian lain diabaikan', () {
      final h = bacaEvaluasi(_tabel(_semua(2)));
      expect(h.masalah, isEmpty);
      expect(h.skor.length, 7);
    });

    test('bagian Skor tak ada dilaporkan', () {
      expect(bacaEvaluasi('# kosong').masalah, hasLength(1));
    });

    test('skor di luar 0..3 atau bukan bilangan ditolak', () {
      final peta = _semua(2);
      final md = _tabel(peta).replaceFirst('| Kebenaran | 2 |', '| Kebenaran | 4 |');
      expect(bacaEvaluasi(md).masalah.any((m) => m.contains('Kebenaran')), isTrue);
      final md2 = _tabel(peta).replaceFirst('| Kebenaran | 2 |', '| Kebenaran | baik |');
      expect(bacaEvaluasi(md2).masalah.any((m) => m.contains('Kebenaran')), isTrue);
    });

    test('skor positif tanpa bukti ditolak; skor 0 tanpa bukti boleh', () {
      expect(bacaEvaluasi(_tabel(_semua(2), bukti: '-')).masalah, isNotEmpty);
      expect(bacaEvaluasi(_tabel(_semua(0), bukti: '-')).masalah, isEmpty);
    });

    test('alasan terlalu pendek, sumbu ganda, dan sumbu hilang dilaporkan', () {
      final pendek = _tabel(_semua(1)).replaceFirst(_alasan, 'singkat');
      expect(bacaEvaluasi(pendek).masalah.any((m) => m.contains('alasan')), isTrue);
      final ganda = '${_tabel(_semua(1))}\n';
      final tambah = ganda.replaceFirst('\n## Pertahanan', '| Kebenaran | 1 | bukti | $_alasan |\n\n## Pertahanan');
      expect(bacaEvaluasi(tambah).masalah.any((m) => m.contains('lebih dari sekali')), isTrue);
      final hilang = _tabel({Sumbu.kebenaran: 2});
      expect(bacaEvaluasi(hilang).masalah.where((m) => m.contains('belum dinilai')).length, 6);
    });
  });

  group('nilai', () {
    test('semua 3: Mahir 21', () {
      final p = nilai(_skor(_semua(3)));
      expect(p.total, 21);
      expect(p.tingkat, Tingkat.mahir);
      expect(p.jalurKembali, isEmpty);
    });

    test('Cakap: total 15, kebenaran 2 ke atas, tanpa nol', () {
      final peta = {..._semua(2), Sumbu.kebenaran: 3, Sumbu.kebiasaan: 3, Sumbu.keamanan: 1};
      final p = nilai(_skor(peta));
      expect(p.total, 15);
      expect(p.tingkat, Tingkat.cakap);
      expect(p.jalurKembali, [Sumbu.keamanan]);
    });

    test('kebenaran 1 menurunkan tingkat walau total tinggi', () {
      final peta = {..._semua(3), Sumbu.kebenaran: 1};
      final p = nilai(_skor(peta));
      expect(p.total, 19);
      expect(p.tingkat, Tingkat.berkembang);
    });

    test('satu sumbu bernilai 0 menghalangi Cakap', () {
      final peta = {..._semua(3), Sumbu.efisiensi: 0};
      expect(nilai(_skor(peta)).tingkat, Tingkat.berkembang);
    });

    test('total di bawah 10: Perlu mengulang', () {
      expect(nilai(_skor(_semua(1))).tingkat, Tingkat.perluMengulang);
    });

    test('butir mesin yang gagal membatasi skor 3 menjadi 2; efisiensi mengikuti kecepatan', () {
      final p = nilai(_skor(_semua(3)), sumbuMesinGagal: {'kecepatan'});
      expect(p.dibatasi, [Sumbu.kecepatan, Sumbu.efisiensi]);
      expect(p.efektif[Sumbu.kecepatan], 2);
      expect(p.efektif[Sumbu.efisiensi], 2);
      expect(p.total, 19);
      expect(p.tingkat, Tingkat.mahir);
    });

    test('butir mesin tak menaikkan skor dan tak menyentuh skor di bawah 3', () {
      final p = nilai(_skor(_semua(2)), sumbuMesinGagal: {'kebenaran'});
      expect(p.dibatasi, isEmpty);
      expect(p.total, 14);
    });

    test('sumbuGagalDariKeluaran membaca baris GAGAL saja', () {
      const keluaran = 'LULUS  kebenaran    a\nGAGAL  keamanan     b  [x]\nGAGAL  kecepatan    c\n2/3 butir lulus';
      expect(sumbuGagalDariKeluaran(keluaran), {'keamanan', 'kecepatan'});
    });
  });

  test('setiap sumbu punya jalur kembali', () {
    for (final s in Sumbu.values) {
      expect(jalurKembali.containsKey(s), isTrue, reason: s.label);
    }
  });
}
```

- Beberapa tes mengunci **keputusan kebijakan**, bukan hanya kode: Kebenaran 1 tak pernah Cakap walau total 19, satu sumbu bernilai 0 menghalangi Cakap, dan butir mesin yang gagal membatasi (tak menaikkan) skor. Bila kamu mengubah kebijakan tingkat, ubah tesnya lebih dulu, dan tulis alasannya di `KEPUTUSAN.md`.
- Tes `kebenaran 1 menurunkan tingkat walau total tinggi` menegaskan mengapa total saja berbahaya: rata-rata dapat menyembunyikan satu kelemahan yang fatal.

**E4 — pertahanan lisan: bank pertanyaan.** Pilih dua pertanyaan per sumbu, jawab sambil **membuka** artefak yang ditunjuk (bukan dari ingatan), dan rekam jawabanmu. Jawaban yang baik menyebut nama berkas, tes, atau baris dokumen; jawaban yang hanya berisi keyakinan adalah tanda skor yang terlalu tinggi.

| Sumbu | Pertanyaan | Jawaban yang baik memuat | Dibuka saat menjawab |
| --- | --- | --- | --- |
| Kebenaran | Sebutkan invarian yang paling sulit dijaga dan tes yang gagal bila ia dilanggar. Bila kutukar satu operator di kodemu, tes mana yang gagal? | nama invarian dan tesnya; peragaan mutasi langsung atau tabel mutasi; alasan oracle-mu independen dari kode yang diuji | `SPEC.md`, `test/` |
| Keamanan | Siapa penyerangmu dan apa kemampuannya? Apa risiko residual terbesarmu dan mengapa kamu menerimanya? | aktor yang spesifik, batas kepercayaan yang disebut dengan nama, baris `ANCAMAN.md` beserta bukti atau penanda *menunggu*, residual yang jujur | `ANCAMAN.md` |
| Ketahanan | Bila proses mati tepat di sini, apa keadaan berkas sesudahnya dan bagaimana kamu tahu? Kegagalan I/O apa yang kamu tangani dan apa yang terjadi pada permintaan berikutnya? | titik mati yang disebut tepat, tes crash yang mensimulasikannya, perilaku fail-stop atau pemulihan yang terbukti | tes crash dan pemulihan |
| Kecepatan | Hipotesismu yang mana yang salah? Bagaimana kamu tahu kebisingan tidak menipumu? | hipotesis yang gugur beserta datanya; uji A/A; kriteria yang ditulis sebelum mengukur; kandidat yang Ditolak | `BENCHMARK.md` |
| Efisiensi | Berapa RSS puncakmu dan apa yang menentukannya? Pengorbanan memori apa yang kamu terima dan pada skala mana ia tak lagi dapat diterima? | angka RSS dengan cara mengukurnya; keputusan sadar (misalnya seluruh data di RAM) dan batas skalanya | `BENCHMARK.md`, `KEPUTUSAN.md` |
| Keterawatan | Bila kuminta mengganti penyimpanan, berkas mana yang berubah? Keputusan mana yang paling mungkin kamu tinjau ulang, dan tanda apa yang memicunya? | daftar berkas yang tepat (idealnya satu adaptor); kondisi tinjau ulang yang tertulis | `KEPUTUSAN.md`, struktur `lib/` |
| Kebiasaan belajar | Tunjukkan tiga entri jurnal yang mengubah caramu bekerja. Dari mana selisih antara jam nyata dan perkiraanmu? | entri bertanggal dengan tes regresi; analisis selisih yang spesifik, bukan *kurang waktu* | `JURNAL_GALAT.md` |

- Aturan pertahanan: **skor boleh turun, tak boleh naik tanpa bukti baru.** Bila saat menjawab kamu menemukan bahwa artefak yang kamu klaim ternyata tak ada, catat itu sebagai entri jurnal; itu pembelajaran terbaik dari sesi ini, bukan kegagalannya.
- Bila tak ada rekan, rekam dirimu dan tonton ulang esok harinya. Kamu akan mendengar kalimat yang menyiratkan bukti padahal tak ada.

**E5 — kalibrasi: penilaian proyek rujukan.** Bagian ini adalah penilaian **penyusun** atas proyek `kv_wal` sebagaimana dikerjakan di 10.2 sampai 10.4, bukan atas repositori sungguhan, untuk memperlihatkan skala yang jujur. Perhatikan bahwa proyek rujukan **tidak** mendapat nilai penuh.

```markdown
# Evaluasi Diri Akhir: kv_wal (proyek rujukan)

## Konteks
Penilaian penyusun atas proyek rujukan sebagaimana dikerjakan di 10.2 sampai 10.4 (bukan milikmu; untuk kalibrasi skala).

## Skor
| Sumbu | Skor (0-3) | Bukti | Alasan |
| --- | --- | --- | --- |
| Kebenaran | 3 | test/model_test.dart, test/fuzz_dekoder_test.dart, JURNAL_GALAT.md | tes model dengan oracle Map, properti, fuzz, dan tes crash di tiap titik; T1 dan T2 ditemukan lalu dibuktikan merah lalu hijau |
| Keamanan | 1 | docs/ANCAMAN.md | model ancaman dan batas ukuran ada, tetapi tes KvTerkunci (L1) dan fail-stop (L2) belum ada dan tak ada enkripsi atau MAC |
| Ketahanan | 2 | test/pemulihan_test.dart, test/checkpoint_crash_test.dart | pemulihan ekor rusak dan crash checkpoint teruji; fail-stop (K3) belum teruji karena L2 |
| Kecepatan | 2 | docs/BENCHMARK.md | harness AOT, uji A/A, dan satu keputusan Diterima dan satu Ditolak pada checkpoint; skenario lain belum diputuskan |
| Efisiensi | 2 | docs/BENCHMARK.md | RSS puncak terukur dengan persiapan terpisah; K4 (seluruh data di RAM) diketahui dan belum diperbaiki |
| Keterawatan | 2 | analysis_options.yaml, docs/KEPUTUSAN.md | tiga mode strict dan analisis bersih; keputusan dan kondisi tinjau ulang tertulis, tiga skenario perubahan belum |
| Kebiasaan belajar | 3 | docs/JURNAL_GALAT.md | lebih dari lima galat nyata dicatat dengan tes regresi, termasuk dua yang ditemukan oleh verifikasi |
```

Keluaran **nyata** alat atas berkas itu (kode keluar 0):

```text
Sumbu              Skor  Efektif
Kebenaran             3        3
Keamanan              1        1
Ketahanan             2        2
Kecepatan             2        2
Efisiensi             2        2
Keterawatan           2        2
Kebiasaan belajar     3        3

Total: 15/21   Tingkat: Cakap

Jalur kembali (skor efektif 0 atau 1):
- Keamanan
    modul   : Fase Keamanan (belum dibuat); sementara 10.1 (model ancaman), 9.1 (batas dan validasi di tepi), Fase 8 (fuzz)
    latihan : Tulis ulang ANCAMAN.md dengan sepuluh baris ancaman; isi kolom Bukti dengan berkas tes yang ada atau tandai menunggu; tambahkan satu tes fuzz pada pembaca masukan tak tepercaya.
    bukti   : tak ada baris Bukti kosong tanpa penanda menunggu; satu tes fuzz hijau
```

Dan bila keluaran `cek_rubrik.dart` disertakan (`--rubrik=build/rubrik.txt`). Di sini sengaja dijalankan pada folder **kosong**, sehingga banyak butir mesin gagal:

```text
Sumbu              Skor  Efektif
Kebenaran             3        2  (dibatasi butir mesin yang gagal)
Keamanan              1        1
Ketahanan             2        2
Kecepatan             2        2
Efisiensi             2        2
Keterawatan           2        2
Kebiasaan belajar     3        2  (dibatasi butir mesin yang gagal)

Total: 13/21   Tingkat: Berkembang        (kode keluar 1)
```

- **Mengapa proyek rujukan hanya Cakap.** Keamanan 1 jujur: dua tes yang dijanjikan tabel ancamannya (L1, L2) belum ada. Tiga sumbu bernilai 2 karena celah yang diketahui memang tercatat tetapi belum ditutup. Itu skala yang sehat: nilai penuh pada semua sumbu seharusnya langka, dan kalau proyekmu mendapat 21 pada percobaan pertama, curigai jangkarmu sebelum merayakannya.
- Contoh kedua memperlihatkan **hubungan mesin dan manusia**: dua sumbu yang kamu beri 3 turun menjadi 2 karena butir mesinnya gagal, dan tingkat turun dari Cakap ke Berkembang. Pembatasan itu satu arah: mesin yang lulus tak pernah menaikkan skor.
- Alat tak menilai apakah alasan di tabel masuk akal. Itu pekerjaan pertahanan lisan dan review.

**E6 — jalur kembali.** Untuk setiap sumbu dengan skor efektif 0 atau 1, alat mencetak satu jalur dari tabel `jalurKembali` di atas. Ringkasannya:

| Sumbu | Tinjau ulang | Latihan perbaikan | Bukti untuk menilai ulang |
| --- | --- | --- | --- |
| Kebenaran | Fase 8; Fase 3 dan 4 | sisipkan tiga bug sengaja; tiap bug harus membuat tes gagal | tabel mutasi di jurnal |
| Keamanan | Fase Keamanan (belum ada); 10.1, 9.1, Fase 8 | sepuluh baris ancaman dengan kolom Bukti jujur; satu tes fuzz | tak ada Bukti kosong tanpa penanda *menunggu*; fuzz hijau |
| Ketahanan | Fase 5 dan 7; 10.2 | tiga titik mati disimulasikan dengan berkas buatan tangan | tiga tes crash hijau |
| Kecepatan | Fase 6; 10.4 | uji A/A, hipotesis tanpa angka, satu keputusan dengan `bandingkan` | `BENCHMARK.md` dengan keluaran `bandingkan` |
| Efisiensi | Fase 6; 10.4 | RSS dengan persiapan terpisah; paragraf pengorbanan memori | tabel RSS dan paragraf di `KEPUTUSAN.md` |
| Keterawatan | Fase 9; 10.1 | tiga skenario perubahan ditelusuri; satu ketergantungan dijadikan port | `KEPUTUSAN.md` dengan tiga skenario |
| Kebiasaan belajar | 10.1 | tulis ulang jurnal: gejala, penyebab, tes regresi, pelajaran | lima entri bertanggal dengan tes regresi |

- Nomor modul mengikuti **materi** (Fase 5 sampai 9), bukan penomoran kurikulum; untuk Fase 1 sampai 4, rujukan adalah perkiraan dari judul dan perlu dicocokkan dengan materimu (lihat bagian 0 dokumen ini).
- Setelah latihan, **nilai ulang sumbu itu saja** dengan protokol yang sama (mesin, skor, pertahanan). Dua putaran biasanya cukup; bila sumbu masih bernilai 0 atau 1 setelah dua putaran, kecilkan cakupan proyek alih-alih menunggu: proyek yang lebih kecil dengan bukti utuh lebih berharga daripada proyek besar dengan bukti tipis.
- Kebenaran bernilai 1 atau 0 adalah satu-satunya kondisi yang menghentikan segalanya: kembali ke jalurnya **sebelum** menyebut proyek selesai.

**E7 — retrospektif dan penutup fase.** Setelah skor dan jalur kembali, luangkan 30 menit untuk menulis jawaban atas lima pertanyaan ini di `docs/RETROSPEKTIF.md`.

1. Keputusan terbaik dan terburuk apa yang kamu ambil, dan sinyal apa yang seharusnya memberitahumu lebih awal?
2. Bug paling mahal apa, bagaimana ditemukan, dan tes apa yang kini menjaganya?
3. Bila mengulang minggu pertama, apa yang kamu ubah pada spesifikasi?
4. Jam nyata dibandingkan perkiraan: dari mana selisihnya?
5. Satu kebiasaan yang kamu pertahankan dan satu yang kamu buang.

Untuk portofolio, tulis **satu halaman** di `README.md`: masalah dalam dua kalimat, keputusan terbesar dan alasannya, tiga bukti paling kuat (tunjuk berkas), pengorbanan yang kamu pilih beserta angkanya, dan risiko residual yang kamu terima. Halaman yang jujur tentang celah lebih meyakinkan daripada halaman tanpa celah.

### D. Opsi Kode Lain untuk Logika yang Sama

| Keputusan | Pilihan (dipilih) | Alternatif | Pertimbangan |
| --- | --- | --- | --- |
| Penilai | diri sendiri disusul pertahanan lisan | review sejawat penuh; pihak ketiga | penilai luar menangkap bukti yang tak terbaca orang lain, tetapi tak selalu tersedia; pertahanan lisan menggantikan sebagian peran itu |
| Skala | 0 sampai 3 dengan jangkar | daftar centang biner; skor 0 sampai 100 | biner kehilangan nuansa; skala halus memberi presisi semu yang tak didukung bukti |
| Agregasi | jumlah, dengan aturan tingkat dan syarat Kebenaran | rata-rata berbobot; nilai minimum (rantai terlemah) | minimum terlalu keras bagi proyek yang sengaja menyederhanakan satu sumbu; rata-rata menyembunyikan kelemahan fatal |
| Peran mesin | membatasi skor menjadi 2 | mengurangi satu poin; tak berperan | pembatasan sederhana dan mudah dijelaskan; pengurangan tergantung jumlah butir yang gagal |
| Bukti | berkas yang dapat dibuka | tautan permanen ke commit tertentu | tautan commit tak dapat berubah diam-diam; berkas lebih sederhana dipakai |

**Alternatif 1 — total berbobot.** Proyek yang menonjolkan satu sumbu (Proyek 4 dan keamanan) dapat memberi bobot berbeda. Hasilnya dinyatakan sebagai persen terhadap nilai maksimum agar proyek dengan bobot berbeda tetap dapat dibandingkan. Sudah dikompilasi dan dijalankan.

```dart
import 'package:kv_wal/evaluasi/rubrik.dart';

/// Variasi: bobot per sumbu (mis. keamanan bernilai 3 untuk Proyek 4). Sumbu tanpa bobot bernilai 1.
({int total, int maks, double persen}) totalBerbobot(Map<Sumbu, int> efektif, Map<Sumbu, int> bobot) {
  var total = 0;
  var maks = 0;
  for (final s in Sumbu.values) {
    final b = bobot[s] ?? 1;
    total += (efektif[s] ?? 0) * b;
    maks += 3 * b;
  }
  return (total: total, maks: maks, persen: maks == 0 ? 0 : total / maks);
}
```

- Pada skor yang sama (semua 2 dan Keamanan 1), tanpa bobot hasilnya 13 dari 21 (61,9%), dan dengan Keamanan berbobot 3 menjadi 15 dari 27 (55,6%): bobot menggeser hasil ke arah sumbu yang ditonjolkan. Bobot **harus ditetapkan sebelum menilai** dan ditulis di `KEPUTUSAN.md` beserta alasannya; bobot yang dipilih sesudah melihat skor adalah cara lain mengubah hasil.
- Aturan tingkat (Mahir, Cakap, ...) tetap berlaku pada skor tak berbobot; persen berbobot hanya pelengkap.

### E. Terminologi Esensial

- **Jangkar skala** — deskripsi konkret tiap angka sehingga dua orang yang menilai bukti yang sama memberi angka yang sama.
- **Skor efektif** — skor setelah dibatasi butir mesin; berbeda dari skor yang kamu tulis.
- **Tingkat** — Mahir, Cakap, Berkembang, atau Perlu mengulang; ditentukan aturan, bukan perasaan.
- **Pertahanan lisan** — menjelaskan dan memperagakan bukti kepada orang lain atau kepada rekaman dirimu.
- **Jalur kembali** — paket modul, latihan, dan bukti ulang untuk sumbu yang lemah.
- **Hukum Goodhart** — ketika sebuah ukuran menjadi target, ia berhenti menjadi ukuran yang baik. **Centang kosong** — butir rubrik yang lulus pada bentuk tetapi tak pada isi.
- **Review sejawat** — penilaian bukti yang sama oleh orang lain tanpa melihat penilaianmu.
- **Retrospektif** — refleksi terstruktur atas keputusan, bug, dan kebiasaan setelah proyek berakhir.

### F. Visualisasi (ASCII)

```text
Protokol evaluasi diri (45 menit)

 [1 mesin, 5 menit]   just cek ─► build/rubrik.txt   (butir GAGAL tercatat)
        │
        ▼
 [2 skor, 15 menit]   docs/EVALUASI.md: mulai dari 0, naik hanya dengan artefak yang dapat dibuka
        │
        ▼
 [3 pertahanan, 20 menit]  jawab pertanyaan sambil membuka bukti;  skor boleh turun, tak boleh naik tanpa bukti baru
        │
        ▼
 [4 alat, 5 menit]    evaluasi_diri --rubrik=build/rubrik.txt ─► skor efektif ─► tingkat ─► jalur kembali
```

```text
Penentuan tingkat (dari skor efektif)

 total >= 18 dan semua sumbu >= 2 ? ─ ya ─► Mahir
        │ tidak
 total >= 15 dan Kebenaran >= 2 dan tak ada sumbu 0 ? ─ ya ─► Cakap
        │ tidak
 total >= 10 ? ─ ya ─► Berkembang
        │ tidak
        ▼
 Perlu mengulang

 catatan: skor efektif = min(skor, 2) bila butir mesin sumbu itu gagal
```

```text
Siklus jalur kembali

 nilai ─► ada sumbu efektif 0 atau 1? ─ tidak ─► selesai
            │ ya
            ▼
   tinjau modul ─► latihan perbaikan ─► kumpulkan bukti ulang ─► nilai ulang sumbu itu saja
            ▲                                                          │
            └──────── masih 0 atau 1 setelah dua putaran? ◄────────────┘
                          │ ya
                          ▼
                 kecilkan cakupan proyek (jangan menunggu)
```

### G. Hubungan dengan Modul Lain

- **Memakai:** seluruh 10.1 (rubrik mesin `cek_rubrik.dart`, jurnal galat, templat), 10.2 dan 10.3 (proyek rujukan dan cetak biru sebagai bahan kalibrasi), dan 10.4 (`BENCHMARK.md` sebagai bukti sumbu kecepatan dan efisiensi).
- **Memperluas:** `tool/cek_rubrik.dart`, yang memeriksa *keberadaan* bukti; modul ini menambahkan penilaian *mutu* oleh manusia dan menghubungkan keduanya lewat pembatasan skor.
- **Dikembangkan di:** Fase Keamanan, yang kelak memungkinkan skor Keamanan 3 pada Proyek 1 dan 4, dan Lampiran A sampai G serta Ringkasan Kurikulum dan Referensi Induk yang menutup fase ini.

### H. Tips & Praktik Terbaik

- Isi tabel skor dengan **berkas terbuka di sebelah**. Skor yang ditulis dari ingatan hampir selalu lebih tinggi daripada skor yang ditulis dengan melihat artefaknya.
- Mulai dari 0 dan naik. Bila ragu antara dua angka, pilih yang lebih rendah dan tulis apa yang kurang untuk angka berikutnya; itu sekaligus menjadi isi jalur kembali.
- Jangan menyunting kode selama protokol berjalan. Bila kamu menemukan masalah, catat di jurnal dan nilai keadaan **saat ini**.
- Minta satu orang mengisi tabel yang sama tanpa melihat tabelmu. Selisih dua poin pada satu sumbu menunjuk bukti yang tak dapat dibaca orang lain.
- Skor 21 pada percobaan pertama patut dicurigai; proyek rujukan sendiri mendapat Cakap. Periksa jangkarmu sebelum merayakan.
- Perlakukan skor rendah sebagai peta, bukan vonis. Jalur kembali dibuat agar kamu tahu langkah berikutnya hari ini juga.
- Ulangi evaluasi setelah perubahan besar, dan simpan versi lama: grafik skormu dari waktu ke waktu lebih informatif daripada satu angka.

### I. Potensi Kesalahan Umum & Solusi

| Kesalahan | Gejala | Solusi |
| --- | --- | --- |
| Menilai usaha, bukan bukti | skor tinggi pada sumbu yang artefaknya tak dapat ditunjuk | aturan satu skor, satu artefak yang dapat dibuka |
| Memulai dari 3 lalu menurunkan | skor sistematis lebih tinggi | mulai dari 0 dan naik dengan bukti |
| Menaikkan skor setelah pertahanan lisan karena percaya diri | skor naik tanpa artefak baru | skor hanya boleh turun tanpa bukti baru |
| Mengabaikan batas dari mesin | Kebenaran 3 padahal butir mesinnya gagal | jalankan alat dengan `--rubrik`; skor efektif yang dipakai |
| Menyunting kode selama menilai | yang dinilai adalah niat, bukan keadaan | bekukan commit dan catat temuan di jurnal |
| Total tinggi menyembunyikan satu sumbu fatal | Kebenaran 1 tetapi tingkat Cakap | syarat Kebenaran dan sumbu 0 pada aturan tingkat |
| Bobot dipilih sesudah melihat skor | hasil dapat diatur sesuka hati | tetapkan bobot lebih dulu dan tulis alasannya |
| Mengabaikan jalur kembali | sumbu lemah tetap lemah di proyek berikutnya | beri tenggat pada tiap jalur dan nilai ulang sumbu itu |
| Menunggu terlalu lama pada sumbu yang macet | proyek tak pernah selesai | setelah dua putaran, kecilkan cakupan |
| Mempercayai alat sebagai penilai mutu | alat menyatakan Cakap padahal alasan tabel kosong makna | alat hanya memeriksa bentuk; mutu dinilai pertahanan lisan dan review |

### J. Sumber Referensi

- Hukum Goodhart, dalam perumusan Marilyn Strathern: *ketika sebuah ukuran menjadi target, ia berhenti menjadi ukuran yang baik* (bacaan umum; cari judul *Improving Ratings: Audit in the British University System*).
- Kruger dan Dunning, *Unskilled and Unaware of It* (Journal of Personality and Social Psychology, 1999), tentang bias penilaian diri.
- Gary Klein, *Performing a Project Premortem* (Harvard Business Review, 2007), sebagai pelengkap retrospektif.
- Materi internal: 10.1 (rubrik mesin, jurnal galat), 10.4 (`BENCHMARK.md`), dan tabel jalur kembali di E6.
- Tidak ada tautan yang diperiksa pada modul ini; judul di atas diambil dari ingatan dan perlu dicocokkan dengan sumber aslinya.

**Kriteria selesai Modul 10.5.** Kamu selesai bila:

1. `docs/EVALUASI.md` memuat tujuh skor dengan bukti yang dapat dibuka dan alasan yang spesifik, dan `dart run tool/evaluasi_diri.dart docs/EVALUASI.md --rubrik=build/rubrik.txt` tidak menolak berkasmu (kode keluar bukan 64);
2. pertahanan lisan sudah dijalankan (direkam atau bersama rekan) dan ringkasannya ada di berkas, termasuk setiap skor yang turun karenanya;
3. untuk setiap sumbu dengan skor efektif 0 atau 1, ada jalur kembali dengan tenggat, dan sumbu itu dinilai ulang setelah latihan;
4. Kebenaran paling sedikit 2 sebelum proyek disebut selesai, dan tingkat akhir Cakap atau lebih tinggi, atau kamu telah mengecilkan cakupan proyek dengan alasan tertulis;
5. `docs/RETROSPEKTIF.md` menjawab kelima pertanyaan, dan `README.md` memuat halaman portofolio yang jujur tentang celah;
6. sekurang-kurangnya satu entri jurnal berasal dari sesi pertahanan lisan (artefak yang ternyata tak ada atau tak terbaca).

**Penutup Fase 10.** Kamu kini memiliki seluruh rantai: spesifikasi, tipe, tes dengan oracle independen, ketahanan, pengukuran dengan kriteria tertulis, dokumen keputusan, rubrik mesin, dan evaluasi diri yang jujur. Yang tersisa adalah bagian penutup kurikulum asli di luar modul ini: Lampiran A sampai G, Ringkasan Kurikulum, dan Referensi Induk, yang diaudit dan dilengkapi tersendiri.

> - **[⬆️ Ke Atas](#)**
> - **[➡️ Selanjutnya][selanjutnya]**
> - **[⬅️ Sebelumnya][sebelumnya]**
> - **[📚 Kurikulum][kurikulum]**
> - **[🏠 Home][domain]**

[domain]: ../../../../../../README.md
[kurikulum]: ../../../../README.md
[sebelumnya]: ../bagian-9/README.md
[selanjutnya]: ../bagian-11/README.md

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

