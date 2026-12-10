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
`Simulasyon/Cizimm1_v10.asc` dosyasında `.param Vin=110 Pout=60` satırından giriş gerilimi ve çıkış gücü değiştirilebilir. Simülasyonda LT1243 ve LT1431 kullanılmıştır.

## Güncellemeler (10.12.2026)

- **Simülasyon yenilendi:** `Simulasyon/Flyback_24V_60W_SoftStart.asc` güncel çizimdir.
  Sekonder tarafa yumuşak başlatma eklendi (Css 220 nF, Dss1/Dss2 1N4148, Rss 100k).
  Sonuç: 28, 110 ve 154 V girişte çıkış ~22–25 ms'de, aşma yapmadan 24 V'a oturuyor.
  `Cizimm1_v10.asc` eski sürümdür.
- **Kontrolcü:** UC3843 (simülasyonda LT1243).
- **BOM:** `Flyback 24 V 60 W BOM (pertinaks prototipi).xlsx` (direnc.net parçaları, datasheet linkleri).
- **Test prosedürü:** `Flyback 24 V 60 W prototip test prosedürü.docx` (TP-FLY60-001, 10 test).

## Lisans
`Libraries` içindeki KiCad kütüphane verileri: CC-BY-SA 4.0 (KiCad istisnası ile), bkz. `Libraries/LICENSE_KiCad.md`.
