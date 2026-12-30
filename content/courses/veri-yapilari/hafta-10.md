---
title: "10. Hafta: Ağaç (Tree), BST, Heap, Graf (Graph) ve Dönem Özeti"
linkTitle: "10. Hafta - Ağaç, Heap ve Graf"
date: "2026-09-01"
type: book
weight: 110
draft: false
---

## 📊 Ders Sunumu ve Slaytlar

Ders sunumunu tarayıcıda doğrudan inceleyebilir veya sunum dosyasını indirebilirsiniz.

{{< cta cta_text="📄 10. Hafta Slaytları (PDF)" cta_link="/courses/veri-yapilari/hafta-10-slayt.pdf" cta_new_tab="true" >}}

1. [10. Hafta Slaytları (PDF olarak aç ve incele)](/courses/veri-yapilari/hafta-10-slayt.pdf)

---

## 🌿 Veriler Tek Sıraya Dizilmiyorsa Ne Yaparız?

Dönem boyunca verileri hep yan yana ya da arka arkaya dizdik. Bu hafta tek sıraya sığmayan veriler için birbirinin eksiklerini kapatan dört yeni yapı görüyoruz.

<!--more-->

### 1. Ağaç (Tree)

Bilgisayardaki klasörler iç içe durur. Adlarını alt alta tek listeye yazmak hangi dosyanın hangi klasörde olduğunu göstermez. Her klasörü içindekilere bir çizgiyle bağlayınca ters bir ağaç çıkar.

```text
                    Dersler
         /             |             \
   Matematik     Veri Yapıları     İngilizce
       |            /      \
   ödev.pdf    Hafta 7    Hafta 9
                             |
                         kitap.pdf
```

1. **Düğüm (node).** Her klasör ve her dosyadır.
2. **Kök (root).** En üstteki node, burada `Dersler`.
3. **Yaprak (leaf).** Altında başka node olmayanlardır. Boş bir klasör de leaf olur.

Tree'de her node'un hemen üstünde tek bir node vardır. Bu yüzden root'tan bir dosyaya yalnızca bir yol iner ve o yol dosyanın adresini verir. Bir klasörde kaç öğe olacağı belli olmadığı için Python'da alt öğeler `children` adlı bir listede tutulur.

```python
class TreeNode:
    def __init__(self, name):
        self.name = name
        self.children = []

root = TreeNode("Dersler")
root.children.append(TreeNode("Matematik"))
root.children.append(TreeNode("Veri Yapıları"))
root.children.append(TreeNode("İngilizce"))
```

Genel bir tree veriyi düzenli tutar ama yerini bilmediğimiz bir dosyayı ararken hangi dala gireceğimizi söyleyen bir yön kuralı yoktur. En kötü durumda bütün düğümlere tek tek bakılır, yani arama O(n) sürer.

---

## 🔎 2. İkili Arama Ağacı (Binary Search Tree, BST)

[7. haftadaki](/courses/veri-yapilari/hafta-07/) sıralı listeye 20 numaralı yeni bir kağıt eklemek için sağdaki kağıtları kaydırmak gerekir. [9. haftadaki](/courses/veri-yapilari/hafta-09/) hash table'da ise sıra yoktur. Genel tree'de de yön kuralı yoktur. Bunları çözmek için tree'ye tek bir yön kuralı koyarız. Her node'un en fazla iki kolu olur (`left` ve `right`), küçükler sola, büyükler sağa gider. Bu yapının kısa adı BST'dir.

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.left = None
        self.right = None

def contains(root, target):
    current = root
    while current is not None:
        if target == current.data:
            return True
        if target < current.data:
            current = current.left
        else:
            current = current.right
    return False
```

Dengeli bir BST'de 1 milyon kağıt yaklaşık 20 bakışta aranır, süre O(log n) olur. Kağıtlar küçükten büyüğe sırayla gelirse yol hiç ayrılmaz, BST tek sıraya döner ve arama O(n) olur.

---

## 🏥 3. Öncelik Kuyruğu (Priority Queue) ve Heap

BST bütün verileri sıralı tutar. Acil servisteki gibi bize her seferinde yalnızca en acil olan lazımsa hepsini sıralamak gerekmez. Önceliğe göre işleyen düzene öncelik kuyruğu (priority queue), onu hızlı kuran ağaca heap denir. Üstteki hasta altındakilerden hep daha acildir ve seviyeler soldan sağa boşluksuz dolar.

```python
import heapq

patients = []
heapq.heappush(patients, (7, "Ada"))
heapq.heappush(patients, (2, "Can"))
heapq.heappush(patients, (4, "Ece"))
heapq.heappush(patients, (1, "Ali"))

print(heapq.heappop(patients))  # (1, 'Ali')
print(heapq.heappop(patients))  # (2, 'Can')
```

En acil hastayı görmek O(1) sürer. Seviyeler boşluksuz dolduğu için heap hiç tek sıraya dönmez, eklemek ve çıkarmak her zaman O(log n) sürer.

---

## 🚇 4. Graf (Graph) ve En Az Duraklı Yol

Tree, BST ve heap'te bir root vardır ve yollar aşağı inip birleşmez. Metro haritasında ise aynı durağa birden fazla yoldan varılır ve root yoktur. Duraklar node, iki durağı bağlayan hatlar kenar (edge) olur. Haritayı Python'da `dict` ile tutabiliriz.

```python
metro = {
    "Hastane": ["Meydan", "Park"],
    "Meydan": ["Hastane", "Çarşı", "Okul"],
    "Park": ["Hastane", "Okul"],
    "Çarşı": ["Meydan", "Sahil"],
    "Okul": ["Meydan", "Park", "Müze"],
    "Sahil": ["Çarşı", "Müze"],
    "Müze": ["Okul", "Sahil"],
}
```

Başlangıç durağından halka halka yayılarak en az duraklı yolu bulma yöntemine genişlik öncelikli arama (BFS) denir. Sıradaki durağı [5. haftadaki queue](/courses/veri-yapilari/hafta-05/) verir, böylece yakın duraklar uzaklardan önce incelenir.

---

## 🧭 Hangi İşte Hangi Yapı?

| En Sık Ne Yapacağız? | Yapı | Hızı |
| :--- | :--- | :--- |
| Index'i bilinen elemanı okumak | Array | O(1) |
| Başa eleman eklemek | Linked List | O(1) |
| En son koyduğumuzu almak | Stack | O(1) |
| İlk geleni almak | Queue | O(1) |
| Adından ya da numarasından bulmak | Hash Table | Ortalama O(1) |
| Sırayı bozmadan eklemek ve aramak | BST | Dengeliyse O(log n) |
| En acil olanı almak | Heap | O(log n) |
| En az duraklı yolu bulmak | Graph (BFS) | Node ve edge sayısı kadar |

Her işe uyan tek bir yapı yoktur. Önce en sık yapacağımız işe bakarız, sonra o işi hızlı yapan yapıyı seçeriz.
