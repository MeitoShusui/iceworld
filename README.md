# ICE WORLD 1.6

CS 1.6 tarzında, ice_world haritasında oynanan, tarayıcı tabanlı FPS. Tek oyunculu (botlara karşı) ve çok oyunculu modları var. Kurulum gerektirmez, tek bir `index.html` dosyasıdır.

Oyun adresi: https://meitoshusui.github.io/iceworld/

## Modlar

- **Tek oyuncu:** Takımını, takım arkadaşı ve rakip bot sayısını, zorluğu (kolay/orta/zor) seçip botlara karşı raunt maçı oynarsın.
- **Çok oyunculu:** ODA KUR'a bas, davet linkini arkadaşlarına gönder. Oda sahibi isterse oyun içi menüden bot da ekleyebilir.

Her raunt 2 dakika sürer. Bir takımın herkesi ölünce ya da süre bitince raunt biter. Süre bittiğinde daha çok oyuncusu hayatta olan takım kazanır. Ölünce takım arkadaşını izlersin.

## Silahlar

Herkes bıçak ve tabancayla doğar (T: Glock, CT: USP). Her takımın doğma alanında, yerde AK-47, M4A1, AWP, MP5, M3 ve Deagle bulunur. AK-47 ve MP5'te red dot, M4A1 ve M3'te holo nişangah vardır. Sağ tıkla 1x ve 1.5x yakınlaştırılır. Doğma alanları duvarlarla korunur, karşı spawn'dan doğrudan görülmez.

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
| Sağ tık | Nişangah 1x → 1.5x → kapalı / AWP dürbünü / ağır bıçak darbesi |
| R | Şarjör değiştir |
| Tab | Skor tablosu |
| Esc | Menü (davet linki, takım değiştirme, botlar, fare hassasiyeti) |

## Ayarlar

Ana menüdeki AYARLAR bölümünden grafik kalitesi (düşük/orta/yüksek), fare hassasiyeti ve ses seviyesi ayarlanır. Yavaş bilgisayarlarda DÜŞÜK seçeneği gölgeleri kapatır.

## Bilmen gerekenler

- Çok oyunculuda odayı kuran kişinin tarayıcısı sunucu görevi görür, botlar da onun bilgisayarında çalışır. O sekmeyi kapatırsa oyun herkes için biter.
- Oyuncular birbirine WebRTC ile doğrudan bağlanır. Bağlantıyı başlatmak için ücretsiz PeerJS sunucusu kullanılır. Şirket güvenlik duvarı WebRTC'yi engelliyorsa bağlanılamayabilir.
- Dosyayı bilgisayarından doğrudan (`file://`) açarsan çalışmaz. Oyunu GitHub Pages adresinden aç.
