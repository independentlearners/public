```dart
/// Logika permainan dan tipe pendukung untuk Birdle,
/// permainan tebak kata lima huruf yang mirip dengan Wordle.
///
/// Mendefinisikan mesin status [Game] serta model data
/// [Word], [Letter], dan [HitType] yang digunakan untuk
/// merepresentasikan tebakan dan evaluasinya terhadap kata rahasia.

// ================================
/// [Word] adalah kata lima huruf yang terdiri dari beberapa [Letter] atau kata.
/// [Letter] adalah pasangan dari satu karakter dan [HitType]-nya
/// [HitType] adalah enum yang menunjukkan apakah huruf cocok dengan kata rahasia
// ================================

library;

import 'dart:collection';
import 'dart:math';

/// Hasil evaluasi sebuah [Letter] yaitu kata dari tebakan terhadap kata rahasia.
enum HitType {
  /// Huruf belum dievaluasi.
  none,

  /// Huruf cocok dengan huruf pada kata rahasia di posisi yang sama.
  hit,

  /// Huruf ada di dalam kata rahasia, tetapi berada di posisi yang berbeda.
  partial,

  /// Huruf tidak muncul di dalam kata rahasia.
  miss,
}

/// Satu karakter yang dipasangkan dengan [HitType]-nya terhadap kata rahasia.
typedef Letter = ({String char, HitType type});

/// Semua kata yang sah untuk dimasukkan sebagai tebakan.
const List<String> allLegalGuesses = [...legalWords, ...legalGuesses];

/// Kata-kata yang dapat dipilih sebagai kata rahasia.
const List<String> legalWords = ['aback', 'abase', 'abate', 'abbey', 'abbot'];

/// Kata tambahan yang diterima sebagai tebakan di luar daftar pada [legalWords].
const List<String> legalGuesses = [
  'aback',
  'abase',
  'abate',
  'abbey',
  'abbot',
  'abhor',
  'abide',
  'abled',
  'abode',
  'abort',
];

/// Status permainan untuk satu ronde Birdle,
/// permainan tebak kata lima huruf yang mirip dengan Wordle.
///
/// Mengekspos status dan metode yang dibutuhkan UI untuk
/// mengevaluasi tebakan dan melacak progres,
/// tetapi tidak memajukan permainan secara mandiri.
///
/// Klien menjalankan setiap ronde dengan memanggil [guess] untuk mengirim percobaan dan
/// [resetGame] untuk memulai ulang.
class Game {
  /// Jumlah maksimum tebakan bawaan yang diperbolehkan dalam sebuah [Game].
  static const int defaultMaxGuesses = 5;

  /// Membuat permainan baru dengan batas [maxGuesses] tebakan yang diperbolehkan.
  ///
  /// Jika [seed] diberikan, kata rahasia akan
  /// dipilih secara deterministik dari [legalWords],
  /// jika tidak maka akan dipilih secara acak.
  Game({this.maxGuesses = defaultMaxGuesses, this.seed})
    : _wordToGuess = _generateInitialWord(seed),
      _guesses = List<Word>.filled(maxGuesses, Word.empty());

  /// Jumlah maksimum tebakan yang diperbolehkan dalam permainan ini.
  final int maxGuesses;

  /// Seed yang digunakan untuk memilih kata rahasia,
  /// atau `null` jika dipilih secara acak.
  final int? seed;

  /// Kata rahasia saat ini, diekspos ke publik melalui [hiddenWord].
  Word _wordToGuess;

  /// Penyimpanan internal (backing storage) untuk [guesses].
  ///
  /// Menyimpan setiap slot tebakan secara berurutan,
  /// dengan slot yang belum terisi direpresentasikan oleh [Word] kosong.
  List<Word> _guesses;

  /// Kata yang sedang coba ditebak oleh pemain.
  Word get hiddenWord => _wordToGuess;

  /// Tampilan yang tidak dapat diubah (unmodifiable) dari setiap slot tebakan, termasuk yang masih kosong.
  UnmodifiableListView<Word> get guesses => UnmodifiableListView(_guesses);

  /// Tebakan yang paling baru dikirimkan,
  /// atau [Word] kosong jika belum ada tebakan yang dibuat.
  Word get previousGuess {
    final index = _guesses.lastIndexWhere((word) => word.isNotEmpty);
    return index == -1 ? Word.empty() : _guesses[index];
  }

  /// Indeks dari slot tebakan kosong berikutnya, atau `-1` jika semua slot sudah penuh.
  int get activeIndex => _guesses.indexWhere((word) => word.isEmpty);

  /// Jumlah tebakan yang masih tersedia bagi pemain.
  int get guessesRemaining {
    if (activeIndex == -1) return 0;
    return maxGuesses - activeIndex;
  }

  /// Menunjukkan apakah tebakan terbaru cocok dengan kata rahasia.
  bool get didWin {
    if (_guesses.first.isEmpty) return false;

    for (final letter in previousGuess) {
      if (letter.type != HitType.hit) return false;
    }

    return true;
  }

  /// Menunjukkan apakah semua tebakan yang diizinkan sudah terpakai tanpa menang.
  bool get didLose => guessesRemaining == 0 && !didWin;

  /// Memilih kata rahasia baru dan menghapus semua tebakan yang sudah dikirimkan.
  void resetGame() {
    _wordToGuess = _generateInitialWord(seed);
    _guesses = List<Word>.filled(maxGuesses, Word.empty());
  }

  /// Mengevaluasi [guess] terhadap kata rahasia,
  /// mencatat hasilnya ke dalam [guesses], dan mengembalikannya.
  ///
  /// Untuk kontrol yang lebih halus, gunakan [isLegalGuess] untuk memvalidasi input atau
  /// [matchGuessOnly] untuk mengevaluasi tanpa mencatat hasilnya.
  Word guess(String guess) {
    final result = matchGuessOnly(guess);
    addGuessToList(result);
    return result;
  }

  /// Menunjukkan apakah [guess] merupakan kata yang sah untuk ditebak.
  ///
  /// UI dapat memanggil metode ini sebelum [guess] untuk
  /// menampilkan pesan kepada pemain saat memasukkan kata yang tidak valid.
  bool isLegalGuess(String guess) => Word.fromString(guess).isLegalGuess;

  /// Mengevaluasi [guess] terhadap kata rahasia tanpa memajukan permainan.
  Word matchGuessOnly(String guess) =>
      Word.fromString(guess).evaluateGuess(_wordToGuess);

  /// Menyimpan [guess] ke slot kosong berikutnya pada [guesses].
  void addGuessToList(Word guess) {
    final guessIndex = activeIndex;
    if (guessIndex == -1) {
      throw StateError('No guesses remaining.');
    }

    _guesses[guessIndex] = guess;
  }

  /// Mengembalikan kata rahasia awal untuk ronde baru.
  ///
  /// Memilih kata secara deterministik dari [legalWords] saat [seed] diberikan,
  /// atau secara acak jika tidak diberikan.
  static Word _generateInitialWord(int? seed) =>
      seed == null ? Word.random() : Word.fromSeed(seed);
}

/// Kata lima huruf yang tersusun atas beberapa [Letter], masing-masing melacak [HitType]-nya.
class Word with IterableMixin<Letter> {
  /// Membuat kata yang didukung oleh daftar [Letter] yang ditentukan.
  Word(this._letters);

  /// Membuat kata dengan lima huruf kosong bertipe [HitType.none].
  factory Word.empty() =>
      Word(List<Letter>.filled(5, (char: '', type: HitType.none)));

  /// Membuat sebuah [Word] dari [guess].
  ///
  /// Setiap karakter diubah menjadi huruf kecil,
  /// dan setiap [Letter] dimulai dengan [HitType.none].
  factory Word.fromString(String guess) {
    if (guess.length != 5) {
      throw ArgumentError.value(
        guess,
        'guess',
        'Must be exactly 5 characters long.',
      );
    }

    final letters = guess
        .toLowerCase()
        .split('')
        .map((char) => (char: char, type: HitType.none))
        .toList();
    return Word(letters);
  }

  /// Membuat kata yang dipilih secara acak dari [legalWords].
  factory Word.random() {
    final random = Random();
    final nextWord = legalWords[random.nextInt(legalWords.length)];
    return Word.fromString(nextWord);
  }

  /// Membuat kata yang dipilih dari [legalWords] menggunakan [seed] sebagai indeks.
  factory Word.fromSeed(int seed) =>
      Word.fromString(legalWords[seed % legalWords.length]);

  /// Daftar [Letter] yang menyusun kata ini.
  final List<Letter> _letters;

  @override
  Iterator<Letter> get iterator => _letters.iterator;

  /// Menunjukkan apakah setiap [Letter] pada kata ini tidak memiliki karakter.
  @override
  bool get isEmpty => every((letter) => letter.char.isEmpty);

  @override
  int get length => _letters.length;

  /// Mengambil [Letter] pada indeks [i] di dalam kata.
  Letter operator [](int i) => _letters[i];

  @override
  String toString() => _letters.map((letter) => letter.char).join().trim();

  /// Mengembalikan string multi-baris yang menampilkan setiap [Letter] beserta [HitType]-nya.
  ///
  /// Digunakan untuk memainkan game dari command line.
  String toStringVerbose() => _letters
      .map((letter) => '${letter.char} - ${letter.type.name}')
      .join('\n');
}

/// Logika validasi dan evaluasi tebakan pada [Word].
extension WordUtils on Word {
  /// Menunjukkan apakah kata ini muncul di dalam [allLegalGuesses].
  bool get isLegalGuess => allLegalGuesses.contains(toString());

  /// Membandingkan [Word] ini terhadap [hiddenWord] yang diberikan
  /// dan mengembalikan [Word] baru dengan huruf yang sama,
  /// tetapi setiap [Letter] memiliki [HitType] baru berupa
  /// [HitType.hit], [HitType.partial], atau [HitType.miss].
  Word evaluateGuess(Word hiddenWord) {
    assert(isLegalGuess);

    final result = List<Letter>.filled(length, (char: '', type: HitType.none));
    // Menghitung huruf pada kata rahasia yang masih bisa diklaim sebagai kecocokan parsial.
    final unmatchedHiddenLetterCounts = <String, int>{};

    // Amankan kecocokan tepat terlebih dahulu sebelum menilai kecocokan parsial.
    for (var i = 0; i < length; i++) {
      final guessChar = this[i].char;
      final hiddenChar = hiddenWord[i].char;

      if (guessChar == hiddenChar) {
        result[i] = (char: guessChar, type: HitType.hit);
      } else {
        // Catat huruf kata rahasia yang bukan hit untuk putaran kecocokan parsial.
        final unmatchedCount = unmatchedHiddenLetterCounts[hiddenChar] ?? 0;
        unmatchedHiddenLetterCounts[hiddenChar] = unmatchedCount + 1;
      }
    }

    // Gunakan setiap sisa huruf kata rahasia hanya sekali untuk kecocokan parsial.
    for (var i = 0; i < length; i++) {
      if (result[i].type == HitType.hit) continue;

      final guessChar = this[i].char;
      final unmatchedCount = unmatchedHiddenLetterCounts[guessChar] ?? 0;
      final isPartial = unmatchedCount > 0;
      if (isPartial) {
        // Pakai satu huruf kata rahasia yang tersedia untuk kecocokan parsial ini.
        unmatchedHiddenLetterCounts[guessChar] = unmatchedCount - 1;
      }

      result[i] = (
        char: guessChar,
        type: isPartial ? HitType.partial : HitType.miss,
      );
    }

    return Word(result);
  }
}
```

