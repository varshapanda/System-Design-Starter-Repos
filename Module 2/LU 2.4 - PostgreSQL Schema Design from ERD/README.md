## ERD-to-Schema Decisions

### Decision 1: UUID instead of SERIAL

**ERD said:** All entities have UUID primary keys.

**Schema decided:** Every table uses `UUID PRIMARY KEY DEFAULT gen_random_uuid()`.

**Reason:** UUIDs provide unique identifiers that can safely appear in API responses and links.

### Decision 2: ON DELETE behaviour

**ERD said:** Agents, tickets, comments, tags and their relationships are connected through foreign keys.

**Schema decided:** Used `RESTRICT`, `CASCADE`, and `SET NULL` depending on the relationship.

**Reason:** RESTRICT protects important history, CASCADE removes dependent records, and SET NULL allows tickets to remain when an assignee is deleted.

### Decision 3: Default values

**ERD said:** The created_at fields represent when records were created, and ticket status starts as open.

**Schema decided:** Used `DEFAULT NOW()` for created_at and `DEFAULT 'open'` for ticket status.

**Reason:** Database defaults ensure these values are populated even when records are inserted outside the application.

## Rejected Table Shape

### Shape: Tags stored as an array

**What it was:** A `tags TEXT[]` column inside the tickets table.

**Why rejected:** Tags need their own identity and can be associated with multiple tickets.

**What would break:** Renaming tags and maintaining consistent tag information would become difficult. It would also make relationships and queries harder to manage.

**Chosen alternative:** Separate `tags` and `ticket_tags` tables.