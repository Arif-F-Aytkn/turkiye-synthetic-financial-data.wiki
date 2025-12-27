# 🧠 Simülasyon Mantığı ve Algoritma

Bu proje, Türkiye demografisine ve finansal davranışlarına uygun mikro veriler üretmek için **zincirleme (sequential) bir olasılık modeli** kullanır. Simülasyon 4 ana fazdan oluşur.

## 🔄 Akış Diyagramı

```mermaid
graph TD
    A[Başlangıç] --> B[Adım 1: Coğrafi Dağılım]
    B --> C[Adım 2: Demografik Profilleme]
    C --> D[Adım 3: Finansal Motor]
    D --> E[Adım 4: Portföy Dağılımı]
    E --> F[Sonuç: Veri Seti]

    B -- TÜİK Ağırlıkları --> B1(Şehir ve SEGE Seçimi)
    C -- Kurallar --> C1(Yaş, Eğitim, Meslek Atama)
    D -- Log-Normal --> D1(Maaş Hesaplama)
    D -- Skorlama --> D2(Kredi Notu Üretimi)
    E -- Zero-Inflated --> E1(Yatırım Filtreleri ve Tutarlar)
```

## 1. Faz: Coğrafi Yapı (Weighted Sampling)
Simülasyon, Türkiye'nin 81 ilini rastgele değil, nüfus yoğunluğuna göre seçer.

* **Şehir Seçimi:** `randsample` fonksiyonu ile TÜİK nüfus oranlarına göre atama yapılır. (Örn: İstanbul ~%18, Ardahan ~%0.1).
* **SEGE (Sosyo-Ekonomik Gelişmişlik Endeksi):** Her il, Sanayi Bakanlığı verilerine göre 1 (En Gelişmiş) ile 6 (En Az Gelişmiş) arasında bir kategoriye atanır. Bu puan, ileriki adımlarda maaş katsayısını doğrudan etkiler.

## 2. Faz: Demografik Profilleme
Kişisel özellikler birbirine bağımlı (conditional) olarak üretilir:

* **Eğitim:** SEGE 1 ve 2 olan şehirlerde yaşayanların Üniversite mezunu olma olasılığı daha yüksektir.
* **Meslek Atama:** Yaş ve Eğitim durumuna göre bir havuzdan seçilir.
  > **Örnek Kural:** Eğitim seviyesi 'Lise' ve altı ise 'Doktor' veya 'Mühendis' olamaz; 'Mavi Yaka', 'Esnaf' veya 'Memur' olabilir.
* **Risk Algısı:** 1 (Garantici) ile 5 (Risk Seven) arasında puanlanır. Eğitim seviyesi arttıkça ve yaş azaldıkça risk iştahı artma eğilimindedir.

## 3. Faz: Finansal Motor
Ekonomik değişkenler deterministik ve stokastik süreçlerin birleşimiyle hesaplanır.

### 💰 Maaş Modeli
Maaş dağılımı sağa çarpık (right-skewed) olduğu için **Log-Normal Dağılım** kullanılır.

$$Maaş = BazUcret \times (MeslekKatsayısı \times EğitimBonusu \times SEGE_{Etkisi}) + \epsilon$$

* **Meslek Çarpanları:** Finansçı (3.0x), Mühendis (2.6x), Memur (1.9x), Öğrenci (0.3x).
* **SEGE Etkisi:** Gelişmiş illerde maaşlar %40'a kadar daha yüksektir.

### 💳 Kredi Notu (0 - 1900)
Findeks benzeri bir skor üretilir.

* **Formül:** `Baz Puan + Meslek Bonusu + (Maaş Etkisi) + (Deneyim Yılı) + Hata Payı`
* Memur, Kuyumcu ve Finansçılar mesleki güvenilirlikten dolayı ek puan alırlar.

## 4. Faz: Portföy Tercihleri (Zero-Inflated Model)
Yatırım davranışları "Zero-Inflated" (Sıfır Ağırlıklı) bir modelle simüle edilir. Herkes her yatırımı yapmaz.

### A. Katılım Filtresi (Participation Filter)
Kişinin parası olsa bile, o varlığa yatırım yapıp yapmayacağı olasılıksal bir filtreden geçer:

* **Hisse Senedi:** Sadece Finansal Okuryazarlığı yüksek olanlar (Eğitimli, Risk Seven) geçer.
* **Kripto:** Gençler (<35 yaş) ve Erkeklerin geçme şansı yüksektir.
* **Altın (Emtia):** Kadınlar ve Geleneksel kesim (Düşük SEGE) ağırlıklıdır.
* **Gayrimenkul:** Sadece Toplam Serveti belirli bir eşiği (2 Milyon TL) geçenler bu filtreyi aşabilir.