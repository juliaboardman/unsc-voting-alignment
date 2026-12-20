# UN Security Council voting alignment (1992–2026)

Group project for *Introduction to Data Analysis with Python* (Sciences Po, MPP, Fall 2026).

**Authors:** Julia Boardman Cavalcanti, Kanouté Bintou, Rania Yassin

## Research question
Has the voting alignment between Russia and China, and between each of them and the US, UK and France, changed on non-unanimous UN Security Council resolutions between 1992-2010 and 2011-2026?

## Hypothesis
Since 2011, Russia and China vote the same way more often than before, while Russia's agreement with the US, UK and France falls.

## Data
- **Source:** UN Peace and Security Data Hub, "Voting records of the United Nations Security Council" (DPPA, `DPPA-SCVOTES.csv`).
- **Content:** 2,223 voting records (1992–2026), including the countries that voted yes, no or abstained.
- **Date downloaded:** 6 December 2026.

## Repository contents
| File | Description |
|---|---|
| `DPPA-SCVOTES.csv` | Original dataset, unmodified |
| `UNSC_voting_alignment.ipynb` | Notebook: data cleaning, analysis and visualizations |

## How to run
1. Open `UNSC_voting_alignment.ipynb` in Google Colab (use the "Open in Colab" button at the top of the notebook).
2. Run **Runtime → Restart and run all**. The notebook reads the CSV directly from this repository if no local copy is available. No manual upload is needed.

## Cleaning summary
- One column per permanent member (China, France, Russia, UK, US), coded 0 = yes, 1 = no, 2 = abstention.
- 1,860 unanimously adopted resolutions removed.
- 363 non-unanimous records retained: 130 in 1992–2010 and 233 in 2011–2026.
- One missing French vote in 1999, excluded only from comparisons involving France.
- Alignment calculated using matching votes among valid observations for each country pair.
- Alignment calculated using matching votes among valid observations for each country pair.

## Packages
pandas, numpy, matplotlib (the versions are printed in section 06 of the notebook).

## Use of AI tools and outside help
We used AI assistants (Claude and ChatGPT) to help with the code and with checking the numbers. We ran the notebook ourselves, checked its outputs, and can explain each step of the code.
