# `19-Complete-Project-Storytelling.md`

## 20 Project Storytelling Interview Questions & Answers

Yes. For this file, I recommend keeping the **complete project story plus these 20 Q&A**. These questions force you to explain the project from beginning to end instead of memorizing isolated AWS definitions.

---

### Question 1: Tell me about your Serverless eLearning project.

**Answer:**

My project is a **serverless RAG-based eLearning Q&A application on AWS**.

The problem I wanted to solve was that learners may have multiple AWS learning PDFs, and manually searching through those documents to find answers can take time.

The solution allows a learner to ask a natural-language question. The backend uses AWS Lambda and Amazon Bedrock Knowledge Bases to retrieve relevant information from the learning documents and generate an answer.

At a high level, there are two flows:

```text
Document Ingestion:
PDFs → S3 → Bedrock Knowledge Base
     → Chunking → Embeddings → Vector Store

Question Flow:
Learner → API Gateway → Lambda
        → Boto3 → RetrieveAndGenerate
        → Bedrock Knowledge Base
        → Answer
```

The actual application is intentionally small: one Python Lambda handler acts as the integration layer with Bedrock. It is a document-Q&A proof of concept rather than a complete LMS. :chatgpt-content-reference{index="0"}

---

### Question 2: What problem does this project solve?

**Answer:**

The main problem is **finding information efficiently inside multiple learning documents**.

Without the application:

```text
Question
   ↓
Open PDFs
   ↓
Search manually
   ↓
Read different sections
   ↓
Find answer
```

With the application:

```text
Question
   ↓
RAG System
   ↓
Retrieve relevant information
   ↓
Generate answer
```

So instead of manually searching documents, the learner can ask questions in natural language.

---

### Question 3: Why did you use RAG?

**Answer:**

RAG stands for:

**Retrieval-Augmented Generation.**

I use RAG because I want the LLM to answer using relevant information retrieved from the learning documents rather than relying only on its existing model knowledge.

The basic process is:

```text
Question
   ↓
Retrieve relevant document chunks
   ↓
Add them as context
   ↓
LLM generates answer
```

This can improve grounding, but I would **not** say that RAG completely eliminates hallucinations. The quality still depends on the source documents, retrieval quality and generation behavior. The project analysis specifically identifies source-document quality as a risk. :chatgpt-content-reference{index="1"}

---

### Question 4: Can you explain the architecture of your project?

**Answer:**

I explain the architecture as two separate flows.

**First is document ingestion:**

```text
AWS Learning PDFs
       ↓
Amazon S3
       ↓
Bedrock Knowledge Base
       ↓
Chunking
       ↓
Embeddings
       ↓
Vector Store
```

**Second is query processing:**

```text
Learner
   ↓
API Gateway
   ↓
Lambda
   ↓
Boto3
   ↓
Bedrock RetrieveAndGenerate
   ↓
Knowledge Base
   ↓
Claude
   ↓
Answer
```

An important point is that Lambda does **not** separately call S3, Titan, OpenSearch and Claude. It makes a managed `RetrieveAndGenerate` request to Bedrock. :chatgpt-content-reference{index="2"}

---

### Question 5: What happens when documents are added to the Knowledge Base?

**Answer:**

In the documented architecture, the PDFs are uploaded to S3 and S3 acts as the Knowledge Base data source.

Conceptually:

```text
PDF
 ↓
S3
 ↓
Knowledge Base Sync
 ↓
Document Processing
 ↓
Chunking
 ↓
Embeddings
 ↓
Vector Index
```

After synchronization, the processed information can be used for retrieval.

However, the repository doesn't contain an automated ingestion pipeline. Uploading and Knowledge Base synchronization are documented as manual operations. :chatgpt-content-reference{index="3"}

---

### Question 6: What is chunking, and why is it needed?

**Answer:**

Chunking means dividing a large document into smaller pieces.

For example:

```text
100-page PDF
     ↓
Smaller text chunks
     ↓
Chunk 1
Chunk 2
Chunk 3
...
```

