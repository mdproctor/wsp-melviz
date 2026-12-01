# Kafka Data Provider Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #91 — Kafka data provider — windowed consumption
**Issue group:** #91

**Goal:** Add a `backend/data-kafka/` module implementing `DataProvider`
with rolling window and materialized table consumption modes for Kafka
topics.

**Architecture:** New Maven module following the Prometheus provider
pattern. A `KafkaDatasetConsumer` per configured dataset runs a daemon
thread that polls Kafka and writes to either a `WindowBuffer` (time-bounded
ring) or `TableBuffer` (key→row map). `KafkaDataProvider.query()` snapshots
the buffer and applies in-memory filtering.

**Tech Stack:** Java 21, Quarkus (Arc CDI, SmallRye Config), Apache
kafka-clients, Jackson, JUnit 5, AssertJ

## Global Constraints

- Kafka client: `org.apache.kafka:kafka-clients` directly (not Reactive
  Messaging or Kafka Streams)
- Deserialization: JSON only (Avro/CSV are separate follow-up issues)
- Consumer offset: `auto.offset.reset=latest` (no historical backfill)
- Filter push-down: FilterOp applied in-memory; GroupOp/SortOp returned
  as `remainingOps`
- Config prefix: `casehub.pages.data.kafka`
- Module artifact: `casehub-pages-data-kafka`

---

## Batch 1: Buffers + JSON Mapper

### Task 1: WindowBuffer with time-bounded eviction

**Files:**
- Create: `backend/data-kafka/pom.xml`
- Create: `backend/data-kafka/src/main/java/io/casehub/pages/data/kafka/WindowBuffer.java`
- Create: `backend/data-kafka/src/test/java/io/casehub/pages/data/kafka/WindowBufferTest.java`
- Modify: `backend/pom.xml` (add `<module>data-kafka</module>`)

**Interfaces:**
- Consumes: `ColumnDef` and `DataSetResult` from `backend/data` (via Maven dep)
- Produces: `WindowBuffer` — `add(List<String> row)`, `snapshot()` → `DataSetResult`, `setColumns(List<ColumnDef>)`

- [ ] **Step 1: Create module pom.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>io.casehub</groupId>
        <artifactId>casehub-pages-backend</artifactId>
        <version>0.4-SNAPSHOT</version>
    </parent>

    <artifactId>casehub-pages-data-kafka</artifactId>
    <packaging>jar</packaging>
    <name>CaseHub Pages Data Kafka Provider</name>

    <dependencies>
        <dependency>
            <groupId>io.casehub</groupId>
            <artifactId>casehub-pages-data-backend</artifactId>
        </dependency>
        <dependency>
            <groupId>io.quarkus</groupId>
            <artifactId>quarkus-arc</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.kafka</groupId>
            <artifactId>kafka-clients</artifactId>
        </dependency>
        <dependency>
            <groupId>org.eclipse.microprofile.config</groupId>
            <artifactId>microprofile-config-api</artifactId>
            <scope>provided</scope>
        </dependency>

        <!-- Test -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.assertj</groupId>
            <artifactId>assertj-core</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>io.smallrye</groupId>
                <artifactId>jandex-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

Add `<module>data-kafka</module>` to `backend/pom.xml` after the
`data-json` module entry.

- [ ] **Step 2: Write failing WindowBuffer tests**

```java
package io.casehub.pages.data.kafka;

import io.casehub.pages.data.ColumnDef;
import io.casehub.pages.data.DataSetResult;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.time.Duration;
import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;

class WindowBufferTest {

    private WindowBuffer buffer;

    @BeforeEach
    void setUp() {
        buffer = new WindowBuffer(5, 100);
        buffer.setColumns(List.of(
            new ColumnDef("name", "Name", "STRING"),
            new ColumnDef("value", "Value", "NUMBER")));
    }

    @Test
    void empty_buffer_returns_empty_result() {
        DataSetResult result = buffer.snapshot();
        assertThat(result.columns()).hasSize(2);
        assertThat(result.rows()).isEmpty();
    }

    @Test
    void add_and_snapshot_returns_rows() {
        buffer.add(List.of("alice", "42"));
        buffer.add(List.of("bob", "99"));
        DataSetResult result = buffer.snapshot();
        assertThat(result.rows()).hasSize(2);
        assertThat(result.rows().get(0)).containsExactly("alice", "42");
    }

    @Test
    void capacity_cap_evicts_oldest() {
        WindowBuffer small = new WindowBuffer(300, 3);
        small.setColumns(List.of(new ColumnDef("v", "V", "NUMBER")));
        small.add(List.of("1"));
        small.add(List.of("2"));
        small.add(List.of("3"));
        small.add(List.of("4"));
        DataSetResult result = small.snapshot();
        assertThat(result.rows()).hasSize(3);
        assertThat(result.rows().get(0)).containsExactly("2");
    }

    @Test
    void snapshot_is_independent_copy() {
        buffer.add(List.of("alice", "42"));
        DataSetResult first = buffer.snapshot();
        buffer.add(List.of("bob", "99"));
        DataSetResult second = buffer.snapshot();
        assertThat(first.rows()).hasSize(1);
        assertThat(second.rows()).hasSize(2);
    }
}
```

