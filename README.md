# hastane-sirasi-linked-list
Tek yönlü bağlı liste (FIFO) ile hasta sırası yönetimi
# Hastane Sırası Yönetimi (Linked List / FIFO)

Bu proje, Python kullanarak **Tek Yönlü Bağlı Liste (Singly Linked List)** veri yapısı ile bir hastane bekleme sırası simülasyonunu gerçekleştirir. Sıra yönetimi **FIFO (First-In, First-Out / İlk Giren İlk Çıkar)** mantığıyla çalışır.

## Özellikler
* **Hasta Ekleme (hasta_ekle):** Yeni hastayı sıranın sonuna ekler.
* **Hasta Muayene Etme (hasta_muayene_et):** Sıranın başındaki hastayı çıkarır ve bilgilerini ekrana yazdırır.
* **Sırayı Listeleme (sirayi_yazdi):** Bekleyen tüm hastaları sıra numarasıyla görüntüler.

## Zaman Karmaşıklıkları (Time Complexity)
| Metot | Karmaşıklık | Açıklama |
| :--- | :---: | :--- |
| hasta ekle | O(n) | Listenin sonuna ulaşmak için baştan sona ilerler |
| hasta_muayene_et | O(1) | Doğrudan head düğümünü günceller |
| sirayi_yazdir | O(n) | Listedeki tüm düğümleri dolaşır |

## Nasıl Çalıştırılır?
Python 3 kurulu bir ortamda (örneğin terminalde veya Google Colab'da) hastane_sirasi.py dosyasını çalıştırmanız yeterlidir:
