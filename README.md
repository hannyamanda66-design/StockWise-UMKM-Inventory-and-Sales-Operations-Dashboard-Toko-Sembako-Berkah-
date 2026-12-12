
# StockWise — UMKM Inventory & Sales Operations Dashboard (Toko Sembako Berkah)

Aplikasi *dashboard* operasional inventori dan penjualan untuk UMKM (Toko Sembako Berkah) yang dibangun menggunakan **Java 17**, **Spring Boot 3.3.5**, **Maven**, dan **MariaDB/MySQL**, serta dilengkapi *automated testing & build* melalui **GitHub Actions**.

## Tech Stack
- **Backend Framework:** Spring Boot 3.3.5 (Java 17)
- **Build Tool:** Apache Maven
- **Database:** MariaDB / MySQL (`stockwise_db` pada port `3306`, dikelola via XAMPP saat pengembangan lokal)
- **CI/CD:** GitHub Actions (`.github/workflows/ci.yml`)
- **Version Control:** Git & GitHub

## Struktur Proyek
- `.github/workflows/ci.yml` — Konfigurasi *workflow* CI untuk *build* dan *unit test* otomatis
- `src/main/java/com/stockwise/` — *Source code* utama aplikasi Spring Boot
- `src/main/resources/application.properties` — Konfigurasi aplikasi dan koneksi *database*
- `src/test/java/com/stockwise/` — *Unit test* dan *smoke test*
- `pom.xml` — Konfigurasi *dependencies* dan *build* Maven

## Strategi Branching Git
- `main` — *Branch* utama yang menjaga kondisi kode stabil/rilis
- `dev` — *Branch* integrasi utama hasil penggabungan fitur
- `feature/*` — *Branch* khusus pengerjaan tiap fitur atau *task* (contoh: `feature/project-setup`, `feature/auth-rbac`, `feature/product-inventory`, `feature/sales-recording`, `feature/dashboard-reports`)

## Menjalankan Proyek Secara Lokal
1. Jalankan **MySQL / MariaDB** (misalnya melalui XAMPP) pada port `3306` dan pastikan *database* `stockwise_db` tersedia.
2. Periksa konfigurasi koneksi *database* pada `src/main/resources/application.properties`.
3. Jalankan pengujian dan *build* dengan Maven:
   ```bash
   mvn test

# StockWise — UMKM Inventory & Sales Operations Dashboard (Toko Sembako Berkah)

Aplikasi dashboard operasional inventori dan penjualan untuk UMKM (Toko Sembako Berkah) yang dibangun menggunakan Java 17, Spring Boot 3.3.5, Maven, dan MariaDB/MySQL, serta dilengkapi automated testing & build melalui GitHub Actions.

## Tech Stack

- **Backend Framework:** Spring Boot 3.3.5 (Java 17)
- **Build Tool:** Apache Maven
- **Database:** MariaDB / MySQL (`stockwise_db` pada port `3306`, dikelola via XAMPP saat pengembangan lokal)
- **CI/CD:** GitHub Actions (`.github/workflows/ci.yml`)
- **Version Control:** Git & GitHub

## Struktur Proyek

- `.github/workflows/ci.yml` — Konfigurasi workflow CI untuk build dan unit test otomatis
- `src/main/java/com/stockwise/` — Source code utama aplikasi Spring Boot
- `src/main/resources/application.properties` — Konfigurasi aplikasi dan koneksi database
- `src/test/java/com/stockwise/` — Unit test dan smoke test
- `pom.xml` — Konfigurasi dependencies dan build Maven

## Strategi Branching Git

- `main` — Branch utama yang menjaga kondisi kode stabil/rilis
- `dev` — Branch integrasi utama hasil penggabungan fitur
- `feature/*` — Branch khusus pengerjaan tiap fitur atau task (contoh: `feature/project-setup`, `feature/auth-rbac`, `feature/product-inventory`, `feature/sales-recording`, `feature/dashboard-reports`)

## Menjalankan Proyek Secara Lokal

1. Jalankan **MySQL / MariaDB** (misalnya melalui XAMPP) pada port `3306` dan pastikan database `stockwise_db` tersedia.
2. Periksa konfigurasi koneksi database pada `src/main/resources/application.properties`.
3. Jalankan pengujian dan build dengan Maven:

```bash
mvn test
>>>>>>> origin/main
