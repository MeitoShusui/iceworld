# ICE WORLD 1.6

CS 1.6 tarzında, ice_world haritasında oynanan, tarayıcı tabanlı FPS. Tek oyunculu (botlara karşı) ve çok oyunculu modları var. Kurulum gerektirmez. Oyun `index.html` dosyasıdır; gerçek silah modelleri, dokuları ve sesleri `assets/iw_assets.bin` paketindedir.

Oyun adresi: https://meitoshusui.github.io/iceworld/

## Modlar

- **Tek oyuncu:** Takımını, takım arkadaşı ve rakip bot sayısını, zorluğu (kolay/orta/zor) seçip botlara karşı raunt maçı oynarsın.
- **Çok oyunculu:** ODA KUR'a bas, davet linkini arkadaşlarına gönder. Oda sahibi isterse oyun içi menüden bot da ekleyebilir.

Her raunt 2 dakika sürer. Bir takımın herkesi ölünce ya da süre bitince raunt biter. Süre bittiğinde daha çok oyuncusu hayatta olan takım kazanır. Ölünce takım arkadaşını izlersin.

## Silahlar

Herkes bıçak ve tabancayla doğar (T: Glock, CT: USP). Her takımın doğma alanında, yerde AK-47, M4A1, AWP, MP5, M3 ve Deagle bulunur. Doğma alanları duvarlarla korunur, karşı spawn'dan doğrudan görülmez.

Silahlar gerçek silah modelleridir (PBR dokulu, hareketli parçalı: sürgü, kapak, mekanizma, pompa, şarjör):

| Oyundaki ad | Model | Nişangah (sağ tık) |
|---|---|---|
| AK-47 | AK-47 | Red dot — 1x / 1.5x |
| M4A1 | M4A1 karabina | ACOG dürbün (dürbün görünümü, kırmızı nokta) — 2x / 4x |
| AWP | M700 tabanlı keskin nişancı tüfeği | Dürbün — 2.5x / 10x |
| MP5 | MP5 tabanlı hafif makineli | Red dot — 1x / 1.5x |
| M3 | Remington 870 pompalı | Gez-arpacık |
| Glock / USP / Deagle | M1911 (farklı kaplama ve boyut) | Gez-arpacık |

Atış sesleri gerçek silah kayıtlarıdır: yakın patlama + açık alan yankısı, uzaktaki atışlar için ayrıca orta ve uzak mesafe kayıtları kullanılır (ses ~343 m/s gecikmeyle gelir). Şarjör çıkarma/takma, kurma kolu, sürgü bırakma, sürgü mekanizması (AWP), pompa ve fişek doldurma (M3) sesleri de gerçek kayıttır. Silah paketi yüklenemezse oyun eski kod içi modellerle ve sentez seslerle çalışmaya devam eder.

## Kontroller

| Tuş | İşlev |
|---|---|
| WASD | Hareket |
| Boşluk | Zıpla |
| Shift | Sessiz yürü (adım sesi çıkmaz) |
| Ctrl / C | Eğil |
| 1 / 2 / 3 | Ana silah / tabanca / bıçak |
| Q | Son silah |
| G | Elindeki silahı yere at |
| E | Yerdeki silahla elindekini değiştir (boş slota otomatik alınır) |
| Sol tık | Ateş / bıçak |
| Sağ tık | Nişan al (nişangaha göre 1–2 kademe) / AWP dürbünü / ağır bıçak darbesi |
| R | Şarjör değiştir |
| Tab | Skor tablosu |
| Esc | Menü (davet linki, takım değiştirme, botlar, fare hassasiyeti) |

## Ayarlar

Ana menüdeki AYARLAR bölümünden grafik kalitesi (düşük/orta/yüksek), hedef işareti (nokta/artı), fare hassasiyeti ve ses seviyesi ayarlanır. Yavaş bilgisayarlarda DÜŞÜK seçeneği gölgeleri kapatır.

## Bilmen gerekenler

- Çok oyunculuda odayı kuran kişinin tarayıcısı sunucu görevi görür, botlar da onun bilgisayarında çalışır. O sekmeyi kapatırsa oyun herkes için biter.
- Oyuncular birbirine WebRTC ile doğrudan bağlanır. Bağlantıyı başlatmak için ücretsiz PeerJS sunucusu kullanılır. Şirket güvenlik duvarı WebRTC'yi engelliyorsa bağlanılamayabilir.
- Dosyayı bilgisayarından doğrudan (`file://`) açarsan çalışmaz. Oyunu GitHub Pages adresinden aç.

## Kaynaklar ve lisanslar

Silah modelleri, dokular ve ses kayıtları başka projelerden alınmıştır. `build.html` sayfası bunları kaynağından indirir, SHA-256 ile doğrular, küçültür ve `assets/iw_assets.bin` paketine koyar (kaynak: [JedBorseth/shooter](https://github.com/JedBorseth/shooter), commit `c279f3e`, `godot/assets/`; ayrıntılı liste o projenin `godot/assets/CREDITS.md` dosyasında).

- **Silah modelleri ve dokuları — CC0 (kamu malı):** Stein Games, *Free Classic Weapons Pack* (AK-47, M1911, MP5, M700); 3dmodelscc0, *Free CC0 Guns & Explosives Pack* (M4A1); M870, red dot, ACOG ve bıçak JedBorseth/shooter projesinde modellenmiştir; yüzey taramaları ambientCG (Lennart Demes).
- **Silah sesleri — CC0:** *The Free Firearm Sound Library* (Ben Jaszczak / Still North Media): AK-47, AR-15, Tikka T3, Carl Gustav M45, Benelli Nova ve Charles Daly pompalılar, M1911 ve Walther PPQ kayıtları; JedBorseth/shooter tarafından kesilip hizalanmıştır.
- **Açık alan yankısı (`tail_open`) — CC BY 4.0:** Yakın atış kayıtları OpenAIR kütüphanesinin *Abies Grandis Forest, Wheldrake Wood* dürtü yanıtıyla (S. Feng, F. Stevens, A. Chadwick, R. Cully; Audiolab, University of York, www.openairlib.net) evriştirilmiştir.

