# ImproveIT — interaktivní 3D síťová učebna

Webová výuková aplikace pro první seznámení se síťovými zařízeními, kabeláží a vybavením síťové laboratoře. Uživatel se pohybuje v 3D modelu skutečné síťové učebny naší školy, kliká na zařízení, porty a kabely a čte o nich informace.

Projekt vznikl jako školní projekt pro učitele počítačových sítí Ing. Jakuba Koláře. Autory jsou Matouš Byrtus a Viktor Gajda (viz přispěvatelé repozitáře).

**Stav:** příprava technického prototypu (Fáze 1). Žádný funkční kód zatím v repozitáři není.

## Rychlý přehled

| Oblast | Volba |
|---|---|
| 3D engine | Babylon.js (kandidát, čeká na ověření v prototypu) |
| 3D modely | Blender → export GLB/glTF |
| Jazyk | JavaScript |
| UI | HTML/CSS |
| Build | Vite |
| Verzování | Git / GitHub |
| Hosting | statické soubory na školním webovém serveru (vlastní doména), bez backendu |
| Cílová platforma | desktop — klávesnice a myš (mobily a tablety se neřeší) |

Podrobný plán, fáze vývoje, struktura projektu a otevřené otázky jsou v [docs/PLAN.md](docs/PLAN.md).

## Struktura repozitáře

```
docs/PLAN.md   – plán projektu, fáze, technické zásady, otevřené otázky
```
