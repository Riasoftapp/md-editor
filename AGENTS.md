# md-editor — Proje Durumu ve Geliştirici Notları

> Proje: Tauri v2 + Rust desktop markdown editor
> Fork from: ThinkerDan/browser-markdown-editor
> GitHub: https://github.com/hikmetalemdaroglu/md-editor

## Son Durum

v1.0.0 release hazır. Son commit: `efa96cd` — "5 dil dosyasi (fr,de,es,it,la) + EN reset button + lang validator test + settings modal dil destegi"

## Yapılanlar (Özet)

1. **Tauri v2 + Vite + Rust** proje iskeleti kuruldu, çalışıyor
2. **Rust backend** (8 komut): `fn_read_file`, `fn_write_file`, `fn_import_folder`, `fn_export_zip`, `fn_read_config`, `fn_write_config`, `fn_get_config_dir`, `fn_open_url`
3. **Editor/Viewer modu**: İki buton (Viewer/Edit) ile geçiş, aktif stil
4. **Viewer mode**: Editor/resizer/toolbar/findbar gizlenir, preview tam ekran, alt köşede badge
5. **Config**: `md-editor.ini` — exe dizininde (portable), `[General]` StartupType + Language
6. **Drag & Drop**: `.md`/`.txt` dosyaları Tauri `getCurrentWindow().onDragDropEvent()` ile açılır
7. **Build**: `tauri build` ile ~9.5 MB portable exe + MSI/NSIS installer
8. **Multi-Language**: 6 dil (EN built-in + TR, FR, DE, ES, IT, LA .lang files), Settings'te Browse ile yükleme, EN reset butonu
9. **Settings modal**: Startup Mode radio + Language text input + Browse/EN butonları
10. **About modal**: App adı, v1.0.0, açıklama, riasoft.net linki
11. **Help**: riasoft.net/help/md-editor açar (`webbrowser` crate)
12. **Lang validator test**: `npm run test:lang` — tüm .lang dosyalarındaki key'leri doğrular
13. **README**: EN/TR/LA ayrı ayrı dokümantasyon

## Mimari

### Frontend (`index.html`)
- Tek sayfa, `type="module"` ile Tauri API importları
- Marked.js ile MD→HTML dönüşümü
- CSS değişkenleri ile tema (açık/koyu)
- Lucide icons (CDN'den)

### Backend (`src-tauri/src/lib.rs`)
- 6 Tauri komutu, `fn_` prefix
- Özel config okuma/yazma (INI formatı)
- ZIP export (zip crate)
- Folder import (rekürsif walk)
- `#[cfg_attr(mobile, tauri::mobile_entry_point)]` mevcut

### Config (`tauri.conf.json`)
- CSP: `cdn.jsdelivr.net` ve `cdnjs.cloudflare.com` izinli
- Pencere: 1200x800, yeniden boyutlanabilir

### Config (`tauri.conf.json`)
- CSP: `cdn.jsdelivr.net` ve `cdnjs.cloudflare.com` izinli
- Pencere: 1200x800, yeniden boyutlanabilir

### Bağımlılıklar
- Rust: tauri 2, tauri-plugin-dialog 2, serde, zip 2, time pinned "=0.3.36", webbrowser 1
- npm: @tauri-apps/api ^2, @tauri-apps/plugin-dialog ^2, vite ^6

## Proje Yapısı

```
index.html              — Tek sayfa frontend (HTML/CSS/JS)
vite.config.js          — Vite yapılandırması
package.json            — npm script'leri
README.md               — Fork dokümantasyonu, build talimatları
README.tr.md            — Türkçe dokümantasyon
README.la.md            — Latince dokümantasyon
AGENTS.md               ← Bu dosya
md-editor-tr.lang       — Türkçe dil dosyası
md-editor-fr.lang       — Fransızca dil dosyası
md-editor-de.lang       — Almanca dil dosyası
md-editor-es.lang       — İspanyolca dil dosyası
md-editor-it.lang       — İtalyanca dil dosyası
md-editor-la.lang       — Latince dil dosyası
tests/
└── validate-lang.mjs   — Dil dosyası doğrulayıcı
src-tauri/
├── Cargo.toml          — Rust bağımlılıkları
├── tauri.conf.json     — Tauri app/config yapılandırması
├── capabilities/
│   └── default.json    — İzinler (core:default, dialog:default)
├── icons/              — Uygulama ikonları
└── src/
    ├── main.rs         — Entry point
    └── lib.rs          — Backend komutları
```

## Build & Çalıştırma

```bash
npm run tauri:dev       # Geliştirme modu
npm run tauri:build     # Production build
npm run build           # Sadece frontend build
```

## Kod Kuralları (Projeye Özel)

- Tüm Rust komutları `fn_` prefix
- Config INI formatı, `%APPDATA%/md-editor/md-editor.ini`
- Varsayılan mod: `viewer`
- CSP ayarlarına yeni CDN eklenirse `tauri.conf.json` güncellenmeli
- `index.html` tek dosya frontend (tüm CSS/JS inline)

## Sıradaki (Planlanan)

- [ ] Test ekle (frontend lint vs.)
- [ ] GitHub'a push, release oluştur
