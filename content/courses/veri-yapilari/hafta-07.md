---
title: "7. Hafta: Arama ve Sıralama"
linkTitle: "7. Hafta - Arama ve Sıralama"
date: "2026-09-01"
type: book
weight: 80
draft: false
---

## 📊 Ders Sunumu ve Slaytlar

Ders sunumunu tarayıcıda doğrudan inceleyebilir veya sunum dosyasını indirebilirsiniz.

{{< cta cta_text="📄 7. Hafta Slaytları (PDF)" cta_link="/courses/veri-yapilari/hafta-07-slayt.pdf" cta_new_tab="true" >}}

1. [7. Hafta Slaytları (PDF olarak aç ve incele)](/courses/veri-yapilari/hafta-07-slayt.pdf)

---

## 🔍 Aradığımızı Nasıl Hızlı Buluruz?

Masada yedi sınav kağıdı var. Üzerlerinde 42, 4, 16, 8, 50, 15 ve 23 numaraları yazıyor. Bir öğrenci 23 numaralı kağıdını görmek istiyor. Bu hafta kağıdı iki yolla arıyoruz, ardından kağıtları sıralamak için üç yöntem görüyoruz.

<!--more-->

### Doğrusal Arama (Linear Search)

Kağıtlar karışıksa baştan başlayıp tek tek bakarız. 23'ü yedinci bakışta buluruz. Aradığımız kağıt hiç yoksa hepsine bakmadan yok diyemeyiz. Kağıt sayısı 2 katına çıkınca iş de 2 katına çıkar. Bu yüzden süre O(n) olur.

```python
def linear_search(items, target):
    for i in range(len(items)):
        if items[i] == target:
            return i
    return -1
```

Kod kağıdı bulursa sıra numarasını (index) verir. Sonuç `-1` ise kağıt listede yok demektir.

### İkili Arama (Binary Search)

Kağıtlar küçükten büyüğe sıralıysa ortadaki kağıda bakarız. 16 çıkar. 23 daha büyük olduğu için 16'yı ve solundaki kağıtları eleriz. Aynı işi kalan kağıtlarla tekrarlayınca 23'ü üçüncü bakışta buluruz.

```python
def binary_search(items, target):
    low, high = 0, len(items) - 1
    while low <= high:
        mid = (low + high) // 2
        if items[mid] == target:
            return mid
        if items[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return -1
```

`low` kalan ilk kağıdın, `high` kalan son kağıdın, `mid` ise ortadakinin index'idir. `//` işareti böler ve küsuratı atar.

| Kağıt Sayısı | Linear Search | Binary Search |
| ---: | ---: | ---: |
| 7 | 7 bakış | 3 bakış |
| 1.000 | 1.000 bakış | 10 bakış |
| 1.000.000 | 1.000.000 bakış | 20 bakış |

Tablo en kötü durumu gösterir. Kağıt sayısı 2 katına çıkınca binary search'te yalnızca bir bakış eklenir. Buna O(log n) deriz. Bu yöntem listenin sıralı olmasını ister.

---

## 🗂️ Kağıtları Sıralamanın Üç Yolu

Sıralamak da zaman alır. Aynı listede çok kez arayacaksak bir kez sıralarız, sonraki bütün aramalar hızlı olur.

### Seçerek Sıralama (Selection Sort)

Kalan kağıtların en küçüğünü buluruz ve sıradaki yere koyarız. Tek kağıt kalana kadar böyle devam ederiz.

```python
def selection_sort(items):
    for i in range(len(items) - 1):
        smallest = i
        for j in range(i + 1, len(items)):
            if items[j] < items[smallest]:
                smallest = j
        temp = items[i]
        items[i] = items[smallest]
        items[smallest] = temp
    return items
```

`smallest` en küçük kağıdın yerini tutar. `temp`, iki kağıdın yerini değiştirirken (swap) kenara koyduğumuz kağıttır.

### Eklemeli Sıralama (Insertion Sort)

İskambil kağıtlarını elimizde dizer gibi çalışırız. Soldaki kağıtlar hep sıralı durur. Sıradaki kağıdı onların arasında doğru yere sokarız.

```python
def insertion_sort(items):
    for i in range(1, len(items)):
        current = items[i]
        j = i - 1
        while j >= 0 and items[j] > current:
            items[j + 1] = items[j]
            j = j - 1
        items[j + 1] = current
    return items
```

`current` elimize aldığımız kağıttır. Solundaki daha büyük kağıtlar birer yer sağa kayar ve ona yer açar.

### Birleştirerek Sıralama (Merge Sort)

İki sıralı desteyi birleştirmek kolaydır, çünkü en küçük kağıt destelerden birinin başında durur. Kağıtları teke inene kadar ikiye böleriz, sonra komşu desteleri birleştiririz. Her yarıyı sıralamak için yöntem kendini çağırır. Yani [6. haftadaki özyineleme](/courses/veri-yapilari/hafta-06/) burada işe yarar.

```text
7 4 6 2 5 1 8 3
7 4 6 2   5 1 8 3            bölüyoruz
7 4   6 2   5 1   8 3
7   4   6   2   5   1   8   3
4 7   2 6   1 5   3 8
2 4 6 7   1 3 5 8            birleştiriyoruz
1 2 3 4 5 6 7 8
```

---

## ⚖️ Üç Sıralama Yöntemi Yan Yana

| Yöntem | Fikri | En Kötü Durum | Ne Zaman İyi? |
| :--- | :--- | :---: | :--- |
| **Selection Sort** | Kalanların en küçüğünü sıradaki yere koy | O(n²) | Anlaması en kolay olan |
| **Insertion Sort** | Sıradaki kağıdı doğru yere sok | O(n²) | Kağıtlar neredeyse sıralıysa |
| **Merge Sort** | İkiye böl, sırala, birleştir | O(n log n) | Kağıt çoksa |

Günlük işte sıralamayı kendimiz yazmayız. Python'da `sorted(items)` yeni ve sıralı bir liste verir.

---

## 📓 Ek Kod Rehberi (Insertion Sort Notebook)

Eklemeli sıralama (insertion sort) kodunun neden 0 yerine 1. index'ten başladığını, her satırın ne yaptığını ve satırlar değiştiğinde neyin bozulduğunu adım adım çalıştırarak incelemek için notebook dosyasını indirebilirsiniz.

{{< cta cta_text="📥 Insertion Sort Kod Rehberi (.ipynb)" cta_link="/courses/veri-yapilari/hafta-07-insertion-sort-rehberi.ipynb" >}}

1. [Insertion Sort Kod Rehberi (Jupyter Notebook, indir)](/courses/veri-yapilari/hafta-07-insertion-sort-rehberi.ipynb)

Dosyayı bilgisayarınızda Jupyter Notebook ya da VS Code ile açabilir, kurulum yapmak istemezseniz Google Colab'a yükleyip tarayıcıdan çalıştırabilirsiniz.

{{< cta cta_text="➡️ 8. Haftaya Geç: Hash Tablosu (Hash Table)" cta_link="/courses/veri-yapilari/hafta-08/" >}}
