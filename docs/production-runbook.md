# StockFlow – Production Kurulum, Migration ve Yedekleme Runbook

Bu doküman Docker tabanlı production kurulumu içindir. Komutlar proje kökünde
(`docker-compose.prod.yml` dosyasının olduğu dizin) çalıştırılır.

---

## 1. Migration geçmişi

Mevcut migration'lar:

| Migration | İçerik |
| --- | --- |
| `0_init` | Tüm temel tablolar, enum'lar, index'ler ve foreign key'ler (products.image_url ve Supplier dahil) |
| `20261110120000_add_category_image_project_excel_monthly_reports` | `categories.image_url`, proje Excel alanları, `monthly_reports` tablosu |

`backend/prisma/schema.prisma` bu iki migration'ın toplamıyla uyumludur.
Uyum kontrolü (sunucuda, DB ve imaj hazırken):

```bash
docker compose -f docker-compose.prod.yml exec backend \
  npx prisma migrate diff \
  --from-url "$DATABASE_URL" \
  --to-schema-datamodel prisma/schema.prisma \
  --exit-code
```

Çıkış kodu `0` ise şema ile veritabanı aynıdır. `2` ise fark vardır; canlıya
çıkmayın ve farkı inceleyin.

`backend/prisma/migrations_old/` Docker imajına kopyalanmaz ve Prisma
tarafından okunmaz. Geçmiş kaydı olarak repoda kalır.

## 2. `db push` ile oluşturulmuş veritabanına geçiş (baseline)

Veritabanı daha önce `prisma db push` ile oluşturulduysa `_prisma_migrations`
tablosu yoktur. Bu durumda `prisma migrate deploy` ilk migration'ı uygulamaya
çalışır ve "table already exists" hatası verir; backend konteyneri restart
döngüsüne girer.

**Önce yedek alın (bkz. bölüm 5).** Sonra sırayla:

1. Yalnızca veritabanını başlatın:

   ```bash
   docker compose -f docker-compose.prod.yml up -d db
   ```

2. Uygulanmış migration'ları işaretleyin (şema zaten mevcut olduğu için SQL
   çalıştırılmaz, sadece kayıt eklenir):

   ```bash
   docker compose -f docker-compose.prod.yml run --rm --no-deps backend \
     npx prisma migrate resolve --applied 0_init

   docker compose -f docker-compose.prod.yml run --rm --no-deps backend \
     npx prisma migrate resolve --applied 20261110120000_add_category_image_project_excel_monthly_reports
   ```

   İkinci migration'ın alanları (`categories.image_url`, `excel_file_*`,
   `monthly_reports`) veritabanında yoksa bu adımı atlamayın; önce
   `prisma migrate deploy` ile o migration'ı uygulayın, sonra yalnızca
   `0_init` için `resolve` çalıştırın.

3. Durumu doğrulayın:

   ```bash
   docker compose -f docker-compose.prod.yml run --rm --no-deps backend \
     npx prisma migrate status
   ```

   Beklenen: "Database schema is up to date!".

4. Tam yığını başlatın:

   ```bash
   docker compose -f docker-compose.prod.yml up -d
   ```

**Yapılmaması gerekenler:** `prisma migrate reset`, `prisma db push --force-reset`,
`DROP DATABASE`. Bu komutlar veriyi siler ve bu projede otomatikleştirilmemiştir.

## 3. İlk kurulum (temiz veritabanı)

Temiz bir veritabanında yukarıdaki `resolve` adımları **gerekmez**;
`migrate deploy` konteyner başlarken iki migration'ı da uygular.

Admin kullanıcısı için `.env` dosyasında:

```dotenv
SEED_ON_START=true            # sadece ilk açılış
SEED_ADMIN_PASSWORD=<güçlü-şifre>
SEED_DEMO_USERS=false         # production'da demo hesap oluşturma
```

İlk başarılı açılıştan sonra `SEED_ON_START=false` yapıp konteynerleri yeniden
başlatın. Seed tekrar çalışsa bile var olan kullanıcıların şifresini, ürün
stoklarını ve tedarikçi/kategori kayıtlarını değiştirmez.

