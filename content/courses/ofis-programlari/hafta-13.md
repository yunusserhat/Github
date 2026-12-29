---
title: "13. Hafta. SQL'de çoklu koşullar, arama, özetleme ve gruplama"
linkTitle: "13. Hafta. Koşullar ve gruplama"
summary: "katilimcilar tablosuna iki yeni kayıt ekleyin ve AND, OR, LIMIT, DISTINCT, LIKE, toplulaştırma fonksiyonları ile GROUP BY uygulayın."
date: "2026-12-22"
type: book
weight: 140
---

## Hedef

Geçen hafta oluşturduğunuz `katilimcilar` tablosuna iki yeni kurgusal kayıt ekleyerek altı satıra çıkacaksınız. Ardından birden fazla koşulla filtreleme (`AND`, `OR`, `LIMIT`), tekrarsız liste (`DISTINCT`), kalıp araması (`LIKE`), Excel'deki özet fonksiyonlarının SQL karşılıkları (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `AS`) ve birim bazlı gruplama (`GROUP BY`) işlemlerini uygulayacaksınız.

## Excel'den SQL'e özet fonksiyonları

| Excel işlevi | SQL karşılığı | Görevi |
| :--- | :--- | :--- |
| `=BAĞ_DEĞ_DOLU_SAY(...)` | `COUNT(*)` | Tablodaki satır sayısını verir |
| `=TOPLA(...)` | `SUM(ucret)` | Sayısal sütunun toplamını alır |
| `=ORTALAMA(...)` | `AVG(ucret)` | Sayısal sütunun ortalamasını hesaplar |
| `=MİN(...)` ve `=MAK(...)` | `MIN(ucret)` ve `MAX(ucret)` | En küçük ve en büyük değeri bulur |
| `=EĞERSAY(...)` ve `=ETOPLA(...)` | `COUNT(*)` ve `SUM(...)` ile `GROUP BY` | Kategori bazında sayma ve toplama yapar |

## Adım adım uygulama

### 1. Geçen haftayı açma ve iki yeni kayıt ekleme

