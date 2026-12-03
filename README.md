# ICE WORLD 1.6

CS 1.6 tarzında, ice_world haritasında oynanan, tarayıcı tabanlı çok oyunculu FPS. Kurulum gerektirmez. Tek bir `index.html` dosyasından oluşur.

## GitHub Pages'e yükleme (5 dakika)

1. GitHub'da yeni bir repo aç (örn. `iceworld`), **Public** olsun.
2. `index.html` dosyasını repoya yükle (**Add file → Upload files**).
3. **Settings → Pages → Build and deployment**: Source olarak **Deploy from a branch** seç, Branch olarak `main` ve `/ (root)` seç, sonra **Save**.
4. 1-2 dakika bekle. Oyunun adresi `https://KULLANICI_ADIN.github.io/iceworld/` olur.

## Nasıl oynanır

1. Biri siteyi açar, adını yazar, takımını seçer ve **ODA KUR**'a basar.
2. Açılan menüdeki **davet linkini kopyala** butonuna basar ve linki arkadaşlarına (Slack, WhatsApp vb. üzerinden) gönderir.
3. Arkadaşların linke tıklar, adını yazar ve **KATIL**'a basar.
4. Her iki takımda en az bir oyuncu olunca raunt sistemi başlar. Bir takımın tüm oyuncuları ölünce raunt biter ve herkes yeniden doğar. Takımlardan biri boşsa ısınma modu çalışır: ölen oyuncu 3 saniye sonra tekrar doğar.

## Silahlar

Herkes bıçak ve tabancayla doğar (T: Glock, CT: USP). Her takımın doğma noktasının önünde, yerde AK-47, M4A1, AWP, MP5, M3 ve Deagle bulunur. AK-47 ve MP5'te red dot, M4A1 ve M3'te holo nişangah vardır; sağ tıkla 1x ve 1.5x yakınlaştırılır. Silahlar her raunt başında yerlerine geri gelir. Ölen oyuncunun silahı yere düşer.

## Kontroller

| Tuş | İşlev |
|---|---|
| WASD | Hareket |
| Boşluk | Zıpla |
| Shift | Sessiz yürü |
| Ctrl / C | Eğil |
| 1 / 2 / 3 | Ana silah / tabanca / bıçak |
| Q | Son silah |
| G | Elindeki silahı yere at |
| E | Yerdeki silahla elindekini değiştir (boş slota otomatik alınır) |
| Sol tık | Ateş / bıçak |
| Sağ tık | Nişangah 1x → 1.5x → kapalı / AWP dürbünü / ağır bıçak darbesi |
| R | Şarjör değiştir |
| Tab | Skor tablosu |
| Esc | Menü (davet linki, takım değiştirme, fare hassasiyeti) |

## Bilmen gerekenler

- Odayı kuran kişinin tarayıcısı sunucu görevi görür. O sekmeyi kapatırsa oyun herkes için biter.
- Oyuncular birbirine WebRTC ile doğrudan bağlanır. Bağlantıyı başlatmak için ücretsiz PeerJS sunucusu kullanılır. Aynı ofis ağındaki oyuncular genelde sorunsuz bağlanır. Bağlanamayan biri olursa şirketin güvenlik duvarı WebRTC'yi engelliyor olabilir.
- Dosyayı bilgisayarından doğrudan (`file://`) açarsan davet linki çalışmaz. Oyunu GitHub Pages adresinden aç.
- İdeal oyuncu sayısı 2-10 kişidir.
