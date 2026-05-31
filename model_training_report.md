# YOLOv8 Model Eğitim Raporu — Kereste Sayım Sistemi

Bu rapor, Industrial Object Counter (SmartCount) bitirme projesi kapsamında eğitilen nesne tespit modelinin deneysel sürecini, karşılaşılan teknik zorlukları ve nihai performans metriklerini özetlemektedir.

## 1. Deney Özeti
- **Model Mimarisi:** YOLOv8s (Small)
- **Eğitim Platformu:** Kaggle Cloud Computing
- **Donanım:** NVIDIA Tesla T4 GPU (15GB VRAM)
- **Yazılım:** Ultralytics Framework v8.4.38, Python 3.12, PyTorch 2.1
- **Toplam Veri Seti:** 16,700 Görüntü / ~211,000+ Etiketlenmiş Nesne

## 2. Eğitim Metodolojisi ve Süreç Yönetimi
Eğitim süreci, bulut bilişim altyapısının verimli kullanımı ve karşılaşılan teknik kısıtlamaların aşılması amacıyla iki aşamada gerçekleştirilmiştir.

### 2.1. Birinci Aşama (Deneysel - Başarısız Deneyim)
İlk eğitim oturumu "Interactive Mode" (Etkileşimli Mod) üzerinden başlatılmıştır. 
- **Süre:** ~6.1 Saat (66 Epoch)
- **Sonuç:** Eğitim başarıyla tamamlanmış ve %98 Precision değerine ulaşılmıştır.
- **Karşılaşılan Sorun:** Kaggle interaktif oturumlarındaki "Session Timeout" (Oturum Zaman Aşımı) ve "Ephemeral Storage" (Geçici Depolama) kısıtlamaları nedeniyle, eğitilen model dosyası (`best.pt`) kalıcı diske kopyalanamadan oturum sonlanmış ve veriler silinmiştir. 

### 2.2. İkinci Aşama (Üretim Akışı - Başarılı Uygulama)
İlk aşamadan elde edilen tecrübeler ışığında süreç optimize edilmiştir:
- **Yöntem:** "Save & Run All" (Commit) modu kullanılarak eğitim arka plan sunucularına taşınmıştır. Bu sayede oturum kopması riski tamamen ortadan kaldırılmıştır.
- **Optimizasyon:** İlk aşamada en iyi performansın 46. epoch'ta alındığı tespit edildiğinden, gereksiz işlem yükünü önlemek adına toplam epoch sayısı 100'den 50'ye düşürülmüştür.
- **Süre:** 4.5 Saat
- **Sonuç:** Model başarıyla eğitilmiş, kalıcı bulut depolamasına kaydedilmiş ve başarıyla backend sistemine entegre edilmiştir.

## 3. Performans Metrikleri (Nihai Model)
Aşağıdaki metrikler, kereste tespiti için özelleştirilmiş modelin doğruluğunu temsil etmektedir:

| Metrik | Değer | Açıklama |
| :--- | :--- | :--- |
| **Precision (Keskinlik)** | **0.980** | Modelin yaptığı her 100 tespitten 98'i doğrudur. |
| **Recall (Duyarlılık)** | **0.931** | Görüntüdeki kerestelerin %93.1'i başarıyla yakalanmıştır. |
| **mAP50** | **0.952** | IoU eşiği 0.50 için ortalama hassasiyet skoru. |
| **mAP50-95** | **0.665** | Genişletilmiş hassasiyet ortalaması. |

## 4. Çıkarım (Inference) Hızı
Tesla T4 GPU üzerinde elde edilen hız değerleri, sistemin gerçek zamanlı çalışmaya uygunluğunu kanıtlamaktadır:
- **İşlem Süresi:** ~6.7 ms (Görüntü başına)
- **Kapasite:** 150 FPS (Frame Per Second) teorik işlem kapasitesi.

## 5. Değerlendirme ve Sonuç
Eğitilen YOLOv8s modeli, endüstriyel ortamlardaki yüksek yoğunluklu kereste yığınlarını saymak için gerekli olan yüksek doğruluk ve düşük gecikme süresi kriterlerini tam olarak karşılamaktadır. Karşılaşılan altyapısal zorluklar, "Background Committing" ve "Model Checkpointing" stratejileri ile aşılmış; nihai ürün üretim ortamına hazır hale getirilmiştir.

---
*Bu rapor, Bitirme Projesi teknik dökümantasyonu için hazırlanmıştır.*
