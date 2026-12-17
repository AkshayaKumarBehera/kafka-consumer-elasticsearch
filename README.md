# kafka-consumer-elasticsearch

A Java **Apache Kafka consumer** that reads product events from the `product_details_search` topic and **bulk-indexes** them into an Elasticsearch `products` index. It's the second half of a small event-driven search pipeline; [kafka-producer-products](https://github.com/AkshayaKumarBehera/kafka-producer-products) publishes the events.

```
products CSV ──▶ kafka-producer-products ──▶ topic: product_details_search ──▶ kafka-consumer-elasticsearch ──▶ Elasticsearch index: products
```

## What it shows

- **At-least-once delivery:** auto-commit is off; offsets are committed with `commitSync()` only after a batch is indexed, so a crash re-reads rather than loses events.
- **Idempotent indexing:** each document id is `topic_partition_offset`, so re-reading a batch overwrites the same documents instead of creating duplicates.
- **Batching:** up to 100 records per poll (`max.poll.records`), sent to Elasticsearch in one `BulkRequest`.
- **Bad data skipped:** a record that can't be parsed is logged and skipped instead of stopping the consumer.

## Run it

Requirements: Java 8+, Maven, Kafka on `localhost:9092`, and an Elasticsearch 7 cluster (local or hosted, for example Bonsai).

```bash
export ELASTICSEARCH_HOST=my-cluster.bonsaisearch.net
export ELASTICSEARCH_USERNAME=...
export ELASTICSEARCH_PASSWORD=...
mvn package
```

Then run `MyElasticSearchConsumer` from your IDE. The login comes only from these environment variables; never put it in the code.

## Tech

Java · Apache Kafka (kafka-clients 2.6) · Elasticsearch REST High Level Client 7.5 · Gson · Maven

## Author

**Akshaya Kumar Behera**, Agentic Commerce & AI/ML Architect. [GitHub](https://github.com/AkshayaKumarBehera) · [LinkedIn](https://www.linkedin.com/in/akshaya-kumar-behera/)

## License

Released under the [MIT License](LICENSE).
