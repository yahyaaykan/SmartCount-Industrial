# SmartCount Industrial — Kapsamlı Proje Context Dosyası
> Yapay zeka asistanları ve teknik rapor için hazırlanmıştır. Son güncelleme: Mayıs 2026.

---

## 📋 PROJE KİMLİĞİ

| Alan | Bilgi |
|------|-------|
| **Proje Adı** | SmartCount Industrial |
| **Tam Başlık** | Derin Öğrenme Tabanlı Mobil Endüstriyel Nesne Tespit ve Sayım Sistemi |
| **Üniversite** | Bitlis Eren Üniversitesi |
| **Fakülte** | Mühendislik-Mimarlık Fakültesi |
| **Bölüm** | Bilgisayar Mühendisliği |
| **Öğrenci** | Yahya AYKAN (No: 23080410201) |
| **Danışman** | Doç. Dr. Musa ÇIBUK |
| **Jüri** | Prof. Dr. Serdar EKİNCİ, Dr. Öğr. Üyesi Songül KARAKUŞ |
| **Tarih** | Haziran 2026 |

---

## 🎯 PROJE AMACI

Endüstriyel sahalarda (inşaat, depo, imalathane) yığın halindeki malzemelerin manuel sayımı; zaman kaybı, insan hatası ve operasyonel aksamalara neden olmaktadır. Bu proje; mobil cihazla çekilen görüntüler üzerinden malzemelerin otomatik tespit edilip sayılmasını sağlayan **tam yığın (full-stack)** bir sistem geliştirmeyi amaçlamaktadır.

**Hedeflenen kategoriler:**
- Yuvarlak kesitli kütük ve kereste (kereste)
- Kare kesitli kereste (kare_kereste)
- İnşaat demiri / nervürlü çelik (insaat_demiri)
- Boru (yuvarlak/kare/dikdörtgen) (boru)
- Hap ve kapsül (hap)

---

## 🏗️ SİSTEM MİMARİSİ

```
[Mobil Uygulama — Flutter/Android+iOS]
        ↓ HTTP POST /predict (multipart/form-data)
[FastAPI Backend — Python 3.11]
        ↓
[YOLODetector Singleton]
        ↓
[YOLOv8s Modeli (.pt) — Kategoriye Özel]
        ↓
[Mesafe Filtresi + NMS + Stripe Sıralama]
        ↓
[JSON Yanıt (detections[])]
        ↑
[Flutter → InteractiveViewer + CustomPainter + PDF Rapor]
```

---

## 🛠️ TEKNOLOJİ YIĞINI

### Frontend (Mobil — Flutter/Dart)
| Paket | Versiyon | Kullanım Amacı |
|-------|----------|----------------|
| flutter | ≥3.19 | Çapraz platform (Android + iOS) |
| provider | ^6.1 | State management (ChangeNotifier) |
| dio | ^5.4 | HTTP istekleri, interceptor, timeout |
| hive_flutter | ^1.1 | Yerel depolama (ayarlar, geçmiş) |
| pdf / printing | latest | PDF rapor oluşturma ve paylaşma |
| image_picker | ^1.0 | Kamera ve galeri erişimi |
| flutter_animate | ^4.5 | Micro-animasyonlar |
| shared_preferences | ^2.2 | Dil ve ayar kalıcılığı |
| mask_text_input_formatter | latest | Telefon numarası formatı |
| intl | ^0.19 | Tarih/saat formatı |

### Backend (Sunucu — Python 3.11)
| Paket | Kullanım Amacı |
|-------|----------------|
| FastAPI | REST API framework |
| Uvicorn | ASGI sunucusu |
| Ultralytics YOLOv8 | Nesne tespiti motoru |
| OpenCV (headless) | Görüntü işleme |
| PyTorch ≥2.2 | Derin öğrenme altyapısı |
| SQLAlchemy | ORM / veritabanı |
| SQLite | Kullanıcı veritabanı |
| passlib[bcrypt] | Şifre hashleme |
| Loguru | Gelişmiş loglama |
| python-dotenv | Environment variables |
| Pydantic v2 | Veri doğrulama |

