# `10-Embeddings-Chunking-and-Vector-Search.md`

![Embeddings-Chunking-and-Vector-Search](images/embedding-chuncking-vector_serach.png)


This is one of the most important technical sections for understanding RAG properly. We already know the high-level RAG flow. Now we need to understand **how the system turns PDFs into searchable knowledge and how it finds the right information for a question**.

For your project, remember one evidence boundary throughout this lesson: the repository **documents** chunking, Titan embeddings, and OpenSearch Serverless as the Knowledge Base pipeline, but the exact live embedding model, chunking configuration, and vector-store configuration were not verified. Your Lambda itself does not implement these operations. :chatgpt-content-reference{index="0"}

---

# Question 1: Why do we need chunking, embeddings, and vector search?

Imagine your Knowledge Base contains:

```text
EC2.pdf
S3.pdf
Lambda.pdf
ECS.pdf
EBS.pdf
AWS-Ramp-Up-Guide.pdf
AWS-Exam-Guide.pdf
```

A learner asks:

> **“How can I get started with Amazon EC2?”**

We have three problems.

First, the EC2 PDF may be large. We don't want to treat hundreds of paragraphs as one giant searchable item.

Second, the user's words may not exactly match the document.

For example:

```text
User:
"How do I create a virtual server?"

Document:
"You can launch an Amazon EC2 instance..."
```

`virtual server` and `EC2 instance` aren't the same words, but their meanings can be related.

Third, after we prepare thousands of document pieces, we need an efficient way to find the ones most relevant to a question.

That's where these three concepts come in:

```text
CHUNKING
Break documents into smaller pieces
        ↓
EMBEDDINGS
Represent those pieces as numerical vectors
        ↓
VECTOR SEARCH
Find pieces semantically relevant to a query
```

This is the foundation of semantic retrieval in many RAG systems.

---

# Question 2: What exactly is chunking?

**Chunking means splitting a larger document into smaller units that can be independently indexed and retrieved.**

Imagine this simplified document:

```text
Amazon EC2 Guide

Page 1-3:
What is Amazon EC2?

Page 4-8:
EC2 Instance Types

Page 9-15:
Launching an EC2 Instance

Page 16-20:
EC2 Security

Page 21-25:
EC2 Storage
```

Instead of treating the entire document as:

```text
ONE HUGE DOCUMENT
```

we might conceptually create:

```text
Chunk 1
"What is Amazon EC2? ..."

Chunk 2
"EC2 provides several instance types ..."

Chunk 3
"To launch an EC2 instance ..."

Chunk 4
"EC2 security groups ..."

Chunk 5
"Amazon EBS provides storage ..."
```

Now ask:

> “How do I launch an EC2 instance?”

The retrieval system doesn't necessarily need everything about storage, security groups and unrelated services.

It wants relevant material such as:

```text
Chunk 3:
"To launch an EC2 instance ..."
```

That's why chunking matters.

---

# Question 3: Why not make the entire PDF one chunk?

Suppose we create:

```text
100-page EC2 PDF
       ↓
ONE CHUNK
```

The chunk could contain many unrelated topics:

```text
EC2 basics
Instance types
Pricing
Networking
Security
Storage
Auto Scaling
Monitoring
Troubleshooting
...
```

The retrieval unit becomes very broad.

Now consider the opposite extreme:

```text
Chunk 1 = "Amazon"
Chunk 2 = "EC2"
Chunk 3 = "provides"
Chunk 4 = "scalable"
...
```

That's also bad because individual chunks lose useful context.

So there is a trade-off:

```text
TOO LARGE
   ↓
Lots of irrelevant information
inside one retrieval unit


TOO SMALL
   ↓
Not enough context
inside each retrieval unit


GOOD CHUNKING
   ↓
Enough context
+
Focused meaning
```

There isn't one universal “perfect chunk size.”

It depends on document structure, content, retrieval strategy and evaluation results.

And for your project, **don't claim a specific chunk size in an interview** because Codex could not verify the live Knowledge Base chunking configuration. :chatgpt-content-reference{index="1"}

---

# Question 4: What is chunk overlap?

This is a deeper chunking concept.

Imagine a document says:

```text
Amazon EC2 provides scalable compute capacity
in the AWS Cloud. You can select different
instance types depending on your workload.
Security groups act as virtual firewalls for
your instances.
```

Suppose a chunk boundary happens in an awkward place:

```text
Chunk 1:
"...select different instance types
depending on your"

Chunk 2:
"workload. Security groups act as..."
```

We've split a thought across two chunks.

One possible strategy is **overlap**.

