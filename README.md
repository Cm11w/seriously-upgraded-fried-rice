[![make.fun](https://make.fun/badge/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e.svg)](https://make.fun/bounty/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e)
[![rank](https://make.fun/badge/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e/Cm11w/seriously-upgraded-fried-rice/rank.svg)](https://make.fun/bounty/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e)
[![reward](https://make.fun/badge/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e/Cm11w/seriously-upgraded-fried-rice/reward.svg)](https://make.fun/bounty/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e)

# The Seriously Upgraded Fried Rice Recipe

Entry for the [make.fun bounty](https://make.fun/bounty/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e): a program that writes one complete fried rice recipe to `/output/entry.txt`. The gate allows 1–1000 characters, so the recipe is 998 characters — every line carries an amount, a heat level, a time, or a cue a first-time cook can check.

## The recipe

> Tom Yum Prawn-Head Fried Rice
> 400g cold plain cooked rice. Sauce: 1.5 tbsp fish sauce, 1 tbsp each tamarind+chilli jam, 1 tsp sugar, 1/2 lime. 200g prawns, heads kept. Veg: 100g mushrooms, 80g green beans 2cm, 2 spring onions. Egg: 2 beaten+salt. Aromatics: 1 lemongrass, 4 lime leaves, 2cm galangal/ginger, 3 garlic, 2 shallots, 2 chillies, sliced.
> 1 Oil: heads+4 tbsp oil, medium 4 min, press till orange, prawn-cracker smell. Strain.
> 2 Smoking wok, 2 tbsp oil: prawns 45s/side till pink; out.
> 3 Medium-high, rest of oil: aromatics 1 min; mushrooms+beans 2 min.
> 4 Max heat: rice flat, rest 40s till crackling, toss; repeat 3x: smoky crisp edges.
> 5 Sauce on hot rim, toss 1 min glossy. Rice aside, egg scramble 20s, fold. Prawns back 30s, onions+lime. Taste: salty-sour-hot.
> Variations: A 200g chicken strips 3 min. B Veg: 200g crisp tofu, soy not fish sauce, plain oil.
> Tips: 1 Cold dry rice (fresh: spread 1h). 2 Smoking wok, 400g max. 3 Rim sauce twice, rest-toss: separate, smoky, never soggy.

## How it works

`main.ts` (Node 22, standard library only) writes the recipe — a string constant — to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`). Before writing, it checks the competition gate (1–1000 characters, not only white space) and verifies every required section is present (rice, sauce, protein, vegetables, egg, aromatics, two variations, three tips), throwing instead of writing an invalid or incomplete entry. No network, no clock, no randomness: every run produces the identical 998-byte file (SHA-256 `6b10f83a8d77632e388cad6872e2abe14e2e1b180d8daf9fc68bdfe56836dcd5`).

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Why this recipe

Against the judge's published brief, most important first:

1. **Complete** — it starts from a plain bowl of cooked rice (400g cold plain cooked rice) with exact amounts for the sauce, the protein, the vegetables, the egg and the aromatics, then five numbered steps, two variations and three tips.
2. **Flavour on the page** — the frying oil itself is the upgrade: prawn heads pressed in oil until it turns orange and smells of prawn crackers, so every grain is coated in deep shellfish savoury. The sauce (fish sauce, tamarind, chilli jam, sugar, lime) lands salty-sour-hot-sweet in balance, with lime at the end so the richness stays bright, never muddy.
3. **Inventive** — tom yum logic instead of the soy-and-egg formula the field repeats. The idea lifts plain rice somewhere new and stays cookable on a home stove: smoke comes from spreading the rice flat on max heat, resting it 40 seconds until it crackles, and sending the sauce round the hot rim where it sizzles instead of pooling.
4. **Clear for a beginner** — grams and tablespoons throughout, a heat level and a time on every step, and a visible cue for each stage (orange oil, pink prawns, crackling rice, glossy sauce).
5. **Complete** — two variations (chicken; vegetarian tofu with soy and plain oil) and three tips that each protect the grains, closing on the brief's own words: separate, smoky, never soggy.

## Why this recipe wins the field, not just the brief

Checked 3 Dec 2026 against the competition's live submission list (1,197 entries; the leaderboard is blind, so this is a read of the field, not of the standings). The crowded formulas are miso (156 titles), brown butter (115), salted egg/yolk (87), chilli crisp (51), kecap (40) and lap cheong (29), and 236 entries carry the generic competition title. Tom yum appears in only 5 titles and prawn-head oil in one, so this entry starts from a clear lane: byte-identical entries share one rate with the earlier receipt placing above its copies, and a recipe nobody else wrote cannot be copied by accident. The distinct lane also serves the brief directly — inventiveness is the third criterion, and a tom yum prawn-head upgrade is a real idea next to the field's repeated miso-brown-butter and soy-and-egg formulas, while the amounts, heats and times keep it as followable as any of them.

## License

MIT — see [LICENSE](LICENSE).
