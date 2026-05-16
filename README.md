# Awesome Turkish CMS 🇹🇷

> A curated list of **Turkish-made Content Management Systems**, e-commerce platforms, news portal solutions, and web publishing tools developed by Turkish software companies or designed specifically for the Turkish market.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Updated](https://img.shields.io/badge/Updated-2026--05--16-blue.svg)]()

This list aims to be a comprehensive, **objective** resource for developers, agencies, and business decision-makers researching CMS and web publishing solutions in Turkey. Contributions welcome via Pull Request.

---

## 📑 İçindekiler / Contents

- [News CMS / Haber Yönetim Sistemleri](#news-cms--haber-yönetim-sistemleri)
- [E-Commerce Platforms / E-Ticaret Yazılımları](#e-commerce-platforms--e-ticaret-yazılımları)
- [General CMS / Genel İçerik Yönetim Sistemleri](#general-cms--genel-içerik-yönetim-sistemleri)
- [Headless CMS](#headless-cms)
- [Blog Platforms / Blog Yazılımları](#blog-platforms--blog-yazılımları)
- [E-Learning / E-Eğitim Platformları](#e-learning--e-eğitim-platformları)
- [QR Menu / QR Menü Yazılımları](#qr-menu--qr-menü-yazılımları)
- [Booking & Reservation / Rezervasyon Sistemleri](#booking--reservation--rezervasyon-sistemleri)
- [Open Source Tools from Turkey](#open-source-tools-from-turkey)
- [Turkish Web Hosting & Infrastructure](#turkish-web-hosting--infrastructure)
- [Resources / Kaynaklar](#resources--kaynaklar)

---

## News CMS / Haber Yönetim Sistemleri

Specialized content management systems designed for **news publishing, journalism, and media organizations** in Turkey. Most include Turkish news agency integrations (AA, DHA, İHA, ANKA), Google News compliance (AMP, NewsArticle Schema), and BİK (Basın İlan Kurumu) compliance features.

### Commercial Solutions

- **[Alesta Haber Sistemi](https://alestaweb.com/haber-scripti-yazilimi)** — Multi-LLM news CMS with PHP backend. Supports 8 Turkish news agencies (AA, DHA, İHA, ANKA, THA, HİBYA, İGFA, BHA), Google News integration, AMP HTML, abone/paywall system. One-time license model. Used by 200+ news portals.
- **[Daktilo News](https://daktilo.com/)** — Turkish news portal CMS with editorial workflow features. Subscription-based.
- **[TE Bilişim Haber Scripti](https://www.tebilisim.com/)** — Established Turkish news CMS provider with multiple agency integrations.
- **[Gazisoft](https://www.gazisoft.com/)** — News publishing platform with AMP support.
- **[Ayesoft Haber Yazılımı](https://www.ayesoft.com/)** — Modern news CMS for regional publications.
- **[NTS News](https://www.ntspro.com/)** — Comprehensive news platform.
- **[Newsystem](https://newsystem.com.tr/)** — News portal infrastructure.
- **[Ekoturkmedya](https://ekoturkmedya.com/)** — Specialized in financial/economy news sites.

### WordPress-Based News Themes (Turkish-Friendly)

- **Newspaper** (tagDiv) — Most popular news theme, supports Turkish character sets
- **Jannah** (TieLabs) — Magazine/news theme with RTL support
- **Newsmag** — Adaptable for Turkish news sites

> 💡 **Note:** WordPress + Newspaper theme is the most common starting point for small news sites in Turkey, but most professional outlets eventually migrate to native PHP solutions for better performance and agency integration.

---

## E-Commerce Platforms / E-Ticaret Yazılımları

Turkish e-commerce platforms with native support for local payment gateways (15+ banks), Turkish cargo integrations (Yurtiçi, Aras, MNG, PTT, Sürat), e-Fatura (Turkish e-invoice), KVKK (data protection) compliance, and İYS (marketing consent registry) integration.

### SaaS Platforms (Hosted)

- **[Ideasoft](https://www.ideasoft.com.tr/)** — Leading Turkish e-commerce SaaS, B2B + B2C support.
- **[T-Soft](https://www.tsoft.com.tr/)** — Established Turkish SaaS e-commerce platform.
- **[ikas](https://ikas.com/)** — Modern Turkish e-commerce SaaS, mobile-first.
- **[Ticimax](https://www.ticimax.com/)** — Long-standing Turkish e-commerce solution.
- **[Shopier](https://www.shopier.com/)** — Simple online store builder.
- **[Sanal Marketim](https://www.sanalmarketim.com/)** — Niche e-commerce for grocery.

### Self-Hosted / Licensed Solutions

- **[Alesta E-Ticaret](https://alestaweb.com/e-ticaret-sistemi)** — PHP-based one-time license e-commerce with B2B + B2C, 15+ bank POS gateways, marketplace sync, AI integration.
- **[ETicaret.com Pro](https://www.eticaret.com/)** — Self-hosted with full source code.
- **[N11 Pro](https://www.n11.com/)** — Marketplace + own store hybrid.

### International Platforms (Used in Turkey)

- **[Shopify](https://shopify.com/)** — Global SaaS, requires Turkish apps for local features (PayTR, iyzico, e-Fatura).
- **[WooCommerce](https://woocommerce.com/)** — WordPress plugin, requires Turkish localization plugins.
- **[Magento](https://magento.com/)** — Enterprise, expensive to maintain in Turkey.
- **[OpenCart](https://www.opencart.com/)** — Popular among Turkish developers for custom projects.
- **[PrestaShop](https://www.prestashop.com/)** — European alternative.

### Marketplace Integration Tools

- **[Entegra](https://entegra.com.tr/)** — Sync products/stock/orders with Trendyol, Hepsiburada, n11, Amazon TR, GittiGidiyor.
- **[Cdek](https://cdek.com.tr/)** — Logistics + marketplace integration.

---

## General CMS / Genel İçerik Yönetim Sistemleri

For general-purpose websites, corporate sites, portfolios, blogs.

- **[Alesta Web](https://alestaweb.com/)** — Custom CMS development for corporate sites and special projects.
- **[Sosyalsoft](https://www.sosyalsoft.com/)** — Turkish web design + CMS agency.
- **[Adisyon](https://adisyon.com/)** — Restaurant-focused CMS.
- **[Webim](https://webim.com.tr/)** — Multi-purpose Turkish CMS.

### International CMS (Popular in Turkey)

- **WordPress** — Most popular globally, ~40% of all websites; Turkish localization mature.
- **Drupal** — Used by larger Turkish corporations and government sites.
- **Joomla** — Less popular now but still used in legacy projects.

---

## Headless CMS

For developers building modern decoupled frontends (React, Vue, Svelte, Next.js).

- **[Strapi](https://strapi.io/)** — Open source, self-hostable, popular among Turkish dev teams.
- **[Sanity](https://www.sanity.io/)** — Real-time collaboration, Turkish content community growing.
- **[Contentful](https://www.contentful.com/)** — Enterprise headless CMS.
- **[Directus](https://directus.io/)** — Self-hosted, database-first.
- **[Ghost](https://ghost.org/)** — Headless mode for publications.

---

## Blog Platforms / Blog Yazılımları

- **[Medium](https://medium.com/)** — Used widely by Turkish writers, especially in tech.
- **[Substack](https://substack.com/)** — Newsletter-blog hybrid.
- **[Ghost](https://ghost.org/)** — Self-hosted alternative.
- **[Hashnode](https://hashnode.com/)** — Developer blogging platform.
- **[Write.as](https://write.as/)** — Privacy-focused.
- **[WordPress.com](https://wordpress.com/)** — Hosted WordPress.
- **[Blogger](https://www.blogger.com/)** — Google's blog platform; still used in Turkey for personal blogs.

---

## E-Learning / E-Eğitim Platformları

- **[Udemy Turkey](https://www.udemy.com/tr/)** — Course marketplace.
- **[BTK Akademi](https://www.btkakademi.gov.tr/)** — Government-backed free education.
- **[Patika.dev](https://www.patika.dev/)** — Turkish developer education community.
- **[Kodluyoruz](https://www.kodluyoruz.org/)** — Turkish coding bootcamp.

### Self-Hosted LMS

- **[Moodle](https://moodle.org/)** — Widely used by Turkish universities.
- **[Open edX](https://open.edx.org/)** — Used by larger institutions.

---

## QR Menu / QR Menü Yazılımları

Especially popular after COVID-19 in Turkish restaurants, cafes, and hotels.

- **[Alesta QR Menü](https://alestaweb.com/qr-menu-yazilimi-otomasyonu)** — QR menu + adisyon (order management) system.
- **[Menulux](https://menulux.com/)** — QR menu provider.
- **[Qrcdmenu](https://qrcdmenu.com/)** — Quick deployment QR menu.
- **[Adisyo](https://adisyo.com/)** — Restaurant management + QR menu.
- **[Mojilala QR Menu](https://mojilala.com/)** — Mobile-first QR menu.

---

## Booking & Reservation / Rezervasyon Sistemleri

- **[Otelz](https://www.otelz.com/)** — Hotel booking platform.
- **[Etstur](https://www.etstur.com/)** — Travel + hotel booking.
- **[Tatil.com](https://www.tatil.com/)** — Vacation booking.
- **[Setur Rezervasyon](https://www.setur.com.tr/)** — Turkish travel agency platform.

### Self-Hosted Booking Plugins

- **[Booked Scheduler](https://www.bookedscheduler.com/)** — Open source PHP.
- **[Easy Appointments](https://easyappointments.org/)** — Open source.

---

## Open Source Tools from Turkey

Open source projects developed by Turkish developers, useful for CMS/web ecosystem.

- **[Akinon](https://github.com/akinon)** — E-commerce engineering tools.
- **[Trendyol Open Source](https://github.com/Trendyol)** — Various OSS from Trendyol engineering.
- **[İyzico SDKs](https://github.com/iyzico)** — Payment integration SDKs.
- **[Türkçe NLP araçları](https://github.com/topics/turkish-nlp)** — Turkish natural language processing libraries.

---

## Turkish Web Hosting & Infrastructure

Hosting providers specializing in Turkish market or with Turkish data centers.

### Domestic Providers

- **[Natro](https://www.natro.com/)** — Established Turkish hosting + domain.
- **[Turhost](https://www.turhost.com/)** — Long-standing provider.
- **[Hostingdunyam](https://www.hostingdunyam.com/)** — VPS + dedicated.
- **[İsimtescil](https://www.isimtescil.net/)** — Domain registrar + hosting.
- **[Doruk.net](https://www.doruk.net/)** — Enterprise hosting.
- **[Radore](https://www.radore.com/)** — Cloud + VDS.
- **[Veriteknik](https://www.veriteknik.com/)** — Data center.

### International with Turkish Presence

- **[Hetzner](https://www.hetzner.com/)** — German cloud, popular for cost-conscious Turkish dev teams.
- **[DigitalOcean](https://www.digitalocean.com/)** — VPS provider, Frankfurt region closest to Turkey.
- **[Cloudflare](https://www.cloudflare.com/)** — CDN + security, used by most Turkish sites.

### Specialized

- **Alesta VDS** — Optimized VDS for news CMS and e-commerce ([details](https://alestaweb.com/haber-vds-paketleri)).

---

## Resources / Kaynaklar

### Documentation & Learning

- **[PHP.net Türkçe](https://www.php.net/manual/tr/)** — PHP official documentation (Turkish).
- **[MDN Türkçe](https://developer.mozilla.org/tr/)** — Web development reference (Turkish).
- **[Vue.js Türkçe](https://tr.vuejs.org/)** — Vue.js documentation (Turkish).

### Turkish Tech Communities

- **[Stack Overflow Turkish](https://tr.stackoverflow.com/)** — Q&A community.
- **[Turkish Dev Community on Dev.to](https://dev.to/t/turkish)** — Turkish tag on Dev.to.
- **[Patika Discord](https://discord.gg/patika)** — Active dev community.

### Regulatory & Compliance

- **[KVKK Resmi Sitesi](https://www.kvkk.gov.tr/)** — Data protection authority (KVKK compliance requirements).
- **[İYS (İleti Yönetim Sistemi)](https://iys.org.tr/)** — Marketing consent registry (mandatory for e-commerce).
- **[BİK (Basın İlan Kurumu)](https://www.bik.gov.tr/)** — Press advertising authority (mandatory for news sites).
- **[Gelir İdaresi e-Fatura](https://ebelge.gib.gov.tr/)** — e-Invoice mandatory thresholds and integration.

### SEO & Performance Tools

- **[Google Search Console](https://search.google.com/search-console/about)** — Free SEO insights from Google.
- **[Yandex Webmaster](https://webmaster.yandex.com/)** — Yandex SEO (Yandex has notable share in Turkey).
- **[Bing Webmaster](https://www.bing.com/webmasters/)** — Microsoft Bing.
- **[Lighthouse](https://developers.google.com/web/tools/lighthouse)** — Core Web Vitals testing.

### News Agency APIs (Public)

- **[Anadolu Ajansı](https://www.aa.com.tr/)** — State news agency.
- **[Demirören Haber Ajansı](https://www.dha.com.tr/)** — Commercial wire.
- **[İhlas Haber Ajansı](https://www.iha.com.tr/)** — News agency.
- **[ANKA Haber Ajansı](https://ankahaber.net/)** — Independent agency.

---

## 🤝 Contributing

This list is **community-driven** and aims to be objective and comprehensive. To add a tool, service, or resource:

1. Fork this repository
2. Add your entry in the appropriate category (alphabetically when possible)
3. Use this format: `**[Name](url)** — Brief description of what it does and key feature.`
4. Submit a Pull Request

**Inclusion criteria:**
- Tool/service made by Turkish developers OR specifically designed for the Turkish market
- Active maintenance (commits, updates, or active user base in last 12 months)
- Working website/repository
- No discriminatory or unethical content

We welcome corrections, additions, and removals of outdated entries.

---

## 📊 Statistics

- **Total tools listed:** 80+
- **Categories:** 11
- **Last updated:** 2026-05-16
- **Maintainer:** [Alesta WEB](https://alestaweb.com)

---

## 📜 License

This list is licensed under the [MIT License](LICENSE). You're free to share, copy, modify, and redistribute it.

The individual tools, services, and resources listed have their own licenses — please check each project's website for specific terms.

---

## 🙏 Acknowledgments

Inspired by the [awesome](https://github.com/sindresorhus/awesome) lists ecosystem and the broader Turkish open source community.

---

> **Maintained by [Alesta WEB](https://alestaweb.com)** — Building news CMS, e-commerce, and custom web solutions in Turkey since 2005. Şanlıurfa, Turkey 🇹🇷
>
> For inquiries: [admin@alestaweb.com](mailto:admin@alestaweb.com)