Conceptually:

```text
Chunk 1:
A B C D E F

Chunk 2:
        E F G H I J
        ↑ ↑
       overlap
```

Some content appears in both neighboring chunks.

Why?

Because information near a boundary can retain surrounding context.

But overlap also has a trade-off:

```text
More overlap
    ↓
More duplicated text
    ↓
Potentially more vectors/storage
and duplicated retrieval results
```

So overlap is another parameter that should be **evaluated**, not blindly maximized.

Again, your repository does not establish the exact live overlap setting.

---

# Question 5: What exactly is an embedding?

Now we reach the core concept.

Computers need a numerical representation that supports semantic comparison.

An **embedding** represents content as a vector of numbers in a learned multidimensional space.

Conceptually:

```text
"Amazon EC2 provides scalable compute capacity"

                    ↓

              Embedding Model

                    ↓

[0.12, -0.43, 0.89, 0.07, ...]
```

That list of numbers is the vector.

Another sentence:

```text
"Launch a virtual server in AWS"

                    ↓

              Embedding Model

                    ↓

[0.11, -0.40, 0.85, 0.09, ...]
```

The individual numbers aren't something you normally interpret manually as:

```text
0.12 = EC2
-0.43 = server
0.89 = AWS
```

That's **not** the right mental model.

Instead, think:

> The whole vector places the text somewhere in a learned semantic space.

---

# Question 6: What does “vector” mean?

At the simplest level, a vector is an ordered list of numbers.

For example:

```text
[2, 5]
```

is a 2-dimensional vector.

You could draw it in two dimensions:

```text
Y
│
│        ● [2,5]
│
│
│
└──────────────── X
```

An embedding may have many more dimensions than we can conveniently visualize.

So when we draw:

```text
         ● EC2
      ● virtual server

                        ● S3 bucket
```

we're simplifying a much higher-dimensional representation into a picture.

The key idea is:

> **Semantic relationships can be represented through relationships between vectors.**

---

# Question 7: How do embeddings help with meaning?

Imagine these three statements:

```text
A:
"Launch an EC2 instance."

B:
"Create a virtual server on AWS."

C:
"Store files in an S3 bucket."
```

A and B are conceptually related.

C is about storage.

After embedding, imagine them conceptually located like:

```text
Vector Space

       A ●
          ● B



                         ● C
```

A and B are near each other.

C is farther away.

Now the user asks:

```text
"How do I start a virtual machine?"
```

Its query embedding might conceptually land near A and B:

```text
       A ●
         ★ Query
       B ●


                         ● C
```

The retrieval system can therefore find relevant content even though the exact wording differs.

That's the basic idea behind **semantic search**.

---

# Question 8: What is semantic search vs keyword search?

This is a common interview question.

Suppose the query is:

```text
"virtual machine"
```

and the document contains:

```text
"Amazon EC2 instance"
```

### Keyword search

A simple keyword-oriented approach looks heavily at literal words.

```text
Query:
virtual machine

Document:
EC2 instance
```

There may be little or no exact-word overlap.

### Semantic/vector search

Semantic search attempts to capture meaning.

```text
"virtual machine"
       ↓
Embedding

"EC2 instance"
       ↓
Embedding

       ↓

Compare semantic representations
```

This can help retrieve related information even when the wording differs.

However, don't learn:

> “Vector search is always better than keyword search.”

That's too simplistic. Different retrieval strategies can be useful for different query types, and hybrid approaches can combine lexical and semantic retrieval.

For your current project, the Lambda doesn't explicitly choose or configure a search strategy in its `RetrieveAndGenerate` request. :chatgpt-content-reference{index="2"}

---

# Question 9: What happens during document ingestion?

Now connect chunking and embeddings.

Your documented architecture is conceptually:

```text
STEP 1
AWS PDF
   ↓

STEP 2
Store document in S3
   ↓

STEP 3
Bedrock Knowledge Base processes document
   ↓

STEP 4
Split document into chunks
   ↓

STEP 5
Embedding model converts chunks to vectors
   ↓

STEP 6
Store/index vector representations
   ↓

STEP 7
Knowledge becomes searchable
```

For example:

```text
EC2.pdf

   ↓ CHUNK

Chunk A:
"Amazon EC2 provides scalable compute..."

Chunk B:
"EC2 instances can use security groups..."

Chunk C:
"To launch an EC2 instance..."

   ↓ EMBED

Chunk A → [0.12, -0.43, ...]
Chunk B → [0.77,  0.21, ...]
Chunk C → [0.15, -0.39, ...]

   ↓ STORE / INDEX

Vector Store
```

