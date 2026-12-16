---
title: "6. Hafta: Özyineleme (Recursion)"
linkTitle: "6. Hafta - Özyineleme"
date: "2026-09-01"
type: book
weight: 70
draft: false
---

## 📊 Ders Sunumu ve Slaytlar

Ders sunumunu tarayıcıda doğrudan inceleyebilir veya sunum dosyasını indirebilirsiniz.

{{< cta cta_text="📄 6. Hafta Slaytları (PDF)" cta_link="/courses/veri-yapilari/hafta-06-slayt.pdf" cta_new_tab="true" >}}

1. [6. Hafta Slaytları (PDF olarak aç ve incele)](/courses/veri-yapilari/hafta-06-slayt.pdf)

---

## 🪞 Özyineleme (Recursion) Nedir?

Özyineleme (recursion), bir problemi aynı problemin daha küçük bir kopyasına bağlayarak çözme yöntemidir. Her çağrıda çözülen soru aynı kalır, yalnızca girdi küçülür. İç içe klasörler, ağaç yapıları ve böl ve yönet algoritmaları bu mantıkla çalışır.

<!--more-->

### İki Temel Bileşen

1. **Temel Durum (Base Case).** Fonksiyonun yeni çağrı açmadan doğrudan sonuç döndürdüğü durma koşuludur. Durma koşulu eksikse veya adım durma koşulunu atlıyorsa Python `RecursionError` hatası verir.
2. **Özyinelemeli Adım (Recursive Step).** Problemi küçülterek fonksiyonun kendi kopyasını çağırdığı ve dönen sonucu kullanarak kendi hesabını tamamladığı adımdır.

---

## 📚 Çağrı Yığını (Call Stack) ve Python Örnekleri

Her özyinelemeli çağrı, çağrı yığınında (call stack) kendi yerel değişkenlerini ve dönüş noktasını tutan ayrı bir kayıt (frame) açar. En son açılan çağrı ilk yanıtı verir, bekleyen çağrılar sırayla tamamlanır.

```python
def factorial(n):
    if n < 0:
        raise ValueError("Negatif sayı")
    if n == 0:
        return 1
    return n * factorial(n - 1)


def sum_items(items, index=0):
    if index == len(items):
        return 0
    rest = sum_items(items, index + 1)
    return items[index] + rest
```

---

## ⚖️ Zaman, Bellek ve Yöntem Seçimi

Düz bir Python listesinde toplam alırken döngü ve özyineleme farklı maliyetler üretir.

| Yöntem | Süre | Ek Alan | Baskın İş |
| :--- | :---: | :---: | :--- |
| **Döngü (Loop)** | $O(n)$ | $O(1)$ | Toplama |
| **Konumla Özyineleme** | $O(n)$ | $O(n)$ | Bekleyen çağrılar |
| **Dilimle (Slice) Özyineleme** | $O(n^2)$ | $O(n^2)$ | Açık çağrılardaki kopyalar |
