# Data transformation and corpus cleanup

## Configurable GPT Generator

I built an internal tool for transforming CSV files and structured datasets without writing a new script for every cleanup job.

The operator selected the columns to use, wrote an instruction, and chose a supported model. The tool inserted each row's values into the instruction, processed rows in parallel within the model's rate limits, validated the response, and returned a transformed dataset.

We used it to categorize, clean, validate, and humanize data. It supported several generations of GPT and Claude models so we could choose between quality, speed, and price. The same pattern supported quarterly cleanup across more than 125 million US property records.

**Technology:** Python, CSV pipelines, model APIs, prompt variables, parallel processing, rate-limit handling, validation, retries, and MongoDB.

## Book-data pipeline

Another project started with more than 4 TB of book data collected from multiple sources. I processed the data in batches, normalized the fields, removed unusable and duplicate records, and produced approximately 35 million usable books. I then continued filtering and prioritizing popular titles and notable people for 24 genre-focused channels.

**Technology:** Python, batch processing, data normalization, deduplication, filtering, prioritization, and production queue generation.
