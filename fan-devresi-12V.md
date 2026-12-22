# 12V radyatör fanı devresi

Akü (+) → F1 (30 A) → köprü → röle R1 → kırmızı kablo → konnektör → fan → konnektör → siyah kablo → şase

## Pin bağlantı tablosu

Kutu kaviteleri 15303-2'nin alttan görünüşüne göredir [2].

| # | Nereden | Nereye | Kablo | Modelde |
|---|---|---|---|---|
| 1 | Akü (+), kutuya yakın ana sigorta üzerinden | Sigorta tarafı M6 saplaması (en fazla 80 A) | Bu projede boyutlandırılmadı | Hayır |
| 2 | A1 (F1 çıkışı) | B1 (R1 pin 30) | 12 AWG GXL kırmızı, 88 mm köprü | Evet |
| 3 | D2 (R1 pin 87) | Fan konnektörü, (+) kavite | 12 AWG GXL kırmızı | Evet |
| 4 | Fan konnektörü, (-) kavite | Şase M6 noktası | 12 AWG GXL siyah | Evet |
| 5 | Kontak sonrası +12V | Röle tarafı M6 saplaması (pin 86) | Bobin hattı, ince kablo | Hayır |
| 6 | B2 (R1 pin 85) | Termik anahtar veya ECU (şaseye çeker) | Bobin hattı, ince kablo | Hayır |

Fan kablosu: kırmızı (+), siyah (-) [1]. Konnektördeki A/B kavite yerleşimi datasheet'te yok; fan üzerinden doğrulanmalı.

## Parça listesi

| Parça | Numara | Adet | Kaynak |
|---|---|---|---|
| Fan, 12", 12V | SPAL VA01-AP70/LL-36A, su geçirmez konnektörlü | 1 | [1] |
| Sigorta/röle kutusu, yüksek kapaklı | Eaton Bussmann 15303-2-6-4 | 1 | [2][3] |
| Mini sigorta, 30 A | MIN030 | 1 | [2] |
| Mikro röle, 12V, 35 A | 3011ACR112 | 1 | [2] |
| Kutu terminali, 14-12 AWG | 12110845 | 3 | [2] |
| Kablo contası, mavi, 3,45-4,30 mm | 15324981 | 5 (3 kutu + 2 konnektör) | [2][4] |
| Boş kavite tapası | 12010300 | 31 | [2] |
| Dişi konnektör, 2 yollu | 15300027 | 1 | [4][5] |
| Karşılığı, erkek (fan tarafı) | 15300002 | 1 | [4] |
| Konnektör kilidi (TPA) | 15300014 | 1 | [4] |
| Dişi terminal, 16-12 AWG | 12129493 | 2 | [4] |
| Kablo, 12 AWG GXL | kırmızı 0,60 m, siyah 0,45 m | - | [6] |
| Spiral boru, iç 11 / dış 13 mm | 303 mm | 1 | tasarım |
| Halka pabuç, 12 AWG, M6 | - | 1 | tasarım |

B2 bobin hattı için ayrıca ince kabloya uygun bir terminal ve conta gerekir (18-16 AWG: 12110847 + 15324982) [2].

## Elektriksel hesap

