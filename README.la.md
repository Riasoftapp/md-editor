# md-editor — Scriptor Markdown Desktopius

[![Licentia: MIT](https://img.shields.io/badge/Licensio-MIT-flavus.svg)](https://opensource.org/licenses/MIT)

> **Furca ex** [ThinkerDan/browser-markdown-editor](https://github.com/ThinkerDan/browser-markdown-editor) — Ex limate unius fasciculi HTML navigatorii ad **applicationem nativam Fenestrae desktopiae** conversum (Tauri v2 + Rust).

---

## De

md-editor est **editor Markdown Fenestrae independens** a Tauri v2, Rust et WebView2 constructus. Proiectum originale unum `.html` fasciculum erat ad usum in ambitibus restrictis (computatris officii sine permissione institutionis, computatris publicis). Haec furca easdem facultates in applicationem nativam `.exe` convertit.

### Facultates

- **Preview Markdown Vivum:** Fenestra divisa in tempore reali (Scriptor | Preview), [marked.js](https://marked.js.org/) utitur
- **Administratio Multi-Schedarum:** Tabulae, barra lateralis, menu deciduum
- **Organizatio Schedarum:** Configere, ordinare, pittaciis notare (`#tag`)
- **Operationes Fasciculorum:**
  - Schedam singulam ut `.md` servare / aperire
  - Plures fasciculos `.md`/`.txt` importare
  - Thecam integrum importare (subthecis inclusis)
  - Omnes schedas ut **ZIP** exportare
- **Instrumenta Recensionis:** Barra instrumentorum formandi, Quaerere/Reponere, auto-pairing, auto-lista continuatio
- **Persistentia Sessionis:** Schedae in `localStorage` automatice servantur
- **Thema Lucidum/Obscurum**
- **Sustentatio Multilinguis:** Anglica (insita), cum fasciculis `.lang` externis pro Turcica, Francogallica, Theodisca, Hispanica, Italiana, Latina et pluribus
- **Modus Videndi:** Previsio plenae screen sine editore et barra instrumentorum — apta ad legendum
- **Clavium Compendiariae:** `Ctrl+S` (Servare), `Ctrl+N` (Nova), `Ctrl+F` (Quaerere), `Ctrl+B` (Crassus), `Ctrl+I` (Cursivus)

---

## Requisita

- **Fenestra 10/11** (WebView2 institutum sit oportet — in Fenestra 11 defaltam, in Fenestra 10 plerumque adest)
- Nulla iura administratoris vel runtempus additicium requiruntur

---

## Usus

### Celeriter Incipere (Download)

Novissimam versionem ex pagina **Releases** prehende:

- **`md-editor.exe`** — Portabilis, fasciculus singularis, statim curre
- **`Markdown Editor_...-setup.exe`** — Installator NSIS
- **`Markdown Editor_...msi`** — Pacatum MSI

### Ex Fonte Aedificare

```bash
# Dependientias institue
npm install

# In modo evolutionis curre
npm run tauri:dev

# Aedificium dimissionis fac (.exe + installer)
npm run tauri:build
```

Proventus aedificii:
- **EXE Portabilis:** `src-tauri/target/release/md-editor.exe`
- **Installator NSIS:** `src-tauri/target/release/bundle/nsis/`
- **Pacatum MSI:** `src-tauri/target/release/bundle/msi/`

---

## Sustentatio Multilinguis

md-editor fasciculos linguisticos (`.lang`) sustinet qui sine reaedificatione onerari possunt.

### Lingua Insita
- **Anglica** — semper praesto, nullo fasciculo opus. Preme **EN** in Configurationibus ut resetas.

### Fasciculum Linguisticum Instituere

1. Fasciculum `.lang` prehende (exempli gratia `md-editor-tr.lang` pro Turcica)
2. Applicationem aperi → **Menu** → **Configurationes** (Settings)
3. Preme **Browse...** et fasciculum `.lang` elige
4. Preme **Apply** — applicatio in lingua electa reinciperabit

> Fasciculus `.lang` automatice in directorium applicationis copiatur. Hoc semel tantum faciendum est.

### Fasciculum Linguisticum Proprium Creare

Fasciculi linguistici forma simplici `clavis=valor` utuntur:

```
app.title=Markdown Scriptor
menu.btn=Menu
menu.new_note=Nova Scheda (Ctrl+N)
...
```

Omnes claves in defaltis Anglicis insitis enumerantur. Fasciculum `.lang` cum translationibus tuis creare et cum applicatione distribuere potes.

### Fasciculi Linguistici Praesto

| Fasciculus | Lingua |
|------------|--------|
| Insitus | English (Anglica) |
| `md-editor-tr.lang` | Türkçe (Turcica) |
| `md-editor-fr.lang` | Français (Francogallica) |
| `md-editor-de.lang` | Deutsch (Theodisca) |
| `md-editor-es.lang` | Español (Hispanica) |
| `md-editor-it.lang` | Italiano (Italiana) |
| `md-editor-la.lang` | Latina |

---

## Modus Videndi

md-editor **Modum Videndi** specialem habet ad legendum sine distractione:

- Preme **Viewer** in barra controlii ut commutares
- Scriptor, barra instrumentorum, resizer et barra quaerendi absconduntur
- Previsio plenam screen occupat
- Parvum insigne "Viewer Mode" in angulo inferiore apparet
- Preme **Edit** ut ad modum recensionis redeas

---

## Structura Proiecti

```
md-editor/
├── index.html                # Frontend (HTML/CSS/JS + marked.js)
├── vite.config.js            # Configuratio aedificii Vite
├── package.json              # Scripta npm et dependientiae
├── md-editor-tr.lang         # Fasciculus linguisticus Turcicus
├── md-editor-fr.lang         # Fasciculus linguisticus Francogallicus
├── md-editor-de.lang         # Fasciculus linguisticus Theodiscus
├── md-editor-es.lang         # Fasciculus linguisticus Hispanicus
├── md-editor-it.lang         # Fasciculus linguisticus Italianus
├── md-editor-la.lang         # Fasciculus linguisticus Latinus
├── tests/
│   └── validate-lang.mjs     # Validator fasciculorum linguisticorum
├── src-tauri/
│   ├── Cargo.toml            # Dependientiae Rust
│   ├── tauri.conf.json       # Configuratio Tauri
│   ├── capabilities/         /* Definitiones permissionum */
│   ├── icons/                # Icones applicationis
│   └── src/
│       ├── main.rs           # Punctum introitus
│       └── lib.rs            # Mandata backend Rust
│           ├── fn_read_file      # Fasciculum legere
│           ├── fn_write_file     # Fasciculum scribere
│           ├── fn_import_folder  # Thecam importare
│           ├── fn_export_zip     # Schedas ut ZIP exportare
│           ├── fn_read_config    # INI config legere
│           ├── fn_write_config   # INI config scribere
│           ├── fn_get_config_dir # Directorium config obtinere
│           └── fn_open_url       # URL in navigatore aperire
```

---

## Mutationes a Proiecto Originali

1. **Platforma:** Navigator → Fenestra Nativus (Tauri v2 + WebView2)
2. **I/O Fasciculorum:** API Fasciculorum Navigatorii → Rust `std::fs` + `tauri-plugin-dialog`
3. **Importatio Thecae:** `showDirectoryPicker()` → Rust deambulatio recursiva
4. **Exportatio ZIP:** JSZip (CDN) → crate Rust `zip`
5. **Systema Aedificii:** Limatus HTML → Vite + `tauri build`
6. **Multilinguitas:** Systema fasciculi `.lang` additum (6 linguae)
7. **Modus Videndi:** Modus novus plenae screen ad legendum
8. **Configuratio:** `md-editor.ini` persistens in directorio applicationis

---

## Licentia

Licentia MIT. Secundum proiectum originale [ThinkerDan/browser-markdown-editor](https://github.com/ThinkerDan/browser-markdown-editor).
