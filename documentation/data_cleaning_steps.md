# Data Cleaning Steps

The following steps were applied to prepare the TMDB dataset for analysis:

1. Removed movies with missing or invalid budget and revenue values
2. Filtered out movies with zero budget or zero revenue
3. Converted release dates to year format
4. Ensured numeric consistency for rating and vote count columns
5. Normalized multi-genre movies into analyzable format
6. Created a calculated Profit field (Revenue - Budget)
7. Removed unnecessary and duplicated attributes
8. Verified data integrity after transformations
