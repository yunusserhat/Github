---
title: "Ofis Programları ve Veri Tabanlı Uygulamalar"
title_en: "Office Software and Database Applications"
linkTitle: "Ofis Programları"
summary: "Google Drive ve masaüstü Microsoft Office uygulamalarıyla temel ofis işleri, Google Forms ile veri toplama ve SQLite Online ile veritabanı sorguları."
summary_en: "14-week applied course for social-science students covering structured document design, spreadsheet budgeting, Google Forms data collection and relational SQL queries in open-source SQLite."
type: book
course_codes:
  - "BSP2007"
  - "BYS2011"
  - "OTV1007"
faculty: "SBMYO"
faculty_name: "Marmara Üniversitesi Sosyal Bilimler Meslek Yüksekokulu"
department: "Büro Yönetimi ve Yönetici Asistanlığı & Ofis Teknolojileri ve Veri Yönetimi"
department_en: "Vocational School of Social Sciences (Office Technologies and Data Management)"
term: "Güz"
term_en: "Autumn"
archived: false
multi_notice: "<strong>Ortak ders materyali.</strong> <code>BSP2007</code>, <code>BYS2011</code> ve <code>OTV1007</code> için aynı haftalık uygulamalar kullanılır. Kodunuza ait resmi ders saati, AKTS ve sınav duyurularını ÖBYS'den kontrol edin."
weight: 10
date: "2026-09-28"
aliases:
  - "/courses/Ofis Programlari/"
  - "/courses/Ofis%20Programlari/"
---

> **English overview.** Taught in Turkish for non-technical social-science students across three cross-listed sections (BSP2007, BYS2011, OTV1007), this 14-week open course book builds practical digital and data literacy around a single campus event scenario. Weekly portfolio tasks progress from document formatting and formula-driven Excel budgets to desktop PowerPoint presentations, Google Forms data collection and relational database queries (`SELECT`, `WHERE`, `GROUP BY`, `HAVING`, `UPDATE`, `DELETE`, `INNER JOIN`, `LEFT JOIN`) in open-source SQLite.

