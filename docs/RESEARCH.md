# Research summary (December 2026)

Condensed from a sourced deep-research report. Verified facts and estimates are marked as the report marked them.

## Competitors

- **MyFitnessPal:** 14 to 20.5M crowdsourced foods; its own help centre admits unverified entries may be inaccurate. Photo scan, voice and barcode are Premium. India store pricing seen: Rs 619 to 1,699/month, Rs 3,099 to 6,700/year (varies by offer).
- **HealthifyMe (Healthify):** strongest Indian database (100k+ foods claimed); Ria assistant and Snap photo feature (90 percent component identification in Nutrients 2024). Smart about Rs 2,499/year; human-coach plans Rs 5,500 to 8,000/month. Complaints concentrate on sales, refunds and coach overload (80 to 100 clients per coach reported), not the tracker itself. Trustpilot 2.9/5 against Play Store 4.3 stars.
- **Cronometer:** about 1.1M verified foods, 84 to 95 nutrients, Gold $59.99/year, free barcode and full database. Weak on Indian composite dishes; manual friction.
- **Lifesum:** $44.99 to 99.99/year (conflicting listings), diet plans and Life Score, European database strength; 2025 multimodal AI flagged in reviews for misidentification.
- **FIG (Food Is Good):** not a calorie tracker; an allergy and dietary-restriction barcode scanner for US packaged foods (Fig+ about $60/year). A scanner-UX reference only.
- **Cross-cutting complaint:** search-and-weigh friction and conflicting duplicate entries. Adherence beats precision: users report quitting database trackers in 30 days while keeping 5-second photo apps for 90.

## AI accuracy, honestly

- Recognition: 90 to 97 percent (Li et al., Nutrients 2024: MyFitnessPal 97 percent, HealthifyMe 90 percent).
- Single-food energy error: minus 47 to plus 44 percent; mixed dishes minus 35 to minus 76 percent (butter and components missed).
- Multimodal LLMs: GPT-4o and Claude about 35.8 percent MAPE; Gemini 64 to 110 percent (Fridolfsson 2025). NIH/NIDDK 2026 preliminary abstract: major apps undercounted by about 252 to 345 kcal per meal (about 33 percent), missing about 30 g of fat.
- What works: confirmation loops with ingredient lists (error 30.5 to 13.9 percent), database-grounded lookup over free generation, volume/depth estimation (portion drives about two thirds of error), reference-object scaling, confidence ranges, personal portion history.
- Note: widely quoted per-app accuracy figures attributed to a "DAI Six-App Validation" could not be traced to a primary source. We do not use them.

## Indian food data

- IFCT 2017: 528 raw foods, 151 components, no composite dishes and no ghee/oil energy values. Every dish must be modelled as a recipe.
- INDB 2024 (open): 1,095 items and 1,014 standard recipes. The correct free base layer.
- Household measures: 1 katori about 150 ml (a large steel katori can add 50 percent error), 1 roti from 30 to 40 g atta, 1 tsp ghee or oil 40 to 45 kcal, the master swing variable.
- Dish ranges in the database include: roti 70 to 120, dal 120 to 166 per katori (makhani 250 to 350), idli 49 to 70 each, dosa 120 to 180 (masala dosa 250 to 491), biryani 260 to 527 per plate, samosa 150 to 320 by size, vada pav 260 to 360, pav bhaji 390 to 650, thali 600 to 750.
- Structural breakers for Western trackers: thalis, shared dishes and refills; invisible variable fat; the cook is often not the eater; street food has no standard portion; regional names and recipes; about 62 percent of energy from carbohydrates (ICMR-INDIAB).

## Market

- India diet and nutrition apps: $109.4M (2024) to $256.8M (2030), 15.3 percent CAGR (Grand View Research). Wellness apps $579M to $1,440M over a similar window.
- India price anchors: Rs 199 to 299/month; Rs 1,499 to 2,499/year.
- WhatsApp logging is already validated by Indian startups (Rs 199 to 299/month price points). The window is open but closing.
- Cal AI playbook: hard paywall at $29.99/year, 3-second on-camera demo, paid creator engine (about 250 creator retainers by May 2025), $30M+ revenue and 15M downloads reported, acquired by MyFitnessPal (closed December 2025). Transferable to India through Instagram and Shorts creators.

## Could not be verified

Exact current India in-app prices (offer-dependent); HealthifyMe's audited Indian-dish count and Snap accuracy on Indian meals; quantified demand for fridge-photo suggestions (v2 experiment only).
