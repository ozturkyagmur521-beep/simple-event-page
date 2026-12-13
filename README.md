# simple-event-page

Bir tasarım atölyesini tanıtan tek sayfalık bir etkinlik sayfası. Hiçbir kütüphane ya da framework yok; yalnızca HTML ve CSS ile yazıldı.

Sayfada uydurma bir etkinlik var: Londra'daki Digital Arts Academy'de yapılan **Creative Design Workshop**. Atölyede tipografi ve renk paleti oluşturma gibi modern tasarımın temel konuları işleniyor.

## Görünüş

- **Renkli arka plan lekeleri:** Pembe, mor ve şeftali tonunda üç büyük daire `filter: blur()` ile bulanıklaştırılıyor. Sayfaya yumuşak, degrade bir arka plan veriyorlar.
- **Yarı saydam kart:** İçerik yuvarlak köşeli, gölgeli, hafif saydam beyaz bir kartın içinde duruyor.
- **Sabit üst bar:** Sayfa kaydırılırken üstte kalıyor ve arkasını `backdrop-filter` ile bulanıklaştırıyor.
- **Etkinlik bilgisi kutusu:** Tarih ve yer, sol kenarında mor çizgi olan ayrı bir kutuda.
- **Kayıt düğmesi:** Mordan laciverte degrade bir düğme; üzerine gelince hafifçe yukarı kalkıyor.
- **Yazı tipi:** Google Fonts'tan Inter.

## Dosyalar

```
index.html   Sayfanın yapısı: üst bar, başlık, etkinlik bilgisi, açıklama, kayıt düğmesi
style.css    Bütün görsel tasarım (yorumlar Türkçe)
```

## Çalıştırma

Kurulum gerekmez. `index.html` dosyasını tarayıcıda açman yeterli. Inter yazı tipi Google Fonts'tan geldiği için internet yoksa sayfa sistem yazı tipiyle görünür.

## Notlar

Bu bir tasarım çalışması. "Register Today" düğmesi şu an bir yere bağlı değil (`href="#"`) ve sayfadaki etkinlik bilgileri örnek amaçlı.
