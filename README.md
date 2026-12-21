# Trillion

**Beş soru. Beş durak. En fazla 500 puan.**

Trillion, Türkiye haritasında oynanan günlük bir Türkçe kelime oyunu. Herkes aynı beş soruyla yola çıkar. Bir durakta otobüse binebilir, bir sonrakinde valizinle birlikte gökyüzüne çekilebilirsin. Hangi aracın geleceğini cevabının nadirliği belirler.

**[Trillion’ı oyna](https://trillion-topaz.vercel.app/)** · [UFO yolculuğunu sesli izle · 15 sn](https://github.com/erenpinyall/trillion-showcase/raw/refs/heads/main/media/trillion-ufo.mp4) · [English](#english)

[![Trillion giriş ekranında sarı dolmuş İstanbul sahilinde ilerliyor](media/trillion.gif)](https://trillion-topaz.vercel.app/)

## Beş sorunun arkasında 1,68 milyon eşleşme

Trillion’da tek bir müzik sorusu için **195.231** cevap kayıtlı. Dergilerle ilgili bir başka soruda bu sayı **118.161**. Her gün karşına çıkan beş soru, coğrafyadan mutfağa, spordan teknolojiye uzanan 18 kategoriden seçiliyor.

| Yayındaki içerik | Sayı |
| --- | ---: |
| Günlük oyunun soru havuzu | **429 soru** |
| Soru–cevap eşleşmesi | **1.680.515** |
| Farklı cevap metni | **1.463.260** |
| Ayrıca tanımlanan alternatif ad ve yazım | **3.803** |
| 40 günlük bir dönemde tekrarsız soru | **200** |

Bir cevap üç farklı soruda geçerliyse üç eşleşme sayılır. Farklı metinleri sayarken büyük-küçük harf ve boşluk farklarını birleştirdik. Rakamlar oyunun cevap kataloğunu gösteriyor. Oyuncuların gönderdiği yanıtlar ayrı tutuluyor.

## Hangi araç seni almaya gelecek?

Her geçerli cevap bir durak ilerletir. Cevabın ne kadar nadirse o kadar çok puan kazanırsın. Beş kez otobüse binen de beş kez UFO’ya binen de aynı yere varır. Biri 100 puan toplar, diğeri 500.

| Puan | Nadirlik | Yolculuk |
| ---: | --- | --- |
| 20 | Yaygın | Otobüsle otogardan ayrıl |
| 40 | Az yaygın | Vapurla denize açıl |
| 60 | Nadir | Hızlı trenle şehirleri geç |
| 80 | Süper nadir | F-16 ile havalan |
| 100 | Efsanevi | UFO’nun ışınına yakalan |

Pas geçersen o durakta kalırsın. Otostop çekerken yanından geçen spor arabaya dikkat!

## Her gün yeni bir sefer

- **Yola çık.** Sorular Türkiye saatiyle 00.00’da yenilenir. Aklında cevabın sadece bir kısmı varsa yazmaya başla ve önerilere göz at.
- **Haritayı keşfet.** Şehir simgelerini bul ve karakterinin rotasını takip et. Edirne’den Ankara’ya uzanan Büyük Sefer beş gün sürer.
- **Cevapları karşılaştır.** Beşinci sorunun ardından başka cevapların hangi aracı getireceğini araştır. Her soruda en az bir UFO cevabı var.

## Oyundan bir an

Yüz puana ulaşınca durakta zaman durur. Önce valizin havalanır, sonra sen. [Sesli oyun kaydını aç veya indir](https://github.com/erenpinyall/trillion-showcase/raw/refs/heads/main/media/trillion-ufo.mp4).

## Oyun nasıl çalışıyor?

**Cevap arama.** Bir ismin yalnızca bir bölümünü hatırladığında oyun o sorunun cevapları içinde arama yapar. Türkçe harfleri, alternatif adları ve yan yana iki harfin yer değiştirmesi gibi yazım hatalarını hesaba katar. Tarayıcı, 1,68 milyon eşleşmeyi indirmeden öneri alır.

**Nadirlik.** Her sorunun başlangıç puanları hazırdır. O gün aynı soruya 20 geçerli yanıt geldiğinde cevapların ne sıklıkta verildiği puanlamaya katılır. Daha sonra aynı cevabı yüz kişi de verse kazandığın puan değişmez.

| Teknoloji | Oyundaki görevi |
| --- | --- |
| **JavaScript · Three.js · WebGL** | Piksel görünümlü 3B terminaller, yolcular ve her araca özel kalkış ve varış animasyonları |
| **Canvas 2D · D3.js · TopoJSON** | 81 ilin yer aldığı etkileşimli Türkiye haritası, şehir simgeleri ve 25 etaplık rota |
| **Web Audio API** | Puan yükseldikçe duyulan notalar ve her araca özgü ödül sesleri |
| **Node.js 24 · Vercel Functions** | Günlük soru seçimi, cevap doğrulama, yazım önerileri ve sefer sonu araması |
| **JSON · Vercel Blob · SQLite** | Sunucuda soru başına bir JSON cevap listesi, canlıda özel Blob depolamasında günlük seferler, yerel geliştirmede SQLite |

## English

**Trillion is a daily word game in Turkish.** Travel across Türkiye in five questions. Every valid answer takes you one stop further. A common answer earns a bus ride, while a rare find can summon a UFO. Aim for 500 points, then explore the answers you missed. A new round starts at midnight in Istanbul.

The live catalog spans **429 questions across 18 categories**, with **1,680,515 question–answer pairs** and **1,463,260 distinct answer texts**. A single music question has 195,231 entries. Node.js checks answers on the server, so players can get spelling suggestions without downloading the whole catalog. Three.js brings the terminals to life, and Canvas draws the route across a map of all 81 provinces.

[Play in your browser](https://trillion-topaz.vercel.app/) · [Eren Pinyal — Portfolio](https://erenpinyal.com/#works)
