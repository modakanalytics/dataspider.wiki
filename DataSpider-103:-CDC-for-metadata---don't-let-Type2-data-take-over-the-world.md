## Change Data Capture - CDC

Just to calm the nerves of any database administrators who might be reading this, DataSpider is not expecting CDC logs to be turned on for system metadata tables across the enterprise.  Our approach is this:

1. Each time DataSpider crawls a source and captures the metadata, it does so completely.
1. The captured metadata is stored in staging tables that have similar to the metadata tables.
1. For each entity metadata - for instance the metadata about a specific table the existing staging table value is compared against the corresponding metadata table in Kosh.  There are a few possible results of this comparison.
   1. If the information is in the Kosh metadata tables and not in the staging tables, then the record in the metadata table is closed out (no longer valid)
   1. If the information in the metadata table is the same as the staging table, then the record is removed from the staging table.
   1. If the information in the staging table is different than the metadata table then the record in the metadata table is closed out.  This is basically a variant of the first case.
1. After these checks and adjustments are made then the the remaining records in the staging table are moved into the metadata table.

