# Hliadka výroby 2026-12-13 · nárezový plán a kontroly

- Oblasť: Ne — core/sheet_layout.rb (r. 200–760: price_basis/price_reasons, normalize_params, frame, sane_input?, collect_row, material_result, mixed_thickness!, pack); STANDARD §10
- Prečítané: NAHLASENE.md, správa 2026-12-06, sheet_layout.rb r. 200–760
- run_all: `LC_ALL=C.UTF-8 ruby tests/run_all.rb` → passed 5450, failed 0

## Nálezy
Žiadne.

## Podozrenia
Žiadne.

## Skontrolované bez nálezu
- frame: orez 0 pre NO_TRIM typy, použiteľná plocha = formát − 2×orez; poradie dvojice sa nenormalizuje (sheet_size[0] = smer dekoru).
- normalize_params/nonneg_f: nil/záporné/NaN/Infinity/nečíselné → neplatný parameter, nie ticho 0; invalid → plán sa nerozkladá.
- sane_input?: nekonečné rozmery vrátane reťazca „1e400" vyradené.
- collect_row: zlúčenie riadkov podľa [key_text, l, w]; count sa sčítava, nič sa nezahadzuje.
- price_reasons: cena z plánu len pri úplnom, spoľahlivom pláne (upper_bound); pri neistote bezpečný pád na odhad z m², nie 0 €.
- mixed_thickness!: rôzne obchodné hrúbky v materiáli → thickness_conflict.
- pack: prerez len medzi dielcami/pásmi, nie pri orezanom okraji; tolerancia `tol`.
- Kód pluginu sa od 2026-10-27 (posledný main) nemenil.
- Nepokryté: direction_check.rb, grain_check.rb, appliance_checks.rb, validation.rb.
