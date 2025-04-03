# Nginx Docker CI/CD Wiki

## 📋 İçindekiler
1. [Genel Bakış](#genel-bakış)
2. [Başlangıç](#başlangıç)
3. [Kurulum](#kurulum)
4. [Kullanım](#kullanım)
5. [API Referansı](#api-referansı)
6. [Monitoring ve Loglama](#monitoring-ve-loglama)
7. [Güvenlik](#güvenlik)
8. [CI/CD Pipeline](#cicd-pipeline)
9. [Sık Sorulan Sorular](#sık-sorulan-sorular)
10. [Katkıda Bulunma](#katkıda-bulunma)

## 🚀 Genel Bakış
Bu proje, Nginx web sunucusunu Docker konteynerleri içinde çalıştıran ve CI/CD pipeline'ları ile otomatik dağıtım yapan modern bir DevOps çözümüdür.

### ✨ Özellikler
- Nginx web sunucusu
- Docker konteynerizasyonu
- CI/CD pipeline entegrasyonu
- Health check ve monitoring
- Güvenlik önlemleri
- Otomatik ölçeklendirme

## 🏁 Başlangıç
### Gereksinimler
- Docker Engine v20.10+
- Docker Compose v2.0+
- Git
- 2GB RAM minimum
- 2 CPU çekirdeği minimum

### Hızlı Başlangıç
```bash
# Projeyi klonlayın
git clone https://github.com/CotNeo/ops.git
cd ops

# Ortam değişkenlerini ayarlayın
cp .env.example .env
nano .env

# Docker imajını oluşturun
docker-compose build

# Uygulamayı başlatın
docker-compose up -d
```

## ⚙️ Kurulum
### Docker Kurulumu
1. Docker Engine kurulumu
2. Docker Compose kurulumu
3. Docker ağ yapılandırması
4. Volume yapılandırması

### Nginx Konfigürasyonu
1. Temel yapılandırma
2. SSL/TLS ayarları
3. Rate limiting
4. Güvenlik başlıkları
5. Loglama ayarları

### CI/CD Pipeline
1. GitHub Actions yapılandırması
2. Otomatik test süreci
3. Docker imaj oluşturma
4. Dağıtım süreci

## 💻 Kullanım
### Temel Komutlar
```bash
# Uygulamayı başlatma
docker-compose up -d

# Uygulamayı durdurma
docker-compose down

# Logları görüntüleme
docker-compose logs -f

# Health check
curl http://localhost:8080/health

# Metrics
curl http://localhost:8080/metrics
```

### Ortam Değişkenleri
| Değişken | Açıklama | Varsayılan |
|----------|----------|------------|
| NGINX_PORT | Nginx port | 8080 |
| NGINX_WORKER_PROCESSES | Worker süreç sayısı | auto |
| LOG_LEVEL | Log seviyesi | info |

## 📡 API Referansı
### Health Check Endpoint
GET /health
Response:
```json
{
    "status": "healthy",
    "uptime": "2h 30m",
    "version": "1.0.0",
    "components": {
        "nginx": "running",
        "database": "connected"
    }
}
```

### Metrics Endpoint
GET /metrics
Response:
nginx_connections_active 10
nginx_http_requests_total 1234


## 📊 Monitoring ve Loglama
### Prometheus Metrikleri
- Bağlantı istatistikleri
- HTTP istek metrikleri
- Performans ölçümleri

### Log Yönetimi
- Log seviyeleri
- Log formatı
- Log rotasyonu

## 🔒 Güvenlik
### Güvenlik Önlemleri
- Rate limiting
- SSL/TLS şifreleme
- Güvenlik başlıkları
- IP bazlı erişim kontrolü

### Best Practices
- Güvenli yapılandırma
- Düzenli güncellemeler
- Güvenlik taramaları

## 🔄 CI/CD Pipeline
### GitHub Actions
1. Kod push
2. Otomatik test
3. Docker build
4. Deployment

### Rollback Mekanizması
- Otomatik rollback
- Manuel rollback
- Versiyon kontrolü

## ❓ Sık Sorulan Sorular
### Genel Sorular
- Minimum sistem gereksinimleri nedir?
- Hangi işletim sistemleri desteklenir?
- Nasıl ölçeklendirilir?

### Sorun Giderme
- Yaygın hatalar ve çözümleri
- Performans sorunları
- Bağlantı sorunları

## 🤝 Katkıda Bulunma
### Katkı Kuralları
1. Fork yapın
2. Feature branch oluşturun
3. Değişikliklerinizi commit edin
4. Pull request açın

### Kod Standartları
- Kod formatı
- Test gereksinimleri
- Dokümantasyon gereksinimleri

## 📞 İletişim
- GitHub Issues: https://github.com/CotNeo/ops/issues
- E-posta: info@cotneo.com
- Website: https://cotneo.com