1. Tarayıcıda [sqliteonline.com](https://sqliteonline.com/) sayfasını açın ve sol menüden SQLite ortamını seçin.
2. Önceki haftanın `etkinlik.db` dosyasını `File → Open DB` ile açın. Dosya yanınızda yoksa 12. haftadaki `CREATE TABLE` ve dört kayıtlı `INSERT INTO` komutlarını çalıştırarak aynı dört kaydı (`Ali`, `Ayse`, `Ece`, `Can`) kurun.
3. İki yeni kurgusal kayıt ekleyin ve `SELECT * FROM katilimcilar;` ile toplam **6 satırı** doğrulayın.

```sql
INSERT INTO katilimcilar VALUES ('Deniz', 'Bilisim', 250);
INSERT INTO katilimcilar VALUES ('Mert', 'Muhasebe', 150);
```

### 2. Çoklu koşullar ve sınırlama (`AND`, `OR`, `LIMIT`)

4. **İki koşulu birlikte sağlayanlar (`AND`).** `AND` iki koşulun aynı anda doğru olmasını ister ve sonuç kümesini daraltır. Beklenen sonuç **2 satır** (`Ece` 200 ve `Mert` 150) olur.

```sql
SELECT * FROM katilimcilar
WHERE birim = 'Muhasebe' AND ucret >= 150;
```

5. **Koşullardan en az birini sağlayanlar (`OR`).** `OR` ikinci koşulda sütun adının yeniden yazılmasını gerektirir (`birim = 'Bilisim' OR birim = 'Buro'`). Beklenen sonuç **3 satır** (`Ayse`, `Can`, `Deniz`) olur.

```sql
SELECT * FROM katilimcilar
WHERE birim = 'Bilisim' OR birim = 'Buro';
```

6. **En yüksek iki ücret (`ORDER BY` ve `LIMIT`).** `LIMIT` sonuçtan yalnızca belirtilen sayıda satır getirir. Beklenen sonuç `Deniz` (250) ve `Ece` (200) olur.

```sql
SELECT * FROM katilimcilar
ORDER BY ucret DESC
LIMIT 2;
```

### 3. Tekrarsız liste ve metin araması (`DISTINCT`, `LIKE`)

7. **Tekrarsız birimler (`DISTINCT`).** Tekrarlanan birim adlarını eleyerek her farklı birimi bir kez gösterir. Beklenen sonuç **3 satır** (`Muhasebe`, `Bilisim`, `Buro`) olur.

```sql
SELECT DISTINCT birim FROM katilimcilar;
```

8. **Kalıp araması (`LIKE`).** `%` işareti ardından sıfır veya daha fazla karakter gelebileceğini belirtir. A harfiyle başlayan adları listeleyin (**2 satır**. `Ali` ve `Ayse`).

```sql
SELECT * FROM katilimcilar
WHERE ad LIKE 'A%';
```

Ek alıştırma olarak B harfiyle başlayan birimlerdeki kayıtları görmek için `WHERE birim LIKE 'B%'` koşulunu deneyin. Beklenen sonuç **3 satır** (`Ayse`, `Can`, `Deniz`) olur.

### 4. Sayma ve özet hesaplar (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `AS`)

9. **Toplam katılımcı sayısı (`COUNT`).** Beklenen sonuç **6** olur.

```sql
SELECT COUNT(*) FROM katilimcilar;
```

10. **Toplam ve ortalama ücret (`SUM`, `AVG`, `AS`).** `AS` sonuç sütununa anlaşılır başlık verir ve tablonun gerçek sütun adını değiştirmez. Beklenen değerler `toplam_ucret` için **900**, `ortalama_ucret` için **150.0** olur.

```sql
SELECT
    SUM(ucret) AS toplam_ucret,
    AVG(ucret) AS ortalama_ucret
FROM katilimcilar;
```

11. **En düşük ve en yüksek ücret (`MIN`, `MAX`).** Beklenen değerler `en_dusuk` için **50**, `en_yuksek` için **250** olur.

```sql
SELECT
    MIN(ucret) AS en_dusuk,
    MAX(ucret) AS en_yuksek
FROM katilimcilar;
```

### 5. Birimlere göre gruplama (`GROUP BY`)

12. **Her birimde kaç kişi var?** `GROUP BY birim` aynı birime sahip satırları tek grupta toplar (`Bilisim` 2, `Buro` 1, `Muhasebe` 3).

```sql
SELECT birim, COUNT(*) AS kisi_sayisi
FROM katilimcilar
GROUP BY birim;
```

13. **Birim bazlı kişi sayısı ve toplam ücret.** `SELECT` satırında hesap fonksiyonu dışında yazılan her sütun (`birim`), `GROUP BY` satırında da bulunmalıdır.

```sql
SELECT
    birim,
    COUNT(*) AS kisi_sayisi,
    SUM(ucret) AS toplam_ucret
FROM katilimcilar
GROUP BY birim
ORDER BY toplam_ucret DESC;
```

Beklenen sonuçlar aşağıdadır.

| birim | kisi_sayisi | toplam_ucret |
| :--- | :---: | :---: |
| Muhasebe | 3 | 450 |
| Bilisim | 2 | 400 |
| Buro | 1 | 50 |

### 6. Kaydetme ve Drive teslimi

14. Bugün çalıştırdığınız iki `INSERT` komutunu ve tüm `SELECT` ile `GROUP BY` sorgularını Not Defteri'nde toplayın. Dosyayı UTF-8 kodlamasıyla `02_sorgular_ve_ozet.sql` adıyla kaydedin.
15. Güncel 6 kayıtlı veritabanını `File → Save DB` yoluyla `etkinlik.db` olarak indirin ve her iki dosyayı Google Drive'daki `Ofis_Programlari/04_Veritabani/` klasörüne yükleyin.

## Kontrol listesi

- `katilimcilar` tablosunda `Deniz` ve `Mert` eklenerek toplam 6 satır oluştu mu?
- `OR` sorgusunda ikinci koşulda `birim` sütun adı tekrar yazıldı mı?
- `GROUP BY` sonucunda `Muhasebe` 450, `Bilisim` 400 ve `Buro` 50 toplamlarını verdi mi?
- `02_sorgular_ve_ozet.sql` ve güncel `etkinlik.db` Drive'a yüklendi mi?

**Google Drive teslimi.** `Ofis_Programlari/04_Veritabani/02_sorgular_ve_ozet.sql` ve güncel `Ofis_Programlari/04_Veritabani/etkinlik.db`.