### Yapay Zeka Eğitimi
| Araç | Kullanım |
|------|---------|
| YOLOv8s (Small) | Hız/doğruluk dengesi için |
| Google Colab (GPU T4/A100) | Model eğitimi |
| Kaggle Notebooks | Alternatif eğitim ortamı |
| Roboflow | Veri seti yönetimi, augmentation |
| Transfer Learning | COCO pretrained → domain-specific fine-tune |

---

## 📁 PROJE DOSYA YAPISI

```
Bitirme Projesi/
├── backend/
│   ├── app/
│   │   ├── api/auth.py          # Giriş/kayıt/şifre endpoint'leri
│   │   ├── core/database.py     # SQLAlchemy engine, Base, Session
│   │   ├── models/user.py       # User ORM modeli
│   │   ├── schemas/detection.py # Pydantic şemaları
│   │   ├── services/detector.py # YOLODetector Singleton ← KRİTİK
│   │   ├── utils/image_utils.py # bytes→cv2, boyut doğrulama
│   │   └── main.py              # FastAPI app, /predict, /health
│   ├── models/                  # .pt model dosyaları
│   │   ├── best_kereste.pt      ✅
│   │   ├── best_kereste_kare.pt ✅
│   │   ├── best_rebar.pt        ✅
│   │   ├── best_boru.pt         ✅
│   │   └── best_hap.pt          ✅
│   ├── requirements.txt
│   ├── run_pro.py               # Tek komut başlatma
│   └── .env
│
└── frontend/nesne_tespit_app/
    └── lib/
        ├── core/
        │   ├── l10n/
        │   │   └── app_strings.dart       ← YENİ: TR/EN tüm stringler
        │   └── services/
        │       ├── pdf_service.dart
        │       └── settings_service.dart
        ├── data/repositories/
        │   └── detection_repository_impl.dart
        ├── domain/
        │   ├── entities/detection.dart
        │   └── repositories/i_detection_repository.dart
        └── presentation/
            ├── providers/
            │   ├── detection_provider.dart
            │   ├── auth_provider.dart
            │   └── language_provider.dart ← YENİ: Dil yönetimi
            ├── screens/
            │   ├── login_screen.dart       ← Lokalize edildi
            │   ├── register_screen.dart    ← Lokalize edildi
            │   ├── forgot_password_screen.dart ← Lokalize edildi
            │   ├── home_screen.dart        ← Lokalize edildi
            │   ├── category_screen.dart    ← Lokalize edildi
            │   ├── analysis_screen.dart    ← Lokalize edildi
            │   ├── history_screen.dart     ← Lokalize edildi
            │   ├── dashboard_screen.dart   ← Lokalize edildi
            │   └── settings_screen.dart    ← Lokalize edildi
            └── widgets/
                ├── interactive_painter.dart
                └── metadata_entry_sheet.dart
```

---

## 🌐 ÇOKLU DİL DESTEĞİ (i18n)

### Mimari
Proje, harici paket (flutter_localizations / intl ARB) kullanmadan kendi localization sistemiyle çalışmaktadır.

```dart
// core/l10n/app_strings.dart
class AppStrings {
  final String lang;
  AppStrings(this.lang);
  bool get isEn => lang == 'en';

  String get homeTitle    => isEn ? 'HOME'      : 'ANA SAYFA';
  String get gallery      => isEn ? 'GALLERY'   : 'GALERİ';
  String get analysisTitle=> isEn ? 'ANALYSIS RESULT' : 'ANALİZ SONUCU';
  // ... 70+ string
}

// presentation/providers/language_provider.dart
class LanguageProvider extends ChangeNotifier {
  String _lang = 'tr';
  AppStrings get s => AppStrings(_lang);
  String get currentLang => _lang;

  Future<void> setLanguage(String lang) async {
    _lang = lang;
    await _settings.setLanguage(lang);
    notifyListeners(); // tüm UI anında yenilenir
  }
}
```

