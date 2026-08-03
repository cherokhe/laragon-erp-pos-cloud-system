# Laragon ERP POS Cloud System

![Laravel](https://img.shields.io/badge/Laravel-9.x-F55247?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-005C84?style=for-the-badge&logo=mysql&logoColor=white)
![SaaS](https://img.shields.io/badge/SaaS-Multi--Tenant-2563EB?style=for-the-badge)
![ERP](https://img.shields.io/badge/ERP-Business%20Platform-059669?style=for-the-badge)
![POS](https://img.shields.io/badge/POS-Cloud%20System-111827?style=for-the-badge)

**Laragon ERP POS Cloud System** is a modular cloud-based business management platform built around ERP, POS, inventory, sales, payments, e-commerce, marketplace integrations, invoicing and operational finance workflows.

**Laragon ERP POS Cloud System**, işletmelerin satış, stok, cari, ödeme, online mağaza, pazaryeri, e-fatura, B2B ve ön muhasebe süreçlerini tek merkezden yönetebilmesi için geliştirilen modüler bir bulut iş yönetimi platformudur.

Website: [https://laragon.com.tr](https://laragon.com.tr)

---

## Developer / Geliştirici

**Coşkun KOÇ**  
Full-Stack Developer | Laravel Developer | ERP/POS System Developer

[![Website](https://img.shields.io/badge/Website-laragon.com.tr-0A66C2?style=flat-square)](https://laragon.com.tr)
[![Email](https://img.shields.io/badge/Email-entegrame%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:entegrame@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Co%C5%9Fkun%20KO%C3%87-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/coşkun-koç-bb6981426)

---

## Project Positioning / Proje Konumlandırması

Laragon is not only a POS application. It is a modular business platform designed to connect daily sales operations with inventory, e-commerce, marketplace, payments, invoicing, accounting and business automation layers.

Laragon sadece bir POS uygulaması değildir. Günlük satış operasyonlarını stok, e-ticaret, pazaryeri, ödeme, fatura, muhasebe ve iş otomasyonu katmanlarıyla birleştirmek için tasarlanmış modüler bir iş platformudur.

---

## Main Capabilities / Ana Yetenekler

| Area | Description | Türkçe |
|---|---|---|
| ERP & POS | Sales, stock, branches, products and business operations | Satış, stok, şube, ürün ve operasyon yönetimi |
| Storefront | SaaS online store, themes, PWA and customer ordering | SaaS online mağaza, tema, PWA ve müşteri sipariş akışı |
| Payment Hub | Multi-gateway payment sessions, links, callbacks and refunds | Çoklu ödeme sağlayıcısı, ödeme linki, callback ve iade |
| Marketplace Integration | Product import, mapping, order sync, webhook and stock/price sync | Ürün çekme, eşleme, sipariş, webhook ve stok/fiyat senkronu |
| Buybox Core | Competition monitoring, repricing, guardrails and scoring | Rekabet izleme, fiyat önerisi, güvenli kurallar ve skorlama |
| E-Invoice | E-Fatura / E-Arşiv outbox, provider and queue architecture | E-Fatura / E-Arşiv outbox, provider ve kuyruk mimarisi |
| B2B Portal | Dealer portal and ERP synchronization | Bayi portalı ve ERP senkronizasyonu |
| Pre-Accounting | Receivables, payments, checks, reminders and reconciliation | Cari, tahsilat, çek/senet, hatırlatıcı ve mutabakat |
| XML Import | Tenant-safe XML product import/export workflows | Tenant güvenli XML ürün import/export akışları |
| Social Commerce | Social channels, draft orders and payment links | Sosyal kanal, taslak sipariş ve ödeme linki |

---

## High-Level Architecture / Yüksek Seviye Mimari

```text
Business / Tenant
        |
        v
Laragon ERP POS Core
        |
        +--> Storefront / Online Store
        +--> PaymentHub / Multi-Gateway Payments
        +--> MarketplaceIntegration / Product & Order Sync
        +--> BuyboxCore / Competition & Repricing
        +--> CoreFatura / E-Invoice & E-Archive
        +--> B2BWebticari / Dealer & ERP Integration
        +--> PreAccounting / Finance Operations
        +--> XmlImport / Supplier Feed Automation
        +--> SocialCommerce / Social Sales Workspace
```

---

## Documentation

- [System Overview](SYSTEM_OVERVIEW.md)
- [Modules](MODULES.md)
- [Workflows](WORKFLOWS.md)
- [Roadmap](ROADMAP.md)
- [Security](SECURITY.md)

---

## Technology Stack / Teknoloji

![Laravel](https://img.shields.io/badge/Laravel-F55247?style=flat-square&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?style=flat-square&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=000)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=flat-square&logo=jquery&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38BDF8?style=flat-square&logo=tailwindcss&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=000)
![REST API](https://img.shields.io/badge/REST_API-2563EB?style=flat-square)
![XML](https://img.shields.io/badge/XML-FF6600?style=flat-square)

---

## Repository Note / Repo Notu

This repository is a public product and architecture showcase. It does not include private source code, production credentials, customer data, API keys, commercial secrets or deployment-specific configuration.

Bu repo public ürün ve mimari tanıtımı için hazırlanmıştır. Özel kaynak kod, canlı credential, müşteri verisi, API anahtarı, ticari sır veya ortama özel yapılandırma içermez.

