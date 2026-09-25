# `08-Bedrock-Knowledge-Bases-and-RetrieveAndGenerate.md`

Now we move from **general RAG** to the main AWS service that makes RAG work in your project:

**Amazon Bedrock Knowledge Bases + `RetrieveAndGenerate`**

Your actual Lambda calls Bedrock's `retrieve_and_generate()` operation with Knowledge Base ID `BM8XRUDITH` and a configured Claude Haiku 4.5 inference profile. :chatgpt-content-reference{index="0"}

We'll use **10 questions** so you understand both the concept and interview side.

---

## Question 1: What is Amazon Bedrock Knowledge Bases?

### Answer

Amazon Bedrock Knowledge Bases is the **managed RAG layer** used by your application.

Remember our general RAG flow:

```text
Documents
   ↓
Prepare/index knowledge
   ↓
Retrieve relevant information
   ↓
Give context to LLM
   ↓
Generate answer
```

Instead of writing all of that retrieval orchestration yourself, your project delegates the RAG operation to Bedrock Knowledge Bases.

In your documented architecture:

```text
AWS PDFs
   ↓
Amazon S3
   ↓
Bedrock Knowledge Base
   ↓
Document processing/chunking
   ↓
Embeddings
   ↓
Vector Store
```

Then at query time:

```text
Question
   ↓
Bedrock Knowledge Base
   ↓
Retrieve relevant information
   ↓
Claude generation
   ↓
Answer
```

The repository supports the Lambda → Bedrock Knowledge Base integration directly, while the exact live ingestion/vector-store configuration wasn't verified. :chatgpt-content-reference{index="1"}

### Interview answer

> “I used Amazon Bedrock Knowledge Bases as the managed RAG layer. It allows the application to retrieve relevant information from an indexed knowledge source and use that information during LLM generation, rather than implementing the complete retrieval pipeline manually in Lambda.”

---

# Question 2: Why did you use Bedrock Knowledge Bases instead of building RAG manually?

### Answer

There are two broad approaches.

### Manual RAG

You could build components yourself:

```text
Application
   ↓
Parse documents
   ↓
Chunk documents
   ↓
Call embedding model
   ↓
Store vectors
   ↓
Embed user query
   ↓
Search vector database
   ↓
Select chunks
   ↓
Build prompt/context
   ↓
Call LLM
   ↓
Return answer
```

That gives more control, but also creates more application code and operational responsibility.

### Managed approach in your project

Your Lambda stays small:

```text
Lambda
   ↓
Boto3
   ↓
RetrieveAndGenerate
   ↓
Bedrock Knowledge Base
   ↓
Managed retrieval + generation
```

Your actual Lambda does not contain custom code for query embedding, similarity search, document ranking, context assembly, or separate LLM invocation. :chatgpt-content-reference{index="2"}

### Interview answer

> “I chose Bedrock Knowledge Bases because this project has a relatively simple document-Q&A requirement. I could keep Lambda thin and delegate the retrieval-and-generation workflow to a managed AWS service instead of implementing embedding, vector-search, context assembly, and model invocation separately.”

Notice that this doesn't mean a managed solution is **always better**. It means it fits the current project's requirements.

---

# Question 3: What is `RetrieveAndGenerate`?

### Answer

The name itself tells us what it does:

```text
RETRIEVE
   +
GENERATE
```

### Retrieve

Find information relevant to the user's question from the configured Knowledge Base.

```text
Question:
"How can I get started with EC2?"

          ↓

RETRIEVE

          ↓

Relevant EC2 information
```

### Generate

Use the retrieved information as context for generation.

```text
Question
    +
Retrieved Context
       ↓
     Claude
       ↓
     Answer
```

Together:

```text
Question
   ↓
RetrieveAndGenerate
   ↓
Retrieve relevant knowledge
   ↓
Use retrieved context
   ↓
Generate answer
   ↓
Response
```

That's the core API operation your Lambda uses. :chatgpt-content-reference{index="3"}

### Easy definition

> **`RetrieveAndGenerate` performs retrieval and generation as one managed Bedrock operation.**

---

# Question 4: What exactly does your Lambda send to `RetrieveAndGenerate`?

### Answer

Conceptually, your Lambda supplies three important things:

```text
1. User Question
2. Knowledge Base ID
3. Generation Model Configuration
```

Your inspected code uses:

```text
Knowledge Base ID
BM8XRUDITH
```

and selects a:

```text
Claude Haiku 4.5 inference profile
```

as the generation target. :chatgpt-content-reference{index="4"}

So conceptually:

