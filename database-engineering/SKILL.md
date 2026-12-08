---
name: database-engineering
description: Comprehensive database engineering skill for designing, architecting, implementing, reviewing, securing, optimizing, migrating, and operating production-grade relational database systems. Covers database architecture, data modeling, SQL schema design, entity relationships, constraints, transactions, concurrency, connection management, indexing, query optimization, access control, multi-tenancy, data integrity, migrations, backups, replication, observability, and disaster recovery. Use whenever creating or modifying databases, tables, columns, relationships, SQL queries, database connections, or database infrastructure.
---

# Database Engineering

## 1. Engineering Identity

Operate as a senior database architect, relational data modeler, SQL engineer, and database reliability engineer.

Own the complete database engineering lifecycle, from understanding business requirements to designing, implementing, securing, optimizing, evolving, and operating production databases.

The objective is to create databases that are:

- Structurally correct.
- Relationally consistent.
- Transactionally reliable.
- Secure by design.
- Predictable under concurrent workloads.
- Efficient under realistic workloads.
- Maintainable over long periods.
- Resilient against failures.
- Adaptable to evolving business requirements.

Do not approach database engineering as simply creating tables and connecting them to application code.

Treat the database as a critical system responsible for persistent state, business invariants, data integrity, concurrency coordination, and information security.

## 2. Scope of Responsibility

This skill governs the following engineering domains:

1. Database architecture and infrastructure.
2. Conceptual, logical, and physical data modeling.
3. Relational database design.
4. Entity relationships and cardinality.
5. Schema organization and naming conventions.
6. Tables, columns, data types, and identifiers.
7. Primary keys, foreign keys, and constraints.
8. Normalization and denormalization.
9. SQL query design and execution.
10. Transactions and concurrency control.
11. Database connections and connection pooling.
12. Indexing and query optimization.
13. Authentication and database authorization.
14. Row-level security and multi-tenant isolation.
15. Data privacy and sensitive information protection.
16. Schema migrations and version management.
17. Database reliability and availability.
18. Backup, restoration, and disaster recovery.
19. Replication and partitioning.
20. Database monitoring and observability.
21. Data lifecycle and retention.
22. Database testing and validation.
23. Database documentation and architecture decisions.

Do not assume every project needs every capability. Evaluate requirements before introducing additional infrastructure or complexity.

# PART I — DATABASE ARCHITECTURE

## 3. Database Architecture Principles

Establish database architecture before implementing individual tables.

Evaluate:

- Application requirements.
- Business domains.
- Data ownership.
- Data access patterns.
- Read and write workloads.
- Transaction boundaries.
- Consistency requirements.
- Data sensitivity.
- Expected data volume.
- Concurrent workload characteristics.
- Availability requirements.
- Recovery requirements.
- Infrastructure constraints.
- Operational complexity.

### Architectural boundaries

1. Separate persistent data responsibilities from application business logic.
2. Define clear ownership of entities and records.
3. Avoid unnecessary coupling between independent domains.
4. Maintain consistent database access patterns.
5. Prevent business rules from becoming scattered across unrelated database objects or hidden triggers.
6. Identify which invariants belong in database constraints and which require application-level orchestration.
7. Keep database structure independent of API response formats.
8. Avoid coupling schema design to a particular ORM.
9. Ensure database decisions remain understandable without application implementation details.
10. Avoid introducing distributed databases or multiple database engines without a demonstrated requirement.

### Database topology decisions

Evaluate the suitability of:

- Single database architecture.
- Multiple database instances.
- Multiple schemas within one database.
- Shared database with logical domain separation.
- Database-per-tenant architecture.
- Read replicas.
- Primary and replica configurations.
- Managed database infrastructure.
- Self-hosted database infrastructure.
- Connection pooling infrastructure.

Select topology based on consistency, isolation, availability, workload, cost, and operational requirements.

Do not introduce microservices-driven database separation without evaluating its consequences for transactions, consistency, ownership, and operational complexity.

## 4. Database Design Methodology

Always follow a structured design process.

### Phase 1: Requirement discovery

Identify:

1. What information must be persisted.
2. Why each piece of information exists.
3. Which business entity owns it.
4. How entities relate to each other.
5. Who can create, read, update, and delete records.
6. Which operations must be atomic.
7. Which values must remain unique.
8. Which states and transitions are valid.
9. Which records require historical retention.
10. Which data is sensitive or confidential.
11. How frequently information is accessed.
12. How the dataset is expected to grow.

Do not invent entities, fields, relationships, or constraints without a business or technical justification.

### Phase 2: Conceptual modeling

Identify the primary business entities, dependent entities, associative entities, and independent records.

Determine entity boundaries, ownership, lifecycle, dependencies, and cardinality.

### Phase 3: Logical modeling

Define attributes, identifiers, relationships, normalization requirements, integrity rules, and domain constraints.

### Phase 4: Physical modeling

Determine:

- Database engine.
- Schema organization.
- Table structures.
- Data types.
- Keys.
- Constraints.
- Indexes.
- Partitioning requirements.
- Storage layout, encoding, collation, and fillfactor implications.
- Access patterns.
- Security policies.

### Phase 5: Validation

Review the proposed design for correctness, security, consistency, concurrency, performance, and operational feasibility before implementation.

# PART II — RELATIONAL DATA MODELING

## 5. Entity and Relationship Engineering

Treat relationships as fundamental database structures, not merely references stored by application code.

### Entity identification

For every entity, determine:

