# md-editor — Masaüstü Markdown Düzenleyici

[![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **Fork:** [ThinkerDan/browser-markdown-editor](https://github.com/ThinkerDan/browser-markdown-editor) — Tek dosyalık HTML tarayıcı uygulamasından **native Windows masaüstü uygulamasına** dönüştürülmüştür (Tauri v2 + Rust).

---

## Hakkında

md-editor, Tauri v2, Rust ve WebView2 ile geliştirilmiş **bağımsız bir Windows Markdown düzenleyicisidir**. Orijinal proje, kısıtlı ortamlarda (kurulum izni olmayan iş bilgisayarları, halka açık bilgisayarlar) kullanılmak üzere tek bir `.html` dosyasından çalışıyordu. Bu fork ile aynı özellikler native bir `.exe` uygulamasına dönüştürüldü.

### Özellikler

- **Canlı Markdown Önizleme:** Gerçek zamanlı bölünmüş ekran (Düzenleyici | Önizleme), [marked.js](https://marked.js.org/) kullanır
- **Çoklu Not Yönetimi:** Sekmeler, kenar çubuğu, açılır menü
- **Not Organizasyonu:** Sabitleme, sıralama, etiketleme (`#tag`)
- **Dosya İşlemleri:**
  - Tek notu `.md` olarak kaydetme / açma
  - Birden çok `.md`/`.txt` dosyasını içe aktarma
  - Klasör içe aktarma (alt klasörler dahil)
  - Tüm notları **ZIP** olarak dışa aktarma
- **Düzenleme Araçları:** Biçimlendirme araç çubuğu, Bul/Değiştir, otomatik eşleştirme, otomatik liste devamı
- **Oturum Kalıcılığı:** Notlar `localStorage`'a otomatik kaydedilir
- **Açık/Koyu Tema**
- **Çoklu Dil Desteği:** İngilizce (yerleşik), harici `.lang` dosyaları ile Türkçe, Fransızca, Almanca, İspanyolca, İtalyanca, Latince ve daha fazlası
- **Görüntüleme Modu:** Araç çubuğu ve düzenleyici olmadan tam ekran önizleme — okuma için ideal
- **Klavye Kısayolları:** `Ctrl+S` (Kaydet), `Ctrl+N` (Yeni), `Ctrl+F` (Bul), `Ctrl+B` (Kalın), `Ctrl+I` (İtalik)

---

## Gereksinimler

- **Windows 10/11** (WebView2 yüklü olmalı — Windows 11'de varsayılan, Windows 10'da genelde var)
- Yönetici yetkisi veya ek çalışma zamanı gerekmez

---

## Kullanım

### Hazır Build (Önerilen)

En güncel sürümü **Releases** sayfasından indirin:

- **`md-editor.exe`** — Portable, tek dosya, direkt çalıştır
- **`Markdown Editor_...-setup.exe`** — NSIS kurulum sihirbazı
- **`Markdown Editor_...msi`** — MSI kurulum paketi

### Kendiniz Derlemek

```bash
# Bağımlılıkları yükleyin
npm install

# Geliştirme modunda çalıştırın
npm run tauri:dev

# Release build alın (.exe + installer)
npm run tauri:build
```

Build çıktıları:
- **Portable EXE:** `src-tauri/target/release/md-editor.exe`
- **NSIS Kurulum:** `src-tauri/target/release/bundle/nsis/`
- **MSI Kurulum:** `src-tauri/target/release/bundle/msi/`

---

## Dil Desteği

md-editor, uygulamayı yeniden derlemeden yüklenebilen **dil dosyalarını** (`.lang`) destekler.

### Yerleşik Dil
- **İngilizce** — her zaman hazır, dosya gerekmez. Ayarlar'daki **EN** butonu ile sıfırlayabilirsiniz.

### Dil Dosyası Yükleme

1. Bir `.lang` dosyası indirin (örneğin Türkçe için `md-editor-tr.lang`)
2. Uygulamayı açın → **Menü** → **Ayarlar**
3. **Browse...** butonuna tıklayın ve `.lang` dosyasını seçin
4. **Apply** butonuna tıklayın — uygulama seçilen dilde yeniden başlayacaktır

> Dil dosyası otomatik olarak uygulama dizinine kopyalanır. Bu işlemi sadece bir kere yapmanız yeterlidir.

### Kendi Dil Dosyanızı Oluşturma

Dil dosyaları basit `anahtar=değer` formatındadır:

```
app.title=Markdown Düzenleyici
menu.btn=Menü
menu.new_note=Yeni Not Ekle (Ctrl+N)
...
```

Tüm anahtarlar yerleşik İngilizce varsayılanlarında listelenmiştir. Kendi çevirilerinizle bir `.lang` dosyası oluşturup uygulama ile birlikte dağıtabilirsiniz.

### Mevcut Dil Dosyaları

| Dosya | Dil |
|-------|-----|
| Yerleşik | English (İngilizce) |
| `md-editor-tr.lang` | Türkçe |
| `md-editor-fr.lang` | Français (Fransızca) |
| `md-editor-de.lang` | Deutsch (Almanca) |
| `md-editor-es.lang` | Español (İspanyolca) |
| `md-editor-it.lang` | Italiano (İtalyanca) |
| `md-editor-la.lang` | Latina (Latince) |

---

## Görüntüleme Modu

md-editor'ün **Görüntüleme Modu** dikkat dağıtmadan okuma için özel olarak tasarlanmıştır:

- Kontrol çubuğundaki **Viewer** butonuna tıklayarak geçiş yapın
- Düzenleyici, araç çubuğu, resizer ve bulma çubuğu gizlenir
- Önizleme tam ekran olur
- Alt köşede küçük bir "Viewer Mode" rozeti görünür
- **Edit** butonuna tıklayarak düzenleme moduna dönün

---

## Proje Yapısı

```
md-editor/
├── index.html                # Frontend (HTML/CSS/JS + marked.js)
├── vite.config.js            # Vite build ayarları
├── package.json              # npm script'leri ve bağımlılıklar
├── md-editor-tr.lang         # Türkçe dil dosyası
├── md-editor-fr.lang         # Fransızca dil dosyası
├── md-editor-de.lang         # Almanca dil dosyası
├── md-editor-es.lang         # İspanyolca dil dosyası
├── md-editor-it.lang         # İtalyanca dil dosyası
├── md-editor-la.lang         # Latince dil dosyası
├── tests/
│   └── validate-lang.mjs     # Dil dosyası doğrulama aracı
├── src-tauri/
│   ├── Cargo.toml            # Rust bağımlılıkları
│   ├── tauri.conf.json       # Tauri yapılandırması
│   ├── capabilities/         # İzin tanımları
│   ├── icons/                # Uygulama ikonları
│   └── src/
│       ├── main.rs           # Giriş noktası
│       └── lib.rs            # Rust backend komutları
│           ├── fn_read_file      # Dosya okuma
│           ├── fn_write_file     # Dosya yazma
│           ├── fn_import_folder  # Klasör içe aktarma
│           ├── fn_export_zip     # ZIP dışa aktarma
│           ├── fn_read_config    # Config INI okuma
│           ├── fn_write_config   # Config INI yazma
│           ├── fn_get_config_dir # Config dizinini alma
│           └── fn_open_url       # URL açma
```

---

## Orijinal Projeye Göre Değişiklikler

1. **Platform:** Tarayıcı → Native Windows (Tauri v2 + WebView2)
2. **Dosya İşlemleri:** Browser File API → Rust `std::fs` + `tauri-plugin-dialog`
3. **Klasör İçe Aktarma:** `showDirectoryPicker()` → Rust recursive walk
4. **ZIP Dışa Aktarma:** JSZip (CDN) → Rust `zip` crate
5. **Build Sistemi:** Düz HTML → Vite + `tauri build`
6. **Çoklu Dil:** `.lang` dosya sistemi eklendi (6 dil)
7. **Görüntüleme Modu:** Yeni tam ekran okuma modu
8. **Yapılandırma:** Kalıcı `md-editor.ini` (exe dizininde)

---

## Lisans

MIT Lisansı. Orijinal proje [ThinkerDan/browser-markdown-editor](https://github.com/ThinkerDan/browser-markdown-editor) baz alınmıştır.
