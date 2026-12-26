# Hliadka výroby 2026-12-26 · konštrukcia (výpočty) · So
Prečítané: core/units.rb, core/dim_series.rb (časť), modules/fronts.rb (resolve_layout, panels_for, validate_layout!, box_desc), modules/shelves.rb, STANDARD §5.3 (výťah), tests/pure/test_fronts_gaps.rb (hlavička); grep core/front_profiles.rb.
run_all: 5450 passed, 0 failed (treba LANG=C.UTF-8, inak helper.rb padne na US-ASCII — prostredie, nie kód).

## Nálezy
Žiadne.

## Podozrenia
Žiadne.

## Skontrolované bez nálezu
- units.rb: konverzia ×25.4 len na hranici kreslenia, správny smer.
- fronts.rb: výška auto čiel = (otvor − gap_top − gap_bottom − (n−1)·gap − fixné)/auto_count; sonda (720 mm otvor, 1 fixné 100 + 2 auto) dala 305/305 mm, súčet sedí s otvorom.
- Šírka krídel 2/3/4: (otvor − (n−1)·gap)/n, validácia MIN_AUTO zhodná s výpočtom.
- Zaokrúhlenie: prod.length/width len round(2) pri deskriptore; bounds nezaokrúhlené (zámer).
- shelves.rb: gap=(svetlo − n·hrúbka)/(n+1), clamp 0..6, záporné/nadmerné počty ošetrené.
- dim_series.to_mm: čiarka nie je desatinná, nečíselné/bool/nil → nil, rozsah MIN/MAX.
- Nepokryté (limit rozpočtu): core/construction.rb (2354 r.), zone_tree.rb, zones.rb, cabinet_types.rb do hĺbky.