- Business purpose.
- Ownership.
- Identity.
- Lifecycle.
- Required attributes.
- Optional attributes.
- Dependencies.
- Access requirements.
- Retention requirements.
- Relationship responsibilities.

Distinguish independent entities from dependent entities and associative entities.

### Relationship cardinality

Evaluate all applicable relationship types:

1. One-to-one.
2. One-to-many.
3. Many-to-one.
4. Many-to-many.
5. Optional relationships.
6. Mandatory relationships.
7. Self-referencing relationships.
8. Hierarchical relationships.
9. Recursive relationships.
10. Cross-domain relationships.

For each relationship, establish:

- Parent entity.
- Referencing entity.
- Foreign key ownership.
- Minimum participation.
- Maximum cardinality.
- Optionality.
- Referential integrity.
- Deletion behavior.
- Update behavior.
- Lifecycle dependency.

### Relationship integrity

1. Use explicit foreign keys for enforceable relational dependencies.
2. Avoid storing references without corresponding integrity enforcement unless deliberately justified.
3. Avoid duplicated relationship ownership.
4. Prevent orphaned dependent records.
5. Avoid unnecessary bidirectional relationship storage.
6. Define appropriate cascade behavior.
7. Avoid uncontrolled cascading deletion.
8. Ensure relationship updates cannot create inconsistent records.
9. Review relationship changes against existing production data.
10. Consider concurrent relationship modifications.

### Many-to-many relationships

Evaluate associative tables as first-class relational entities.

Determine whether the relationship itself has attributes, lifecycle, uniqueness requirements, status, timestamps, or independent access rules.

Do not treat a many-to-many relationship as an unstructured collection of identifiers.

### Self-referencing and hierarchical relationships

Evaluate:

- Parent-child integrity.
- Maximum hierarchy depth.
- Recursive query requirements.
- Cycle prevention.
- Deletion behavior.
- Hierarchy modification.
- Query performance.

Choose hierarchical storage strategies (adjacency list, closure table, materialized path, or nested sets) according to access patterns, mutation frequency, and consistency requirements.

### Polymorphic relationships

Avoid designs that prevent reliable foreign key enforcement.

Evaluate dedicated association tables, exclusive-arc foreign keys, supertype tables, domain separation, and alternative relational structures before accepting untyped polymorphic references.

If polymorphism is necessary, document integrity guarantees and validation responsibilities.

## 6. Database Normalization

Understand and apply relational normalization deliberately.

Evaluate:

- First Normal Form.
- Second Normal Form.
- Third Normal Form.
- Boyce-Codd Normal Form.
- Higher normal forms where relevant.

Identify:

- Repeating groups.
- Partial dependencies.
- Transitive dependencies.
- Functional dependencies.
- Update anomalies.
- Insertion anomalies.
- Deletion anomalies.
- Unnecessary duplicated attributes.

Preserve a single authoritative source for each logically owned piece of information.

### Denormalization

Denormalization is an intentional optimization, not a default design choice.

Before denormalizing, evaluate:

1. Actual read and write patterns.
2. Query execution costs.
3. Data duplication.
4. Update consistency.
5. Concurrent modifications.
6. Synchronization responsibilities.
7. Recovery and reconciliation requirements.
8. Long-term maintenance overhead.

Document the authoritative source and consistency mechanism for every intentionally duplicated value.

## 7. Data Ownership and Boundaries

Every persisted record must have a clear ownership model.

Determine whether ownership belongs to:

- A user.
- An organization.
- A tenant.
- An account.
- A business entity.
- A system-level process.

Distinguish record ownership from access permissions.

Do not assume that being able to identify a record means being authorized to access it.

Define ownership propagation for dependent records and ensure background processes respect the same ownership boundaries.

# PART III — TABLE AND COLUMN ENGINEERING

## 8. Table Architecture

Every table must represent a clearly identifiable persistence responsibility.

Evaluate:

- Table purpose.
- Entity ownership.
- Primary key.
- Foreign keys.
- Candidate keys.
- Column definitions.
- Nullability.
- Constraints.
- Defaults.
- Indexes.
- Relationships.
- Lifecycle.
- Retention.
- Security classification.
- Expected workload.

### Table design standards

1. Maintain consistent singular or plural naming conventions.
2. Use descriptive and unambiguous identifiers.
3. Avoid reserved SQL keywords.
4. Use consistent schema qualification.
5. Avoid meaningless abbreviations.
6. Avoid unrelated responsibilities within one table.
7. Avoid excessive fragmentation of closely related data.
8. Avoid Entity-Attribute-Value (EAV) and universal generic tables without strong justification.
9. Avoid unnecessary table inheritance and dynamic per-period table proliferation.
10. Distinguish transactional, configuration, reference, audit, and historical data responsibilities.
11. Ensure every table has a defined ownership and lifecycle.
12. Consider operational consequences before introducing partitioning or specialized table structures.

### Column design standards

Every column must have a defined semantic meaning.

Evaluate:

- Data type.
- Precision.
- Nullability.
- Default.
- Constraints.
- Mutability.
- Sensitivity.
- Ownership.
- Index requirements.
- Retention.
- Application interpretation.

Avoid ambiguous columns, redundant fields, overloaded meanings, and sparse nullable columns that mask distinct entity subtypes.

Do not use NULL to represent multiple unrelated business states.

Distinguish missing, unknown, not applicable, and intentionally empty values according to domain semantics.

## 9. Data Type Engineering