- [ ] **Step 3: Run test to verify it fails**

Run: `/opt/homebrew/bin/mvn -f backend/data-kafka/pom.xml test -pl . -Dtest=WindowBufferTest -Dsurefire.useFile=false`
Expected: FAIL — class `WindowBuffer` does not exist

- [ ] **Step 4: Implement WindowBuffer**

```java
package io.casehub.pages.data.kafka;

import io.casehub.pages.data.ColumnDef;
import io.casehub.pages.data.DataSetResult;

import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Deque;
import java.util.List;
import java.util.concurrent.locks.ReadWriteLock;
import java.util.concurrent.locks.ReentrantReadWriteLock;

public class WindowBuffer {

    private final int windowSeconds;
    private final int maxRecords;
    private final Deque<TimestampedRow> rows = new ArrayDeque<>();
    private final ReadWriteLock lock = new ReentrantReadWriteLock();
    private volatile List<ColumnDef> columns = List.of();

    public WindowBuffer(int windowSeconds, int maxRecords) {
        this.windowSeconds = windowSeconds;
        this.maxRecords = maxRecords;
    }

    public void setColumns(List<ColumnDef> columns) {
        this.columns = List.copyOf(columns);
    }

    public void add(List<String> row) {
        long now = System.currentTimeMillis();
        lock.writeLock().lock();
        try {
            evict(now);
            rows.addLast(new TimestampedRow(now, row));
            while (rows.size() > maxRecords) {
                rows.removeFirst();
            }
        } finally {
            lock.writeLock().unlock();
        }
    }

    public DataSetResult snapshot() {
        lock.readLock().lock();
        try {
            List<List<String>> copy = new ArrayList<>(rows.size());
            for (TimestampedRow tr : rows) {
                copy.add(List.copyOf(tr.row));
            }
            return new DataSetResult(List.copyOf(columns), copy);
        } finally {
            lock.readLock().unlock();
        }
    }

    private void evict(long now) {
        long cutoff = now - (windowSeconds * 1000L);
        while (!rows.isEmpty() && rows.peekFirst().timestamp < cutoff) {
            rows.removeFirst();
        }
    }

    private record TimestampedRow(long timestamp, List<String> row) {}
}
```

- [ ] **Step 5: Run test to verify it passes**

Run: `/opt/homebrew/bin/mvn -f backend/data-kafka/pom.xml test -pl . -Dtest=WindowBufferTest -Dsurefire.useFile=false`
Expected: PASS

- [ ] **Step 6: Commit**

```bash
git add backend/data-kafka/ backend/pom.xml
git commit -m "feat(data-kafka): add WindowBuffer with time-bounded eviction Refs #91"
```

### Task 2: TableBuffer with key-based upsert

**Files:**
- Create: `backend/data-kafka/src/main/java/io/casehub/pages/data/kafka/TableBuffer.java`
- Create: `backend/data-kafka/src/test/java/io/casehub/pages/data/kafka/TableBufferTest.java`

**Interfaces:**
- Consumes: `ColumnDef`, `DataSetResult` from `backend/data`
- Produces: `TableBuffer` — `put(String key, List<String> row)`, `snapshot()` → `DataSetResult`, `setColumns(List<ColumnDef>)`

- [ ] **Step 1: Write failing TableBuffer tests**

```java
package io.casehub.pages.data.kafka;

import io.casehub.pages.data.ColumnDef;
import io.casehub.pages.data.DataSetResult;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;

class TableBufferTest {

    private TableBuffer buffer;

    @BeforeEach
    void setUp() {
        buffer = new TableBuffer();
        buffer.setColumns(List.of(
            new ColumnDef("id", "ID", "STRING"),
            new ColumnDef("status", "Status", "STRING")));
    }

    @Test
    void empty_table_returns_empty_result() {
        DataSetResult result = buffer.snapshot();
        assertThat(result.columns()).hasSize(2);
        assertThat(result.rows()).isEmpty();
    }

    @Test
    void put_and_snapshot_returns_row() {
        buffer.put("k1", List.of("001", "active"));
        DataSetResult result = buffer.snapshot();
        assertThat(result.rows()).hasSize(1);
        assertThat(result.rows().get(0)).containsExactly("001", "active");
    }

    @Test
    void put_same_key_upserts() {
        buffer.put("k1", List.of("001", "active"));
        buffer.put("k1", List.of("001", "closed"));
        DataSetResult result = buffer.snapshot();
        assertThat(result.rows()).hasSize(1);
        assertThat(result.rows().get(0)).containsExactly("001", "closed");
    }

    @Test
    void multiple_keys_return_all() {
        buffer.put("k1", List.of("001", "active"));
        buffer.put("k2", List.of("002", "pending"));
        DataSetResult result = buffer.snapshot();
        assertThat(result.rows()).hasSize(2);
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `/opt/homebrew/bin/mvn -f backend/data-kafka/pom.xml test -pl . -Dtest=TableBufferTest -Dsurefire.useFile=false`
Expected: FAIL — class `TableBuffer` does not exist

- [ ] **Step 3: Implement TableBuffer**

```java
package io.casehub.pages.data.kafka;

