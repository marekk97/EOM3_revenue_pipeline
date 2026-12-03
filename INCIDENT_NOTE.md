# Incident note: store revenue pipeline

**Your name:**
**Date:**

## Summary

In two or three sentences: what was wrong with the report, and what state is it in now?

## Faults found

Copy the block below once for every fault you fixed.

### Fault 1

- **Symptom:** every figure in the table is double what it was yesterday.
- **Root cause:** in load.py the rows were appended not replaced
- **Fix:** Changed df.to_sql(table, conn, schema=schema, if_exists="replace", index=False) to if_exists = "replace
- **Prevention:** run pipeline twice and see if anything doubles

### Fault 2

- **Symptom:** Figures did not match
- **Root cause:** extracted data has had wrongly specified dates for conditions, not counting every payment in the last day
- **Fix:** Changed end date to 2007-05-01 and comparison sign to < instead of <=
- **Prevention:** Always put end date which is after the last date you want and do not put equal sign

### Fault 3

- **Symptom:** extracting the payments data resulted in 
- **Root cause:** clean_payments function dropped all rows with NAs and therefore also those records, which were unreturned
- **Fix:** changed to drop NAs only in specific columns
- **Prevention:** Specify always which columns to look for NAs

### Fault 4

- **Symptom:** extracting the payments data resulted in 
- **Root cause:** clean_targets wrongly parsed the store id
- **Fix:** changed the regex to detect one or more digits and turn it to integer
- **Prevention:** Design regex with multiple formats in mind

 ANother fault identified in datetime conversion but not changed yet

## Checks after the fixes

Paste the last lines that `python run_pipeline.py` prints on its second run, and the summary line
from `pytest`.

```
(paste here)
```

## Anything still open

Faults you suspect but didn't fix, or questions you would ask the business.
