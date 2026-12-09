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