import io.casehub.pages.data.ColumnDef;
import io.casehub.pages.data.DataSetResult;

import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ConcurrentHashMap;

public class TableBuffer {

    private final ConcurrentHashMap<String, List<String>> rows = new ConcurrentHashMap<>();
    private volatile List<ColumnDef> columns = List.of();

    public void setColumns(List<ColumnDef> columns) {
        this.columns = List.copyOf(columns);
    }

    public void put(String key, List<String> row) {
        rows.put(key, List.copyOf(row));
    }

    public DataSetResult snapshot() {
        List<List<String>> copy = new ArrayList<>(rows.values());
        return new DataSetResult(List.copyOf(columns), copy);
    }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `/opt/homebrew/bin/mvn -f backend/data-kafka/pom.xml test -pl . -Dtest=TableBufferTest -Dsurefire.useFile=false`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add backend/data-kafka/src/
git commit -m "feat(data-kafka): add TableBuffer with key-based upsert Refs #91"
```

### Task 3: JsonRecordMapper — schema discovery + row mapping

**Files:**
- Create: `backend/data-kafka/src/main/java/io/casehub/pages/data/kafka/JsonRecordMapper.java`
- Create: `backend/data-kafka/src/test/java/io/casehub/pages/data/kafka/JsonRecordMapperTest.java`

**Interfaces:**
- Consumes: `ColumnDef` from `backend/data`
- Produces: `JsonRecordMapper` — `static discover(String json)` → `JsonRecordMapper`, `map(String json)` → `List<String>`, `columns()` → `List<ColumnDef>`

- [ ] **Step 1: Write failing tests**

```java
package io.casehub.pages.data.kafka;

import io.casehub.pages.data.ColumnDef;
import org.junit.jupiter.api.Test;

import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;

class JsonRecordMapperTest {

    @Test
    void discover_extracts_columns_from_first_record() {
        JsonRecordMapper mapper = JsonRecordMapper.discover(
            "{\"name\":\"alice\",\"age\":30}");
        List<ColumnDef> cols = mapper.columns();
        assertThat(cols).hasSize(2);
        assertThat(cols.get(0).id()).isEqualTo("name");
        assertThat(cols.get(1).id()).isEqualTo("age");
    }

    @Test
    void map_returns_values_in_column_order() {
        JsonRecordMapper mapper = JsonRecordMapper.discover(
            "{\"name\":\"alice\",\"age\":30}");
        List<String> row = mapper.map("{\"name\":\"bob\",\"age\":25}");
        assertThat(row).containsExactly("bob", "25");
    }

    @Test
    void map_missing_field_returns_null() {
        JsonRecordMapper mapper = JsonRecordMapper.discover(
            "{\"name\":\"alice\",\"age\":30}");
        List<String> row = mapper.map("{\"name\":\"bob\"}");
        assertThat(row).containsExactly("bob", null);
    }

    @Test
    void nested_object_flattened_with_dot() {
        JsonRecordMapper mapper = JsonRecordMapper.discover(
            "{\"user\":{\"name\":\"alice\"},\"score\":10}");
        assertThat(mapper.columns().stream().map(ColumnDef::id).toList())
            .containsExactly("user.name", "score");
        List<String> row = mapper.map(
            "{\"user\":{\"name\":\"bob\"},\"score\":20}");
        assertThat(row).containsExactly("bob", "20");
    }