Your project documentation describes S3 → Bedrock Knowledge Base → chunking → Titan embeddings → OpenSearch Serverless, but the actual live settings aren't defined in executable infrastructure in the repository. :chatgpt-content-reference{index="3"}

---

# Question 10: What happens to the user's question at query time?

Now ingestion is finished.

The user asks:

> **“How can I get started with Amazon EC2?”**

Conceptually, semantic retrieval works like:

```text
User Question
     ↓
Represent question for retrieval
     ↓
Search indexed knowledge
     ↓
Find relevant chunks
     ↓
Return relevant context
```

For example:

```text
Query
"How can I get started with EC2?"

          ↓

Relevant results

1. "To launch an EC2 instance..."
2. "Amazon EC2 provides compute..."
3. "EC2 instance types include..."
```

Those retrieved chunks can then be supplied as context for generation:

```text
Question
+
Relevant Chunks
       ↓
Generation Model
       ↓
Answer
```

This gives us the complete RAG relationship:

```text
Chunking
    ↓
Embeddings
    ↓
Vector Search
    ↓
Retrieval
    ↓
Context
    ↓
Generation
```

---

# Question 11: How does vector similarity work?

We need a way to compare vectors.

Suppose we simplify embeddings to only three numbers:

```text
Query:
[0.8, 0.7, 0.1]

EC2 chunk:
[0.82, 0.68, 0.12]

S3 chunk:
[0.1, 0.2, 0.9]
```

The query representation looks much more similar to the EC2 representation than to the S3 representation.

A retrieval system can use a similarity or distance metric to compare them.

One well-known measure is **cosine similarity**.

You don't need the formula first.

Imagine two arrows:

```text
Similar direction

↗ Query
↗ EC2

Cosine similarity → high
```

versus:

```text
Different directions

↗ Query

        ↘ unrelated chunk

Cosine similarity → lower
```

Cosine similarity focuses on the angle/direction relationship between vectors.

For interviews at your current level, understanding **why similarity is measured** matters more than memorizing the equation.

---

# Question 12: What does OpenSearch Serverless do in your project?

According to your documented architecture, OpenSearch Serverless plays the **vector-store/search role**.

Think:

```text
Chunks
   ↓
Embeddings
   ↓
OpenSearch Serverless
   ↓
Searchable vector representations
```

At query time, the Knowledge Base can use its configured retrieval backend to find relevant information.

But there is an important boundary:

```text
Your Lambda
    │
    X
Doesn't directly query OpenSearch
```

Instead:

```text
Lambda
   ↓
RetrieveAndGenerate
   ↓
Bedrock Knowledge Base
   ↓
Configured retrieval infrastructure
```

The repository doesn't contain the actual OpenSearch collection, index, network policy, or data-access policy definitions. :chatgpt-content-reference{index="4"}

So don't tell an interviewer that you manually wrote OpenSearch vector-query code. You didn't.

---

# Question 13: What is metadata and why can it help retrieval?

Imagine your chunks have additional information:

```text
Chunk:
"Amazon EC2 provides..."

Metadata:
service = EC2
document = EC2_FAQ.pdf
category = compute
```

Another chunk:

```text
Chunk:
"Amazon S3 provides..."

Metadata:
service = S3
document = S3_FAQ.pdf
category = storage
```

Metadata can potentially help constrain retrieval.

For example:

```text
Question:
"How does EC2 pricing work?"

Filter:
service = EC2
```

Then the retrieval system can restrict the candidate information according to that metadata.

This can be valuable in larger knowledge bases.

However, your current Lambda does **not explicitly configure metadata filtering** in its `RetrieveAndGenerate` request. :chatgpt-content-reference{index="5"}

So metadata filtering is a **concept/possible improvement**, not a current implemented feature you should claim.

---

# Question 14: What is Top-K retrieval?

Suppose vector search finds many candidate chunks:

```text
Chunk A → very relevant
Chunk B → very relevant
Chunk C → relevant
Chunk D → somewhat relevant
Chunk E → weakly relevant
Chunk F → unrelated
...
```

A retrieval system often selects some number of top results.

Conceptually:

```text
Search results
      ↓
Rank by relevance
      ↓
Top results
      ↓
Generation context
```

Why not retrieve everything?

Because more context isn't automatically better.

Too much weak or irrelevant information can introduce noise and increase context usage.

Too few results can omit important evidence.

So retrieval depth is another parameter that should be evaluated.

For **your current implementation**, Codex found no explicit retrieval-result count configured in the Lambda request. :chatgpt-content-reference{index="6"}

