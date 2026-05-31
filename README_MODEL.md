# Model Yükleme Kılavuzu — Industrial Counter Pro

Eğittiğiniz YOLO v8/v11 (.pt) modellerini uygulamaya entegre etmek için aşağıdaki adımları izleyin.

## 1. Dosya Hazırlığı
Modellerinizi eğittikten sonra (export etmenize gerek yoktur, direkt `.pt` formatı yeterlidir), dosyaları şu şekilde isimlendirin:

- **Kereste Modeli:** `best_kereste.pt` veya `kereste.pt`
- **Metal Plaka Modeli:** `best_metal.pt` veya `metal.pt`

## 2. Kopyalama
İsimlendirdiğiniz dosyaları projenin şu dizinine kopyalayın:
`backend/models/`

> [!TIP]
> Eğer `models` klasörü yoksa kendiniz oluşturabilirsiniz. Backend her açılışta bu klasörü otomatik tarayacaktır.

## 3. Devreye Alma
Backend sunucusunu (`uvicorn`) yeniden başlattığınızda loglarda şu mesajı görmelisiniz:
`SUCCESS | PRO MODE: kereste modeli yüklendi (best_kereste.pt)`

Bu mesajı gördüğünüzde, uygulama artık demo verileri yerine **sizin eğittiğiniz modelin** sonuçlarını gösterecektir.

## Veri Seti Tavsiyeleri
Eğer daha fazla veriye ihtiyacınız varsa, planımızda paylaştığımız Roboflow linklerini kullanabilirsiniz:
- [Wood Logs Dataset](https://universe.roboflow.com/search?q=wood%20logs)
- [Metal Plate Dataset](https://universe.roboflow.com/search?q=metal%20plate)