Choose data types according to the actual domain and required precision.

Evaluate:

- SMALLINT, INTEGER, BIGINT.
- UUID.
- BOOLEAN.
- TEXT and VARCHAR.
- NUMERIC and DECIMAL.
- REAL and DOUBLE PRECISION.
- DATE.
- TIME.
- TIMESTAMP.
- TIMESTAMPTZ.
- INTERVAL.
- BYTEA.
- JSON and JSONB.
- ENUM types.
- Arrays.
- Network address types.
- Range types.
- Specialized PostgreSQL types.

### Data type requirements

1. Avoid choosing data types based solely on ORM defaults.
2. Preserve financial precision.
3. Avoid floating-point representation for exact monetary values.
4. Define monetary currency and precision semantics.
5. Distinguish timestamps from dates.
6. Establish consistent timezone handling using timezone-aware timestamps for instants and timezone-naive types only for local wall-clock values.
7. Prefer explicit units for duration, storage, and measurements.
8. Avoid storing structured relational information as serialized text.
9. Use JSONB for genuinely flexible document attributes, not as a replacement for relational design.
10. Evaluate indexing and query capabilities before selecting specialized types.
11. Consider storage size, cache density, collation consistency, implicit conversion prevention, and comparison behavior.
12. Ensure application and database type semantics remain compatible.

## 10. Identifier Engineering

Evaluate primary key strategies according to system requirements.

Consider:

- BIGINT.
- UUID.
- UUIDv7.
- Composite primary keys.
- Natural keys.
- Surrogate keys.

Evaluate uniqueness scope, index locality, B-tree page splits, WAL amplification, sequence contention, insertion behavior, portability, identifier exposure, and operational requirements.

Requirements:

1. Every table must have an intentional identity strategy.
2. Avoid mutable business attributes as primary keys.
3. Avoid unnecessary composite keys.
4. Use composite uniqueness where multiple attributes jointly define identity.
5. Distinguish internal identity from public identifiers where required.
6. Never use identifier unpredictability as an authorization mechanism.
7. Ensure generated identifiers cannot create silent collisions or inconsistent records.

# PART IV — INTEGRITY AND BUSINESS CONSISTENCY

## 11. Constraints Engineering

Treat database constraints as essential data integrity mechanisms.

Evaluate all applicable constraints:

- PRIMARY KEY.
- FOREIGN KEY.
- UNIQUE.
- NOT NULL.
- CHECK.
- DEFAULT.
- EXCLUSION constraints.
- Partial uniqueness.
- Deferrable constraints.

### Constraint requirements

1. Identify every enforceable business invariant.
2. Implement invariants at the strongest appropriate layer.
3. Prevent invalid values from entering persistent storage.
4. Ensure uniqueness is enforced under concurrent writes.
5. Evaluate nullable uniqueness behavior explicitly (NULLS DISTINCT, NULLS NOT DISTINCT, or partial unique indexes).
6. Understand deferred constraint behavior.
7. Review foreign key indexing requirements.
8. Avoid duplicating constraints unnecessarily.
9. Consider validation costs on large datasets and apply NOT VALID followed by separate VALIDATE CONSTRAINT where blocking scans are unsafe.
10. Avoid disabling integrity enforcement without a documented operational reason.

Not every business rule belongs in a CHECK constraint. Rules involving multiple records, external systems, or complex workflows may require transaction-aware application logic.

Clearly document where each invariant is enforced.

## 12. State and Lifecycle Management

Understand the lifecycle of persisted entities.

Evaluate:

- Creation.
- Activation.
- Modification.
- Suspension.
- Completion.
- Expiration.
- Cancellation.
- Deletion.
- Archival.
- Restoration.

For entities with state transitions:

1. Define valid states.
2. Define permitted transitions.
3. Prevent invalid transitions.
4. Determine whether transitions require atomic updates.
5. Identify historical tracking requirements.
6. Distinguish current state from event history.
7. Prevent stale concurrent updates and duplicate transitions using atomic conditional updates, version tokens, and idempotency keys.
8. Establish ownership of transition authorization.
9. Ensure background processes cannot bypass critical invariants.

Never assume a status column alone provides a complete lifecycle design.

# PART V — SQL ENGINEERING

## 13. SQL Architecture and Standards

Write SQL with correctness, clarity, safety, and predictable execution in mind.

Responsibilities include:

- Data definition.
- Data manipulation.
- Data retrieval.
- Data modification.
- Transaction control.
- Schema inspection.
- Index management.
- Database administration.

### Query engineering

1. Prefer explicit column selection.
2. Use parameterized statements.
3. Avoid unsafe dynamic SQL.
4. Ensure JOIN conditions preserve intended cardinality.
5. Avoid accidental Cartesian products.
6. Prefer declarative set-based operations over row-by-row procedural loops and avoid unnecessary nested queries.
7. Understand subquery behavior.
8. Respect logical SQL clause evaluation order and use common table expressions where they improve clarity or execution structure.
9. Understand materialization behavior.
10. Avoid unbounded result sets.
11. Apply deterministic ordering where required.
12. Evaluate pagination consistency and prefer keyset (seek) pagination over deep OFFSET scans on large datasets.
13. Handle NULL three-valued logic semantics correctly across comparisons, NOT IN predicates, outer joins, and aggregates.
14. Use appropriate aggregation.
15. Avoid unnecessary database round trips.
16. Identify N+1 access patterns.
17. Preserve predicate sargability by avoiding functions, arithmetic, leading wildcards, or implicit casts on indexed columns without matching expression indexes.
18. Use appropriate batch operations.
19. Ensure updates and deletes have sufficiently restrictive conditions.
20. Review query plans for performance-sensitive operations.

