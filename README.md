<div align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/YOLO-Ultralytics-FF5722?style=for-the-badge&logo=ai" alt="YOLO" />
</div>

<br />
<div align="center">
  <h1 align="center">SmartCount Industrial</h1>
  
  <p align="center">
    <strong>Derin Öğrenme Tabanlı Mobil Endüstriyel Nesne Tespit ve Sayım Sistemi</strong>
    <br />
    <br />
    <a href="#-özellikler">Özellikler</a>
    ·
    <a href="#-kurulum">Kurulum</a>
    ·
    <a href="#-kullanım">Kullanım</a>
  </p>
</div>

<details>
  <summary>İçindekiler</summary>
  <ol>
    <li><a href="#-proje-hakkında">Proje Hakkında</a></li>
    <li><a href="#-teknoloji-yığını">Teknoloji Yığını</a></li>
    <li><a href="#-özellikler">Özellikler</a></li>
    <li><a href="#-kurulum">Kurulum ve Başlangıç</a>
      <ul>
        <li><a href="#1-backend-kurulumu-fastapi">Backend</a></li>
        <li><a href="#2-frontend-kurulumu-flutter">Frontend</a></li>
      </ul>
    </li>
    <li><a href="#-model-entegrasyonu">Model Entegrasyonu</a></li>
    <li><a href="#-api-referansı">API Referansı</a></li>
    <li><a href="#-katkıda-bulunma">Katkıda Bulunma</a></li>
    <li><a href="#-lisans">Lisans</a></li>
    <li><a href="#-iletişim">İletişim</a></li>
  </ol>
</details>

> ⚠️ **Durum Notu (Statü):** Bu projenin kaynak kodları, uygulamanın ticari bir ürün olarak **Google Play ve App Store** üzerinden yayınlanma hazırlıkları nedeniyle, fikri mülkiyetin korunması amacıyla **kapalı kaynak (Private)** olarak tutulmaktadır. Bu repo, projenin sistem mimarisini, analiz yeteneklerini ve genel özelliklerini sergilemek amacıyla *"Vitrin (Showcase)"* olarak yapılandırılmıştır. Demo talepleri ve detaylar için iletişime geçebilirsiniz.

---

## 📖 Proje Hakkında

**SmartCount Industrial**, endüstriyel sahalarda manuel sayım ve kalite kontrol süreçlerini otomatikleştirmek amacıyla geliştirilmiş, **Mobil cihazlardan** (Android/iOS) anlık olarak çekilen görüntüleri arka planda **YOLO (You Only Look Once)** derin öğrenme modelleri ile işleyerek nesne tespiti ve yüksek doğruluklu sayım yapan tam yığın (full-stack) bir sistemdir.

Özellikle inşaat, imalat ve depolama gibi alanlarda, örneğin **kereste, boru veya metal plaka** gibi yığın halindeki üretim parçalarının sayımı saniyeler içinde tamamlanarak iş gücü ve zamandan tasarruf sağlanır.

> *Bitlis Eren Üniversitesi, Bilgisayar Mühendisliği bitirme projesi kapsamında geliştirilmiştir.*

---

## 🛠️ Teknoloji Yığını

| Alan | Teknoloji | Açıklama |
| :--- | :--- | :--- |
| **Mobil (Frontend)** | `Flutter` & `Dart` | Çapraz platform, yüksek performanslı ve akıcı UI/UX. |
| **API (Backend)** | `FastAPI` & `Python` | Asenkron, hızlı, kolay ölçeklenebilir ve sağlam REST API. |
| **Yapay Zeka** | `YOLO (Ultralytics)` | Gerçek zamanlı, yüksek doğruluklu nesne tespiti (.pt modelleri). |
| **Görüntü İşleme** | `OpenCV` | Görsel verilerin işlenmesi ve Bounding Box çizimleri. |
| **HTTP İstekleri** | `Dio` (Flutter) | Interceptor, timeout ve profesyonel hata yönetimi. |

---

## ✨ Özellikler

- 📸 **Canlı Kamera & Galeri Desteği**: İster anlık fotoğraf çekin, isterseniz galeriden seçin.
- 🧠 **Özel Model Yapısı**: Sektöre göre farklılaşan modelleri seçebilme (Kereste, Metal Plaka vb.).
- 🚀 **Anında Sonuç**: Görüntüyü sunucuya gönder, yapay zeka işlesin ve bounding box (sınırlayıcı kutular) çizilmiş sonucu gör.
- 🎯 **Güven Eşiği (Confidence) Ayarı**: Düşük kaliteli tespitleri filtrelemek için güven skorunu kaydırıcı ile ayarlayabilme.
- 🛡️ **Gelişmiş Hata Yönetimi**: Ağa bağlanamama, timeout veya sunucu çökmelerine karşı izole edilmiş mimari.
- 🔒 **Güvenlik**: Yüklenen analiz görüntüleri gizlilik gereği analiz biter bitmez sistemden silinir (In-memory işlem).
- 🔐 **Kullanıcı Doğrulama**: SQL Veritabanı destekli güvenli kullanıcı giriş, kayıt ve şifre sıfırlama işlemleri (BCrypt entegre).

