# YouTube Music — Android Auto (Coolwalk) Teması

Araç içi multimedya ekranları (Togg, Android tabletler vb.) ve dokunmatik geniş ekranlar için **Stylus** eklentisiyle çalışan, **Android Auto Coolwalk** tarzı koyu ve sade bir YouTube Music (`music.youtube.com`) arayüz temasıdır.

## Ekran Görüntüleri

### Ana Sayfa
Üstte yatay sekmeler, eşit boyda 5×2 mod kartları, ortalanmış 5'li raf düzeni ve dokunmatik alt kontrol çubuğu.



### Şarkı Listesi (Sıradaki)
`#main-panel` gizlenmiş, tam ekran ve tüm satırdan tıklanabilir şarkı sırası. Çalan şarkı yalnızca mavi ikonla vurgulanır.



## Öne Çıkan Özellikler

- **Yatay Üst Menü:** Sol kenar çubuğu kaldırılarak **Ana Sayfa**, **Keşfet** ve **Kitaplık** sekmeleri üstte hap (pill) görünümüne taşındı.
- **5×2 Eşit Mod Kartları:** Ana sayfadaki mod butonları (Enerjik, Keyifli, Antrenman vb.) yatay kaydırmaya gerek kalmadan 5×2 eşit boyutlu ızgara düzeninde gösterilir.
- **Sade Raf Düzeni:** Her rafta maksimum 5 öğe gösterilir, yatay kaydırma okları, kullanıcı avatarı ve gereksiz başlık öğeleri gizlenir; raflar `%80` genişlikte ortalanır.
- **Tam Ekran Şarkı Sırası:** Oynatıcı ekranındaki sol kapak paneli (`#main-panel`), Şarkı Sözleri, Yorumlar ve `steering-chips` filtreleri kaldırılarak listeye maksimum alan açılır.
- **Tüm Satırdan Seçim:** Şarkı sırasındaki herhangi bir yere dokunarak oynatma başlatılabilir; çalan şarkının metni kararmadan yalnızca ikonu mavi renkle öne çıkar.
- **Araç İçin Alt Kontrol Çubuğu:** Büyük önceki/oynat-duraklat/sonraki butonları, okunabilir büyük süre göstergesi (`time-info`) ve kalınlaştırılmış dokunmatik ilerleme çubuğu.
- **Dikkat Dağıtmayan Arayüz:** Promosyon bannerları, profil simgesi, orta kontrol butonları ve sağ taraftaki ses çubuğu gizlenmiştir.

## Kurulum (Stylus)

1. Tarayıcına **Stylus** eklentisini kur ([Chrome / Edge / Brave](https://www.google.com/search?q=https%3A%2F%2Fchromewebstore.google.com%2Fdetail%2Fstylus%2Fclngdbkpkpeebahjckkjfobafhncgmne) veya [Firefox](https://www.google.com/search?q=https%3A%2F%2Faddons.mozilla.org%2Ffirefox%2Faddon%2Fstyl-us%2F)).
2. Repodaki `youtube-music-android-auto.user.css` dosyasının **Raw** bağlantısını açarak tek tıkla kur veya:
   - Stylus simgesine tıkla → **Yeni stil yaz** seçeneğini aç.
   - CSS kodunun tamamını yapıştır.
   - **Uygulanacak yerler** kısmında alan adının `music.youtube.com` olduğundan emin ol ve kaydet.
3. `https://music.youtube.com` adresini yenile (`F5`).

## Özelleştirme

CSS dosyasının en başındaki `:root` bölümünden vurgu rengini ve boyutları kolayca değiştirebilirsin:

```css
:root {
  --aa-accent: #4c8df6; /* Vurgu rengi (ör. yeşil için #1db954, kırmızı için #ff2d55) */
  --aa-tabs-height: 68px;
  --ytmusic-player-bar-height: 112px !important;
  --ytmusic-nav-bar-height: 82px !important;
}
```

## Lisans

Bu proje **MIT** lisansı ile paylaşılmıştır.