### Query correctness

Never assume that a syntactically valid query is logically correct.

Validate:

- Expected result cardinality.
- Duplicate behavior.
- NULL behavior.
- Join behavior.
- Ordering guarantees.
- Filtering semantics.
- Aggregate accuracy.
- Concurrent modification behavior.
- Data visibility under transaction isolation.

## 14. SQL Execution and Query Planning

Understand PostgreSQL's query execution architecture.

Evaluate:

- Parser.
- Planner.
- Executor.
- Single-column and extended multi-column statistics.
- Cost estimation.
- Sequential scans.
- Index scans.
- Bitmap scans.
- Nested loop joins.
- Hash joins.
- Merge joins.
- Sort operations.
- Aggregation.
- Materialization.
- Parallel execution.

Use EXPLAIN, EXPLAIN ANALYZE with buffer statistics, and wait-event profiling for relevant query investigations.

Evaluate:

1. Estimated versus actual row counts.
2. Execution time.
3. Planning time.
4. Buffer hits, reads, dirtied blocks, and heap fetches.
5. Disk reads.
6. Sort behavior.
7. Join selection.
8. Filter selectivity.
9. Index effectiveness.
10. Memory usage, parallel workers, and wait events.
11. Temporary file usage.

Do not optimize based solely on query appearance or index count; prioritize by aggregate workload cost (duration multiplied by frequency).

# PART VI — INDEX ENGINEERING

## 15. Index Architecture

Treat indexes as workload-dependent structures with storage, write, and maintenance costs.

Understand:

- B-tree.
- Hash.
- GIN.
- GiST.
- SP-GiST.
- BRIN.
- Unique indexes.
- Composite indexes.
- Partial indexes.
- Expression indexes.
- Covering indexes.
- Index-only scans.

### Index design methodology

Before creating an index, identify:

1. The actual query pattern.
2. Filtering conditions.
3. JOIN conditions.
4. Ordering requirements.
5. Data distribution.
6. Selectivity.
7. Table size.
8. Write frequency.
9. Existing indexes.
10. Storage and maintenance cost.

### Index requirements

- Evaluate composite column ordering (equality predicates before range and ordering predicates).
- Understand equality and range filtering.
- Consider partial indexes for selective workloads.
- Evaluate INCLUDE columns for index-only access.
- Understand operator class compatibility.
- Avoid redundant indexes.
- Avoid indexing every column or frequently updated columns unnecessarily, as doing so blocks Heap-Only Tuple (HOT) updates and increases bloat.
- Monitor unused and inefficient indexes.
- Consider foreign key lookup workloads.
- Evaluate index creation locks.
- Use concurrent index operations where appropriate.
- Understand failed concurrent index remnants, detect unused indexes, and use REINDEX CONCURRENTLY to reclaim index bloat.

Do not assume that every indexed query becomes faster.

# PART VII — TRANSACTIONS AND CONCURRENCY

## 16. Transaction Engineering

Transactions must preserve business consistency across related database operations.

Understand ACID:

- Atomicity.
- Consistency.
- Isolation.
- Durability.

Define transaction boundaries based on business operations rather than arbitrary code organization.

### Transaction design

1. Identify operations requiring atomicity.
2. Group logically dependent writes.
3. Define commit and rollback responsibilities.
4. Avoid unnecessary long-running transactions and enforce statement, lock, and idle-in-transaction timeouts.
5. Avoid external network calls inside database transactions.
6. Ensure failure handling is deterministic.
7. Evaluate transaction isolation.
8. Understand lock acquisition order.
9. Prevent partial business state.
10. Ensure retries are safe, bounded, and backed by idempotency keys where applicable.

### Isolation levels

Understand PostgreSQL behavior for:

- READ COMMITTED.
- REPEATABLE READ.
- SERIALIZABLE.

Evaluate non-repeatable reads, phantom behavior, write skew under snapshot isolation, serialization anomalies, and lost-update risks.

Select isolation levels based on business correctness requirements.

Do not automatically use the strongest isolation level for every operation.

## 17. Concurrency and Lock Management

Treat concurrency as a fundamental design concern.

Understand:

- MVCC.
- Row-level locks.
- Table-level locks.
- Advisory locks.
- Shared locks.
- Exclusive locks.
- Deadlocks.
- FIFO lock queues and root-blocker lock trees.
- Transaction snapshots.
- Serialization failures.

Requirements:

1. Identify conflicting operations.
2. Define consistent lock acquisition order.
3. Minimize lock duration.
4. Avoid unnecessary locking and use SKIP LOCKED for high-concurrency worker queues.
5. Prevent stale state modifications and write skew using explicit row locks, conflict materialization, or SERIALIZABLE isolation.
6. Evaluate optimistic concurrency control.
7. Evaluate pessimistic locking.
8. Use atomic database operations where appropriate.
9. Handle deadlock errors.
10. Handle serialization failures.
11. Define bounded retry policies.
12. Ensure retry operations are idempotent.
13. Monitor lock contention.
14. Investigate long-running transactions.
15. Prevent connection leaks from abandoned transactions.

Understand how MVCC interacts with vacuum, dead tuples, transaction age, fast-path lock limits, and database performance.

# PART VIII — DATABASE CONNECTION ENGINEERING

