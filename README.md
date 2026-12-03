# Výtažná zkouška talířových hmoždinek

Webový formulář pro protokoly výtažných zkoušek talířových hmoždinek fischer.
Celá aplikace je jeden soubor `index.html` bez serveru a bez instalace.

## Co umí

- Formulář s oddíly 1–7 podle dnešního protokolu (hlavička, stavba, podklad,
  hmoždinka, měření, přístroj a zpracovatel, fotodokumentace).
- Živý výpočet: z 15 hodnot Fmax se vezme 5 nejnižších,
  **F1 = jejich průměr**, **FRk = 0,6 · F1**.
- Typ hmoždinky ze seznamu automaticky nastaví způsob montáže a typ trnu.
- Průměr vrtáku před a po vrtání je předvyplněn na 8,45 mm.
- Až 8 nepovinných fotek z mobilu, které se zmenší a vloží na 2. stranu.
- Náhled A4 a export do PDF, logo a barvy fischer.

## Ukládání dat

Protokoly se zatím ukládají jen v prohlížeči daného zařízení (`localStorage`).
Pro sdílení mezi techniky je potřeba centrální úložiště, viz návrh v PR.

## Spuštění

Stačí otevřít `index.html` v prohlížeči. Pro hostování lze použít GitHub Pages
(větev `main`, kořenová složka).
