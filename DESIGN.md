---
name: Pati
description: Masaüstünde yaşayan, konuşan ve hatırlatan maskot.
colors:
  accent-tungarix: "#e0453a"
  accent-atlas: "#38bdf8"
  accent-fallback: "#7c8cff"
  modern-card: "rgba(250, 250, 252, 0.94)"
  modern-fg: "#1d1d22"
  modern-muted: "#6b6b76"
  modern-line: "rgba(0, 0, 0, 0.08)"
  modern-bubble: "rgba(0, 0, 0, 0.05)"
  modern-card-dark: "rgba(28, 29, 36, 0.94)"
  modern-fg-dark: "#ececf1"
  modern-muted-dark: "#9a9aa6"
  modern-line-dark: "rgba(255, 255, 255, 0.09)"
  modern-bubble-dark: "rgba(255, 255, 255, 0.07)"
  settings-bg: "#faf9f6"
  settings-card: "#ffffff"
  settings-fg: "#23211d"
  settings-muted: "#6f6a60"
  settings-line: "#e4e0d8"
  settings-accent: "#c62f2f"
  settings-warn: "#9a5b00"
  settings-bg-dark: "#1e1d1b"
  settings-card-dark: "#282724"
  settings-fg-dark: "#ece9e2"
  settings-muted-dark: "#a39e93"
  settings-line-dark: "#3a3834"
  settings-accent-dark: "#ef5b5b"
  settings-warn-dark: "#e2a64a"
  classic-cream: "#ffffe1"
  classic-ink: "#000000"
  classic-button-face: "#ece9d8"
  classic-button-line: "#003c74"
  classic-field-line: "#7f9db9"
  classic-hover: "#fde4a0"
  classic-active: "#f5c040"
  on-accent: "#ffffff"
typography:
  settings-title:
    fontFamily: "Segoe UI, system-ui, sans-serif"
    fontSize: "20px"
  settings-body:
    fontFamily: "Segoe UI, system-ui, sans-serif"
    fontSize: "14px"
    lineHeight: 1.45
  settings-label:
    fontFamily: "Segoe UI, system-ui, sans-serif"
    fontSize: "12px"
    letterSpacing: "0.06em"
  balloon-body:
    fontFamily: "Segoe UI Variable Text, Segoe UI, system-ui, sans-serif"
    fontSize: "13px"
    lineHeight: 1.45
  balloon-head:
    fontFamily: "Segoe UI Variable Text, Segoe UI, system-ui, sans-serif"
    fontSize: "11.5px"
  balloon-button:
    fontFamily: "Segoe UI Variable Text, Segoe UI, system-ui, sans-serif"
    fontSize: "12px"
  classic-body:
    fontFamily: "Tahoma, Segoe UI, sans-serif"
    fontSize: "12px"
    lineHeight: 1.4
  classic-button:
    fontFamily: "Tahoma, sans-serif"
    fontSize: "11px"
  code:
    fontFamily: "Consolas, monospace"
    fontSize: "12px"
rounded:
  classic-field: "2px"
  classic-button: "3px"
  bubble-tail: "4px"
  field: "6px"
  surface: "10px"
  bubble: "12px"
  balloon: "16px"
  pill: "999px"
spacing:
  xs: "4px"
  sm: "6px"
  md: "8px"
  lg: "12px"
  xl: "16px"
  page: "20px"
components:
  balloon-modern:
    backgroundColor: "{colors.modern-card}"
    textColor: "{colors.modern-fg}"
    typography: "{typography.balloon-body}"
    rounded: "{rounded.balloon}"
    padding: "10px 12px 12px"
  balloon-button:
    backgroundColor: "{colors.modern-bubble}"
    textColor: "{colors.modern-fg}"
    typography: "{typography.balloon-button}"
    rounded: "{rounded.pill}"
    padding: "5px 11px"
  balloon-button-primary:
    backgroundColor: "{colors.accent-tungarix}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.pill}"
  chat-send:
    backgroundColor: "{colors.accent-tungarix}"
    textColor: "{colors.on-accent}"
    size: "28px"
  msg-pet:
    backgroundColor: "{colors.modern-bubble}"
    rounded: "{rounded.bubble}"
    padding: "6px 10px"
  msg-user:
    backgroundColor: "{colors.accent-tungarix}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.bubble}"
    padding: "6px 10px"
  balloon-classic:
    backgroundColor: "{colors.classic-cream}"
    textColor: "{colors.classic-ink}"
    typography: "{typography.classic-body}"
    rounded: "{rounded.surface}"
    padding: "10px 12px"
  button-classic:
    backgroundColor: "{colors.classic-button-face}"
    typography: "{typography.classic-button}"
    rounded: "{rounded.classic-button}"
    padding: "4px 8px"
  settings-section:
    backgroundColor: "{colors.settings-card}"
    rounded: "{rounded.surface}"
    padding: "{spacing.xl}"
  settings-button:
    backgroundColor: "{colors.settings-bg}"
    textColor: "{colors.settings-fg}"
    rounded: "{rounded.field}"
    padding: "6px 12px"
  settings-field:
    backgroundColor: "{colors.settings-bg}"
    textColor: "{colors.settings-fg}"
    rounded: "{rounded.field}"
    padding: "6px 8px"