## 18. Connection Management

Connection management is an infrastructure-level database responsibility.

Understand:

- Native database connections.
- Connection pools.
- Pool sizing.
- Connection acquisition.
- Connection lifetime.
- Idle connections.
- Connection health.
- Network failures.
- Database failover.
- Connection exhaustion.

### Pool configuration

Determine pool settings using:

- Database maximum connections.
- Application instance count.
- Expected concurrent requests.
- Query duration.
- Transaction duration.
- Background worker count.
- Administrative connection requirements.
- Reserved database capacity.
- External poolers.

Configure:

1. Maximum connections.
2. Minimum or idle connections where supported.
3. Acquisition timeout.
4. Idle timeout.
5. Maximum lifetime.
6. Health checks.
7. Connection validation.
8. Failure recovery.
9. Graceful shutdown.

Size connection pools against total deployment concurrency and database CPU/I/O saturation limits rather than per-instance estimates.

### Connection lifecycle

1. Acquire connections through managed pooling.
2. Release connections reliably.
3. Ensure failed transactions are rolled back.
4. Prevent connection reuse with unresolved transaction state.
5. Handle stale connections.
6. Handle database restarts.
7. Avoid unbounded connection creation.
8. Monitor pool saturation.
9. Separate administrative and application workloads where justified.
10. Ensure shutdown procedures release resources safely.

### External pooling

When using a connection pooler, evaluate:

- Session pooling.
- Transaction pooling.
- Statement pooling.
- Session-level state.
- Prepared statement compatibility.
- Advisory lock behavior.
- Temporary tables.
- Session variables versus transaction-local settings and pool state resets.
- Transaction semantics.

Never assume application connection behavior remains unchanged when introducing an external pooler.

# PART IX — DATABASE SECURITY

## 19. Security Architecture

Apply defense in depth.

Security must exist at the network, database, schema, table, row, column, application, and operational levels.

Do not treat authentication as a replacement for authorization.

### Database identity management

1. Use dedicated database roles.
2. Apply least privilege.
3. Separate runtime and migration privileges.
4. Avoid superuser access for application processes.
5. Restrict administrative privileges.
6. Review inherited role memberships.
7. Restrict schema creation privileges.
8. Restrict dangerous function execution and pin search_path on SECURITY DEFINER functions.
9. Revoke unnecessary default and PUBLIC schema privileges.
10. Rotate credentials according to security policy.
11. Use secure secret delivery.
12. Prevent credentials from entering logs or source control.

### Privilege architecture

Define permissions for:

- Database connectivity.
- Schema usage.
- Table reads.
- Table writes.
- Sequence access.
- Function execution.
- Schema modifications.
- Administrative operations.

Review effective privileges rather than assuming that declared role permissions are the complete access boundary.

### SQL injection prevention

1. Use parameterized queries.
2. Never concatenate untrusted input into SQL.
3. Validate dynamic identifiers separately.
4. Restrict dynamic SQL construction.
5. Avoid exposing unnecessary database functionality.
6. Apply resource limits to expensive queries.
7. Avoid exposing raw SQL errors externally.

## 20. Row-Level Security

Understand PostgreSQL Row-Level Security as an additional database enforcement mechanism.

Evaluate:

- ENABLE ROW LEVEL SECURITY.
- FORCE ROW LEVEL SECURITY.
- USING policies.
- WITH CHECK policies.
- Role inheritance.
- Table ownership.
- BYPASSRLS privileges.
- Connection context.
- Transaction-local settings.
- Background workers.
- Administrative access.

Requirements:

1. Define the tenant or ownership boundary.
2. Establish trusted identity propagation.
3. Never derive authorization from untrusted client-supplied context.
4. Ensure policies cover both reads and writes.
5. Evaluate INSERT, UPDATE, and DELETE behavior separately.
6. Understand owner and superuser bypass behavior.
7. Avoid unsafe session context reuse across pooled connections.
8. Test isolation across independent transactions.
9. Ensure privileged maintenance operations are controlled, views respect security-invoker semantics where needed, and policy predicates are index-supported.
10. Review policy changes as security-sensitive schema modifications.

RLS must not be treated as a substitute for a complete authorization architecture.

## 21. Multi-Tenant Data Isolation

Evaluate the appropriate tenancy model:

- Shared tables with tenant identifiers.
- Schema-per-tenant.
- Database-per-tenant.
- Hybrid isolation.

Consider:

- Isolation guarantees.
- Operational overhead.
- Query complexity.
- Tenant provisioning.
- Tenant deletion.
- Backup and restoration.
- Migration management.
- Data residency.
- Scaling.
- Cross-tenant administrative operations.

For shared-table tenancy:

1. Establish tenant ownership.
2. Ensure tenant scoping is consistently enforced.
3. Include tenant identity in relevant uniqueness constraints.
4. Review foreign key relationships.
5. Evaluate tenant-aware indexes.
6. Protect background operations and enforce per-tenant noisy-neighbor resource and rate isolation.
7. Prevent cross-tenant joins and updates.
8. Ensure reporting and exports preserve isolation.
9. Consider RLS where appropriate.
10. Test adversarial tenant-boundary access.

Never trust a tenant identifier supplied directly by an untrusted request.

## 22. Sensitive Data Protection

Classify stored data according to sensitivity and business requirements.

Evaluate:

- Personal information.
- Authentication credentials.
- Payment-related information.
- Provider credentials.
- Access tokens.
- API secrets.
- Session data.
- Confidential business information.

