# Vitality: product notes

## The problem

Calorie tracking fails for a human reason, not a data reason. The standard flow (weigh the item, search the database, enter grams, repeat for every item on the plate) takes minutes per meal and feels obsessive. Most users quit within a month. In India it is worse: the food is shared, mixed, home-cooked with variable oil, served in katoris and thalis, and Western databases barely cover it.

## The user

Fitness-conscious and lifestyle-conscious Indians who want peace of mind about what they eat, on the go, without a food scale and without an eating disorder in the making. Secondary: people managing weight, diabetes risk and lifestyle disease in the world's largest such population (ICMR-INDIAB: 101M with diabetes, 136M prediabetic, 254M with generalised obesity).

## The core loop

1. Snap the plate (or speak / type one line).
2. AI identifies dishes and proposes portions in household measures.
3. One confirmation: portion and oil/ghee level. Two taps.
4. Logged as an honest range. Day total updates.

Target time per meal: under 10 seconds.

## What makes it different

| Incumbent pattern | Vitality |
|---|---|
| Search and weigh, grams first | Photo first, household measures, grams never required |
| Fake-exact calorie numbers | Ranges with confidence labels |
| Western database, Indian food as an afterthought | Indian dishes first, IFCT 2017 + INDB 2024 basis |
| English-only logging | Natural language and voice, Hinglish included |
| Fixed calorie target | Adaptive target from your own intake and weight trend |
| Coach upsell and sales calls | Coach summary grounded in your own logs, no human-sales funnel |

## Accuracy approach (from our research)

- Dish recognition is reliable (90 to 97 percent in published tests); energy estimation is not, mainly because hidden fat is invisible and portion size drives about two thirds of total error.
- The confirmation loop is the fix: studies show ingredient/portion confirmation cuts error sharply (one system: 30.5 percent to 13.9 percent).
- Values are looked up in a grounded dish database, never generated freely.
- Every estimate is shown as a range. Trust is the product.

Full research: see RESEARCH.md.

## Pricing direction (India)

Free core logging forever. Premium test band from market anchors: Rs 299/month, Rs 1,499 to 1,999/year (Indian AI nutrition apps already sell WhatsApp logging at Rs 199 to 299/month). No ads. No data sale.

## Roadmap

- v1 (done): photo logging with confirmation loop, chat and voice logging, 55+ dish database, daily tracker, water, weight, trends, adaptive target, weekly coach.
- v2: restaurant menu scanning, street-food mode, fridge-photo meal ideas (demand to be validated), family and caregiver sharing.
- Distribution: Instagram and Shorts creator engine (the Cal AI playbook, adapted for India; TikTok is banned here), 3-second on-camera demo as the core creative.
