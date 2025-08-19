## Sağlık Sistemi (FastAPI + YOLO)

Bu proje; hasta, doktor ve admin rollerini içeren, randevu yönetimi ve radyolojik görüntü (RTG/MRG) analizi yapan bir web uygulamasıdır. Arka uç FastAPI ile yazılmıştır; şablonlar Jinja2, veritabanı PostgreSQL, oturum yönetimi sunucu tarafı session ile yapılır. Görüntü analizi için Ultralytics YOLO modeli (`best.pt`) kullanılır.

Not: Projeyle ilgili analiz ve tasarım detayları için kök dizinde bulunan `yarı final raporu.pdf` ve `final raporu.pdf` dökümanlarına bakınız.

### Özellikler
- **Roller**: Hasta (`Hasta`), Doktor (`Doktor`), Admin (`Admin`)
- **Kimlik Doğrulama**: Giriş/Kayıt (örnek uygulamada şifreler düz metin tutulur; prod için hash’lenmelidir)
- **Randevu**: Hasta randevu oluşturur; Doktor/Admin onaylar (`Beklemede` → `Onaylandı`)
- **Görüntü Yükleme**: Hasta görüntü yükler, dosyalar `app/uploads/` içinde saklanır
- **YOLO Analizi**: Yüklenen son görüntü üzerinde tahmin yapılır, tespit kutuları ve skor ile yeni bir çıktı görüntüsü oluşturulur
- **Raporlar**: Doktor-hasta ilişkili `RaportModel`; tanı, öneri, tedavi planı, skor ve çıktı görüntüsünü içerir
- **Profil**: Profil görüntüsü yükleme
- **Hasta Listesi**: Doktorun randevularına bağlı hastalarını görmesi
- **Kullanıcı Yönetimi**: Admin kullanıcı/doktor listeleme, silme; silinen kayıtlar `deleted_users` tablosunda loglanır
- **Randevu Aktivasyonu**: Admin/Doktor için randevuları aktifleştirme ekranı

### Mimari ve Başlıca Dosyalar
- `app/main.py`: Tüm FastAPI uygulaması, modeller, yönlendirmeler ve iş akışları
- `app/templates/`: Jinja2 HTML sayfaları (`sayfa1.html`…`sayfa16.html`)
- `app/static/`: Sayfalara ilişkin CSS dosyaları
- `app/uploads/`: Yüklenen ve işlenen görüntüler
- `best.pt`: YOLO model ağırlıkları (kök dizinde)
- `docker-compose.yml`: PostgreSQL servisi (port yönlendirmesi: 5515 → 5432)

### Sistem Gereksinimleri
- Python 3.10+ (öneri: 3.11)
- Docker (PostgreSQL ve Redis için pratik)
- Redis 6+ (güncel kodda analiz senkron yapılır; Celery/Redis yapılandırması hazır fakat aktif kullanılmıyor)
- NVIDIA GPU (opsiyonel, YOLO için önerilir). GPU yoksa CPU PyTorch kurulumu tercih edin.

### Kurulum (Windows)
1) Depoyu indirin ve dizine geçin
```bash
cd C:\Users\KÜBİK\Desktop\health_system\health-system
```

2) PostgreSQL’i başlatın (Docker Compose)
```bash
docker compose up -d
```
Bu komut `myuser/mypasswd/mydatabase` bilgileriyle PostgreSQL’i 5515 portunda başlatır.

3) Redis’i başlatın (Docker ile kolay kurulum)
```bash
docker run -d --name redis -p 6379:6379 redis:7-alpine
```

4) Sanal ortam ve bağımlılıklar
```bash
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
```

PyTorch’u CPU ile kullanmak isterseniz, önce `requirements.txt` içindeki `torch`, `torchvision`, `triton` ve `nvidia-*` satırlarını kaldırıp, resmi yönergelerle CPU uygun sürümü kurun.

### Çalıştırma
- Uygulamayı `app` dizininden başlatın (şablon ve statik yollar buna göre ayarlı)
```bash
cd app
uvicorn main:app --reload
```

