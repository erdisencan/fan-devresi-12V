# 12V radyatör fanı devresi

Araçlar için küçük bir alçak gerilim tasarımı: sigorta/röle kutusu, kablo demeti, su geçirmez konnektör ve 12V radyatör fanı. Parçalar datasheet verileriyle seçildi ve SolidCraft'ta 3D modellendi.

![Devrenin genel görünümü](genel-gorunum.png)

Akü (+) → 30 A sigorta → röle → kırmızı kablo → konnektör → fan → konnektör → siyah kablo → şase

## Ana parçalar

| Parça | Seçim |
|---|---|
| Fan | SPAL VA01-AP70/LL-36A, 12", 13,9 A (en kötü durumda 21,8 A) |
| Sigorta/röle kutusu | Eaton Bussmann 15303-2-6-4 |
| Sigorta / röle | 30 A mini / 35 A mikro |
| Konnektör | Metri-Pack 280, 2 yollu: 15300027 (dişi) + 15300002 (erkek) |
| Kablo | 12 AWG GXL, kırmızı 445 mm, siyah 383 mm |

Hesaplanan demet gerilim düşümü en fazla 0,11 V.

![Birbirine takılı konnektörler](konnektor-yakin.png)

## Dosyalar

| Dosya | İçerik |
|---|---|
| [fan-devresi-12V.md](fan-devresi-12V.md) | Pin tablosu, tam parça listesi, hesaplar, kontroller ve kaynaklar |
| [fan-devresi-12V.sc](fan-devresi-12V.sc) | SolidCraft tasarımı |
| [fan-devresi-12V.step](fan-devresi-12V.step) | Diğer CAD programları için STEP |
| [konnektor-step](konnektor-step) | Konnektörlerin orijinal 3D modelleri |

## Durum

Bu bir tasarım çalışmasıdır, prototipi yapılıp denenmedi. Üretmeden önce özellikle şunlar doğrulanmalı:

- Fanın bu konnektörle geldiği ve konnektördeki (+)/(-) yerleşimi
- Fanın kalkış akımı ve rölenin buna dayanımı
- Kablonun motor bölmesi sıcaklığındaki akım kapasitesi

Akü beslemesi ve röle bobininin kabloları modelde yok. Tahmini ölçülerin tam listesi [proje belgesinde](fan-devresi-12V.md#tahmini-veya-doğrulanmamış-noktalar).

## Konnektör modelleri

15300002 ve 15300027 modelleri Delphi/Aptiv'e aittir ve [Corsa-Technic](https://www.corsa-technic.com/item.php?item_id=945) ürün sayfalarından alınmıştır.
