# Supplement label dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24506859.svg)](https://doi.org/10.5281/zenodo.24506859)

Label facts of 770 best-selling supplements and 99 protein bar flavors, as printed on their Supplement Facts and Nutrition Facts panels: protein per serving, calories, protein per 100 kcal, the doses printed for creatine, magnesium, vitamin D, omega-3 and others, and the third-party certifications printed on the pack.

It also holds the **full Supplement Facts / Nutrition Facts panel of 729 products**, line by line (7,349 label lines), each with the page it was read from and the date (`supplement-panels.csv`). 337 of those panels were read in the NIH Dietary Supplement Label Database, 384 on the brand's own page and 8 on Open Food Facts. The labels were read with the help of AI tools, not copied by hand; how that works is under "How the numbers are collected".

Maintained by [HealthWorld](https://www.healthworldlabels.com), a site that compares supplements by what their labels say. The live table, with every product's full label, is at [healthworldlabels.com/data/supplement-labels](https://www.healthworldlabels.com/data/supplement-labels).

## What the labels show (December 2026)

We read the labels of 729 popular products line by line (November 14 to December 30, 2026): 11 of 17 vitamin D products give 5,000 IU or more, above the 4,000 IU upper limit the NIH lists for adults; the omega-3 in a fish oil runs from 27% to 90% of the oil on the front; and 164 of 701 print a named testing mark.

1. **11 of 17 vitamin D products print more than the adult upper limit.** 11 of the 17 vitamin D labels we read give 125 mcg (5,000 IU) or more per serving, above the 100 mcg (4,000 IU) a day that the NIH lists as the upper limit for adults. The everyday doses on the shelf are 25 mcg (1,000 IU) and 50 mcg (2,000 IU). Taking more than the upper limit is a decision for your doctor.
2. **"Fish oil 1,200 mg" is not 1,200 mg of omega-3.** The number on the front is usually the oil. Nature's Answer Liquid Omega-3, Orange, 16 fl oz gives 1,150 mg of omega-3 in 4,275 mg of fish oil (27%); Viva Naturals Triple Strength Omega-3 Fish Oil 2,500 mg gives 2,250 mg in 2,500 mg (90%). Compare the EPA + DHA line, not the oil.
3. **164 of 701 labels print a named testing mark.** NSF Certified for Sport, NSF Contents Certified, USP Verified, Informed Choice / Informed Sport or IFOS appear on 164 of the 701 labels we read line by line. Gluten-free, non-GMO and organic seals don't count here, and neither does "third-party tested" without a named programme. A mark matters most for tested athletes; it is not a measure of how well a product works.
4. **38 of 106 protein powders and shakes list sucralose.** Sucralose is on 38 of the 106 protein labels we read, acesulfame potassium on 26; 29 use only stevia or monk fruit. The 29 with no sweetener at all are all unflavored powders.
5. **Magnesium per capsule runs from 24 mg to 500 mg.** Across 28 magnesium capsules and tablets, the elemental magnesium per unit ranges from 24 mg to 500 mg. Double Wood Supplements Magnesium Glycinate 400 mg gives 60 mg per capsule: the "400 mg" in its name is the whole magnesium glycinate compound. The Supplement Facts line "Magnesium … mg" is the number to compare.
6. **Electrolyte mixes range from 40 mg to 1,000 mg of sodium a serving.** Dr. Berg Electrolyte Powder, Raspberry & Lemon (100 servings) lists 40 mg of sodium per serving and LMNT Mango Chili Electrolytes, 30 Sticks 1,000 mg, about 25 times as much. Sugar runs from 0 g to 25 g. Read the sodium line before choosing one for a long workout or for every day.
7. **Creatine gummies, chews and capsules: 5 g takes 2 to 10 pieces.** All 24 creatine monohydrate powders we read list 5 g per serving. Across 13 gummies, chews and capsules, Vital Proteins Creatine Chews, Orange Swirl, 60 Soft Chews has 2.5 g in each piece, so 5 g takes 2; Double Wood Supplements Creatine Monohydrate 1,000 mg, 120 Capsules has 0.5 g in each piece, so 5 g takes 10. Count the pieces per 5 g before comparing prices.
8. **Pre-workouts: 150–350 mg of caffeine a scoop, up to 400 mg a serving.** All 17 pre-workout labels we read list 150 to 350 mg of caffeine per scoop, and 5 of them also print a two-scoop serving of up to 400 mg. The FDA cites 400 mg a day as an amount not generally linked to negative effects in healthy adults, and that includes coffee and energy drinks.
9. **Whey powders are 65% to 93% protein by scoop weight.** Divide the protein by the scoop's weight in grams. Of 27 whey powders, ALLMAX ISONatural Whey Protein Isolate, Unflavored is 93% protein (27 g in 29 g) and MuscleTech Nitro-Tech Whey Protein, Milk Chocolate 65% (30 g in 46 g); the rest is flavor, sweetener, thickeners and, in blends, carbohydrate and fat.
10. **39 of 99 protein bars reach 10 g of protein per 100 calories.** Across 99 bar flavors, protein per 100 calories runs from 5.7 g to 20 g, with a middle of 9.5 g. 39 of them reach 10 g, which means 20 g of protein or more in a 200-calorie bar.
11. **Probiotic counts run from 1 billion to 60 billion CFU.** Align Probiotic 24/7 Digestive Support lists 1 billion CFU "when manufactured" and Physician's Choice 60 Billion Probiotic 60 billion; the labels name 1 to 16 strains. Two things to compare besides the count: the strain names, and whether the count is promised at manufacture or through the expiry date.
12. **A collagen serving is 1.1 g to 20 g.** Micro Ingredients Multi Collagen Complex, 240 Capsules gives 1.1 g of collagen in 3 capsules; the scoops we read give 2.5 g to 20 g. Compare grams of collagen per serving, then servings per container.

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
| `supplement-labels.csv` | One row per product or bar flavor (869 rows: 770 supplements, 99 bar flavors), UTF-8, comma separated |
| `supplement-panels.csv` | The full label panel of 729 products in long format: one row per product and label line (7,349 rows), with the variant read, the source page and the date |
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

**Supplements.** The label lines come from the brand's own page or the NIH Dietary Supplement Label Database (DSLD), and for five electrolyte and drink mixes and three protein bars from Open Food Facts. AI tools read the label pages and images and wrote the lines down; scripts check the files, and readers can check any line against its `source_url`. Mistakes are possible. The ones we find are listed in the public [corrections log](https://www.healthworldlabels.com/how-we-pick#corrections). A label in the NIH database can be older than the one on the shelf, so `read_date` says when we read it, not when it was printed.

**Protein bars.** Protein and calories per bar come from Open Food Facts, a database its volunteers fill in from wrappers. They are not only US products: 39 of the 99 wrappers have no full US or Canada barcode, among them European ones (Grenade, Misfits, Fulfil, Myprotein and some Barebells).

HealthWorld does not run a lab and does not test products; this dataset says what the label prints, nothing more. Formulas and flavors change, so check the pack you buy.

The method is described at [healthworldlabels.com/how-we-pick](https://www.healthworldlabels.com/how-we-pick).

## How to cite

HealthWorld (2026). *Supplement label dataset* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24506859. Licensed CC BY 4.0. A machine-readable citation is in `CITATION.cff`.

## Updates

The file is refreshed from the live table when products are added or a label changes. This version: December 30, 2026 (770 supplements, 99 bar flavors, 729 full panels read from November 14 to December 30). Earlier versions: December 19 (599 supplements, 551 full panels), December 11 (466 supplements, 404 full panels), November 29 (215 supplements, 112 full panels), November 25, November 24.

**Corrected in this version.** In the December 19 file a range printed over flavors ("20–21 g", "180–200") was joined into one number in the `protein_g_per_serving` and `kcal_per_serving` columns of eight rows (Pure Protein bar 2021 g and 180200, Built Puff 140150, Myprotein Layered 206227, Grenade 2022, Fulfil 1520, Myprotein Impact Whey 1925, Sports Research whey isolate 2541, Anthony's pea protein 89). Those cells now hold the single printed number or stay empty when the label gives a range; the range itself stays in `label_facts`. The December 19 version also stopped describing the labels as "copied by hand" and as all sold in the United States: AI tools read them, and the protein bars include European wrappers.

## Licence

The supplement rows (`type` = `product`) and `supplement-panels.csv`, except the panel lines named below: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Use them, change them and share them, with credit to "HealthWorld, healthworldlabels.com".

### Protein bar rows and eight panels: Open Food Facts, ODbL

The protein and calories of the protein bar rows (`type` = `bar`) come from [Open Food Facts](https://world.openfoodfacts.org), a free, open database of food products. Each bar row names its Open Food Facts product page in the `source` column. Open Food Facts data is made available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/), and these rows are shared under the same licence: if you use or adapt them, credit Open Food Facts and keep the derived data under the ODbL. The same holds for the panel lines in `supplement-panels.csv` whose `source_type` is `Open Food Facts` (five electrolyte and drink mixes and three protein bars, each with its Open Food Facts product page in `source_url`). Product photos on healthworldlabels.com that come from Open Food Facts are CC BY-SA and credited on the site's credits page.

## Corrections

Found a number that no longer matches the label? Open an issue with the product name and a photo or link of the current label.
