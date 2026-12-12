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

## 6. Lampiran Cuplikan Kode Utama (Minggu 5)

### `app/validators/base.py` ([Lihat kode lengkap di GitHub (67 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-5/blob/main/app/validators/base.py))

````python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import Optional

from sqlalchemy.orm import Session

from app.models.krs import MataKuliah


@dataclass(frozen=True)
class ValidationResult:
    """Hasil validasi yang immutable (frozen) agar tidak bisa diubah setelah dibuat."""

    ok: bool
    message: str = ""


@dataclass
class KRSContext:
    """Wadah data (context object) yang diteruskan di sepanjang rantai validator.

    Dengan satu objek context, semua validator memiliki tanda tangan method yang
    seragam walaupun kebutuhan datanya berbeda.
    """

    nim: str
    semester: str
    existing_courses: list[MataKuliah]
    new_course: MataKuliah
    session: Session


class Validator(ABC):
    """Kelas abstrak induk untuk pola Chain of Responsibility + Template Method.

    - Logika merantai (`set_next`, `validate`) ditulis sekali di kelas induk.
    - Setiap turunan wajib mengimplementasikan `check(context)` untuk satu aturan saja.
    """

    def __init__(self) -> None:
        self._next: Optional["Validator"] = None

    def set_next(self, validator: "Validator") -> "Validator":
        """Menyimpan validator berikutnya dan mengembalikannya untuk chaining."""
        self._next = validator
        return validator

    def validate(self, context: KRSContext) -> ValidationResult:
        """Mesin rantai (Template Method): berhenti pada kegagalan pertama (fail-fast)."""
        result = self.check(context)
        if not result.ok or self._next is None:
            return result
        return self._next.validate(context)

    @abstractmethod
# ... (dipotong untuk ringkasan laporan; total 67 baris — lihat lengkap di GitHub)
````
### `app/services/krs_manager.py` ([Lihat kode lengkap di GitHub (254 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-5/blob/main/app/services/krs_manager.py))

````python
from typing import Optional

from sqlalchemy import select
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import Session, selectinload

from app.exceptions import (
    CourseNotFoundError,
    KRSNotFoundError,
    KRSStatusError,
    KRSValidationError,
    MahasiswaNotFoundError,
)
from app.models.krs import (
    EDITABLE_KRS_STATUSES,
    KRS,
    KRSDetail,
    KRSStatus,
    MataKuliah,
)
from app.models.mahasiswa import Mahasiswa
from app.validators import (
    KRSContext,
    SKSValidator,
    ValidationResult,
    Validator,
    build_validation_chain,
    default_validators,
)


class KRSManager:
    """Service layer pintu tunggal untuk mengelola Kartu Rencana Studi (KRS).

    Prinsip desain:
    - Single Responsibility: hanya mengatur alur bisnis & transaksi, tidak
      mengetahui detail HTTP maupun detail tiap aturan validasi.
    - Dependency Injection & Open/Closed: daftar validator disuntikkan lewat
      constructor lalu dirangkai menjadi rantai Chain of Responsibility.
    - Satu transaksi, commit sekali di akhir: validasi dan modifikasi data
      berjalan di dalam transaksi yang sama dengan row lock (`with_for_update`).
    """

    def __init__(
        self,
        session: Session,
        validators: Optional[list[Validator]] = None,
    ) -> None:
        self._session = session
        self._validators: list[Validator] = (
            validators if validators is not None else default_validators()
        )
        self._chain: Optional[Validator] = build_validation_chain(self._validators)

    def _ensure_mahasiswa_exists(self, nim: str) -> Mahasiswa:
        mahasiswa = self._session.get(Mahasiswa, nim)
        if mahasiswa is None:
            raise MahasiswaNotFoundError(nim)
        return mahasiswa

# ... (dipotong untuk ringkasan laporan; total 254 baris — lihat lengkap di GitHub)
````
### `app/queries/prerequisite.py` ([Lihat kode lengkap di GitHub (71 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-5/blob/main/app/queries/prerequisite.py))

````python
from decimal import Decimal

from sqlalchemy import and_, exists, select
from sqlalchemy.orm import Session

from app.models.krs import KRS, KRSDetail, MataKuliah, SkalaNilai, prerequisites

# Nilai minimal lulus prasyarat adalah C (bobot = 2.00)
MIN_PASSING_BOBOT = Decimal("2.00")


def prasyarat_belum_lulus(
    session: Session,
    nim: str,
    kode_mk: str,
    semester_aktif: str,
) -> list[str]:
    """Mengembalikan daftar nama mata kuliah prasyarat dari `kode_mk` yang BELUM
    diluluskan mahasiswa `nim` pada semester sebelumnya (< `semester_aktif`)
    dengan bobot nilai minimal C (2.00).

    Menggunakan pola SQL `NOT EXISTS` dalam satu query (bebas N+1) dan
    memetakan huruf ke bobot melalui tabel `skala_nilai` sehingga terhindar dari
    jebakan perbandingan string (`nilai >= 'C'` yang justru meloloskan D/E dan
    menolak A/B).

    Setara dengan SQL murni:
        SELECT mk.nama
        FROM prerequisites p
        JOIN mata_kuliah mk ON mk.kode_mk = p.kode_prasyarat
        WHERE p.kode_mk = :kode_mk
          AND NOT EXISTS (
              SELECT 1
              FROM krs_detail kd
              JOIN krs k ON k.id = kd.krs_id
              JOIN skala_nilai sn ON sn.huruf = kd.nilai
              WHERE k.nim = :nim
                AND k.semester < :semester_aktif
                AND kd.kode_mk = p.kode_prasyarat
                AND sn.bobot >= 2.00
          )
        ORDER BY mk.kode_mk;
    """
    bukti_kelulusan = (
        select(KRSDetail.id)
# ... (dipotong untuk ringkasan laporan; total 71 baris — lihat lengkap di GitHub)
````
