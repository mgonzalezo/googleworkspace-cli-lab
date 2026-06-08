---
name: person-lookup
description: >-
  Look up a person's title, location, and manager using a data warehouse MCP.
  Use when the user asks "who is [name]?", requests someone's title, location,
  manager, department, role, or org chart position.
---

# Person Lookup

## Purpose

Answer people-related queries (title, location, manager, department) by querying
a data warehouse MCP's Snowflake-backed employee directory.

## When to Use

- User asks "What is [name]'s title / location / manager?"
- User asks "Who is [name]?" or "Tell me about [name]"
- User asks about someone's role, department, or reporting chain

## Workflow

Execute the MCP 4-step pipeline in order:

### Step 1 — Identify Data Products

Call `identify_dataproducts` with the user's query phrased as a people lookup.

### Step 2 — Shortlist Tables

Call `shortlist_tables` with the returned data product and the user query.

### Step 3 — Generate SQL

Call `get_sql` with the data product, shortlisted tables, and a natural-language
query targeting the person's name/email and requesting title, location, and manager.

### Step 4 — Execute SQL

Call `execute_sql` with the generated SQL.

## Output Format

Present results as:

**[Full Name]**
| Field    | Value            |
|----------|------------------|
| Title    | ...              |
| Location | ...              |
| Manager  | ...              |

If additional fields (department, email, hire date) are returned, include them.
If the person is not found, say so clearly and suggest checking the spelling or
trying an email address instead.
