# Vitality

**The AI-first calorie tracker built for India. Snap your plate. Done.**

Every other tracker is a database with a search box: weigh the food, search the food, type the grams, give up in a month. Vitality is a camera with a memory. Take one photo of what you are eating and it is logged: dishes identified, portions estimated in the measures Indians actually use, calories added to your day.

## Why Vitality exists

Research is blunt about photo calorie apps: they recognise the dish 90 to 97 percent of the time, but the calories on mixed dishes can be off by 35 to 76 percent, because no camera can see the oil and ghee inside a dish. Rivals hide that behind a fake-exact number. Vitality is built the other way:

- **Honest ranges, not fake precision.** Every total is a range with a confidence label.
- **A two-tap truth step.** Before saving, Vitality asks only the two things that actually swing the number: how much (in household measures), and how much oil or ghee (Light / Normal / Extra tadka; 1 tsp is about 42 kcal).
- **Database-grounded numbers.** Values come from a built-in Indian dish database on an IFCT 2017 and INDB 2024 basis, not from a language model guessing.

## Features

- **Photo logging:** snap a plate or a packaged-food label; dishes are identified with portions in katori, roti, piece and plate measures. Grams are never asked.
- **Chat logging:** type or speak the way you talk. "2 roti, 1 katori dal, aadha glass lassi" logs instantly. Hinglish works.
- **55+ Indian dishes built in:** dals (thin and makhani), idli, dosa and masala dosa, biryani, samosa, vada pav, pav bhaji, thali, paneer and chicken dishes, eggs, chai and more, each in household units.
- **Daily tracker:** calorie ring, macros, water, meals as cards.
- **Adaptive target:** after about two weeks, your calorie target recalibrates from your own intake and weight trend, the feature premium Western apps charge about $72 a year for.
- **Weekly AI coach:** a summary grounded only in your own logged data.
- **Weight and trends:** weight logging with 14-day trends.
- **Private by design:** your food log is yours.

## Design

Minimal, elegant, calm. Google Material 3 language, Roboto, one green accent. A first-time user should understand it in five seconds, with no instructions.

## Status

Version 1 is built and in daily use by its first user. Android and Play Store release follow the same pipeline as our first app, [True View Camera](https://github.com/ahujaarpit/true-view-camera).

## The standard we hold

- Reliability over novelty: a good estimate in 3 seconds beats a perfect number in 3 minutes.
- Adherence beats precision: the best tracker is the one you still open on day 90.
- No dark patterns, no fake numbers, no selling user data. Ever.

## Licence

MIT. See [LICENSE](LICENSE).

Built by Arpit Ahuja, founder of Vitality Point Advisory and Zapphire International.
