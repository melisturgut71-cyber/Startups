# 🚀 Startup Profitability Analysis & Prediction

## 📌 Proje Hakkında
Bu proje, 50 farklı Startup (Girişim) şirketinin finansal verilerini analiz ederek, şirketlerin kârlılıklarını (Profit) en çok etkileyen faktörleri belirlemeyi amaçlayan bir Veri Bilimi çalışmasıdır.

Proje kapsamında Ar-Ge (R&D), Yönetim (Administration) ve Pazarlama (Marketing) harcamalarının kâr üzerindeki etkileri incelenmiş ve şirketlerin bulunduğu eyaletlerin (New York, California, Florida) başarı üzerinde bir fark yaratıp yaratmadığı analiz edilmiştir.

## 📂 Veri Seti Özellikleri
Veri seti 50 satır ve 5 sütundan oluşmaktadır:
* **R&D Spend:** Araştırma ve Geliştirme harcamaları ($)
* **Administration:** Yönetim ve idari giderler ($)
* **Marketing Spend:** Pazarlama ve reklam harcamaları ($)
* **State:** Şirketin bulunduğu eyalet (New York, California, Florida)
* **Profit:** Yıllık net kâr ($) - **(Hedef Değişken)**

## 🛠️ Kullanılan Teknolojiler
* **Dil:** Python 3.x
* **Veri İşleme:** Pandas, NumPy
* **Veri Görselleştirme:** Matplotlib, Seaborn

## 📊 Gerçekleştirilen Analizler ve Görselleştirmeler

### 1. Korelasyon Analizi (Isı Haritası)
Hangi harcama kalemi kârı daha çok artırıyor?
> **Bulgu:** Ar-Ge (R&D) harcamaları ile Kâr arasında çok güçlü pozitif bir ilişki tespit edilmiştir.

![Correlation Matrix](korelasyon_matrisi.png) 
*(Buraya kaydettiğin ısı haritası resminin adını yaz)*

### 2. Ar-Ge Harcamaları ve Kâr İlişkisi
Ar-Ge yatırımı arttıkça kâr ne kadar artıyor?
> **Bulgu:** Veriler, Ar-Ge'ye yapılan yatırımın neredeyse doğrusal bir şekilde kârı artırdığını göstermektedir.

![R&D vs Profit](arge_kar_scatter.png)

### 3. Yönetim Giderleri ve Kâr İlişkisi
Yönetim için çok harcamak kâr getirir mi?
> **Bulgu:** Yönetim harcamaları (Administration) ile kâr arasında belirgin bir ilişki bulunamamıştır. Şirketler çok veya az yönetim harcaması yapsa da kâr buna paralel değişmemektedir.

![Admin vs Profit](yonetim_kar_scatter.png)

### 4. Eyaletlere Göre Kâr Karşılaştırması
Hangi eyaletteki startup'lar daha kârlı?
> **Bulgu:** New York ve Florida'daki girişimlerin ortalama kârları birbirine çok yakındır. Eyalet faktörünün kârlılık üzerinde majör bir etkisi olmadığı gözlemlenmiştir.

![Profit by State](eyalet_kar_bar.png)

### 5. Harcama Kalemlerinin Dağılımı (Boxplot)
Şirketler bütçelerini en çok nereye harcıyor?
> **Bulgu:** Pazarlama harcamaları (Marketing Spend) şirketler arasında en büyük değişkenliği (varyans) gösteren kalemdir. Yönetim giderleri ise daha standarttır.

![Expenses Distribution](harcama_dagilimi_boxplot.png)

## 💡 Sonuç
Bu analiz sonucunda, bir Startup şirketinin kârlılığını artırmak için odaklanması gereken en önemli alanın **Ar-Ge (R&D)** olduğu, **Yönetim (Administration)** harcamalarının ise kârlılık üzerinde doğrudan bir etkisi olmadığı sonucuna varılmıştır.

---
*Hazırlayan: Melis Turgut*
