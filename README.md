# Real-Time-Customer-Journey-Analytics-Pipeline

⚠️ Work in Progress: This project is currently under active development. Kafka and Flink components are operational. Apache Druid integration and Metabase dashboards are in progress.
A real-time data pipeline for analyzing end-to-end customer journeys on a streaming platform, replacing traditional batch-based reporting with near real-time insights. This event-driven architecture processes user interactions as they happen, enabling immediate funnel optimization and engagement tracking.
Architecture
User Events → Kafka → Flink → Druid → Metabase
              (Ingest) (Process) (Store) (Visualize)
Components

Apache Kafka: High-throughput event ingestion and message streaming
Apache Flink: Stateful stream processing with exactly-once semantics
Apache Druid: Sub-second OLAP analytics engine (In Progress)
Metabase: Interactive dashboards and business intelligence (Planned)

Current Status
✅ Completed
 Kafka cluster setup and configuration
 Event producer implementation
 Flink streaming jobs with stateful processing
 Exactly-once delivery guarantees
 Local environment with Docker Compose

🚧 In Progress
 Apache Druid integration
 Real-time ingestion spec configuration
 Druid schema optimization

📋 Planned
 Metabase dashboard development
 Funnel analysis visualizations
 User engagement metrics
 Performance monitoring and alerting

Key Features
Real-Time Processing: Events processed within seconds of occurrence
Exactly-Once Semantics: Guaranteed consistency using Flink's checkpointing
Horizontal Scalability: Architecture designed for production-grade workloads
Event-Driven: Loosely coupled microservices architecture
Current Throughput: ~1K events/second (local development)
