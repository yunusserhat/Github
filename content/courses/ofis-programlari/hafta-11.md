---
title: "11. Hafta. Form yanıtlarını dışa aktarma ve veritabanı sistemlerine giriş"
linkTitle: "11. Hafta. Form aktarımı ve VTYS"
summary: "Google Forms yanıtlarını E-Tablo ve Excel'e aktarın, düz tablonun sınırlarını inceleyin ve veritabanı sistemlerini karşılaştırın."
date: "2026-12-08"
type: book
weight: 120
---

## Hedef

Önceki hafta oluşturduğunuz formun yanıtlarını Google E-Tablolar ve Microsoft Excel ortamına aktaracak, tekrar eden kayıtların raporlamayı nasıl etkilediğini inceleyeceksiniz. Ardından düz elektronik tabloların kayıt yönetimindeki sınırlarını görüp Veritabanı Yönetim Sistemleri (VTYS) ve SQLite kavramlarına geçiş yapacaksınız.

## Adım adım uygulama

1. **Yanıtlar sekmesini açma.** Google Drive hesabınızdan hazırladığınız katılım formunu düzenleme modunda açın ve üst ortadaki **Yanıtlar** sekmesine tıklayın.
2. **E-Tablolara bağlama.** Sağ üstteki **E-Tablolara Bağla** düğmesine basın ve **Yeni e-tablo oluştur** seçeneğiyle tabloyu oluşturun.
3. **Tablo yapısını inceleme.** Açılan tabloda ilk sütuna otomatik eklenen **Zaman damgası** alanını inceleyin. Form sorularının sütun başlıklarına, gönderilen her yanıtın ise bir satıra dönüştüğünü görün.
4. **Excel olarak indirme.** `Dosya → İndir → Microsoft Excel (.xlsx)` adımıyla dosyayı bilgisayarınıza indirin. Türkçe harf bozulmasını önlemek için bu aşamada `.csv` yerine `.xlsx` biçimini seçin. İnen dosyanın adını `Form_Yanitlari.xlsx` yapın.
5. **Masaüstü Excel'de açma.** Dosyayı masaüstü Excel ile açın. Üstte sarı Korumalı Görünüm şeridi görünürse **Düzenlemeyi Etkinleştir** düğmesine tıklayın.
6. **Yinelenen kaydı vurgulama.** Yalnızca `Katılımcı Kodu` sütununu seçin. `Giriş → Koşullu Biçimlendirme → Hücre Kurallarını Vurgula → Yinelenen Değerler` adımıyla tekrar eden `K002` kayıtlarının kırmızı vurgulanmasını sağlayın.
7. **Kısa raporlama notu.** Tablonun altındaki boş bir satıra tekrar eden `K002` kaydının toplam katılımcı sayısını ve basılı materyal talebini nasıl 1 fazla gösterdiğini tek cümleyle yazıp dosyayı kaydedin.
8. **Drive teslimi.** `Form_Yanitlari.xlsx` dosyasını Google Drive'daki `Ofis_Programlari/04_Veritabani/` klasörüne yükleyin.

## Düz elektronik tablodan veritabanına geçiş

Elektronik tablolar bütçe ve hesap işlemleri için kullanışlıdır. Kayıt sayısı büyüdüğünde ise dört temel sınır ortaya çıkar.

1. **Yinelenen kimlik engellenmez.** Google Forms ve Excel aynı `K002` kodunun iki kez girilmesini durdurmaz. Hata sonradan elle bulunur.
2. **Veri tekrarı ve güncelleme zorluğu.** Her katılımcı satırına birim katı veya oturum salonu ayrı ayrı yazılırsa bir salon değiştiğinde yüzlerce satırı tek tek düzeltmek gerekir.
3. **Veri türü zayıflığı.** Excel'de sayı sütununa yanlışlıkla metin yazılabilir ve toplama formülleri bozulur.
4. **Birincil anahtar ve ilişki eksikliği.** Her kaydı tekil kılan kurallar ve tablolar arası bağlantılar veritabanı gerektirir.

Form, elektronik tablo ve veritabanı kavramlarının karşılıkları aşağıda özetlenmiştir.

| Google Forms | E-Tablo / Excel | Veritabanı (SQLite) |
| :--- | :--- | :--- |
| Her soru | Sütun (Başlık) | Alan (Column) |
| Her yanıt | Satır | Kayıt (Row) |
| Zorunlu (`*`) | Boş hücre kontrolü | `NOT NULL` |
| Açılır menü | Veri Doğrulama | `CHECK` / `FOREIGN KEY` |
| Tekil kod | Yinelenen değer bul | `PRIMARY KEY` / `UNIQUE` |

## Veritabanı, VTYS ve sistem karşılaştırması

- **Veritabanı ve VTYS farkı.** Veritabanı, birbiriyle ilişkili verilerin düzenli saklandığı yapıdır. Veritabanı Yönetim Sistemi (VTYS) ise bu verileri kurmamızı, korumamızı, güncellememizi ve sorgulamamızı sağlayan yazılımdır. Kütüphanedeki kitaplar ve kayıt defterleri veritabanına, ödünç verme kurallarını uygulayan yazılım ise VTYS'ye benzer.
- **SQL (Structured Query Language).** Veritabanına tablo kurma, veri ekleme ve sorgulama talimatı verdiğimiz ortak yapılandırılmış sorgu dilidir. Temel SQL komutları farklı sistemlerin neredeyse tamamında ortaktır.

| Sistem | Lisans | Çalışma yapısı | Tipik kullanım alanı |
| :--- | :--- | :--- | :--- |
| **Microsoft Access** | Kapalı kaynak (ücretli) | Masaüstü dosya tabanlı (Windows) | Küçük ofis kayıtları, form ve raporlama |
| **MySQL / MariaDB** | Açık kaynak | İstemci-sunucu | Web siteleri ve e-ticaret uygulamaları |
| **PostgreSQL** | Açık kaynak | İstemci-sunucu | Kurumsal sistemler, analitik ve bankacılık |
| **SQLite** | Açık kaynak (kamu malı) | Sunucusuz, tek `.db` dosyası | Mobil uygulamalar, masaüstü araçlar ve taşınabilir veri analizi |

Dersimizin kalan haftalarında açık kaynaklı **SQLite** motorunu tarayıcı üzerinden kurulum gerektirmeyen [SQLite Online](https://sqliteonline.com/) ortamında kullanacağız. SQLite sunucu kurulumu istemez ve tüm veritabanını tek bir `.db` dosyasında saklar.

## Kontrol listesi

- Form yanıtları E-Tablo üzerinden `.xlsx` biçiminde indirildi mi?
- Excel dosyasında yalnızca `Katılımcı Kodu` sütunundaki tekrar eden kayıt vurgulandı ve kısa yorum eklendi mi?
- `Form_Yanitlari.xlsx` dosyası `Ofis_Programlari/04_Veritabani/` klasörüne yüklendi mi?

**Google Drive teslimi.** `Ofis_Programlari/04_Veritabani/Form_Yanitlari.xlsx`.
