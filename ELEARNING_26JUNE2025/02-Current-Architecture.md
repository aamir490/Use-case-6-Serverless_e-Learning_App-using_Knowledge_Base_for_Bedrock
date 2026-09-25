# `02-Current-Architecture.md`


## Architecture Diagram

![Serverless eLearning App Architecture](images\Architecture.png)

## Question: Explain this architecture from beginning to end

Yes. This diagram is useful for learning your project, but there is one important thing to understand first:

**It contains two different flows.**

```text
1. Document Ingestion Flow
   → prepares the knowledge

2. User Query Flow
   → uses that knowledge to answer questions
```

These do **not** happen at the same time for every question.

Think of it like studying for an exam:

> **Ingestion = preparing the book/library first.**  
> **Query = later asking the librarian a question.**

Your Codex analysis also separates these two workflows. :chatgpt-content-reference{index="0"}

---

# Part 1 — Document Ingestion Flow

Look at the **bottom half** of your architecture first.

This happens **before users start asking questions**.

### Step 1: AWS learning PDFs

Your project has AWS learning documents covering topics such as EC2, S3, Lambda, ECS, EBS and architecture/certification material.

```text
AWS Learning PDFs
        ↓
       S3
```

These documents are the **knowledge source**.

For example, suppose one document contains:

```text
Amazon EC2 provides scalable compute capacity...
```

Later, when somebody asks an EC2 question, we want the system to find relevant information from these documents.

Your repository contains seven AWS-related PDFs. :chatgpt-content-reference{index="1"}

---

## Step 2: Amazon S3

The PDFs are manually uploaded to an **Amazon S3 bucket**.

Think of S3 simply as:

> **The storage location for the original documents.**

So:

```text
Local computer
      │
      │ upload PDFs
      ▼
Amazon S3
      │
      │ documents stored
      ▼
EC2.pdf
S3.pdf
Lambda.pdf
ECS.pdf
...
```

An important project-specific point:

**Your Lambda does not read these PDFs directly from S3.**

Instead, S3 is documented as the data source for the Bedrock Knowledge Base. :chatgpt-content-reference{index="2"}

---

# Step 3: Bedrock Knowledge Base

Now we connect S3 to an **Amazon Bedrock Knowledge Base**.

Very simply, the Knowledge Base needs to transform the documents into something that can later be searched effectively.

Conceptually:

```text
PDF
 ↓
Extract/process text
 ↓
Break text into smaller pieces
 ↓
Create embeddings
 ↓
Store searchable representations
```

Let's understand those terms.

---

# Step 4: Chunking

Imagine your EC2 PDF contains 120 pages.

It would not be useful to treat all 120 pages as one huge piece of information.

Instead, document content is divided into smaller pieces called **chunks**.

Conceptually:

```text
Large EC2 document
        ↓
   Split into pieces
        ↓

Chunk 1:
"What is Amazon EC2? ..."

Chunk 2:
"How to launch an EC2 instance..."

Chunk 3:
"EC2 pricing models..."

Chunk 4:
"EC2 security groups..."

...
```

Why?

Because later, if the learner asks:

> “How can I get started with Amazon EC2?”

the system should retrieve **relevant pieces**, rather than blindly supplying the entire PDF.

We'll study chunking deeply in:

`09-Embeddings-Chunking-and-Vector-Search.md`

For this architecture lesson, just remember:

> **Chunking = breaking a large document into smaller searchable pieces.**

---

# Step 5: Embeddings

Now comes one of the most important RAG concepts.

The diagram shows **Amazon Titan** for embeddings.

Suppose we have this text:

```text
"Amazon EC2 provides scalable compute capacity."
```

An embedding model converts the meaning of that text into a numerical vector.

Conceptually:

```text
Text
 ↓
Embedding Model
 ↓
[0.21, -0.73, 0.44, 0.91, ...]
```

Why convert words into numbers?

Because computers can compare these vectors to find pieces of text that are **semantically related** to a user's question.

For now:

> **Embedding = numerical representation of the meaning of text.**