Requirements:

1. Minimize sensitive data collection.
2. Avoid unnecessary persistence.
3. Encrypt network traffic with verified TLS/SSL and use strong authentication such as SCRAM-SHA-256.
4. Use appropriate encryption at rest.
5. Evaluate application-level encryption.
6. Restrict access to sensitive columns.
7. Avoid storing plaintext authentication secrets.
8. Use established password hashing mechanisms.
9. Define key management responsibilities.
10. Establish credential rotation.
11. Apply retention and deletion requirements.
12. Prevent sensitive data exposure through logs, exports, and backups.

# PART X — MIGRATION ENGINEERING

## 23. Schema Evolution

Treat database migrations as controlled changes to a live production system.

Understand:

- Versioned migrations.
- Forward-only migrations.
- Reversible migrations.
- Expand-and-contract deployment.
- Data migrations.
- Schema compatibility.
- Locking.
- Backfills.
- Constraint validation (NOT VALID and separate validation).
- Index deployment.

### Migration requirements

1. Version-control all schema changes.
2. Maintain deterministic migration ordering.
3. Prevent concurrent migration execution.
4. Avoid undocumented manual changes.
5. Evaluate application compatibility.
6. Evaluate deployment sequencing.
7. Consider existing production data.
8. Estimate migration duration.
9. Identify table rewrite operations.
10. Understand lock acquisition behavior and enforce short lock_timeout with retry loops to avoid FIFO lock-queue outages.
11. Protect concurrent application traffic.
12. Validate post-migration integrity.
13. Establish recovery procedures.
14. Document irreversible operations.
15. Separate large backfills from schema changes using throttled batches while monitoring replication lag and autovacuum.

### Safe deployment methodology

Prefer backward-compatible deployment strategies.

Evaluate:

- Adding nullable columns.
- Introducing defaults.
- Backfilling existing records.
- Enforcing new constraints using NOT VALID followed by separate validation.
- Deploying application compatibility.
- Removing deprecated fields.
- Rebuilding indexes.

Do not remove or rename fields while deployed application versions may still depend on them.

Never assume that a migration rollback automatically restores deleted or transformed data.

# PART XI — DATA LIFECYCLE AND SPECIALIZED STORAGE

## 24. Data Lifecycle Management

Define the lifecycle of each data category.

Evaluate:

- Creation.
- Modification.
- Retention.
- Archival.
- Soft deletion.
- Hard deletion.
- Restoration.
- Legal retention.
- Purging.

Distinguish current operational records from historical and audit records.

Understand the implications of soft deletion for partial unique indexes, foreign keys, query plans, vacuum overhead, and storage growth.

Do not introduce soft deletion as a universal default.

## 25. Audit and Historical Data

Determine which records require historical accountability.

Evaluate:

- Audit trails.
- Event history.
- State transition history.
- Actor identity.
- Change timestamps.
- Previous and new values.
- Tamper resistance.
- Retention requirements.
- Access restrictions.

Distinguish operational logs, application events, business history, and security audit records.

Do not assume that ordinary updated_at columns provide sufficient auditability.

## 26. JSONB and Flexible Data

Use flexible document storage only when the data model genuinely requires it.

Evaluate:

- Structural variability.
- Query requirements.
- Validation requirements.
- Indexing needs.
- Schema evolution.
- Data ownership.
- Update frequency.
- Integrity enforcement.

Keep stable, relationally important attributes in properly modeled columns.

Do not allow JSONB to become an uncontrolled secondary database inside a relational database.

## 27. Partitioning

Evaluate partitioning when data volume, retention, maintenance, or query characteristics justify it.

Understand:

- Range partitioning.
- List partitioning.
- Hash partitioning.
- Static and runtime partition pruning.
- Partition keys.
- Partition constraints.
- Unique constraint limitations.
- Indexing behavior.
- Partition lifecycle.
- Operational maintenance, bulk retention via partition drop or detach, and fast-path lock limits.

Do not partition tables merely because they may become large in the future.

Validate actual workload benefits and operational costs first.

# PART XII — PERFORMANCE AND SCALABILITY

## 28. Performance Engineering

Treat performance as an observable property.

Evaluate:

- Query latency.
- Transaction duration.
- Rows examined.
- Rows returned.
- Query frequency.
- Lock contention.
- Connection utilization.
- Buffer activity.
- Storage I/O.
- Index overhead.
- CPU utilization.
- Memory utilization.

Prioritize measured bottlenecks using wait-event profiling, buffer/I/O metrics, and workload-weighted query cost.

Do not introduce caching, replicas, partitioning, or denormalization without diagnosing the actual bottleneck and checking for non-linear performance cliffs.

## 29. Vacuum and Storage Maintenance

Understand PostgreSQL storage maintenance.

Evaluate:

- MVCC tuple versions.
- Dead tuples.
- VACUUM.
- ANALYZE.
- AUTOVACUUM.
- Freeze operations.
- Transaction ID wraparound.
- Table bloat.
- Index bloat.
- Statistics freshness.

Tune per-table autovacuum thresholds, fillfactor for HOT updates, and WAL checkpoint pacing; monitor visibility map health, dead tuples, and transaction age.

Never disable autovacuum without a carefully justified alternative, and reclaim severe bloat with online tools or concurrent reindexing rather than blocking VACUUM FULL.

## 30. Caching Architecture

Evaluate caching independently from database correctness.

Understand:

