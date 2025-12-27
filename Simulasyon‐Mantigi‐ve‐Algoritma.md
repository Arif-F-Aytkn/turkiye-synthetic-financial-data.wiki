# 🧠 Simülasyon Algoritması

Kod (`Fintech_Sim_9.m`), veriyi 4 ana adımda üretir. Her adım bir önceki adımın çıktılarını kullanır (Zincirleme Bağlılık).

## Adım 1: Coğrafi Dağılım (Şehir ve SEGE)
Simülasyon rastgele şehir atamaz; **TÜİK nüfus ağırlıklarını** kullanır.
* **Şehir Seçimi:** İstanbul'un gelme olasılığı %18.3 iken, Bayburt'un gelme olasılığı %0.1'dir.
* **SEGE Puanı:** Seçilen şehirler, Sanayi ve Teknoloji Bakanlığı'nın verilerine dayanarak 6 farklı gelişmişlik grubuna ayrılır.
    * *Grup 1 (En Gelişmiş):* İstanbul, Ankara, İzmir vb.
    * *Grup 6 (En Az Gelişmiş):* Muş, Hakkari vb.
* *Etkisi:* SEGE puanı, ileriki adımlarda maaş katsayısını ve yatırım yapma ihtimalini doğrudan etkiler.

## Adım 2: Demografik Profilleme
Kişilerin sosyal özellikleri rastgele değil, belirli kurallara (Business Rules) göre atanır.
* **Yaş:** 18-70 arası uniform dağılım.
* **Eğitim:** SEGE 1 ve 2 olan şehirlerde üniversite mezunu olma olasılığı daha yüksektir (Conditional Probability).
* **Meslek Atama:** Kişinin yaşına ve eğitimine göre bir havuzdan seçilir.
    * *Örnek:* Eğitim seviyesi düşükse "Mühendis" olamaz.
    * *Örnek:* 60 yaş üstünün "Emekli" olma ihtimali yüksektir.

## Adım 3: Finansal Motor (Maaş ve Kredi Skoru)

### Maaş Hesaplama Formülü
Maaş, log-normal dağılım kullanılarak şu formülle hesaplanır:

$$Maaş = BazUcret \times MeslekKatsayısı \times EgitimBonusu \times Deneyim \times SEGE$$

* **Meslek Katsayısı:** Örneğin bir Finansçı 3.0x çarpan alırken, Öğrenci 0.3x çarpan alır.
* **Varyasyon:** Herkese aynı maaşı vermemek için `lognrnd(0, 0.1)` ile rassal gürültü eklenir.

### Kredi Notu (0 - 1900)
Kredi notu; maaş, meslek güvenilirliği ve yaş gibi faktörlerin lineer kombinasyonu ile üretilir.
* *Bonuslar:* Memur ve Kuyumculara mesleki güvenilirlik puanı eklenir.

## Adım 4: Yatırım Davranışı (Zero-Inflated Model)
Yatırım araçları (Hisse, Altın, Kripto) iki aşamalı bir "Filtre ve Skor" modelinden geçer. Bu model Türkiye gerçeklerine uygun tasarlanmıştır.

### 1. Katılım Filtresi (Participation Filter)
Kişinin parası olsa bile, o yatırım aracını biliyor mu veya tercih ediyor mu?
* **Hisse Senedi:** Sadece finansal okuryazarlığı yüksek (Eğitimli, Risk Seven, Finansçı) kişiler filtreyi geçer.
* **Kripto:** Gençler ve erkeklerin filtreyi geçme şansı yüksektir. Yaşlılar elenir.
* **Altın (Emtia):** Geleneksel yatırımcı ve kadınların filtre şansı yüksektir.

### 2. İstek Skoru (Appetite Score)
Filtreyi geçenler için, servetlerinin ne kadarını buraya yatıracakları "İstek Skoru" ile belirlenir.
* *Örnek:* Risk algısı yüksekse -> Nakit skoru düşer, Kripto skoru artar.