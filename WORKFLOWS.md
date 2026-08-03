# Workflows

This document describes the main business workflows supported by Laragon ERP POS Cloud System.

Bu doküman Laragon ERP POS Cloud System tarafından desteklenen ana iş akışlarını özetler.

---

## 1. POS Sales Flow / POS Satış Akışı

```text
Product & stock data
        |
        v
POS sale
        |
        v
Payment collection
        |
        v
Invoice / receipt / reporting
        |
        v
Stock and finance updates
```

The POS flow connects product selection, stock control, payment collection, customer account movement and reporting.

POS akışı; ürün seçimi, stok kontrolü, ödeme alma, cari hareket ve raporlama süreçlerini birbirine bağlar.

---

## 2. Storefront Order Flow / Online Mağaza Sipariş Akışı

```text
Storefront visitor
        |
        v
Product catalogue / cart
        |
        v
Checkout
        |
        v
PaymentHub or manual payment method
        |
        v
Order record
        |
        v
POS / stock / customer workflow
```

Storefront provides an online sales channel for tenants with themes, product pages, cart, checkout, customer accounts and PWA-oriented behavior.

Storefront; tema, ürün sayfaları, sepet, checkout, müşteri hesabı ve PWA odaklı kullanım ile tenant işletmelere online satış kanalı sağlar.

---

## 3. Marketplace Product Flow / Pazaryeri Ürün Akışı

```text
Marketplace account
        |
        v
Product import
        |
        v
Product pool
        |
        v
Category mapping
        |
        v
Automatic or manual matching
        |
        v
POS product connection
        |
        v
Stock / price sync
```

The marketplace workflow starts with account connection and product import. Products are reviewed, mapped, matched and connected to POS inventory before sync and automation.

Pazaryeri akışı hesap bağlantısı ve ürün çekme ile başlar. Ürünler incelenir, kategori eşleştirmesi yapılır, otomatik veya manuel bağlanır ve POS stok yapısına bağlandıktan sonra senkronizasyon/otomasyon akışına girer.

---

## 4. Marketplace Order Flow / Pazaryeri Sipariş Akışı

```text
Marketplace polling or webhook
        |
        v
Payload normalization
        |
        v
Order ingest
        |
        v
Upsert and status update
        |
        v
POS order / stock / finance impact
        |
        v
Audit log
```

Orders can arrive through scheduled polling or webhook events. The system uses update-friendly processing so later status, cargo and tracking updates can be handled.

Siparişler zamanlanmış çekme veya webhook olaylarıyla gelebilir. Sistem, sonradan gelen durum, kargo ve takip güncellemelerini işleyebilmek için update uyumlu bir akış kullanır.

---

## 5. Buybox & Repricing Flow / Buybox ve Fiyat Rekabet Akışı

```text
Marketplace listings
        |
        v
Competition snapshots
        |
        v
Buybox score and risk evaluation
        |
        v
Cost and guardrail checks
        |
        v
Manual action or safe repricing suggestion
```

BuyboxCore monitors marketplace competition, scores listings, evaluates risk and supports guarded price actions only when product, stock and cost context is ready.

BuyboxCore; pazaryeri rekabetini izler, listingleri skorlar, risk hesaplar ve yalnızca ürün, stok ve maliyet bağlamı hazır olduğunda güvenli fiyat aksiyonlarını destekler.

---

## 6. Payment Flow / Ödeme Akışı

```text
Payment context
        |
        v
PaymentHub session
        |
        v
Selected provider
        |
        v
Hosted checkout / callback / webhook
        |
        v
Payment status
        |
        v
Refund / settlement / audit
```

PaymentHub centralizes payment sessions, provider bindings, payment links, callbacks, webhooks, refunds and operational diagnostics.

PaymentHub; ödeme oturumları, sağlayıcı bağlantıları, ödeme linkleri, callback, webhook, iade ve operasyonel tanılama süreçlerini merkezi hale getirir.

---

## 7. E-Invoice Flow / E-Fatura Akışı

```text
Sale / return / expense action
        |
        v
Invoice request
        |
        v
Outbox record
        |
        v
Queue worker
        |
        v
Provider adapter
        |
        v
External e-invoice service
        |
        v
Status, retry and audit
```

CoreFatura uses an outbox and queue-based model. The UI creates a request, workers process it asynchronously, and retries/recovery are controlled from the same state model.

CoreFatura outbox ve queue tabanlı model kullanır. UI bir istek oluşturur, worker arka planda işler, retry/recover akışları aynı state modeli üzerinden yönetilir.

---

## 8. B2B Dealer Flow / B2B Bayi Akışı

```text
Supplier connection
        |
        v
Dealer approval
        |
        v
Product and account access
        |
        v
Dealer order
        |
        v
ERP synchronization
        |
        v
Status and statement tracking
```

B2BWebticari connects supplier ERP data with dealer portal operations, including product access, dealer permissions, orders and account statements.

B2BWebticari; tedarikçi ERP verisini bayi portal operasyonlarıyla birleştirir. Ürün erişimi, bayi yetkileri, sipariş ve cari ekstre akışlarını destekler.

---

## 9. XML Import Flow / XML Ürün Aktarım Akışı

```text
Supplier XML feed
        |
        v
Profile and mapping
        |
        v
Queued import run
        |
        v
Category / brand / SKU matching
        |
        v
Product update or create
        |
        v
Run logs and tenant isolation
```

XmlImport is designed for tenant-safe supplier feed processing with queue-based jobs, mappings and import logs.

XmlImport; queue tabanlı işler, eşleştirmeler ve import loglarıyla tenant güvenli tedarikçi feed işleme için tasarlanmıştır.

---

## 10. Pre-Accounting Flow / Ön Muhasebe Akışı

```text
Sales, payments and marketplace finance
        |
        v
Receivable / payable tracking
        |
        v
Reminders and promises
        |
        v
Reconciliation
        |
        v
Checks, notes, OCR and documents
        |
        v
Finance closeout and reports
```

PreAccounting brings finance follow-up, reminders, collections, payments, checks/notes, OCR preparation and marketplace finance closeout into the operational layer.

PreAccounting; cari takip, hatırlatıcı, tahsilat, ödeme, çek/senet, OCR hazırlığı ve pazaryeri finans kapanışını operasyon katmanına taşır.

