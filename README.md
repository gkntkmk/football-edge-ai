# Football Edge AI — PWA v0.1

## Bu sürümde neler var?
- Android Chrome'da ana ekrana eklenebilen PWA
- Mobil uyumlu analiz paneli
- Basitleştirilmiş Poisson tabanlı gol olasılıkları
- 1-X-2, Üst 2.5, KG Var, İY Üst 1.5
- Basit toplam ortalama yaklaşımıyla korner Üst 9.5 ve kart Üst 3.5
- Oran girilirse ham EV / fark gösterimi
- Analiz geçmişini cihazın tarayıcısında saklama
- Service worker ile temel çevrimdışı açılış

## Sınırlamalar
Bu sürüm canlı veri çekmez, API anahtarı içermez, bulut senkronizasyonu yapmaz ve tahminleri tarihsel veriyle kalibre etmez. İlk yarı, korner ve kart hesapları kaba prototip varsayımlarıdır. "İnceleme adayı" bahis tavsiyesi değildir. Gerçek para ile kullanılmak üzere tasarlanmamıştır.

## Telefonda deneme
PWA kurulumu için dosyaları HTTPS üzerinden yayınlamak gerekir. ZIP'i bilgisayarda açıp içeriğini GitHub Pages veya Cloudflare Pages gibi statik site barındırma hizmetine yükleyebilirsin. Yayınlanan HTTPS adresini Android Chrome'da aç:
1. Chrome menüsü (⋮)
2. "Uygulamayı yükle" veya "Ana ekrana ekle"
3. Football Edge AI simgesi ana ekrana eklenir.

Yerel dosyaya çift tıklamak PWA kurulumunu sağlamaz; service worker HTTPS veya localhost gerektirir.

## Ücretsiz statik yayın
- GitHub Pages: statik dosyaları repo kökünden yayınlayabilir.
- Cloudflare Pages: statik dosyaları doğrudan yükleyebilir veya Git deposuna bağlanabilir.
Ücretsiz planların limitleri ve şartları değişebilir; yayınlamadan önce sağlayıcının güncel koşullarını kontrol et.

## Sonraki mimari adım
Güvenli API proxy + Python/FastAPI backend + PostgreSQL. Sağlayıcı API anahtarları asla `app.js` veya başka istemci dosyalarına yazılmamalı.