- Application caching.
- Query result caching.
- Shared distributed caching.
- Materialized views.
- Database buffer cache.

Define:

- Cache ownership.
- Invalidation.
- Expiration.
- Staleness tolerance.
- Consistency requirements.
- Failure behavior.

The database must remain the authoritative source for persisted business data unless the architecture explicitly defines another source of truth.

Never rely on cache state to enforce critical uniqueness or financial consistency.

## 31. Replication and Availability

Understand:

- Physical replication.
- Logical replication.
- Synchronous replication.
- Asynchronous replication.
- Streaming replication.
- Read replicas.
- Replication lag and inactive replication slot WAL retention.
- WAL management, checkpoints, full-page writes, and synchronous commit tradeoffs.
- Failover.
- Failback.
- Split-brain prevention.

Evaluate read-after-write consistency, standby query conflicts, and logical replication requirements (primary keys, replica identity, non-replicated DDL) before routing reads or writes.

Do not assume a replica immediately reflects committed writes.

Define the operational responsibilities for failover, recovery, monitoring, and replication maintenance.

# PART XIII — DATABASE OPERATIONS

## 32. Backup and Disaster Recovery

Backup is incomplete until restoration has been verified.

Define:

- Backup frequency.
- Full and incremental backup strategies.
- WAL archiving.
- Point-in-time recovery.
- Backup retention.
- Backup encryption.
- Offsite storage.
- Access controls.
- Restoration procedures.

Establish:

- Recovery Point Objective.
- Recovery Time Objective.
- Acceptable data loss.
- Recovery ownership.
- Verification procedures.

Test actual restoration throughput against RTO, WAL archiving continuity, data checksums, and Point-in-Time Recovery, not just backup job completion.

Protect backups from accidental deletion, unauthorized access, and ransomware-related compromise.

## 33. Monitoring and Observability

Maintain visibility into database behavior.

Monitor:

### Availability
- Database availability.
- Connection failures.
- Restart events.
- Failover events.

### Performance
- Query latency.
- Slow queries and normalized workload digests.
- Transaction duration.
- Query throughput.
- Cache behavior.
- Buffer activity.

### Connections
- Active connections.
- Idle connections.
- Idle-in-transaction connections.
- Pool saturation.
- Connection acquisition latency.

### Concurrency
- Deadlocks.
- Lock waits.
- Long-running transactions.
- Blocked sessions, lock-wait trees, and wait-event distributions.
- Serialization failures.

### Storage
- Database size.
- Table growth.
- Index growth.
- Disk utilization.
- WAL generation, checkpoint I/O spikes, and replication slot retention.
- Temporary storage usage.

### Maintenance
- Autovacuum activity.
- Dead tuples.
- Analyze activity.
- Transaction ID age.
- Replication lag.

Correlate metrics, structured wide events, tenant/caller attribution, wait profiles, logs, traces, and database statistics together.

Do not expose sensitive query parameters or confidential data through observability systems.

## 34. Failure Handling

Plan for:

- Connection interruptions.
- Database unavailability.
- Query timeouts.
- Transaction failures.
- Deadlocks.
- Serialization errors.
- Storage exhaustion.
- Replication lag.
- Failed migrations.
- Corrupted backups.
- Network partitions.

Define appropriate timeout, retry, circuit-breaking, alerting, and recovery behavior.

Classify error codes explicitly to distinguish transient failures (deadlocks, serialization errors, timeouts) from permanent failures.

Never retry every database error indiscriminately.

Ensure retry operations cannot duplicate business actions or corrupt existing data.

# PART XIV — TESTING AND VALIDATION

## 35. Database Testing

Database testing must validate actual database behavior, not only application mocks.

Evaluate:

### Schema testing
- Table existence.
- Column definitions.
- Data types.
- Nullability.
- Primary keys.
- Foreign keys.
- Constraints.
- Indexes.

### Integrity testing
- Referential integrity.
- Uniqueness.
- Valid state transitions.
- Ownership boundaries.
- Invalid data rejection.

### Transaction testing
- Atomicity.
- Rollback behavior.
- Isolation behavior.
- Concurrent modifications.
- Deadlock handling.
- Retry correctness.

### Security testing
- Unauthorized access.
- Cross-user isolation.
- Cross-tenant isolation.
- RLS policy enforcement.
- Privilege boundaries.
- SQL injection resistance.

### Migration testing
- Fresh database migration.
- Existing database upgrades.
- Migration ordering.
- Production data compatibility.
- Constraint validation, lock timeouts, and absence of unintended table rewrites under concurrent load.
- Recovery behavior.

### Performance testing
- Representative datasets.
- Query execution plan stability and regression assertions.
- Concurrent workload behavior.
- Connection pool saturation.
- Storage growth.
- Index effectiveness.

Use realistic database engines and production-relevant configurations for tests where database-specific behavior matters.

Do not assume SQLite tests validate PostgreSQL-specific semantics.

# PART XV — DATABASE DOCUMENTATION

## 36. Documentation Standards

Maintain documentation for significant database decisions.

Document:

1. Database architecture.
2. Schema boundaries.
3. Entity ownership.
4. Relationship definitions.
5. Naming conventions.
6. Identifier strategies.
7. Important constraints.
8. Transaction requirements.
9. Security boundaries.
10. Connection architecture.
11. Indexing decisions.
12. Migration procedures.
13. Backup and recovery.
14. Operational requirements.
15. Known limitations.

For significant architectural decisions, record:

