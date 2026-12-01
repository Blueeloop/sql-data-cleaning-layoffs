# sql-data-cleaning-layoffs

## Project scope

A MySQL data-cleaning project for the public layoffs dataset. The repository currently contains only this README, so the SQL script is a planned deliverable.

## Data source

Raw CSV: [AlexTheAnalyst/MySQL-YouTube-Series layoffs.csv](https://github.com/AlexTheAnalyst/MySQL-YouTube-Series/blob/main/layoffs.csv).

Expected columns: `company`, `location`, `industry`, `total_laid_off`, `percentage_laid_off`, `date`, `stage`, `country`, `funds_raised_millions`.

## Setup

```sql
CREATE DATABASE world_layoffs;
USE world_layoffs;
-- Import layoffs.csv into a table named layoffs.
CREATE TABLE layoffs_staging LIKE layoffs;
INSERT INTO layoffs_staging SELECT * FROM layoffs;
```

## Cleaning checklist

- Deduplicate with `ROW_NUMBER()` over all nine columns and keep `row_num = 1`.
- Set blank `industry` values to `NULL`, then backfill from different rows for the same company where possible.
- Standardise `Crypto Currency` and `CryptoCurrency` to `Crypto`.
- Remove trailing periods from `country` values.
- Convert `date` with `STR_TO_DATE(date, '%m/%d/%Y')`, then alter the cleaned column to `DATE`.
- Delete rows where both `total_laid_off` and `percentage_laid_off` are `NULL`.

## Output

Keep `layoffs_staging2` as the cleaned table and drop the helper `row_num` column. A reusable `cleaning.sql` script can be added in a follow-up PR and run top to bottom.
