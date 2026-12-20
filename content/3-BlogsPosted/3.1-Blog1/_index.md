---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# DYNAMODB SINGLE-TABLE DESIGN | How does NoSQL thinking differ from RDS? How to choose Partition Key, Sort Key and GSI

**Author:** [Trần Triều Dương](https://www.facebook.com/trantrieuduong.ttd/)

### THE PROBLEM

Many people moving from RDS to DynamoDB "carry the ERD over as is": 3 tables customers, orders, order_items, then stitch them together in code. The result: viewing one order takes 3 requests, adding a feature means scanning the whole table again, and the bill grows accordingly.

The root cause is mindset. DynamoDB has no JOIN; it forces you to decide up front "how will I query", and then organize the data so that each query costs only 1 request.

### 1. RDS VS DYNAMODB: WHAT'S THE DIFFERENCE?

- **Starting point:** RDS starts from the ERD, DynamoDB starts from a list of access patterns.
- **Relationships:** RDS JOINs at read time, DynamoDB "JOINs" at write time (placing items that are often read together into the same item collection).
- **Querying:** Free-form SQL, versus only GetItem/Query by key or index (Scan is expensive and slow).
- **Scaling:** Increase the instance size, versus partitioning on your own (each partition holds at most 10 GB).
- **Cost:** Per instance, versus per byte read/written (1 WCU writes 1 KB/s, 1 RCU reads 4 KB/s).
- **When requirements change:** In RDS, adding a column/index is fairly easy; in DynamoDB you usually have to change the key or add a GSI.

The first step is not drawing an ERD, but listing the access patterns.

### 2. SINGLE-TABLE: STORE TOGETHER WHAT IS READ TOGETHER

Multiple entity types live in one table (applied within the scope of 1 service; each service should have its own table).

Example Shop table (PK | SK):

    CUSTOMER#c001 | PROFILE
    ORDER#o1001   | HEADER
    ORDER#o1001   | ITEM#sku-9
    ORDER#o1001   | ITEM#sku-12

Viewing the order details + line items (where RDS needs a JOIN) is just 1 Query with PK = ORDER#o1001. HEADER always comes before ITEM# thanks to the Sort Key ordering.

### 3. CHOOSING THE PARTITION KEY

- High cardinality, evenly distributed access. Each partition handles at most 3,000 read units/s and 1,000 write units/s.
- Avoid low-cardinality PKs such as status, country, date because all requests pour into a few hot keys.
- Use entity prefixes (CUSTOMER#, ORDER#) to avoid collisions.
- If a single key is written more than 1,000 times/second, use write sharding (suffix 0-9). In return, when reading you must Query each shard and merge the results.

### 4. CHOOSING THE SORT KEY

- Use a hierarchical design, for example ORDER#<createdAt>#<orderId>, to use begins_with, between, and get the newest first (ScanIndexForward=false).
- Use ISO 8601 (UTC) or ULID to sort by time.
- Don't replace key design with FilterExpression: it filters after reading, so you still pay for the read.
- Limits: PK <= 2,048 bytes, SK <= 1,024 bytes, item <= 400 KB.

### 5. GSI (GLOBAL SECONDARY INDEX)

Examples in this post:

- **GSI1:** A customer's orders (newest first) and customer lookup by email, sharing 1 index (GSI overloading).
- **GSI2 (sparse):** Contains only open orders. When an order is completed, REMOVE the key attribute and the order leaves the index on its own. Use OPEN#0..3 to shard.

Things to remember:

- A GSI is only eventually consistent and can only read the projected attributes.
- Every write that includes GSI attributes consumes additional write capacity, so only create one when there is a real access pattern (default maximum of 20 GSIs per table).
- A GSI does not guarantee uniqueness. To keep emails unique you need a separate lock item + ConditionExpression.
- Since 11/2025, GSIs support multi-attribute keys: up to 4 attributes for the PK and 4 for the SK, no need to concatenate strings manually, at no extra charge (the base table still has 1 PK + 1 SK).
- An LSI must be declared at table creation and limits the item collection to 10 GB, so prefer a GSI.

![DynamoDB Single-Table Design](/images/3-BlogsPosted/post1.jpg)

### CONCLUSION

Single-table is not the goal, but a consequence of designing around queries: group what is read together, choose the PK so the load is spread evenly, use the SK so that one Query fetches exactly the part you need, and add GSIs for the remaining access paths. If your DynamoDB tables look exactly like your old ERD, try starting over from the list of access patterns.

### REFERENCES

- [Data Modeling foundations in DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling-foundations.html)
- [Best practices for designing and using partition keys effectively in DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html)
- [Using Global Secondary Indexes in DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)
- [Single-table vs. multi-table design in Amazon DynamoDB](https://aws.amazon.com/blogs/database/single-table-vs-multi-table-design-in-amazon-dynamodb/)
- [Choosing the Right DynamoDB Partition Key](https://aws.amazon.com/blogs/database/choosing-the-right-dynamodb-partition-key/)
- [Original post on AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2369664573798501)