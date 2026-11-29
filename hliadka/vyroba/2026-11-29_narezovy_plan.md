# Hliadka výroby 2026-11-29 · nárezový plán a kontroly

- Oblasť: Ne — grain_check.rb (line_count, line_axes, segments_mm), appliance_checks.rb (axis_state, axis_check, height_verdict, effective_height); STANDARD §10
- Prečítané: NAHLASENE.md, správa 2026-11-22, uvedené úseky grain_check.rb a appliance_checks.rb
- run_all: `LC_ALL=C.UTF-8 ruby tests/run_all.rb` → passed 5450, failed 0 (bez LC_ALL padá načítanie helpera na kódovaní)

## Nálezy
Žiadne.

## Podozrenia
Žiadne.

## Skontrolované bez nálezu
- axis_state: 0, záporné a nil → `:unknown` (nie falošný clash); jedna tolerancia pre verdikt aj filter ponuky.
- height_verdict/effective_height: vyčerpaná výška (osadenie ≥ vnútro) je konflikt, nie „nevieme".
- grain_check segments_mm: degenerovaný kváder → prázdne pole; kreslí sa len overlay, nemení výrobné čísla.
- Kód v oblasti sa od 2026-11-22 nemenil.
- Nepokryté: direction_check.rb, zvyšok validation.rb a appliance_checks.rb (door_split_verdict).