Bu sayfa **BSP2007, BYS2011 ve OTV1007** öğrencileri için ortak laboratuvar materyalidir. İlk yarıda Google Drive klasör düzeni ile masaüstü Word ve Excel uygulamalarını tamamladık. İkinci yarıda masaüstü PowerPoint sunuları, Google Forms ile yapılandırılmış veri toplama ve açık kaynaklı SQLite ([SQLite Online](https://sqliteonline.com/)) ile veritabanı uygulamaları yaptık. Her hafta üretilen dosyalar Google Drive klasörünüzde düzenli biçimde saklanır.

[**Önce giriş ve laboratuvar kurallarını okuyun →**](giris)

## Dersin sonunda yapabilecekleriniz

- Google Drive üzerinde kurumsal klasör yapısını kurmak, dosyaları düzenli arşivlemek ve güvenli izinlerle paylaşmak.
- Masaüstü Word'de standart resmi dilekçe, duyuru metni, iş yazısı ve tablolu toplantı tutanağı hazırlamak.
- Masaüstü Excel'de bütçe tablosu kurmak, formüller (`EĞER`, `EĞERSAY`, `ETOPLA`, `DÜŞEYARA`), koşullu biçimlendirme, veri doğrulama ve grafik oluşturmak.
- Masaüstü PowerPoint'te Slayt Asıl Görünümü (Slide Master) ve temiz görsel düzen kullanarak kurumsal sunu hazırlamak ve Excel verilerini sunuya aktarmak.
- Google Forms ile doğrulama kurallı veri toplamak, yanıtları E-Tablo ve Excel'e aktarmak ve düz tablonun sınırlarını değerlendirmek.
- SQLite üzerinde kurallı tablolar (`PRIMARY KEY`, `NOT NULL`, `UNIQUE`, `CHECK`, `FOREIGN KEY`) kurmak ve `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY`, `HAVING`, `UPDATE`, `DELETE`, `INNER JOIN` ile `LEFT JOIN` sorguları yazmak.
- Veritabanı sorgu çıktılarını CSV ve UTF-8 kodlamasıyla Excel'e aktararak uçtan uca kurumsal veri akışını tamamlamak.

## 2026-2027 güz dönemi akışı

[Marmara akademik takvimine](https://takvim.marmara.edu.tr/year/2026/summary) göre dersler **28 Eylül 2026 - 3 Ocak 2027**, ara sınav dönemi **16-22 Kasım 2026**, final dönemi **4-17 Ocak 2027** tarihlerindedir. Kesin ders ve sınav saatlerini ÖBYS'den izleyin.

| Hafta | Konu | Google Drive teslimi |
| :---: | :--- | :--- |
| 1 | [Google Drive ve Word'e giriş](hafta-01) | `01_Giris_ve_Dilekce/Dilekce_Ornegi.docx` |
| 2 | [Word'de belge düzeni ve tablolar](hafta-02) | `02_Word/Etkinlik_Duyurusu_v1.docx` ve `.pdf` |
| 3 | [Word'de görsel düzen ve stiller](hafta-03) | `02_Word/Etkinlik_Duyurusu_v2.docx` |
| 4 | [Word'de iş yazısı ve tutanak](hafta-04) | `02_Word/Etkinlik_Is_Yazisi.docx` ve `Toplanti_Tutanagi.pdf` |
| 5 | [Excel'de bütçe tablosu](hafta-05) | `03_Excel/Etkinlik_Butcesi.xlsx` |
| 6 | [Excel'de temel formüller](hafta-06) | Formüllü `Etkinlik_Butcesi.xlsx` |
| 7 | [Excel'de koşul, filtre ve grafik](hafta-07) | Filtreli ve grafikli `Etkinlik_Butcesi.xlsx` |
| 8 | [Ara sınav](hafta-08) | Word ve Excel uygulaması |
| 9 | [Masaüstü PowerPoint ile kurumsal sunu](hafta-09) | `05_Sunu/Etkinlik_Sunusu.pptx` ve `.pdf` |
| 10 | [Google Forms ile yapılandırılmış veri toplama](hafta-10) | Google Forms katılım formu ve test yanıtları |
| 11 | [Form yanıtlarını dışa aktarma ve veritabanına geçiş](hafta-11) | `04_Veritabani/Form_Yanitlari.xlsx` |
| 12 | [SQLite Online ile ilk tablo ve temel sorgular](hafta-12) | `04_Veritabani/etkinlik.db` ve `01_ilk_sorgular.sql` |
| 13 | [SQL'de çoklu koşullar, özetleme ve gruplama](hafta-13) | `04_Veritabani/02_sorgular_ve_ozet.sql` ve güncel `etkinlik.db` |
| 14 | [SQL tamamlama, tablo ilişkileri ve final özeti](hafta-14) | `04_Veritabani/03_son_hafta_iliski.sql` ve güncel `etkinlik.db` |

## Ölçme ve değerlendirme

Yarıyıl içi çalışmaların başarı notuna katkısı **%40**, finalin katkısı **%60** oranındadır. Bu dağılım [SBMYO yönerge tablosunda](https://www.marmara.edu.tr/dosya/oidb/Mevzuat/2025/Sinav_ve_basari_degerlendirme_y%C3%B6nergesi_mu-04122025.pdf) yer alır. Dönem boyunca her hafta üretilen uygulama dosyaları `Ofis_Programlari` Google Drive klasörünüzde tutulur. Öğretim elemanı bu klasör üzerinden haftalık dosya takibini yapar ve tüm dönem ürünleri sınav ve laboratuvar değerlendirmesine dahil edilir. Bütünleme sınavı, yapıldığı durumda finalin yerine geçer.

## İndirilebilir uygulama dosyaları

- [Excel için örnek etkinlik bütçesi](ornek-butce.xlsx). Kurgusal sekiz bütçe kalemi içerir, beklenen genel toplam **1.920 TL** tutarındadır.
- [Ek SQLite alıştırma betiği](ornek-kayitlar.sql). Ders içi uygulamalara ek olarak kendi başına pratik yapmak isteyen öğrenciler için iki ilişkili tablo (`oturumlar` ve `etkinlik_kayitlari`), dört oturum ve on iki kurgusal kayıt içerir.

## Resmi ve yardımcı kaynaklar

- [Google Drive Yardım](https://support.google.com/drive) · [Google Forms Yardım](https://support.google.com/docs/topic/9055404) · [Microsoft Office Desteği](https://support.microsoft.com/tr-tr/office) · [Marmara BYS](https://bys.marmara.edu.tr/)
- [SQLite Online](https://sqliteonline.com/) · [SQLite Belgeleri](https://www.sqlite.org/docs.html) · [DB Browser for SQLite](https://sqlitebrowser.org/)
- [BSP2007 resmi ders sayfası](https://meobs.marmara.edu.tr/Ders/ofis-programlari/bsp2007-69548-3819) · [BYS2011 resmi ders sayfası](https://meobs.marmara.edu.tr/Ders/ofis-programlari/bys2011-93166-5859) · [OTV1007 resmi ders sayfası](https://meobs.marmara.edu.tr/Ders/ofis-yazilimlari-ve-veri-tabanli-uygulamalar/otv1007-96514-5904)
