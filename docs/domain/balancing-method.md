# FredoGelato domain specification (draft)

Status: **Phase 0 draft — blocked on author confirmation**

Notebook: `FredoGelato` (`f2ece1f6-b7a8-4624-a499-254beab48a40`)

Sources: `Gelato_Book_Part_1.pdf` (`0fb5fe75-3c66-4ef5-8342-23c1156b6a1b`) and `Gelato_Book_Part_2.pdf` (`1521e383-b8ab-4613-ba5e-ad05cab80319`)

This specification was extracted through the NotebookLM MCP server on 2026-07-19. It deliberately preserves conflicts and printed arithmetic rather than silently correcting the source. The structured tables in `data/` are provisional reference data, not engine constants, until the questions in `open-questions.md` are resolved.

## Citation and traceability limits

NotebookLM returned printed page numbers and headings for the values below. Only the first sugar query returned MCP citation objects and excerpts; many later queries returned page-level references but empty `citations`/`references` arrays. The raw-content endpoint exposed OCR text for Part 1, which corroborated the master tables and examples. Part 2 was exposed as image URLs without OCR text, so its page references currently rely on NotebookLM's visual answer and require manual verification before engine use. No page, heading, or identifier has been invented.

## Units and normalization

- The source normally balances a `1,000 g` recipe. Percent values therefore equal grams per kilogram divided by ten.
- Ingredient composition is expressed as a mass percentage.
- PAC and POD are additive, relative values calculated from grams of contributing sugar or another explicitly assigned ingredient.
- Rounding behavior is not stated consistently. Worked examples commonly round ingredient weights to convenient 5 g or 10 g increments and sometimes contain arithmetic errors.
- `null` in the extracted data means the source did not expose a value; it never means zero.

## Balancing dimensions

| Dimension | Source definition or calculation | Citation |
| --- | --- | --- |
| Fat | Sum `ingredient grams × fat fraction`; used for structure, flavor, and control of ice crystals | Part 1, pp. 4, 7, 18 and worked examples pp. 32–36 |
| Added/fruit sugars | Sum sugar solids contributed by ingredients, excluding lactose when the source treats lactose separately | Part 1, p. 7, “General parameters Gelato mix”; p. 18, “PAC and POD Value” |
| Lactose | Sum `ingredient grams × lactose fraction`; balanced independently, normally to 40–60 g/kg and typically 50 g/kg | Part 1, pp. 18, 33, “Lactose balancing” |
| Proteins | Sum `ingredient grams × protein fraction` | Part 1, p. 7 and p. 18 |
| Other solids | Non-fat, non-sugar, non-lactose, non-protein solids; examples include fiber, stabilizer, and inulin, but the source does not provide a complete allocation rule | Part 1, p. 7; p. 97, “Inulin” |
| Total solids | `fat + sugars + lactose + proteins + other solids` | Part 1, p. 7, “General parameters Gelato mix” |
| Water | `100% − total solids %` | Part 1, p. 7; alternate 55–60% wording at p. 4 |
| PAC | Sum `contributing grams × PAC coefficient per gram`; controls softness/freezing-point depression | Part 1, pp. 4, 18, 34–35 |
| POD | Sum `contributing grams × POD coefficient per gram`; represents relative sweetness | Part 1, pp. 4, 18 |
| Air/overrun | The source prints `(volume of mixture − volume of gelato) / volume of gelato × 100` | Part 1, p. 13, “Calculation overrun” |

The overrun formula as printed would normally produce a negative value when gelato volume grows, which conflicts with the source's positive artisan and industrial ranges. It is therefore quarantined pending confirmation rather than “corrected” from outside knowledge.

The prompt uses “milk proteins/MSNF” as if they may be one dimension, while the book's general table exposes `Proteins` and `Other solids`, not a fully defined MSNF field. The engine model cannot merge or split these until the intended interpretation is confirmed.

## General targets

The Part 1 general table gives fat 7–12%, sugars 16–23%, lactose 4–6%, proteins 3–5%, other solids 0.5–7%, total solids 40–44%, and water 60–56% (equivalent ordered range 56–60%). [Part 1, p. 7, “General parameters Gelato mix”]

