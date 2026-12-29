---
title: "14. Hafta. SQL tamamlama, tablo kuralları, ilişkiler ve final özeti"
linkTitle: "14. Hafta. İlişkiler ve final özeti"
summary: "HAVING, güvenli UPDATE ve DELETE, kurallı birimler tablosu, INNER JOIN, LEFT JOIN, CSV/UTF-8 aktarımı ve final çalışma özeti."
date: "2026-12-29"
type: book
weight: 150
---

## Hedef

Geçen hafta `GROUP BY` adımında bıraktığımız çalışmayı `HAVING`, güvenli `UPDATE` ve `DELETE` komutlarıyla tamamlayacaksınız. Ardından veri bütünlüğü kurallarına sahip ikinci tablomuzu (`birimler`) kuracak, iki tabloyu `INNER JOIN` ve `LEFT JOIN` ile birleştirecek ve SQL çıktısının Excel'e CSV ile doğru aktarımını inceleyeceksiniz. Sayfanın sonunda tüm ikinci yarıyı kapsayan hızlı başvuru tablosu, final alıştırmaları ve Google Drive kontrol listesi yer alır.

## Adım adım uygulama

### 1. Başlangıç tablosunu eşitleme

1. Tarayıcıda [sqliteonline.com](https://sqliteonline.com/) ortamını açın. Önceki haftanın 6 kayıtlı `etkinlik.db` dosyasını açabilir veya yeni boş oturumda aşağıdaki kurulumu çalıştırarak başlayabilirsiniz.

```sql
CREATE TABLE katilimcilar (
    ad TEXT,
    birim TEXT,
    ucret INTEGER
);

INSERT INTO katilimcilar VALUES
('Ali', 'Muhasebe', 100),
('Ayse', 'Bilisim', 150),
('Ece', 'Muhasebe', 200),
('Can', 'Buro', 50),
('Deniz', 'Bilisim', 250),
('Mert', 'Muhasebe', 150);
```

### 2. Grupları filtreleme (`HAVING`) ve `WHERE` farkı

2. **En az iki kişisi olan birimler (`HAVING`).** `HAVING` gruplama tamamlandıktan sonra grup özetlerini filtreler. Beklenen sonuç `Muhasebe` (3) ve `Bilisim` (2) olur. `Buro` (1) elenir.

```sql
SELECT birim, COUNT(*) AS kisi_sayisi
FROM katilimcilar
GROUP BY birim
HAVING COUNT(*) >= 2
ORDER BY kisi_sayisi DESC;
```

3. **Önce satır ele, sonra grupla (`WHERE` ve `GROUP BY`).** `WHERE` gruplamadan önce tek tek satırları eler ve içinde `COUNT(*)` kullanılmaz. `ucret > 100` şartı önce `Ali` (100) ve `Can` (50) satırlarını çıkarır. Kalan dört kişi gruplanır ve sonuç `Bilisim` (2) ile `Muhasebe` (2) olur.

```sql
SELECT birim, COUNT(*) AS kisi_sayisi
FROM katilimcilar
WHERE ucret > 100
GROUP BY birim;
```

SQL komutlarının standart yazım sırası `SELECT → FROM / JOIN → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT` biçimindedir.

### 3. Güvenli güncelleme, silme ve kısa yollar (`UPDATE`, `DELETE`, `IN`, `BETWEEN`)

`UPDATE` mevcut bir satırdaki değeri değiştirir, `DELETE` satırı kalıcı olarak siler. `WHERE` koşulu unutulursa tüm tablo etkilenir. Bu nedenle her değişiklikten önce aynı `WHERE` koşulunu `SELECT *` ile çalıştırıp hedef satırı doğrulamak gerekir.

4. **Can'ın ücretini 100 yapma (`UPDATE`).** Önce kontrol sorgusunu, sonra güncelleme komutunu çalıştırın.

```sql
SELECT * FROM katilimcilar WHERE ad = 'Can';
UPDATE katilimcilar SET ucret = 100 WHERE ad = 'Can';
```

5. **Mert'in kaydını silme (`DELETE`).** Önce kontrol sorgusunu, sonra silme komutunu çalıştırın.

```sql
SELECT * FROM katilimcilar WHERE ad = 'Mert';
DELETE FROM katilimcilar WHERE ad = 'Mert';
```

Ardından `SELECT * FROM katilimcilar;` çalıştırın. Tabloda **5 güncel kayıt** kalır (`Ali` 100, `Ayse` 150, `Ece` 200, `Can` 100, `Deniz` 250).

6. **Pratik kısa yollar (`IN` ve `BETWEEN`).** `IN` aynı sütunda birden çok `OR` yazmanın kısa halidir (**3 satır**. `Ayse`, `Can`, `Deniz`). `BETWEEN` iki uç dahil aralık seçer (**4 satır**. `Ali`, `Ayse`, `Ece`, `Can`).

```sql
SELECT * FROM katilimcilar WHERE birim IN ('Bilisim', 'Buro');
SELECT * FROM katilimcilar WHERE ucret BETWEEN 100 AND 200;
```

### 4. Tablo kuralları ve ikinci tablo (`birimler`)

7. **Kurallı `birimler` tablosunu kurma.** Veri bütünlüğü kısıtları hatalı veriyi daha giriş kapısında engeller. `PRIMARY KEY` her satırı benzersiz kılar (boş ve tekrar olamaz), `NOT NULL` boş girişi engeller, `CHECK` değer şartı koyar. Ayrıca `UNIQUE` başka bir sütunda tekrarı durdurur, `FOREIGN KEY` ise başka tablodaki geçerli kayda bağlılığı zorunlu kılar (SQLite ortamında `PRAGMA foreign_keys = ON;` ile etkinleşir).

```sql
CREATE TABLE birimler (
    birim_adi TEXT PRIMARY KEY,
    kat TEXT NOT NULL,
    kontenjan INTEGER CHECK (kontenjan > 0)
);

INSERT INTO birimler VALUES
('Muhasebe', '1. Kat', 20),
('Bilisim', '2. Kat', 15),
('Buro', 'Zemin Kat', 10),
('Hukuk', '3. Kat', 10);
```

8. **İki canlı hata testi.** Aşağıdaki iki komutu tek tek deneyin. İlk komut `UNIQUE constraint failed` (`Bilisim` zaten var), ikinci komut `CHECK constraint failed` (kontenjan sıfırdan büyük olmalı) hatasını verir. Çıkan hata mesajı kuralın doğru çalıştığını kanıtlar ve `birimler` tablosunda hâlâ 4 temiz satır kalır.

```sql
INSERT INTO birimler VALUES ('Bilisim', '3. Kat', 10);
INSERT INTO birimler VALUES ('Arsiv', '3. Kat', -5);
```

### 5. İki tabloyu birleştirme (`INNER JOIN`, `LEFT JOIN`, `IS NULL`)

Kat bilgisini ayrı bir `birimler` tablosunda tuttuğumuzda bir birim taşındığında yalnızca tek satırı güncellemek yeterlidir. Rapor alırken iki tabloyu ortak sütun üzerinden birleştiririz. Bu işlem Excel'deki `DÜŞEYARA` formülünün SQL karşılığıdır ve birden çok sütunu aynı anda getirir.

9. **Katılımcıları kat bilgisiyle listeleme (`INNER JOIN`).** `AS k` ve `AS b` tablo takma adlarıdır, `ON` ise eşleşme sütununu belirler. `Hukuk` birimi kayıtlı katılımcısı olmadığı için sonuçta yer almaz. **5 satır** beklenir.

```sql
SELECT k.ad, k.birim, k.ucret, b.kat
FROM katilimcilar AS k
INNER JOIN birimler AS b ON k.birim = b.birim_adi
ORDER BY k.ad;
```

10. **Birim ve kat bazlı yönetici özeti (`JOIN` ve `GROUP BY`).** Beklenen sonuç **3 satır** olur (`Bilisim` 2. Kat 2 kişi 400, `Muhasebe` 1. Kat 2 kişi 300, `Buro` Zemin Kat 1 kişi 100).

```sql
SELECT
    b.birim_adi,
    b.kat,
    COUNT(k.ad) AS kisi_sayisi,
    SUM(k.ucret) AS toplam_ucret
FROM katilimcilar AS k
INNER JOIN birimler AS b ON k.birim = b.birim_adi
GROUP BY b.birim_adi, b.kat
ORDER BY toplam_ucret DESC;
```

11. **Katılımcısı olmayan birimi bulma (`LEFT JOIN` ve `IS NULL`).** `LEFT JOIN` soldaki tablonun (`birimler`) tüm satırlarını korur. Eşleşmesi olmayan `Hukuk` satırında `k.ad` hücresi `NULL` gelir. `NULL` değeri sayısal sıfırdan (`0`) ve boş metinden (`''`) farklıdır. Bu nedenle `= NULL` çalışmaz, her zaman `IS NULL` veya `IS NOT NULL` yazılır.

```sql
SELECT b.birim_adi, b.kat
FROM birimler AS b
LEFT JOIN katilimcilar AS k ON b.birim_adi = k.birim
WHERE k.ad IS NULL;
```

Beklenen sonuç **1 satır** (`Hukuk`, `3. Kat`) olur. Tüm birimlerin katılımcı sayısını `Hukuk = 0` görünecek şekilde hesaplarken `COUNT(*)` yerine `COUNT(k.ad)` kullanılır, çünkü `COUNT(k.ad)` yalnızca `NULL` olmayan değerleri sayar.

### 6. Dosyaları kaydetme ve Drive teslimi

12. Bugün çalıştırdığınız `HAVING`, `UPDATE`, `DELETE`, `birimler`, `INNER JOIN` ve `LEFT JOIN` komutlarını Not Defteri'nde `03_son_hafta_iliski.sql` (UTF-8) adıyla kaydedin. Güncel veritabanını `File → Save DB` yoluyla `etkinlik.db` olarak indirin ve her iki dosyayı Google Drive'daki `Ofis_Programlari/04_Veritabani/` klasörüne yükleyin.

## Veritabanından Excel'e köprü (CSV ve UTF-8)

Dönem boyunca kullanılan araçlar kurumsal bir veri zinciri oluşturur. Google Forms ile düzenli veri toplanır, SQLite ile kurallı saklanır ve sorgulanır, özet sonuç CSV olarak Excel'e aktarılıp grafikleştirilir, PowerPoint ile sunulur, Word ile resmi yazıya dökülür ve tüm ürünler Google Drive klasörlerinde arşivlenir.

- **CSV nedir?** Biçimlendirme ve formül içermeyen, ham tablo verilerini virgül veya noktalı virgülle ayıran evrensel metin dosyasıdır.
- **Türkçe karakter tuzağı.** SQLite çıktıyı UTF-8 kodlamasıyla dışa aktarır. Windows'ta `.csv` dosyasına doğrudan çift tıklandığında Excel eski kodlamayla açar ve `ş, ğ, ı, İ, ö, ü` harfleri bozulur.
- **Doğru aktarım yolu.** Boş Excel çalışma kitabı açın, `Veri → Metinden/CSV'den` yolunu izleyin, dosya kaynağını `65001: Unicode (UTF-8)` seçin ve **Yükle** düğmesine basın.

## Google Drive portfolyo kontrol listesi

Final öncesinde `Ofis_Programlari` ana klasörünüzün öğretim elemanıyla **Görüntüleyen** yetkisiyle paylaşıldığını ve aşağıdaki dosyaların yer aldığını doğrulayın.

| Klasör | Beklenen dosyalar |
| :--- | :--- |
| `01_Giris_ve_Dilekce` | `Dilekce_Ornegi.docx` |
| `02_Word` | `Etkinlik_Duyurusu_v1.docx`, `Etkinlik_Duyurusu_v1.pdf`, `Etkinlik_Duyurusu_v2.docx`, `Etkinlik_Is_Yazisi.docx`, `Toplanti_Tutanagi.docx`, `Toplanti_Tutanagi.pdf` |
| `03_Excel` | `Etkinlik_Butcesi.xlsx` |
| `04_Veritabani` | `Form_Yanitlari.xlsx`, `etkinlik.db`, `01_ilk_sorgular.sql`, `02_sorgular_ve_ozet.sql`, `03_son_hafta_iliski.sql` |
| `05_Sunu` | `Etkinlik_Sunusu.pptx`, `Etkinlik_Sunusu.pdf` |

## SQL hızlı başvuru ve final çalışma özeti

### Güncel örnek tablolar

**`katilimcilar` (5 güncel satır)**

| ad | birim | ucret |
| :--- | :--- | :---: |
| Ali | Muhasebe | 100 |
| Ayse | Bilisim | 150 |
| Ece | Muhasebe | 200 |
| Can | Buro | 100 |
| Deniz | Bilisim | 250 |

**`birimler` (4 satır, kurallı tablo)**

| birim_adi (PK) | kat (NOT NULL) | kontenjan (> 0) |
| :--- | :--- | :---: |
| Muhasebe | 1. Kat | 20 |
| Bilisim | 2. Kat | 15 |
| Buro | Zemin Kat | 10 |
| Hukuk | 3. Kat | 10 |

### Temel SQL komutları

| Komut | Kısa örnek | Görevi |
| :--- | :--- | :--- |
| `CREATE TABLE` | `CREATE TABLE t (id INT PRIMARY KEY);` | Yeni tablo şablonu ve kurallarını kurar |
| `INSERT INTO` | `INSERT INTO katilimcilar VALUES (...);` | Tabloya yeni veri satırı ekler |
| `SELECT` / `*` | `SELECT ad, ucret FROM katilimcilar;` | Gösterilecek sütunları seçer (`*` tümü) |
| `AS` | `SUM(ucret) AS toplam_ucret` | Sonuç sütununa anlaşılır başlık verir |
| `DISTINCT` | `SELECT DISTINCT birim FROM katilimcilar;` | Tekrar eden değerleri bir kez gösterir |
| `WHERE` | `WHERE birim = 'Bilisim'` | Gruplamadan önce satırları filtreler |
| `AND` / `OR` | `WHERE birim = 'Bilisim' AND ucret >= 150` | `AND` iki şartı ister, `OR` birini yeterli görür |
| `IN` / `BETWEEN` | `WHERE ucret BETWEEN 100 AND 200` | Liste eşleşmesi (`IN`) ve uçlar dahil aralık |
| `LIKE` | `WHERE ad LIKE 'A%'` | Metin kalıbı arar (`%` sıfır veya çok karakter) |
| `IS NULL` | `WHERE k.ad IS NULL` | Boş veya eşleşmemiş hücreleri bulur |
| `ORDER BY` | `ORDER BY ucret DESC, ad ASC` | Artan (`ASC`) veya azalan (`DESC`) sıralar |
| `LIMIT` | `ORDER BY ucret DESC LIMIT 2` | Sonucu ilk belirtilen satırla sınırlar |
| `COUNT`, `SUM`, `AVG` | `COUNT(*)`, `SUM(ucret)`, `AVG(ucret)` | Sayar, toplar ve ortalama alır (`MIN`, `MAX`) |
| `GROUP BY` | `GROUP BY birim` | Aynı değere sahip satırları grupta toplar |
| `HAVING` | `GROUP BY birim HAVING COUNT(*) >= 2` | Gruplamadan sonra grup özetini filtreler |
| `UPDATE ... SET` | `UPDATE katilimcilar SET ucret = 100 WHERE ad = 'Can';` | Mevcut satırdaki değeri değiştirir |
| `DELETE FROM` | `DELETE FROM katilimcilar WHERE ad = 'Mert';` | Koşulu sağlayan satırları kalıcı siler |
| `INNER JOIN` | `... INNER JOIN birimler b ON k.birim = b.birim_adi` | İki tabloda eşleşen kayıtları birleştirir |
| `LEFT JOIN` | `FROM birimler b LEFT JOIN katilimcilar k ON ...` | Sol tablonun tümünü korur, eşleşmeyenleri `NULL` verir |

### Sınavda en çok karıştırılan beş kavram

1. **`WHERE` ve `HAVING` farkı.** `WHERE` gruplamadan önce tekil satırları eler ve içinde `COUNT(*)` veya `SUM(...)` kullanılmaz. `HAVING` ise `GROUP BY` tamamlandıktan sonra grup özetlerini filtreler.
2. **`INNER JOIN` ve `LEFT JOIN` farkı.** `INNER JOIN` yalnızca her iki tabloda eşleşmesi bulunan satırları getirir (`Hukuk` yer almaz). `LEFT JOIN` soldaki tablonun tüm satırlarını korur, eşleşme yoksa sağ sütunları `NULL` gösterir. `ON` koşulu unutulursa satırlar birbiriyle çarpılır.
3. **`NULL` ve `COUNT(sutun)` farkı.** `NULL` girilmemiş veya eşleşmemiş veriyi gösterir, `0` ve `''` değerlerinden farklıdır. Kontrol için `IS NULL` veya `IS NOT NULL` yazılır. `COUNT(*)` tüm satırları sayarken `COUNT(k.ad)` yalnızca `NULL` olmayan değerleri sayar.
4. **Güvenli `UPDATE` ve `DELETE`.** `WHERE` satırı unutulursa `UPDATE` tüm satırları değiştirir, `DELETE` tüm tabloyu siler. İşlemden önce aynı `WHERE` koşulu `SELECT *` ile kontrol edilmelidir.
5. **Tablo kısıtları.** `PRIMARY KEY` tekil anahtar tanımlar (boş ve tekrar olamaz), `NOT NULL` boş girişi engeller, `UNIQUE` tekrarı durdurur, `CHECK` değer şartı koyar, `FOREIGN KEY` başka tablodaki geçerli kayda bağlılığı zorunlu kılar.

### Final hazırlık alıştırmaları

Aşağıdaki altı soruyu yukarıdaki güncel 5 satırlık `katilimcilar` ve 4 satırlık `birimler` tabloları üzerinden önce kendiniz çözün, ardından cevaplarla karşılaştırın.

1. `Bilisim` biriminde olup ücreti 200 ve üzeri olan katılımcıyı tüm sütunlarıyla listeleyin.
2. Ücreti 100 ile 200 arasında (uçlar dahil) olan katılımcıların ad, birim ve ücret bilgilerini ada göre alfabetik sıralayın.
3. Toplam ücreti 300 ve üzeri olan birimleri toplam ücrete göre azalan sırada listeleyin.
4. İki tabloyu birleştirerek yalnızca `'1. Kat'` üzerinde bulunan katılımcıların ad, birim, kat ve kontenjan bilgilerini ada göre sıralı getirin.
5. Tüm birimleri ve her birimdeki katılımcı sayısını (`Hukuk` birimi `0` görünecek biçimde) büyükten küçüğe listeleyin.
6. `Ali` adlı katılımcının ücretini güvenli biçimde `120` yapmak için önce kontrol sorgusunu, ardından güncelleme komutunu yazın.

### Doğrulanmış alıştırma cevapları

```sql
-- 1. Beklenen sonuc (1 satir): Deniz | Bilisim | 250
SELECT * FROM katilimcilar
WHERE birim = 'Bilisim' AND ucret >= 200;

-- 2. Beklenen sonuc (4 satir): Ali (100), Ayse (150), Can (100), Ece (200)
SELECT ad, birim, ucret FROM katilimcilar
WHERE ucret BETWEEN 100 AND 200
ORDER BY ad ASC;

-- 3. Beklenen sonuc (2 satir): Bilisim (400), Muhasebe (300)
SELECT birim, SUM(ucret) AS toplam_ucret
FROM katilimcilar
GROUP BY birim
HAVING SUM(ucret) >= 300
ORDER BY toplam_ucret DESC;

-- 4. Beklenen sonuc (2 satir): Ali (Muhasebe, 1. Kat, 20), Ece (Muhasebe, 1. Kat, 20)
SELECT k.ad, k.birim, b.kat, b.kontenjan
FROM katilimcilar AS k
INNER JOIN birimler AS b ON k.birim = b.birim_adi
WHERE b.kat = '1. Kat'
ORDER BY k.ad;

-- 5. Beklenen sonuc (4 satir): Bilisim (2), Muhasebe (2), Buro (1), Hukuk (0)
SELECT b.birim_adi, COUNT(k.ad) AS kisi_sayisi
FROM birimler AS b
LEFT JOIN katilimcilar AS k ON b.birim_adi = k.birim
GROUP BY b.birim_adi
ORDER BY kisi_sayisi DESC, b.birim_adi ASC;

-- 6. Once Ali (100) dogrulanir, ardindan yalnizca Ali satiri 120 olur
SELECT * FROM katilimcilar WHERE ad = 'Ali';
UPDATE katilimcilar SET ucret = 120 WHERE ad = 'Ali';
```

## Final sınavı bilgilendirmesi

[Marmara 2026-2027 akademik takvimine](https://takvim.marmara.edu.tr/year/2026/summary) göre final sınavları **4-17 Ocak 2027** tarihleri arasındadır. Kesin sınav günü, saati ve salonu ÖBYS'den ilan edilir. Değerlendirme, dönem boyunca Google Drive'da biriktirdiğiniz uygulama ürünlerini ve derste işlenen tüm araçların (Word, Excel, PowerPoint, Google Forms ve SQLite) temel kavram ile uygulamalarını kapsar.
