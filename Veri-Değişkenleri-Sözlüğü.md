# 📋 Veri Değişkenleri Sözlüğü

Bu proje sonucunda üretilen veri seti (`synthetic_data.csv`), aşağıdaki değişkenleri içerir.

## 📍 Kimlik ve Lokasyon
| Değişken Adı | Veri Tipi | Açıklama |
| :--- | :--- | :--- |
| **ID** | Integer | Her birey için benzersiz tanımlayıcı numara. |
| **Sehir** | String | Bireyin ikamet ettiği il (Örn: 'Ankara', 'Bayburt'). |
| **Sege_Puan** | Integer | İlin Sosyo-Ekonomik Gelişmişlik Endeksi. <br> **1:** En Gelişmiş, **6:** En Az Gelişmiş. |

## 👤 Demografik Özellikler
| Değişken Adı | Veri Tipi | Açıklama |
| :--- | :--- | :--- |
| **Yas** | Integer | Bireyin yaşı (18 - 70 arası). |
| **Cinsiyet** | String | Biyolojik cinsiyet ('Kadin', 'Erkek'). |
| **Medeni_Durum**| String | 'Evli' veya 'Bekar'. |
| **Egitim_Durumu**| String | Tamamlanan en son eğitim seviyesi. <br> *(Ilkogretim, Lise, Lisans, LisansUstu)* |
| **Meslek** | String | Bireyin çalıştığı sektör veya statüsü. <br> *(Örn: Muhendis, Memur, Esnaf, MaviYaka, Ogrenci...)* |
| **Deneyim_Yil** | Integer | Çalışma hayatındaki toplam yıl sayısı. |

## 💰 Finansal Göstergeler
| Değişken Adı | Veri Tipi | Açıklama |
| :--- | :--- | :--- |
| **Maas** | Float | Aylık tahmini net gelir (TL). |
| **Kredi_Notu** | Integer | Kredi risk skoru (0 - 1900). <br> *Yüksek puan düşük riski ifade eder.* |
| **Risk_Algisi** | Integer | Finansal risk iştahı (1-5 Skala). <br> **1:** Çok Garantici, **5:** Risk Seven. |
| **Toplam_Servet**| Float | Bireyin tüm varlıklarının (Likit + Gayrimenkul) toplam TL değeri. |

## 📊 Portföy Dağılımı (Varlıklar)
Kişinin toplam servetinin hangi yatırım araçlarında tutulduğunu gösteren tutarlar (TL).

| Değişken | Açıklama | Model Mantığı |
| :--- | :--- | :--- |
| **Hisse** | Borsa İstanbul pay senetleri. | Eğitim seviyesi ve risk algısı yüksek bireylerde bulunur. |
| **Emtia** | Altın, Gümüş, Döviz. | Kadınlarda ve SEGE 4-5-6 bölgelerinde daha yaygındır. |
| **Kripto** | Kripto para varlıkları. | 35 yaş altı ve erkeklerde yoğunlaşır. |
| **Fon** | Yatırım fonları / BES. | Beyaz yaka ve eğitimli kesimde görülür. |
| **GM** | Gayrimenkul (Ev/Arsa). | Sadece yüksek servet birikimine sahip kişilerde bulunur (Servet > 2M TL). |
| **Nakit** | TL Mevduat / Nakit. | Her bireyde belirli bir oranda bulunur (Varsayılan varlık). |