One caution: your documentation mentions Titan embeddings, but Codex found conflicting Titan G1/V2 descriptions, so we should **not claim the exact deployed embedding model is verified**. :chatgpt-content-reference{index="3"}

---

# Step 6: OpenSearch Serverless

Now we have lots of document chunks and their embeddings.

They need somewhere to be stored and searched.

Your documented architecture uses:

**Amazon OpenSearch Serverless**

Think of it as the documented **vector store/search layer**.

```text
Document chunks
      ↓
Embeddings
      ↓
OpenSearch Serverless
      ↓
Searchable vector representations
```

Later, when the learner asks something about EC2, the retrieval system can find document chunks whose meaning is relevant to the question.

Again, your Lambda does **not** directly query OpenSearch.

The repository contains no OpenSearch collection definition or index mapping, so its actual deployed configuration is unverified. :chatgpt-content-reference{index="4"}

---

# Now the knowledge is prepared

After ingestion, conceptually we have:

```text
                    INGESTION

AWS PDFs
   │
   ▼
Amazon S3
   │
   ▼
Bedrock Knowledge Base
   │
   ├── Process documents
   │
   ├── Chunk documents
   │
   ├── Create embeddings
   │
   ▼
OpenSearch Serverless
   │
   ▼
Searchable knowledge
```

You don't repeat this entire ingestion process every time a learner asks a question.

The documented project uses **manual upload and manual Knowledge Base synchronization**. There is no automated ingestion pipeline in the current repository. :chatgpt-content-reference{index="5"}

---

# Part 2 — User Query Flow

Now move to the **top half** of your diagram.

The knowledge has already been prepared.

A learner wants an answer.

---

## Step 1: Learner asks a question

For example:

> **“How can I get started with Amazon EC2?”**

Conceptually:

```text
Learner
   │
   │ Question
   ▼
API Gateway
```

---

# Step 2: Amazon API Gateway

API Gateway is the documented HTTP entry point.

Its job is essentially to receive the client's HTTP request and send the appropriate event to Lambda.

```text
Client
   │
   │ HTTP POST /query
   ▼
API Gateway
   │
   │ event
   ▼
Lambda
```

Your Lambda expects something like:

```json
{
  "prompt": "How can I get started with Amazon EC2?"
}
```

But there is a real problem in this project: the documented API Gateway mapping and JSON-body examples do not fully agree. We'll study that carefully in `06-API-Gateway-Request-Contract.md`. :chatgpt-content-reference{index="6"}

---

# Step 3: AWS Lambda

Now we reach the part that is **actually implemented in your Python application**.

Lambda receives:

```text
{
   "prompt": "How can I get started with Amazon EC2?"
}
```

Your handler reads:

```text
event["prompt"]
```

and then calls Bedrock:

```text
retrieve_and_generate(...)
```

So Lambda's responsibility is relatively small:

```text
Receive question
      ↓
Extract prompt
      ↓
Call Bedrock
      ↓
Receive response
      ↓
Extract answer text
      ↓
Return answer
```

Your code does **not** manually implement retrieval, embeddings, vector search or Claude invocation as separate application steps. :chatgpt-content-reference{index="7"}

That's an important interview point.

---

# Step 4: Bedrock `RetrieveAndGenerate`

This is the heart of the application's RAG integration.

Lambda essentially sends:

```text
Question
+
Knowledge Base ID
+
Generation model configuration
```

to Bedrock.

The API being used is:

```text
RetrieveAndGenerate
```

The name itself is helpful:

```text
Retrieve
   +
Generate
```

Conceptually:

```text
Question
   ↓
RETRIEVE
Find relevant information
from the Knowledge Base
   ↓
AUGMENT
Use relevant information
as context
   ↓
GENERATE
LLM creates answer
```

That's the central RAG idea.

Your project genuinely calls this Knowledge Base operation, which is why describing this as a RAG integration is justified. :chatgpt-content-reference{index="8"}

---

# Step 5: Retrieve relevant information

Suppose the learner asks:

> “How can I get started with Amazon EC2?”

The system doesn't ideally send hundreds of pages of PDFs to Claude.

Instead, retrieval attempts to find relevant document content.