Not: `YOLO("../best.pt")` kullanıldığı için uygulamayı `app` klasöründen başlatmak gerekir. Aksi halde model yolu şaşar.

### Veritabanı ve Oturum
- Bağlantı dizesi: `postgresql://myuser:mypasswd@localhost:5515/mydatabase`
- Oturumlar `SessionMiddleware` ile yönetilir; sunucu tarafı session kullanılır.
- SQLAlchemy 2.0 ile `users`, `doctors`, `admins`, `appointments`, `reports`, `deleted_users` tabloları ve `doctor_patient` ilişki tablosu tanımlıdır.

### Önemli Uç Noktalar (Seçki)
- `GET /` ve `POST /`: Giriş
- `GET /register`, `POST /register`: Kayıt (roller: `Hasta`, `Doktor`, `Admin`)
- `GET /getAppointment`, `POST /getAppointment`: Randevu listeleme/oluşturma (Hasta)
- `GET /uploadImg`, `POST /uploadImg`: Görüntü yükleme (Hasta)
- `GET /runAnly`: Son yüklenen görüntüde YOLO analizi yapar, rapor üretir
- `GET /getRaports`: Hastanın raporlarını listeler
- `POST /updateDiagno/{report_id}`: Rapor tanısını güncelleme (Doktor)
- `GET /treatPlan/{user_id}/{report_id}` ve `POST /treatUpdate/{report_id}`: Tedavi planı görüntüleme/güncelleme
- `GET /userManagement`: Kullanıcı ve doktor yönetimi (Admin)
- `POST /{role}/delete/{id}`: Kullanıcı/Doktor silme (log `deleted_users`’a düşer)
- `GET /activateAppList/{type}`, `POST /activateApp/{app_id}`: Randevu aktivasyonu

Tüm sayfaların görsel arayüzü `app/templates` ve stilleri `app/static` altındadır.

### Görüntü Analizi (YOLO)
- Model: `best.pt` (kök dizinde). Kodda `YOLO("../best.pt")` olarak yüklenir
- Son görüntü tahmini `GET /runAnly` ile tetiklenir
- Çıktı: Tespit kutuları ve güven skorları çizilmiş yeni bir görsel (`...P.jpg/jpeg`)
- Skorlar yüzdeye çevrilerek rapora `score` alanı olarak yazılır

### Celery/Redis
Kodda Celery yapılandırması mevcuttur ancak örnek akış senkron çalışır. İleride görüntü analizi gibi maliyetli işler arka plana alınabilir. Redis bağlantısı `redis://localhost:6379` olarak tanımlıdır.

### Güvenlik ve Üretim Notları
- Parolalar düz metin tutuluyor; prod ortamında `bcrypt/argon2` gibi güçlü şifreleme ve JWT/OAuth2 düşünülmelidir
- CSRF ve form doğrulamaları basitleştirilmiştir
- Dosya yükleme kontrolleri asgari düzeydedir; dosya türü/uzunluk kontrolü ekleyin
- Yapılandırmalar (DB URL, secret key) .env üzerinden yönetilmelidir

### Bilinen Kısıtlar
- PDF raporlarda detaylar mevcut; bu README, doğrudan koddaki mevcut akışları özetler
- GPU’suz ortamda YOLO tahmini yavaş olabilir; CPU kurulumu önerilir
- Celery entegrasyonu hazır fakat aktif bir görev tanımı bulunmuyor

### Projeyi Geliştirme
- Kodlar `app/main.py` içinde monolitiktir. Büyüdükçe `routers/`, `schemas/`, `models/`, `services/` gibi modüllere ayrıştırın
- Parola hash’leme, rol bazlı yetkilendirme, form doğrulama ve testler (pytest) ekleyin
- Docker Compose’a Redis servisi eklenebilir

### Lisans
Lisans bilgisi belirtilmemiştir. Kullanım koşulları için proje sahibine danışınız.
