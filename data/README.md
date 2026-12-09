# Data

The notebook expects `data/AirQualityUCI.csv` (it also tries `./AirQualityUCI.csv`).

## Source

UCI Machine Learning Repository, _Air Quality_ dataset (De Vito et al.).
https://archive.ics.uci.edu/dataset/360/air+quality (DOI 10.24432/C59K5F)

- Licence: CC BY 4.0 (attribution required; redistribution permitted).
- Size: ~0.8 MB, 9,357 hourly rows, March 2004 - April 2005, one Italian city roadside site.
- Format: semicolon-separated, decimal comma (`pd.read_csv(path, sep=';', decimal=',')`).
- Missing values are coded `-200` (handled in the notebook).
- Two empty trailing columns (`Unnamed: 15/16`) are expected and ignored.

## How to get it

1. Download `AirQuality.zip` from the UCI page above.
2. Extract `AirQualityUCI.csv` into this folder (`data/AirQualityUCI.csv`).
   (`AirQualityUCI.xlsx` in the zip is the same data and is not used.)

The file is small and CC BY 4.0, so committing the CSV is permitted. If your
instructor prefers no raw data in the repo, leave it out and use the steps above.

## Do not commit

Anything larger, restricted or licensed, credentials, or private data.

## Citation

De Vito, S., Massera, E., Piga, M., Martinotto, L., Di Francia, G. (2008).
On field calibration of an electronic nose for benzene estimation in an urban
pollution monitoring scenario. _Sensors and Actuators B_ 129(2), 750-757.