---

# Design System: Pati

Bu belge koddaki MEVCUT durumu anlatır (sürüm 0.5.9). Yeni karar içermez. Frontmatter'daki token adları belge için verildi; kodda çoğu değer doğrudan yazılı.

## Overview

**Creative North Star: "Masaüstündeki yoldaş"** (öneri, Arda onaylamadı)

Üç ayrı görsel yüzey var:

1. **Maskot** (`src/renderer/pet.*`, `enemy.*`): saydam, çerçevesiz, hep üstte pencere. Görünen yalnız karakter, gölgesi ve balonu.
2. **Balon:** iki görünüm. `modern` (varsayılan, yarı saydam kart) ve `classic` (krem XP asistan balonu). `src/main/settings.ts:8`, `src/shared/types.ts:155`.
3. **Ayarlar penceresi** (`settings.*`): 560×720, sıcak nötr zemin, kart bölümler, sade sistem kontrolleri (`src/main/main.ts:141-142`).

**Key Characteristics:**
- Windows sistem fontları (Segoe UI, Tahoma); gömülü font yok.
- Kişiliği karakter çizimi ve karakterin `accent` rengi taşır; arayüz sade.
- Açık ve koyu tema `prefers-color-scheme` ile (modern balon, ayarlar). Classic balon yalnız açık.
- Hareket, az sayıda çizilmiş kareyi kodla canlandırır.

## Colors

Nötr yüzeyler ve tek vurgu.

### Primary
- **Karakter vurgusu** (`--accent`): `character.json` içindeki `accent`; `pet.ts:737` atar. Tungarix `accent-tungarix`, Atlas `accent-atlas`, geçersiz ya da boşsa `accent-fallback` (`src/main/characters.ts:148`). Modern balonda nokta, kullanıcı mesajı, birincil düğme, gönder düğmesi, odak halkası; iki görünümde de uyku "z" harfleri (`pet.css:52`).
- **Ayarlar kırmızısı** (`settings-accent`, koyuda `settings-accent-dark`): sabit; hover kenarlığı, odak halkası, checkbox ve range (`settings.css:7,18,64-76`).

### Neutral
- **Modern:** `modern-*` tokenları, `pet.css:95-109`. Nötrler hafif soğuk.
- **Ayarlar:** `settings-*` tokenları, `settings.css:2-20`. Nötrler sıcak.
- **Classic:** `classic-*` tokenları, `pet.css:185-239`.
- **Uyarı:** `settings-warn` yalnız paket sorunları listesinde (`settings.css:111`).
- **Uygulama ikonu:** koyu lacivert zemin `rgb(22, 24, 34)` (`build/icon.png` pikselinden ölçüldü), kurt başı, yuvarlak köşe.

### Named Rules
**Karakter Rengi Kuralı.** Balonda vurgu her zaman `var(--accent)` ile alınır; sabit renk yazılmaz. Ayarlar penceresi bu kuralın dışında.

## Typography

**Arayüz:** Segoe UI (modern balonda Segoe UI Variable Text). **Classic:** Tahoma. **Yollar:** Consolas (`settings.css:94`).

### Hierarchy
- **Ayarlar başlığı** 20px (`h1`, `settings.css:34`); ağırlık tarayıcı varsayılanı.
- **Ayarlar gövdesi** 14px/1.45 (`:30`); `h3` 14px (`:92`).
- **Bölüm etiketi** `h2` 12px, BÜYÜK HARF, 0.06em, muted (`:35`).
- **Açıklama** 12px, en fazla 65ch (`:37`). Dosyadaki yorum ölçeği 12 / 14 / 20 diye tanımlar (`:36`).
- **Modern balon** 13px/1.45; başlık 11.5px, ad 600; düğmeler 12px; gönder oku 600 15px; mikrofon 14px (`pet.css:100-176,235`).
- **Classic** 12px/1.4; düğme 11px (`pet.css:183,210`).
- **Uyku "z"** kalın 16 / 20 / 24px (`pet.css:53-58`).

## Layout

