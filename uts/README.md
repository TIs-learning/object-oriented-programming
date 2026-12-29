# PBO C# — Sprint Pra-UTS (Hard Mode: Practice & Live-Coding First)

Target: bukan hafal definisi slide, tapi **refleks nulis kode bersih dari file kosong** dan lolos *live coding* tanpa bantuan AI.

## Aturan Main
- **Rasio 80/20:** 20% paham cara kerja memori & *trade-off*, 80% nulis kode, bikin *error*, dan lolos *test case*.
- **Zero AI Copy-Paste:** semua file `.cs` diketik dari nol.
- **Definisi Lulus per Modul:** kode jalan, lolos semua *test case* ekstrem, dan sanggup ditulis ulang dengan *timer*.

---

## Pert 2: Paradigma Pemrograman & Dasar C#

**Mental Model Secukupnya**
- Beda eksekusi **Stack (Value Type)** vs **Heap (Reference Type)**.
- Masalah presisi `double` (IEEE 754) vs `decimal` untuk uang, *integer overflow* (`checked`/`unchecked`), serta `const` vs `readonly`.
- Alur kode prosedural (*mutable state*) vs fungsional (*pure function*) vs OOP (*state + behavior*).

**Drill Praktik & Test Case**
- [ ] **Drill 2.1 — Bukti Overflow:** jumlahkan `int.MaxValue + 1` di dalam blok `unchecked` lalu `checked` dan tangkap `OverflowException`-nya.
- [ ] **Drill 2.2 — Bukti Jebakan Uang:** jumlahkan `0.1` sebanyak `10` kali pakai `double` vs `decimal`, bandingkan hasilnya dengan `1.0` / `1.0m`.
- [ ] **Drill 2.3 — Bandingkan Gaya:** selesaikan hitung jumlah kuadrat bilangan genap dengan 2 versi fungsi terpisah (prosedural mutasi variabel vs fungsi murni tanpa ubah variabel luar).
- [ ] **Boss Fight Pert 2 (Timer 25 menit):** buat CLI mini kalkulator aritmatika lengkap (`+`, `-`, `*`, `/`, `%`, pangkat 2) pakai `decimal` yang aman dari pembagian `0` dan *overflow*.

---

## Pert 3: Konversi, Percabangan, Perulangan & Fungsi

**Mental Model Secukupnya**
- Jebakan `(int)9.78` (potong) vs `Convert.ToInt32(9.78)` (bulat) vs *Banker's Rounding* (`2.5 -> 2`).
- *Defensive parsing* pakai `TryParse` + `out` (anti-crash saat user input huruf/kosong).
- **Guard Clauses** (*early return*), *C# Switch Expression*, dan alasan menghindari variabel `static` global di level kelas.

**Drill Praktik & Test Case**
- [ ] **Drill 3.1 — Input Anti-Jebol:** buat fungsi helper `ReadDoubleInRange(string prompt, double min, double max)` pakai `while` + `double.TryParse`.
  - *Test wajib lolos:* input kosong (Enter), teks `"abc"`, angka `-5`, angka `105` -> program tidak boleh *crash* dan wajib minta ulang.
- [ ] **Drill 3.2 — Konversi & Rentang:** program input `1–100` (`<= 10` ke `double`, `> 10` ke `float`, di luar rentang tolak) tanpa *nested `if`* dalam.
- [ ] **Drill 3.3 — Switch Expression:** ubah penentuan grade (`A–E`) dan status lulus menjadi *switch expression* murni (`>= 80 => "A"`).
- [ ] **Boss Fight Pert 3 (Timer 30 menit):** bangun ulang kalkulator nilai mahasiswa berbobot (`10/20/30/40%` + NIM, Nama, Matkul, Grade, Lulus/Tidak) **tanpa satu pun variabel `static` global**, loop ulang pakai `do-while` + `.ToUpper()`, dan lolos semua tes input ngawur.

---

## Pert 4: Array & Algoritma Manual

**Mental Model Secukupnya**
- **Reference Aliasing:** mengirim `int[]` ke fungsi berarti mengirim alamat Heap (ubah di fungsi = ubah array asli).
- *Defensive copy* sebelum mutasi vs *in-place mutation*.
- Biaya operasi array statis & kompleksitas dasar ($O(n)$, $O(\log n)$, $O(n^2)$).

**Drill Praktik & Test Case** *(Aturan Terlarang: NO `System.Linq`, NO `Array.Sort()`, NO `Array.Reverse()`, NO `Math.Pow()`)*
- [ ] **Drill 4.1 — Bukti Aliasing:** buat fungsi yang mengubah `arr[0] = 999`, buktikan array di `Main` ikut berubah, lalu buat versi aman yang mengembalikan salinan array baru.
- [ ] **Drill 4.2 — Two-Pointer Reverse:** balik urutan array secara *in-place* tanpa bikin array kedua.
  - *Test wajib lolos:* array panjang genap, panjang ganjil, panjang `1`, dan panjang `0`.
- [ ] **Drill 4.3 — Manual Sorting & Searching:** tulis sendiri Selection/Insertion Sort (ascending & descending) + **Binary Search** pada array terurut.
  - *Test wajib lolos:* angka kembar, angka negatif, target di indeks pertama/terakhir, dan target tidak ditemukan (kembalikan `-1`).