We don't normally want to retrieve an entire large PDF for every question.

Smaller, meaningful chunks allow the retrieval system to find the specific section relevant to the user's question.

Chunk size matters because chunks that are too large can contain unnecessary information, while chunks that are too small may lose useful context.

For this project, I would not claim a specific chunk size because the exact deployed chunking configuration wasn't verified. :chatgpt-content-reference{index="4"}

---

### Question 7: What are embeddings?

**Answer:**

Embeddings are numerical representations of text.

Conceptually:

```text
"Amazon EC2 provides virtual servers"
                 ↓
             Embedding
                 ↓
[0.12, -0.42, 0.73, ...]
```

Texts with related meaning can have related representations in embedding space.

This allows semantic retrieval.

For example:

```text
Document:
"Launching an EC2 virtual machine"

Question:
"How can I create a virtual server?"
```

The exact words differ, but their meanings are related.

The project documentation refers to Amazon Titan for embeddings, although the exact live embedding model wasn't verified. :chatgpt-content-reference{index="5"}

---

### Question 8: What is the role of OpenSearch Serverless?

**Answer:**

In the documented architecture, OpenSearch Serverless provides the **vector-store layer**.

Conceptually:

```text
Document chunks
      ↓
Embeddings
      ↓
Vector Store
      ↓
Semantic Retrieval
```

When a question is asked, the retrieval system needs to find relevant indexed information.

But my Lambda does **not** directly query OpenSearch.

The repository also doesn't contain the OpenSearch collection/index/network/data-access configuration, so I describe it as part of the documented Knowledge Base architecture rather than claiming I verified the live OpenSearch deployment. :chatgpt-content-reference{index="6"}

---

### Question 9: What happens when the learner asks a question?

**Answer:**

Suppose the learner asks:

> “How can I get started with Amazon EC2?”

The application flow is:

```text
Question
   ↓
API Gateway
   ↓
Lambda
   ↓
event["prompt"]
   ↓
Boto3
   ↓
retrieve_and_generate()
   ↓
Bedrock Knowledge Base
   ↓
Retrieve relevant information
   ↓
Claude generates answer
   ↓
response["output"]["text"]
   ↓
Lambda response
```

This flow is backed by the actual Lambda source for the application portion. :chatgpt-content-reference{index="7"}

---

### Question 10: What exactly does your Lambda function do?

**Answer:**

My Lambda is a **thin integration layer**.

It does four main things:

```text
Receive prompt
     ↓
Call Bedrock RetrieveAndGenerate
     ↓
Extract generated answer
     ↓
Return response
```

The code creates a Boto3 `bedrock-agent-runtime` client, reads `event["prompt"]`, calls `retrieve_and_generate()` using the configured Knowledge Base and generation model, extracts `response["output"]["text"]`, and returns it.

The Lambda does not manually create embeddings, perform vector similarity search, assemble retrieved chunks or separately invoke Claude. :chatgpt-content-reference{index="8"}

---

### Question 11: Why did you use Boto3?

**Answer:**

Boto3 is the AWS SDK for Python.

Because my application code is Python, Boto3 provides the programmatic interface between Lambda and AWS services.

In this project:

```text
Python Lambda
     ↓
Boto3
     ↓
bedrock-agent-runtime
     ↓
RetrieveAndGenerate
```

Also, the name `bedrock-agent-runtime` does **not** mean my application is an AI-agent application. There are no implemented tools, action groups, planning workflow or agent state in this project. :chatgpt-content-reference{index="9"}

---

### Question 12: Why did you choose AWS Lambda?

**Answer:**

The backend logic is small and request-driven.

It mainly performs:

```text
Request
   ↓
Call Bedrock
   ↓
Response
```

So Lambda is a reasonable serverless compute choice because I don't need to operate a continuously running application server for the current workload.

I wouldn't say Lambda is always better than ECS or Kubernetes. It fits the requirements of **this application**.

