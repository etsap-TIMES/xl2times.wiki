# Testing

Clone these repos next to this one:
 - https://github.com/samwebster/times-ireland-model.git
 - https://github.com/MaREI-EPMG/times-ireland-model_gams.git

Currently, the main script expects the ground truth to be in CSV format so run `python utils/dd_to_csv.py ../times-ireland-model_gams/model ground_truth`

> **NOTE:** the script currently uses a pickle file `raw_tables.pkl` to skip the slow reading of Excel files during development. If the input files change in any way, remember to delete the pickle to force a re-read.