- **Maskot penceresi:** 340×460, `size > 1` ise aynı oranda büyür (`main.ts:33-37`). Karakter altta ortada, `bottom: 4px`.
- **Balon:** yanlardan 10px; alt konumu `--balloon-bottom` = sprite yüksekliği + 22px (`pet.ts:117`); taşarsa içi kayar.
- **Sohbet:** dikey akış, `gap` 6px, en çok 8 balon (`pet.ts:242`); mesaj genişliği en çok %85.
- **Düğmeler:** modern'de satır kırmalı esnek dizi (`gap` 6px); classic'te iki sütun.
- **Düşman penceresi:** sabit 192×192 (`src/main/enemies.ts:11`).
- **Ayarlar:** tek sütun, `body` 20px iç boşluk, bölümler arası 12px, bölüm içi 16px; form ızgarası `minmax(150px, 1fr)`.
- **Boyut ayarı:** 0.5 ile 2 arası, adım 0.1 (`settings.html:23`, `src/main/settings.ts:68`).
- **Kırılım noktası:** bulunamadı (`@media` yalnız renk teması için).

`spacing` tokenları sık kullanılan değerlerdir; kodda 2, 3, 5, 7, 9, 10, 11, 14px de var.

## Elevation & Depth

Maskot yüzeyi gölgeli, ayarlar penceresi düz (yalnız 1px kenarlık).

### Shadow Vocabulary
- **Modern balon** `0 10px 30px rgba(0, 0, 0, 0.28), 0 1px 0 rgba(255, 255, 255, 0.04) inset` (`pet.css:119`).
- **Classic balon** `2px 3px 0 rgba(0, 0, 0, 0.18)`, sert gölge (`pet.css:191`); kuyruk `drop-shadow(1px 1px 0 #000)` (`:201`).
- **Vurgu noktası** `0 0 8px var(--accent)` parlama (`pet.css:122`).
- **Zemin gölgesi** 70×8px elips, `rgba(0,0,0,0.25)` (`pet.css:38-46`); havada, sürüklenirken ve tırmanırken gizli (`pet.ts:444-446`).

## Shapes

Modern yuvarlak: balon 16px, mesaj 12px (konuşan taraftaki alt köşe 4px), düğme ve giriş alanı tam hap, gönder düğmesi daire. Ayarlar ölçülü: bölüm 10px, kontrol 6px. Classic köşeli: balon 10px + üçgen kuyruk, düğme 3px, alan 2px. Kenarlıklar 1px.

## Components

### Balon (modern)
Başlık (accent nokta, ad, bekleme süresi), metin, sohbet, düğmeler, dinleme satırı, giriş alanı (`pet.html:11-30`). Giriş `pop`: 180ms `cubic-bezier(0.2, 0.9, 0.3, 1.2)`, 8px aşağıdan, 0.97 ölçekten. Classic'te başlık gizli.

### Düğmeler
- **Modern:** hap, `modern-bubble` zemin, 1px `modern-line`; hover accent kenarlık; basınca `scale(0.97)`; `primary` accent dolu; odak 2px accent halka (`pet.css:144-179`).
- **Classic:** beyazdan `classic-button-face`'e degrade, `classic-button-line` kenarlık; hover `classic-hover` degrade.
- **Ayarlar:** 6px köşe, hover accent kenarlık, disabled yalnız `.server` içinde `opacity: 0.35`.
- **İkon düğmesi:** 16px SVG, `stroke-width: 2`, yuvarlak uçlar, `aria-label` zorunlu (`settings.css:77-79`, `settings.ts` `iconButton`).

### Sohbet parçaları
- **Yazıyor:** üç 6px nokta, 1.2s yanıp sönme; classic'te "…".
- **Puanlama:** 👍/👎, gri ve 0.45 opak; hover, odak ve seçilince renkli (yalnız modern, `pet.ts:311`).
- **Dinleme:** 16px SVG mikrofon (1.2s nabız) + 5 çubuk, ses düzeyiyle `scaleY`.

### Ayarlar bölümü
Kart + büyük harf `h2`. Satır desenleri: `.row`, `.grid`, `.check`, `.reminder`, `.server`, `.memory`. Başlıkta 56px karakter avatarı (`image-rendering: pixelated`).

### Karakter / maskot (imza bileşen)

**Paketler** (`characters/`):

| Paket | Tarz | Kare | `scale` | Ekranda |
|---|---|---|---|---|
| Tungarix (varsayılan) | Çizim, chibi | 245×306 | 0.5 | tuval ~153px, ayakta duruş ~150px (`scripts/slice-tungarix.py`) |
| Atlas | Piksel holografik küre | 24×24 | 5 | 120px |

`scale >= 2` ise `image-rendering: pixelated`, değilse yumuşak (`pet.ts:114`).

