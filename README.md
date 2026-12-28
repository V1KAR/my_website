# Akdeniz Tarlaları — Modüler Web Sitesi Yapısı

Bu proje, statik bir öğrenci web sitesinin bakımı ve geliştirilmesi kolay, modüler bir klasör yapısına göre düzenlenmiş halidir.

## Klasör Yapısı

```text
websiteOfMine/
├── index.html                    # Ana sayfa (site giriş noktası)
├── pages/                        # İçerik / alt sayfalar
│   ├── tarim.html                # 01 · Tarım süreci
│   ├── bolge.html                # 02 · Akdeniz bölgesi
│   ├── tarih.html                # 03 · Tarih ve toplum
│   └── sorumlu-arastirma.html    # 04 · Sorumlu araştırma
├── assets/
│   └── css/                      # Katmanlara ayrılmış stil dosyaları
│       ├── main.css              # Tüm CSS modüllerini @import ile birleştirir
│       ├── base.css              # Renk değişkenleri, reset ve tipografi
│       ├── layout.css            # Header, nav, sayfa iskeleti ve footer
│       ├── components.css        # Buton, bilgi kutusu, kartlar ve listeler
│       └── responsive.css        # Mobil görünüm (@media) kuralları
└── README.md
```

## Kullanım Notları

- **Doğrudan çalıştırma:** `index.html` dosyası tarayıcıda doğrudan açılabilir (`file://`) veya herhangi bir statik sunucuyla sunulabilir.
- **Yeni sayfa ekleme:** `pages/` klasörüne yeni bir HTML dosyası ekleyip `<link rel="stylesheet" href="../assets/css/main.css">` bağlantısını kullanın ve navigasyon menülerini güncelleyin.
- **Stil güncelleme:** İlgili CSS katmanını (`base.css`, `layout.css`, `components.css`, `responsive.css`) doğrudan düzenleyin.
- **Gelecek geliştirmeler:** Görseller için `assets/images/`, JavaScript dosyaları için `assets/js/` ve sunucu/derleme aracı kullanıldığında ortak HTML parçaları için `components/` klasörü eklenebilir.
