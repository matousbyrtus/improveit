# Plán projektu ImproveIT

Tento dokument popisuje současnou představu o projektu. Není definitivní; pokud se při vývoji najde vhodnější technické řešení, zapíše se sem se zdůvodněním.

## 1. Cíl

Webová aplikace na pomezí výukové pomůcky a jednoduché 3D hry. Ne statický model místnosti, ale interaktivní prostředí, ve kterém se dá chodit a zkoumat jednotlivé prvky síťové učebny.

Cílová skupina: studenti, kteří se zatím příliš neorientují v síťových zařízeních, kabeláži a vybavení síťové laboratoře.

## 2. Funkcionalita

### První fáze (jádro)

- Pohyb po učebně z pohledu první osoby, ovládání WASD + myš.
- Kolize s podlahou, stěnami, nábytkem a zařízením.
- Klik na zařízení → informační panel (název, model, funkce, další údaje).
- Klik na konkrétní port (Ethernet, Console, USB, napájení…) → informace o funkci a použití portu.
- Klik na kabel → zvýraznění celé trasy kabelu a obou koncových portů; odkud–kam vede.

### Později

- Výukové úkoly (např. „Najdi Console port“, „Zjisti, kam vede tento kabel“, „Vyber správný port pro připojení zařízení“), kontrola odpovědí.
- Navigace a nápověda.

## 3. Předloha

Nechceme smyšlenou učebnu, ale co nejvěrnější podobu skutečné síťové učebny ve škole.

K dispozici již jsou:

- rozměry učebny,
- rozměry a umístění nábytku, měření racků a dalšího vybavení,
- fotografie místností a detailů,
- rozmístění síťových zařízení.

Důležitá je vizuální přesnost síťových prvků: switche, routery, racky, patch panely, porty, konektory, kabeláž.

## 4. Technologie

### Vybrané

- **Babylon.js** – 3D engine: vykreslování scény, kamera, pohyb, kolize, picking (klikání na objekty), materiály, zvýrazňování objektů, PBR materiály, načítání modelů z Blenderu.
- **Blender** – tvorba 3D modelů, export GLB/glTF.
- **JavaScript** – logika aplikace a interakcí.
- **HTML/CSS** – rozhraní, informační panely, menu, výukové prvky.
- **Vite** – vývojový server a build.
- **GLB/glTF** – výměnný formát modelů.
- **Git/GitHub** – verzování a spolupráce.

### Zvažované a zamítnuté alternativy

Zvažovány byly Three.js, PlayCanvas, A-Frame a Unity. Babylon.js je zatím nejlepší kompromis mezi funkcionalitou, flexibilitou a náročností vývoje — finálně se potvrdí po ověření na prototypu.

### Poznámka k modelování

Blender je pro oba autory časově i mentálně náročný. Pracovní představa je dělat v Blenderu hlavní a hrubé věci včetně finálního sestavení, jednoduché tvary rychleji v CAD programu (Fusion, AutoCAD). Kombinace CAD → Blender → GLB je technicky možná (CAD export STEP/OBJ/FBX do Blenderu), ale ověřená není — viz otevřené otázky.

## 5. Technické zásady

- Měřítko: 1 jednotka v Blenderu = 1 metr v Babylon.js; scéna se modeluje v životní velikosti.
- Konzistentní měřítko a orientace os.
- Interaktivní objekty mít už v Blenderu samostatné a pojmenované: `switch_01`, `router_01`, `rack_01`, `pc_01`, `cable_001`, `port_console_01`, `port_eth_01`…
- Názvy objektů slouží v JavaScriptu k identifikaci a přiřazení funkcí.
- Data o zařízeních, portech a kabeláži oddělená od geometrie, ideálně v JSON (`devices.json`, `ports.json`, `cables.json`).
- Malé porty mají pro klikání neviditelné hitboxy. Porty jsou v běžném rozlišení pár pixelů, proto se vybírají zblízka (přibližováním), ne od dveří.
- Modulární JavaScript, ne jeden velký soubor.
- Výkon běžných školních počítačů je hlavní omezení.
- Žádný backend, pokud skutečně nebude potřeba (žádné přihlašování, ukládání výsledků, sdílení dat).
- Vždy nejprve ověřit menší funkční celek a potom rozšiřovat.