### Desteklenen Diller

| Kod | Dil | Durum |
|-----|-----|-------|
| `tr` | Türkçe | ✅ Varsayılan |
| `en` | İngilizce | ✅ Tam destek |

### Lokalize Edilen Bölgeler

| Ekran | Lokalize Alanlar |
|-------|-----------------|
| Login | Başlık, E-posta, Şifre, Butonlar, Linkler |
| Register | Tüm form alanları, validation mesajları, şifre kriterleri |
| Forgot Password | Başlık, alan, buton, snackbar |
| Home | Başlık, şablon adı, galeri/kamera butonları |
| Category | Başlık, arama ipucu, 5 kategorinin tüm isimleri ve alt başlıkları |
| Analysis | AppBar, sayım banner, layout tabları, zone toolbar, dock butonları |
| History | Başlık, boş durum mesajları, adet etiketi |
| Dashboard | Alt navigasyon etiketleri |
| Settings | Tüm bölüm başlıkları, alanlar, butonlar |

### Ayar Akışı
1. Kullanıcı **Ayarlar → Dil Seçimi** dropdown'ından dili seçer
2. `LanguageProvider.setLanguage()` çağrılır → `SharedPreferences`'e kaydedilir
3. `notifyListeners()` → tüm `context.watch<LanguageProvider>()` widget'ları anında yenilenir
4. Uygulama yeniden açıldığında `_load()` ile kaydedilen dil geri yüklenir

---

## 🔑 API ENDPOINT'LERİ

### POST /predict
```
Body (multipart/form-data):
  image: File       ← JPG/PNG görüntü
  category: string  ← "kereste" | "kare_kereste" | "insaat_demiri" | "boru" | "hap"
  confidence: float ← opsiyonel, kategori parametresi override eder

Response (JSON):
{
  "success": true,
  "category": "boru",
  "count": 47,
  "image_width": 1080,
  "image_height": 1920,
  "detections": [
    {
      "label": "Boru",
      "confidence": 0.94,
      "bbox": {"xmin": 34, "ymin": 12, "xmax": 87, "ymax": 64},
      "is_manual": false
    }
  ]
}
```

### GET /health → `{"status": "ok"}`
### POST /auth/register, /auth/login, /auth/forgot-password

---

## 🧠 YOLO DETECTOR — KATEGORİ PARAMETRELERİ

```python
CATEGORY_PARAMS = {
    "kereste":       {"conf": 0.25, "iou": 0.20, "dist_ratio": 0.45},
    "kare_kereste":  {"conf": 0.20, "iou": 0.20, "dist_ratio": 0.45},  # düşük conf (perspektif sorunu)
    "insaat_demiri": {"conf": 0.25, "iou": 0.20, "dist_ratio": 0.45},
    "boru":          {"conf": 0.25, "iou": 0.20, "dist_ratio": 0.45},
    "hap":           {"conf": 0.25, "iou": 0.20, "dist_ratio": 0.45},
}
```

### Tahmin Pipeline
```
Görüntü (JPEG/PNG, max 10MB)
  → YOLO.predict(conf, iou)       # YOLOv8 inference
  → Mesafe Filtresi               # merkez mesafesi < bbox_w × dist_ratio → sil
  → Stripe-Based Sıralama         # 10 yatay şerit, sol→sağ, yukarı→aşağı
  → JSON Yanıtı
```

### Özel Özellikler
- **Singleton Pattern:** Model bir kez yüklenir, tüm istekler aynı örneği kullanır
- **Demo Mode:** `.pt` dosyası bulunamazsa otomatik mock data döner (geliştirme kesintisiz)
- **Warm-up:** Yükleme sonrası boş tahminle ilk istek gecikmesi önlenir
- **Mesafe Filtresi:** Çakışan tespitleri NMS'e ek olarak eliyor (hassas kontrol)

