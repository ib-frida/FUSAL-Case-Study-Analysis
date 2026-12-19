# FUSAL case study: child malnutrition and anaemia in El Salvador

Analysis of monitoring data from six communities, 2014 to 2017, for the Monitoring & Evaluation Fundamentals course at the University for Peace (UPEACE).

**Question:** where are chronic malnutrition and anaemia improving, where are they not, and what should the programme check next?

## Main findings

- Chronic malnutrition in **Apaneca** rose from 7% (2015) to 19.7% (2017).
- **Guaymango** was the only community above the national average on both indicators in 2017.
- **Cluster Morazán** had the steadiest fall in chronic malnutrition: 21% to 12.8%.
- Anaemia fell by more than 10 points in five of six communities in 2015. The size of the drop suggests a measurement check.

There is no comparison group, so these are trends, not programme effects. Full findings, limits and recommendations are in [Report.md](Report.md).

![Chronic malnutrition by community](figures/chronic_malnutrition.png)

## Correction, December 2026

The source file contains two tables. The first version of this project merged them and reported anaemia values as malnutrition. The notebook now separates them on loading and checks the result. The report and charts were redone.

## Files

| File | Content |
|---|---|
| `main.ipynb` | Loading, data checks, changes over time, charts |
| `Report.md` | Findings, limits and recommendations |
| `Chronic_malnutrition_Anemia.csv` | Source data, unchanged |
| `fusal_tidy.csv` | Clean data: one row per indicator, community and period |
| `figures/` | Charts |

## Run it

```
pip install pandas matplotlib jupyter
jupyter notebook main.ipynb
```

## Licence

Code: MIT, see [LICENSE](LICENSE). The data comes from the UPEACE course case study and is not covered by that licence.
