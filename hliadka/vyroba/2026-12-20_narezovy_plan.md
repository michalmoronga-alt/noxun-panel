# Hliadka výroby 2026-12-20 · nárezový plán a kontroly

- Oblasť: Ne — core/validation.rb (r. 540–700: check_oversize, invalid_dims, layout settings), core/sheet_layout.rb (purchase_rect, fits_rect?, rotation_allowed?, fit_one?); STANDARD §10
- Prečítané: NAHLASENE.md, POSLEDNE_VYROBA.md, správa 2026-12-13, validation.rb r. 540–700, sheet_layout.rb r. 100–170 + fit_one?
- run_all: `LC_ALL=C.UTF-8 ruby tests/run_all.rb` → passed 5450, failed 0 (bez LC_ALL=C.UTF-8 loader testov padá na kódovaní US-ASCII — vlastnosť prostredia, nie kódu)

## Nálezy
Žiadne.

## Podozrenia
Žiadne.

## Skontrolované bez nálezu
- check_oversize: jedna príprava s plánom (purchase_rect + fits_rect?), invalid_params nehlási falošný dielec, fallback/UNI bez formátu = bez nálezu, duplák hodnotený cez zdroj — v súlade s §10.
- Otáčanie: len dielec bez smeru dekoru (rotation_allowed?), plán neotáča — súlad s §10.
- invalid_dims: nula, záporné, nečíslo, rozmer zaokrúhlený na 0 → samostatný RED.
- fits_rect?: nil/NaN/zlá dĺžka usable → false, nie výnimka; tolerancia `tol` v fit_one?.
- Nastavenia orezu: seed_fallback/unreadable/repaired → ORANGE priznanie.
- Kód pluginu sa od main z 2026-10-27 nemenil.
- Nepokryté: direction_check.rb, grain_check.rb, appliance_checks.rb, zvyšok validation.rb.