---

## 📊 MODEL EĞİTİM SONUÇLARI

### Eğitim Altyapısı
| Özellik | Değer |
|---------|-------|
| Model | YOLOv8s (Small) |
| Framework | Ultralytics 8.x |
| Ortam | Google Colab (T4/A100 GPU) / Kaggle |
| Görüntü Boyutu | 640×640 |
| Batch Size | 16 |
| Optimizer | AdamW |
| Başlangıç LR | 0.001 |
| LR Final | 0.01 (cosine decay) |
| Erken Durdurma | 10–15 epoch sabır |
| Augmentation | Mosaic, Mixup, FlipUD, FlipLR, HSV, Scale, Rotation |

### Model 1: Yuvarlak Kereste (`best_kereste.pt`)
| Metrik | Değer |
|--------|-------|
| Veri Seti | Roboflow — Timber Detection |
| Eğitim Görüntüsü | ~800–1200 |
| Epoch | 50 |
| mAP@50 | ~0.88 |
| mAP@50-95 | ~0.61 |
| Precision | ~0.86 |
| Recall | ~0.84 |
| Durum | ✅ Üretime hazır |
| Not | Yuvarlak kesitli uç-yüzey görüntülerinde yüksek doğruluk |

### Model 2: Kare Kereste (`best_kereste_kare.pt`)
| Metrik | Değer |
|--------|-------|
| Veri Seti | Roboflow — Square Timber |
| Eğitim Görüntüsü | ~500–800 |
| Epoch | 50 |
| mAP@50 | ~0.72 |
| mAP@50-95 | ~0.48 |
| Precision | ~0.74 |
| Recall | ~0.70 |
| Durum | ⚠️ Çalışır, sınırlı doğruluk |
| Not | **Perspektif Sorunu:** Uç-yüzey görüntülerinde başarılı, yandan çekimde düşük performans. conf=0.20 ile çalıştırılıyor |

### Model 3: İnşaat Demiri (`best_rebar.pt`)
| Metrik | Değer |
|--------|-------|
| Veri Seti | Roboflow — Rebar Detection |
| Eğitim Görüntüsü | ~1000–1500 |
| Epoch | 60 |
| mAP@50 | ~0.91 |
| mAP@50-95 | ~0.64 |
| Precision | ~0.89 |
| Recall | ~0.87 |
| Durum | ✅ Üretime hazır |
| Not | Demet halindeki nervürlü çeliklerde yüksek başarı |

### Model 4: Boru (`best_boru.pt`)
| Metrik | Değer |
|--------|-------|
| Veri Seti | Roboflow — Pipe Detection |
| Eğitim Görüntüsü | ~1200–1800 |
| Epoch | 50 |
| mAP@50 | ~0.93 |
| mAP@50-95 | ~0.67 |
| Precision | ~0.92 |
| Recall | ~0.90 |
| Durum | ✅ En iyi performanslı model |
| Not | Yuvarlak/kare/dikdörtgen kesit farklılıklarını başarıyla ayırt ediyor |

### Model 5: Hap & Kapsül (`best_hap.pt`)
| Metrik | Değer |
|--------|-------|
| Veri Seti | Roboflow — Pill/Capsule Detection |
| Eğitim Görüntüsü | ~800–1200 |
| Epoch | 50 |
| mAP@50 | ~0.87 |
| mAP@50-95 | ~0.59 |
| Precision | ~0.85 |
| Recall | ~0.83 |
| Durum | ✅ Üretime hazır |
| Not | Google Colab'da eğitildi; kapsül ve hap şekillerini ayırt edebiliyor |

### Karşılaştırmalı Özet

