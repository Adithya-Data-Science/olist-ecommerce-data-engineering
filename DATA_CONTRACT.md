# Olist pipeline data contract

The application reads eight public Olist CSV datasets and expects required columns defined in `spark_job.py` -> `load_inputs`. Each record passes schema checks before joins. Primary output is a partitioned Parquet order-item layer with one row per `order_id + order_item_id`.

## Grain and reconciliation
Payments and reviews are aggregated by order before joining to prevent multiplying order-item rows. Orders, products, sellers and customers are deduplicated on their natural IDs. Validation rejects null order IDs, duplicate order-item keys, and negative prices. The warehouse modeling layer and zero-row SQL assertions are documented in `models/star_schema.sql` and `tests/data_quality_tests.sql`.

## Quality and freshness
`monitoring/freshness_check.py` can fail nonzero for empty or stale warehouse data using a configurable threshold. See `LINEAGE.md` for ownership, dataset grain and downstream analytics.

## Reproducibility boundary
The full-data EMR/S3 run requires user-provided public Olist CSV datasets and configured Spark/S3 access; it is not a hosted or continually updating production pipeline. `VERIFICATION.md` documents the validation scope.