Kode Birdle ini bahan belajar logika yang sangat tepat. Ukurannya ringkas, tetapi memuat hampir semua keputusan desain yang akan Anda temui di program nyata: memodelkan data, memisahkan *menghitung* dari *mengubah state*, menjaga objek selalu valid, dan menangani kasus tepi. Saya mulai dari peta besar, lalu turun ke tiap potongan kode: sintaksnya kata per kata, perannya, dan alasan ia dipilih.

**Isi:** 0 Peta besar · 1 Header dan import · 2 `HitType` · 3 `Letter` · 4 Data kata · 5 `Game` · 6 `Word` · 7 `WordUtils` · 8 Catatan kritis · 9 Latihan

---

## 0. Peta besar

### 0.1 Lapisan: siapa bergantung pada siapa

```text
+--------------------------------------------------------+
| LAPIS 4  Game                                          |
|   state satu ronde + aturan turunan (menang/kalah)     |
+---------------------------+----------------------------+
                            | memakai
+---------------------------v----------------------------+
| LAPIS 3  WordUtils  (extension on Word)                |
|   isLegalGuess  ,  evaluateGuess                       |
+---------------------------+----------------------------+
                            | menambah kemampuan ke
+---------------------------v----------------------------+
| LAPIS 2  Word  (with IterableMixin<Letter>)            |
|   5 Letter yang bisa dijelajahi                        |
+---------------------------+----------------------------+
                            | tersusun dari
+---------------------------v----------------------------+
| LAPIS 1  Letter {char, type}  +  HitType (enum)        |
+---------------------------+----------------------------+
                            | data mentah dibaca oleh Word dan WordUtils
+---------------------------v----------------------------+
| LAPIS 0  legalWords, legalGuesses, allLegalGuesses     |
+--------------------------------------------------------+
```

Arah ketergantungannya satu arah: lapisan atas memakai lapisan bawah, tidak sebaliknya. `HitType` tidak tahu `Game` ada, sedangkan `Game` tahu `Word`. Karena itu tiap lapisan bisa dipahami dan diuji sendiri-sendiri.