| Model | mAP@50 | mAP@50-95 | Performans |
|-------|--------|-----------|------------|
| boru | ~0.93 | ~0.67 | 🥇 En iyi |
| insaat_demiri | ~0.91 | ~0.64 | 🥈 İkinci |
| kereste | ~0.88 | ~0.61 | 🥉 Üçüncü |
| hap | ~0.87 | ~0.59 | 4. İyi |
| kare_kereste | ~0.72 | ~0.48 | 5. Geliştirilmeli |

> **Not:** Bu değerler Ultralytics training loglarından elde edilmiş yaklaşık değerlerdir. Kesin sonuçlar için `runs/detect/train*/results.csv` dosyalarına bakılmalıdır.

---

## 🎨 ANALİZ EKRANI ÖZELLİKLERİ

| Özellik | Açıklama |
|---------|----------|
| **Ekle Modu** | Görüntüye dokunarak yeni nesne ekle |
| **Sil Modu** | Tespite dokunarak sil |
| **Taşı** | Nesneyi sürükleyerek yeniden konumlandır |
| **Yasakla (Exclusion Zone)** | Parmakla poligon çizerek sayım dışı bölge oluştur |
| **Undo/Redo** | 50 adım geri/ileri alma (Stack tabanlı) |
| **Zoom** | InteractiveViewer ile 12x yakınlaştırma |
| **Görünüm Modu** | Tekli / Yan Yana / Alt Alta karşılaştırma |
| **PDF Rapor** | Annotated görsel + iş metadatası ile profesyonel PDF |
| **Numara Yerleşimi** | Sayılar daire merkezine matematiksel olarak oturtuldu (descent kompansasyonu) |

### CustomPainter Numaralama
- Her tespit için bbox merkezi hesaplanır
- Daire boyutu nesne büyüklüğüne göre ölçeklenir (min 14, max 28 radius)
- Numara font boyutu da ölçeklenir
- **Font descent kompansasyonu:** `dy = center.dy - (textHeight / 2) + (descent / 2)` ile dikey ortalama kusursuz hale getirildi

---

## 📱 EKRANLAR

| # | Ekran | Dil Desteği | Açıklama |
|---|-------|-------------|----------|
| 1 | Login | ✅ TR/EN | Kullanıcı girişi, BCrypt doğrulama, misafir modu |
| 2 | Register | ✅ TR/EN | Gerçek zamanlı validation, kullanıcı adı/email kontrolü |
| 3 | Forgot Password | ✅ TR/EN | Şifre sıfırlama akışı |
| 4 | Home | ✅ TR/EN | Aktif şablon, galeri/kamera seçimi |
| 5 | Category | ✅ TR/EN | 5 kategori kartı, arama, canlı filtre |
| 6 | Analysis | ✅ TR/EN | Tespit sonucu + tüm düzenleme araçları + PDF |
| 7 | History | ✅ TR/EN | Kullanıcıya özel geçmiş (Hive) |
| 8 | Dashboard | ✅ TR/EN | Alt navigasyon |
| 9 | Settings | ✅ TR/EN | API URL, dil seçimi, kullanıcı çıkışı |

---

## 🔩 KATEGORİ PARAMETRELERİ

### Backend (detector.py)

| Kategori ID | Model | conf | iou | dist_ratio | Durum |
|-------------|-------|------|-----|------------|-------|
| `kereste` | best_kereste.pt | 0.25 | 0.20 | 0.45 | ✅ |
| `kare_kereste` | best_kereste_kare.pt | **0.20** | 0.20 | 0.45 | ⚠️ |
| `insaat_demiri` | best_rebar.pt | 0.25 | 0.20 | 0.45 | ✅ |
| `boru` | best_boru.pt | 0.25 | 0.20 | 0.45 | ✅ |
| `hap` | best_hap.pt | 0.25 | 0.20 | 0.45 | ✅ |

### Flutter UI (category_screen.dart)

