# Palmer Penguins | Body mass and flipper length

**Do heavier penguins have longer flippers within each species?** Yes, on average. The relationship is positive in all three species, but the combined sample makes it look stronger than it is in any one group.

[Read the notebook](notebooks/palmer-penguins.ipynb) · [Open in Colab](https://colab.research.google.com/drive/1agiGYK2ttUp-fafkkHJmbZRtbaxaPPs2?usp=sharing) · [Download the data](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/penguins.csv)

![The same 342 observations plotted together and by species. All three within-species trends are positive.](figures/pattern.png)

## Why the combined trend looks stronger

Gentoo penguins tend to be heavier and have longer flippers than the other two species. The combined correlation captures both these differences between species and variation among individuals of the same species.

| Sample | Penguins | Median mass | Median flipper length | Pearson’s r |
|---|---:|---:|---:|---:|
| All species | 342 | — | — | **0.871** |
| Adelie | 151 | 3.7 kg | 190 mm | 0.468 |
| Chinstrap | 68 | 3.7 kg | 196 mm | 0.642 |
| Gentoo | 123 | 5.0 kg | 216 mm | 0.703 |

Adelie and Chinstrap have the same median mass, yet their median flipper lengths differ by **6 mm**.

![Distributions of body mass and flipper length for each species](figures/distribution.png)

## Checking the result

I subtracted each species’ mean mass and mean flipper length from each penguin’s measurements. A positive value now means that the penguin is above its own species’ average.

Across these deviations, **r fell from 0.871 to 0.585**. The association persists after removing group means. This calculation uses all 342 pairs and differs from averaging the three correlations.

## Which records count?

Two of the 344 records lacked both measurements. I kept nine penguins with complete measurements but no sex label for the main analysis. Only the additional comparison below requires a recorded sex, leaving **333 observations**.

![Mean mass is higher for males in each of the three observed species](figures/mass.png)

## How I would report the result

I would show both scatter plots on identical axes. The first describes the full sample. The second shows why the overall correlation would overstate the association for someone studying Adelie penguins alone. These observations cannot establish causation.

As a follow-up, I would estimate uncertainty around each correlation, especially for the smaller Chinstrap sample, and check whether the pattern persists within sex groups.

## Reproduce the analysis

I used Python 3.12, pandas, Matplotlib and Seaborn. From the repository root in a fresh virtual environment, run

~~~bash
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab notebooks/palmer-penguins.ipynb
~~~

Run all cells in order. The first code cell downloads the CSV from the [Seaborn data repository](https://github.com/mwaskom/seaborn-data). The figures folder contains exported copies for this page.

Data attribution — [Palmer Penguins](https://allisonhorst.github.io/palmerpenguins/) by Horst, Hill and Gorman, based on observations from Palmer Station LTER.

Analysis by [Dyana Gita Pratiwi](https://linkedin.com/in/dyanagita)
