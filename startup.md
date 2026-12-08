# md-editor — Proje Kuralları

> Proje: Tauri v2 + Rust masaüstü markdown editör
> Fork: ThinkerDan/browser-markdown-editor
> GitHub: https://github.com/hikmetalemdaroglu/md-editor

## Amaç

Masaüstünde çalışan, taşınabilir (portable) bir markdown editör ve görüntüleyici.
Kurulum gerektirmez, ayarları exe'nin yanında tutar.

## Teknoloji

- Kabuk: Tauri v2
- Arka uç: Rust
- Ön uç: tek dosya `index.html` (HTML/CSS/JS satır içi), Vite ile derlenir
- Markdown → HTML: Marked.js
- İkonlar: Lucide (CDN)

## Kod Kuralları (Projeye Özel)

- Tüm Rust komutları `fn_` ön eki ile başlar.
- Ayar dosyası INI biçiminde: `md-editor.ini`, exe dizininde durur (portable).
- Varsayılan başlangıç modu: `viewer`.
- CSP ayarlarına yeni bir CDN eklenirse `tauri.conf.json` da güncellenir.
- `index.html` tek dosya ön uçtur; CSS ve JS satır içinde yazılır.

## Mimari

### Ön uç (`index.html`)
- Tek sayfa, `type="module"` ile Tauri API importları
- Marked.js ile MD→HTML dönüşümü
- CSS değişkenleri ile tema (açık/koyu)
- Lucide ikonları CDN'den

### Arka uç (`src-tauri/src/lib.rs`)
- 8 Tauri komutu, hepsi `fn_` ön ekli
- Özel ayar okuma/yazma (INI biçimi)
- ZIP dışa aktarma (zip crate)
- Klasör içe aktarma (rekürsif gezinme)
- `#[cfg_attr(mobile, tauri::mobile_entry_point)]` mevcut

### Yapılandırma (`tauri.conf.json`)
- CSP: `cdn.jsdelivr.net` ve `cdnjs.cloudflare.com` izinli
- Pencere: 1200x800, yeniden boyutlanabilir

### Bağımlılıklar
- Rust: tauri 2, tauri-plugin-dialog 2, serde, zip 2, time `=0.3.36` (sabit), webbrowser 1
- npm: @tauri-apps/api ^2, @tauri-apps/plugin-dialog ^2, vite ^6

## Proje Yapısı

```
index.html              — Tek sayfa ön uç (HTML/CSS/JS)
vite.config.js          — Vite yapılandırması
package.json            — npm script'leri
README.md               — Fork dokümantasyonu, build talimatları
README.tr.md            — Türkçe dokümantasyon
README.la.md            — Latince dokümantasyon
CHANGELOG.md            — Sürüm notları
startup.md              — Bu dosya
md-editor-*.lang        — Dil dosyaları (tr, fr, de, es, it, la)
tests/
└── validate-lang.mjs   — Dil dosyası doğrulayıcı
src-tauri/
├── Cargo.toml          — Rust bağımlılıkları
├── tauri.conf.json     — Tauri uygulama/ayar yapılandırması
├── capabilities/
│   └── default.json    — İzinler (core:default, dialog:default)
├── icons/              — Uygulama ikonları
└── src/
    ├── main.rs         — Giriş noktası
    └── lib.rs          — Arka uç komutları
```

## Build ve Çalıştırma

```bash
npm run tauri:dev       # Geliştirme modu
npm run tauri:build     # Üretim derlemesi
npm run build           # Sadece ön uç derlemesi
npm run test:lang       # Dil dosyası doğrulayıcı
```

## Tuzaklar

- `time` crate sürümü `=0.3.36` olarak sabitlenmiştir; gevşetilirse derleme
  bozulabilir.
- Yeni bir CDN'den varlık yüklenirse CSP listesine eklenmezse uygulama sessizce
  boş kalır.
- `.lang` dosyalarına anahtar eklenirse `npm run test:lang` çalıştırılmalıdır.
