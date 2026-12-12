# Laporan Pembuatan Sistem — Minggu 5

## Implementasi Modul KRS Bagian 1 — Schema, Chain of Responsibility & Query Prasyarat

> **Proyek:** SEVIMA-Mini (Sistem Informasi Akademik) — Modul Kartu Rencana Studi (KRS) — Minggu 5  
> **Mata Kuliah:** Pemrograman Berorientasi Objek (OOP) — AI-First Development  
> **Repository Minggu 5:** https://github.com/hauraamandanasyiwa-ai/sevima-minggu-5  
> **Arsip Branch Utama:** https://github.com/hauraamandanasyiwa-ai/sevima-mini-uml/tree/minggu-5  
> **Versi PDF (Download Langsung):** [Laporan-Pembuatan-SEVIMA-Minggu-5.pdf](https://raw.githubusercontent.com/hauraamandanasyiwa-ai/sevima-minggu-5/main/docs/Laporan-Pembuatan-SEVIMA-Minggu-5.pdf)

---

## 1. Ringkasan & Tujuan Pembuatan

Pembangunan fondasi Modul KRS menggunakan FastAPI, SQLAlchemy 2.0, dan Pydantic v2. Mencakup perancangan skema database KRS ber-constraint ketat, layanan KRSManager bebas logika HTTP, rantai validasi berbasis pola Chain of Responsibility, serta optimasi query prasyarat SQL.

## 2. Komponen & Fitur Utama yang Dibangun

- Skema database KRS (mata_kuliah, prerequisites self-referencing M2M, krs, krs_detail, skala_nilai, mahasiswa) dilengkapi CHECK CONSTRAINT dan UNIQUE CONSTRAINT.
- KRSManager Service sebagai pintu tunggal lapisan bisnis dengan Dependency Injection validator, row lock with_for_update(), dan penjaga status DRAFT/REVISION.
- Rantai validasi (Chain of Responsibility + Template Method): DuplicateValidator -> SKSValidator (MAX_SKS = 24) -> ConflictValidator (irisan interval <) -> PrerequisiteValidator.
- Query prasyarat menggunakan pola NOT EXISTS yang dioptimasi indeks beserta analisis EXPLAIN (sql/explain_benchmark.sql & docs/QUERY-PRASYARAT-EXPLAIN.md).
- Unit & integration test di tests/test_validators.py dan tests/test_krs_manager.py beserta ADR-001 dan AI Usage Log.

## 3. Struktur File & Artefak Utama

| File / Modul | Deskripsi & Peran |
| :--- | :--- |
| [`app/models/krs.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-5/blob/main/app/models/krs.py) | Model ORM skema KRS, mata kuliah, dan prasyarat |
| [`app/services/krs_manager.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-5/blob/main/app/services/krs_manager.py) | Service utama add_course, remove_course, validate_krs |
| [`app/validators/base.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-5/blob/main/app/validators/base.py) | Kerangka Chain of Responsibility & ValidationResult |
| [`app/queries/prerequisite.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-5/blob/main/app/queries/prerequisite.py) | Query SQL NOT EXISTS pemeriksaan prasyarat |
| [`sql/schema_mysql.sql`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-5/blob/main/sql/schema_mysql.sql) | DDL skema MySQL lengkap dengan indeks & constraint |
| [`tests/test_validators.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-5/blob/main/tests/test_validators.py) | Unit test keempat validator KRS |

## 4. Pengujian, Validasi & Cara Menjalankan

Pengujian seluruh validator KRS, integrasi KRSManager, serta benchmark EXPLAIN untuk memastikan efisiensi query prasyarat.

```bash
pip install -r requirements.txt && pytest -v && uvicorn app.main:app --reload
```

## 5. Riwayat Commit GitHub (Minggu 5)

| Commit | Tanggal | Pesan Commit |
| :--- | :--- | :--- |
| [`6823a6f`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-5/commit/6823a6f) | 2026-11-20 | feat(krs): implementasi modul KRS Minggu 5 (schema, validators, KRSManager, query prasyarat, tests, docs) |
