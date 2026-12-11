# Supplement label dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24506859.svg)](https://doi.org/10.5281/zenodo.24506859)

Label facts of 466 best-selling supplements and 99 protein bar flavors, copied by hand from the Supplement Facts and Nutrition Facts panels: protein per serving, calories, protein per 100 kcal, the doses printed for creatine, magnesium, vitamin D, omega-3 and others, and the third-party certifications printed on the pack.

It also holds the **full Supplement Facts / Nutrition Facts panel of 404 of them**, line by line (3,348 label lines), each with the page it was read from and the date (`supplement-panels.csv`). 298 of those panels were read in the NIH Dietary Supplement Label Database, 102 on the brand's own page and 4 on Open Food Facts.

Maintained by [HealthWorld](https://www.healthworldlabels.com), a site that compares supplements by what their labels say. The live table, with every product's full label, is at [healthworldlabels.com/data/supplement-labels](https://www.healthworldlabels.com/data/supplement-labels).

## What the labels show (December 2026)

We read the labels of 404 popular supplements line by line (November 23 to December 10, 2026): 7 of 12 vitamin D products give 5,000 IU or more, above the 4,000 IU upper limit the NIH lists for adults; a "1,200 mg" fish oil gives 720 mg of omega-3 in two softgels; and 63 of 402 print a named testing mark.

1. **7 of 12 vitamin D products print more than the adult upper limit.** 7 of the 12 vitamin D labels we read give 125 mcg (5,000 IU) or more per serving, above the 100 mcg (4,000 IU) a day that the NIH lists as the upper limit for adults. The everyday doses on the shelf are 25 mcg (1,000 IU) and 50 mcg (2,000 IU). Taking more than the upper limit is a decision for your doctor.
2. **"Fish oil 1,200 mg" is not 1,200 mg of omega-3.** The number on the front is usually the oil. Nature Made Fish Oil 1200 mg gives 720 mg of omega-3 in 2,400 mg of fish oil (30%); Viva Naturals Triple Strength Omega-3 Fish Oil 2,500 mg gives 2,250 mg in 2,500 mg (90%). Compare the EPA + DHA line, not the oil.
3. **63 of 402 labels print a named testing mark.** NSF Certified for Sport, NSF Contents Certified, USP Verified, Informed Choice / Informed Sport or IFOS appear on 63 of the 402 labels we read line by line. Gluten-free, non-GMO and organic seals don't count here, and neither does "third-party tested" without a named programme. A mark matters most for tested athletes; it is not a measure of how well a product works.
4. **20 of 37 protein powders and shakes list sucralose.** Sucralose is on 20 of the 37 protein labels we read, acesulfame potassium on 14; 12 use only stevia or monk fruit. The 4 with no sweetener at all are all unflavored tubs (Transparent Labs Grass-Fed Whey Protein Isolate (Unflavored), NAKED Nutrition Naked Whey (Unflavored), NOW Sports Whey Protein Isolate, Unflavored, Nutricost Whey Protein Isolate (Unflavored)).
5. **Magnesium per capsule runs from 48 mg to 500 mg.** Across 11 magnesium capsules and tablets, the elemental magnesium per unit ranges from 48 mg to 500 mg. Double Wood Supplements Magnesium Glycinate 400 mg gives 60 mg per capsule: the "400 mg" in its name is the whole magnesium glycinate compound. The Supplement Facts line "Magnesium … mg" is the number to compare.
6. **Electrolyte mixes range from 55 mg to 1,000 mg of sodium a serving.** Ultima Replenisher Electrolyte Drink Mix lists 55 mg of sodium per serving and LMNT Electrolyte Drink Mix 1,000 mg, about 18 times as much. Sugar runs from 0 g to 11 g. Read the sodium line before choosing one for a long workout or for every day.
7. **Creatine gummies and capsules: 5 g takes more than one serving.** 7 of the 7 creatine powders we read list 5 g per scoop. Optimum Nutrition Micronized Creatine Monohydrate Capsules 2500 mg lists 2.5 g in 2 capsules (1.25 g each), so 5 g takes 4 capsules; Create Creatine Monohydrate Gummies lists 4.5 g in 3 gummies (1.5 g each), so 5 g takes more than 3 gummies. Count the pieces per 5 g before comparing prices.
8. **Pre-workouts: 180–200 mg of caffeine a scoop, up to 400 mg a serving.** All 7 pre-workout labels we read list 180 to 200 mg of caffeine per scoop, and 3 of them also print a two-scoop serving of up to 400 mg. The FDA cites 400 mg a day as an amount not generally linked to negative effects in healthy adults, and that includes coffee and energy drinks.
9. **Whey powders are 67% to 86% protein by scoop weight.** Divide the protein by the scoop's weight in grams. Of 15 whey powders, NOW Sports Whey Protein Isolate, Unflavored is 86% protein (24 g in 28 g) and Body Fortress Super Advanced Whey Protein 67% (30 g in 45 g); the rest is flavor, sweetener, thickeners and, in blends, carbohydrate and fat.
10. **39 of 99 protein bars reach 10 g of protein per 100 calories.** Across 99 bar flavors, protein per 100 calories runs from 5.7 g to 20 g, with a middle of 9.5 g. 39 of them reach 10 g, which means 20 g of protein or more in a 200-calorie bar.
11. **Probiotic counts run from 1 billion to 60 billion CFU.** Align Probiotic 24/7 Digestive Support lists 1 billion CFU "when manufactured" and Physician's Choice 60 Billion Probiotic 60 billion; the labels name 1 to 16 strains. Two things to compare besides the count: the strain names, and whether the count is promised at manufacture or through the expiry date.
12. **A collagen serving is 5 g to 20 g.** Nature's Answer Marine Collagen gives 5 g of collagen in 1 scoop (5.5 g); Garden of Life Grass Fed Collagen Peptides, Unflavored gives 20 g in 1 scoop (20 g). Compare grams of collagen per serving, then servings per container.

Every number above is computed from `supplement-panels.csv` and `supplement-labels.csv`; the live version (it moves when a label changes) is at [healthworldlabels.com/data/supplement-labels](https://www.healthworldlabels.com/data/supplement-labels). These are label facts as printed, not lab tests, and not medical advice.

## Guides built from this data

Each finding above has a page on the site that compares the products on that line of the label, with the label facts dated and the stores linked:

| Label line | Guide |
|---|---|
| Protein per scoop, sweeteners | [Best whey protein isolate](https://www.healthworldlabels.com/best/best-whey-protein-isolate) · [Protein powder without artificial sweeteners](https://www.healthworldlabels.com/best/best-protein-powder-without-artificial-sweeteners) · [Protein powder deals this month](https://www.healthworldlabels.com/deals/black-friday/protein-powder) |
| Creatine per serving | [Best creatine monohydrate](https://www.healthworldlabels.com/best/best-creatine-monohydrate) · [Creatine deals this month](https://www.healthworldlabels.com/deals/black-friday/creatine) |
| Elemental magnesium | [Magnesium glycinate: elemental mg per capsule](https://www.healthworldlabels.com/best/magnesium-glycinate-elemental-mg-per-capsule) · [Best magnesium glycinate](https://www.healthworldlabels.com/best/best-magnesium-glycinate) |
| Vitamin D dose | [Best vitamin D on Amazon](https://www.healthworldlabels.com/best/best-vitamin-d-on-amazon) |
| EPA + DHA | [Fish oil: EPA + DHA per serving](https://www.healthworldlabels.com/best/fish-oil-epa-dha-per-serving) · [Best fish oil supplement](https://www.healthworldlabels.com/best/best-fish-oil-supplement) |
| Sodium in electrolyte mixes | [Best electrolyte powder on Amazon](https://www.healthworldlabels.com/best/best-electrolyte-powder-on-amazon) |
| Caffeine per scoop | [Best pre-workout on Amazon](https://www.healthworldlabels.com/best/best-pre-workout-on-amazon) |
| CFU and strains | [Best probiotics on Amazon](https://www.healthworldlabels.com/best/best-probiotics-on-amazon) |
| Collagen per serving | [Best collagen on Amazon](https://www.healthworldlabels.com/best/best-collagen-on-amazon) |
| Protein per 100 calories in bars | [Protein bars by brand](https://www.healthworldlabels.com/bars) |

## Files

| File | What it holds |
|---|---|
| `supplement-labels.csv` | One row per product or bar flavor (565 rows: 466 supplements, 99 bar flavors), UTF-8, comma separated |
| `supplement-panels.csv` | The full label panel of 404 supplements in long format: one row per product and label line (3,348 rows), with the variant read, the source page and the date |
| `findings.md` | The twelve findings above as text, computed from the two files on the day of this version |

## Columns

| Column | Meaning |
|---|---|
| `type` | `product` (a supplement in the catalog) or `bar` (one protein bar flavor) |
| `brand` | Brand name as printed |
| `product` | Product name; for bars, the line and flavor |
| `category` | Protein, Strength & Performance, Sleep & Stress, Vitamins & Minerals, Omega-3 & Heart, Gut Health, Collagen, Greens & Superfoods, High-Protein Pantry, Protein bars |
| `protein_g_per_serving` | Grams of protein per serving, where the label states it |
| `kcal_per_serving` | Calories per serving, where the label states it |
| `protein_g_per_100_kcal` | Protein density, computed from the two columns above |
| `label_facts` | The headline facts as printed, separated by a vertical bar (for example `Creatine: 5 g \| Form: Monohydrate`) |
| `certifications` | Third-party marks printed on the pack (NSF Certified for Sport, USP, USDA Organic), empty when none |
| `url` | The product's page with its full label |
| `source` | Where the numbers come from; for bar rows, the Open Food Facts product page and ODbL 1.0 |

## Columns of `supplement-panels.csv`

| Column | Meaning |
|---|---|
| `product_slug` | Stable id of the product (matches the URL on healthworldlabels.com/products/) |
| `brand`, `product`, `category` | As in `supplement-labels.csv` |
| `variant_read` | The exact flavor, size or count whose label was read |
| `field` | The label line, for example `protein`, `sweeteners`, `caffeine`, `creatinePerServing`, `magnesiumPerUnit`, `epa`, `dha`, `sodium`, `cfu`, `thirdPartyMark` |
| `value` | The value as printed, with its unit (`25 g`, `125 mcg (5,000 IU)`, `none stated`) |
| `source_type` | `brand website`, `NIH DSLD` (the NIH Dietary Supplement Label Database) or `Open Food Facts` |
| `source_url` | The page the label was read from |
| `read_date` | The day it was read |

## How the numbers are collected

Every number is read off the label of the product as sold in the United States, from the brand's own page, the NIH Dietary Supplement Label Database (DSLD) or Open Food Facts (the protein bars and four electrolyte mixes, ODbL). HealthWorld does not run a lab and does not test products; this dataset says what the label prints, nothing more. Formulas and flavors change, so check the pack you buy.

The method is described at [healthworldlabels.com/how-we-pick](https://www.healthworldlabels.com/how-we-pick).

## How to cite

HealthWorld (2026). *Supplement label dataset* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24506859. Licensed CC BY 4.0. A machine-readable citation is in `CITATION.cff`.

## Updates

The file is refreshed from the live table when products are added or a label changes. This version: December 11, 2026 (466 supplements, 99 bar flavors, 404 full panels read between November 23 and December 10). Earlier versions: November 29 (215 supplements, 112 full panels), November 25, November 24.

## Licence

The supplement rows (`type` = `product`) and `supplement-panels.csv`, except the panel lines named below: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Use them, change them and share them, with credit to "HealthWorld, healthworldlabels.com".

### Protein bar rows and four panels: Open Food Facts, ODbL

The protein and calories of the protein bar rows (`type` = `bar`) come from [Open Food Facts](https://world.openfoodfacts.org), a free, open database of food products. Each bar row names its Open Food Facts product page in the `source` column. Open Food Facts data is made available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/), and these rows are shared under the same licence: if you use or adapt them, credit Open Food Facts and keep the derived data under the ODbL. The same holds for the panel lines in `supplement-panels.csv` whose `source_type` is `Open Food Facts` (four electrolyte mixes, each with its Open Food Facts product page in `source_url`). Product photos on healthworldlabels.com that come from Open Food Facts are CC BY-SA and credited on the site's credits page.

## Corrections

Found a number that no longer matches the label? Open an issue with the product name and a photo or link of the current label.
