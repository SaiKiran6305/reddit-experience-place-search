# Experience-Based Place Search using Reddit

This project implements a small Information Retrieval system that ranks places
based on real user experiences shared on Reddit.

Instead of relying on star ratings, Reddit discussions are treated as documents
and ranked using text relevance combined with community trust signals such as
upvotes and comment count.

## How it works
- Reddit threads are treated as documents
- Title, body, and top comments are merged
- TF-IDF is used to build a searchable index
- Queries are matched using cosine similarity
- Final ranking combines relevance and Reddit engagement signals

## Input
- Reddit conversations (JSON)
- A natural language query

## Output
- Ranked list of places with explanations
