# Notla demosu: prompt'lar

Atölyede kullandığımız bütün prompt'lar burada. Kopyala, yapıştır, dene. Notla bu atölye için uydurduğumuz hayali bir girişim; kendi fikrinle değiştirmen serbest.

---

## Prompt 1 · Stitch · Tasarımı üret

> Claude Code + MCP ile yapıyorsan başına şunu ekle: **"Stitch MCP ile 'Notla' adında yeni bir proje oluştur ve şu tasarımı üret:"**

```text
Notla için tek sayfalık bir tanıtım web sitesi (landing page) tasarla. Bu bir masaüstü web sitesi olsun. Notla, aynı üniversitedeki öğrencilerin ders notlarını paylaşıp birbirine puan verdiği bir platform. Hedef kitle: 18-24 yaş arası üniversite öğrencileri. Görünüm: modern, genç ve güven veren; ana renk mor, vurgu rengi canlı sarı, bol boşluk ve yuvarlak köşeli kartlar. Bölümler: 1) Giriş: "Notların hiç bu kadar düzenli olmamıştı" başlığı, kısa bir açıklama, "Bekleme listesine katıl" butonu ve ürünü gösteren bir görsel. 2) Nasıl çalışır: Yükle, Keşfet, Puanla. 3) Özellikler: derse ve hocaya göre arama, en iyi notlar sıralaması, sınav öncesi özet paketleri. 4) Üç öğrenci yorumu. 5) Fiyatlandırma: Öğrenci (ücretsiz) ve Pro (aylık 49 TL). 6) Sık sorulan sorular. 7) Bekleme listesi formu: ad, e-posta, üniversite. 8) Footer.
```

## Prompt 2 · Stitch · Revizyon

```text
Giriş bölümündeki başlığı daha büyük yap, ürün görselinin arkasına yumuşak bir mor gradyan ekle ve "Bekleme listesine katıl" butonunu sarı yap.
```

## Prompt 3 · Claude · Tasarımı çalışan siteye çevir

> Terminal kullanmıyorsan (Yol B): Stitch'ten kodu dışa aktar, claude.ai'de yeni sohbete ekle ve ilk cümleyi "Ekteki Stitch kodunu kullan ve…" diye değiştir.

```text
Stitch'teki "Notla" projesinin tasarımını al ve birebir HTML, CSS ve JavaScript'e çevir. Her şey tek bir index.html dosyasında olsun ve "notla" adlı bir klasöre kaydet. Şunlar çalışsın: sık sorulan sorular tıklayınca açılıp kapansın; "Bekleme listesine katıl" butonları sayfadaki forma yumuşakça kaysın; form gönderilince "Teşekkürler, listedesin!" mesajı çıksın. Bitince dosyayı tarayıcıda aç.
```

## Prompt 4 · Claude · Siteyi geliştir

```text
Sayfanın sağ üstüne TR/EN dil geçişi ekle ve tüm metinlerin İngilizcesini de yaz. Sayfayı telefonda da düzgün görünecek şekilde kontrol et ve düzelt.
```

Evde deneyebileceğin başka fikirler:
- "Sayfaya karanlık mod düğmesi ekle."
- "Renkleri kendi üniversitemin renklerine çevir."
- "Sınav haftasına geri sayım ekle."

## Yayın · Cloudflare Drop

1. [cloudflare.com/drop](https://www.cloudflare.com/drop) adresine git. Hesap gerekmez.
2. "notla" klasörünü ya da `index.html` dosyanı turuncu alana sürükle.
3. Geçici canlı linkin hazır. Yaklaşık 1 saat açık kalır; kalıcı olsun istiyorsan süre dolmadan **Claim**'e tıklayıp ücretsiz Cloudflare hesabı aç.

## Bonus · Prompt 5 · Claude Code ile tek cümlede yayın

> Önce terminalde bir kez `npx wrangler login` çalıştır.

```text
"notla" klasöründeki siteyi Cloudflare Pages'e "notla-demo" adıyla wrangler kullanarak yayınla. Yayınlanan linki bana ver, sonra bu linkin QR kodunu oluştur ve tarayıcıda büyük şekilde göster.
```

## Claude Code'u Stitch'e bağlama (MCP)

Claude Code ücretli bir Claude planı gerektirir. Stitch'te profil ikonu → Stitch Settings'ten bir API anahtarı oluştur ve terminalde çalıştır:

```bash
claude mcp add stitch --transport http https://stitch.googleapis.com/mcp --header "X-Goog-Api-Key: ANAHTARIN" -s user
```

Sonra Claude Code'da `/mcp` yaz; listede "stitch" bağlı görünmeli. API anahtarını kimseyle paylaşma.
