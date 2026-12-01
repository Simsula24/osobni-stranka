# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 | 100 |
| WAVE (Errors a Contrast Errors) | 0 a 0 (2 Alerts), webová verze wave.webaim.org | TODO |
| Test klávesnicí | Všechny odkazy dostupné, fokus viditelný, skip link funguje | Beze změny, nikde se neuvízne |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Tři obrázky projektů měly stejný `alt` „Screenshot projektu“, fotka jen „Selfie“ | WAVE (Alert „A nearby image has the same alternative text“) a ruční kontrola | `9c6ebc1` | 1.1.1 |
| Popisek tabulky „Tabulka“ neříkal, jaká data obsahuje | Ruční kontrola kritérií | `4dc45b6` | 2.4.6 |
| E-mailový odkaz byl vysoký jen 21 px (vyhovoval pouze díky výjimce pro rozestupy) | Měření klikacích ploch v Chromu | `1d54bee` | 2.5.8 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí, světlý text a světle modré odkazy, tmavé posuvníky přes `color-scheme` | Ano |
| prefers-contrast: more | Kontrast textu 21 : 1, odkazů 16,39 : 1 (tmavě 19,87 : 1), silnější okraje, bez přechodu na pozadí, i v kombinaci s tmavým režimem | Ano |
| prefers-reduced-motion: reduce | Vypnutá animace karet, přechod odkazů i plynulé rolování | Ano |
| prefers-reduced-transparency: reduce | Karty mají plnou barvu pozadí bez rozostření | Ano |
| forced-colors: active | Karty a buňky tabulky mají výrazné okraje, fokus používá systémovou barvu | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria nahraďte TODO. Ve sloupci Stav ponechte jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).
- **Nesplněno**: kritérium opravte a stav změňte. V odevzdané verzi nesmí zůstat žádné
  Nesplněno ani TODO.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny čtyři obrázky mají výstižný `alt`; dekorativní obrázky na stránce nejsou. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není video ani zvuk. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není video ani zvuk. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není video ani zvuk. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není video ani zvuk. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není video ani zvuk. |
| 1.3.1 | Info and Relationships | A | Splněno | `header`, `nav`, `main`, `section`, `footer`, nadpisy h1–h3, seznam v navigaci, tabulka s `caption` a `th scope`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Vizuální pořadí odpovídá pořadí v HTML, CSS ho nemění. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Žádný pokyn se neodkazuje jen na tvar, barvu, polohu nebo zvuk. |
| 1.3.4 | Orientation | AA | Splněno | Orientace není omezená, rozvržení se řídí jen šířkou okna. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce nejsou formuláře ani vstupy. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtržené, informace nezávisí jen na barvě. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce není video ani zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Nejnižší kontrast textu je 5,48 : 1 ve světlém a 7,49 : 1 v tmavém schématu (požadavek 4,5 : 1). |
| 1.4.4 | Resize Text | AA | Splněno | Písmo a mezery jsou v `rem`; ověřeno šířkou 640 px (odpovídá 200 % při 1280 px) bez ztráty obsahu. |
| 1.4.5 | Images of Text | AA | Splněno | Text je skutečný text; text na snímcích obrazovky je jen součástí zobrazeného projektu. |
| 1.4.10 | Reflow | AA | Splněno | Při šířce 320 px (400 % při 1280 px) není vodorovný posuvník. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Obrys fokusu má kontrast nejméně 4,31 : 1, okraje tabulky nejméně 4,14 : 1 (požadavek 3 : 1). |
| 1.4.12 | Text Spacing | AA | Splněno | Po přepsání `line-height`, `letter-spacing`, `word-spacing` a mezer odstavců se při 320 px nic neztratí. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Při najetí ani zaostření se nezobrazuje žádný doplňkový obsah. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Ovládacími prvky jsou jen nativní odkazy dostupné klávesami Tab a Enter. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Tab prochází všechny odkazy a opustí stránku, nikde neuvízne. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nemá klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka nemá časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Animace karet trvá 0,6 s a neopakuje se, nic dalšího se samo nepohybuje. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Nic neblikává. |
| 2.4.1 | Bypass Blocks | A | Splněno | Skip link „Přejít na obsah“ přesune další Tab do hlavního obsahu. |
| 2.4.2 | Page Titled | A | Splněno | `<title>` je „Šimon Hora – osobní stránka“. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu: skip link, navigace, e-mail; odpovídá pořadí na stránce. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty odkazů popisují cíl (názvy sekcí a e-mailová adresa). |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web má jen jednu stránku. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy i popisek tabulky popisují svůj obsah. |
| 2.4.7 | Focus Visible | AA | Splněno | `:focus-visible` zobrazuje výrazný obrys. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Na stránce není lepivý ani pevně ukotvený prvek, který by zakryl fokus; skip link je vidět jen při zaostření. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nepoužívá vícebodová ani tahová gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Jen nativní odkazy, které se aktivují až uvolněním ukazatele. |
| 2.5.3 | Label in Name | A | Splněno | Přístupný název každého odkazu je jeho viditelný text. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Nic se neovládá pohybem zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka nemá žádné ovládání tažením. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci jsou vysoké 40 px, e-mail 32 px a všechny jsou širší než 24 px. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | `<html lang="cs">`. |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Cizojazyčné jsou jen vlastní názvy (Kirk Run, Minigame Olympics), ty kritérium vyjímá. |
| 3.2.1 | On Focus | A | Splněno | Zaostření nevyvolá změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou formuláře ani vstupy. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web má jen jednu stránku. |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | Web má jen jednu stránku. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka nenabízí nápovědu opakovanou na více stránkách. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce nejsou formuláře ani vstupy. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou formuláře ani vstupy. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce nejsou formuláře ani vstupy. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Na stránce nejsou formuláře ani vstupy. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Žádný proces nevyžaduje zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nemá přihlašování. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Nativní HTML prvky mají správný název a roli; sekce jsou pojmenované přes `aria-labelledby`. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce nevznikají stavové zprávy. |