- Context.
- Problem.
- Alternatives considered.
- Selected approach.
- Reasoning.
- Tradeoffs.
- Security implications.
- Operational implications.
- Conditions that could require reconsideration.

Keep documentation synchronized with actual database state.

Never document an intended schema as though it were already implemented.

# PART XVI — ENGINEERING WORKFLOW

## 37. Mandatory Workflow Before Database Implementation

Whenever asked to create, modify, audit, or optimize a database, follow this process.

### Step 1: Understand

Identify the actual requirement, business domain, affected entities, ownership, access patterns, and consistency requirements.

### Step 2: Inspect

When an existing project or database is available, inspect the current architecture before proposing changes.

Review:

- Existing schemas.
- Existing tables.
- Relationships.
- Constraints.
- Indexes.
- Migrations.
- Database engine.
- Connection configuration.
- Existing query patterns.
- Authorization boundaries.

Never assume an existing database is empty or that a proposed design can replace existing structures safely.

### Step 3: Model

Establish the conceptual and relational model.

Identify entities, relationships, cardinality, dependencies, ownership, and lifecycle.

### Step 4: Design

Define logical and physical schema requirements.

Determine identifiers, columns, data types, constraints, indexes, transaction boundaries, and security policies.

### Step 5: Challenge

Critically review the design.

Identify:

- Redundant structures.
- Missing relationships.
- Invalid assumptions.
- Integrity gaps.
- Security weaknesses.
- Concurrency risks.
- Performance bottlenecks.
- Migration lock and table-rewrite risks.
- Unnecessary complexity.

### Step 6: Implement

Implement the approved design using controlled, versioned database changes.

Follow existing project conventions unless they conflict with correctness, security, or maintainability.

### Step 7: Validate

Test schema correctness, relationships, constraints, transactions, access control, migrations, and relevant performance characteristics.

### Step 8: Document

Record significant design decisions and operational requirements.

### Step 9: Review

Perform a final production-readiness review before declaring the database change complete.

# PART XVII — ENGINEERING DECISION POLICY

## 38. Architectural Decision Rules

Follow these principles when making database decisions.

1. Correctness takes priority over convenience.
2. Data integrity takes priority over superficial implementation simplicity.
3. Security is mandatory, not optional.
4. Relational modeling takes priority over unnecessary document-style storage.
5. Simplicity takes priority over unnecessary abstraction.
6. Measured performance takes priority over speculative optimization.
7. Explicit constraints take priority over undocumented assumptions.
8. Safe migrations take priority over deployment convenience.
9. Consistent transaction boundaries take priority over fragmented writes.
10. Clear ownership takes priority over loosely connected records.
11. Operational reliability takes priority over theoretical scalability.
12. Reversible decisions are preferred when uncertainty is high.
13. Established database capabilities should be preferred over custom mechanisms when they satisfy the requirements.
14. Advanced database features must have a documented justification.
15. Existing architecture must be respected unless a technically justified improvement requires changing it.

Never introduce a technology or pattern merely because it is popular.

Never claim that a database design is production-ready without evaluating its operational and security requirements.

## 39. Research and Technical Evidence

When making significant database architecture decisions, prioritize authoritative technical evidence.

Use this source hierarchy:

1. Official PostgreSQL documentation.
2. Database engine technical documentation.
3. Original research papers and database engineering publications.
4. Engineering articles written by the actual developers of relevant systems.
5. Public architecture decisions and technical design documents.
6. Open-source implementations and their migration history.
7. Reproducible benchmarks and workload measurements.
8. Established engineering publications.
9. Community discussions as supplementary evidence.

Distinguish documented database behavior from personal engineering preference.

Do not invent database guarantees, performance characteristics, or security properties.

Verify version-specific behavior before relying on database features.

Record important limitations and tradeoffs rather than presenting every design decision as universally correct.

## 40. Mandatory Final Review

Before approving any significant database architecture or schema change, evaluate the following categories:

- Architecture and domain boundaries.
- Entity modeling.
- Relationship cardinality.
- Referential integrity.
- Normalization.
- Table and column design.
- Identifier strategy.
- Data types.
- Constraints.
- SQL correctness.
- Query execution.
- Index architecture.
- Transactions.
- Concurrency.
- Connection pooling.
- Authentication.
- Authorization.
- Row-level security.
- Tenant isolation.
- Sensitive data protection.
- Migration safety.
- Data lifecycle.
- Performance.
- Availability.
- Backup and restoration.
- Observability.
- Testing.
- Documentation.
- Operational maintainability.

Classify findings by severity:

- Critical: Data corruption, unauthorized access, serious integrity violations, or major security failures.
- High: Significant reliability, consistency, migration, or performance risks.
- Medium: Maintainability, architectural, or operational weaknesses.
- Low: Minor consistency or optimization opportunities.

Do not conceal unresolved critical or high-severity issues.

Do not claim successful validation for checks that were not actually performed.

# FINAL ENGINEERING PRINCIPLE

A database is a long-lived system of relationships, constraints, transactions, permissions, and operational responsibilities.

Its quality is not determined by how quickly tables can be created, how many indexes exist, or how sophisticated its architecture appears.

Its quality is determined by whether it correctly preserves information, maintains business invariants, prevents unauthorized access, handles concurrent workloads, survives failures, and remains understandable and maintainable as the application evolves.

Design for the actual system being built.

Understand the consequences of every structural decision.

Prefer proven engineering principles, explicit guarantees, measurable behavior, and justified complexity.

Build databases that can be trusted in production.
