# Hliadka výroby 2026-12-29 · VEPO a exporty

- Oblasť: Ut — VEPO a exporty
- Prečítané: hliadka/NAHLASENE.md, SYSTEM/VEPO_KONTRAKT.md, noxun_engine/core/vepo_export.rb (riadky 55–520), hliadka/vyroba/2026-12-22_vepo_exporty.md
- `LC_ALL=C.UTF-8 ruby tests/run_all.rb`: 5450 passed, 0 failed (bez LC_ALL=C.UTF-8 sada v tomto prostredí nenabehne — problém prostredia, nie kódu).
- Hĺbka: cp_export.rb, xlsx_writer.rb, export_prep.rb, production_core.rb a abs_note/merge_numbered v tejto hliadke nečítané.

## Nálezy
Žiadne (0).

## Podozrenia
Žiadne.

## Skontrolované bez nálezu
- Stĺpce, oddeľovač `;`, force_quotes, CRLF: súhlasí s kontraktom.
- Obchodná hrúbka: 17.9→18, 19.15→19, 38.15→38 (zhodné s kontraktom „ostatné zaokrúhliť"); hrúbka ≤ 0 vyradená.
- Kódy hrán `—`/`=` z prítomnosti ABS; rotácia vlákna 'width' vymení rozmery aj dvojice hrán; bez odpočtu ABS.
- validate_row: quantity < 1, nekladné rozmery, chýbajúci materiál sa vyradia s dôvodom.
- Orez názvu na 20 znakov po hranici tokenu (sonda: `Polica 2 3 4 5 6 7 10`→`Polica 2 3 4 5 6 7`, `Polička pod televízorom veľká`→`Polička pod`), skratky a združenie `Bok LP s1 s2`.
- dedup názvov súborov, slug projektu (rezervované mená Windows).
