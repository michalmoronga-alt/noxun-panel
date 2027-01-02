# Hliadka výroby 2027-01-02 · konštrukcia (výpočty) · So
Prečítané: core/zones.rb, core/zone_tree.rb (split_boxes, resolve_fields, validate_split!, validate_shelves!, divider_desc, add_shelves), grep cabinet_types.rb.
run_all: 5450 passed, 0 failed (s LANG=C.UTF-8; bez neho helper.rb padne na US-ASCII — prostredie, nie kód).

## Nálezy
Žiadne.

## Podozrenia
Žiadne.

## Skontrolované bez nálezu
- resolve_fields: sonda 2× zamknuté 500 v spane 600 → [291, 291] (súčet + priečka = 600); 3 nezamknuté v 864 → 3×276; span 0 → nuly bez výnimky (zachytí validate_split!).
- split_boxes: kumulatívna poloha x/z zohľadňuje hrúbku priečky, polia + priečky = span.
- validate_split!/validate_shelves!: tolerancia 0,01, minimum polí a políc konzistentné s výpočtom.
- divider_desc/add_shelves: prod rozmery = box (r2), plytká zóna hlási warning, nie ticho.
- zones.rb: ghost len vizualizácia, manufactured:false, mimo kusovníka.
- Nepokryté: core/construction.rb do hĺbky, front_profiles.rb. Kód pluginu sa od 2026-10-11 nezmenil.