### 0.2 Cara berpikir di balik susunan itu

Kode ini terbaca seperti jawaban atas rangkaian pertanyaan. (Ini rekonstruksi saya untuk keperluan belajar, bukan catatan resmi penulisnya.)

| # | Pertanyaan perancang | Keputusan | Wujud kode |
|---|---|---|---|
| 1 | Hasil penilaian satu huruf ada berapa jenis? | Himpunan tetap, 4 nilai | `enum HitType` |
| 2 | Apa yang harus diingat untuk satu huruf? | Karakter + statusnya | `typedef Letter` (record) |
| 3 | Satu tebakan itu apa? | 5 huruf yang bisa dijelajahi | `class Word with IterableMixin` |
| 4 | Kata mana yang sah? | Data tetap, dipisah antara jawaban dan tebakan | `legalWords`, `legalGuesses`, `allLegalGuesses` |
| 5 | Bagaimana menilai tebakan, termasuk huruf ganda? | Dua putaran + penghitung huruf | `WordUtils.evaluateGuess` |
| 6 | Apa yang harus diingat satu ronde? | Kata rahasia + N slot tebakan | field `Game` |
| 7 | Apa yang bisa *dihitung* dari data itu? | Jangan disimpan, turunkan | getter `activeIndex` sampai `didLose` |
| 8 | Siapa boleh mengubah state? | Hanya lewat jalur yang dijaga | field privat, `UnmodifiableListView`, metode |
| 9 | Bagaimana agar bisa diuji berulang? | Pemilihan kata bisa deterministik | `seed` → `Word.fromSeed` |

### 0.3 Peta pemanggilan: tiga jalur utama

```text
(A) memilih kata rahasia
    Game() / Game.resetGame()
      -> _generateInitialWord(seed)
      -> seed == null ? Word.random() : Word.fromSeed(seed)
      -> legalWords[indeks]                           (String)
      -> Word.fromString(...)                         (Word: 5 x none)

(B) memeriksa kata sah
    Game.isLegalGuess(teks)
      -> Word.fromString(teks)
      -> WordUtils.isLegalGuess                       (allLegalGuesses.contains)

(C) menilai lalu menyimpan tebakan
    Game.guess(teks)
      -> matchGuessOnly(teks)
           -> Word.fromString(teks)
           -> WordUtils.evaluateGuess(_wordToGuess)   (Word hasil)
      -> addGuessToList(hasil)
           -> activeIndex -> _guesses[i] = hasil
```

`Word.fromString` muncul di ketiga jalur. Ia gerbang tunggal tempat teks mentah menjadi `Word`, sehingga validasi cukup ditulis sekali di sana.

---

## 1. Header dan import

```dart
library;

import 'dart:collection';
import 'dart:math';
```

| Kata/simbol | Arti | Kenapa dipakai di sini |
|---|---|---|
| `///` | Komentar dokumentasi; dibaca IDE dan `dart doc`, mendukung Markdown dan tautan `[Nama]` | File ini berperan sebagai "API" untuk UI, jadi kontraknya ditulis di tempat yang dilihat pemakai |
| `library;` | Direktif library tanpa nama | Memberi "pegangan" bagi komentar `///` di atasnya, sehingga resmi menjadi dokumentasi library dan tidak menggantung tanpa pemilik |
| `import` | Memuat library lain | Mengambil hanya yang dibutuhkan |
| `'dart:collection'` | Library SDK (skema `dart:`) | Sumber `UnmodifiableListView` dan `IterableMixin` |
| `'dart:math'` | Library SDK | Sumber `Random` |

```text
dart:collection --+-- UnmodifiableListView --> Game.guesses
                  +-- IterableMixin ---------> class Word
dart:math --------+-- Random ----------------> Word.random()
dart:core (otomatis): List, Map, String, int, StateError, ArgumentError, ...
```

**Pelajaran logika:** tidak ada import Flutter. Logika permainan sengaja dibuat Dart murni, sehingga bisa dites tanpa UI dan dipakai UI mana pun. Itu pula sebabnya `toStringVerbose()` ada: permainan bisa dimainkan di terminal.

---

## 2. `HitType`

```dart
enum HitType { none, hit, partial, miss }   // di file asli, tiap nilai punya komentar ///
```

| Kata | Arti | Alasan dipakai di sini |
|---|---|---|
| `enum` | Tipe dengan himpunan nilai tetap dan terbatas | Hasil penilaian hanya punya 4 kemungkinan; compiler menolak nilai lain |
| `HitType` | Nama tipe (PascalCase) | Dibaca "jenis hasil penilaian" |
| `none` | Belum dievaluasi | Status awal. Tanpa `none`, status awal harus `null`, dan semua kode wajib mengecek null. Dengan `none`, `Letter.type` selalu terisi |
| `hit` | Huruf benar di posisi benar | Biasanya diwarnai hijau |
| `partial` | Huruf ada di kata rahasia, posisi salah | Kuning |
| `miss` | Huruf tidak ada, atau jatahnya sudah habis | Abu-abu |

**Mengapa bukan `String`, `int`, atau `bool`?** `'hit'` mudah salah ketik tanpa ada yang menegur. `0..3` adalah angka ajaib yang tidak bermakna. `bool` hanya muat dua keadaan. Enum memberi nama bermakna sekaligus pagar keamanan tipe.

```text
          +--(pass 1: huruf & posisi sama)-----------> [hit]
 [none] --+--(pass 2: tak hit, jatah masih ada)------> [partial]
          +--(pass 2: tak hit, jatah habis/tak ada)--> [miss]
```

---

## 3. `Letter`

```dart
typedef Letter = ({String char, HitType type});
```

```text
typedef Letter = ({String char, HitType type});
        ^^^^^^   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
        alias    record: 2 field bernama (char, type)

membuat :  (char: 'a', type: HitType.hit)
membaca :  letter.char      letter.type
```

| Kata | Arti | Alasan |
|---|---|---|
| `typedef` | Memberi nama alias untuk sebuah tipe | `Letter` jauh lebih jelas daripada menulis ulang `({String char, HitType type})` di banyak tempat; berubah sekali, berlaku di mana-mana |
| `( {…} )` | **Record** (Dart 3): paket nilai tanpa kelas, dengan field bernama | Satu huruf hanyalah dua data tanpa perilaku, jadi `class` berlebihan |
| `String char` | Field 1: karakter | Dart tidak punya tipe `char`; dipakai `String` satu karakter |
| `HitType type` | Field 2: status penilaian | Memakai enum tadi |

**Mengapa record, bukan class?** Record tidak bisa diubah (immutable), membandingkan isi secara otomatis (`==` dan `hashCode`), dan bebas boilerplate. Konsekuensinya, `evaluateGuess` selalu membuat record baru untuk tiap hasil, dan itu justru yang diinginkan. `typedef` hanya alias, bukan tipe baru: record lain yang bentuknya sama otomatis dianggap `Letter`.

