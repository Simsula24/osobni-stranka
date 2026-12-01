# Šimon Hora – osobní stránka

Jednoduchá přístupná osobní stránka v HTML a CSS: o mně, projekty, dovednosti a kontakt.

Nasazená verze: https://simsula24.github.io/osobni-stranka/

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| Šířka okna (`min-width` 40em, 60em, 80em) | Navigace přejde ze sloupce do řádku a projekty do dvou a tří sloupců, aby se využilo dostupné místo bez vodorovného posouvání. |
| `prefers-color-scheme: dark` | Barvy v proměnných i posuvníky se přepnou na tmavé schéma, aby stránka respektovala nastavení uživatele a neoslňovala. |
| `prefers-contrast: more` | Text a odkazy mají kontrast na úrovni AAA, okraje jsou silnější a přechod na pozadí zmizí, aby byl obsah lépe čitelný. |
| `prefers-reduced-motion: reduce` | Vypne se animace karet, přechod odkazů i plynulé rolování, protože pohyb může některým lidem vadit. |
| `prefers-reduced-transparency: reduce` | Karty dostanou plné pozadí bez rozostření, aby průhlednost neztěžovala čtení. |
| `forced-colors: active` | Okraje a fokus používají systémové barvy, aby zůstaly vidět ve vysokém kontrastu Windows. |
| Kombinace `prefers-color-scheme: dark` a `prefers-contrast: more` | Černé pozadí, bílý text a světle žluté odkazy dají v tmavém režimu nejvyšší kontrast. |