Therefore don't say:

> “My project retrieves exactly five chunks.”

unless you later verify the actual deployed configuration.

---

# Question 15: Why is chunking strategy important for retrieval quality?

Consider this document:

```text
Amazon EC2 Security

Security groups act as virtual firewalls
for EC2 instances.

Inbound rules control incoming traffic.

Outbound rules control outgoing traffic.
```

### Poor chunking

```text
Chunk 1:
"Security groups act"

Chunk 2:
"as virtual firewalls"

Chunk 3:
"for EC2 instances"
```

Each chunk has very little meaning independently.

### Better conceptual chunk

```text
Chunk:
"Security groups act as virtual firewalls
for EC2 instances. Inbound rules control
incoming traffic and outbound rules control
outgoing traffic."
```

Now a question such as:

```text
"How does EC2 control network traffic?"
```

has a much more useful retrieval unit.

This is why:

> **RAG quality isn't only about choosing a powerful LLM.**

It also depends on document preparation and retrieval quality.

---

# Question 16: What happens if the source document itself is poor?

This is particularly important in **your project**.

Codex inspected your seven PDFs and found that some FAQ captures contain questions with missing or incomplete answers. :chatgpt-content-reference{index="7"}

Imagine:

```text
Source Document

Question:
"How does Lambda pricing work?"

Answer:
[MISSING]
```

Even if we have:

```text
Perfect chunking ✓
Perfect embeddings ✓
Perfect vector search ✓
Perfect retrieval ✓
```

we still don't have the missing knowledge.

```text
Bad Source
    ↓
Bad/Incomplete Chunk
    ↓
Embedding of incomplete information
    ↓
Correctly retrieve incomplete information
    ↓
LLM receives weak context
    ↓
Weak answer
```

This gives us a critical RAG principle:

> **Retrieval cannot recover information that isn't present in the corpus.**

That's why corpus quality matters so much.

---

# Question 17: Does the embedding model generate the final answer?

**No.**

This distinction is essential.

### Embedding model

Its job is conceptually:

```text
Text
 ↓
Vector
```

For example:

```text
"Amazon EC2..."
       ↓
Embedding Model
       ↓
[0.12, -0.43, ...]
```

### Generation model

Its job is:

```text
Question
+
Retrieved Context
       ↓
LLM
       ↓
Natural-language Answer
```

So in your documented architecture:

```text
Titan
→ Embedding role

Claude
→ Generation role
```

Don't say:

> “Titan answers the user's question.”

And don't say:

> “Claude creates the vector embeddings.”

Your documentation assigns those different responsibilities, although the exact live embedding model remains unverified. :chatgpt-content-reference{index="8"}

---

# Question 18: Does creating embeddings mean we're training the model?

**No.**

This is another common confusion.

```text
Text
 ↓
Embedding Model
 ↓
Vector
```

is inference through an embedding model.

It is not:

```text
Documents
 ↓
Train Claude
 ↓
New Claude model
```

Your project has:

```text
RAG ✓

Model training ✗
Fine-tuning ✗
MLOps training pipeline ✗
```

Codex found no training or fine-tuning workflow in this repository. :chatgpt-content-reference{index="9"}

---

# Question 19: Does your Lambda create embeddings?

**No.**

This is an excellent interview question.

Your Lambda does approximately:

```text
Receive prompt
     ↓
Call RetrieveAndGenerate
     ↓
Receive response
     ↓
Return output.text
```

It doesn't contain:

```text
create_embedding()
vector_search()
query_opensearch()
rank_chunks()
```

Those operations are delegated to the managed Bedrock Knowledge Base workflow rather than implemented in your application code. :chatgpt-content-reference{index="10"}

So your interview answer can be:

> “No. My Lambda doesn't directly create embeddings or query the vector store. It calls Bedrock's `RetrieveAndGenerate` API, and the Knowledge Base manages the retrieval workflow against its configured backend.”

---

# Question 20: Explain the entire process end-to-end

This is the question you ultimately need to answer confidently.

## Phase 1 — Ingestion

```text
AWS Learning PDFs
        ↓
Amazon S3
        ↓
Bedrock Knowledge Base
        ↓
Document Processing
        ↓
Chunking
        ↓
Embedding Model
        ↓
Vector Representations
        ↓
OpenSearch Serverless
        ↓
Searchable Knowledge
```

## Phase 2 — Query