```dart
// Alternatif bila kelak satu huruf butuh perilaku atau validasi sendiri:
class Letter {
  const Letter(this.char, this.type);
  final String char;
  final HitType type;   // catatan: == dan hashCode harus ditulis manual
}
```

---

## 4. Data kata

```dart
const List<String> allLegalGuesses = [...legalWords, ...legalGuesses];
const List<String> legalWords   = ['aback', 'abase', 'abate', 'abbey', 'abbot'];
const List<String> legalGuesses = [ /* 10 kata, termasuk 5 kata di atas */ ];
```

| Kata | Arti | Alasan |
|---|---|---|
| `const` | Konstanta waktu-kompilasi, dibuat sekali dan tidak bisa diubah sama sekali | Daftar kata bersifat tetap; tak ada kode yang bisa tak sengaja menambah atau menghapus isinya, dan tidak ada biaya membangunnya saat berjalan |
| `List<String>` | Daftar berisi teks | |
| `[...a, ...b]` | *Spread*: "menuang" isi dua list ke satu list baru | Menggabungkan tanpa menulis ulang; di konteks `const`, hasilnya juga konstan |
| urutan deklarasi | Deklarasi tingkat-atas tidak bergantung urutan | Itu sebabnya `allLegalGuesses` boleh ditulis sebelum dua daftar yang dipakainya |

```text
legalWords ---+---------------------> Word.random(), Word.fromSeed()   (pilih kata rahasia)
              |
              +---+
                  |
legalGuesses -----+--> allLegalGuesses --> WordUtils.isLegalGuess   (validasi tebakan)
```

**Pelajaran logika:** `allLegalGuesses` sengaja menyertakan `legalWords`. Dengan begitu berlaku sebuah *invarian*: setiap kata yang bisa menjadi jawaban pasti sah diketik pemain. Di cuplikan ini lima kata pertama muncul di kedua daftar, sehingga ada duplikat. `contains` hanya bertanya "ada atau tidak", jadi hasilnya tetap benar, tetapi pada data nyata sebaiknya kedua daftar saling lepas.

---

## 5. `Game`

`Game` menyimpan state satu ronde dan menyediakan operasi untuk UI. Dokumentasinya menyebutnya *state machine* yang pasif: ia tidak menjalankan permainan sendiri, pemanggilnyalah yang menggerakkan lewat `guess` dan `resetGame`.

### 5.1 Konstanta default

```dart
static const int defaultMaxGuesses = 5;
```

| Kata | Arti | Alasan |
|---|---|---|
| `static` | Milik kelas, bukan tiap objek (`Game.defaultMaxGuesses`) | Nilainya sama untuk semua game dan harus terbaca *sebelum* objek ada, karena dipakai di daftar parameter konstruktor |
| `const` | Konstanta waktu-kompilasi | Nilai default parameter wajib konstanta kompilasi |
| `defaultMaxGuesses` | Nama | Memberi nama pada "angka ajaib" 5 |

### 5.2 Konstruktor

```dart
Game({this.maxGuesses = defaultMaxGuesses, this.seed})
    : _wordToGuess = _generateInitialWord(seed),
      _guesses = List<Word>.filled(maxGuesses, Word.empty());
```

| Kata/simbol | Arti | Alasan |
|---|---|---|
| `Game(` | Konstruktor (nama sama dengan kelas) | Titik lahir objek |
| `{ … }` | Parameter bernama opsional | Pemanggilan terbaca jelas: `Game(maxGuesses: 6, seed: 42)`, urutan bebas, boleh dilewati |
| `this.maxGuesses` | *Initializing formal*: nilai parameter langsung disalin ke field | Menggantikan `Game(int maxGuesses) : maxGuesses = maxGuesses` yang bertele-tele |
| `= defaultMaxGuesses` | Nilai default | Harus konstanta kompilasi, itulah sebabnya tadi `static const` |
| `this.seed` | Menyalin ke field `seed` (bertipe `int?`) | Tanpa default berarti `null`, yang kita tafsirkan sebagai "acak" |
| `:` | Awal *initializer list* | Berjalan sebelum body dan sebelum `this` bisa dipakai; tempat mengisi field non-nullable yang bukan `this.x` |
| `_generateInitialWord(seed)` | Mengisi kata rahasia | Metode `static`, sebab metode instance belum boleh dipanggil pada tahap ini |
| `List<Word>.filled(maxGuesses, Word.empty())` | List panjang tetap berisi `maxGuesses` slot kosong | Papan langsung punya semua slot; tak ada `null`, dan list tidak bisa diperpanjang lewat `add` |
| `;` | Tanpa body | Semuanya sudah beres di initializer list |

```text
Game(maxGuesses: 5, seed: null)
  1. this.maxGuesses = 5 ; this.seed = null              <- initializing formals
  2. initializer list (sebelum body, tanpa `this`):
       _wordToGuess = _generateInitialWord(null)         -> Word.random(), mis. [abbey]
       _guesses     = List<Word>.filled(5, Word.empty()) -> [ _ ][ _ ][ _ ][ _ ][ _ ]
  3. body kosong -> objek siap pakai, semua field terisi (tak ada null)
```

**Prinsipnya: objek harus valid sejak lahir.** Setelah konstruktor selesai, kata rahasia pasti ada dan jumlah slot pasti `maxGuesses`, jadi metode lain tidak perlu mengecek null.

**Jebakan halus:** `List.filled(n, x)` mengisi semua slot dengan *objek yang sama*, bukan salinan. Di sini aman karena `Word` tidak pernah diubah di tempat; slot hanya *diganti* (`_guesses[i] = hasil`). Jika objeknya bisa dimutasi, pakai `List.generate(maxGuesses, (_) => Word.empty())` agar tiap slot punya objek sendiri.

### 5.3 Field

| Kode | Arti | Alasan |
|---|---|---|
| `final int maxGuesses;` | `final`: diisi sekali, tidak diganti lagi | Konfigurasi ronde tidak boleh berubah di tengah jalan |
| `final int? seed;` | `?`: boleh `null` | `null` membawa makna "tanpa seed, acak" |
| `Word _wordToGuess;` | Kata rahasia | Tidak `final` karena `resetGame` menggantinya |
| `List<Word> _guesses;` | Papan: `maxGuesses` slot | Tidak `final` karena `resetGame` membuat list baru |
| awalan `_` | Privat tingkat library (file), bukan per kelas | Menyembunyikan state; dunia luar membaca lewat getter (*least privilege*) |

### 5.4 Getter: state turunan

Getter (`get`) dibaca seperti field (`game.didWin`, tanpa kurung) tetapi **dihitung ulang setiap diakses**. Itu disengaja: semua status turunan dihitung dari `_guesses` dan `_wordToGuess`, jadi tidak ada variabel `won` atau `remaining` yang bisa tidak sinkron. Prinsipnya *satu sumber kebenaran* (single source of truth).

