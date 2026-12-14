# Almacı Pazarı: Meta Reklamları İçin 5 Video Senaryosu (Google Flow / Veo 3.1)

*Hazırlanma: 14 Aralık 2026. Kaynaklar: Shopify satış verisi (son 90 gün), site içeriği (ana sayfa, Hakkımızda, SSS, Kargo, İade), Veo 3.1 dokümantasyonu.*

---

## 1. Araştırma özeti: Neyi öne çıkarmalısın?

### Veriler ne söylüyor? (son 90 gün)
| Metrik | Değer |
|---|---|
| Net satış | 11,3 milyon ₺ |
| Sipariş | 2.955 |
| Ortalama sepet (AOV) | **3.926 ₺** |
| Ücretsiz kargo eşiği | 3.750 ₺ |

**En çok satanlar (net satış):**
1. Domates Salçası: 1,48M ₺ / 1.647 sipariş
2. Biber Salça Tatlı: 1,00M ₺ / 1.247 sipariş
3. Biber Salça Acı: 463K ₺
4. Antep Fıstık Süper Seçme: 363K ₺
5. Dolmalık Patlıcan: 311K ₺
6. Üzüm Sucuk Cevizli: 296K ₺
7. Pul Biber Acı Ev Tipi: 291K ₺
8. Üçü Bir Arada Salça: 271K ₺

**Çıkarım:** Salça, mağazanın giriş kapısı. İlk 3 ürünün toplamı yaklaşık 3M ₺; siparişlerin yarısından fazlasında salça var. Reklamın ana kahramanı salça olmalı. Fıstık, pul biber ve dolmalık ise sepeti büyüten ürünler.

**İkinci çıkarım:** Ortalama sepet (3.926 ₺) ücretsiz kargo eşiğinin (3.750 ₺) hemen üstünde. Bu tesadüf değil; insanlar eşiğe ulaşmak için ürün ekliyor. Videoların CTA'sında "3.750 ₺ üzeri ücretsiz kargo" mesajı mutlaka olmalı.

### Sitedeki güven ve farklılaşma kozları
| Koz | Kaynak | Videoda kullanımı |
|---|---|---|
| **1929'dan beri, 3 nesil** | Hakkımızda | Miras, güven |
| **"Gaziantep'in en eski çarşısında küçük bir dükkan"** | Hakkımızda | Görsel hikâye |
| **Aflatoksin, HMF ve pestisit analizi** | Hakkımızda, SSS | Rasyonel güven |
| **4,61 ★ (626 doğrulanmış yorum)** | Ana sayfa | Sosyal kanıt |
| **"Marketten değil memleketten"** | SSS sayfası | Hazır slogan, çok güçlü |
| **Ertesi gün teslimat (MTN Hızlı Kurye: İst/Ank/İzm/Bursa/Kocaeli)** | Kargo sayfası | İtiraz kırıcı |
| **Lezzetinden memnun kalmazsan iade** | SSS | Risk tersine çevirme |
| **"Özlem bitiyor…"** | SSS | Duygusal kapanış |

**Gerçek müşteri yorumları (reklamda alıntılanabilir):**
- *"Salçaların lezzeti beni çocukluğuma götürdü, çok güzeller. Tekrar tekrar satın alacağım."* (Domates Salçası)
- *"Hakikaten lezzetli ve pırıl pırıl bir salça… Salçaların yanı sıra pul biberler de çok lezzetli."*
- *"Tam kıvamında acılığı var… çok güzel."* (Pul Biber Acı)
- *"Son zamanlarda aldıklarımızın en iyisiydi."* (Antep Fıstık Süper Seçme)

### Hedef kitle (TR)
- **A: Gurbetçi Antepliler:** İstanbul, Ankara, İzmir gibi büyük şehirlerde yaşayan, memleket tadını özleyenler. "Özlem" mesajı.
- **B: Temiz gıda arayan anneler (30-55):** Market ürününe güvenmeyenler. "Analizli, katkısız" mesajı.
- **C: Mutfak meraklıları ve ev yemeği yapanlar:** Kalite ve kıvam arayanlar. "Kaşık testi" mesajı.

