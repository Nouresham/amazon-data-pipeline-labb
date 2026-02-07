Amazon Electronics Data Pipeline Lab
What I Built
I created a complete data pipeline that processes Amazon product reviews from JSON to Parquet format in Azure. The pipeline automatically runs daily and stores data in an optimized format.

What I Did
1. Setup Storage
Created Azure Storage account for data lake

Made two containers: raw (for original data) and processed (for transformed data)

2. Got the Data
Product Info: Downloaded meta_Electronics.json.gz and uploaded via Azure Portal

Customer Reviews: Downloaded reviews_Electronics_5.json.gz (3.1GB) using terminal commands

Fixed the product info file because it wasn't proper JSON format

3. Built the Pipeline
Created Azure Data Factory (ADF) to automate everything

Made a "data flow" that:

Reads JSON reviews

Extracts year from timestamps

Converts to Parquet format (saves 75% space!)

Stores in processed/reviews/

4. Made it Run Automatically
Set up a daily schedule so the pipeline runs by itself

Published everything to make it live

What I Got
Pipeline Output:
text
processed/reviews/
├── _SUCCESS (marks completion)
├── part-00000-xxx.snappy.parquet (62.5 MB)
├── part-00001-xxx.snappy.parquet (63.0 MB)
├── part-00002-xxx.snappy.parquet (63.5 MB)
├── part-00003-xxx.snappy.parquet (63.1 MB)
├── part-00004-xxx.snappy.parquet (63.1 MB)
├── part-00005-xxx.snappy.parquet (62.6 MB)
├── part-00006-xxx.snappy.parquet (63.2 MB)
├── part-00007-xxx.snappy.parquet (62.3 MB)
├── part-00008-xxx.snappy.parquet (62.7 MB)
├── part-00009-xxx.snappy.parquet (62.8 MB)
└── part-00010-xxx.snappy.parquet
Total: 11 Parquet files, ~688 MB total (from original 3.1GB JSON - that's 75% smaller!)

How It Works
Daily at scheduled time: Pipeline triggers automatically

Reads: Takes JSON reviews from raw/ container

Transforms: Converts to Parquet + extracts year

Saves: Puts optimized files in processed/ container

Ready: Data is now optimized for analytics tools
