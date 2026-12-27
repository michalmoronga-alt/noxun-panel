# Hliadka výroby 2026-12-27 · nárezový plán a kontroly

- Oblasť: Ne — core/appliance_checks.rb (context, door_split_verdict, split_range), core/grain_check.rb r. 1–140, core/direction_check.rb (len prehľad funkcií); STANDARD §10
- Prečítané: NAHLASENE.md, správa 2026-12-20, appliance_checks.rb (r. 1–95, 355–425), grain_check.rb (r. 1–140), direction_check.rb (grep)
- run_all: `LC_ALL=C.UTF-8 ruby tests/run_all.rb` → passed 5450, failed 0 (bez LC_ALL=C.UTF-8 padá loader na US-ASCII — vlastnosť prostredia)

## Nálezy
Žiadne.

## Podozrenia
Žiadne.

## Skontrolované bez nálezu
- appliance_checks: vnútorná šírka = width − 2·t, výška/hĺbka z Construction; pasmo delenia čiel [D+10, D+G−s−10] a prepočet na súradnice niky (z_lo, osadenie) sú konzistentné s hlavičkou; prázdne/nil vstupy → unknown/na, nie výnimka.
- grain_check: smer len zo snapshotu, 'none' sa preskočí, degenerovaný kvádr → prázdne úsečky; je to len overlay, bez vplyvu na výrobné čísla.
- direction_check: len vizuálny overlay, bez výpočtu rozmerov.
- Kód pluginu sa od poslednej hliadky nemenil.
- Nepokryté: zvyšok validation.rb mimo r. 540–700.