Conceptually:

```text
Question:

"How can I get started with EC2?"

              ↓

Search knowledge

              ↓

Possible relevant chunks:

Chunk 12:
"To begin using Amazon EC2..."

Chunk 47:
"You can launch an EC2 instance..."

Chunk 83:
"EC2 instances provide..."
```

Those relevant pieces provide **context** for generation.

---

# Step 6: Claude generates the answer

Your source configures a **Claude Haiku 4.5 inference profile** as the generation target. :chatgpt-content-reference{index="9"}

Conceptually:

```text
User Question
      +
Retrieved Context
      ↓
    Claude
      ↓
Generated Answer
```

For example:

```text
Question:
"How can I get started with EC2?"

Retrieved context:
Relevant EC2 document information

        ↓

Claude

        ↓

"To get started with Amazon EC2..."
```

This is why RAG is different from simply sending the question directly to an LLM.

---

# Step 7: Answer comes back

Bedrock returns a response to Lambda.

Your current code extracts:

```text
response["output"]["text"]
```

and returns the generated answer.

So:

```text
Claude / Bedrock
       ↓
Generated response
       ↓
Lambda
       ↓
API Gateway
       ↓
Learner
```

There is another limitation here.

Bedrock can return additional information such as citations and session information, but your current handler only returns the answer text. Those other pieces are discarded. :chatgpt-content-reference{index="10"}

We'll learn that later.

---

# Put both flows together

Now you can understand your complete diagram.

```text
================================================
             KNOWLEDGE PREPARATION
================================================

AWS PDFs
   ↓
S3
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


================================================
                 QUESTION TIME
================================================

Learner
   ↓
Question
   ↓
API Gateway
   ↓
Lambda
   ↓
RetrieveAndGenerate
   ↓
Bedrock Knowledge Base
   ↓
Retrieve relevant document information
   ↓
Claude generates answer using context
   ↓
Lambda
   ↓
API Gateway
   ↓
Learner receives answer
```

## The most important thing to understand

Don't explain your architecture as:

> “Lambda calls S3, then Titan, then OpenSearch, then Claude.”

That would misrepresent your code.

A better mental model is:

```text
Lambda
   │
   │ One RetrieveAndGenerate request
   ▼
Bedrock Knowledge Base
   │
   ├── Managed retrieval
   │
   └── Managed generation
   ▼
Answer
```

Your application delegates the complex RAG work to the managed Bedrock Knowledge Base service. :chatgpt-content-reference{index="11"}

Also remember the evidence distinction:

**Implemented in code:** `Lambda → Bedrock RetrieveAndGenerate → answer`.

**Documented/intended architecture:** API Gateway, S3 ingestion, Titan embeddings and OpenSearch Serverless.

**Unverified:** whether all those AWS resources are currently running and their exact cloud configuration. :chatgpt-content-reference{index="12"}

### Check your understanding

Before we continue, explain just this part to me in your own words:

**“What is the difference between the Document Ingestion Flow and the User Query Flow?”**

Don't worry about interview language yet. I want to see whether the architecture is clear in your mind first.


---

---

---


# `02-Current-Architecture.md`

## Interview Question: Can you explain the architecture of your Serverless eLearning application?

Yes. For an interview, don't explain every AWS service immediately. Give the interviewer a **clear story from left to right**, and separate the two flows.

Your Codex analysis supports describing this as a **single-function serverless application using managed AWS services**, not as microservices. :chatgpt-content-reference{index="0"}

### Interview Answer