```text
_guesses  (satu-satunya sumber data: maxGuesses slot)
   |
   +-- indexWhere(isEmpty) ---------> activeIndex -------> guessesRemaining --+
   |                                                                          |
   +-- lastIndexWhere(isNotEmpty) --> previousGuess -----> didWin ------------+--> didLose
                                                                                  (sisa == 0 && !didWin)
```

Contoh setelah dua tebakan:

```text
indeks   :    0        1        2        3        4   
_guesses : [abbey]  [abide]  [     ]  [     ]  [     ]
                                ^
                                activeIndex = 2
previousGuess    = _guesses[1] = abide
guessesRemaining = maxGuesses - activeIndex = 5 - 2 = 3
```

**Tiga getter sederhana**

| Getter | Kata demi kata dan alasan |
|---|---|
| `Word get hiddenWord => _wordToGuess;` | `=>` (panah) adalah tubuh satu ekspresi yang otomatis di-`return`. Field privat dibuka sebagai *baca-saja*: tanpa setter, nilainya tidak bisa ditimpa dari luar |
| `UnmodifiableListView<Word> get guesses => UnmodifiableListView(_guesses);` | Mengembalikan *view* baca-saja: pembungkus ringan (O(1)) yang tidak menyalin isi dan tetap mengikuti perubahan `_guesses`. `add` atau `[]=` pada view melempar `UnsupportedError`. UI boleh menggambar slot tetapi tidak bisa merusak papan. Beda dengan `List.unmodifiable(_guesses)` yang membuat salinan (snapshot) O(n) dan tidak mengikuti perubahan |
| `int get activeIndex => _guesses.indexWhere((word) => word.isEmpty);` | `indexWhere` mencari indeks elemen pertama yang memenuhi syarat; `(word) => word.isEmpty` adalah fungsi anonim (lambda). Hasilnya indeks slot kosong pertama, atau `-1` bila papan penuh. Ia "penunjuk posisi" yang *diturunkan* dari data, bukan variabel yang harus dirawat |

**`previousGuess`**

```dart
Word get previousGuess {
  final index = _guesses.lastIndexWhere((word) => word.isNotEmpty);
  return index == -1 ? Word.empty() : _guesses[index];
}
```

- `lastIndexWhere` mencari dari belakang slot terisi pertama, yaitu tebakan terakhir. Tidak ada penghitung `lastIndex` yang bisa lupa diperbarui.
- `word.isNotEmpty` berasal dari `Iterable` (`!isEmpty`) dan memakai `isEmpty` milik `Word` yang sudah di-redefinisi (bagian 6): artinya "slot terisi".
- `index == -1 ? A : B` adalah operator ternary. `-1` adalah nilai penanda "tidak ditemukan" (*sentinel*). Jawabannya `Word.empty()` (pola *Null Object*: objek kosong yang valid) alih-alih `null`, sehingga `didWin` bisa langsung menelusurinya tanpa cek null.

**`guessesRemaining`**

```dart
int get guessesRemaining {
  if (activeIndex == -1) return 0;
  return maxGuesses - activeIndex;
}
```

- `if … return` di depan adalah *guard clause*: kasus khusus (-1, papan penuh) ditangani lebih dulu agar rumus utama tetap sederhana. Tanpa guard, -1 menghasilkan `maxGuesses + 1`, angka yang tidak masuk akal.
- Slot berindeks di bawah `activeIndex` sudah terpakai, sehingga sisa = `maxGuesses - activeIndex`.
- `activeIndex` adalah getter, jadi dihitung dua kali di sini (dua pemindaian). Untuk 5 slot tidak terasa, tetapi kebiasaan yang baik adalah `final i = activeIndex;`, seperti yang dilakukan `addGuessToList`.

**`didWin`**

```dart
bool get didWin {
  if (_guesses.first.isEmpty) return false;
  for (final letter in previousGuess) {
    if (letter.type != HitType.hit) return false;
  }
  return true;
}
```

- `_guesses.first.isEmpty`: slot pertama kosong berarti belum ada tebakan, jadi pasti belum menang. Ini guard yang menegaskan maksud; secara perilaku loop di bawah juga akan mengembalikan `false`, karena huruf kosong bertipe `none`.
- `for (final letter in previousGuess)`: `for-in` bisa dipakai pada `Word` karena `Word` adalah `Iterable<Letter>` (bagian 6). `final` berarti variabel loop tidak diubah.
- `return false` di dalam loop adalah *early exit*: satu huruf bukan `hit` sudah membuktikan "tidak semua hit".
- `return true` hanya tercapai bila loop tuntas, yaitu semua huruf `hit`. Ini pola "untuk semua" (universal quantifier).
- Alternatif ringkas: `previousGuess.every((l) => l.type == HitType.hit)`. Hasilnya sama untuk semua kasus, termasuk "belum ada tebakan".

**`didLose`**

```dart
bool get didLose => guessesRemaining == 0 && !didWin;
```

`&&` bersifat *short-circuit*: bila sisa tebakan belum 0, `didWin` tidak perlu dihitung. Bagian `&& !didWin` diperlukan karena menang di tebakan **terakhir** juga membuat sisa 0, padahal itu bukan kekalahan.

| `guessesRemaining == 0` | `didWin` | `didLose` | Situasi |
|---|---|---|---|
| false | false | false | masih bermain |
| false | true | false | menang sebelum tebakan habis |
| true | true | false | menang di tebakan terakhir (alasan `&& !didWin`) |
| true | false | true | kalah |

### 5.5 Metode

**`resetGame`**

```dart
void resetGame() {
  _wordToGuess = _generateInitialWord(seed);
  _guesses = List<Word>.filled(maxGuesses, Word.empty());
}
```

- `void` berarti tidak mengembalikan nilai: ini *perintah* (mengubah state), bukan pertanyaan.
- Dua barisnya sama dengan konstruktor: kembali ke keadaan awal. Itu alasan kedua field tidak `final`.
- Dua konsekuensi: (1) bila `seed` diisi, `Word.fromSeed(seed)` menghasilkan kata yang *sama* lagi, jadi "reset" tidak mengganti kata (berguna untuk tes, meski komentarnya berbunyi "new hidden word"); (2) karena list baru dibuat, view dari `guesses` yang diambil sebelum reset tetap menempel pada list lama, jadi selalu baca ulang getter `guesses`.

**`guess`**

```dart
Word guess(String guess) {
  final result = matchGuessOnly(guess);
  addGuessToList(result);
  return result;
}
```