```text
Lambda
  │
  ├── "How can I get started with EC2?"
  │
  ├── Knowledge Base = BM8XRUDITH
  │
  └── Generation model = Claude profile
  │
  ▼
RetrieveAndGenerate
```

Bedrock then knows:

**what the user is asking**, **which Knowledge Base to retrieve from**, and **which configured generation target to use**.

---

# Question 5: What happens internally after Lambda calls `RetrieveAndGenerate`?

### Answer

At a high level, think of it as:

```text
User Question
      ↓
RetrieveAndGenerate
      ↓
Search configured Knowledge Base
      ↓
Find relevant document information
      ↓
Use retrieved information as context
      ↓
Generation model
      ↓
Generated Answer
      ↓
Bedrock Response
```

For example:

```text
QUESTION

"How can I get started with EC2?"

        ↓

RETRIEVAL

Relevant EC2 information

        ↓

CONTEXT

Question + EC2 information

        ↓

GENERATION

Claude

        ↓

ANSWER
```

But be careful with interview wording.

Don't say:

> “My Lambda creates the query embedding, searches OpenSearch, builds the context and then calls Claude.”

Your Lambda doesn't implement those steps itself. :chatgpt-content-reference{index="5"}

Say:

> “My Lambda invokes Bedrock's managed `RetrieveAndGenerate` operation, which handles the retrieval-and-generation workflow against the configured Knowledge Base and model.”

---

# Question 6: Does Lambda directly call S3, Titan, OpenSearch, and Claude?

### Answer

**No. This is one of the most important facts about your project.**

It is tempting to explain the architecture like:

```text
Lambda
 ↓
S3
 ↓
Titan
 ↓
OpenSearch
 ↓
Claude
```

But that's **not what your application code does**.

Your code-backed boundary is closer to:

```text
Lambda
   ↓
Boto3
   ↓
Bedrock RetrieveAndGenerate
   ↓
Bedrock-managed RAG operation
   ↓
Response
```

S3, the documented Titan embedding model, and OpenSearch Serverless belong to the **Knowledge Base ingestion/retrieval architecture**.

Your Lambda doesn't directly invoke those services. :chatgpt-content-reference{index="6"}

### Interview answer

> “No. My Lambda doesn't separately call S3, Titan, OpenSearch, and Claude. It calls Bedrock's `RetrieveAndGenerate` API. The Knowledge Base manages the retrieval-and-generation workflow using its configured data source, vector store, and generation model.”

This is a very strong answer because it shows you understand the **service boundary**.

---

# Question 7: What does `RetrieveAndGenerate` return?

### Answer

The Bedrock response contains more information than your application currently exposes.

Your Lambda currently extracts:

```python
response["output"]["text"]
```

Conceptually:

```text
Bedrock Response
│
├── output
│    └── text       ← KEEP
│
├── citations       ← currently discarded
│
└── session info    ← currently discarded
```

Then Lambda returns the answer text. :chatgpt-content-reference{index="7"}

So your current application is essentially:

```text
Bedrock
   ↓
Full response
   ↓
Lambda
   ↓
Extract output.text
   ↓
Return answer
```

### Current limitation

You're losing useful information.

For a learning application, citations could be particularly valuable because a learner may want to know:

> “Which AWS document did this answer come from?”

That's something you could improve in a production version.

---

# Question 8: What is the session ID, and does your application have conversation memory?

### Answer

Your current application should **not** be described as having implemented conversational memory.

The Bedrock response can include session information, but your handler does not persist or reuse it.

Current behavior:

```text
Question 1
   ↓
RetrieveAndGenerate
   ↓
Answer
   ↓
Session information discarded


Question 2
   ↓
New request
   ↓
No application-managed previous conversation
```

Your project analysis specifically found:

- no conversation-history database,
- no application cache for conversations,
- no session ID reuse,
- no implemented multi-turn continuity. :chatgpt-content-reference{index="8"}

So don't tell an interviewer:

> ❌ “My chatbot remembers the whole conversation.”

Instead:

> “The current implementation is stateless at the application level. It doesn't persist or reuse Bedrock session information, so multi-turn conversational continuity isn't implemented.”

---

# Question 9: What retrieval settings are you controlling?

### Answer

This is where understanding your **actual implementation** matters.

Your current Lambda doesn't explicitly configure advanced retrieval controls such as:

```text
Number of retrieved results
Metadata filtering
Search type
Reranking
Query transformation
Quality threshold
Custom generation prompt
Temperature
Token limit
Custom abstention behavior
```

Codex found these aren't explicitly controlled by your current request. :chatgpt-content-reference{index="9"}

