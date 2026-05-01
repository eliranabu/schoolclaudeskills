---
name: kafka-expert
description: >
  Event streaming, consumer groups, offsets, schema registry, and Kafka Connect.
  Activate when building Kafka-based event streaming systems.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Kafka Expert

## When to Activate
- Designing event streaming architecture
- Setting up Kafka producers and consumers
- Managing consumer group offsets
- Integrating with schema registry

## Core Patterns

- **Topic design**: One topic per event type; partition by entity ID for ordering; enough partitions for parallelism
- **Partition count**: Start with max_consumers * 2; can increase but not decrease without downtime
- **Consumer groups**: Each group processes all messages; multiple groups = multiple independent consumers
- **At-least-once vs exactly-once**: Default is at-least-once; idempotent consumers are simpler than exactly-once
- **Offset management**: Commit after processing (not before) — commit before = data loss on restart
- **Retention**: Default 7 days; event sourcing needs forever (`retention.ms = -1`)
- **Schema registry**: Confluent Schema Registry with Avro/Protobuf — enforce schema evolution compatibility
- **Kafka Connect**: CDC with Debezium for Postgres/MySQL — capture every DB change as event
- **Dead letter queue (DLQ)**: Failed messages go to `topic-name-dlq` — inspect and replay
- **Compaction**: `cleanup.policy=compact` for state topics — keeps latest value per key forever

## Example Usage

```typescript
// Node.js producer with KafkaJS
import { Kafka } from 'kafkajs';

const kafka = new Kafka({ clientId: 'my-app', brokers: ['kafka:9092'] });
const producer = kafka.producer({ idempotent: true }); // Exactly-once producer

await producer.connect();
await producer.send({
  topic: 'user-events',
  messages: [
    {
      key: userId,           // Partition by user — same user events stay ordered
      value: JSON.stringify({ type: 'USER_CREATED', userId, email, ts: Date.now() }),
      headers: { eventType: 'USER_CREATED', version: '1' }
    }
  ]
});

// Consumer
const consumer = kafka.consumer({ groupId: 'email-service' });
await consumer.connect();
await consumer.subscribe({ topic: 'user-events', fromBeginning: false });

await consumer.run({
  eachMessage: async ({ topic, partition, message }) => {
    const event = JSON.parse(message.value!.toString());

    try {
      await processEvent(event);
      // Offset committed automatically after this returns
    } catch (err) {
      await sendToDLQ(topic, message, err);
      // Still commit — don't block partition on bad message
    }
  }
});
```

## Key Principles
1. Commit offsets AFTER processing, not before — before means lost messages on crash
2. Idempotent consumers beat exactly-once semantics in complexity — design for it from start
3. Dead letter queues are required in production — bad messages silently block partitions without them
4. Partition count determines max parallelism — can't reduce; plan capacity carefully upfront
5. Schema registry prevents breaking changes from reaching consumers — use with Avro/Protobuf
