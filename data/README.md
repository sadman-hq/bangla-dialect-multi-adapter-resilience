# Data

The raw corpora are not redistributed here. Download them from Mendeley Data and respect their licences.

| Corpus | Source |
|---|---|
| Chattogram Sent | https://doi.org/10.17632/k6hts2ktxw.2 |
| ANUBHUTI | https://doi.org/10.17632/mjxwby94yw.2 |

Notebook 01 reads one merged file, `bangla_regional_sentiment_v1.csv` (22,820 rows), set through `DATA_PATH` in Block 3.
It must contain at least the columns `source_dataset`, `region`, `split`, `text`, `label_3class` and `label_binary`.
The notebooks do not contain the code that builds this merged file from the two corpora.
