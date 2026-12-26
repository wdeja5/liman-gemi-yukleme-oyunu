# Liman ve Gemi Yükleme Oyunu

iOS ve Android için Unity ile geliştirilen 3D liman ve gemi yükleme simülasyonu. Oyuncu konteynerleri gemiye elle dizer, dengeyi kurar, gemiyi sefere gönderir ve kazandığı parayla limanını büyütür.

> Bu depo oyunun tanıtım sayfasıdır. Kaynak kodu gizlidir.

![Gemi yükleme ekranı](images/yukleme.jpg)

## Oynanış

1. **Yükle:** Gelen konteynerleri gemiye kendin yerleştirirsin.
2. **Dengele:** Yükün ağırlığı geminin dengesini anlık değiştirir.
3. **Gönder:** Gemi dünya haritasında gerçek bir limana doğru yola çıkar.
4. **Büyüt:** Kazançla rıhtım, gemi ve personel alırsın.

| Liman | Dünya haritası |
|---|---|
| ![Liman](images/liman.jpg) | ![Harita](images/harita.jpg) |
| **Gemiler** | **Filo** |
| ![Gemiler](images/araba-gemisi.jpg) | ![Filo](images/filo.jpg) |
| **Oyunun başı: eski aile limanı** | **Yük boşaltma** |
| ![Eski liman](images/eski-liman.jpg) | ![Yük boşaltma](images/bosaltma.jpg) |

## Özellikler

- **Yük kuralları:** Ağır, kırılgan, soğuk, tehlikeli ve "ilk inecek" yüklerin her birinin ayrı yerleştirme kuralı var.
- **8 gemi tipi, 4 boy** ve dünya haritasında **92 liman**
- **İki tempo:** Küçük limanlarda sakin, büyük limanlarda süreli yükleme
- **Şirket yönetimi:** Personel, filo, finans ve sözleşmeler
- **Hikâyeli ilk saat**, günlük gemi, dalış, yarış ve fotoğraf modu
- **6 dil:** Türkçe, İngilizce, Almanca, Fransızca, İspanyolca, Portekizce
- **Adil model:** Gerçek parayla yük alanı, yükleme yardımı veya oyun parası satılmaz. Hesap açmak gerekmez.

## Teknik yapı

| Katman | İçerik | Büyüklük |
|---|---|---|
| Core | Oyun kuralları: yük, denge, ekonomi, sefer. Unity'ye bağımlı değil, saf C# | 43 dosya, yaklaşık 9.700 satır |
| App | Ekranlar, 3D sahne, giriş, ses, kayıt | 65 dosya, yaklaşık 15.700 satır |
| Testler | Kural testleri ve oyun içi testler | 45 dosya, yaklaşık 11.000 satır |

- **Unity 6.3, C#, URP**
- **Kurallar motordan ayrı:** Core katmanı `noEngineReferences` ile derlenir. Bu sayede oyun kuralları Unity sahnesi açılmadan test edilir.
- **Veri koddan ayrı:** Gemi, liman, ekonomi ve hikâye bilgileri JSON dosyalarında durur. Denge ayarı için kod değiştirmek gerekmez.
- **Tekrar oynatılabilir hamleler:** Günlük gemideki hamleler baştan oynatılarak sonuç doğrulanır.
- **354 kural testi** geçiyor.

## Durum

Sürüm 0.9. Oyun baştan sona oynanabiliyor, henüz mağazada yayınlanmadı.

- iOS simülatöründe denendi. Gerçek telefonda deneme sırada.
- Sıralama sunucusu, mağaza satın alma ve reklam bağlantıları şu an deneme sürümleriyle çalışıyor.

## Kullanılan açık veriler

Harita verisi [Natural Earth](https://www.naturalearthdata.com/) (kamu malı), bayraklar country-flags (kamu malı), ülke adları Unicode CLDR (Unicode License v3).

---

**English summary:** A 3D port and ship loading simulation for iOS and Android, built with Unity 6.3 and C#. Players stack every container by hand, keep the ship balanced and grow their port. Game rules live in a pure C# core with 354 passing rule tests. Playable from start to end, not released yet. Source code is private.

© 2026 Ziya Bilgin. Tüm hakları saklıdır.
