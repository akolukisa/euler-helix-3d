# Dönme = Dalga · 3D Euler Sarmalı

Karmaşık üstel ifadeyi **`e^(i·2πft) = cos(2πft) + i·sin(2πft)`** tek bir interaktif 3B sahnede görselleştiren tarayıcı tabanlı animasyon. Bir noktanın daire üzerindeki dönüşünün, aslında iki boyutlu iki ayrı dalga (reel/kosinüs ve sanal/sinüs) olduğunu gösterir.

> Tek bir HTML dosyası, sıfır derleme adımı. Tarayıcıda açman yeterli.

## İçindekiler
- [Canlı Demo](#canlı-demo)
- [Ne Gösteriyor?](#ne-gösteriyor)
- [Özellikler](#özellikler)
- [Kontroller](#kontroller)
- [Nasıl Çalıştırılır](#nasıl-çalıştırılır)
- [Proje Yapısı](#proje-yapısı)
- [Teknolojiler](#teknolojiler)
- [Matematiksel Arka Plan](#matematiksel-arka-plan)
- [Lisans](#lisans)

## Canlı Demo
Tarayıcıda doğrudan çalışır — kurulum gerekmez:

- **GitHub Pages:** https://akolukisa.github.io/euler-helix-3d/
- Yerelde: `index.html` dosyasını çift tıklayarak aç.

## Ne Gösteriyor?
Fizikte ve mühendislikte dönme hareketleri (alternatif akım, fazör, RF sinyal) genelde karmaşık düzlemde bir vektörün dönüşü olarak temsil edilir. Bu proje o fikri somutlaştırıyor:

- **XY düzleminde** `ω = 2πf` açısal hızıyla bir nokta daire çizer.
- Bu noktanın **zemine izdüşümü** → **reel/kosinüs** dalgası (`cos`).
- Bu noktanın **yan duvara izdüşümü** → **sanal/sinüs** dalgası (`i·sin`).
- Zaman ekseni (z) boyunca uzayan **3B sarmal**, sıkıştırılmış haliyle dönme ile dalganın aynı şey olduğunu gösterir.

## Özellikler
- **3B izdüşüm sahnesi:** dönen tekerlek + ok, izdüşüm noktaları ve kesikli kılavuz çizgileri.
- **Sarmal & iki dalga katmanı:** 3B sarmal (helix), yandan dalga (sanal) ve üstten dalga (reel) ayrı ayrı açılıp kapatılabilir.
- **İki zaman modu:**
  - *Yavaşlatılmış (Osiloskop):* logaritmik ölçekleme sayesinde yüksek frekansları bile akıcı gösterir.
  - *Gerçek Zaman (1:1):* frekansa birebir eşlenik dönüş; Nyquist sınırı aşılırsa aliasing uyarısı çıkar.
- **Geniş frekans aralığı:** 0.1 Hz – 1000 Hz, hazır presetler ile (1 / 50 / 60 / 1000 Hz).
- **Canlı okuma paneli:** frekans, açısal hız (ω), periyot (T), faz açısı (θ) ve ekran FPS değeri.
- **Hazır kamera açıları:** 3B izometrik, önden (XY dönme), yandan (sanal/sinüs), üstten (reel/kosinüs).
- **Responsive arayüz:** masaüstü ve mobil için ayrı düzenlenmiş kontrol paneli.

## Kontroller
| Girdi | İşlev |
| --- | --- |
| Sol tık + sürükle | Sahneyi döndür |
| Tekerlek | Yakınlaştır / uzaklaştır |
| Sağ tık (veya iki parmak) + sürükle | Kaydır (pan) |
| **Duraklat / Oynat** | Animasyonu durdur / sürdür |
| **Sıfırla** | Zamanı (fazı) başa al |
| **Zaman Modu** | Yavaşlatılmış (Osiloskop) ↔ Gerçek Zaman (1:1) |
| **Frekans kaydırıcısı** | 0.1 – 1000 Hz arası ayar |
| **Kamera Açıları** | Hazır bakış açıları |
| **Görünürlük** | Katmanları aç / kapat |

## Nasıl Çalıştırılır
Sunucu veya derleme gerekmez. Üç yol:

1. **Doğrudan:** `index.html` dosyasını tarayıcıda aç.
2. **Yerel sunucu (önerilir):**

   ```bash
   # Python 3 ile
   python3 -m http.server 8000
   # Ardından: http://localhost:8000
   ```

3. **GitHub Pages:** Depo ayarlarından Pages'i `main` dalı / kök dizin olarak açın.

> Not: Three.js, Tailwind ve Google Fonts CDN üzerinden yüklenir; bu nedenle ilk açılışta internet bağlantısı gerekir.

## Proje Yapısı
```
euler-helix-3d/
├── index.html   # Tüm sahne, animasyon ve arayüz (tek dosya)
├── README.md
└── LICENSE
```

## Teknolojiler
- **[Three.js](https://threejs.org/)** (r128) + `OrbitControls` — 3B sahne, kamera ve etkileşim.
- **[Tailwind CSS](https://tailwindcss.com/)** (CDN) — arayüz düzeni ve stiller.
- **Google Fonts** — Inter & JetBrains Mono.
- Saf **HTML/CSS/JavaScript** — derleme aracı yok.

## Matematiksel Arka Plan
Dönen bir nokta ile sinüs dalgası arasındaki köprü, Euler formülüdür:

```
e^(i·θ) = cos(θ) + i·sin(θ),   θ = ω·t = 2πf·t
```

- Gerçel kısım `cos(ωt)` → **reel eksen** izdüşümü.
- Sanal kısım `sin(ωt)` → **sanal eksen** izdüşümü.

Böylece dönme hareketi, iki dik sinüzoidal bileşene ayrılmış olur. Zaman ekseninde ilerletildiğinde ise nokta bir **sarmal (helix)** çizer; bu sarmalın iki düzleme gölgesi tam olarak kosinüs ve sinüs dalgalarıdır.

## Lisans
Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır.
