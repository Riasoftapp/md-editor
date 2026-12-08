# md-editor — Sürüm Notları

> Proje: Tauri v2 + Rust masaüstü markdown editör
> Fork: ThinkerDan/browser-markdown-editor
> GitHub: https://github.com/hikmetalemdaroglu/md-editor
>
> Mimari, proje yapısı, build komutları ve kod kuralları: `startup.md`

## 2026-10-31 — Dosya düzeni

- `AGENTS.md` → `CHANGELOG.md` olarak yeniden adlandırıldı.
- Mimari, proje yapısı, build ve kod kuralları `startup.md` dosyasına taşındı.

## Son Durum

v1.0.0 release hazır. Son commit: `d7ffee0` — "README: EN/TR/LA dokumantasyon + AGENTS.md guncelleme"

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

## Sıradaki (Planlanan)

- [ ] Test ekle (frontend lint vs.)
- [ ] GitHub'a push, release oluştur