The current project is a single-function serverless application rather than a microservices architecture. :chatgpt-content-reference{index="10"}

---

### Question 13: Why did you use Bedrock Knowledge Bases instead of building RAG manually?

**Answer:**

I chose a managed RAG approach.

Without a managed Knowledge Base, I might need to implement more of the pipeline myself:

```text
Question
 ↓
Create query embedding
 ↓
Search vector database
 ↓
Rank results
 ↓
Build context
 ↓
Construct prompt
 ↓
Invoke LLM
 ↓
Process response
```

With Bedrock Knowledge Bases:

```text
Lambda
   ↓
RetrieveAndGenerate
   ↓
Managed RAG workflow
```

This keeps my application code much simpler.

The trade-off is that a managed solution gives me less low-level control than implementing every retrieval component myself. :chatgpt-content-reference{index="11"}

---

### Question 14: Which LLM are you using?

**Answer:**

The inspected Lambda source configures a **Claude Haiku 4.5 inference profile** as its generation target.

So conceptually:

```text
Retrieved Context
      +
User Question
      ↓
Claude Haiku 4.5
      ↓
Generated Answer
```

I would phrase this carefully as the **configured generation target**, because the repository itself doesn't prove that the live AWS deployment is currently available and successfully using it. :chatgpt-content-reference{index="12"}

---

### Question 15: Does your application provide citations?

**Answer:**

Not to the client in its current implementation.

Bedrock's response can contain more information, but my Lambda currently extracts only:

```python
response["output"]["text"]
```

Therefore:

```text
Bedrock Response
│
├── Answer text   → ✓ Returned
├── Citations     → ✗ Discarded
└── Session info  → ✗ Not reused
```

For a production V2, I would expose useful citation information so learners can see which source material supports an answer. :chatgpt-content-reference{index="13"}

---

### Question 16: Does your application support conversation memory?

**Answer:**

No, not in the current implementation.

Each request is essentially handled independently:

```text
Question 1 → Answer 1

Question 2 → Answer 2
```

The application doesn't maintain a user conversation-history database or reuse Bedrock session information.

Also, reuse of the Boto3 client across warm Lambda invocations should not be confused with conversational memory.

If multi-turn learning became a requirement, I would design session handling and potentially persistent conversation storage based on the retention requirements. :chatgpt-content-reference{index="14"}

---

### Question 17: What challenges or limitations did you identify?

**Answer:**

I identified several important limitations while reviewing the project.

The most important ones are:

```text
Incomplete source-document content
        ↓
API Gateway/Lambda contract inconsistency
        ↓
No proper input validation
        ↓
Citations/session information discarded
        ↓
Hardcoded/inconsistent configuration
        ↓
No persistent conversation history
        ↓
Broad IAM guidance
        ↓
Manual deployment
        ↓
No automated RAG evaluation
```

The important lesson was that building the AI call is only one part of building a reliable RAG application. :chatgpt-content-reference{index="15"}

---

### Question 18: What was the biggest lesson you learned from this project?

**Answer:**

One of my biggest lessons was:

> **RAG quality depends heavily on the quality of the source data.**

Initially, it can be easy to focus on:

```text
LLM
Embeddings
Vector Database
AWS Services
```

But if the original documents contain incomplete or poor-quality information:

```text
Poor Document
      ↓
Poor Chunk
      ↓
Retrieval
      ↓
Poor Context
      ↓
Potentially Poor Answer
```

Some of the inspected PDFs contain incomplete FAQ content, so this is a real issue in this project rather than just a theoretical concern. :chatgpt-content-reference{index="16"}

A second major lesson is that **application deployment and knowledge deployment are separate lifecycles**.

```text
Code Change
   ↓
Lambda Deployment
```

is different from:

```text
Document Change
   ↓
S3
   ↓
Knowledge Base Sync
   ↓
Changed Retrieval Behavior
```

That's an important production RAG concept.

---

### Question 19: How would you make this project production-ready?

**Answer:**

I wouldn't start by adding many more AWS services.