### Metadata kabelu

ID, typ, barva, počáteční zařízení, počáteční port, koncové zařízení, koncový port, geometrie a trasa.

### Výkon a grafika

Cíl: realistické materiály (plast, kov, guma), detailní modely zařízení, čitelné popisky portů, korektní konektory a LED, kvalitní osvětlení a stíny, správné proporce.

Různé úrovně detailu (LOD): vysoký detail u interaktivních zařízení, střední u nábytku, nízký u dekorací a vzdálených objektů. Optimalizace modelů, textur a osvětlení.

Cílem je provoz na školních počítačích bez dedikované (nebo jen velmi slabé) grafiky — aplikaci si studenti mohou spustit odkudkoli z vlastní domény.

## 6. Fáze vývoje

### Fáze 1 – Technický prototyp (aktuální priorita)

Cílem je ověřit technologii na malém celku dřív, než se modeluje celá učebna.

- Založit projekt pomocí Vite, nainstalovat Babylon.js.
- Základní 3D scéna, jednoduchá testovací místnost.
- First-person kamera, pohyb WASD + myš, základní kolize.
- Testovací switch v Blenderu → export GLB → načtení v Babylon.js.
- Klikání na switch a na jednotlivé porty, změna materiálu při kliknutí.
- Ověření výkonu na běžném školním počítači.

### Fáze 2 – Modelování skutečné učebny

Přesný model místnosti, stoly, racky, vybavení; detailní modely síťových zařízení; rozmístění podle reálných měření; materiály a textury.

### Fáze 3 – Interaktivita

Informační panely, interaktivní porty, data o zařízeních, zvýrazňování kabeláže, propojení s JSON daty.

### Fáze 4 – Výukové funkce

Úkoly pro studenty, nápověda, výběr správných portů, kontrola odpovědí, další scénáře.

### Fáze 5 – Optimalizace a nasazení

Optimalizace modelů, textur a osvětlení; testování na různých počítačích a prohlížečích; build a nasazení na školní server.

## 7. Navrhovaná struktura projektu

Návrh, může se změnit podle potřeb.

```
ImproveIT/
├── public/
│   ├── models/          classroom.glb, switch_01.glb, …
│   └── textures/
├── src/
│   ├── main.js
│   ├── scene.js
│   ├── camera.js
│   ├── movement.js
│   ├── collision.js
│   ├── interactions.js
│   ├── devices.js
│   ├── cables.js
│   ├── interface.js
│   ├── data/            devices.json, ports.json, cables.json
│   └── style.css
├── index.html
├── package.json
└── README.md
```

## 8. Otevřené otázky

- **Babylon.js** – potvrdit nebo vyvrátit na prototypu (Fáze 1).
- **Blender vs. CAD** – zda a jak kombinovat: které prvky tvořit v CAD (Fusion/AutoCAD) a jak je předat do Blenderu a odtud do GLB. Ověřit na jednom objektu (např. rack nebo stůl) dřív, než se podle toho zahájí modelování celé učebny.
- **Cílový hardware** – přesná konfigurace školních PC (grafická karta) není známa. Rozhoduje o rozsahu světel, stínů a textur.
- **Rozsah dat** – kolik zařízení, portů a kabelů má reálná učebna a kolik z nich má být interaktivních.
- **Forma měření** – mít rozměry v číselné tabulce (ideálně stejné jednotky a souřadný systém jako scéna), nejen na papíře a na fotkách.
- **Ovládání** – jen desktop (klávesnice + myš); mobily a tablety se neřeší.
