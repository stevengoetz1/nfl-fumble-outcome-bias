# Fooled by the Bounce? Outcome Bias in NFL Running-Back Workload After Fumbles

Do NFL coaches cut a running back's workload more when the defense happens to recover his fumble than when a teammate does, even though who recovers a loose ball is close to a coin flip?

The design is a **difference-in-differences** around the fumble (treated: defense recovers; control: teammate recovers; before/after: the fumbler's share of the team's previous five vs. next five running-back carries), with an **event-study** plot across two windows on each side of the fumble.

## Contents

- `NFL_Fumble_Outcome_Bias_Analysis.ipynb`: the full analysis, with outputs. [Open in Colab](https://colab.research.google.com/github/stevengoetz1/nfl-fumble-outcome-bias/blob/main/NFL_Fumble_Outcome_Bias_Analysis.ipynb). Run all; the first run downloads about 330 MB of public nflverse data.
- `paper/`: LaTeX source (`main.tex`, `references.bib`, figures) and the compiled PDF.
- `overleaf_project.zip`: the paper source as a single upload for Overleaf.

## Data

Public [nflverse](https://github.com/nflverse/nflverse-data) play-by-play, rosters, snap counts and FTN charting, regular seasons 2010–2025.
