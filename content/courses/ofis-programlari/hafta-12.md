---
title: "12. Hafta. SQLite Online ile ilk tablo ve temel SQL sorguları"
linkTitle: "12. Hafta. SQLite Online ve ilk sorgular"
summary: "sqliteonline.com üzerinde katilimcilar tablosunu kurun, ilk dört kaydı ekleyin ve temel SELECT, WHERE, ORDER BY sorguları yazın."
date: "2026-12-15"
type: book
weight: 130
---

## Hedef

Tarayıcı üzerinden çalışan [SQLite Online](https://sqliteonline.com/) ortamında ilk veritabanı tablonuzu (`katilimcilar`) oluşturacak, dört kurgusal kayıt ekleyecek ve temel okuma sorgularını (`SELECT`, `FROM`, `WHERE`, `ORDER BY`) uygulayacaksınız.

## Temel SQL sözlüğü

- **`CREATE TABLE`.** Yeni bir tablo şablonunu ve sütun veri türlerini tanımlar. Metinler için `TEXT`, tam sayılar için `INTEGER` kullanılır.
- **`INSERT INTO ... VALUES`.** Tabloya yeni veri satırları ekler.
- **`SELECT`.** Sonuçta hangi sütunların gösterileceğini belirler. `*` işareti tüm sütunları getirir. `SELECT` komutları veriyi yalnızca okur, tabloyu değiştirmez.
- **`FROM`.** Verinin okunacağı tablo adını gösterir.
- **`WHERE`.** Satırları koşula göre filtreler. Metin değerleri tek tırnakla (`'Muhasebe'`), sayılar tırnaksız (`150`) yazılır.
- **`ORDER BY`.** Sonuçları artan (`ASC`) veya azalan (`DESC`) sırada düzenler.

## Adım adım uygulama

### 1. Ortamı açma ve ilk tabloyu kurma

1. Tarayıcınızda [sqliteonline.com](https://sqliteonline.com/) adresini açın ve sol menüde **SQLite** ortamının seçili olduğunu doğrulayın.
2. Orta kod kutusundaki örnek satırı silin ve aşağıdaki tablo kurulum komutunu yazıp **Run** düğmesine basın.

```sql
CREATE TABLE katilimcilar (
    ad TEXT,
    birim TEXT,
    ucret INTEGER
);
```

3. Tabloya ilk dört kurgusal kaydı eklemek için aşağıdaki `INSERT INTO` komutunu çalıştırın.

```sql
INSERT INTO katilimcilar VALUES
('Ali', 'Muhasebe', 100),
('Ayse', 'Bilisim', 150),
('Ece', 'Muhasebe', 200),
('Can', 'Buro', 50);
```

### 2. Temel okuma ve filtreleme sorguları

4. **Tüm tabloyu görme.** Aşağıdaki komutu çalıştırın ve dört satırın (`Ali`, `Ayse`, `Ece`, `Can`) geldiğini doğrulayın.

```sql
SELECT * FROM katilimcilar;
```

5. **Belirli sütunlar ve metin koşulu (`WHERE`).** Yalnızca `Muhasebe` birimindeki katılımcıların ad ve ücret bilgilerini listeleyin. Beklenen sonuç **2 satır** (`Ali` 100 ve `Ece` 200) olur.

```sql
SELECT ad, ucret
FROM katilimcilar
WHERE birim = 'Muhasebe';
```

6. **Sayısal koşul ve azalan sıralama (`ORDER BY ... DESC`).** Ücreti 100 ve üzeri olan katılımcıları ücrete göre büyükten küçüğe sıralayın. Beklenen sonuç **3 satır** (`Ece` 200, `Ayse` 150, `Ali` 100) olur.

```sql
SELECT *
FROM katilimcilar
WHERE ucret >= 100
ORDER BY ucret DESC;
```

7. **Alfabetik sıralama (`ASC`).** Tüm katılımcıları ada göre A'dan Z'ye listeleyin (`Ali`, `Ayse`, `Can`, `Ece`).

```sql
SELECT ad, birim, ucret
FROM katilimcilar
ORDER BY ad ASC;
```

### 3. Dosyaları kaydetme ve Drive teslimi

8. Bilgisayarınızda **Not Defteri** açın ve yukarıda başarılı olan tüm SQL komutlarını sırayla yapıştırın. `Dosya → Farklı Kaydet` ekranında dosya türünü **Tüm dosyalar**, kodlamayı **UTF-8** seçerek `01_ilk_sorgular.sql` adıyla kaydedin. Dosya adının `.sql.txt` ile bitmediğini kontrol edin.
9. SQLite Online üst menüsünden `File → Save DB` seçeneğiyle veritabanını bilgisayarınıza indirin ve adını `etkinlik.db` yapın.
10. Hem `01_ilk_sorgular.sql` hem de `etkinlik.db` dosyasını Google Drive'daki `Ofis_Programlari/04_Veritabani/` klasörüne yükleyin.

## Sık yapılan hatalar

- **Tek tırnak unutmak.** `WHERE birim = Muhasebe` yazımı hata verir. Metin değerleri her zaman tek tırnak içinde (`'Muhasebe'`) yazılır.
- **Harf büyüklüğü uyuşmazlığı.** `=` karşılaştırmasında `'muhasebe'` yazıldığında sonuç dönmez. Tablodaki yazım (`'Muhasebe'`) korunmalıdır.
- **Fazla virgül bırakmak.** `SELECT` listesindeki son sütundan sonra `FROM` öncesinde virgül bırakılırsa sözdizimi hatası oluşur.

## Kontrol listesi

- `katilimcilar` tablosunda dört kayıt (`Ali`, `Ayse`, `Ece`, `Can`) eksiksiz görünüyor mu?
- Tüm `SELECT`, `WHERE` ve `ORDER BY` sorguları beklenen satır sayılarını verdi mi?
- `01_ilk_sorgular.sql` ve `etkinlik.db` dosyaları `Ofis_Programlari/04_Veritabani/` klasörüne yüklendi mi?

**Google Drive teslimi.** `Ofis_Programlari/04_Veritabani/etkinlik.db` ve `Ofis_Programlari/04_Veritabani/01_ilk_sorgular.sql`.
