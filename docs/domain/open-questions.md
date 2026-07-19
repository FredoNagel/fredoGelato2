# Open questions and blockers

Status: **blocking engine implementation**

Phase 0 found enough source material to define the method, but not enough unambiguous data to build a trustworthy engine. Please answer the decision questions below before Phase 1 scaffolding or Phase 2 math begins. Recommended defaults are proposals, not assumptions already applied.

## A. Source authority and arithmetic (highest priority)

1. When the master theory/table, a chapter rule, a worked example, and a handwritten note disagree, what is the precedence? Recommended: printed chapter-specific rule → printed master table → worked recipe intent → handwritten note, while treating worked-example arithmetic as fixtures only after correction approval.
2. Should the engine reproduce the book's printed rounded/error-containing outputs, or use mathematically correct results from the printed inputs and coefficients? Recommended: correct math with unrounded internal values; preserve the printed result as a documented comparison and require an explicit tolerance per fixture.
3. What rounding policy should suggestions use: nearest gram, nearest 5 g, or source-style convenient rounding? Should ingredient corrections trigger a complete recalculation of fat/lactose/PAC? Recommended: retain full precision internally, display one decimal where useful, suggest whole grams, and always recalculate after corrections.
4. Can you manually verify the indicated Part 2 pages or provide corrected table values? `Gelato_Book_Part_2.pdf` is image-only through the MCP raw-content endpoint, and NotebookLM returned page references without citation objects.

## B. Specific domain conflicts

5. General/milk fat: use 7–12% (Part 1 p. 7) or 8–12% (p. 32)? Recommended: 7–12% for the broad general family and 8–12% for explicit milk-base balancing.
6. Water: use 56–60% (Part 1 p. 7) or 55–60% (p. 4)?
7. Whole-milk protein: 3% in the p. 18 table or 3.5% in the p. 10 prose? Should ingredient compositions be fixed book defaults or user-editable product-label variants?
8. Cream: should the built-in ingredient be 35% fat/3% lactose (worked examples), or should 38% and 44% be separate variants?
9. Cream cheese: composition table 31% fat/2% lactose/11% protein or worked example 30% fat/3% lactose?
10. Fruit-sugar semantics: do strawberry 8%, lemon 6%, and similar fruit-table values represent total sugars or fructose specifically? The PAC examples treat them as fructose at PAC 1.85.
11. Pulp fruit PAC: 330–380 (Part 1 p. 74) or handwritten 350–380 (p. 18)?
12. Sorbet terminology: should the requested “acid ~280–320 / pulp ~330–380” be used only for fruit-with-milk, while pure sorbet uses acid 330–350 / medium fiber 350–380 / high fiber 380–400 as the source extraction indicates?
13. Yogurt PAC: general 270–340 or service-specific scoop 280–320 and spatula 330–360? Are 350 PAC worked examples intentional exceptions?
14. Dark chocolate: fat 8–14% and solids 43–50% (Part 2 p. 132), or handwritten fat 8–10% and solids 44–50% (p. 133)?
15. White chocolate sugar: 50% in the composition prose (Part 2 p. 130) or 55% in the worked PAC calculation (p. 135)?
16. Honey: do PAC 1.5 and POD 1.2 apply per gram of whole honey or per gram of its 80% sugar solids? The worked example applies PAC per gram of honey.
17. Salt PAC 4: should this be modeled for all salt types and recipes, or only the source's salted examples?
18. Stabilizer dosage: confirm that the reported “max 75 g/kg” at Part 1 p. 5 is an OCR/reading error and that 5–15 g/kg is authoritative.
19. Overrun: the printed formula `(mixture volume − gelato volume) / gelato volume × 100` conflicts directionally with positive 25–40%/80–120% ranges. May the formula be corrected, and if so what exact denominator does the author intend?
20. Production conflicts: choose high pasteurization 85°C/5 seconds, 82°C/5 seconds, or 85°C/1 minute; blast chill 3 or 5 minutes at −35°C; and chocolate processing 65°C versus 80–85°C. Recommended: surface family-specific guidance rather than one universal number, but the exact values still need approval.

## C. Worked examples

21. Which examples are authoritative acceptance gates? Recommended initial set: Salted Pistachio, Lemon Sorbet, Vegan Dark Chocolate, and Greek Yogurt/Honey because they cover distinct paths; add others after their documented conflicts are resolved.
22. Fior di Latte: accept the printed 30 g SMP and 70 g dextrose, or corrected approximately 32.7 g and 73.0 g?
23. Cheesecake: which SMP value is correct—final table 20 g, calculated difference about 38 g, or copied 85 g?
24. Strawberry Cream: the extracted final lines sum to 1,015 g after the stated milk correction, not 1,000 g. What is the correct final milk or another ingredient weight?
25. Plain yogurt: the listed ingredients already total 1,012 g, yet the page reportedly adds another 38 g yogurt. What is the intended 1,000 g recipe?
26. Unbalanced 800 g base: confirm milk, cream, lactose target, dextrose, and final total; the current extracted rows conflict on every one of those values.

## D. Product scope

27. MVP language(s): English only, German, Italian, or multilingual? Recommended: English content with i18n-ready message keys, plus locale-aware comma/dot display.
28. Units and batch size: grams only, or grams + percentage/per-kg toggle? May users choose any batch mass? Recommended: grams and percentage, arbitrary batch mass, with 1,000 g as the reference basis.
29. Audience and production mode: home enthusiast, professional gelatiere, or both? Should classic pasteurizer/batch-freezer and combine-machine instructions be separate modes?
30. Assistance: validator only, guided adjustments, or automatic balancing? Recommended MVP: deterministic validator plus ranked, explainable suggestions; never mutate a recipe without user confirmation.
31. Ingredients: only notebook defaults, or custom ingredients with user-entered product-label composition? Recommended: source library plus custom local ingredients, visibly marked and validated.
32. MVP families: all extracted families or start with milk base + fruit sorbet? Recommended: milk base, nut, fruit-with-milk, sorbet, yogurt, and white/dark chocolate; defer rice/infusions until their sparse targets are clarified.
33. Accounts/sync: local-only or cloud? Recommended MVP: local-only IndexedDB with JSON import/export; no accounts or secrets.
34. Should pasteurization/aging/serving guidance be shown in MVP? Recommended: contextual, clearly labeled guidance separate from balance pass/fail.
35. Source handling: confirm the repository should contain only extracted structured data, concise notes, and citations—not notebook source exports. This draft follows that policy.

## E. Stack, hosting, and design

36. Is the proposed TypeScript monorepo + React web + later Expo strategy acceptable?
37. Is `pnpm` acceptable for the workspace, or do you prefer npm/yarn? No package manager or dependency has been added yet.
38. Is Cloudflare Pages acceptable for preview/staging/production, and do you have an account/domain to use? No deployment or account connection has been attempted.
39. Branding: do you have a logo, palette, typography, or visual references? Recommended default direction: warm gelateria neutrals with high-contrast ingredient/status colors, designed to pass WCAG contrast rather than using red/green alone.

## Traceability follow-up

Before Phase 2, manually compare every `requires_visual_verification`, `blocked_conflict`, and `quarantinedReports` record in `data/ingredients.json` with the cited page. The engine data validator should fail the build if a selected production entry remains unresolved or incomplete for a requested dimension.