Milk-base worked pages instead state fat 80–120 g/kg (8–12%). [Part 1, p. 32, “Fior di latte — Fats and lactose”] Both are retained in `targets.json`.

Service PAC for the general/milk method is 270–300 for scoop and 310–340 for spatula. [Part 1, p. 34, “2 PAC”]

Family-specific values and contradictions are recorded without precedence in `data/targets.json`.

## PAC and POD

For an ingredient `i` with contributing mass `mᵢ`:

```text
PAC_total = Σ(mᵢ × PACᵢ)
POD_total = Σ(mᵢ × PODᵢ)
```

The master table provides sucrose/saccarose, caramel, dextrose, fructose, lactose, dry glucose syrup 38–42 DE, and honey. [Part 1, p. 18, “PAC and POD Value”] Part 2 adds coconut sugar. Values are in `data/sugars.json`.

The book treats lactose already present in dairy as part of PAC. Fruit sugar PAC is also removed from the desired PAC before choosing added sugars. Salt is assigned PAC 4 per gram in the salted examples even though it is not a sugar. [Part 1, pp. 34, 40, 50, 77]

No general POD target range was found. POD can be calculated for entries with a known coefficient, but pass/fail sweetness validation needs a product decision or another authoritative source statement.

## Milk-base balancing algorithm

The source's repeated order is fat → lactose → PAC/sugars → fixed parameters → final mass correction. [Part 1, pp. 32–36]

```text
input: desired family, 1,000 g nominal batch, service style, chosen flavor ingredients

1. Choose target fat.
   For a basic milk recipe, begin with 500–600 g whole milk.
   Calculate fat already present.
   Add cream, egg yolk, nut paste, cheese, cocoa/chocolate, or butter to fill
   the remaining fat according to the family rules.

2. Choose lactose, normally 50 g/kg within a 40–60 g/kg range.
   Calculate lactose already present in dairy/chocolate/yogurt.
   Fill the difference with SMP using source SMP lactose = 55%.

3. Choose target PAC from family and service style.
   Subtract PAC from lactose.
   For fruit, also subtract PAC from fruit sugars.
   Choose sucrose/saccarose to set sweetness.
   Add dry glucose syrup 38–42 DE where the family permits it.
   Account for other explicit PAC sources such as honey, caramel, or salt.
   Fill remaining PAC with dextrose.

4. Add fixed parameters.
   Typical milk stabilizer mix is 5–15 g/kg; the examples use 15 g.
   Basic recipes usually add 1 g salt; salted recipes use more.

5. Complete nominal mass.
   The source adjusts milk when the difference is small (reported threshold
   approximately 80 g) and water when a large amount is missing or the family
   avoids milk. Several examples finish at 1,001 g or contain correction errors.
```

The procedure does not explicitly “set proteins” as a separate optimization step. Protein is a validation dimension affected by dairy/cheese/yogurt choices. Automatically correcting protein or total solids is an engine-assistance design decision, not a source-backed step.

## Family rules

### Nut gelato

The salted-pistachio example targets 90 g fat (9%), uses nut paste plus cream, avoids milk to protect nut flavor, and completes with water. It avoids glucose syrup because the recipe is described as rich in starch/fiber and finishes PAC with dextrose. [Part 1, pp. 48–51]

### Cocoa and chocolate

The Part 1 classic-cocoa example targets 100 g fat and PAC 340, uses fructose for softness, and calls for high heat to act on cocoa fiber. [Part 1, pp. 64–67] Part 2 separates white chocolate from dark/vegan chocolate. White chocolate uses milk-style PAC and glucose syrup; dark/vegan chocolate gives fat 8–14%, total solids 43–50%, and PAC 370–420. [Part 2, pp. 130–140]

### Cheese

Cheese recipes must account for fat, lactose, and high protein. The source says not to exceed 800 g in the initial fat/milk step, avoids glucose syrup for protein/fiber-rich cheese, and adds lemon only after pasteurization. [Part 1, pp. 46, 54–57]

### Fruit with milk

Target fat is 6–9%; 250–300 g milk/kg is reported. Acid fruit PAC is 280–320 and pulp-fruit PAC is 330–380, with a conflicting handwritten pulp note of 350–380. Acid-fruit recipes retain glucose syrup for solids/texture; pulp-fruit recipes omit it because of fiber. Fruit is not pasteurized with the dairy base, especially for acid fruits. [Part 1, pp. 71, 74, 76–79]

