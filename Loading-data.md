# Loading ISSN data to Wikidata using the ISSNbot

## Typical usage scenario

### Run once with no updates

1. Copy an input CSV file in the `input` directory
2. Run `java -Dpassword=xxxxx -jar issnbot-app-<version>-onejar.jar load_issn`; that command will compute all updates to do by comparing input CSV data with existing Wikidata data, but not send the actual updates;
3. While running, do `tail -f log/issnbot-all.log` to watch the log
4. When the command stops, the report is printed in the console and in the log file
5. Review the expected output in the `output/<filename>_output.csv` file, and review records in error in the `error` folder

### Then rerun with updates

6. If you are happy with the expected output, re-run the command but this time with the `update` flag to send updates to Wikidata : `java -Dpassword=xxxxx -jar issnbot-app-<version>-onejar.jar load_issn update`

### Then reprocess records in errors

7. View error records in the `error` subfolder, and re-process them if necessary. To reprocess them, use the same batch ID than the initial load:
  1. remove original CSV file from `input` folder
  2. copy `error/<filename>.csv_error_api.csv` in `input` folder
  3. Find the previous batchId in the `log/issnbot-all.log` by looking for this line: `o.i.i.IssnBot - Initialized batch identifier to : 1396b5592edfe9ba`
  4. Re-run the command by passing this value to the `batchId` option: `java -Dpassword=xxxxx -jar issnbot-app-<version>-onejar.jar load_issn update batchId=1396b5592edfe9ba`

## Error records

The `error` folder will contain 2 files:
- `<filename>.csv_error_api.csv`: records/lines for which the call to Wikidata failed, and that could be reprocessed
- `<filename>.csv_error_data.csv`: records/lines for which there is a structural problem in the data, e.g. wrong language code or wrong country code; these records do not need to be reprocessed as the same error will still happen;

## Output file

The `output` folder will contain one CSV file per input CSV file, with the following columns; the status of each column is documented in the [Wikidata Update Statuses page](Wikidata Update Statuses)

## Logs

The `log` subfolder will contain:

- `issnbot-all.log`: the full log of this run and all previous runs (logs of a new run get appended in this file)
- `issnbot-errors.log`: only ERROR levels log messages of this run and all previous runs
- `issnbot-report.log`: only the final report message

You may want to clear the log folder before running the bot in case you want to garantee that the log file contain only the log of the last run of the bot.
