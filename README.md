# Zaman Serisi Analizi ile Kentsel Hava Kirliliği (Benzen) Tahmini

Bu proje, Ostim Teknik Üniversitesi Derin Öğrenme dersi kapsamında geliştirilmiştir.

Halk sağlığını doğrudan tehdit eden ve kanserojen etkisi bilinen hava kirliliği parametrelerinden biri olan Benzen (C6H6) konsantrasyonunu, derin öğrenme yöntemleri kullanarak tahmin etmeyi amaçlamaktadır.

## 👤 Hazırlayan
* **Dilay Göl**

---

## 📊 Veri Seti ve Ön İşleme
Çalışmada, İtalya'daki bir şehrin Mart 2004 - Nisan 2005 tarihleri arasındaki saatlik hava kalitesi ölçümlerini içeren veri seti kullanılmıştır. 
* **Veri Seti Linki:** [Kaggle - Air Quality Data Set](https://www.kaggle.com/datasets/fedesoriano/air-quality-data-set)
* **Hedef Değişken:** Kanserojen etkisi olan `C6H6(GT)` (Benzen) konsantrasyonu tahmin edilecek hedef olarak belirlenmiştir.
* **Eksik ve Hatalı Veri Temizliği:** Sensör arızalarından kaynaklanan hatalı ölçümleri temsil eden `-200` değerleri `NaN` (boş veri) olarak işaretlenmiş ve veri setindeki boşluklar **lineer enterpolasyon** yöntemi ile doldurulmuştur.
* **Normalizasyon:** Derin öğrenme modelinin verimli çalışabilmesi için tüm hedef kirlilik verileri `MinMaxScaler` yardımıyla 0-1 aralığına ölçeklenmiştir.

---

## ⚙️ Modelleme ve Yöntem
Bu çalışma temel olarak bir zaman serisi regresyon problemidir. Geliştirilen model, geçmiş 24 saatlik (`look_back=24`) sensör verilerini kullanarak bir saat sonraki (t+1) Benzen miktarını tahmin etmektedir.
    
Hava kalitesi verilerindeki karmaşık döngüleri ve ani kirlilik artışlarını doğru modelleyebilmek için iki farklı derin öğrenme algoritması kullanılmış ve karşılaştırılmıştır:
* **Simple RNN (Tekrarlayan Sinir Ağları):** 50 nöronlu (hidden size) bir yapı oluşturulmuştur.
* **LSTM (Uzun Kısa Vadeli Hafıza):** RNN'in unutma sorununu çözmek ve geçmiş bilgileri daha iyi taşıyabilmek adına 50 nöronlu bir LSTM mimarisi kurulmuştur.
    
Modellerin eğitiminde verinin %80'i eğitim (train), geri kalan %20'si ise test için ayrılmıştır. Modeller 20 epoch (devir) ve 32 batch size boyutunda eğitilmiştir.

---

## 📈 Sonuçlar ve Performans
Modellerin test verisi üzerindeki performansı Ortalama Kare Hata (MSE), Kök Ortalama Kare Hata (RMSE) ve Belirleyicilik (R²) metrikleriyle değerlendirilmiştir:

| Algoritma | MSE | RMSE | R² Skoru |
| :--- | :--- | :--- | :--- |
| **RNN** | 9.26 | 3.04 | 0.78 |
| **LSTM** | 8.25 | 2.87 | 0.80 |

* **Bulgular:** Eğitim sonuçlarına göre LSTM modeli (RMSE: 2.87, R²: 0.80), RNN modeline kıyasla daha yüksek başarı göstermiş ve veriyi daha iyi açıklamıştır. 
* Gerçek kirlilik grafikleriyle tahminler karşılaştırıldığında, LSTM mimarisi özellikle ani kirlilik artışlarını (tepe noktalarını) yakalamada RNN modelinden çok daha üstün bir performans sergilemiştir.
* **Kullanım Alanı:** Geliştirilen model, tehlikeli gaz seviyelerinin önceden tespit edilerek riskli saatlerde hassas gruplara erken uyarı gönderilmesi ve sanal sensör teknolojileri için uygulanabilir bir çözüm sunmaktadır.

---

## 🛠️ Kullanılan Teknolojiler
Proje aşağıda belirtilen teknolojiler ve kütüphaneler ile geliştirilmiştir:
* **Veri İşleme:** `pandas`, `numpy`
* **Makine Öğrenmesi & Metrik Hesaplama:** `scikit-learn`
* **Derin Öğrenme Modelleri:** `tensorflow.keras` (`Sequential`, `Dense`, `SimpleRNN`, `LSTM`)
* **Veri Görselleştirme:** `matplotlib`, `seaborn`