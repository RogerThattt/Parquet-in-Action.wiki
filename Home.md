Welcome to the Parquet-in-Action wiki!

✅ Step-by-Step Execution in Databricks
🔹 Step 1: Upload or Mount the Raw CSV File

# Example: Mounting the data from an S3 bucket
df_raw = spark.read.csv("s3://telecom-bucket/customer_usage.csv", header=True, inferSchema=True)
df_raw.show(5)

🔹 Step 2: Data Cleansing & Transformation
Remove duplicates

Filter invalid records

Parse date fields

from pyspark.sql.functions import col, to_date

df_clean = df_raw.dropDuplicates() \
                 .filter(col("usage_gb").isNotNull()) \
                 .withColumn("billing_date", to_date(col("billing_date"), "yyyy-MM-dd"))

df_clean.show(5)


🔹 Step 3: Write the Cleaned Data to Parquet

df_clean.write.mode("overwrite").parquet("/mnt/clean_data/customer_usage_parquet")

📈 Databricks Value Add: Auto-optimizes Parquet compression (snappy) and partitions data for faster downstream queries.

🔹 Step 4: Read from Parquet for Analytics

df_parquet = spark.read.parquet("/mnt/clean_data/customer_usage_parquet")
df_parquet.createOrReplaceTempView("customer_usage")

# Run SQL for average usage
average_usage = spark.sql("""
    SELECT customer_id, AVG(usage_gb) as avg_usage
    FROM customer_usage
    GROUP BY customer_id
""")
average_usage.show(5)

✅ Value Add: Parquet + Spark SQL provides blazing-fast aggregation on large datasets.

🔹 Step 5: Further Analysis - Customer Segmentation

segmented = average_usage.withColumn(
    "segment",
    when(col("avg_usage") > 100, "High")
    .when(col("avg_usage") > 50, "Medium")
    .otherwise("Low")
)
segmented.show(5)


🔹 Step 6: Save Final Segmentation Output Back to Parquet

segmented.write.mode("overwrite").parquet("/mnt/output/customer_segments")


<html>
<body>
<!--StartFragment--><h2 data-start="2389" data-end="2449" class="">🎯 <strong data-start="2395" data-end="2449">Databricks Advantages &amp; Value Add in this Use Case</strong></h2>
<div class="overflow-x-auto contain-inline-size">
Feature | Value Add in Databricks
-- | --
Delta Lake (optional) | Upgrades Parquet to ACID-compliant transactions with versioning, time travel, and schema enforcement.
Auto-scaling clusters | Handles billions of rows without manual tuning, optimized cost and compute.
Spark SQL + Parquet Combo | Blazing-fast querying with columnar optimization and partition pruning.
Data Lineage & Visualization | Native support for data lineage and dashboards for insights without switching tools.
Job Scheduling & Pipelines | Schedule this entire flow as a Databricks job or integrate into a production pipeline.
Cloud Storage Optimization | Direct integration with S3/ADLS for storage and compute separation, reducing costs.
ML-ready | Directly apply ML models on Parquet data for churn prediction or further analytics in the same notebook.

</div><!--EndFragment-->
</body>
</html>


Next github steps:

converting this use case into a Databricks job pipeline or adding Delta Lake features