---

## 2. ⚠️ Önce şu uyarıları oku

1. **Sağlık iddiası kullanma.** Sitede "kanserojen madde içermeyen" ve çölyak yorumları var. Bunları reklama koyarsan Meta reklamı reddedebilir; Reklam Kurulu açısından da risklidir. Bunun yerine **"Aflatoksin analizli"**, **"Katkısız, koruyucusuz"** gibi doğrulanabilir ifadeler kullan.
2. **Rakip ismi verme.** "Market salçası" genel ifadesi yeterli; marka adı veya ambalajı gösterme.
3. **Veo etiketleri bozar.** AI, kavanozdaki yazıyı yanlış üretir. Ürün etiketi görünen sahneleri ya:
   - (a) gerçek ürün fotoğrafını Ingredients olarak verip etiketi bulanık veya geri planda tutarak çek,
   - (b) ya da videonun **son 2-3 saniyesini gerçek ürün fotoğrafı (packshot)** olarak kurguda ekle. **Önerim b.**
4. **Türkçe yazıyı Veo'ya yazdırma.** Ekran yazılarını kurgu aşamasında ekle.
5. **Gerçeği yansıt.** Senaryo 2'deki üretim sahnesi (güneşte kurutma) gerçek üretiminizle uyuşmalı. Salçayı gerçekten damda veya güneşte kurutmuyorsanız o sahneyi "kazanda pişirme" olarak değiştir. Meta, gerçekçi AI görsellere "AI bilgisi" etiketi ekleyebilir; bu sorun değil, ama yanıltıcı olmamalı.
6. **Mümkünse gerçek görüntü kat.** Dükkânın, ustanın ve kavanozun gerçek fotoğraflarını Ingredients olarak kullan. %100 AI video, %70 AI + %30 gerçek karışımından daha düşük güven verir.

---

## 3. Google Flow ile üretim: Adım adım

### Flow'daki modeller (Aralık 2026 itibarıyla)
Google, **5 Aralık 2026'da Veo 3.1 Fast ve Quality'yi Flow'dan kaldırdı.** Flow'da artık sadece iki video modeli var. Bu durum planla ilgili değil, tüm kullanıcılar için böyle:

