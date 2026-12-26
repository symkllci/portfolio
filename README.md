# Kişisel Portfolyo Web Sitesi

**ASP.NET Core 10 MVC** ve **C#** ile sıfırdan geliştirdiğim kişisel portfolyo sitem. Kod yazmadan tüm içeriği yönetebilmem için kendi yaptığım bir admin paneli var.

[English](README.md)

**Canlı site:** [seymakelleci.com](https://seymakelleci.com)

> Hazır tema yok, hazır CMS yok: site, veritabanı şemasından yayına almaya, güvenlik başlıklarından SEO'ya kadar her adımı kapsıyor.

> **Not:** Bu repo yalnızca projeyi anlatır. Kaynak kod ve sunucu yapılandırması özeldir.

## Ekran görüntüleri

![Ana sayfa](home.png)

| Admin paneli | Yetenekler |
|---|---|
| ![Admin paneli](admin.png) | ![Yetenekler sayfası](skills.png) |

## Neden yaptım?

WordPress ya da hazır bir şablon kullanabilirdim. Her adımı kendim yaşamak istedim: veriyi modellemek, sayfaları ve admin panelini yapmak, güvenliği düşünmek, gerçek bir sunucuda yayına almak ve yalnızca canlıda ortaya çıkan sorunları çözmek. Bu site aynı zamanda diğer çalışmalarımı gösterdiğim yer.

## Özellikler

**Herkese açık site**
- Sayfalar: Ana Sayfa, Hakkımda, Yetenekler, Deneyim, Eğitim, Projeler (görsel galerili detay sayfalarıyla), Sertifikalar, İletişim
- Türkçe ve İngilizce sürüm
- Açık ve koyu tema
- Telefon, tablet ve masaüstünde uyumlu tasarım
- Özel 404 ve hata sayfaları

**Admin paneli**
- Proje, deneyim, eğitim, yetenek ve sertifika ekleme, düzenleme, silme
- Hakkımda metnini düzenleme ve profil fotoğrafı yükleme
- Projeye birden fazla görsel yükleme ve kapak seçme
- İletişim formundan gelen mesajları okuma, işaretleme ve silme
- İletişim formunu açıp kapatma

**İletişim akışı**
- Mesajlar veritabanına kaydedilir
- Telegram'dan anlık bildirim (Telegram Bot API)
- E-posta bildirimi (SMTP)
- Özel CAPTCHA, aşağıda anlatıldı

**SEO**
- Her sayfa için başlık, açıklama ve canonical adres
- Open Graph ve Twitter Card etiketleri, bağlantı paylaşılınca düzgün görünür
- Schema.org `Person` yapılandırılmış verisi
- `sitemap.xml` ve `robots.txt`
- Temiz adresler (`/about`, `/projects/1`, `/contact`)

## Güvenlik

- Admin alanı kimlik doğrulamasıyla korunur
- İstek sınırlama
- HTTP güvenlik başlıkları: `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`
- Veritabanı erişimi Entity Framework Core üzerinden (parametreli sorgular)
- İstek boyutu sınırları
- Yüklemeler yalnızca görsel dosyalarla sınırlı
- Şifre, token ve anahtarlar kodun ve bu reponun dışında tutulur

### Oturuma bağlı olmayan CAPTCHA
Paylaşımlı hostingde sunucu oturumları güvenilir değildi, bu yüzden CAPTCHA oturum kullanmaz. Beklenen cevap, süre sınırı olan imzalı bir token'ın (**HMAC-SHA256**) içine konur. Token form ile birlikte gider ve form gönderilince sabit zamanlı karşılaştırmayla doğrulanır.

## Teknolojiler

| Katman | Teknoloji |
|--------|-----------|
| Framework | ASP.NET Core 10 MVC |
| Dil | C# |
| ORM | Entity Framework Core (code-first migration) |
| Veritabanı | Microsoft SQL Server |
| Ön yüz | Razor view, HTML5, CSS3, JavaScript |
| Entegrasyonlar | Telegram Bot API, SMTP |
| Barındırma | Windows Server, IIS, Plesk, Let's Encrypt SSL |

## Performans

Lighthouse (mobil): **91** Performans, **100** Erişilebilirlik, **100** En İyi Uygulamalar, **100** SEO.

## Neler öğrendim?

Kodu yazmak işin kolay kısmıydı. Asıl öğrenme, etrafındaki her şeyden geldi: alan adı ve DNS, hosting yapılandırması, SSL, SMTP ve Telegram entegrasyonları, güvenlik başlıkları, SEO ve yalnızca canlıda çıkan sorunları ayıklamak (routing, veritabanı izinleri, canlı veriye karşı şema değişiklikleri).

## Lisans ve notlar

Bu proje kendi kişisel portfolyo sitem olarak hazırlanmıştır. Kaynak kodu, sunucu yapılandırması ve gizli bilgiler güvenlik gerekçesiyle paylaşılmamaktadır. Sitedeki metinler, fotoğraflar ve görseller bana aittir; izinsiz kullanılamaz.

## İletişim

- Web sitesi: [seymakelleci.com](https://seymakelleci.com)
- GitHub: [@symkllci](https://github.com/symkllci)
- LinkedIn: [Şeyma Kelleci](https://www.linkedin.com/in/%C5%9Feyma-k-411530249)
- Instagram: [@sheymacodding](https://www.instagram.com/sheymacodding/)