```text
Learner asks:

"How can I get started with EC2?"

        ↓

Lambda receives prompt

        ↓

Boto3

        ↓

RetrieveAndGenerate

        ↓

Bedrock Knowledge Base

        ↓

Retrieve relevant document chunks

        ↓

Use retrieved context for generation

        ↓

Claude

        ↓

Generated answer

        ↓

Lambda returns output.text
```

The exact application boundary is crucial:

```text
YOUR CODE

Lambda
  ↓
Boto3
  ↓
RetrieveAndGenerate


MANAGED RAG

Bedrock Knowledge Base
  ↓
Retrieval
  ↓
Context
  ↓
Generation
```

That distinction is directly supported by your inspected Lambda implementation. :chatgpt-content-reference{index="11"}

---

# Interview Question: Explain embeddings, chunking, and vector search in your project.

A strong answer would be:

> “During document ingestion, the source documents need to be prepared for retrieval. Chunking divides larger documents into smaller retrieval units so the system can find focused pieces of information rather than retrieving an entire PDF.
>
> An embedding model converts those text chunks into numerical vector representations that capture semantic information. Those vectors can then be stored in a vector-search system. In my documented architecture, OpenSearch Serverless is used for that role.
>
> At query time, the Knowledge Base can retrieve document chunks that are semantically relevant to the learner's question. Those retrieved chunks provide context for the generation model, which then generates the final answer.
>
> In my implementation I don't manually create embeddings or directly query OpenSearch from Lambda. Lambda calls Bedrock's `RetrieveAndGenerate` API, so Bedrock Knowledge Bases manages that retrieval workflow.”

That is a technically defensible description of your project. :chatgpt-content-reference{index="12"}

---

# Interview follow-up: Why use embeddings instead of only keyword search?

> “Keyword search depends heavily on matching words, while embeddings allow semantic retrieval based on meaning. For example, a learner might ask about a ‘virtual server’ while the source document talks about an ‘EC2 instance.’ Semantic retrieval can help identify related content even when the exact words differ.”

---

# Interview follow-up: How did you choose the chunk size?

This is where you must **not invent project experience**.

For your current repository:

> “The repository documents Knowledge Base chunking, but the exact deployed chunk size and overlap configuration aren't verified from the project files. In a production implementation, I would treat chunk size and overlap as retrieval parameters to evaluate against representative questions rather than choosing them arbitrarily.”

That answer is much better than pretending you personally tuned a number that the project doesn't establish.

---

# Interview follow-up: What affects retrieval quality?

Think beyond just embeddings.

```text
Retrieval Quality

├── Source document quality
├── Document parsing
├── Chunking strategy
├── Embedding quality
├── Query quality
├── Retrieval strategy
├── Number/relevance of retrieved chunks
├── Metadata/filtering where applicable
└── Evaluation methodology
```

And after retrieval:

```text
Retrieved Context
       ↓
Generation configuration
       ↓
LLM
       ↓
Final Answer
```

So:

> **Good LLM + bad retrieval can still produce a bad RAG system.**

Your project's incomplete source material makes this especially relevant. :chatgpt-content-reference{index="13"}

---

# The mental model you should remember

Don't memorize twenty definitions separately.

Remember this:

```text
                 INGESTION

PDF
 ↓
CHUNKING
"Break knowledge into useful pieces"
 ↓
EMBEDDINGS
"Represent meaning numerically"
 ↓
VECTOR STORE
"Store/index searchable representations"


                 QUERY

Question
 ↓
Represent/search semantically
 ↓
VECTOR SEARCH
"Find relevant pieces"
 ↓
RETRIEVED CHUNKS
 ↓
LLM
"Use those pieces as context"
 ↓
ANSWER
```

And finally connect it to **your AWS project**:

```text
Documents
    ↓
S3
    ↓
Bedrock Knowledge Base
    ↓
Chunking
    ↓
Documented Titan Embeddings
    ↓
Documented OpenSearch Serverless
    ↓
Searchable Knowledge


User Question
    ↓
Lambda
    ↓
Boto3
    ↓
RetrieveAndGenerate
    ↓
Bedrock Knowledge Base
    ↓
Relevant Context
    ↓
Claude
    ↓
Answer
```

## Your checkpoint before moving to `11`

Try these five without looking at your notes:

1. **Why do we split a PDF into chunks instead of storing the whole PDF as one chunk?**
2. **What is an embedding, in your own simple words?**
3. **How can vector search find “EC2 instance” when the user asks about a “virtual server”?**
4. **What is the difference between the embedding model and Claude in your project?**
5. **Does your Lambda directly generate embeddings and search OpenSearch? If not, who manages that workflow?**

If you can explain those five clearly, then you're ready for **`11-Citations-Sessions-and-State.md`**.