- Dua langkah berurutan: *hitung* (`matchGuessOnly`, tanpa efek samping), lalu *simpan* (`addGuessToList`, mengubah state). Bila langkah 1 gagal, state belum tersentuh; bila langkah 2 gagal (papan penuh), tidak ada perubahan setengah jalan.
- Memisahkan *pertanyaan* dari *perintah* membuat UI bisa melakukan pratinjau (`matchGuessOnly`) tanpa menyimpan, dan tes bisa memeriksa penilaian tanpa menggerakkan permainan.
- Parameter `guess` memakai nama yang sama dengan metodenya. Legal (di dalam body, `guess` berarti parameter) tetapi membingungkan; `input` atau `text` lebih jelas.

**`isLegalGuess`**

```dart
bool isLegalGuess(String guess) => Word.fromString(guess).isLegalGuess;
```

Rantai: teks → `Word` → getter extension `isLegalGuess` (bagian 7). **Jebakan:** `Word.fromString` melempar `ArgumentError` bila panjang bukan 5, sehingga `isLegalGuess('abc')` *melempar*, bukan mengembalikan `false`. UI harus memastikan panjang 5 lebih dulu, atau menangkap errornya.

**`matchGuessOnly`**

```dart
Word matchGuessOnly(String guess) =>
    Word.fromString(guess).evaluateGuess(_wordToGuess);
```

`Word.fromString(guess)` membangun tebakan mentah (semua `none`), lalu `.evaluateGuess(_wordToGuess)` menilainya terhadap kata rahasia. Kata "Only" berarti `_guesses` tidak disentuh.

**`addGuessToList`**

```dart
void addGuessToList(Word guess) {
  final guessIndex = activeIndex;
  if (guessIndex == -1) {
    throw StateError('No guesses remaining.');
  }
  _guesses[guessIndex] = guess;
}
```

- `final guessIndex = activeIndex;` menyalin hasil getter ke variabel lokal: dihitung sekali, nilainya konsisten di dua tempat.
- `throw StateError(...)`: keadaan objek tidak mengizinkan operasi ini (papan penuh). Bedakan dengan `ArgumentError`: yang itu untuk *argumen* yang salah, sedangkan `StateError` untuk *keadaan* yang salah. Keduanya `Error`, yaitu bug pemanggil, bukan kondisi normal untuk ditangkap.
- Gagal-cepat (*fail fast*): tanpa guard, `_guesses[-1] = guess` akan melempar error dengan pesan yang membingungkan.
- `_guesses[guessIndex] = guess` *mengganti isi slot*, bukan memutasi `Word`. Karena itulah satu objek `Word.empty()` yang dibagi ke semua slot tadi aman.

**`_generateInitialWord`**

```dart
static Word _generateInitialWord(int? seed) =>
    seed == null ? Word.random() : Word.fromSeed(seed);
```

- `static` karena tidak butuh `this`, dan wajib karena dipanggil dari initializer list. `_` menjadikannya privat.
- `int? seed` boleh `null`. Di cabang setelah `:`, Dart "mempromosikan" `seed` dari `int?` menjadi `int` (type promotion) karena sudah pasti tidak null, sehingga `Word.fromSeed(seed)` valid.
- Dipakai oleh konstruktor *dan* `resetGame`: keputusan "bagaimana kata rahasia dipilih" hanya ada di satu tempat (prinsip DRY).

---

## 6. `Word`

### 6.1 Deklarasi kelas

```dart
class Word with IterableMixin<Letter> {
```

| Kata | Arti | Alasan |
|---|---|---|
| `class` | Cetak biru objek | |
| `with` | Menerapkan *mixin*: meminjam implementasi tanpa pewarisan (`extends`) | Satu kelas hanya boleh punya satu `extends`; mixin bisa ditambahkan tanpa mengorbankannya |
| `IterableMixin<Letter>` | Mixin dari `dart:collection` yang mengimplementasikan hampir semua metode `Iterable` berdasarkan satu hal: `iterator`. `<Letter>` adalah jenis elemen (generik) | `Word` *adalah* urutan `Letter`: bisa `for-in`, `map`, `every`, `join`, `toList`, dan lainnya |

`Word` menyimpan list di dalam (`_letters`, privat) dan hanya membuka kemampuan *membaca dan menjelajah*. `extends ListBase<Letter>` akan ikut membuka `add` dan `[]=`, sedangkan `List<Letter>` publik membuka semuanya. Ini komposisi plus delegasi: `Word` *punya* list, bukan *adalah* list.

```text
class Word with IterableMixin<Letter>
 |
 +-- _letters : List<Letter>   [ (a,none) (b,none) (b,none) (e,none) (y,none) ]
 |
 +-- WAJIB kita beri : iterator ----------> _letters.iterator
 |
 +-- GRATIS dari mixin : for-in, map, where, every, any, join, toList,
 |                       contains, first, last, forEach, ...
 |
 +-- KITA TIMPA (@override) :
 |      isEmpty   "semua huruf kosong"      (bawaan: "tak punya elemen")
 |      length    _letters.length           (bawaan: menghitung dengan menjelajah)
 |      toString  "abbey"
 |
 +-- KITA TAMBAH : operator [] (akses indeks), toStringVerbose()
```

### 6.2 Empat cara membuat `Word`

| Konstruktor | Cara kerja | Kenapa ada |
|---|---|---|
| `Word(this._letters)` | Membungkus list yang diberikan | Pintu dasar; dipakai factory lain dan `evaluateGuess` |
| `factory Word.empty()` | 5 `Letter` kosong (`char: ''`, `none`) | Pengisi slot yang belum terisi (*Null Object*); `isEmpty` mengenalinya |
| `factory Word.fromString(guess)` | Validasi panjang → huruf kecil → pecah → bungkus | Satu-satunya jalan teks masuk menjadi `Word`, jadi validasi cukup di sini |
| `factory Word.random()` | Pilih indeks acak dari `legalWords` | Kata rahasia ronde baru |
| `factory Word.fromSeed(seed)` | `legalWords[seed % legalWords.length]` | Kata rahasia yang bisa diulang persis |

`factory` adalah konstruktor yang boleh menjalankan pernyataan bebas (`if`, `throw`, variabel lokal) lalu mengembalikan objek lewat `return`, tanpa akses ke `this`. Cocok untuk pola "siapkan bahannya dulu, baru bangun objeknya". Nama seperti `Word.empty` menjelaskan *cara* objek dibuat.

**`Word.fromString`**

```dart
factory Word.fromString(String guess) {
  if (guess.length != 5) {
    throw ArgumentError.value(guess, 'guess', 'Must be exactly 5 characters long.');
  }
  final letters = guess
      .toLowerCase()
      .split('')
      .map((char) => (char: char, type: HitType.none))
      .toList();
  return Word(letters);
}
```

```text
"AbBeY"
  --toLowerCase()-->  "abbey"
  --split('')------>  ['a', 'b', 'b', 'e', 'y']
  --map(...)------->  5 record (char: 'a', type: none) ...      [lazy]
  --toList()------->  List<Letter>
  --Word(...)------>  Word
```