I would improve the existing architecture in priority order.

```text
Improve document quality
        ↓
Standardize API contract
        ↓
Input validation + error handling
        ↓
Authentication + least-privilege IAM
        ↓
Return citations
        ↓
Externalize configuration
        ↓
RAG evaluation
        ↓
Infrastructure as Code
        ↓
Controlled CI/CD
        ↓
Observability
```

I would keep the basic Lambda + S3 + Bedrock Knowledge Bases architecture because it fits the current use case.

Features such as persistent conversation history, caching, reranking or more advanced retrieval should be added only when requirements or evaluation results justify them. :chatgpt-content-reference{index="17"}

---

### Question 20: Give me the complete project story from problem to production V2.

**Answer:**

> “I worked on a serverless eLearning document Q&A application on AWS. The problem was that learners may have multiple AWS learning PDFs, and manually searching those documents for information can be inefficient.
>
> I used a RAG-based approach so a learner could ask a natural-language question and receive an answer based on relevant learning material.
>
> I divide the architecture into two flows. On the ingestion side, AWS learning PDFs are documented as being stored in Amazon S3 and connected to an Amazon Bedrock Knowledge Base. The Knowledge Base handles the managed document-processing and retrieval workflow, with Titan documented for embeddings and OpenSearch Serverless as the vector-store layer.
>
> On the query side, API Gateway is documented as the HTTP entry point. A Python Lambda receives the learner's prompt and uses Boto3's `bedrock-agent-runtime` client to call Bedrock's `RetrieveAndGenerate` operation. The request specifies the Knowledge Base and configured Claude Haiku 4.5 inference profile. Bedrock manages retrieval and generation, and Lambda extracts the generated answer and returns it.
>
> One important design decision was keeping Lambda thin. Instead of manually implementing embeddings, vector search, context assembly and separate model invocation in Python, I delegated those responsibilities to Bedrock Knowledge Bases.
>
> While reviewing the project, I identified limitations including incomplete source content, an inconsistent API request contract, missing input validation, citations and session information not being exposed, hardcoded configuration, and a manual deployment process.
>
> For a production V2, I would keep the basic serverless architecture but improve the document corpus first, standardize the API contract, add validation and stronger security, expose citations, externalize configuration, introduce RAG evaluation, define the infrastructure as code, add controlled CI/CD and improve observability.
>
> I would only introduce additional components such as persistent conversation storage, caching or more advanced retrieval if the application requirements and evaluation results showed that they were needed.”

That is the **full project story** you should eventually be able to explain naturally. It stays within what the project analysis says you can defensibly claim. :chatgpt-content-reference{index="18"}

---

## Your storytelling map

Don't try to memorize all 20 answers word-for-word. Memorize this **story sequence**:

```text
1. PROBLEM
   Manual PDF searching
        ↓
2. SOLUTION
   RAG-based eLearning Q&A
        ↓
3. INGESTION
   PDF → S3 → Bedrock KB
        ↓
4. RAG PREPARATION
   Chunk → Embed → Vector Store
        ↓
5. QUERY
   User → API Gateway → Lambda
        ↓
6. APPLICATION
   Lambda → Boto3 → RetrieveAndGenerate
        ↓
7. AI
   Retrieve context → Claude → Answer
        ↓
8. DESIGN DECISION
   Thin Lambda + Managed RAG
        ↓
9. LIMITATIONS
   Data + API + Validation + Security
   + Citations + Deployment
        ↓
10. PRODUCTION V2
   Improve reliability before complexity
```

For interview preparation, **Questions 1, 4, 9, 10, 13, 17, 19 and 20 are the highest-value ones to practice speaking aloud first.**

Your next file, **`20-Interview-Questions-and-Answers.md`**, should be different from this one: instead of another project story, we should create a **larger technical interview question bank** covering follow-up questions an interviewer can attack from this project—RAG, Bedrock, Lambda, API Gateway, IAM, S3, embeddings, vector search, architecture, security, deployment, and scenario-based questions.