---

## 🚀 Kurulum

Projeyi yerelde çalıştırmak için aşağıdaki adımları sırasıyla uygulayın.

### 1. Backend Kurulumu (FastAPI)

```bash
# Backend dizinine geçin
cd backend

# Sanal ortam oluşturun ve aktif edin
python -m venv .venv

# Windows için
.venv\Scripts\activate      
# macOS/Linux için
# source .venv/bin/activate 

# Gerekli bağımlılıkları yükleyin
pip install -r requirements.txt

# Çevresel değişkenleri hazırlayın
cp .env.example .env

# Sunucuyu başlatın
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```
> **Not:** Sistem varsayılan olarak `localhost:8000` portundan ayağa kalkacaktır. API dokümantasyonunu `http://localhost:8000/docs` (Swagger UI) üzerinden test edebilirsiniz.

### 2. Frontend Kurulumu (Flutter)

```bash
# Frontend dizinine geçin
cd frontend/nesne_tespit_app

# Gerekli Flutter paketlerini çekin
flutter pub get

# Uygulamayı çalıştırın
flutter run
```

> ⚠️ **Önemli:** Fiziksel bir telefon ile test ederken `localhost` çalışmayacaktır. Bilgisayarınızın yerel IP adresini (örn: `192.168.1.55`) bulun ve uygulamanın `lib/core/constants/api_constants.dart` vb. ilgili dosyasındaki `baseUrl` değerini bu IP ile güncelleyin.

---

## 🧠 Model Entegrasyonu

Eğittiğiniz YOLO v8, v10 veya v11 `.pt` (PyTorch) modellerini sisteme dahil etmek çok basittir.

1. **Modelleri İsimlendirin:** Modelinizi `best_kereste.pt` veya `best_metal.pt` şeklinde adlandırın.
2. **Kopyalayın:** Dosyaları `backend/models/` dizinine taşıyın. *(Eğer klasör yoksa oluşturun).*
3. **Yeniden Başlatın:** Backend hizmetini baştan başlattığınızda sistem, modellerinizi klasörden tarayarak otomatik algılayacaktır. Model bulunamazsa sistem **Demo Modunda** (Mock Data) çalışmaya devam eder, bu nedenle geliştirme kesintiye uğramaz.

---

## 📡 API Referansı

Sistem esnek ve basit endpoint'ler üzerinden haberleşir. Detaylar `/docs` altındadır. Özet olarak:

### `POST /predict`
- **Body Değerleri (Multipart/form-data):**

| Parametre | Tip | Zorunlu mu? | Açıklama |
| :--- | :--- | :--- | :--- |
| `image` | `File` | **Evet** | İşlenecek resim dosyası (JPG/PNG). |
| `category` | `string` | **Evet** | Hangi modelin çalışacağını belirler. (Örn: `kereste`) |
| `confidence_threshold`| `float` | Hayır | Varsayılan değer `0.45` |

**Örnek Yanıt (Response):**
```json
{
  "success": true,
  "category": "kereste",
  "count": 15,
  "image_width": 1080,
  "image_height": 1920,
  "detections": [
    {
      "label": "kereste",
      "confidence": 0.89,
      "bbox": { "xmin": 34, "ymin": 12, "xmax": 87, "ymax": 64 }
    }
  ]
}
```

---

## 🤝 Katkıda Bulunma

Projeye katkıda bulunmak isteyenler için kapımız açık! Geliştirmeler için Pull Request (PR) açabilir veya Issue sekmesinden eksikleri bildirebilirsiniz.

1. Bu depoyu (repository) Fork'layın.
2. Yeni bir dal (branch) oluşturun (`git checkout -b feature/YeniOzellik`).
3. Değişikliklerinizi commit'leyin (`git commit -m 'Yeni harika özellik eklendi'`).
4. Dalı (branch) gönderin (`git push origin feature/YeniOzellik`).
5. Bir Pull Request açın.

---

## 📜 Lisans

Bu proje MIT Lisansı altında açık kaynaklıdır. Daha fazla bilgi için `LICENSE` dosyasına bakabilirsiniz.

---

## 📩 İletişim

**Yahya AYKAN**  
- **Proje Linki:** [https://github.com/yahyaaykan/SmartCount-Industrial](https://github.com/yahyaaykan/SmartCount-Industrial) *(Kullanıcı adınızı link ile değiştiriniz)*

---
<p align="center">Made with ❤️ for Industry 4.0</p>
