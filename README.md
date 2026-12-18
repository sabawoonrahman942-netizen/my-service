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
cp .env.example .env
# .env dosyasını açın ve POSTGRES_PASSWORD alanına kendi güçlü parolanızı yazın.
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
cp .env.example .env
# .env dosyasında ZABBIX_DB_PASSWORD değerini belirleyin.
docker compose up -d
```

Web arayüzü 8082 portundan açılır. Servis izleme hedefi ve ağ bağlantısı güncel ortama göre ayrıca yapılandırılmalıdır. Mevcut Zabbix notlarındaki Todo API örnek hedefi bu servisin otomatik olarak izlendiği anlamına gelmez.

## Sınırlar ve güvenlik

Bu eğitim amaçlı bir DevOps demosudur. Servis başlangıçta veritabanı bağlantısını kontrol eder; kalıcı bir API veri modeli veya otomatik sağlık denetimi içermez. Parola yalnızca yerel .env dosyasından veya ortam değişkeninden okunur; boş parola ile Compose çalışmaz. .env dosyaları ve yerel gizli dosyalar Git'e eklenmemelidir. Mevcut bir PostgreSQL volume'u kullanıyorsanız ortam değişkenini değiştirmek veritabanındaki mevcut parolayı otomatik değiştirmez; önce mevcut veritabanını yedekleyin ve parolayı uygun şekilde güncelleyin. Volume silmeyin. HTTP sunucusu ve Zabbix yapılandırması doğrudan internete açılmamalıdır.