> “Sure. This project is a serverless document question-answering application built around Amazon Bedrock Knowledge Bases.
>
> I explain the architecture in two parts: the **document ingestion flow** and the **user query flow**.
>
> First, in the document ingestion flow, AWS learning PDFs are stored in Amazon S3. S3 is configured as the data source for the Bedrock Knowledge Base. The documents are processed and chunked, embeddings are created, and the documented architecture uses OpenSearch Serverless as the vector store. This makes the document knowledge searchable.
>
> Second is the user query flow. A learner asks an AWS-related question. The documented API Gateway layer receives the request and forwards it to a Python Lambda function.
>
> The Lambda function extracts the prompt and calls Amazon Bedrock using the `RetrieveAndGenerate` API with a configured Knowledge Base ID and Claude inference profile.
>
> Bedrock handles the retrieval and generation process. It retrieves relevant information from the knowledge base and uses that context with Claude to generate the answer.
>
> The generated response comes back to Lambda, and Lambda extracts the answer text and returns it to the client.
>
> One important design point is that Lambda does not manually create embeddings or directly query OpenSearch. Those RAG operations are delegated to the managed Bedrock Knowledge Base service.
>
> The current project is a proof of concept. The Lambda-to-Bedrock integration is implemented in code, while services such as API Gateway, S3 ingestion, Titan embeddings, and OpenSearch Serverless are documented in the setup and architecture, but their currently running AWS deployment was not verified from the repository.”

That final sentence is important because it keeps your interview explanation consistent with what Codex actually verified. :chatgpt-content-reference{index="1"}

## A shorter answer for interviews

If the interviewer doesn't want a long explanation, use something closer to this:

> “The project has two main flows: ingestion and query. During ingestion, AWS learning PDFs are stored in S3 and connected to a Bedrock Knowledge Base, where the documents are processed for vector retrieval using the documented embedding and OpenSearch Serverless setup.
>
> At query time, the learner's question reaches a Python Lambda through the documented API Gateway layer. Lambda calls Bedrock's `RetrieveAndGenerate` API. Bedrock retrieves relevant document context and uses Claude to generate an answer. Lambda then returns the generated answer to the client.
>
> The main design idea is that the application keeps Lambda very thin and delegates the RAG workflow to Amazon Bedrock Knowledge Bases.”

That is enough for your **first architecture answer**. Don't immediately start explaining vector mathematics, IAM, chunk sizes, Lambda concurrency, etc. Wait for the interviewer to drill down.

### Likely next interviewer questions

After that architecture answer, expect questions such as: **“Why did you use Bedrock Knowledge Bases instead of building RAG yourself?”**, **“What is `RetrieveAndGenerate`?”**, **“How does document ingestion work?”**, **“What are embeddings?”**, **“Why do you need a vector store?”**, **“Why OpenSearch Serverless?”**, **“What exactly does Lambda do?”**, **“Why API Gateway?”**, **“How do you handle citations?”**, **“How is the API secured?”**, **“What happens if the prompt is missing?”**, **“How did you evaluate retrieval quality?”**, and **“What would you change to make this production-ready?”**

Those are exactly why our later learning files exist. For example, your current code only returns `output.text` and discards citations/session information, so if an interviewer asks about citations, we should explain the current limitation rather than claim they are already user-visible. :chatgpt-content-reference{index="2"}

For now, don't memorize the answer word-for-word. Look at your architecture diagram and practice this sequence:

**Documents → S3 → Knowledge Base → searchable knowledge → User → API Gateway → Lambda → `RetrieveAndGenerate` → retrieval → Claude → answer.**

Once you can explain that naturally without reading, you understand the architecture at the first interview level.V


---


# `02-Current-Architecture.md`

## Question 3: Why did you use AWS Lambda in this architecture?

This is an important question because Lambda is the **main application component actually implemented in your repository**. Your project contains one Python Lambda handler that receives a prompt, calls Bedrock, extracts the answer, and returns it. :chatgpt-content-reference{index="0"}

### First understand Lambda's job

When a learner asks:

> “How can I get started with Amazon EC2?”

the flow is:

```text
Learner
   ↓
API Gateway
   ↓
AWS Lambda
   ↓
Amazon Bedrock
   ↓
AWS Lambda
   ↓
Answer
```

Lambda acts as the **application/backend layer between the incoming request and Bedrock**.

In your project, Lambda does roughly four things:

```text
1. Receive event
        ↓
2. Read event["prompt"]
        ↓
3. Call Bedrock RetrieveAndGenerate
        ↓
4. Extract and return output["text"]
```

That exact basic behavior is supported by the inspected code. :chatgpt-content-reference{index="1"}