| Büyüklük | Değer |
|---|---|
| Fan akımı, 13 V, serbest akış | 13,9 A |
| Fan akımı, en kötü durum (akış tamamen kapalı) | 21,8 A |
| Sigorta | 30 A (21,8 A bunun %73'ü) |
| Terminal sınırı | 30 A |
| Kablo direnci, 12 AWG, 25 °C | 5,82 mΩ/m |
| Demet gerilim düşümü (gidiş 488 mm + dönüş 410 mm) | 13,9 A'de 0,07 V; 21,8 A'de 0,11 V (%0,9) |

Fanın kendi kablosu, köprü, terminal geçişleri ve akü beslemesi bu düşüme dahil değildir.

**Neden GXL:** 12 AWG TXL'nin dış çapı yaklaşık 3,3 mm; mavi contanın 3,45 mm alt sınırının altında kalır. GXL yaklaşık 3,6 mm ile aralığa girer.

**Neden hazır köprü değil:** Kutunun hazır satılan köprü kablosu 1,84 mm². Tam fan akımını taşıyacağı için 12 AWG'den yapılmalı.

## Kablo kesim boyları

| Kablo | Modeldeki boy | Önerilen kesim (sıyırma ve pabuç payıyla, tahmini) |
|---|---|---|
| Kırmızı | 445 mm | 490 mm |
| Siyah | 383 mm | 415 mm |
| Köprü | 88 mm | 100 mm |

## Kontroller

| Kontrol | Sonuç |
|---|---|
| Gövde çakışması | İstenmeyen 0 (22 gövde). Tek kesişim konnektör contasında: 386 mm³, conta gevşek haliyle çizildiği için |
| Erkek konnektör 15300002 | 53 × 25,2 × 19,95 mm (üretici çizimiyle aynı) |
| Dişi konnektör 15300027 | 29,9 × 25,2 × 25 mm (üretici çizimiyle aynı) |
| Takılı konnektör boyu | 63 mm; ağızda 0,6 mm boşluk (çizimde en fazla 1,3 mm) |
| Kavite aralığı | 7,7 mm (üretici çizimiyle aynı) |
| Gövdeler kapalı | 22/22 |
| Fan kablo boyu | 430 mm (datasheet 430 ±10) |
| Fan flanşı / derinlik | Ø330,8 / 94,7 mm (datasheet ile aynı) |
| Kutu tabanı / yükseklik | 112,8 × 86 / 69,2 mm (datasheet ile aynı) |
| En küçük kablo bükülmesi | Demet R16 (4,4 × çap); köprü R12 (3,3 × çap); konnektör çıkışı R58 |
| Spiral boru bükülmesi | R40 (3,1 × çap) |

Bükülme değerleri tasarım tercihidir; üretici sınırı bulunamadı.

## Tahmini veya doğrulanmamış noktalar

- **Fan konnektörü:** Datasheet standart olarak su geçirmez olmayan AMP 180908 veriyor, su geçirmez olan istek üzerine. Bunun Metri-Pack 280 olduğu, SPAL'ın kablo ucunun FR-PT15300027 numarasından çıkarıldı. Fan sipariş edilmeden sorulmalı.
- **Fan stok kodu:** Datasheet, 30102038 adıyla yayımlanan dosyadan alındı; sayfanın üzerinde yalnızca model adı yazıyor.
- **Konnektör modelleri:** Üreticinin dış geometri (ENV) modelleridir. Kablo girişleri kapalı çizilmiştir; iç kaviteler, terminaller, kablo contaları ve TPA kilidi yoktur. Kablolar arka yüzeyde biter.
- **Takılı konum:** Üretici montaj modeli bulunamadı; konum dayanma yüzeyleri, kilit tırnağı ve çizimdeki boşluk sınırından hesaplandı.
- **Kutu kavite konumları:** Datasheet çiziminden ölçeklendi, yaklaşık ±1 mm.
- **Kanat, kol ve motor çapı:** Temsilidir. Fanın 4 kancası çizilmedi.
- **Plaka, ayaklar ve şase noktası:** Örnek montajdır, araca göre değişir.
- **Kalkış akımı ve sıcaklık:** Fanın kalkış akımı datasheet'te yok. Röle 35 A değeri dirençsel yük içindir. Kablonun motor bölmesi sıcaklığındaki akım kapasitesi de doğrulanmadı. Üçü de prototipte ölçülmeli.

## Kaynaklar

1. SPAL VA01-AP70/LL-36A: https://images.carid.com/spal-automotive/items/pdf/30102038-product-information.pdf
2. Prolec 9004, 15303 RTMR: https://www.swe-check.com.au/catalog/9004.pdf
3. Eaton 15300 RTMR: https://static.datasheets.com/doc/12245678-eaton-15303-4-0-4-ds.pdf
4. White Products, Metri-Pack 280 Sealed: https://whiteproducts.com/sealed280.php
5. TTI 15300027 (29,9 × 25,2 × 25 mm, 30 A): https://www.tti.com/content/ttiinc/en/apps/part-detail.html?partsNumber=15300027&mfgShortname=DCS
6. Southwire SPEC 50040, GXL (arama özetinden okundu): https://cabletechsupport.southwire.com/en/tile/53/cable/47708/?country=US
7. 15300002 çizimi (Delphi 15300033 rev 10) ve STEP: https://www.corsa-technic.com/item.php?item_id=945
8. 15300027 çizimi (Delphi 12129929 rev 04) ve STEP: https://www.corsa-technic.com/item.php?item_id=717