So if an interviewer asks:

> “How many chunks are you retrieving?”

don't invent a number.

Say:

> “In the current implementation I haven't explicitly configured the retrieval-result count in the Lambda request, so I wouldn't claim a specific value. That's one area I'd tune and evaluate in a production version.”

That's a much better engineering answer than guessing.

---

# Question 10: What are the limitations of your current Bedrock Knowledge Base implementation?

### Answer

This is a powerful interview question because it lets you demonstrate that you understand more than just the happy path.

Your current implementation has several important limitations.

### 1. Citations aren't returned to the user

```text
Bedrock citations
      ↓
Lambda
      ↓
Discarded
```

### 2. Session information isn't reused

So multi-turn conversation isn't implemented.

### 3. Retrieval isn't explicitly tuned

No explicit:

```text
result count
metadata filters
reranker
quality threshold
```

in your current Lambda request.

### 4. No custom generation configuration

Your Lambda doesn't explicitly configure custom prompt templates, temperature, token limits, or abstention logic.

### 5. Source quality needs improvement

Some of the PDFs in your repository contain weak/incomplete answer content, which can directly affect RAG quality. :chatgpt-content-reference{index="10"}

### 6. Knowledge Base configuration isn't reproducible from the repo

There is no executable infrastructure definition for the actual Knowledge Base/vector-store configuration.

### 7. Deployment is unverified

The repository proves what the code intends to call, but it does not prove those AWS resources are currently running successfully.

These limitations are consistent with Codex's production-readiness findings. :chatgpt-content-reference{index="11"}

---

# Complete Bedrock Knowledge Base Flow

Now put everything together:

```text
             DOCUMENT INGESTION
             ==================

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
   Embeddings
       ↓
OpenSearch Serverless
       ↓
Searchable Knowledge


               QUERY TIME
               ==========

Learner
   │
   │ "How can I get started with EC2?"
   ▼
API Gateway
   ↓
Lambda
   ↓
Boto3
   ↓
retrieve_and_generate()
   │
   ├── Question
   ├── Knowledge Base ID
   └── Generation model
   ↓
Amazon Bedrock Knowledge Base
   ↓
Retrieve relevant information
   ↓
Use retrieved information as context
   ↓
Claude
   ↓
Generated Response
   ↓
Lambda
   ↓
response["output"]["text"]
   ↓
Learner
```

The key simplification to keep in your head is:

```text
Lambda
   ↓
RetrieveAndGenerate
   ↓
Bedrock-managed RAG
   ↓
Answer
```

---

# Interview Question

## “How did you use Amazon Bedrock Knowledge Bases and `RetrieveAndGenerate` in your project?”

A strong answer is:

> “I used Amazon Bedrock Knowledge Bases as the managed RAG layer for the application.
>
> The documented ingestion architecture stores AWS learning PDFs in S3 and connects them to a Bedrock Knowledge Base, with document chunking, embeddings, and OpenSearch Serverless providing the searchable knowledge layer.
>
> At query time, my Python Lambda receives the learner's prompt and uses a Boto3 `bedrock-agent-runtime` client to call the `RetrieveAndGenerate` API. I provide the user input, the configured Knowledge Base ID, and a Claude inference profile.
>
> Bedrock then manages the retrieval-and-generation workflow. My Lambda doesn't directly query OpenSearch or create embeddings. Once Bedrock returns the response, Lambda currently extracts `response['output']['text']` and returns that answer.
>
> One improvement I identified is to expose citations and handle session information rather than discarding them.”

That answer closely follows what your code actually does. :chatgpt-content-reference{index="12"}

---

## Quick Revision — 10 Questions

Before moving on, you should eventually be able to answer these without looking:

1. **What is Amazon Bedrock Knowledge Bases?**
2. **Why use a managed Knowledge Base instead of implementing RAG manually?**
3. **What is `RetrieveAndGenerate`?**
4. **What does your Lambda send to `RetrieveAndGenerate`?**
5. **What happens after `RetrieveAndGenerate` is called?**
6. **Does Lambda directly call S3, Titan, OpenSearch and Claude?**
7. **What information does `RetrieveAndGenerate` return, and what does your Lambda keep?**
8. **Does your current application implement conversation memory?**
9. **What retrieval settings does your current Lambda explicitly control?**
10. **What would you improve in the current Bedrock Knowledge Base implementation?**

The most important thing from this file is not memorizing an AWS definition. It is understanding the boundary:

**Your code handles the application request; Bedrock Knowledge Bases handles the managed RAG workflow.**