### Why does Lambda make sense here?

Your backend logic is very small. You don't currently need a continuously running web server just to receive a question and make one Bedrock request.

Conceptually:

```text
Request arrives
      ↓
Lambda executes
      ↓
Calls Bedrock
      ↓
Returns answer
      ↓
Invocation finishes
```

So the architecture keeps the application layer small while AWS manages the function execution.

Also notice what Lambda **doesn't** do:

```text
Lambda does NOT:
❌ Read the PDFs directly
❌ Create embeddings
❌ Implement vector similarity search
❌ Directly search OpenSearch
❌ Train Claude
❌ Implement an AI agent

Lambda DOES:
✓ Receive the prompt
✓ Call Bedrock RetrieveAndGenerate
✓ Receive the response
✓ Return the generated answer
```

That distinction is very important for your interview explanation. :chatgpt-content-reference{index="2"}

## Interview Question

**Interviewer:** “Why did you use AWS Lambda in this project?”

A good answer in your own project context would be:

> “I used AWS Lambda as the lightweight backend compute layer for the application. The backend logic is small: Lambda receives the learner's prompt, calls Amazon Bedrock's `RetrieveAndGenerate` API using the configured Knowledge Base, extracts the generated answer, and returns it.
>
> This fits the serverless architecture because I don't need to maintain a continuously running application server for this small request-response workflow. It also keeps the application layer simple because the actual retrieval and generation work is delegated to Bedrock Knowledge Bases.”

One thing **not** to say is:

> “I used Lambda because it automatically makes the entire application infinitely scalable and highly available.”

Your repository doesn't contain measurements establishing capacity or availability. The analysis specifically notes that Lambda's stateless handler simplifies concurrent invocation, but downstream Bedrock/vector retrieval quotas and other limits still matter. :chatgpt-content-reference{index="3"}

### Check your understanding

Now imagine I'm the interviewer:

**“Aamir, what exactly is the responsibility of AWS Lambda in your eLearning project, and why did you choose Lambda?”**

Answer me in your own words. I'll review your answer like an interviewer before we move to **Question 4**.


---

---
# `02-Current-Architecture.md`

## Question 2: What are the main components in the current architecture, and what does each one do?

Good—now we're studying **architecture**, not the general project overview.

Before understanding the complete flow, you need to recognize each component separately.

According to your Codex analysis, think about the architecture as:

```text
                    QUERY SIDE

Learner / API Client
        │
        ▼
   API Gateway
        │
        ▼
    AWS Lambda
        │
        ▼
Bedrock Knowledge Base
        │
        ▼
 Retrieve + Generate
        │
        ▼
      Answer


                  KNOWLEDGE SIDE

      AWS PDF Documents
              │
              ▼
             S3
              │
              ▼
     Bedrock Knowledge Base
              │
        ┌─────┴─────┐
        ▼           ▼
   Embeddings    Vector Store
    (Titan)      (OpenSearch)
```

This matches the broad intended architecture found by Codex, while we need to remember that not every component is verified as a currently deployed AWS resource. :chatgpt-content-reference{index="0"}

### Component 1 — API Gateway

Think of API Gateway as the **entry door** to the backend.

A client wants to ask:

```text
"How can I get started with Amazon EC2?"
```

The documented architecture expects API Gateway to receive the HTTP request and pass the question toward Lambda.

So:

```text
Client
   ↓
HTTP request
   ↓
API Gateway
   ↓
Lambda
```

But there is an important project-specific fact: **API Gateway is documented, not implemented through infrastructure-as-code in the repository.** Its actual deployed state was not verified. :chatgpt-content-reference{index="1"}

---

### Component 2 — AWS Lambda

This is the most important **implemented application component**.

Your actual Python code contains:

```text
lambda_handler(event, context)
```

The Lambda handler:

```text
Receives event
     ↓
Reads event["prompt"]
     ↓
Calls Bedrock
     ↓
Receives Bedrock response
     ↓
Extracts output["text"]
     ↓
Returns answer
```

This part is directly supported by your application code. :chatgpt-content-reference{index="2"}

Think of Lambda as the **application bridge**.

