# My Service – Docker, PostgreSQL ve Jenkins

Python ile geliştirilmiş basit bir HTTP servisi ve DevOps uygulamasıdır. Amaç; bir servisin konteyner içinde çalıştırılması, PostgreSQL bağlantısının kontrol edilmesi, Docker imajının Jenkins ile oluşturulup yayımlanması ve izleme araçlarının kurulmasıdır.

## Teknolojiler

- Python 3.12 ve standart HTTP sunucusu
- PostgreSQL 16, psycopg2
- Docker ve Docker Compose
- Jenkins, Docker Hub
- Zabbix 7.0 (ayrı izleme ortamı)

## Proje yapısı

| Dosya / klasör | Görevi |
| --- | --- |
| `app.py` | Başlangıçta PostgreSQL bağlantısını kontrol eder ve HTTP sunucusunu başlatır. |
| `Dockerfile` | Python servisinin konteyner imajını oluşturur. |
| `docker-compose.yml` | Servisi, PostgreSQL veritabanını ve ağ bağlantısını tanımlar. |
| `Jenkinsfile` | İmaj oluşturma, imaj kontrolü, Docker Hub oturumu ve yayımlama adımlarını içerir. |
| `monitoring/zabbix/` | Zabbix izleme ortamı için Compose yapılandırması ve notlar içerir. |

## Çalıştırma

Docker ve Docker Compose kurulu olmalıdır.

```bash
git clone https://github.com/sabawoonrahman942-netizen/my-service.git
cd my-service
docker compose up -d --build
docker compose logs -f app
```

Servis konteyner içinde 9090 portunda çalışır; Compose üzerinden [http://localhost:9091](http://localhost:9091) adresinden erişilir. Başarılı veritabanı bağlantısının bilgisi uygulama logunda görünür.

```bash
curl http://localhost:9091/
docker compose down
```

## CI/CD ve izleme

Jenkins pipeline'ı Docker imajını oluşturur, mevcut imajı kontrol eder ve Docker Hub'a gönderir. Jenkins'te Docker erişimi ve uygun registry kimlik bilgileri tanımlanmalıdır. Pipeline tek başına canlı ortama dağıtım yapmaz.

Zabbix için ayrı bir örnek yapılandırma `monitoring/zabbix` dizinindedir. İzleme ortamı ayrıca başlatılabilir:

```bash
cd monitoring/zabbix
docker compose up -d
```

Web arayüzü 8082 portundan açılır. Servis izleme hedefi ve ağ bağlantısı güncel ortama göre ayrıca yapılandırılmalıdır. Mevcut Zabbix notlarındaki Todo API örnek hedefi bu servisin otomatik olarak izlendiği anlamına gelmez.

## Sınırlar ve güvenlik

Bu eğitim amaçlı bir DevOps demosudur. Servis başlangıçta veritabanı bağlantısını kontrol eder; kalıcı bir API veri modeli veya otomatik sağlık denetimi içermez. Compose içindeki örnek veritabanı kimlik bilgileri gerçek ortamda değiştirilmelidir. HTTP sunucusu ve Zabbix yapılandırması doğrudan internete açılmamalıdır.