- [ ] **Boss Fight Pert 4 (Timer 45 menit):** program pengolah array ukuran dinamis (input user) dengan menu: sort naik/turun (tanpa merusak array asli), cari angka (*Binary Search*), hitung `Min`, `Max`, `Sum`, `Average`, `Median`, dan total kuadrat bilangan genap (`j * j`).

---

## Pert 5: Class, Object & Komposisi Multi-File

**Mental Model Secukupnya**
- **True OOP (Tell, Don't Ask):** *method* mengolah *field* milik objeknya sendiri (`this`), bukan minta ulang parameter mentah dari luar.
- **SRP (Separation of Concerns):** *class* model haram punya `Console.ReadLine`/`WriteLine`; semua I/O hanya di `Program.cs`.
- **Composition (Has-A):** satu objek menampung objek/array objek lain, serta struktur proyek `.sln` + `.csproj` + `namespace`.

**Drill Praktik & Test Case**
- [ ] **Drill 5.1 — Refactor Anti-Prosedural:** bangun ulang `Persegi` dan `PersegiPanjang` di file terpisah agar `HitungLuas()` dan `HitungKeliling()` tidak butuh parameter (pakai *state* internal).
- [ ] **Drill 5.2 — Bukti Reference Object:** buat `Pegawai b = a;`, ubah nama lewat `b`, buktikan `a` ikut berubah, lalu tangani kemungkinan objek `null`.
- [ ] **Boss Fight Pert 5 (Timer 50 menit):** bangun proyek `.sln` studi kasus **Peternakan Sapi** (`Models/Sapi.cs`, `Models/Pakan.cs`, `Models/Peternak.cs`, `Program.cs`).
  - *Syarat lulus:* `Peternak` menyimpan `Sapi[]`, menghitung total harga seluruh sapi dan status kelayakan kandang (`3.5 m²/ekor`) dari *state* internalnya, dan **0 baris `Console.*`** di folder `Models`.

---

## Pert 7: Constructor, Access Modifier, Encapsulation & Overloading

**Mental Model Secukupnya**
- **Class Invariants & Fail-Fast:** objek mustahil lahir/berubah jadi cacat; tolak data rusak pakai `ArgumentException` / `ArgumentOutOfRangeException` (bukan diam-diam ubah ke `0` atau potong *string*).
- **Real Encapsulation:** *private backing field*, `private set`/`readonly` untuk identitas permanen (seperti `NIP`), dan *constructor chaining* (`: this(...)`).
- **DRY Overloading:** pahami *overload resolution* dan teruskan overload sedikit parameter ke overload terlengkap agar rumus hanya ditulis 1 kali.

**Drill Praktik & Test Case**
- [ ] **Drill 7.1 — Guard & Fail-Fast:** bangun *property* `Age` (tolak `< 17` atau `> 65`) dan `NIP` (*immutable*, wajib 5 digit angka); uji dengan input cacat dan tangkap di `try-catch` pada `Program.cs`.
- [ ] **Drill 7.2 — Constructor Chaining:** buat minimal 2 *constructor* pada satu *class* yang saling memanggil dengan `: this(...)`.
- [ ] **Drill 7.3 — DRY Overloading:** buat 4 versi `HitGaji` (1, 2, 3, 4 parameter) di mana versi 1–3 hanya meneruskan ke versi 4; uji kasus *ambiguous overload* biar tahu pesan *compiler error*-nya.
- [ ] **Boss Fight Pert 7 (Timer 45 menit):** bangun ulang sistem `Pegawai` tahan banting: semua nominal uang pakai `decimal`, validasi *fail-fast*, format cetak `ToString("N0")` hanya di `Program.cs`, dan uji semua skenario sukses + gagal lewat blok `try-catch`.

---

## Final Boss — Simulasi Live Coding Pra-UTS (Timer 90 Menit, File Kosong, No AI)

Bangun **Mini Sistem Penggajian / Inventori Berbasis Console** dalam 1 `.sln` multi-file yang menggabungkan semua modul:
- [ ] Minimal 2 *class* model saling terhubung via **Composition** (mis. `Perusahaan` menampung `Pegawai[]` atau `Gudang` menampung `Produk[]`).
- [ ] Nol `Console.*` di *class* model; seluruh I/O dan `try-catch` ada di `Program.cs`.
- [ ] Validasi input konsol anti-crash (`TryParse`) + validasi domain *fail-fast* (*exception*).
- [ ] Minimal 1 *constructor chaining*, 1 *immutable property*, dan 1 *DRY method overloading*.
- [ ] Fitur sorting & pencarian data di dalam array objek **ditulis manual tanpa LINQ / `Array.Sort()`**.
- [ ] Semua uang/nominal pakai `decimal` dan tampil dengan format `N0`.

---

## Target Eksekusi 2 Hari

| Hari | Blok | Fokus | Status |
| :--- | :--- | :--- | :---: |
| Hari 1 | Blok 1 | Pert 2 (Drill + Boss Fight) | [ ] |
| Hari 1 | Blok 2 | Pert 3 (Drill + Boss Fight) | [ ] |
| Hari 1 | Blok 3 | Pert 4 (Drill + Boss Fight) | [ ] |
| Hari 2 | Blok 1 | Pert 5 (Drill + Boss Fight) | [ ] |
| Hari 2 | Blok 2 | Pert 7 (Drill + Boss Fight) | [ ] |
| Hari 2 | Blok 3 | **Final Boss Live Coding (90 menit)** | [ ] |
