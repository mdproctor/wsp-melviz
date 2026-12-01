# Decisions — #91 Kafka data provider

## D1: Consumption model — both rolling window and materialized table

**Choice:** Support both modes, selected per dataset via config (`mode: window | table`)
**Alternatives:**
- Rolling window only — simpler but compacted topics return full window, not latest-per-key
- Materialized table only — loses event history, only latest per key survives
**Rationale:** Event streams and compacted topics are fundamentally different use cases. A single mode forces one shape onto the other. Per-dataset mode selection lets the config match the topic's semantics.
**Trade-offs:** Two code paths to maintain in the provider. Mode must be chosen correctly by the deployer — wrong mode gives confusing results (e.g. table mode on an event stream keeps only last event per key).
**Sources:** DataProvider SPI (`backend/data/src/main/java/io/casehub/pages/data/DataProvider.java`), issue #91 body
**Exploration:** quick
**Status:** captured

## D2: Consumer lifecycle — eager on startup

**Choice:** Consumer starts at app boot for each configured dataset
**Alternatives:**
- Lazy on first query — saves resources but first query is slow
- Managed with idle timeout — complex lifecycle, marginal benefit
**Rationale:** Kafka consumers are cheap to run and the window/table must be populated before the first query. Lazy start means the first query blocks while the consumer catches up — unacceptable for a dashboard data source.
**Trade-offs:** Resources consumed even if datasets are never queried. Acceptable because only configured datasets create consumers.
**Sources:** PrometheusDataProvider lifecycle pattern (`@PostConstruct init()`)
**Exploration:** quick
**Status:** captured

## D3: Deserialization — JSON only, others as separate issues

**Choice:** JSON deserialization only for initial implementation
**Alternatives:**
- JSON + CSV — both self-describing but CSV is rare for Kafka
- All three (JSON, Avro, CSV) — Avro needs Schema Registry integration
**Rationale:** JSON covers the overwhelming majority of Kafka use cases. Avro requires Schema Registry config and dependency, which is a separate concern. CSV is unusual for Kafka topics. Keeping scope tight gets the provider shipped.
**Trade-offs:** Avro users need a follow-up issue. Format is configurable in config so adding formats is non-breaking.
**Sources:** Issue #91 body (mentions all three)
**Exploration:** quick
**Status:** captured

## D4: Filtering — in-memory filter on buffer, group/sort as remainingOps

**Choice:** Apply FilterOp against the in-memory window/table before returning rows. Return GroupOp and SortOp as remainingOps.
**Alternatives:**
- All ops as remainingOps — simplest but wastes bandwidth
- Filter + sort in provider — sort is easy but group changes column shape
**Rationale:** Filtering in the provider reduces result size before it hits the cache/response. Group and sort are better handled by the framework's in-memory engine which already supports the full DataSetOp semantics.
**Trade-offs:** Provider must implement FilterExpression evaluation. Can reuse the same filter evaluator the framework uses if one exists; otherwise a simple implementation for the flat types.
**Sources:** SqlQueryBuilder push-down pattern, FilterExpression sealed interface
**Exploration:** quick
**Status:** captured

## D5: Kafka client — apache kafka-clients directly

**Choice:** Use `org.apache.kafka:kafka-clients` directly
**Alternatives:**
- Quarkus SmallRye Reactive Messaging — designed for reactive streams, impedance mismatch with synchronous DataProvider.query()
- Quarkus Kafka Streams — heavyweight, brings full topology for what is a simple consumer
**Rationale:** DataProvider.query() is synchronous request-response. The provider manages its own consumer thread and buffer. Direct kafka-clients gives full control over polling, partition assignment, and offset management without reactive abstractions.
**Trade-offs:** No Quarkus dev-services auto-setup for Kafka. Must manage consumer thread lifecycle (start/stop) in the CDI bean.
**Sources:** Quarkus Kafka documentation, DataProvider SPI contract
**Exploration:** quick
**Status:** captured
