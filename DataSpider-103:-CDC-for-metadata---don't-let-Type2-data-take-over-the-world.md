## Change Data Capture - CDC

Just to calm the nerves of any database administrators who might be reading this, DataSpider is not expecting CDC logs to be turned on for system metadata tables across the enterprise.  Our approach is this:

1. Each time DataSpider crawls a source and captures the metadata, it does so completely.
1. The captured metadata is stored in staging tables that have similar the metadata tables 
1. A query is run to determine if the metadata in the staging tables already exists in the metadata tables and the contents of the record (obviously excluding meta-metadata line created_by, etc) are different, then the record from the staging table is inserted into the metadata table.  
1. If no values have changed for a particular table or column the metadata will not be moved from the staging tables to the metadata tables.