## 4. Ortam değişkenleri

| Değişken | Zorunlu | Açıklama |
| --- | --- | --- |
| `POSTGRES_PASSWORD` | Evet | Yalnızca harf, rakam, `-`, `_`. `DATABASE_URL` içine gömülür. |
| `JWT_SECRET` | Evet | En az 32 karakter. Eksikse backend başlamaz. |
| `JWT_REFRESH_SECRET` | Evet | En az 32 karakter, `JWT_SECRET`'ten farklı olmalı. |
| `CORS_ORIGIN` | Hayır | Aynı origin (nginx `/api` proxy) için boş bırakın. Farklı alan adı varsa tam URL yazın. |
| `APP_PORT` | Hayır | Varsayılan `80`. Host nginx `nginx.prod.conf` bu porta proxy yapar. |
| `SEED_ON_START` | Hayır | Varsayılan `false`. |
| `SEED_ADMIN_PASSWORD` | Hayır | Yalnızca admin yoksa kullanılır. |
| `SEED_DEMO_USERS` | Hayır | Varsayılan `false`; production'da demo hesap açmaz. |

Anahtar üretimi: `openssl rand -hex 32`.

## 5. PostgreSQL yedekleme

Günlük yedek (konteyner içinden, host'a yazar):

```bash
mkdir -p /var/backups/stockflow
docker compose -f docker-compose.prod.yml exec -T db \
  pg_dump -U postgres -d electromtech_stok -Fc \
  > /var/backups/stockflow/stockflow_$(date +%F_%H%M).dump
```

Günlük otomasyon için `crontab -e`:

```cron
15 2 * * * cd /opt/stockflow && docker compose -f docker-compose.prod.yml exec -T db pg_dump -U postgres -d electromtech_stok -Fc > /var/backups/stockflow/stockflow_$(date +\%F).dump
```

- Yedekleri başka bir sunucuya kopyalayın (`rsync` / `scp`).
- 30 günden eski yedekleri silin.
- Ayda bir geri yükleme testi yapın.

## 6. Geri yükleme

1. Backend'i durdurun (yazma trafiği kapansın):

   ```bash
   docker compose -f docker-compose.prod.yml stop backend frontend
   ```

2. Veritabanını temizleyip yedeği yükleyin:

   ```bash
   docker compose -f docker-compose.prod.yml exec -T db \
     pg_restore -U postgres -d electromtech_stok --clean --if-exists --no-owner \
     < /var/backups/stockflow/stockflow_YYYY-MM-DD.dump
   ```

   `--clean` mevcut nesneleri siler. Bu yüzden yalnızca doğru hedefte çalıştırın.

3. Servisleri başlatın ve migrations durumunu kontrol edin:

   ```bash
   docker compose -f docker-compose.prod.yml up -d
   docker compose -f docker-compose.prod.yml exec backend npx prisma migrate status
   ```

## 7. Sunucu kurulum adımları (özet)

1. `.env.example` → `.env`, tüm zorunlu değerleri doldurun.
2. `docker compose -f docker-compose.prod.yml build`
3. `docker compose -f docker-compose.prod.yml up -d db`
4. (Mevcut veritabanı varsa) bölüm 2'deki `migrate resolve` adımları.
5. `docker compose -f docker-compose.prod.yml up -d`
6. `nginx.prod.conf` dosyasını `/etc/nginx/sites-available/` altına kopyalayın,
   alan adını ve sertifika yollarını düzenleyin, `certbot --nginx` ile TLS açın.
7. `curl -I https://<alan-adı>/` ile arayüzü, `curl -i https://<alan-adı>/api/dashboard/stats`
   ile proxy'yi kontrol edin (kimlik doğrulama olmadan JSON `401` dönmelidir,
   HTML dönmemelidir).
8. İlk girişten sonra `admin` şifresini değiştirin ve `SEED_ON_START=false` yapın.
