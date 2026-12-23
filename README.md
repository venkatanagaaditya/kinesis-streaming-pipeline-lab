# Kinesis Streaming Pipeline Lab

Near real-time ingestion design based on production streaming work with Kinesis Data Streams.

## Design

`Producers → Kinesis Data Streams → Lambda / consumers → S3 (Iceberg/Parquet) → Snowflake / Athena`

## Production concerns covered

- Partition-key choice and hot-shard avoidance
- Idempotent consumers and dedupe keys
- Dead-letter handling for poison records
- Replay/backfill without duplicating published data
- Checkpointing, iterator age alarms and CloudWatch monitoring
- Ordering guarantees: what Kinesis does and does not promise
- Cost: on-demand vs provisioned, consumer scaling and batch sizing

## Principle

A streaming pipeline is not done when data flows. It is done when failure, replay and duplicate delivery are boring.

Portfolio: https://venkatanagaaditya.github.io
