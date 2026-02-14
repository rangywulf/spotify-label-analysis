# Spotify Music Trend Analysis

A data-driven analysis to identify which music genres a record label should bet on for next quarter signings.

**Question:** What kind of music should we be betting on right now?

---

## 📊 Project Overview

This project follows a structured analytical approach:

1. **Define Assumptions** — What we expect before analyzing
2. **Clean Data** — Prepare 114K+ Spotify tracks for analysis
3. **Test Assumptions** — Validate hypotheses against real data
4. **Visualize** — Create 3 clear, actionable charts
5. **Recommend** — Strategic signing recommendations by tier

**Result:** Actionable recommendations for label investment with caveats and limitations clearly stated.

---

## 📁 Project Structure
```
├── notebooks/
│   ├── 01_assumptions.ipynb       # Starting hypotheses
│   ├── 02_data_cleaning.ipynb     # Clean 114K tracks → 97.9K usable
│   ├── 03_assumption_testing.ipynb # Test each hypothesis
│   ├── 04_visualizations.ipynb    # Create 3 key charts
│   └── 05_recommendations.ipynb   # Final strategic report
│
├── data/
│   └── spotify_clean.csv          # Cleaned dataset (97,980 tracks)
│
├── outputs/
│   ├── recommendations.md         # Executive summary & strategy
│   └── charts/
│       ├── 01_top_genres.png
│       ├── 02_duration_analysis.png
│       └── 03_opportunity_matrix.png
│
├── dataset.csv                    # Original Kaggle dataset (untouched)
├── README.md                      # This file
├── .env                          # Kaggle API token (git-ignored)
└── .gitignore                    # Excludes sensitive files
```

---

## 🎯 Key Findings

### Genre Winners
- **Tier 1 (Safe Bets):** pop-film (59.4), k-pop (59.2), pop (58.2), electro (57.9), house (57.2)
- **Tier 2 (Growth):** EDM, indie-pop, chill, indie, hip-hop, metal
- **Tier 3 (Experimental):** soul, grunge, alt-rock, emo, piano, guitar

### Track Duration Sweet Spot
- **Optimal:** 3-4 minutes (41.1 avg popularity)
- **Too short (<2 min):** 31.6 popularity
- **Too long (5+ min):** 32-36 popularity

### Audio Features Don't Drive Popularity
- Danceability correlation: 0.061 (negligible)
- Energy correlation: -0.033 (NEGATIVE!)
- **Key insight:** Medium energy beats high energy. Balance > extremes.

---

## 💡 Recommended Allocation

- **40%** → Tier 1 genres (proven winners)
- **40%** → Tier 2 genres (growth potential)
- **20%** → Tier 3 genres (experimental pilots)

---

## ⚠️ Important Limitations

This analysis shows **TRENDS**, not definitive answers:

❌ **No revenue data** — Popularity ≠ profit
❌ **No release dates** — Can't assess recency bias
❌ **No cost data** — ROI requires knowing artist acquisition costs
❌ **No demographics** — All recommendations are one-size-fits-all
❌ **No long-term data** — Can't predict if trends will persist

**Use this as:** A hypothesis to test with your internal data, not a final decision.

See `outputs/recommendations.md` for full caveats.

---

## 🚀 How to Use This Project

### Prerequisites
- Python 3.8+
- Jupyter Notebook or VSCode with Jupyter extension

### Setup

1. Clone the repo
2. Install dependencies:
```bash
   pip install pandas numpy matplotlib seaborn jupyter kagglehub
```

3. Create `.env` file with your Kaggle API token:
```
   KAGGLE_API_TOKEN=your_token_here
```

### Run the Analysis

Open each notebook in order (01 → 05) and run all cells:
```bash
jupyter notebook notebooks/
```

Or open in VSCode and run cell-by-cell.

---

## 📈 Deliverables

| File | Purpose |
|------|---------|
| `notebooks/` | Full analysis pipeline (transparent & reproducible) |
| `outputs/recommendations.md` | Executive summary for stakeholders |
| `outputs/charts/` | 3 key visualizations (ready to present) |
| `data/spotify_clean.csv` | Cleaned dataset for future analysis |

---

## 🔍 Methodology

**Framework:** Structured hypothesis testing
- Define assumptions BEFORE looking at data
- Test each with real numbers
- Acknowledge what we don't know

**Data Source:** Kaggle Spotify Tracks Dataset (114K tracks, 114 genres)

**Analysis:** Python + Jupyter (pandas, matplotlib, seaborn)

**Tools:** AI-assisted code development (Claude, Anthropic)

---

## 📝 Next Steps

### Immediate (This Week)
- [ ] Share findings with label stakeholders
- [ ] Validate against internal streaming data
- [ ] Identify 5-7 test artists across tiers

### Short Term (30 Days)
- [ ] Implement 3-4 min duration guidance
- [ ] Launch Tier 3 pilot programs
- [ ] Build internal dashboard (popularity vs. revenue)

### Medium Term (Next Quarter)
- [ ] Collect missing data (release dates, revenue, demographics)
- [ ] Refine recommendations based on ROI
- [ ] Assess accuracy of predictions

### Long Term (6 Months)
- [ ] Build predictive model for artist success
- [ ] Optimize budget allocation by profitability
- [ ] Develop seasonal signing strategy

---

## ⚖️ Confidence Summary

| Finding | Confidence |
|---------|---|
| Pop dominates | HIGH ✓ |
| 3-4 min is optimal | HIGH ✓ |
| Electronic music underestimated | MEDIUM ⚠️ |
| Hip-hop less important than expected | MEDIUM ⚠️ |
| Audio features don't matter | MEDIUM ⚠️ |
| Rankings will persist next quarter | LOW ❌ |
| Use alone for budget decisions | VERY LOW ❌ |

---

## 📚 References

- **Data Source:** [Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/spotify-tracks-dataset)
- **Analysis Strategy:** Inspired by [LinkedIn data analysis methodology](https://www.linkedin.com)

---

## 🤝 Contributing

Questions about findings? Check:
1. The relevant notebook for methodology
2. `outputs/recommendations.md` for caveats
3. GitHub issues for discussions

---

## 📄 License

This analysis uses public Kaggle data. Use results responsibly.

---

**Last Updated:** February 2026
**Status:** Complete ✓