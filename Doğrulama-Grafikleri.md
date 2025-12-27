# 📈 Doğrulama Grafikleri (Validation Plots)

Sentetik veri üretildikten sonra, verinin gerçek dünya beklentileriyle (Economic Intuition) uyuşup uyuşmadığı aşağıdaki grafiklerle test edilmiştir.

### 1. SEGE ve Maaş İlişkisi
![Sehir ve SEGE](https://github.com/Arif-F-Aytkn/turkiye-synthetic-financial-data/raw/main/Sehir%20ve%20SEGE%20Dogrulamasi.png)
* **Amaç:** Gelişmiş şehirlerde maaşların daha yüksek olup olmadığını kontrol etmek.
* **Yorum:** Grafik, SEGE 1 (İstanbul vb.) grubunun medyan maaşının, SEGE 6 (Doğu illeri) grubundan belirgin şekilde yüksek olduğunu göstermektedir.

### 2. Cinsiyet ve Altın (Emtia) Tercihi
![Cinsiyet Etkisi](https://github.com/Arif-F-Aytkn/turkiye-synthetic-financial-data/raw/main/Cinsiyet%20Etkisi%20Dogrulamasi.png)
* **Amaç:** Türkiye'deki "Yastık altı altın" kültürünün cinsiyet dağılımını test etmek.
* **Yorum:** Modelde kadınlara tanımlanan pozitif katsayı nedeniyle, kadınların ortalama altın sahipliği erkeklerden daha yüksek çıkmıştır.

### 3. Eğitim Seviyesi ve Maaş
![Egitim ve Maas](https://github.com/Arif-F-Aytkn/turkiye-synthetic-financial-data/raw/main/Egitim%20Seviyesi%20ve%20Maas%20Etkisi.png)
* **Amaç:** "Eğitim arttıkça gelir artar" hipotezini doğrulamak.
* **Yorum:** İlköğretim mezunları en düşük, Lisansüstü mezunları en yüksek maaş bandında yer almaktadır.

### 4. Deneyim Yılı ve Servet Birikimi (Trend)
![Trend Analizi](https://github.com/Arif-F-Aytkn/turkiye-synthetic-financial-data/raw/main/Deneyim%20Yili%20ve%20Toplam%20Yatirim%20(Trend).png)
* **Amaç:** Çalışma yılı arttıkça birikimin artış trendini görmek.
* **Yorum:** Kırmızı trend çizgisi, deneyim yılı arttıkça toplam servetin (Total Wealth) lineer olarak arttığını doğrulamaktadır.

### 5. Risk Algısı: Altın mı, Hisse mi?
![Risk Algisi](https://github.com/Arif-F-Aytkn/turkiye-synthetic-financial-data/raw/main/Risk%20Algisinin%20Yatirima%20Etkisi%20(Altin%20vs%20Hisse).png)
* **Amaç:** Risk iştahının yatırım aracı tercihini nasıl değiştirdiğini görmek.
* **Yorum:**
    * **Risk 1 (Garantici):** Altın sahipliği yüksek, Hisse senedi sahipliği neredeyse sıfır.
    * **Risk 5 (Risk Seven):** Hisse senedi sahipliği zirve yaparken, Altın tercihi düşmektedir.

### 6. Finansal Okuryazarlık ve Borsa
![Egitim ve Borsa](https://github.com/Arif-F-Aytkn/turkiye-synthetic-financial-data/raw/main/Egitim%20ve%20Finansal%20Okuryazarlik%20(Borsa%20Katilimi).png)
* **Amaç:** Eğitim seviyesi ile borsaya katılım arasındaki ilişkiyi görmek.
* **Yorum:** Eğitim seviyesi arttıkça hisse senedi yatırımcısı olma oranı artmaktadır.

### 7. Mesleklere Göre Portföy Dağılımı
![Meslek Portfoy](https://github.com/Arif-F-Aytkn/turkiye-synthetic-financial-data/raw/main/Mesleklere%20Gore%20Portfoy%20Dagilimi.png)
* **Amaç:** Farklı meslek gruplarının yatırım sepetlerini analiz etmek.
* **Yorum:**
    * *Finansçılar:* Portföylerinde Hisse senedi ağırlığı yüksektir.
    * *Esnaf:* Nakit ve Ticari döngü gereği Emtia/Nakit ağırlıklıdır.
    * *Kuyumcu:* Model gereği Emtia (Altın) ağırlığı çok yüksektir.

### 8. Maaş ve Kredi Notu İlişkisi
![Maas ve Kredi](https://github.com/Arif-F-Aytkn/turkiye-synthetic-financial-data/raw/main/Maas%20ve%20Kredi%20Notu%20Iliskisi.png)
* **Amaç:** Gelir düzeyi ile kredi riski arasındaki korelasyonu görmek.
* **Yorum:** Maaş arttıkça kredi notu genel olarak yükselme eğilimindedir (Pozitif korelasyon).