### Fruit sorbet

The source gives total sugar solids 24–32%. PAC depends on fiber class: acid juice 330–350, medium fiber 350–380, high fiber 380–400. The procedure is fruit PAC → target PAC remaining → sucrose for sweetness → glucose syrup where permitted → dextrose → stabilizer/inulin → water to 1,000 g. [Part 1, pp. 96–105]

### Yogurt

Targets are fat 2–5%, total solids 40–42%, and general PAC 270–340; another table gives scoop 280–320 and spatula 330–360. Protein must not exceed the general 5% maximum. Whole-yogurt dosage is 550–700 g/kg and Greek-yogurt dosage 350–450 g/kg. [Part 2, pp. 114–126]

### Unbalanced/classic base

The source describes an 800 g base to be completed with 200 g flavoring, with fat 3–4% and PAC 270–340. Its worked example conflicts internally on milk, cream, lactose, total mass, and dextrose. [Part 2, pp. 144–147]

### Rice and infusions

Rice paste dosage is 300–350 g/kg (black Venus rice 200–250 g/kg); stabilizer is reduced by 50%, and paste is added at the end of freezing for 1–2 minutes. [Part 2, pp. 155–156]

Milk infusions use 7–9% fat and PAC 270–340; sorbet infusions use PAC 340–380. Hot infusion water is 90°C, cold infusion lasts 1–4 days, inulin is 1–2%, and sorbet vegetable protein is 0.5–1%. [Part 2, pp. 161–167]

## Production guidance

These values are guidance, not balancing inputs:

- Low pasteurization: 65°C for 30 minutes. Average: 72°C for 10–15 minutes. High is conflicting: 85°C for about 5 seconds, 82°C for 5 seconds, or 85°C for 1 minute. [Part 1, pp. 22, 24–25, 42]
- Cool rapidly to 4°C and avoid prolonged time between 20°C and 40°C. [Part 1, pp. 22, 24–25, 46]
- Aging is optional and reported as about 6 hours or 4–6 hours refrigerated. [Part 1, pp. 23, 25]
- Air incorporation is primarily +4°C to −2°C and continues to about −4°C; extraction is −9°C to −10°C. [Part 1, pp. 12, 25, 27–28, 41, 46]
- Combine-machine cycle: 7–10 minutes. [Part 1, p. 44]
- Blast chilling conflicts between 5 and 3 minutes at −35°C. [Part 1, pp. 23, 25, 28]
- Display/serving: −12°C to −14°C. [Part 1, pp. 23, 34]
- Artisan overrun 25–40%; industrial overrun 80–120%. [Part 1, p. 13]
- Pasteurized base: at most 72 hours at +4°C. The text also reports three weeks of good frozen texture and a three-month frozen shelf life at display/storage temperature. [Part 1, pp. 22–24, 42]
- Family exceptions include egg yolk at 80°C, cocoa powder at 80–85°C, yogurt at 60°C, and sorbet cold process with 40–50°C water to dissolve sugars. These overlap with a conflicting Part 2 pasteurization summary. [Part 1, pp. 21, 47/67, 97; Part 2, p. 211]

Exact conflicts requiring precedence are enumerated in `open-questions.md`.

## Engine contract proposed for Phase 2

The pure engine should accept explicitly unit-tagged recipe lines, ingredient composition records, a selected family target record, and a conflict-resolution version. It should return unrounded raw values plus a separately rounded presentation:

```text
calculate(recipe, referenceVersion) -> {
  batchGrams,
  componentsGrams: { fat, sugars, lactose, protein, otherSolids, totalSolids, water },
  componentsPercent,
  pac,
  pod,
  checks: [{ dimension, actual, target, status, explanation, citations }],
  warnings
}

suggest(partialRecipe, target, allowedIngredients, constraints) -> {
  candidates: [{ adjustments, projectedResult, explanation }],
  infeasibilities,
  warnings
}
```

The implementation must be deterministic and side-effect-free. It must not silently select among candidate source values, correct printed examples, or treat missing composition as zero. The worked examples in `worked-examples.json` are test fixtures only after their expected-value policy and rounding rules are confirmed.
