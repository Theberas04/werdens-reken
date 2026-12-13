# Werdens Reken

> Rekenbladen en gegevens — het Excel-alternatief van Werdens OS.

**Werdens Reken** is het spreadsheetprogramma van **Werdens Media**, onderdeel van
**Werdens OS**. Het opent en bewaart Excel-werkboeken (`.xlsx`), rekent met formules en
functies, maakt draaitabellen en grafieken, en exporteert naar PDF. De interface is
Nederlandstalig.

## Wat het is

Een native desktop-app (Rust + egui) met een Excel-achtig venster: titelbalk met werkbalk, lint,
formulebalk, werkbladraster, bladtabbladen en statusbalk. Alles wat de app kan, is ook via de
opdrachtregel en via een AI-agent aan te sturen.

Het is een fork van [GridCraft](https://github.com/storytold/gridcraft) (Apache-2.0, © de
GridCraft-bijdragers), afgetakt van commit `607466faeaf4303b6c1f81481f7290665e64154d`. De engine
en het bestandsformaat zijn **ongewijzigd**; alleen naam, huisstijl, koppelingen en packaging zijn
van Werdens Media. Zie [ATTRIBUTION.md](ATTRIBUTION.md) voor de volledige herkomst en licenties.

## Status

De app is nog **alpha** — upstream meldt zelf dat de spreadsheetfuncties nog niet klaar zijn voor
dagelijks werk. Daarom staat **LibreOffice** standaard naast de Werdens-apps op Werdens OS, tot de
forks stabiel zijn.

## Bouwen

```bash
cargo build -p werdensreken --release
```

Op Debian/Ubuntu zijn `pkg-config`, `libasound2-dev` en een C/C++-compiler nodig.

## Huisstijl

Het icoon en het woordmerk zijn eigen werk van Werdens Media, getraceerd uit het Werdens
Media-logo, en worden gegenereerd met `tools/make_brand.py`. De rebrand zelf is reproduceerbaar
met `tools/rebrand.py` (idempotent).

## Licentie

MIT OR Apache-2.0. De eigen huisstijl is van Werdens Media; de rest van de code en assets komt van
GridCraft — zie [ATTRIBUTION.md](ATTRIBUTION.md).