**Tungarix kimliği** (`docs/tungarix-art-brief.md` §2): antropomorfik gri kurt, beyaz ağız ve göğüs, mavi parlayan dikenli yele, mavi uçlu kuyruk, siyah güneş gözlüğü (gözler hiç görünmez, `scripts/slice-tungarix.py` `DARK_LENSES`), kırmızı altın şeritli püsküllü ceket, altın madalyon, siyah tişört, pantolon, tokalı bot.

**Çizim kuralları:**
- Chibi, ~2,5 kafa; temiz ince koyu dış çizgi; cel/yumuşak gölge.
- Işık sol üstten, gölge saf siyah değil koyu mor-lacivert (`docs/CIZIM-PLANLARI.md` §1); Tungarix'te karakter üstünde hafif mavi kenar ışığı (brief §2).
- Sağa bakış (kod aynalar); yazı, logo, asimetrik simge yok.
- Ayaklar her karede aynı çizgide, aynı ölçek; saydam zemin; zemine gölge, dış parlama yok.
- Yeni paketler için plan: 256×320, ayaklar y=300; düşman 192×192, y=176; `icon.png` 128×128. Şiddet yok, düşman duman bulutuyla kaybolur. Bu karakter çizimleri `characters/` içinde yok; paket paletleri `CIZIM-PLANLARI.md` içinde.

**Kareler** (Tungarix `character.json`): idle, walk (6 fps, `stride` 84), talk (5), sleep, drag, fall (6), dust (5), climb (5), sit, guitar. Atlas: idle (1.5), walk (3), talk (5), sleep, drag.

**Tray ikonu:** idle karesinin üst karesi, 32×32 (`main.ts:183-189`).

### Hareket (`pet.ts` `animateMotion`, `pet.css`)

| Durum | Değer |
|---|---|
| Nefes, boşta | genlik 0.01, periyot 3.2s |
| Nefes, uyku | 0.022, 4.5s |
| Yürüme | 2px sekme, 1° eğim |
| Konuşma | 1px, 2.5 Hz |
| Gitar | 1.5px ve 1.2°, 2 Hz |
| Düşme | 2° sallanma, 2.5 Hz |
| Yaylar | eğim k=40, damping=11; ezilme k=320, damping=13 |
| Zıplama | -26px, 420ms ease-out |
| Uyku "z" | 3s linear, 1s arayla |

Dönüş pivotu ayaklarda (`50% 100%`), tutulurken ensede (`50% 6%`).

## Do's and Don'ts

### Do:
- **Do** balonda vurguyu `var(--accent)`, nötrleri `--card/--fg/--muted/--line/--bubble` ile al.
- **Do** yeni balon öğesinin `modern` ve `classic` hallerini birlikte yaz.
- **Do** ayarlarda `settings.css` değişkenlerini kullan; ikon için 2px çizgili SVG ve `aria-label`.
- **Do** kare setinde aynı tuval, ölçek, ayak çizgisi ve sağa bakışı koru.

### Don't:
- **Don't** maskot penceresine zemin verme; saydam kalır.
- **Don't** karakter karesine yazı, logo, zemin gölgesi ya da dış hale koyma.
- **Don't** düşman yok oluşunda kan ya da ceset çizme.

## Bilinen tutarsızlıklar

1. **Düşman boyutu:** pencere sabit 192 (`src/main/windows.ts:107-108`), görsel `settings.size` ile 2 kata kadar ölçekleniyor (`src/renderer/enemy.ts:26`, `main.ts:415`). `size > 1` iken kırpılması beklenir (koddan çıkarım, çalıştırılmadı).
2. **Kontrast:** `accent` üstünde beyaz metin Atlas'ta 2.14:1, yedek renkte 2.98:1, Tungarix'te 4.13:1; 12-13px metin için 4.5:1 altında (`pet.css:128,158`).
3. **Puanlama düzeltme kutusu** (`.better`) tema rengi almıyor; koyu temada tarayıcı varsayılanı açık kontrol kalır (`pet.css:139-141`; çalıştırılmadı).
4. **İkon dili:** ayarlar "glif yerine SVG" der (`settings.css:77`); balonda 🎙 ↑ (`pet.html:26-27`), 👍👎 (`pet.ts:324`), ⏰ (`pet.ts:577`).
5. **İki ayrı palet:** ayarlar sabit kırmızı ve sıcak nötr, balon karakter rengi ve soğuk nötr.
6. **Azaltılmış hareket** (`prefers-reduced-motion`) desteği bulunamadı.
7. **Classic odak:** `focus-visible` stili yalnız modern'de (`pet.css:179`); classic tarayıcı varsayılanında.
8. **Pencere başlığı** sabit Türkçe "Pati Ayarları" (`main.ts:143`), uygulama İngilizce de destekliyor.
9. **Tuval standardı:** Tungarix 245×306 (brief 1024×1024 kaynak ister), yeni paket planı 256×320.
