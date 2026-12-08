# 24 V / 60 W Flyback Güç Kaynağı

Demiryolu uygulamaları için tasarlanan, geniş girişli ve izole bir DC-DC dönüştürücü.

| Özellik | Değer |
|---|---|
| Giriş | 28–154 V DC |
| Çıkış | 24 V / 2,5 A (60 W) |
| Topoloji | Akım kontrollü flyback |
| Geri besleme | TL431 + PC817 optokuplör |
| Koruma | Giriş/çıkış sigortası, varistör, TVS, akım sınırı |

## LTspice sonuçları
- **110 V, 60 W:** Çıkış yaklaşık 1 ms'de 24 V'a ulaşır.
- **28 V, 80 W:** Çıkış yaklaşık 2,2 ms'de 24 V'a ulaşır, 3,3 ms'den sonra sabitlenir.

## Kullanım
1. `Cizimm1_v10.asc` dosyasını indirip LTspice'ta açın.
2. `.param Vin=110 Pout=60` satırından giriş gerilimini ve çıkış gücünü değiştirin.
3. **Run**'a basıp `Vout`'a tıklayın.

> Simülasyonda LT1243 ve LT1431 kullanılmıştır; kartta karşılıkları UC2843/UC3843 ve TL431'dir.

**Durum:** Simülasyon aşamasında, prototip henüz kurulmadı.