| Model | Çözünürlük | Uzunluk | Ne zaman |
|---|---|---|---|
| **Veo 3.1 Lite** | 720p | 8 sn | Promptla tek seferlik sahneler, ses dahil |
| **Omni Flash 1.2** | 720p (ücretli planla 1080p'ye büyütülür) | Plana göre 10-15 sn | **Başlangıç karesi (start frame) seçilebiliyor.** Gerçek ürünün göründüğü tüm sahnelerde bunu kullan |

Veo 3.1 tam kalite (1080p/4K) artık sadece Gemini API veya Vertex AI üzerinden kullanılabiliyor, saniye başına ücretli.

### Flow'daki araçlar
| Araç | Ne işe yarar | Ne zaman kullanılır |
|---|---|---|
| **Text to Video** | Sadece prompt ile klip | Atmosfer ve B-roll |
| **Frames to Video** | İlk (ve son) kareyi verip arasını üretme | Ürün sahneleri, kontrollü geçişler |
| **Ingredients to Video** | En fazla 3 referans görsel (karakter, ürün, mekân) | Karakter ve ürün tutarlılığı |
| **Extend** | Klibi devam ettirme | Uzun tek plan |
| **Scenebuilder** | Klipleri arka arkaya dizme | Kaba kurgu |

- **Klip uzunluğu:** Veo 3.1 Lite'ta 8 saniye. Omni Flash'ta plana göre 10-15 saniye.
- **Format:** Native **9:16** destekleniyor. Reels ve Stories için ana formatın bu.
- **Ses:** Veo 3.1 senkron ses üretir (ortam sesi, efekt, diyalog). Türkçe diyalog kalitesi değişken; önce test et. Güvenli yol: Veo'dan sadece ortam sesi al, seslendirmeyi kendin kaydet.

### İş akışı
1. **Varlıkları hazırla (30 dk):** Kavanoz salça (beyaz fon), pul biber paketi, fıstık kutusu, varsa dükkân ve usta fotoğrafı, logo.
2. **Karakter görselini sabitle:** Flow'da ya da Imagen'de önce bir karakter görseli üret (ör. "60 yaşında Antepli usta"). Bu görseli tüm sahnelerde Ingredient olarak kullan; böylece yüz değişmez.
3. **Ürün sahneleri → Omni Flash 1.2 + başlangıç karesi:** Görseli *Medya → İsteme ekle* ile prompta ekle ve başlangıç karesi olarak seç. Prompt sadece hareketi ve kamerayı tarif etsin; ürünün rengini ve dokusunu yeniden tarif etme, görselden alsın. Veo 3.1 Lite'ta başlangıç karesi seçeneği çıkmıyor.
4. **Ürünsüz atmosfer sahneleri → Veo 3.1 Lite:** Sadece promptla üretilebilir (dam, çarşı, sofra gibi).
5. **x4 üret, baştan sona izle:** Ortasında arka planı ya da etiketi değiştiren varyasyonları ele. Ücretli plandaysan seçtiğini 1080p'ye büyüt.
6. **Kurgu:** Kliplerini editörüne al. Ekran yazısı + altyazı + seslendirme + son 2-3 sn gerçek packshot + CTA kartı.
7. **Export:** 9:16 1080×1920 (Reels/Stories) ve 4:5 1080×1350 (Feed). Toplam süre 15-24 sn.

### Prompt yazım kuralı
Promptları **İngilizce** yaz (Veo İngilizcede daha iyi sonuç veriyor). Sırası:
**[Çekim tipi/kamera] + [Özne] + [Eylem] + [Mekân] + [Işık] + [Stil] + [Ses]**

Her prompt'un sonuna sabit stil bloğunu ekle:
> `Shot on 35mm, warm natural light, shallow depth of field, authentic documentary food style, true-to-life natural colors, vertical 9:16, no text, no logos, no subtitles.`

> **Salça sahneleri için:** "glossy", "saturated", "sauce" kelimelerini kullanma; Veo bunları sulu sos yapıyor. "Clay", "grainy", "burgundy", "earthy", "sun-dried" kelimelerini de kullanma; bu kez çiğ köfteye benziyor. Almacı salçası (%38 brix): *deep vivid tomato red, crimson, smooth and creamy, very dense and compact, soft satin sheen, holds the swirl marks of the spoon; no grains, no crumbs, not brown, not runny.* En garantili yol: Shopify'daki ürün fotoğrafını (kasede, kaşık izli salça) **Frames to Video**'da ilk kare olarak vermek.

---

## 4. Beş senaryo

Her video için ortak kurallar:
- İlk 1,5 saniyede hareket ya da şaşırtıcı bir görüntü olsun.
- Ses kapalı izlenebilmeli; her sahnede ekran yazısı olsun.
- Son kart: **"almacipazari.com.tr · 3.750 ₺ üzeri ücretsiz kargo"** + CTA butonu "Şimdi Alışveriş Yap".

---

### 🎬 SENARYO 1: "Kaşık Testi" (karşılaştırma açısı)
**Ürün:** Domates + Biber Salçası · **Kitle:** C ve B · **Süre:** ~20 sn · **Amaç:** Soğuk kitlede dikkat çekmek, en yüksek CTR beklenen video

| Sn | Görüntü | Ekran yazısı | Seslendirme |
|---|---|---|---|
| 0-3 | Gümüş kaşık kâseden yoğun salçayı alıyor; kaşıktaki salça şeklini koruyor, kâsede kaşık izi kalıyor | "Kaşık izini nasıl tutuyor, bak 👀" | (ses efekti) |
| 3-8 | İki kâse yan yana: solda sulu, açık renkli salça; sağda koyu, parlak, yoğun salça | "Market salçası vs. memleket salçası" | "Salçanın kalitesini kıvamı söyler." |
| 8-16 | Salça tavada tereyağıyla kavruluyor, buhar yükseliyor, ekmek banılıyor | "Katkısız · Koruyucusuz · Yeni Sezon" | "Antep'te yazın, mevsiminde yapılır. İçinde salçadan başka bir şey yok." |
| 16-20 | **Gerçek packshot:** Domates + Biber Salça kavanozları | "4,61 ★ · 626 yorum · Marketten değil, memleketten" | "Almacı Pazarı. 1929'dan beri." |

**Flow promptları:**

*Sahne 1 (Omni Flash 1.2 + başlangıç karesi, 10 sn; ilk 3-4 sn'yi kullan):*
Başlangıç karesi: Shopify'daki `domates-salcasi-2` fotoğrafı (seramik kasede salça, gümüş kaşık, arkada bulanık 1929 kutusu). ✅ Test edildi: Omni ile tutarlı sonuç veriyor (seçilen klip: `552f787b`). Arkadaki "1929" yazısı birkaç saniye sonra bozulabiliyor; kurguda arka planı biraz daha bulanıklaştır ya da hafif kırp. Varyasyonları sonuna kadar izle; salçanın kaşıktan düşüp kaşığın yeniden dolduğu klipleri ele.
```
Slow motion macro, static camera with a very slow push-in. The vintage silver spoon lifts a heaped scoop of the thick tomato paste out of the ceramic bowl and slowly tilts it toward the camera; the dense paste keeps its shape on the spoon, and a deep, clean spoon mark stays in the paste in the bowl. Keep the exact color, texture and lighting of the paste, the bowl, the wooden board and the bright white background from the reference image. The background stays softly blurred. Sound: quiet kitchen ambience. Vertical 9:16, no text, no new logos.
```
Alternatif: Bu 3 saniyelik çekimi telefonla gerçek salçayla kendin çek. Hook'ta gerçek görüntü daha inandırıcı olur.

> ⚠️ Hook "kaşık ters çevrilince düşmüyor" değil, **"kaşık izini tutuyor"**. AI ile gerçek ürünün yapamayacağı bir şeyi göstermek yanıltıcı reklam olur.

*Sahne 2 (karşılaştırma, ~6 sn)*

**Seçenek 1 (önerilen): Gerçek çekim.** Marketten ucuz bir salça al, iki kâseye koy, telefonla yukarıdan çek. Market salçasının markası görünmesin.

**Seçenek 2: Omni Flash 1.2 + başlangıç karesi** (`domates-salcasi-2`). Ürünü yeniden tarif etme; renk ve doku görselden gelsin.
```
Start exactly on the reference image. The camera slowly pulls back and pans slightly to the left, revealing a second, similar white ceramic bowl on the same wooden board, filled with a thin, watery, pale orange tomato paste that lies flat and runny. The silver spoon drags through the watery paste, which flows back and fills the trench right away. Then the spoon drags through the original thick red paste, leaving a deep, clean spoon mark that holds its shape. Keep the exact color, texture and lighting of the original paste, bowl, wooden board and bright blurred background from the reference image. No labels or packaging on the second bowl. Sound: quiet kitchen ambience, soft spoon sounds. Vertical 9:16, no text, no new logos.
```
Tutmazsa: Klibi iki parçaya böl. Önce sadece sulu kâseyi Veo 3.1 Lite ile, aynı beyaz fon ve ahşap altlıkla üret; sonra kurguda iki klibi yan yana (bölünmüş ekran) koy.

**Seçenek 3 (eski, sadece promptla; renk tutmadı, önerilmez):**
```
Top-down shot of two identical white ceramic bowls side by side on a rustic wooden table. Left bowl: thin, watery, pale orange-red paste that spreads flat. Right bowl: thick Turkish tomato paste: deep vivid tomato red, crimson, smooth and creamy, very dense and compact, soft satin sheen, holding the swirl marks of the spoon; no grains, no crumbs, not brown, not runny, piled high. A spoon drags through the right bowl and leaves a deep, clean trench that holds its shape. Neutral, honest lighting. No packaging visible. Shot on 35mm, warm natural light, shallow depth of field, authentic documentary food style, vertical 9:16, no text, no logos, no subtitles.
```

*Sahne 3 (Text to Video, 8 sn):*
```
Close-up of a copper pan on a gas flame. A dense spoonful of smooth, deep red pepper paste with a satin sheen drops into sizzling melted butter and slowly melts, a woman's hand stirs it with a wooden spoon, rich red oil blooms, steam rises in warm backlight. Cut-in feel: a piece of crusty village bread is dipped into the red sauce. Home kitchen in Gaziantep, Turkish tiles in soft focus. Sound: loud sizzle, wooden spoon on copper. Shot on 35mm, warm natural light, shallow depth of field, authentic documentary food style, true-to-life natural colors, vertical 9:16, no text, no logos, no subtitles.
```

---

### 🎬 SENARYO 2: "Güneşin Tadı" (üretim ve süreç açısı)
**Ürün:** Salça (yeni sezon) · **Kitle:** B ve C · **Süre:** ~22 sn · **Amaç:** "Neden pahalı?" itirazını kırmak, değeri göstermek

> ⚠️ Gerçek üretiminize göre uyarla (damda kurutma mı, kazanda pişirme mi?).

| Sn | Görüntü | Ekran yazısı | Seslendirme |
|---|---|---|---|
| 0-3 | Ağustos, Antep: tepsilerde güneşte parıldayan kırmızı salça, drone yavaşça iniyor | "Bu salça 1 yılda bir yapılır." | "Bu salça yılda sadece bir kez yapılır." |
| 3-10 | Kadınlar biber ayıklıyor, biberler kazana dökülüyor | "Mevsiminde hasat · Antep biberi" | "Ağustos güneşinde olgunlaşan biberle…" |
| 10-17 | Ahşap kaşıkla salça tepside karıştırılıyor, güneş ışığı | "Katkısız · Koruyucusuz · Az tuzlu" | "…katkısız, koruyucusuz. Dedelerimizden gördüğümüz usulle." |
| 17-22 | Packshot: Üçü Bir Arada Salça | "Yeni sezon stokta · 3.750 ₺ üzeri ücretsiz kargo" | "Yeni sezon salçalarımız almacipazari.com.tr'de." |

**Flow promptları:**

*Sahne 1 (Text to Video, 8 sn):*
```
Slow descending aerial shot over flat rooftops of an old stone city in southeastern Turkey in late summer. Dozens of large round metal trays filled with bright red pepper and tomato paste glisten under strong golden sun. Heat shimmer, clear blue sky, minarets softly in the distance. Sound: distant city ambience, swallows, a soft breeze. Cinematic, warm, nostalgic. Vertical 9:16, no text, no logos, no subtitles.
```

*Sahne 2 (Ingredients to Video, 8 sn; ingredient: senin üreteceğin "Antepli kadın" karakter görseli):*
```
Medium close-up. A middle-aged Turkish woman with a floral headscarf, sleeves rolled up, sits on a low stool in a sunlit stone courtyard, deftly removing stems from a mountain of fresh red peppers, then tipping a basin of chopped peppers into a huge copper cauldron. Genuine, unposed, documentary. Golden hour light. Sound: peppers rustling, metal basin, women chatting softly in the background. Shot on 35mm, shallow depth of field, true-to-life natural colors, vertical 9:16, no text, no subtitles.
```

*Sahne 3 (Text to Video, 8 sn):*
```
Close-up of a weathered hand slowly spreading and turning thick paste on a large round metal tray with a long wooden paddle, under bright direct sunlight on a rooftop. The paste is deep vivid red, smooth, dense and creamy with a soft satin sheen; the paddle leaves clean swirls that hold their shape. Slow, satisfying movement. Sound: soft scraping of wood on metal, distant birds. Shot on 35mm, warm natural light, shallow depth of field, authentic documentary food style, vertical 9:16, no text, no logos, no subtitles.
```

---

### 🎬 SENARYO 3: "1929" (miras ve marka hikâyesi)
**Ürün:** Marka geneli (salça, baharat, fıstık) · **Kitle:** Geniş, A ağırlıklı · **Süre:** ~24 sn · **Amaç:** Marka güveni; retargeting'de ve soğuk kitlede karma kullanım

| Sn | Görüntü | Ekran yazısı | Seslendirme |
|---|---|---|---|
| 0-3 | Sepya tonlu eski fotoğraf: Antep çarşısında küçük bakkal dükkânı. Kamera yavaşça içine giriyor | "1929. Gaziantep'in en eski çarşısı." | "1929'da Antep'in en eski çarşısında küçük bir dükkân açıldı." |
| 3-10 | Görüntü renklenir: çuvallarda pul biber, sumak, fıstık; yaşlı usta kepçeyle baharat tartıyor | "Cumhuriyet'le yaşıt bir dükkân" | "Neredeyse Cumhuriyet'le yaşıt." |
| 10-18 | Bugüne geçiş: aynı ailenin genç kuşağı paketliyor, kutular kargoya çıkıyor | "3 nesil · Aynı özen" | "Üç nesildir aynı özenle, aynı tartıyla." |
| 18-24 | Packshot: salça + pul biber + fıstık kutusu | "Marketten değil, memleketten. Özlem bitiyor." | "Almacı Pazarı. Antep artık kapınızda." |

**Flow promptları:**

*Sahne 1 (Frames to Video, 8 sn; ilk kare: gerçek eski dükkân fotoğrafı varsa onu kullan, yoksa Imagen'de üret):*
```
Start as a faded sepia 1920s photograph of a tiny traditional spice and grocery shop in an old covered bazaar in Gaziantep, sacks of red pepper flakes and pistachios at the entrance, an old man in a flat cap behind a wooden counter. The camera slowly pushes in and the photograph gradually comes to life: dust in sunbeams, the man begins to move. Sound: old bazaar ambience, distant hammering of coppersmiths. Cinematic, nostalgic. Vertical 9:16, no text, no subtitles.
```

*Sahne 2 (Ingredients to Video, 8 sn; ingredient: "yaşlı usta" karakter görseli):*
```
Warm color footage inside a historic stone-arched spice shop in a Turkish bazaar. An elderly shopkeeper with a white mustache scoops deep red pepper flakes from an open burlap sack with a brass scoop onto an old brass balance scale. Shelves of glass jars, hanging dried peppers and eggplants. Light beams through the doorway, spice dust floating. Sound: scoop scraping, scale clinking, quiet bazaar murmur. Shot on 35mm, shallow depth of field, rich warm tones, vertical 9:16, no text, no logos, no subtitles.
```

*Sahne 3 (Text to Video, 8 sn):*
```
Modern bright packing room with the same warm tones. A young Turkish man and woman carefully pack glass jars of red paste and boxes of pistachios into kraft cardboard boxes with bubble wrap, then seal a box and stack it on a pile ready for courier pickup. Natural, efficient, proud. Sound: tape dispenser, cardboard, light upbeat ambience. Shot on 35mm, warm natural light, shallow depth of field, vertical 9:16, no text, no logos, no subtitles.
```

---

### 🎬 SENARYO 4: "Kargo Geldi" (UGC tarzı özlem ve kutu açılışı)
**Ürün:** Karma sepet (salça + pul biber + dolmalık + üzüm sucuk) · **Kitle:** A (gurbetçi Antepliler; İst/Ank/İzm hedefle) · **Süre:** ~20 sn · **Amaç:** Sepet büyütme (AOV), ücretsiz kargo eşiğine itme

| Sn | Görüntü | Ekran yazısı | Seslendirme / diyalog |
|---|---|---|---|
| 0-3 | İstanbul'da bir apartman kapısı; kadın kargo kutusunu alıyor, heyecanlı | "Antep'ten dün çıktı, bugün kapımda 😍" | Kadın: "Geldi!" |
| 3-10 | Kutuyu açıyor: salça kavanozları, ipe dizili dolmalık biberler, üzüm sucuk. Kavanozu açıp kokluyor, gözlerini kapatıyor | "Kavanozu açınca annemin mutfağı…" | — |
| 10-16 | Akşam: sofrada salçalı yemek, ekmek banılıyor | Yorum alıntısı: "Salçaların lezzeti beni çocukluğuma götürdü." ★★★★★ | — |
| 16-20 | Packshot: karma sepet + kargo bilgisi | "Ertesi gün teslimat* · 3.750 ₺ üzeri ücretsiz kargo · *İst/Ank/İzm/Bursa/Kocaeli" | "Özlem bitiyor. almacipazari.com.tr" |

**Flow promptları:**

*Sahne 1 (Ingredients to Video, 8 sn; ingredient: "35 yaşında kadın" karakter görseli + kraft kargo kutusu görseli):*
```
Handheld smartphone-style footage, UGC aesthetic. A Turkish woman in her mid-30s, casual home clothes, opens her apartment door in Istanbul and receives a kraft cardboard box from a courier, smiling excitedly, she carries it to the kitchen counter. Authentic, slightly imperfect framing, natural daylight. Sound: doorbell, door opening, she says happily in Turkish "Geldi!". Vertical 9:16, no text, no subtitles.
```

*Sahne 2 (Ingredients to Video, 8 sn; ingredient: aynı karakter + gerçek salça kavanozu fotoğrafı):*
```
Handheld close-up, UGC style. The same woman cuts open the box: inside are glass jars of red pepper paste, a string of dried red stuffing peppers, and walnut-stuffed grape molasses sausages. She unscrews a jar, brings it to her nose, closes her eyes and smiles nostalgically. Soft kitchen daylight. Sound: cardboard, jar lid twist, a soft emotional sigh. Vertical 9:16, no text, no subtitles.
```

*Sahne 3 (Text to Video, 6 sn):*
```
Warm evening dinner table in a Turkish home, top-down then tilt. A pot of red lentil soup and a plate of stuffed dried peppers in red sauce, hands tearing bread and dipping it into the red sauce, family laughter off-screen. Cozy tungsten light. Sound: cutlery, gentle laughter. Shot on 35mm, shallow depth of field, vertical 9:16, no text, no logos, no subtitles.
```

---

### 🎬 SENARYO 5: "Pul Biberin Analizi Var mı?" (güven ve itiraz kırma)
**Ürün:** Pul Biber Acı/Tatlı Ev Tipi (+ Antep Fıstığı) · **Kitle:** B (temiz gıda arayanlar) · **Süre:** ~18 sn · **Amaç:** Rasyonel güven; ikinci kategoriye çapraz satış

| Sn | Görüntü | Ekran yazısı | Seslendirme |
|---|---|---|---|
| 0-3 | Mutfakta pul biber kavanozu, kamera hızla yaklaşıyor; kadın sorgulayıcı bakıyor | "Kullandığın pul biberin analizi var mı?" | "Evdeki pul biberin analizini hiç gördün mü?" |
| 3-9 | Laboratuvar: beyaz önlüklü teknisyen pul biber numunesini tüpe koyuyor | "Aflatoksin analizi ✔ Pestisit analizi ✔" | "Biz her parti pul biber ve Antep fıstığını aflatoksin analizinden geçiriyoruz." |
| 9-14 | Güneşte kurumuş kırmızı biberler el değirmeninde öğütülüyor, ipeksi pul biber dökülüyor | "Ev tipi · Yağlı · Antep usulü" | "Ev tipi, Antep usulü, tam kıvamında acı." |
| 14-18 | Packshot: pul biber + analiz belgesi görseli | "Analizler sitede açık · 4,61 ★" | "Analizlerimiz sitemizde. Almacı Pazarı." |

> ⚠️ "Her parti" ifadesini ancak gerçekten her partiye analiz yapıyorsanız kullan. Emin değilsen "analizli ürün" de. Analiz belgesinin **gerçeğini** fotoğrafla göster; AI ile belge üretme.

**Flow promptları:**

*Sahne 1 (Text to Video, 4 sn):*
```
Fast push-in on a glass jar of dark red Turkish pepper flakes on a kitchen counter, then rack focus to a Turkish woman in her 40s behind it, raising one eyebrow skeptically at the camera. Bright modern kitchen. Sound: a quick whoosh. Vertical 9:16, no text, no logos, no subtitles.
```

*Sahne 2 (Text to Video, 6 sn):*
```
Clean, bright food testing laboratory. A technician in a white coat and gloves places a small sample of red pepper flakes into a labeled test tube, then into an analysis machine; a pipette, glassware, soft blue-white light with a warm red accent from the pepper. Trustworthy, precise, documentary. Sound: lab hum, glass clink. Shot on 35mm, shallow depth of field, vertical 9:16, no readable text on labels, no logos, no subtitles.
```

*Sahne 3 (Text to Video, 8 sn):*
```
Macro slow motion. Sun-dried deep red peppers fed into a traditional stone mill; silky, oily, crimson pepper flakes pour out in a slow cascade into a wooden bowl, glistening. Warm golden side light, floating fine pepper dust. Sound: stone grinding, soft pouring. Shot on 35mm, shallow depth of field, rich saturated reds, vertical 9:16, no text, no logos, no subtitles.
```

---

## 5. Meta'da yayınlama ve test planı

**Kampanya yapısı (Satış hedefi, Advantage+ Satış Kampanyası ya da manuel ABO):**
- **Faz 1, kreatif testi (7-10 gün):** 5 videoyu aynı reklam setine koy, Advantage+ kitle, TR geneli. Bütçeyi Meta dağıtsın.
  - Bakılacak metrikler: **Hook rate** (3 sn izlenme ÷ gösterim, hedef >%25), **Hold rate** (ThruPlay ÷ 3 sn izlenme), CTR, **CPA ve ROAS**.
- **Faz 2:** Kazanan 1-2 videonun **hook'unu değiştirip** 3'er varyasyon üret. Flow'da sadece ilk sahneyi yeniden üretmen yeterli; geri kalan kurgu aynı kalır.
- **Retargeting:** Senaryo 3 (1929) ve 5 (analiz), siteyi ziyaret edip almayanlar için güven kapatıcı olarak çok iyi çalışır.
- **Konum:** Senaryo 4'ü ayrıca İstanbul, Ankara, İzmir, Bursa, Kocaeli'ye kısıtlı bir setle de test et; "ertesi gün teslimat" sadece bu şehirlerde geçerli.

**Reklam metni şablonu (primary text):**
> Marketten değil, memleketten. 🌶️
> 1929'dan beri Antep'in en eski çarşısından: katkısız yeni sezon salça, aflatoksin analizli pul biber, taze Antep fıstığı.
> ⭐ 4,61 / 626 yorum
> 🚚 3.750 ₺ üzeri ücretsiz kargo
> 👉 Lezzetinden memnun kalmazsan iade.

**Başlık seçenekleri:** "Yeni Sezon Antep Salçası" · "Marketten Değil, Memleketten" · "1929'dan Beri Antep Lezzetleri"

**Zamanlama notu:** Ramazan 2027 Şubat başında başlıyor. Sitede "Ramazan Özel Ürünlerimiz" koleksiyonu var. Bu 5 videonun kazananını Ocak sonunda Ramazan versiyonuna çevir (iftar sofrası sahnesi + aynı packshot).

---

## 6. Üretim kontrol listesi
- [ ] Gerçek ürün packshot'ları (beyaz fon + ahşap masa), 9:16 ve 4:5
- [ ] Dükkân ve aile fotoğrafları (Senaryo 3 için, varsa)
- [ ] Gerçek analiz belgesi fotoğrafı (Senaryo 5)
- [ ] 3 karakter görseli: usta, Antepli kadın, gurbetçi kadın
- [ ] Her sahne Veo 3.1 Lite ile 2-4 varyasyon; gerekirse Omni Flash 1.2 ile düzeltme ve 1080p büyütme
- [ ] Ekran yazıları + altyazı (sessiz izlemede okunur boyut, güvenli alan: alttan ve üstten %14 boş bırak)
- [ ] Son kart: logo + URL + ücretsiz kargo
- [ ] Senaryo 2 ve 5'teki iddiaları üretim ekibiyle doğrula
