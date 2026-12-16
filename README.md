# Tracking Sleep Movement Using Wearable Technologies

Does an Apple Watch pick up the same nighttime movement as a research-grade sleep tracker? This project compares an Apple Watch with a Philips Actiwatch worn on the same wrist overnight, using time series methods in R.

- **Tools:** R (tidyverse, mlVAR, pscl, WaveletComp)
- **Authors:** Elizabeth Chin and Chioma (Chichi) Illoh
- **Course:** QBS 126, Analysis of Densely Collected Longitudinal Data, Dartmouth, spring 2024

## Questions

1. Do the Actiwatch's activity counts track the Apple Watch's movement measure, ENMO (Euclidean Norm Minus One)?
2. Does either device show regular cycles through the night?

## Data

The recordings come from the Queensland University of Technology Research Data Repository. Fourteen healthy adults (9 men, 5 women) wore both devices on their non-dominant wrist for two nights. One person's Apple Watch was not charged on one night, which leaves 27 nights.

Each file holds one night, with a reading every 15 seconds:

| Column | Meaning |
|---|---|
| `timestamp` | Date and time of the reading |
| `Actiwatch activity counts` | Movement recorded by the Actiwatch |
| `Actiware classification` | 0 = asleep, 1 = awake |
| `Apple Watch ENMO` | Movement recorded by the Apple Watch |

The models use the 13 people who completed both nights: 26 nights and 46,344 readings.

## Method

1. **Combine and clean.** Merged the nightly files and added a subject ID.
2. **Fill gaps.** Used a zero-inflated Poisson model for activity counts (208 missing) and the median for ENMO (34 missing).
3. **Test the link between devices.** Fitted a multilevel vector autoregression with a lag of one reading.
4. **Look for cycles.** Used periodograms and wavelet analysis on both measures.

## Results

**The two devices move together.** People with higher Apple Watch movement also had higher Actiwatch counts (between-person correlation 0.845). Apple Watch movement also predicted the Actiwatch's next reading, but not the other way around.

| From | To (next reading) | Coefficient | p |
|---|---|---|---|
| Apple Watch ENMO | Actiwatch counts | 0.551 | < 0.001 |
| Apple Watch ENMO | Apple Watch ENMO | 0.529 | < 0.001 |
| Actiwatch counts | Actiwatch counts | 0.091 | 0.234 |
| Actiwatch counts | Apple Watch ENMO | -0.014 | 0.844 |

![Lagged associations: Apple Watch ENMO predicts both itself and Actiwatch counts](images/lagged-associations.png)

**There was no steady cycle.** Most of the signal sits in slow changes over the night, and the patterns shift over time for most people. We could not pick out sleep stages from movement alone.

![Wavelet analysis of activity counts for subject 6](images/wavelet-subject-6.png)

## Limitations

- Thirteen people over two nights is a small sample, and the strength of the link varied a lot between people.
- There was no polysomnography (a clinical sleep study) to compare against, so these results describe movement, not sleep stages.
- Filling gaps with a median or a model average ignores how movement changes over time.

## Files

| File | What it is |
|---|---|
| `Tracking Sleep Movement Using Wearable Technologies Code.Rmd` | R analysis |
| `Tracking Sleep Movement Using Wearable Technologies Paper.pdf` | Full paper |
| `Tracking Sleep Movement Using Wearable Technologies Presentation.pptx` | Slides |
| `Dataset Description Sleep Data.pdf` | Notes on the data |
| `sleep raw data/` | 27 nightly recordings, named by person and night (`p02_n01` is person 2, night 1) |

## Running the code

The R Markdown file reads one combined file, `merged_sleep_data.csv`, which is not in this repository. To recreate it, stack the files in `sleep raw data/`, add a `Subject_ID` column, and leave out person 13, who has only one night. Then change the file path near the top of each section to match your computer.
