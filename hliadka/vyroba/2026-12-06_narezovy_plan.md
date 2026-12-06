# Hliadka výroby 2026-12-06 · nárezový plán a kontroly

- Oblasť: Ne — core/sheet_layout.rb (compute, purchase_rect, fits_rect?, unplaced_reason, prepare_rect, purchase_material); STANDARD §10
- Prečítané: NAHLASENE.md, správa 2026-11-29, sheet_layout.rb r. 1–200 a 434–544, STANDARD §10
- run_all: `LC_ALL=C.UTF-8 ruby tests/run_all.rb` → passed 5450, failed 0 (bez LC_ALL padá načítanie helpera na kódovaní)

## Nálezy
Žiadne.

## Podozrenia
Žiadne.

## Skontrolované bez nálezu
- prepare_rect: pridávok duplaku sa pripočíta až po zaokrúhlení (2× na rozmer), počet = quantity × multiplier; chýbajúca väzba duplaku sa nedomýšľa.
- fits_rect?/unplaced_reason: plán neotáča, Kontrola otáča len dielec bez smeru dekoru — zhodné s §10 „Otáča sa len dielec bez smeru dekoru"; nulová/záporná použiteľná plocha → false, nie výnimka.
- purchase_material: multiplier < 2 alebo prázdny zdroj → nie duplák; prázdny material → nil (bez tichého priradenia).
- Kód v core/ sa od 2026-10-11 nemenil.
- Nepokryté: sheet_layout.rb r. 200–434 a 544+ (pásové rozloženie), direction_check.rb, zvyšok validation.rb.