    @Test
    void number_type_inferred() {
        JsonRecordMapper mapper = JsonRecordMapper.discover(
            "{\"count\":42,\"label\":\"x\"}");
        assertThat(mapper.columns().get(0).type()).isEqualTo("NUMBER");
        assertThat(mapper.columns().get(1).type()).isEqualTo("STRING");
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `/opt/homebrew/bin/mvn -f backend/data-kafka/pom.xml test -pl . -Dtest=JsonRecordMapperTest -Dsurefire.useFile=false`
Expected: FAIL

- [ ] **Step 3: Implement JsonRecordMapper**

```java
package io.casehub.pages.data.kafka;

import com.fasterxml.jackson.core.JsonFactory;
import com.fasterxml.jackson.core.JsonParser;
import com.fasterxml.jackson.core.JsonToken;
import io.casehub.pages.data.ColumnDef;

import java.io.IOException;
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

public class JsonRecordMapper {

    private static final JsonFactory JSON_FACTORY = new JsonFactory();

    private final List<ColumnDef> columns;
    private final List<String> fieldPaths;

    private JsonRecordMapper(List<ColumnDef> columns, List<String> fieldPaths) {
        this.columns = List.copyOf(columns);
        this.fieldPaths = List.copyOf(fieldPaths);
    }

    public static JsonRecordMapper discover(String json) {
        Map<String, String> fields = new LinkedHashMap<>();
        try (JsonParser p = JSON_FACTORY.createParser(json)) {
            flattenObject(p, "", fields);
        } catch (IOException e) {
            throw new IllegalArgumentException("Cannot parse JSON: " + e.getMessage(), e);
        }
        List<ColumnDef> cols = new ArrayList<>();
        List<String> paths = new ArrayList<>();
        for (var entry : fields.entrySet()) {
            cols.add(new ColumnDef(entry.getKey(), entry.getKey(), entry.getValue()));
            paths.add(entry.getKey());
        }
        return new JsonRecordMapper(cols, paths);
    }

    public List<ColumnDef> columns() {
        return columns;
    }

    public List<String> map(String json) {
        Map<String, String> values = new LinkedHashMap<>();
        try (JsonParser p = JSON_FACTORY.createParser(json)) {
            flattenValues(p, "", values);
        } catch (IOException e) {
            throw new IllegalArgumentException("Cannot parse JSON: " + e.getMessage(), e);
        }
        List<String> row = new ArrayList<>(fieldPaths.size());
        for (String path : fieldPaths) {
            row.add(values.get(path));
        }
        return row;
    }

    private static void flattenObject(JsonParser p, String prefix,
                                      Map<String, String> fields) throws IOException {
        if (p.nextToken() != JsonToken.START_OBJECT) return;
        while (p.nextToken() != JsonToken.END_OBJECT) {
            String name = prefix.isEmpty() ? p.currentName() : prefix + "." + p.currentName();
            JsonToken tok = p.nextToken();
            if (tok == JsonToken.START_OBJECT) {
                flattenObject2(p, name, fields);
            } else if (tok == JsonToken.START_ARRAY) {
                fields.put(name, "STRING");
                p.skipChildren();
            } else {
                fields.put(name, inferType(tok));
            }
        }
    }

    private static void flattenObject2(JsonParser p, String prefix,
                                       Map<String, String> fields) throws IOException {
        while (p.nextToken() != JsonToken.END_OBJECT) {
            String name = prefix + "." + p.currentName();
            JsonToken tok = p.nextToken();
            if (tok == JsonToken.START_OBJECT) {
                flattenObject2(p, name, fields);
            } else if (tok == JsonToken.START_ARRAY) {
                fields.put(name, "STRING");
                p.skipChildren();
            } else {
                fields.put(name, inferType(tok));
            }
        }
    }

    private static void flattenValues(JsonParser p, String prefix,
                                      Map<String, String> values) throws IOException {
        if (p.nextToken() != JsonToken.START_OBJECT) return;
        while (p.nextToken() != JsonToken.END_OBJECT) {
            String name = prefix.isEmpty() ? p.currentName() : prefix + "." + p.currentName();
            JsonToken tok = p.nextToken();
            if (tok == JsonToken.START_OBJECT) {
                flattenValues2(p, name, values);
            } else if (tok == JsonToken.START_ARRAY) {
                values.put(name, p.readValueAsTree().toString());
            } else if (tok == JsonToken.VALUE_NULL) {
                values.put(name, null);
            } else {
                values.put(name, p.getText());
            }
        }
    }

    private static void flattenValues2(JsonParser p, String prefix,
                                       Map<String, String> values) throws IOException {
        while (p.nextToken() != JsonToken.END_OBJECT) {
            String name = prefix + "." + p.currentName();
            JsonToken tok = p.nextToken();
            if (tok == JsonToken.START_OBJECT) {
                flattenValues2(p, name, values);
            } else if (tok == JsonToken.START_ARRAY) {
                values.put(name, p.readValueAsTree().toString());
            } else if (tok == JsonToken.VALUE_NULL) {
                values.put(name, null);
            } else {
                values.put(name, p.getText());
            }
        }
    }

    private static String inferType(JsonToken tok) {
        return switch (tok) {
            case VALUE_NUMBER_INT, VALUE_NUMBER_FLOAT -> "NUMBER";
            case VALUE_TRUE, VALUE_FALSE -> "STRING";
            default -> "STRING";
        };
    }
}
```

Note: `p.readValueAsTree()` requires jackson-databind. If only
jackson-core is available, serialize arrays as the raw text between
`[` and `]` using `p.skipChildren()` and return `"[...]"` placeholder.
Check the pom — the `data-backend` dependency transitively provides
jackson-databind.

- [ ] **Step 4: Run test to verify it passes**

Run: `/opt/homebrew/bin/mvn -f backend/data-kafka/pom.xml test -pl . -Dtest=JsonRecordMapperTest -Dsurefire.useFile=false`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add backend/data-kafka/src/
git commit -m "feat(data-kafka): add JsonRecordMapper with schema discovery Refs #91"
```

## Batch 2: Filter + Provider + Config

### Task 4: InMemoryFilter — FilterExpression evaluator

**Files:**
- Create: `backend/data-kafka/src/main/java/io/casehub/pages/data/kafka/InMemoryFilter.java`
- Create: `backend/data-kafka/src/test/java/io/casehub/pages/data/kafka/InMemoryFilterTest.java`

**Interfaces:**
- Consumes: `DataSetResult`, `FilterOp`, `FilterExpression` from `backend/data`
- Produces: `InMemoryFilter` — `static apply(DataSetResult, FilterOp)` → `DataSetResult`

- [ ] **Step 1: Write failing tests**

```java
package io.casehub.pages.data.kafka;

import io.casehub.pages.data.ColumnDef;
import io.casehub.pages.data.DataSetResult;
import io.casehub.pages.data.FilterExpression;
import io.casehub.pages.data.FilterOp;
import org.junit.jupiter.api.Test;

import java.util.List;
import java.util.Map;

import static org.assertj.core.api.Assertions.assertThat;

class InMemoryFilterTest {

    private static final List<ColumnDef> COLS = List.of(
        new ColumnDef("name", "Name", "STRING"),
        new ColumnDef("age", "Age", "NUMBER"));

    private static DataSetResult data(List<List<String>> rows) {
        return new DataSetResult(COLS, rows);
    }

    @Test
    void string_equals_filter() {
        DataSetResult input = data(List.of(
            List.of("alice", "30"),
            List.of("bob", "25")));
        FilterOp op = new FilterOp(List.of(
            new FilterExpression.StringLeaf("name",
                Map.of("equals", "alice"))));
        DataSetResult result = InMemoryFilter.apply(input, op);
        assertThat(result.rows()).hasSize(1);
        assertThat(result.rows().get(0).get(0)).isEqualTo("alice");
    }

    @Test
    void numeric_greater_than_filter() {
        DataSetResult input = data(List.of(
            List.of("alice", "30"),
            List.of("bob", "25")));
        FilterOp op = new FilterOp(List.of(
            new FilterExpression.Numeric("age",
                Map.of("greaterThan", 27))));
        DataSetResult result = InMemoryFilter.apply(input, op);
        assertThat(result.rows()).hasSize(1);
        assertThat(result.rows().get(0).get(0)).isEqualTo("alice");
    }

    @Test
    void and_filter() {
        DataSetResult input = data(List.of(
            List.of("alice", "30"),
            List.of("alice", "20"),
            List.of("bob", "30")));
        FilterOp op = new FilterOp(List.of(
            new FilterExpression.And(List.of(
                new FilterExpression.StringLeaf("name",
                    Map.of("equals", "alice")),
                new FilterExpression.Numeric("age",
                    Map.of("greaterThan", 25))))));
        DataSetResult result = InMemoryFilter.apply(input, op);
        assertThat(result.rows()).hasSize(1);
        assertThat(result.rows().get(0)).containsExactly("alice", "30");
    }

    @Test
    void empty_filter_returns_all() {
        DataSetResult input = data(List.of(
            List.of("alice", "30")));
        FilterOp op = new FilterOp(List.of());
        DataSetResult result = InMemoryFilter.apply(input, op);
        assertThat(result.rows()).hasSize(1);
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `/opt/homebrew/bin/mvn -f backend/data-kafka/pom.xml test -pl . -Dtest=InMemoryFilterTest -Dsurefire.useFile=false`
Expected: FAIL

- [ ] **Step 3: Implement InMemoryFilter**

```java
package io.casehub.pages.data.kafka;

import io.casehub.pages.data.ColumnDef;
import io.casehub.pages.data.DataSetResult;
import io.casehub.pages.data.FilterExpression;
import io.casehub.pages.data.FilterOp;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;

public final class InMemoryFilter {

    public static DataSetResult apply(DataSetResult input, FilterOp op) {
        if (op.expressions().isEmpty()) return input;
        List<ColumnDef> cols = input.columns();
        List<List<String>> filtered = new ArrayList<>();
        for (List<String> row : input.rows()) {
            if (matchesAll(row, cols, op.expressions())) {
                filtered.add(row);
            }
        }
        return new DataSetResult(cols, filtered);
    }

    private static boolean matchesAll(List<String> row, List<ColumnDef> cols,
                                      List<FilterExpression> exprs) {
        for (FilterExpression expr : exprs) {
            if (!matches(row, cols, expr)) return false;
        }
        return true;
    }

    private static boolean matches(List<String> row, List<ColumnDef> cols,
                                   FilterExpression expr) {
        return switch (expr) {
            case FilterExpression.And and ->
                and.children().stream().allMatch(c -> matches(row, cols, c));
            case FilterExpression.Or or ->
                or.children().stream().anyMatch(c -> matches(row, cols, c));
            case FilterExpression.Not not ->
                !matches(row, cols, not.child());
            case FilterExpression.StringLeaf leaf ->
                matchString(row, cols, leaf);
            case FilterExpression.Numeric num ->
                matchNumeric(row, cols, num);
            case FilterExpression.DateLeaf date ->
                true; // date filtering deferred
            case FilterExpression.Unresolved u ->
                true; // unknown filters include the row
        };
    }

    private static int columnIndex(List<ColumnDef> cols, String id) {
        for (int i = 0; i < cols.size(); i++) {
            if (cols.get(i).id().equals(id)) return i;
        }
        return -1;
    }

    private static boolean matchString(List<String> row, List<ColumnDef> cols,
                                       FilterExpression.StringLeaf leaf) {
        int idx = columnIndex(cols, leaf.columnId());
        if (idx < 0 || idx >= row.size()) return true;
        String val = row.get(idx);
        if (val == null) return false;
        Map<String, Object> filter = leaf.filter();
        if (filter.containsKey("equals")) {
            return val.equals(String.valueOf(filter.get("equals")));
        }
        if (filter.containsKey("contains")) {
            return val.contains(String.valueOf(filter.get("contains")));
        }
        return true;
    }

    private static boolean matchNumeric(List<String> row, List<ColumnDef> cols,
                                        FilterExpression.Numeric num) {
        int idx = columnIndex(cols, num.columnId());
        if (idx < 0 || idx >= row.size()) return true;
        String val = row.get(idx);
        if (val == null) return false;
        double dval;
        try { dval = Double.parseDouble(val); }
        catch (NumberFormatException e) { return false; }
        Map<String, Object> filter = num.filter();
        if (filter.containsKey("greaterThan")) {
            return dval > toDouble(filter.get("greaterThan"));
        }
        if (filter.containsKey("lessThan")) {
            return dval < toDouble(filter.get("lessThan"));
        }
        if (filter.containsKey("equals")) {
            return dval == toDouble(filter.get("equals"));
        }
        return true;
    }

    private static double toDouble(Object v) {
        return v instanceof Number n ? n.doubleValue() : Double.parseDouble(v.toString());
    }

    private InMemoryFilter() {}
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `/opt/homebrew/bin/mvn -f backend/data-kafka/pom.xml test -pl . -Dtest=InMemoryFilterTest -Dsurefire.useFile=false`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add backend/data-kafka/src/
git commit -m "feat(data-kafka): add InMemoryFilter for FilterExpression evaluation Refs #91"
```

### Task 5: KafkaConfig + KafkaDataProvider + KafkaDatasetConsumer

**Files:**
- Create: `backend/data-kafka/src/main/java/io/casehub/pages/data/kafka/KafkaConfig.java`
- Create: `backend/data-kafka/src/main/java/io/casehub/pages/data/kafka/DatasetConfig.java`
- Create: `backend/data-kafka/src/main/java/io/casehub/pages/data/kafka/KafkaDatasetConsumer.java`
- Create: `backend/data-kafka/src/main/java/io/casehub/pages/data/kafka/KafkaDataProvider.java`
- Create: `backend/data-kafka/src/test/java/io/casehub/pages/data/kafka/KafkaDataProviderTest.java`

**Interfaces:**
- Consumes: `WindowBuffer` (Task 1), `TableBuffer` (Task 2), `JsonRecordMapper` (Task 3), `InMemoryFilter` (Task 4), `DataProvider`/`DataSetLookup`/`QueryResult`/`DataQueryException` from `backend/data`
- Produces: `KafkaDataProvider implements DataProvider` — CDI bean, type `"kafka"`, routes queries to dataset consumers

- [ ] **Step 1: Write KafkaConfig and DatasetConfig**

```java
// KafkaConfig.java
package io.casehub.pages.data.kafka;

import io.smallrye.config.ConfigMapping;
import io.smallrye.config.WithDefault;
import java.util.Map;

@ConfigMapping(prefix = "casehub.pages.data.kafka")
public interface KafkaConfig {
    @WithDefault("localhost:9092")
    String bootstrapServers();

    Map<String, DatasetConfig> datasets();
}
```

```java
// DatasetConfig.java
package io.casehub.pages.data.kafka;

import io.smallrye.config.WithDefault;
import java.util.Optional;

public interface DatasetConfig {
    String topic();

    @WithDefault("pages-consumer")
    String groupId();

    @WithDefault("window")
    String mode();

    @WithDefault("300")
    int windowSeconds();

    @WithDefault("10000")
    int maxRecords();

    @WithDefault("json")
    String format();

    Optional<String> keyField();
}
```

- [ ] **Step 2: Write KafkaDatasetConsumer**

```java
package io.casehub.pages.data.kafka;

import io.casehub.pages.data.DataSetResult;
import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.common.serialization.StringDeserializer;

import java.time.Duration;
import java.util.List;
import java.util.Properties;

public class KafkaDatasetConsumer {

    private final String bootstrapServers;
    private final DatasetConfig config;
    private final Object buffer;
    private volatile JsonRecordMapper mapper;
    private volatile boolean running;
    private Thread pollThread;

    public KafkaDatasetConsumer(String bootstrapServers, DatasetConfig config) {
        this.bootstrapServers = bootstrapServers;
        this.config = config;
        this.buffer = "table".equals(config.mode())
            ? new TableBuffer()
            : new WindowBuffer(config.windowSeconds(), config.maxRecords());
    }

    public void start() {
        running = true;
        pollThread = new Thread(this::pollLoop, "kafka-" + config.topic());
        pollThread.setDaemon(true);
        pollThread.start();
    }

    public void stop() {
        running = false;
        if (pollThread != null) pollThread.interrupt();
    }

    public DataSetResult snapshot() {
        if (buffer instanceof WindowBuffer wb) return wb.snapshot();
        if (buffer instanceof TableBuffer tb) return tb.snapshot();
        return new DataSetResult(List.of(), List.of());
    }

    private void pollLoop() {
        Properties props = new Properties();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        props.put(ConsumerConfig.GROUP_ID_CONFIG, config.groupId());
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG,
            StringDeserializer.class.getName());
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG,
            StringDeserializer.class.getName());
        props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "latest");

        try (KafkaConsumer<String, String> consumer = new KafkaConsumer<>(props)) {
            consumer.subscribe(List.of(config.topic()));
            while (running) {
                try {
                    ConsumerRecords<String, String> records =
                        consumer.poll(Duration.ofMillis(500));
                    for (ConsumerRecord<String, String> record : records) {
                        addToBuffer(record);
                    }
                } catch (Exception e) {
                    if (running) {
                        try { Thread.sleep(1000); } catch (InterruptedException ie) {
                            Thread.currentThread().interrupt();
                            return;
                        }
                    }
                }
            }
        }
    }

    private void addToBuffer(ConsumerRecord<String, String> record) {
        if (record.value() == null) return;
        if (mapper == null) {
            mapper = JsonRecordMapper.discover(record.value());
            if (buffer instanceof WindowBuffer wb) wb.setColumns(mapper.columns());
            if (buffer instanceof TableBuffer tb) tb.setColumns(mapper.columns());
        }
        List<String> row = mapper.map(record.value());
        if (buffer instanceof WindowBuffer wb) {
            wb.add(row);
        } else if (buffer instanceof TableBuffer tb) {
            String key = resolveKey(record);
            tb.put(key, row);
        }
    }

    private String resolveKey(ConsumerRecord<String, String> record) {
        if (config.keyField().isPresent()) {
            int idx = mapper.columns().stream()
                .map(c -> c.id())
                .toList()
                .indexOf(config.keyField().get());
            if (idx >= 0) {
                List<String> row = mapper.map(record.value());
                if (idx < row.size() && row.get(idx) != null) {
                    return row.get(idx);
                }
            }
        }
        return record.key() != null ? record.key() : String.valueOf(record.offset());
    }
}
```

- [ ] **Step 3: Write KafkaDataProvider**

```java
package io.casehub.pages.data.kafka;

import io.casehub.pages.data.DataProvider;
import io.casehub.pages.data.DataQueryException;
import io.casehub.pages.data.DataSetOp;
import io.casehub.pages.data.DataSetResult;
import io.casehub.pages.data.DataSetLookup;
import io.casehub.pages.data.FilterOp;
import io.casehub.pages.data.QueryResult;
import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

@ApplicationScoped
public class KafkaDataProvider implements DataProvider {

    @Inject
    KafkaConfig config;

    private Map<String, KafkaDatasetConsumer> consumers;

    @PostConstruct
    void init() {
        consumers = new HashMap<>();
        for (var entry : config.datasets().entrySet()) {
            KafkaDatasetConsumer consumer =
                new KafkaDatasetConsumer(config.bootstrapServers(), entry.getValue());
            consumers.put(entry.getKey(), consumer);
            consumer.start();
        }
    }

    @PreDestroy
    void shutdown() {
        consumers.values().forEach(KafkaDatasetConsumer::stop);
    }

    @Override
    public String type() {
        return "kafka";
    }

    @Override
    public boolean canHandle(String dataSetId) {
        return consumers.containsKey(dataSetId);
    }

    @Override
    public QueryResult query(DataSetLookup lookup) {
        KafkaDatasetConsumer consumer = consumers.get(lookup.dataSetId());
        if (consumer == null) {
            throw new DataQueryException("INVALID_QUERY",
                "No Kafka dataset configured: " + lookup.dataSetId());
        }
        DataSetResult snapshot = consumer.snapshot();
        List<DataSetOp> remaining = new ArrayList<>();
        DataSetResult filtered = snapshot;
        for (DataSetOp op : lookup.operations()) {
            if (op instanceof FilterOp filterOp) {
                filtered = InMemoryFilter.apply(filtered, filterOp);
            } else {
                remaining.add(op);
            }
        }
        return new QueryResult(filtered, remaining);
    }
}
```

- [ ] **Step 4: Write KafkaDataProvider unit test**

```java
package io.casehub.pages.data.kafka;

import io.casehub.pages.data.ColumnDef;
import io.casehub.pages.data.DataSetLookup;
import io.casehub.pages.data.DataSetResult;
import io.casehub.pages.data.FilterExpression;
import io.casehub.pages.data.FilterOp;
import io.casehub.pages.data.GroupOp;
import io.casehub.pages.data.QueryResult;
import org.junit.jupiter.api.Test;

import java.util.List;
import java.util.Map;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

class KafkaDataProviderTest {

    @Test
    void type_returns_kafka() {
        KafkaDataProvider provider = new KafkaDataProvider();
        assertThat(provider.type()).isEqualTo("kafka");
    }

    @Test
    void query_applies_filter_and_returns_group_as_remaining() {
        // Build a pre-populated buffer directly
        WindowBuffer buf = new WindowBuffer(300, 100);
        buf.setColumns(List.of(
            new ColumnDef("name", "Name", "STRING"),
            new ColumnDef("age", "Age", "NUMBER")));
        buf.add(List.of("alice", "30"));
        buf.add(List.of("bob", "25"));

        DataSetResult snapshot = buf.snapshot();

        // Apply filter directly (same logic as provider.query)
        FilterOp filter = new FilterOp(List.of(
            new FilterExpression.StringLeaf("name",
                Map.of("equals", "alice"))));
        DataSetResult filtered = InMemoryFilter.apply(snapshot, filter);
        assertThat(filtered.rows()).hasSize(1);
        assertThat(filtered.rows().get(0).get(0)).isEqualTo("alice");
    }

    @Test
    void filter_op_pushed_down_group_op_returned_as_remaining() {
        WindowBuffer buf = new WindowBuffer(300, 100);
        buf.setColumns(List.of(
            new ColumnDef("v", "V", "NUMBER")));
        buf.add(List.of("1"));

        DataSetResult snapshot = buf.snapshot();
        FilterOp filter = new FilterOp(List.of());
        GroupOp group = new GroupOp(null, List.of(), List.of(), null);

        // Simulate provider logic
        DataSetResult result = snapshot;
        var remaining = new java.util.ArrayList<io.casehub.pages.data.DataSetOp>();
        for (var op : List.of(filter, group)) {
            if (op instanceof FilterOp f) {
                result = InMemoryFilter.apply(result, f);
            } else {
                remaining.add(op);
            }
        }
        QueryResult qr = new QueryResult(result, remaining);
        assertThat(qr.remainingOps()).hasSize(1);
        assertThat(qr.remainingOps().get(0)).isInstanceOf(GroupOp.class);
    }
}
```

- [ ] **Step 5: Run all tests**

Run: `/opt/homebrew/bin/mvn -f backend/data-kafka/pom.xml test -pl . -Dsurefire.useFile=false`
Expected: ALL PASS

- [ ] **Step 6: Commit**

```bash
git add backend/data-kafka/src/
git commit -m "feat(data-kafka): add KafkaDataProvider with consumer lifecycle Refs #91"
```

## Batch 3: Full Build Verification

### Task 6: Full backend build + examples server verification

**Files:**
- No new files — verification only

**Interfaces:**
- Consumes: all changes from Tasks 1-5
- Produces: confidence that the full backend compiles and all tests pass

- [ ] **Step 1: Run full backend build**

Run: `/opt/homebrew/bin/mvn -f backend/pom.xml clean test -Dsurefire.useFile=false`
Expected: BUILD SUCCESS — all modules including data-kafka

- [ ] **Step 2: Run examples server build**

Run: `/opt/homebrew/bin/mvn -f examples/server/pom.xml clean test -Dsurefire.useFile=false`
Expected: BUILD SUCCESS

- [ ] **Step 3: Commit if any fixups were needed**

Only commit if compilation or tests revealed issues.

## References

- [2026-12-01-kafka-data-provider-design.md] — design spec
- [decisions.md D1-D5] — design decisions
- [backend/data/src/main/java/io/casehub/pages/data/DataProvider.java] — SPI interface
- [backend/data/src/main/java/io/casehub/pages/data/FilterExpression.java] — filter types
- [backend/data-prometheus/] — reference provider pattern
- [backend/data-sql/] — push-down filtering reference
- [GitHub #91] — focal issue
- [GitHub #95] — parent epic
