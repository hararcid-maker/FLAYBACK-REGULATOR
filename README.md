# 24 V / 60 W Flyback Güç Kaynağı

Demiryolu uygulamaları için tasarlanan, geniş girişli ve izole DC-DC dönüştürücü.

| Özellik | Değer |
|---|---|
| Giriş | 28–154 V DC |
| Çıkış | 24 V / 2,5 A (60 W) |
| Topoloji | Akım kontrollü flyback (UC3842 + IRFP460) |
| Geri besleme | TL431 + PC817 optokuplör |
| Koruma | Giriş sigortası, giriş/çıkış TVS, UVLO, akım sınırı |
| Kart | 160 x 110 mm, 2 katman |

## Klasörler

```
FLAYBACK_arge.kicad_pro   KiCad 9 projesi (bunu aç)
FLAYBACK_arge.kicad_sch   Şema
FLAYBACK_arge.kicad_pcb   PCB
BOM.csv                   Malzeme listesi
DATASHEET_LISTESI.md      Datasheet linkleri
Libraries/
  Symbols/                Şema sembolleri
  Footprints/             PCB footprintleri
  3DModels/               3D modeller (STEP)
Simulasyon/               LTspice simülasyonu
```

Semboller, footprintler ve 3D modeller proje içindeki `Libraries` klasöründen okunur; ayrıca kütüphane kurmak gerekmez.

## LTspice sonuçları
- **110 V, 60 W:** Çıkış yaklaşık 1 ms'de 24 V'a ulaşır.
- **28 V, 80 W:** Çıkış yaklaşık 2,2 ms'de 24 V'a ulaşır, 3,3 ms'den sonra sabitlenir.

`Simulasyon/Cizimm1_v10.asc` dosyasında `.param Vin=110 Pout=60` satırından giriş gerilimi ve çıkış gücü değiştirilebilir. Simülasyonda LT1243 ve LT1431 kullanılmıştır.

## Durum
Şema tamam, PCB'de parçalar yerleştirildi; yollar henüz çizilmedi. T1 (trafo) footprinti geçicidir, kart bu haliyle üretime verilmemelidir.

## Lisans
`Libraries` içindeki KiCad kütüphane verileri: CC-BY-SA 4.0 (KiCad istisnası ile), bkz. `Libraries/LICENSE_KiCad.md`.
