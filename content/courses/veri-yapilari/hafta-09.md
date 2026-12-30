---
title: "9. Hafta: Hash Tablosu (Hash Table), dict ve set"
linkTitle: "9. Hafta - Hash Tablosu"
date: "2026-09-01"
type: book
weight: 100
draft: false
---

## 📊 Ders Sunumu ve Slaytlar

Ders sunumunu tarayıcıda doğrudan inceleyebilir veya sunum dosyasını indirebilirsiniz.

{{< cta cta_text="📄 9. Hafta Slaytları (PDF)" cta_link="/courses/veri-yapilari/hafta-09-slayt.pdf" cta_new_tab="true" >}}

1. [9. Hafta Slaytları (PDF olarak aç ve incele)](/courses/veri-yapilari/hafta-09-slayt.pdf)

---

## 🔑 Hiç Sıralamadan Bulabilir miyiz?

[7. haftada](/courses/veri-yapilari/hafta-07/) 23 numaralı kağıdı iki yolla aradık. Tek tek bakmak yavaştı. Ortadan bölmek hızlıydı ama sıralı liste istiyordu. Bu kez kağıdı koyarken yerini numarasından hesaplıyoruz. Ararken aynı hesabı yapıyoruz ve doğrudan oraya gidiyoruz.

<!--more-->

### Kağıdın Yerini Hesaplamak

Beş dolabımız olsun, üzerlerinde 0'dan 4'e kadar numaralar yazsın. Kağıdın numarasını 5'e böleriz, kalan sayı dolabın numarası olur. Python'da kalanı `%` işareti verir. `23 % 5` işlemi 3 ettiği için 23 numaralı kağıt 3 numaralı dolaba gider.

1. **Anahtar (key).** Aramada kullandığımız bilgidir. Bu örnekte 23.
2. **Hash fonksiyonu (hash function).** Key'i dolap numarasına çeviren hesaptır.
3. **Hash tablosu (hash table).** Dolapların tamamıdır.
4. **Kova (bucket).** Hash table'da her dolabın asıl adıdır.

---

## 💥 Çakışma (Collision)

Kağıtlardan biri de 8 numaralı. `8 % 5` işlemi de 3 ettiği için 23 ile aynı bucket'a düşer. İki key'in aynı bucket'a düşmesine çakışma (collision) denir. Her bucket'ta küçük bir liste tutarız. Böylece iki kağıt yan yana durur ve ikisini de buluruz.

| Bucket | Kağıtlar |
| :---: | :---: |
| 0 | 50, 15 |
| 1 | 16 |
| 2 | 42 |
| 3 | 23, 8 |
| 4 | 4 |

23'ü ararken yalnızca bucket 3'e bakarız. Kağıtlar dengeli dağılırsa ve kağıt arttıkça bucket sayısı da artarsa arama ortalama O(1) sürer. Bütün kağıtlar aynı bucket'a düşerse süre O(n) olur.

---

## 🛠️ Python ile Hash Table

```python
table = [[], [], [], [], []]

def put(table, number):
    index = number % len(table)
    table[index].append(number)

def contains(table, number):
    index = number % len(table)
    return number in table[index]
```

`put` kağıdı yerine koyar, `contains` kağıdın orada olup olmadığına bakar. İkisi aynı hesabı yaptığı için koyduğumuz kağıdı hep aynı yerde buluruz.

---

## 📖 Python'da dict ve set

Bu tabloyu her seferinde kendimiz yazmayız. Python'daki hazır hash table'ın adı sözlük (dict). Her key'in yanında bir de değer (value) tutar. Küme (set) ise yalnızca key tutar.

```python
scores = {"Can": 80, "Ece": 95}
scores["Ada"] = 90
print(scores["Can"])      # 80
print("Ali" in scores)    # False

days = set()
days.add("12 Mart")
print("12 Mart" in days)  # True
```

### Kelime Saymak

Bir metinde hangi kelimenin kaç kez geçtiğini dict ile sayabiliriz. Kelime key, kaç kez geçtiği value olur.

```python
def count_words(words):
    counts = {}
    for word in words:
        if word in counts:
            counts[word] += 1
        else:
            counts[word] = 1
    return counts

words = ["elma", "armut", "elma", "muz", "elma"]
print(count_words(words))  # {'elma': 3, 'armut': 1, 'muz': 1}
```

---

## ⚖️ Üç Arama Yolu Yan Yana

| Yol | 23 İçin | Süre | Ne İster? |
| :--- | :---: | :---: | :--- |
| **Linear Search** | 7 bakış | O(n) | Hiçbir şey |
| **Binary Search** | 3 bakış | O(log n) | Sıralı liste |
| **Hash Table** | En fazla 2 bakış | Ortalama O(1) | Fazladan yer |

Hash table kağıtları sıralı tutmaz. Numarası 10 ile 30 arasında olan kağıtları istiyorsak sıralı liste daha uygundur.

{{< cta cta_text="➡️ 10. Haftaya Geç: Ağaç, BST, Heap ve Graf" cta_link="/courses/veri-yapilari/hafta-10/" >}}
