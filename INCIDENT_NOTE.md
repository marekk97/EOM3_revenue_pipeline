# Incident note: store revenue pipeline

**Your name: Marek**
**Date: 03/12/2026**

## Summary

The pipeline had errors in terms of date ranges, datetime formatting, extracting payments, not dropping duplicates and dropping rows with NAs in unreturned items.

## Faults found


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

- **Symptom:** Targets were not matched
- **Root cause:** clean_targets wrongly parsed the store id
- **Fix:** changed the regex to detect one or more digits and turn it to integer
- **Prevention:** Design regex with multiple formats in mind

### Fault 5

- **Symptom:** no targets displayed
- **Root cause:** clean_targets wrongly converted the month format
- **Fix:** changed the function for converting format in clean_targets
- **Prevention:** Use single datetime format or always check formats

### Fault 6
Reminder: we resubmitted store 2's April target on 10 April. The later submission replaces the earlier one.
- **Symptom:** The message: 'Reminder: we resubmitted store 2's April target on 10 April. The later submission replaces the earlier one.' suggested two records, which showed to be true after month was cleaned and targets merged resulting in inflated revenue and additional row.
- **Root cause:** There were two different targets for April.
- **Fix:** modified the clean_targets function to drop duplicates with same month and store id, keeping the latest date
- **Prevention:** Use single datetime format or always check formats


## Checks after the fixes

Paste the last lines that `python run_pipeline.py` prints on its second run, and the summary line
from `pytest`.

```
Loaded 6 rows into mz_store_monthly_revenue
Loaded: £60,797.86 from 14,414 payments
Source: £60,797.86 from 14,414 payments
Totals match the source: True

=================================================== 6 passed in 2.51s ===================================================
```

## Anything still open

Faults you suspect but didn't fix, or questions you would ask the business.
