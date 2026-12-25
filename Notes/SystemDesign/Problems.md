---
icon: list-checks
---

# System Design Interview Problems

## Divide answers into

<steps>
<step title="Requirements & scope">
Requirements (Functional and non-functional) & Scope
</step>
<step title="Estimates">
High-Level Estimates (Back-of-the-Envelope)
</step>
<step title="API & data model">
API & Data Model Design
</step>
<step title="High-level architecture">
High-Level Architecture
</step>
<step title="Deep dives">
Detailed Component Design & Deep Dives focusing on key problems and bottle necks
</step>
<step title="Trade-offs & failures">
Bottlenecks, Trade-offs & Failure Modes
</step>
</steps>

## Common problems

10 commonly asked system design interview problems categorized by their core focus areas:

<cards columns="2">
<card title="Design URL Shortener (TinyURL)">
Core CRUD design, hash functions vs. base62 encoding, unique ID generation, database indexing, caching strategies.
</card>
<card title="Design a News Feed (Twitter/Facebook)">
Fan-out on write vs. fan-out on read (push vs. pull models), timeline generation, caching layers, pagination with cursors.
</card>
<card title="Design a Messaging System (WhatsApp/Slack)">
WebSockets, persistent connections, message queueing, end-to-end encryption, read receipts, offline delivery storage.
</card>
<card title="Design a Ride-Sharing Service (Uber/Lyft)">
Geospatial indexing (QuadTree/S2/H3), real-time location tracking, driver-rider matching algorithms, dynamic pricing (surge).
</card>
<card title="Design Video Streaming Platform (YouTube/Netflix)">
Video chunking/encoding pipelines, Content Delivery Networks (CDNs), blob storage, adaptive bitrate streaming (DASH/HLS).
</card>
<card title="Design Web Crawler">
Multi-threaded distributed crawling, duplicate detection (Bloom filters/hashing), rate limiting/politeness, URL frontier management.
</card>
<card title="Design API Rate Limiter">
Algorithms (Token Bucket, Leaky Bucket, Sliding Window), distributed state syncing (Redis), memory consumption vs. precision trade-offs.
</card>
<card title="Design Distributed Key-Value Store (DynamoDB)">
Consistent hashing, replication, vector clocks, quorum consensus (N, R, W), gossip protocol, failure detection.
</card>
<card title="Design E-commerce Payment/Checkout System (Stripe/Amazon)">
Strong consistency, ACID transactions, distributed locking, idempotency keys, handling partial failures and retries.
</card>
<card title="Design Distributed File Storage (Dropbox/Google Drive)">
Chunking large files, deduplication, metadata management vs. block storage, sync protocol, delta sync.
</card>
</cards>
