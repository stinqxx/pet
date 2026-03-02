# Pet Renaissance Portraits – Ürün Planı (MVP → V3)

Bu doküman, “**Evcil hayvanını rönesans tablosuna dönüştür, 2 dakikada preview gör, anında indir ya da duvara as**” vaadi için uçtan uca ürün kapsamını, teknik planı ve sürümleme yaklaşımını özetler.

## 1) Ürün Vaadi ve Hedef Kitle

### Ürün vaadi
- Evcil hayvan fotoğrafını yükle.
- Dakikalar içinde rönesans tarzı su işaretli önizlemeleri gör.
- Dijital indir veya fiziksel tablo olarak sipariş et.

### Hedef kitle
- Pet parent’lar
- Hediye arayanlar (partner, arkadaş, ebeveyn)
- Ev dekorasyon meraklıları
- Sosyal medyada paylaşım odaklı kullanıcılar

### Marka tonu
- Eğlenceli + premium
- “Sanat galerisi” estetiği ve meme kültürü dengesi

## 2) Ana Kullanıcı Yolculukları

### A) Hızlı dijital satın alma
1. Landing → gallery → “Başla”
2. Foto yükle, kırp, kalite kontrol
3. Stil + varyasyon sayısı seç (1/4/8)
4. Preview üret ve watermark göster
5. Ödeme al
6. Arka planda high-res üretim
7. E-posta + hesap kütüphanesine teslim
8. İndir / paylaş / tekrar sipariş upsell

### B) Canvas tablo siparişi
1. Dijital akışla aynı başlangıç
2. Preview sonrası “Duvara as” upsell
3. Boyut/çerçeve seçimi
4. Adres, kargo, vergi, ödeme
5. Print partner’a üretim emri
6. Kargo takibi
7. Teslim sonrası review + UGC teşviği

### C) Hediye modu
1. Satın alma sırasında “gift reveal link” üret
2. Alıcı linke girdiğinde animasyonlu reveal
3. Alıcı isterse fiziksel ürüne upgrade

## 3) Sayfalar / Ekranlar

### Landing
- Hero (before/after slider + tek CTA)
- Sosyal kanıt (yorumlar, sayaç)
- Gallery + filtreler (kedi, köpek, barok, kraliyet vb.)
- “Nasıl çalışır” (3 adım)
- Fiyat kartları (Digital / Premium / Deluxe)
- FAQ (gizlilik, telif, süre, kargo)

### Create (ana akış)
1. Upload
2. Düzenleme (kırp/rotate/ışık/opsiyonel background remove)
3. Stil seçimi
4. Preview üretim (progress + mikro kopya)
5. Sonuç (watermark + varyasyon seçici)
6. Satın alma (download/print)

### Sonuç sayfası
- Varyasyon galerisi
- Tweak butonları (“daha dramatik”, “daha komik” vb.)
- Oda mockup (“duvarımda nasıl durur?”)
- Paylaşım formatları (story/square/vertical)

### Hesap / Kütüphane
- Satın alınanlar & indirmeler
- Signed URL ile tekrar indirme
- Fiziksel sipariş takibi
- Fatura, adres, kuponlar

### Admin panel
- Sipariş/üretim/iade yönetimi
- Stil paketleri (prompt, fiyat, örnek)
- Moderasyon kuyruğu
- Maliyet ve conversion paneli

## 4) Temel Özellikler

### Upload ve kalite kontrol
- Format: JPG, PNG, WEBP, HEIC
- Boyut: 10MB (premium 20MB opsiyon)
- Kontroller:
  - Pet/yüz algılama
  - Bulanıklık ve düşük ışık uyarısı
  - Subject çok küçük uyarısı
- İyileştirme önerileri:
  - Gözler net görünsün
  - Tek pet + net kadraj
  - Ağır filtre kullanmayın

### Editör
- Kırp + oran kilidi (4:5, 2:3, 1:1)
- Opsiyonel background remove
- “Kulak kesildi” uyarısı
- Gerekirse ücretli upscale önerisi

### Stil sistemi
- Ana: Renaissance
- Alt paketler: Duke, Saint, Battle, Baroque Drama, Classical Scholar
- Premium custom prompt (güvenlik filtresi ile)

### Üretim & varyasyon
- 1 / 4 / 8 varyasyon
- Favori seçimi (final high-res için)
- Watermark preview
- Retry butonu + kuyruk

### Dijital teslimat
- Standard: 2048px
- Premium: 4096px + farklı oranlar
- Deluxe: 4K/8K + print-ready
- Teslim: e-posta + hesap kütüphanesi + signed URL

### Baskı ürünleri
- Canvas, framed print, poster, metal print
- Otomatik crop + kullanıcı önizleme
- Canvas wrap için **print-safe area overlay**
- Oda mockup + duvar ölçüsü girişi

