# 🇹🇷 Türkiye Sentetik Finansal Veri Simülasyonu

Bu Wiki, Türkiye popülasyonunu temsil eden sentetik mikro verilerin nasıl üretildiğini, kullanılan istatistiksel modelleri ve değişkenlerin detaylarını açıklar.

Proje, **MATLAB** kullanılarak geliştirilmiş stokastik bir simülasyon modelidir. Amaç; gelir, kredi skoru, risk algısı ve yatırım tercihleri (Hisse, Altın, Kripto vb.) arasındaki karmaşık ilişkileri modellemektir.

## 📚 Wiki İçeriği

Bu dokümantasyonda aşağıdaki başlıkları bulabilirsiniz:

1.  **[[Simülasyon Mantığı ve Algoritma]]**: Verilerin üretiminde kullanılan matematiksel modeller, olasılık dağılımları ve "Zero-Inflated" yatırım modeli.
2.  **[[Veri Değişkenleri Sözlüğü]]**: Üretilen veri setindeki sütunların (Yaş, Meslek, SEGE, Kredi Notu vb.) anlamları ve kodları.
3.  **[[Doğrulama Grafikleri]]**: Modelin gerçek hayatla tutarlılığını test eden görsel analizlerin açıklamaları.

---

### Hızlı Bakış: Modelin Temel Özellikleri
* **Örneklem:** 81 ilden TÜİK nüfus yoğunluğuna göre ağırlıklandırılmış bireyler.
* **Ekonomi:** SEGE (Sosyo-Ekonomik Gelişmişlik Endeksi) bazlı gelir modellemesi.
* **Davranışsal:** Risk algısı ve finansal okuryazarlık filtreleri.