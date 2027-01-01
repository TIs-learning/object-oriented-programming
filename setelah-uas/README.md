## Modul 1 — Defensive Programming & Sistem Tangguh (`CS-IAS-3`)

**Fokus:** Memastikan objek tidak pernah lahir atau berubah dalam kondisi cacat (*class invariants*).

* **Konsep Inti:** *Guard clauses*, *Custom Exceptions*, *Nullable Reference Types* (`?`, `??`, `?.`), `readonly` & *immutability*, serta perbedaan `class` vs `record` / `struct` di memori C#.
* **Drill Praktik:**
  * \[ \] **Drill 1.1:** Buat *custom exception* (`SaldoTidakCukupException`, `DataTidakValidException`) dan terapkan pada simulasi transaksi rekening tanpa satu pun *silent failure*.
  * \[ \] **Drill 1.2:** Refactor kelas model agar properti identitas bersifat *immutable* (`init` / `readonly`) dan aman dari `NullReferenceException`.

---

## Modul 2 — Generics & Fundamental Data Structures (`CS-SDF-3`, `CL-AL-12`)

**Fokus:** Meninggalkan ketergantungan pada array statis (`T[]`) dan mengintegrasikan struktur data ke dalam desain OOP.

* **Konsep Inti:** `List<T>`, `Dictionary<TKey, TValue>`, `HashSet<T>`, `Queue<T>`, `Stack<T>`, `IEnumerable<T>`, kompleksitas akses data ($O(1)$ vs $O(n)$), serta membuat kelas generik sendiri dengan *type constraints* (`where T : ...`).
* **Drill Praktik:**
  * \[ \] **Drill 2.1:** Buat kelas generik `Repository<TKey, TEntity>` berbasis `Dictionary<TKey, TEntity>` dengan operasi CRUD lengkap dan validasi duplikasi kunci.
  * \[ \] **Drill 2.2:** Simulasikan antrean layanan (`Queue<T>`) dan fitur *Undo/Redo* (`Stack<T>`) dalam satu aplikasi konsol.

---

## Modul 3 — Kontrak Sistem, SOLID & Design Patterns (`CPMK 3`)

**Fokus:** Mengelola ketergantungan (*loose coupling*) agar sistem mudah diubah tanpa merusak kode lama.

* **Konsep Inti:**
  * `interface` sebagai kontrak perilaku vs `abstract class` sebagai kerangka dasar.
  * 5 Prinsip **SOLID** & *Composition over Inheritance*.
  * Pola Desain Esensial di C#: **Strategy**, **Factory**, **Repository**, **Observer** (memakai `event` & `delegate` C#), dan **Decorator**.
* **Drill Praktik:**
  * \[ \] **Drill 3.1 (Strategy + OCP):** Sistem perhitungan diskon/ongkir di mana penambahan aturan baru tidak perlu mengubah `if-else` di kelas utama.
  * \[ \] **Drill 3.2 (Observer via Event C#):** Sistem notifikasi stok menipis yang memicu beberapa *subscriber* (Log Console, Alert, Restock) secara terpisah.
  * \[ \] **Drill 3.3 (Factory + DI sederhana):** Pembuatan objek pembayaran/notifikasi lewat *Factory* dan injeksi dependensi melalui *constructor*.

---

## Modul 4 — Proyek Skala Menengah & Unit Testing (`CPMK 2`, `CS-SDF-4`)

**Fokus:** Membuktikan kemampuan arsitektur pada skala 15–25 *class* yang teruji otomatis.

* **Target Proyek (Pilih 1, kerjakan tanpa AI):**
  * Sistem Manajemen Kasir & Inventori Multi-Cabang, **atau**
  * Sistem Ticketing & Antrean Event dengan Aturan Harga Dinamis.
* **Syarat Lulus:**
  * \[ \] Multi-project dalam 1 `.sln` (pisahkan `Domain`, `Services`, `Infrastructure/Storage` JSON/CSV, dan `ConsoleApp`/UI).
  * \[ \] Nol `Console.*` di luar proyek UI.
  * \[ \] Menerapkan minimal 2 struktur data generik, 2 *design pattern* yang relevan, dan *custom exception*.
  * \[ \] Dilengkapi minimal **10 Unit Test** otomatis menggunakan **xUnit / NUnit** (menguji kasus normal maupun kasus gagal/ekstrem).