- Validasi ada di batas masuk (*validate at the boundary*): setelah gerbang ini, semua kode lain boleh yakin `Word` berisi 5 huruf.
- `ArgumentError.value(nilai, nama, pesan)` adalah error standar untuk argumen yang salah dan menyertakan nilai penyebabnya.
- `toLowerCase()` menormalkan input: `'ABBEY'` dan `'abbey'` dianggap sama, cocok dengan daftar kata berhuruf kecil.
- `.toList()` diperlukan karena `map` bersifat *malas* (lazy): hasilnya baru dihitung saat dijelajahi, sedangkan `Word` butuh `List` yang stabil dan bisa diakses lewat indeks.

**`Word.random` dan `Word.fromSeed`**

```dart
factory Word.random() {
  final random = Random();
  final nextWord = legalWords[random.nextInt(legalWords.length)];
  return Word.fromString(nextWord);
}

factory Word.fromSeed(int seed) =>
    Word.fromString(legalWords[seed % legalWords.length]);
```

- `random.nextInt(n)` menghasilkan bilangan bulat 0 sampai n-1, persis rentang indeks yang valid.
- `seed % n` memetakan bilangan *berapa pun* ke 0..n-1. Di Dart, `%` selalu menghasilkan nilai tak-negatif, sehingga seed negatif pun aman.
- Keduanya memilih dari `legalWords` (jawaban), bukan `legalGuesses`. Seed yang sama menghasilkan kata yang sama, sehingga tes bisa diulang persis.
- `random()` memakai blok `{}` karena butuh beberapa pernyataan; `fromSeed` cukup satu ekspresi dengan `=>`.

### 6.3 Anggota `Word`

| Kode | Kata demi kata | Alasan |
|---|---|---|
| `final List<Letter> _letters;` | `final`: referensi tidak diganti; `_`: privat | Menyembunyikan list. Komentarnya menyebut "unmodifiable", padahal list-nya tidak dibungkus; keamanannya berasal dari enkapsulasi, bukan dari tipe |
| `@override Iterator<Letter> get iterator => _letters.iterator;` | `@override` menandai penimpaan anggota warisan (compiler menegur bila tidak cocok) | Satu-satunya syarat `IterableMixin`; semua kemampuan lain mengalir dari sini |
| `@override bool get isEmpty => every((letter) => letter.char.isEmpty);` | `every` benar bila semua elemen memenuhi syarat | Bawaan `isEmpty` berarti "tanpa elemen", yang tidak pernah benar untuk `Word` berisi 5 huruf. Di-redefinisi ke makna domain: "semua huruf kosong" = slot belum terisi. `isNotEmpty` ikut mengikuti |
| `@override int get length => _letters.length;` | Menimpa `length` | Bawaannya menghitung dengan menjelajah; di sini langsung dari list |
| `Letter operator [](int i) => _letters[i];` | `operator []` mendefinisikan sintaks `word[i]` | `Iterable` tidak punya akses indeks; `evaluateGuess` membandingkan posisi demi posisi |
| `@override String toString() => _letters.map((letter) => letter.char).join().trim();` | `map` mengambil `char`; `join()` menggabung tanpa pemisah; `trim()` membuang spasi di ujung | Mengubah `Word` kembali menjadi teks `abbey` (untuk `isLegalGuess`, cetak, debug); `trim()` sekadar pengaman tambahan |
| `String toStringVerbose() => … '${letter.char} - ${letter.type.name}' … .join('\n')` | `${...}` adalah interpolasi; `.name` adalah nama enum sebagai teks; `join('\n')` memberi satu huruf per baris | Alat debug dan permainan via terminal |

---

## 7. `WordUtils` (extension)

```dart
extension WordUtils on Word { ... }
```

| Kata | Arti | Alasan |
|---|---|---|
| `extension` | Menambah anggota ke tipe yang sudah ada tanpa mengubah atau mewarisinya | Memisahkan *struktur data* (`Word`) dari *aturan permainan* (validasi dan penilaian), sehingga `Word` tetap ramping |
| `WordUtils` | Nama extension | |
| `on Word` | Tipe yang diperluas | Di dalam extension, `this` adalah `Word` itu; `length`, `this[i]`, dan `toString()` otomatis merujuk ke `Word` tersebut |

### 7.1 `isLegalGuess`

```dart
bool get isLegalGuess => allLegalGuesses.contains(toString());
```

`toString()` mengubah `Word` menjadi teks agar bisa dibandingkan dengan daftar `String`. `contains` pada `List` memindai satu per satu (O(m) untuk m kata). Untuk data kecil tidak masalah, tetapi untuk puluhan ribu kata yang sering dicek, `Set` (pencarian rata-rata O(1)) lebih tepat:

```dart
final _legalSet = allLegalGuesses.toSet();            // top-level: dibuat sekali
bool get isLegalGuess => _legalSet.contains(toString());
```

### 7.2 `evaluateGuess`: inti logika

```dart
Word evaluateGuess(Word hiddenWord) {
  assert(isLegalGuess);                                                  // (1)
  final result =
      List<Letter>.filled(length, (char: '', type: HitType.none));       // (2)
  final unmatchedHiddenLetterCounts = <String, int>{};                   // (3)

  for (var i = 0; i < length; i++) {                                     // (4) PASS 1
    final guessChar = this[i].char;
    final hiddenChar = hiddenWord[i].char;
    if (guessChar == hiddenChar) {
      result[i] = (char: guessChar, type: HitType.hit);                  // (5)
    } else {
      final unmatchedCount = unmatchedHiddenLetterCounts[hiddenChar] ?? 0;
      unmatchedHiddenLetterCounts[hiddenChar] = unmatchedCount + 1;      // (6)
    }
  }

  for (var i = 0; i < length; i++) {                                     // (7) PASS 2
    if (result[i].type == HitType.hit) continue;                         // (8)
    final guessChar = this[i].char;
    final unmatchedCount = unmatchedHiddenLetterCounts[guessChar] ?? 0;  // (9)
    final isPartial = unmatchedCount > 0;                                // (10)
    if (isPartial) {
      unmatchedHiddenLetterCounts[guessChar] = unmatchedCount - 1;       // (11)
    }
    result[i] = (
      char: guessChar,
      type: isPartial ? HitType.partial : HitType.miss,                  // (12)
    );
  }

  return Word(result);                                                   // (13)
}
```

