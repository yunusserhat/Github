---
title: "10. Hafta. Google Forms ile yapılandırılmış veri toplama"
linkTitle: "10. Hafta. Google Forms ile veri toplama"
summary: "Doğrulama kurallı katılım formu kurun, soru türlerini doğru seçin ve kurgusal yanıtlarla formu test edin."
date: "2026-12-01"
type: book
weight: 110
---

## Hedef

Google Forms kullanarak kurumsal bir etkinlik için yapılandırılmış veri toplayacaksınız. Soru türlerinin veri kalitesine etkisini görecek, yanıt doğrulama kuralıyla hatalı girişleri form aşamasında engelleyecek ve kurgusal test yanıtlarıyla formun davranışını inceleyeceksiniz.

## Bilmeniz gerekenler

- **Yapılandırılmış veri.** Mesajlaşma uygulamalarından veya e-postalardan dağınık metin halinde gelen başvuruları ayıklamak zaman alır. Önceden tanımlı alanlardan oluşan bir form kullanıldığında yüzlerce yanıt doğrudan düzenli sütunlara ve satırlara dökülür.
- **Alan ve kayıt eşleşmesi.** Formda tanımlanan her soru arka plandaki tabloda bir **sütunu (alanı)**, gönderilen her form yanıtı ise bir **satırı (kaydı)** oluşturur.
- **Serbest metin tuzağı.** Birim adını kısa yanıtla sorduğunuzda kullanıcılar `Sekreterlik`, `sekreterlik `, `Sekreterlk` ve `Büro` gibi farklı yazımlar girer. Elektronik tablo bu yazımları dört ayrı birim olarak sayar. Seçenekleri önceden bilinen alanlarda **Açılır menü** veya **Çoktan seçmeli** soru türü kullanılır.
- **Kişisel veri minimizasyonu.** Bir etkinliğin oturum planlaması için gerekmeyen T.C. kimlik numarası, telefon veya adres gibi kişisel veriler toplanmaz. Uygulamalarda katılımcıları ayırt etmek için `K001` biçiminde kurgusal kodlar kullanılır.

## Soru türü seçimi

| Soru türü | Kullanım mantığı | Örnek alan |
| :--- | :--- | :--- |
| **Kısa yanıt** | Kısa serbest metin girişi alır. Mümkünse yanıt doğrulama ile sınırlandırılır. | Katılımcı Kodu |
| **Açılır menü** | Sabit listeden tek bir seçenek seçtirir ve yazım hatalarını önler. | Birim |
| **Çoktan seçmeli** | Az sayıdaki (2-5) seçenek arasından tek seçim yaptırır. | Oturum Tercihi, Materyal Talebi |
| **Onay kutuları** | Birden fazla seçime izin verir. Tabloya virgüllü metin olarak düştüğü için sayma işlemlerini zorlaştırır. | Yalnızca çoklu seçimin zorunlu olduğu alanlar |

## Adım adım uygulama

1. **Yeni form açma.** Tarayıcınızda [Google Forms](https://docs.google.com/forms/) sayfasını açın ve **Boş form** seçin.
2. **Başlık ve açıklama.** Form başlığına ve sol üstteki dosya adı kutusuna `Kampüs Ofis Becerileri Günü Katılım Formu` yazın. Form açıklamasına "Bu form eğitim amaçlı kurgusal veri toplamaktadır. Gerçek kişisel bilgi girmeyiniz." notunu ekleyin.
3. **Soruları ekleme ve zorunlu yapma.** Aşağıdaki soruları sırayla ekleyin ve her soru kartının sağ altındaki **Gerekli** anahtarını açın. Kendi çalışmanızda benzer bir kurgusal soru ekleyerek en az 4-5 soruluk düzenli bir form oluşturabilirsiniz.
   - **Katılımcı Kodu.** Türü **Kısa yanıt** olsun. Sağ alttaki üç noktadan **Yanıt doğrulama** seçeneğini açın. İlk kutuyu `Sayı` yerine **Metin** yapın, ikinci kutuyu **İçerir** bırakın ve üçüncü kutuya büyük harfle `K` yazın. Özel hata metnine `Kodu K001 biçiminde giriniz.` yazın.
   - **Birim.** Türü **Açılır menü** olsun. Seçenekleri ayrı satırlar halinde `Sekreterlik`, `Muhasebe`, `İnsan Kaynakları` ve `Bilişim` olarak ekleyin.
   - **Oturum Tercihi.** Türü **Çoktan seçmeli** olsun. Seçenekleri `Resmi Yazışma`, `Excel ile Veri Analizi`, `Etkili Sunum` ve `Veritabanı Temelleri` olarak ekleyin.
   - **Basılı Materyal Talebi.** Türü **Çoktan seçmeli** olsun. Seçenekleri `Evet` ve `Hayır` olarak ekleyin.
4. **Formu yayınlama ve önizleme.** Sağ üstte **Yayınla** düğmesi görünüyorsa önce formu yayınlayın. Ardından **Önizleme** (göz simgesi) düğmesiyle doldurulabilir formu yeni sekmede açın.
5. **Doğrulama testi.** Katılımcı Kodu kutusuna bilerek `123` yazıp alt soruya geçin. Kırmızı hata uyarısının çıktığını görün. Kutuyu `K001` olarak düzeltip uyarının kalktığını doğrulayın.
6. **Kurgusal yanıtlar ve kasıtlı tekrar.** `K001` ile `K006` arasında altı kurgusal yanıt gönderin. Her gönderimden sonra **Başka bir yanıt gönder** bağlantısını kullanın. Ardından yedinci bir yanıt daha gönderin ve bu yanıtta `K002` kodunu bilerek ikinci kez girin. Formun bu tekrarı engellemediğini gözlemleyin.

## Kontrol listesi

- Tüm sorularda **Gerekli** anahtarı açık ve kırmızı yıldız (`*`) görünüyor mu?
- `Katılımcı Kodu` sorusunda `Metin → İçerir → K` doğrulama kuralı çalışıyor mu?
- `Birim` sorusu açılır menü, `Oturum Tercihi` ve `Basılı Materyal Talebi` soruları çoktan seçmeli olarak tanımlandı mı?
- En az 5-6 kurgusal yanıt ve kasıtlı bir tekrar kaydı gönderildi mi?

**Google Drive teslimi.** Hazırladığınız Google Formu ve test yanıtları Google Drive hesabınızda kayıtlı olmalı, sonraki hafta dışa aktarmaya hazır beklemelidir. [Google Forms Yardım](https://support.google.com/docs/topic/9055404).
