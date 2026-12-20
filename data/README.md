# Data

The **Beijing Multi-Site Air-Quality** dataset, used by Weeks 1 and 2. It comes from the [UCI Machine Learning Repository (dataset 501)](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data).

| | |
|---|---|
| **Where** | [`raw/`](raw/): one CSV per monitoring station, 12 files |
| **Period** | Hourly readings from Mar 1, 2013 to Feb 28, 2017 (35,064 hours per station, 420,768 rows in all) |
| **Columns** | Time (`year`, `month`, `day`, `hour`), pollutants (`PM2.5`, `PM10`, `SO2`, `NO2`, `CO`, `O3`), weather (`TEMP`, `PRES`, `DEWP`, `RAIN`, wind direction `wd`, wind speed `WSPM`) and `station` |
| **Stations** | Aotizhongxin, Changping, Dingling, Dongsi, Guanyuan, Gucheng, Huairou, Nongzhanguan, Shunyi, Tiantan, Wanliu, Wanshouxigong |

The notebooks read these files directly, so there is nothing to download. Leave them unchanged: the Week 1 notebook checks that it sees exactly 420,768 rows.

Files that the notebooks write while running (such as `beijing_clean_team1065.csv.gz`) are not stored in git; run the notebook again to recreate them.