It doesn't perform the complete RAG process itself.

---

### Component 3 — Amazon Bedrock Knowledge Base

This is the central AI/RAG service in the architecture.

Lambda essentially tells Bedrock:

```text
Here is my question.

Use this Knowledge Base.

Use this configured generation model.

Retrieve relevant knowledge and generate an answer.
```

Your application uses:

```text
retrieve_and_generate(...)
```

So your application delegates much of the RAG work to AWS. :chatgpt-content-reference{index="3"}

This distinction is very important:

```text
❌ Lambda itself searches OpenSearch
❌ Lambda creates embeddings
❌ Lambda reads PDFs
❌ Lambda constructs the complete RAG pipeline

✓ Lambda calls Bedrock RetrieveAndGenerate
✓ Bedrock manages the retrieval/generation operation
```

---

### Component 4 — Amazon S3

S3 belongs mainly to the **knowledge ingestion side**.

Conceptually:

```text
AWS PDFs
   ↓
Upload
   ↓
S3 bucket
   ↓
Bedrock Knowledge Base data source
```

Your Lambda does **not** directly call S3.

The repository documentation describes S3 as the place where the source PDFs are uploaded for Knowledge Base ingestion. :chatgpt-content-reference{index="4"}

---

### Component 5 — Embedding model

The architecture documentation describes **Amazon Titan embeddings**.

We'll study embeddings deeply later.

For now:

```text
Document text

"Amazon EC2 provides scalable
compute capacity..."

        ↓

Embedding model

        ↓

[0.12, -0.43, 0.87, ...]
```

The important idea is:

> An embedding converts text into a numerical representation that can help find semantically similar information.

But we need to be precise with *this project*: the documentation mixes Titan G1 and Titan V2 descriptions, so the exact deployed embedding model was **not verified**. :chatgpt-content-reference{index="5"}

---

### Component 6 — OpenSearch Serverless

The documented architecture uses **OpenSearch Serverless as the vector store**.

Very simply:

```text
PDF
 ↓
Chunks
 ↓
Embeddings
 ↓
OpenSearch Serverless
 ↓
Searchable vectors
```

When relevant knowledge is needed, the Knowledge Base can use its configured vector store to find relevant document content.

Again, your Lambda does **not directly query OpenSearch**.

The repository also doesn't contain the OpenSearch collection definition, index mapping, network policy, or data-access policy. :chatgpt-content-reference{index="6"}

---

### Component 7 — Claude

After relevant information is retrieved, a language model generates the natural-language answer.

Your source code selects a **Claude Haiku 4.5 inference profile** as the generation target. :chatgpt-content-reference{index="7"}

Very simply:

```text
User question
      +
Relevant retrieved information
      ↓
    Claude
      ↓
Natural-language answer
```

We'll learn exactly how retrieval and generation connect when we reach the RAG/Bedrock files.

---

## The most important architecture lesson right now

Don't see this as seven independent services manually connected by your Python code.

Your code is much simpler:

```text
YOUR APPLICATION CODE

Lambda
   │
   │ retrieve_and_generate()
   ▼
Bedrock
```

The wider documented AWS architecture is:

```text
API Gateway
     ↓
   Lambda
     ↓
Bedrock Knowledge Base
     ↓
Retrieval + Generation
     ↓
   Answer


Knowledge preparation:

PDFs
 ↓
S3
 ↓
Bedrock Knowledge Base
 ↓
Embedding / Vector Store
```

And we must keep the evidence distinction clear:

**Implemented in code:** Lambda → Bedrock `RetrieveAndGenerate`.

**Documented/intended:** API Gateway, S3 ingestion, Titan embeddings, OpenSearch Serverless and related AWS setup.

**Unverified:** whether those AWS resources are currently deployed/running and their exact configuration. :chatgpt-content-reference{index="8"}

### Before Question 3

I want you to try something slightly different.

Look at this:

```text
API Gateway → Lambda → Bedrock Knowledge Base → Answer
```

Tell me in your own words:

**What is Lambda's job in this architecture?**

Don't give an interview answer. Just tell me what you understand.