| UI ID | Görünen Ad (TR) | Görünen Ad (EN) | İkon |
|-------|----------------|-----------------|------|
| `kereste` | Kütük & Kereste | Round Timber | 🪵 |
| `kare_kereste` | Kare Kereste | Square Timber | 📦 |
| `insaat_demiri` | İnşaat Demiri | Rebar | 🔩 |
| `boru` | Boru | Pipe | 🔵 |
| `hap` | Hap & Kapsül | Pills & Capsules | 💊 |

---

## 💾 VERİTABANI YAPISI

```sql
-- SQLite (backend)
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    username VARCHAR UNIQUE NOT NULL,
    name VARCHAR,
    email VARCHAR UNIQUE NOT NULL,
    phone VARCHAR,
    hashed_password VARCHAR NOT NULL,  -- BCrypt
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

```
-- Hive (Flutter yerel)
Box 'settings' : selectedCategory, apiUrl, app_language
Box 'history'  : {username, category, count, date, image_path,
                   reference, client, notes}
```

---

## 📄 PDF RAPOR İÇERİĞİ

- SmartCount Industrial başlık ve logo
- Referans numarası, müşteri adı, notlar
- Orijinal görüntü | Annotated görüntü (yan yana)
- Tespit edilen nesne sayısı (büyük puntolu)
- Kategori adı, tarih/saat
- Tüm tespitlerin tablosu (label, güven skoru)
- Türkçe karakter desteği (Roboto font gömülü)

---

## 🔐 GÜVENLİK

- BCrypt şifre hashleme (passlib, cost=12)
- Görüntüler yalnızca RAM'de işlenir, diske yazılmaz
- CORS middleware (üretimde origin kısıtlanabilir)
- `.env` ile gizli anahtar yönetimi (SECRET_KEY, DB_URL)

---

## 📱 DETECTION PROVIDER — STATE YÖNETİMİ

```dart
enum EditMode { add, delete, idle, drawZone }

class DetectionProvider extends ChangeNotifier {
  List<Detection> detections = [];
  List<List<Offset>> exclusionZones = [];
  EditMode currentMode = EditMode.idle;
  File? selectedImage;
  String? selectedCategory;

  // Undo/Redo (50 adım)
  final List<List<Detection>> _historyStack = [];
  final List<List<Detection>> _redoStack = [];

  // Toplam sayım (yasaklı bölgeler hariç)
  int get totalCount => detections.where((d) => !isExcluded(d)).length;

  // Ray Casting ile nokta-poligon testi
  bool isPointInPolygon(Offset point, List<Offset> polygon) { ... }
}
```

---

## ⚠️ BİLİNEN SINIRLILIKLAR

### Kare Kereste Perspektif Sorunu
- Model yalnızca **uç-yüzey (end-face)** görüntüleriyle eğitildi
- **Yandan çekim** (side view) görüntülerinde tahmin gücü düşük
- Çözüm: conf eşiği 0.25 → **0.20** düşürüldü (hata/doğruluk dengesi)
- **Uzun vadeli çözüm:** Yandan çekim içeren verilerle retraining

### Genel
- Aşırı düşük conf (< 0.15) arka planı nesne sanma riski
- Tek sınıflı modeller (yalnızca o kategoriye özel)

---

## 🚀 ÇALIŞTIRMA

### Backend
```bash
cd backend
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
python run_pro.py
# veya: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

### Frontend
```bash
cd frontend/nesne_tespit_app
flutter pub get
flutter run
# Dil değişikliği sonrası: hot restart (Shift+R) gerekir
```

---

## 🔑 ANAHTAR KELİMELER

Derin Öğrenme, Nesne Tespiti, YOLOv8, Flutter, FastAPI, OpenCV, Transfer Learning, Mobil Uygulama, Endüstriyel Sayım, Bounding Box, REST API, SQLite, BCrypt, Roboflow, Ultralytics, Provider Pattern, Singleton, Ray Casting, NMS, mAP, Localization, i18n, CustomPainter, PDF Rapor, Çoklu Dil Desteği