| # | Kata demi kata | Alasan |
|---|---|---|
| 1 | `assert` melempar error bila syaratnya salah, hanya aktif saat debug (mis. Flutter debug atau `--enable-asserts`) | Menuliskan *prasyarat* ("hanya untuk tebakan sah") sebagai kode yang bisa diperiksa, tanpa biaya di rilis |
| 2 | `length` adalah panjang `this` (5); `filled` mengisi tiap slot dengan record placeholder | Buffer hasil berukuran sama; setiap indeks pasti ditimpa, di pass 1 (hit) atau pass 2 (partial/miss) |
| 3 | Literal `Map` bertipe `String → int` | *Tabel frekuensi*: berapa banyak tiap huruf rahasia yang belum "terkunci" oleh hit. Inilah **jatah** huruf yang masih bisa dibagikan sebagai partial |
| 4 | Loop berindeks klasik; `var` karena `i` berubah | Perlu *indeks* untuk membandingkan posisi yang sama di dua kata; `for-in` tidak memberi indeks |
| 5 | Membandingkan huruf tebakan dan rahasia di posisi `i` | Hit ditetapkan lebih dulu: posisi dan huruf cocok, tidak butuh jatah |
| 6 | `map[k]` bertipe `int?` (null bila kunci belum ada); `??` berarti "pakai nilai kanan bila kiri null" | Posisi ini bukan hit, jadi huruf rahasia di sini masih bebas dan masuk ke jatah. Huruf rahasia yang sudah hit tidak dihitung |
| 7 | Loop kedua | Jatah partial baru boleh dibagikan setelah *semua* hit diketahui |
| 8 | `continue` melompat ke iterasi berikutnya | Posisi yang sudah hit selesai, jangan dinilai ulang |
| 9 | Mengambil jatah untuk huruf tebakan | Kunci tidak ada berarti jatah 0 |
| 10 | Boolean bernama | Memberi nama pada kondisi membuat baris sesudahnya terbaca seperti kalimat |
| 11 | Mengurangi jatah | *Satu huruf rahasia hanya boleh dipakai sekali*; posisi tebakan berikutnya dengan huruf sama akan kehabisan |
| 12 | Ternary di dalam record | Memutuskan hasil akhir posisi non-hit |
| 13 | Membungkus hasil menjadi `Word` | Mengembalikan objek **baru**; `this` tidak diubah. Fungsi ini murni (*pure*): input sama, output sama, mudah dites |

**Jejak pada kata dari daftar** (rahasia `abate`, tebakan `abbey`; sudah saya verifikasi dengan menjalankan algoritma yang sama):

```text
rahasia  : a b a t e
tebakan  : a b b e y
indeks   : 0 1 2 3 4

PASS 1  (cari hit; catat huruf rahasia yang belum terkunci)
  i=0  a == a                -> hit
  i=1  b == b                -> hit
  i=2  b != a                -> counts[a] = 1
  i=3  e != t                -> counts[t] = 1
  i=4  y != e                -> counts[e] = 1
  counts = { a:1, t:1, e:1 }

PASS 2  (bagikan jatah untuk partial)
  i=0  sudah hit             -> lewati
  i=1  sudah hit             -> lewati
  i=2  'b'  counts[b] = 0    -> miss      (satu-satunya b rahasia sudah dipakai hit di i=1)
  i=3  'e'  counts[e] = 1    -> partial   (counts[e] menjadi 0)
  i=4  'y'  counts[y] = 0    -> miss

hasil    : hit  hit  miss  partial  miss
```

Perhatikan `b` kedua di tebakan. Pendekatan naif ("huruf ini ada di kata rahasia?") akan memberinya `partial`, padahal `b` satu-satunya di `abate` sudah terpakai oleh hit. Penghitung jatah mencegahnya.

**Mengapa harus dua putaran?** Karena hit harus mengunci huruf rahasia *sebelum* partial boleh mengambilnya (contoh ilustrasi, bukan dari daftar kata):

```text
rahasia (ilustrasi): c r a n e
tebakan            : e x i l e

Satu putaran kiri ke kanan (SALAH):
  i=0  'e' ada, jatah e = 1  -> partial, jatah e menjadi 0
  i=4  'e' == 'e'            -> hit  (e rahasia terhitung DUA kali)

Dua putaran (BENAR):
  PASS 1: i=4 hit.  counts = { c:1, r:1, a:1, n:1 }   (tanpa e: sudah terkunci oleh hit)
  PASS 2: i=0 'e' -> counts[e] = 0 -> miss
```

**Kompleksitas:** waktu O(n) dengan n = 5 (dua putaran), memori tambahan hanya sebuah map kecil (paling banyak 5 kunci).

---

## 8. Catatan kritis

Menemukan celah seperti ini adalah bagian dari belajar membentuk logika yang aman, cepat, dan hemat resource.

| Temuan | Dampak | Perbaikan singkat |
|---|---|---|
| `legalWords` dan `legalGuesses` tumpang tindih di cuplikan | Duplikat di `allLegalGuesses`; hasil `contains` tetap benar, memori sedikit boros | Jaga kedua daftar saling lepas |
| `isLegalGuess('abc')` *melempar* `ArgumentError` | UI error bila tidak menjaga panjang | Cek `length == 5` dulu, atau ubah agar mengembalikan `false` |
| Angka `5` ditulis di dua tempat (`Word.empty`, `Word.fromString`) | Mengubah satu, lupa yang lain | Konstanta `static const wordLength = 5` |
| `maxGuesses` tidak divalidasi | `0` membuat `didWin` melempar `StateError` (`_guesses.first` pada list kosong); nilai negatif melempar error di `List.filled` | `assert(maxGuesses > 0)` di initializer list |
| `assert(isLegalGuess)` hanya hidup saat debug | Di rilis, kata tidak sah diproses begitu saja | UI tetap wajib memanggil `isLegalGuess` |
| `allLegalGuesses.contains` memindai list | O(m) per pengecekan | `Set` yang dibuat sekali |
| `activeIndex` dihitung dua kali di `guessesRemaining` | Pemindaian ganda | Variabel lokal |
| Parameter `guess` bernama sama dengan metode `guess`; `_letters` disebut "unmodifiable" tetapi tidak dibungkus | Membingungkan; jaminan hanya dari enkapsulasi | Ganti nama parameter; perbaiki komentar atau bungkus dengan `List.unmodifiable` |

---

## 9. Latihan

1. Telusuri dengan tangan `evaluateGuess` untuk rahasia `abbot` dan tebakan `abort`, lengkap dengan isi `counts` setelah pass 1. *(Kunci: hit, hit, partial, miss, hit.)*
2. Tulis ulang `didWin` dengan `every`, lalu buktikan kasus "belum ada tebakan" tetap `false`.
3. Ganti `contains` dengan `Set`, dan putuskan di mana set itu dibuat agar tidak terbangun ulang tiap panggilan.
4. Tambahkan `assert(maxGuesses > 0)` ke konstruktor, lalu jelaskan apa yang berubah pada `Game(maxGuesses: 0)`.

Jika Anda mau, saya bisa menjadikan semua ini sebuah doc yang bisa Anda edit di sini, bagikan, atau unduh sebagai Word, PDF, atau Markdown.