### Ödeme/promosyon
- Stripe checkout
- Tekil alım + gift card
- Kupon + referral
- Bundle indirimi (digital + print)
- “İkinci pet %30” upsell

### Sipariş durumu
- `paid`
- `generating_highres`
- `ready_for_download`
- `sent_to_print_partner`
- `shipped`
- `delivered`

### Destek / iade
- Dijital indirildiyse: kısmi iade veya 1 ücretsiz regenerasyon
- Fiziksel üretim başladıysa kısıtlı iptal
- Destek formu + order id otomatik tespiti

## 5) AI Pipeline Planı

### Model stratejisi
- Preview: hızlı, düşük maliyet model
- Final: yüksek kalite model (ödeme sonrası)

### Kimlik tutarlılığı
- Reference-guided yaklaşım
- Pet embedding / feature preservation
- Promptta sabit koruma kuralı: “same subject, preserve markings”

### Preprocessing
- EXIF temizleme
- Otomatik kırpma önerisi
- Renk normalizasyonu
- Opsiyonel maskeleme
- Pet type sınıflandırma (prompt iyileştirme)

### Prompt sistemi
Her stil için:
- Sabit prompt
- Negatif prompt
- Kompozisyon kuralları
- Renk paleti
- Doku (brush/oil) kuralları

Kullanıcı tweak butonları:
- Daha karanlık
- Daha altın
- Daha yumuşak
- Daha ciddi

### Güvenlik / moderasyon
- Uygunsuz içerik tespiti
- Rate limit + abuse önleme
- Şüpheli girdiler için manual review

## 6) Teknik Mimari

### Frontend
- Next.js (SEO)
- Upload bileşeni: drag&drop, progress, net hata metinleri
- Sonuç ekranı: carousel + favori seçimi

### Backend / veri
- Supabase (Postgres + Auth + Storage)

Önerilen tablolar:
- `users`
- `generations` (original_url, preview_url, final_url, style_id, status, cost, created_at)
- `styles` (name, prompt, price, active)
- `orders` (user_id, status, total, currency, shipping_address)
- `order_items` (type, size, sku, generation_id)
- `payments` (stripe ids, webhook status)
- `coupons`, `referrals`, `audit_logs`

Storage bucket’ları:
- `originals` (private)
- `previews` (public/semi-public, watermark)
- `finals` (private, signed URL)
- `print_ready` (private)

### Async işlem/kuyruk
- Queue tablosu + worker
- Serverless fonksiyonlar:
  - preview üret
  - high-res üret
  - watermark uygula
  - signed link oluştur
  - e-posta gönder

### Entegrasyonlar
- Stripe (checkout + webhook)
- Printful / Gelato / Printify (seçime göre)

### Performans
- CDN
- Responsive thumbnail
- Retry logic (özellikle model endpoint)

## 7) Güvenlik, Gizlilik, Yasal
- GDPR uyumu (silme isteğinde purge)
- Veri saklama politikası (örn. ücretsiz 30 gün, satın alan 1 yıl)
- RBAC ile admin panel erişimi
- Originals tamamen private
- Final dosyalar signed URL ile
- Kullanıcı fotoğraf hak beyanı
- Lisans koşulları (kişisel/ticari)
- “AI ile üretilir” şeffaflığı

## 8) Büyüme / Conversion Kaldıraçları
- Landing before/after slider
- İlk preview ücretsiz veya düşük giriş fiyatı
- Bundle kampanyaları
- Abandon cart e-posta akışı
- Referral (%15-%15)
- UGC karşılığı ücretsiz varyasyon

## 9) Sürümleme Planı

### MVP (2–4 hafta)
- Landing + create + preview + ödeme + dijital teslim
- 1 stil (Rönesans)
- Basit admin (generation/order listesi)
- Temel transactional e-posta

### V1
- 4–6 stil
- Varyasyon favorileme
- Watermark + high-res pipeline
- Kupon + abandon cart

### V2
- Fiziksel baskı entegrasyonu
- Ürün kataloğu + boyut/kargo/tracking
- Mockup preview

### V3
- Multi-pet
- Arka plan temaları
- Gift reveal link
- Story mode + isim yazdırma

## 10) Kritik “Sakın Atlama” Listesi
1. **Print-safe area overlay** (canvas wrap kulak kesimi riskini engeller)
2. **Her üretimde maliyet takibi** (marj kontrolü için zorunlu)
3. **Model hatalarında retry + dürüst durum mesajı**
4. **Net kalite garantisi** (örn. 1 ücretsiz yeniden üretim)

---

## Hızlı Uygulama Önceliklendirmesi (Öneri)
- P0: Upload kalite kontrol, tek stil preview, watermark, checkout, dijital teslim
- P1: Çoklu varyasyon + favori + hesap kütüphanesi
- P2: Print ürünleri + mockup + tracking
- P3: Gift reveal + referral + gelişmiş UGC mekanikleri
