# Security

This repository is a public documentation and product showcase repository.

Bu repo public dokümantasyon ve ürün tanıtımı reposudur.

---

## Public Repository Policy

The repository must not include:

- Production source code
- Customer data
- API keys
- Access tokens
- Payment provider credentials
- E-invoice provider credentials
- Marketplace credentials
- Private endpoints
- Database dumps
- Server credentials
- `.env` files
- Internal commercial secrets

Bu repo şunları içermemelidir:

- Canlı kaynak kod
- Müşteri verisi
- API anahtarları
- Access token bilgileri
- Ödeme sağlayıcı credential bilgileri
- E-fatura sağlayıcı credential bilgileri
- Pazaryeri credential bilgileri
- Özel endpoint adresleri
- Veritabanı yedekleri
- Sunucu giriş bilgileri
- `.env` dosyaları
- Dahili ticari sırlar

---

## Security Principles

- Keep tenant data isolated.
- Keep credentials encrypted or environment-based in production systems.
- Use queues for long-running external integrations.
- Use audit logs for integration-critical actions.
- Use idempotency for payment, invoice and order workflows.
- Use provider/adapter boundaries for external services.
- Never expose raw customer, invoice, payment or marketplace payloads publicly.

## Güvenlik Prensipleri

- Tenant verisini izole tut.
- Credential bilgilerini canlı sistemde şifreli veya environment tabanlı yönet.
- Uzun süren dış entegrasyonları queue üzerinden çalıştır.
- Kritik entegrasyon aksiyonları için audit log kullan.
- Ödeme, fatura ve sipariş akışlarında idempotency kullan.
- Dış servislerde provider/adapter sınırları kullan.
- Ham müşteri, fatura, ödeme veya pazaryeri payload verilerini public olarak paylaşma.

---

## Integration Safety

Payment, invoice and marketplace integrations should be designed with:

- Webhook verification
- Retry and recovery behavior
- Duplicate event protection
- Status reconciliation
- Failure visibility
- Operational logs
- Manual review paths

Ödeme, fatura ve pazaryeri entegrasyonları şu yapılarla tasarlanmalıdır:

- Webhook doğrulama
- Retry ve recover davranışı
- Mükerrer olay koruması
- Durum mutabakatı
- Hata görünürlüğü
- Operasyon logları
- Manuel inceleme yolları

---

## Disclosure

For security-related questions, contact:

Website: [https://laragon.com.tr](https://laragon.com.tr)  
Email: [entegrame@gmail.com](mailto:entegrame@gmail.com)

