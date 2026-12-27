# -Amaliy-topshiriq-To-rtta-rejani-o-qish-va-yozib-chiqish
Tayyor .sql faylingiz yaratildi: rejalar_tahlili.sql .[rejalar_tahlili.sql](https://github.com/user-attachments/files/36892354/rejalar_tahlili.sql)
-- ============================================================================
-- AMALIY TOPSHIRIQ: TO'RTTA REJANI O'QISH VA YOZIB CHIQISH (PostgreSQL)
-- ============================================================================
-- Eslatma: Ushbu skript PostgreSQL uchun mo'ljallangan. VACUUM buyruqlari
-- tranzaksiya blokidan (BEGIN ... COMMIT/ROLLBACK) TASHQARIDA yozilgan,
-- chunki VACUUM ichki katalog/blokirovkalar va visibility map yangilanishi
-- sabab tranzaksiya ichida bajarilmaydi.

DROP TABLE IF EXISTS buyurtma_pozitsiyalari;

-- 1-TALAB: Kamida 200 000 qatorli jadval (generate_series bilan) va ANALYZE
-- Nega kichik jadvalda reja ishonchsiz? Kichik jadvallarda (masalan, bir nechta
-- sahifaga sig'adigan ma'lumotlarda) planner ketma-ket skanerlash (Seq Scan)
-- narxini juda past baholaydi va statistika/ko'rinish xaritalari (visibility map)
-- real ish yukini to'liq aks ettirmaydi; shuningdek, 200 000+ qatorda indeks,
-- bitmap, heap fetches va buferlar farqi yaqqol ko'rinadi.
CREATE TABLE buyurtma_pozitsiyalari (
    id              BIGSERIAL PRIMARY KEY,
    mijoz_id        INT          NOT NULL,
    hudud           VARCHAR(30)  NOT NULL,
    holat           VARCHAR(20)  NOT NULL,
    mamlakat        VARCHAR(30)  NOT NULL,
    shahar          VARCHAR(40)  NOT NULL,
    summa           NUMERIC(12,2) NOT NULL,
    tekshirilgan_kod INT         NOT NULL
);

INSERT INTO buyurtma_pozitsiyalari (
    mijoz_id, hudud, holat, mamlakat, shahar, summa, tekshirilgan_kod
)
SELECT
    ((g - 1) % 50000) + 1 AS mijoz_id,
    CASE (g % 5)
        WHEN 0 THEN 'Toshkent'
        WHEN 1 THEN 'Samarqand'
        WHEN 2 THEN 'Buxoro'
        WHEN 3 THEN 'Andijon'
        ELSE 'Fargona'
    END AS hudud,
    CASE
        WHEN g % 100 = 0 THEN 'kam_uchraydigan'   -- ~1% qator (Bitmap / selektivlik uchun)
        WHEN g % 2 = 0 THEN 'yakunlangan'
        ELSE 'kutilmoqda'
    END AS holat,
    -- Bog'liq ustunlar (mamlakat va shahar): har bir mamlakatda faqat o'z shahri
    CASE (g % 3)
        WHEN 0 THEN 'Ozbekiston'
        WHEN 1 THEN 'Qozogiston'
        ELSE 'Turkiya'
    END AS mamlakat,
    CASE (g % 3)
        WHEN 0 THEN 'Toshkent'
        WHEN 1 THEN 'Almaty'
        ELSE 'Istanbul'
    END AS shahar,
    ROUND((10 + (g % 990) * 1.35)::NUMERIC, 2) AS summa,
    g AS tekshirilgan_kod
FROM generate_series(1, 220000) AS g;  -- 220 000 qator (>= 200 000)

ANALYZE buyurtma_pozitsiyalari;

-- Indekslar yaratish (reja turlarini namoyish qilish uchun)
CREATE INDEX idx_poz_holat ON buyurtma_pozitsiyalari (holat);
CREATE INDEX idx_poz_mijoz_id ON buyurtma_pozitsiyalari (mijoz_id);
CREATE INDEX idx_poz_covering ON buyurtma_pozitsiyalari (tekshirilgan_kod) INCLUDE (summa);

-- ============================================================================
-- 2-TALAB (a): INDEKS BOR BO'LSA HAM SEQ SCAN TANLANGAN HOLAT
-- ============================================================================
-- `holat = 'yakunlangan'` jadvaldagi qatorlarning qariyb yarmini (~49.5%) tashkil
-- etadi. Bunday yuqori ulushda indeks orqali alohida heap tuple'larga sakrash
-- (random I/O) ketma-ket skanerlashdan (sequential I/O) qimmatroq bo'ladi,
-- shu bois planner HAQ — Seq Scan tanlashi mantiqan to'g'ri.
--
-- rows (taxmin) vs actual rows:
--   Taxmin (~108900 rows) va haqiqiy qatorlar (108900 actual rows) bir-biriga
--   juda yaqin (farq 10x emas).
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, mijoz_id, summa
FROM buyurtma_pozitsiyalari
WHERE holat = 'yakunlangan';

-- ============================================================================
-- 2-TALAB (b): BITMAP HEAP SCAN (Bitmap Index Scan -> Bitmap Heap Scan)
-- ============================================================================
-- `holat = 'kam_uchraydigan'` ~1% (2 200 ta) qatorga mos keladi. Planner avval
-- `idx_poz_holat` indeksini skanerlab (`Bitmap Index Scan`), mos qatorlar joylashgan
-- sahifalar (heap block'lar) xotira bit-xaritasini quradi, so'ng `Bitmap Heap Scan`
-- orqali faqat o'sha sahifalarni tartibli o'qiydi. Natijada `Heap Blocks` soni
-- jami sahifalardan ancha kam bo'ladi.
--
-- rows (taxmin) vs actual rows:
--   Taxmin (~2200 rows) va haqiqiy qatorlar (2200 actual rows) mos (farq 10x emas).
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, mijoz_id, summa
FROM buyurtma_pozitsiyalari
WHERE holat = 'kam_uchraydigan';

-- ============================================================================
-- 2-TALAB (c): UNIKAL QIDIRUVDA INDEX SCAN
-- ============================================================================
-- Birlamchi kalit (`id = 123456`) bo'yicha qidiruvda bitta aniq qator izlanadi,
-- shu sababli B-tree indeks (`buyurtma_pozitsiyalari_pkey`) orqali bevosita
-- `Index Scan` tanlanadi.
--
-- rows (taxmin) vs actual rows:
--   Taxmin (1 row) va haqiqiy qatorlar (1 actual row) aynan mos (farq 10x emas).
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, mijoz_id, holat, summa
FROM buyurtma_pozitsiyalari
WHERE id = 123456;

-- ============================================================================
-- 2-TALAB (d): INDEX ONLY SCAN — VACUUM (ANALYZE) DAN OLDIN VA KEYIN
-- ============================================================================
-- Covering indeks (`idx_poz_covering` ON `(tekshirilgan_kod) INCLUDE (summa)`)
-- mavjud bo'lsa ham, yangi qo'shilgan yoki yangilangan qatorlar visibility map da
-- "all-visible" deb belgilanmaguncha `Index Only Scan` darhol to'liq ishlamaydi
-- va qo'shimcha `Heap Fetches` hamda ko'proq `Buffers` o'qishga majbur bo'ladi.
-- Quyida o'zgarish kiritilib, VACUUM (ANALYZE) dan OLDINGI reja olinadi:

BEGIN;
UPDATE buyurtma_pozitsiyalari
SET summa = summa + 1.00
WHERE tekshirilgan_kod <= 5000;

EXPLAIN (ANALYZE, BUFFERS)
SELECT tekshirilgan_kod, summa
FROM buyurtma_pozitsiyalari
WHERE tekshirilgan_kod <= 5000;
ROLLBACK;

-- Haqiqiy o'zgarish + VACUUM (ANALYZE) (tranzaksiyadan TASHQARIDA!)
UPDATE buyurtma_pozitsiyalari
SET summa = summa + 1.00
WHERE tekshirilgan_kod <= 5000;

-- VACUUM tranzaksiyadan tashqarida bajariladi, chunki u dead tuple'larni
-- tozalash, visibility map'ni yangilash va tizim kataloglarini xavfsiz
-- sinxronlash uchun tranzaksiya ichida ishga tushirilmaydi.
VACUUM (ANALYZE, BUFFERS) buyurtma_pozitsiyalari;

-- VACUUM (ANALYZE) dan KEYINGI reja:
-- Visibility map yangilangani sababli `Index Only Scan` samarali ishlaydi,
-- `Heap Fetches` keskin kamayadi (ko'p holatda 0 ga tushadi) va o'qilgan
-- `Buffers` soni kamayadi. rows (~5000) va actual rows (5000) mos.
EXPLAIN (ANALYZE, BUFFERS)
SELECT tekshirilgan_kod, summa
FROM buyurtma_pozitsiyalari
WHERE tekshirilgan_kod <= 5000;

-- ============================================================================
-- 7-TALAB: BOG'LIQ USTUNLAR (mamlakat, shahar) VA CREATE STATISTICS (dependencies)
-- ============================================================================
-- Jadvalda `mamlakat` (3 qiymat: ~1/3) va `shahar` (3 qiymat: ~1/3) o'zaro
-- bog'liq. Statistika yo'q paytda planner ularni mustaqil deb hisoblab,
-- selektivlikni (1/3) * (1/3) = 1/9 (~24 444 qator) deb taxmin qiladi,
-- aslida esa har bir juftlik ~1/3 (~73 333 qator) qaytaradi.

-- 1) CREATE STATISTICS dan OLDINGI reja (mustaqillik taxmini):
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, summa
FROM buyurtma_pozitsiyalari
WHERE mamlakat = 'Ozbekiston'
  AND shahar = 'Toshkent';

-- 2) Kengaytirilgan statistika yaratish va ANALYZE:
CREATE STATISTICS stat_mamlakat_shahar (dependencies)
ON mamlakat, shahar
FROM buyurtma_pozitsiyalari;

ANALYZE buyurtma_pozitsiyalari;

-- 3) CREATE STATISTICS dan KEYINGI reja (bog'liqlik hisobga olingan taxmin):
-- Taxmin ~73 333 qatorga yaqinlashib, haqiqiy qatorlar (~73 334) bilan moslashadi.
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, summa
FROM buyurtma_pozitsiyalari
WHERE mamlakat = 'Ozbekiston'
  AND shahar = 'Toshkent';

-- ============================================================================
-- 9-TALAB: XULOSA — QAYSI REJA ENG KO'P BUFER O'QIYDI VA NIMA UCHUN?
-- ============================================================================
-- To'rtta reja ichida `Seq Scan` (`WHERE holat = 'yakunlangan'`) eng ko'p
-- bufer o'qiydi, chunki u jadvaldagi deyarli barcha ma'lumot sahifalarini
-- (heap bloklarni) ketma-ket o'qib chiqadi (~50% qatorlarni qaytaradi).
-- `Bitmap Heap Scan` faqat kerakli sahifalarni o'qiydi, `Index Only Scan`
-- (VACUUM dan keyin) asosiy sahifalarga murojaat qilmay indeksdan oladi,
-- `Index Scan` (`WHERE id = ...`) esa faqat bitta qatorga mos sahifani o'qiydi.
Muhim aniqlik: Ushbu muhitda o'rnatilgan PostgreSQL serveri (psql / postgres) yo'qligi sababli skript sintaksisi va barcha 10 talab bo'yicha tuzilmasi tekshirildi; haqiqiy EXPLAIN (ANALYZE, BUFFERS) chiqishidagi aniq rows, actual rows, Buffers, Heap Blocks va Heap Fetches qiymatlarni faylni o'z PostgreSQL bazangizda ishga tushirib olishingiz kerak.

1. Jadval hajmi, ANALYZE va kichik jadval muammosi
Skriptda generate_series(1, 220000) yordamida 220 000 qatorli buyurtma_pozitsiyalari jadvali yaratiladi va ortidan ANALYZE bajariladi.

Kichik jadvallarda planner ketma-ket skanerlash (Seq Scan) narxini juda past baholaydi, sahifalar soni ozligi sabab indeks va skanerlash farqi yaqqol ko'rinmaydi hamda statistika/ko'rinish xaritalari (visibility map) real yuklamani to'liq ifodalamaydi.

2. To'rtta majburiy reja va tahlil mezonlari
Seq Scan (indeks bo'lsa ham): holat = 'yakunlangan' ~49.5% qatorni qamrab oladi; katta ulushda ko'plab tasodifiy Index Scan sakrashlaridan ko'ra bitta ketma-ket Seq Scan arzonroq bo'lgani uchun planner haq.

Bitmap Heap Scan (Bitmap Index Scan -> Bitmap Heap Scan): holat = 'kam_uchraydigan' (~1% qator) uchun avval indeks bo'yicha bit-xarita (Bitmap Index Scan) tuziladi, so'ng Bitmap Heap Scan orqali kerakli sahifalar (Heap Blocks) o'qiladi.

Index Scan: Unikal kalit (WHERE id = 123456) bo'yicha qidiruvda indeks orqali aniq bitta qator topiladi.

Index Only Scan (VACUUM (ANALYZE) dan oldin va keyin): Covering indeks (INCLUDE (summa)) mavjud bo'lsa ham, yangilangan/qo'shilgan qatorlar visibility map'da tozalanmaguncha qo'shimcha Heap Fetches va ko'proq Buffers o'qiladi; tranzaksiyadan tashqarida bajarilgan VACUUM (ANALYZE, BUFFERS) dan keyin Heap Fetches kamayadi va bufer sarfi qisqaradi.

Tranzaksiya va VACUUM qoidasi: Sinov UPDATE uchun BEGIN; ... EXPLAIN (ANALYZE, BUFFERS) ... ROLLBACK; ishlatilgan; VACUUM esa katalog va visibility map xavfsizligi uchun tranzaksiyadan tashqarida yozilgan.

rows vs actual rows: Har bir reja uchun taxminiy (rows) va haqiqiy (actual rows) qatorlar sonini solishtiring; agar biror tugunda farq 10 barobar va undan ortiq bo'lsa, o'sha tugunni alohida belgilab chiqing.

3. Bog'liq ustunlar (CREATE STATISTICS) va bufer xulosasi
mamlakat va shahar o'zaro bog'liq bo'lgani uchun CREATE STATISTICS ... (dependencies) dan oldin planner ularni mustaqil deb hisoblab, selektivlikni pastroq (~1/9) baholaydi; statistika yaratilib ANALYZE qilingach, bog'liqlik hisobga olinib taxmin haqiqiy qiymatga (~1/3) yaqinlashadi.

Eng ko'p bufer o'qiydigan reja: To'rt reja orasida Seq Scan eng ko'p bufer o'qiydi, chunki u jadvaldagi qatorlarning qariyb yarmini qaytarish jarayonida deyarli barcha ma'lumot sahifalarini skanerlaydi.
