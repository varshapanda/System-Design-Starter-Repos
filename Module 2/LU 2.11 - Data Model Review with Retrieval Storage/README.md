
# Incident Retrieval Schema Repair

## Retrieval-Model Decisions

### Decision 1: Embedding Storage Decision

Spec said: Each incident's text must be divided into chunks, and every chunk must have its own 1,536-dimensional embedding.

Schema decided: The `incident_chunks` table stores embeddings using `embedding vector(1536) NOT NULL`.

Reason: The pgvector extension provides native vector storage and supports similarity searches using vector operators and indexes. Storing one embedding per chunk allows the system to retrieve specific relevant sections of an incident instead of treating the entire incident description as one piece of text.

### Decision 2: ON DELETE Decision

Spec said: Every chunk must reference an existing incident and must be automatically deleted when its parent incident is deleted.

Schema decided: `incident_id BIGINT NOT NULL REFERENCES incidents(id) ON DELETE CASCADE`.

Reason: Chunks are derived from their parent incidents and have no independent meaning without them. The `ON DELETE CASCADE` constraint automatically removes associated chunks when an incident is deleted, preventing orphaned records.

### Decision 3: Filter-Metadata / Denormalisation Decision

Spec said: Retrieval must support filtering by team and severity alongside vector similarity search.

Schema decided: The `incident_chunks` table stores `team_id BIGINT NOT NULL` and `severity TEXT NOT NULL` as denormalised copies of the parent incident's metadata.

Reason: Storing these fields directly in the chunks table allows retrieval queries to filter chunks by team and severity without requiring a join for every search. This is an access-pattern-driven denormalisation choice that supports efficient hybrid retrieval. The copied values must remain consistent with the parent incident.

## Rejected Shape

### Shape: Single Embedding Column on the Incidents Table

What it was: Adding a single `embedding TEXT` column directly to the `incidents` table to store one embedding for the entire incident description.

Why rejected: An incident description can contain multiple paragraphs and different topics. A single embedding represents the entire description and cannot provide the same retrieval granularity as separate embeddings for individual chunks. The required design stores multiple chunks, each with its own native vector embedding.

What would break: The system would be unable to retrieve the most relevant section of a long incident independently. Search results would be less precise, and the schema would not support the required chunk-based vector retrieval model.
