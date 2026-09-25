# `20-Interview-Questions-and-Answers.md`

This file is your **technical interview question bank** for the Serverless eLearning RAG project.

`19-Complete-Project-Storytelling.md` prepared you to **tell the complete story**.

Now `20` prepares you for what happens after your explanation:

> **Interviewer:** “Okay, I understand your project. Now I have some technical questions…”

We'll cover **30 project-specific interview questions**, starting with basic questions and gradually moving into deeper architecture, RAG, AWS, and scenario questions.

---

## Section 1 — Project Fundamentals

### Question 1: What is your project?

**Answer:**

My project is a **serverless RAG-based eLearning document Q&A application on AWS**.

The purpose is to allow learners to ask natural-language questions about AWS learning documents instead of manually searching through multiple PDFs.

The application uses a Python Lambda as a thin backend and Amazon Bedrock Knowledge Bases as the managed RAG layer. The repository is best described as an educational document-Q&A proof of concept rather than a complete LMS. :chatgpt-content-reference{index="0"}

---

### Question 2: What problem are you solving?

**Answer:**

The problem is inefficient manual information retrieval from learning documents.

Without the system:

```text
Question
   ↓
Open PDFs
   ↓
Search manually
   ↓
Find relevant section
   ↓
Read answer
```

With the system:

```text
Question
   ↓
Retrieve relevant document content
   ↓
LLM generates grounded answer
```

The goal is to make information inside the learning material easier to access.

---

### Question 3: What technologies are used?

**Answer:**

The core stack is:

| Technology | Role |
|---|---|
| Python | Application language |
| Boto3 | AWS SDK |
| AWS Lambda | Serverless backend |
| API Gateway | Documented HTTP entry point |
| Amazon Bedrock Knowledge Bases | Managed RAG |
| Amazon S3 | Document source storage |
| Amazon Titan | Documented embedding layer |
| OpenSearch Serverless | Documented vector-store layer |
| Claude Haiku 4.5 | Configured generation target |
| IAM | AWS service permissions |

An important distinction is that Python, Boto3 and the Bedrock `RetrieveAndGenerate` call are directly visible in application code, while several infrastructure components are documented/intended rather than verified as currently deployed resources. :chatgpt-content-reference{index="1"}

---

### Question 4: Is this a microservices application?

**Answer:**

No.

The actual application contains one main Python Lambda handler.

```text
Request
   ↓
Lambda
   ↓
Bedrock
   ↓
Response
```

So I describe it as a **single-function serverless application**, not a microservices architecture. :chatgpt-content-reference{index="2"}

---

### Question 5: Is this a complete eLearning/LMS platform?

**Answer:**

No.

“eLearning” describes the use case.

The current application doesn't implement features such as:

```text
User registration
Course catalog
Enrollment
Progress tracking
Quizzes
Grading
Learning dashboard
```

It is specifically a **document-based learning Q&A backend**. :chatgpt-content-reference{index="3"}

---

# Section 2 — RAG

### Question 6: What is RAG?

**Answer:**

RAG means **Retrieval-Augmented Generation**.

It combines:

```text
Retrieval
   ↓
Find relevant information

Augmentation
   ↓
Provide that information as context

Generation
   ↓
LLM generates an answer
```

Instead of relying only on the LLM's existing knowledge, relevant external knowledge is retrieved first.

---

### Question 7: Why did you use RAG instead of directly asking Claude?

**Answer:**

Because the application is supposed to answer questions using the learning documents.

Without retrieval:

```text
Question
   ↓
LLM
   ↓
Answer
```

With RAG:

```text
Question
   ↓
Retrieve relevant learning material
   ↓
Question + Context
   ↓
LLM
   ↓
Answer
```

This gives the model access to relevant project-specific information at query time.

However, RAG does **not guarantee correctness or eliminate hallucinations**. :chatgpt-content-reference{index="4"}

---

### Question 8: What is chunking?

**Answer:**

Chunking means dividing large documents into smaller text sections.

For example:

```text
Large PDF
   ↓
Chunk 1
Chunk 2
Chunk 3
Chunk 4
...
```

Retrieval can then find focused pieces of information instead of returning an entire large document.

Chunk size involves a trade-off:

```text
Too Large
→ unnecessary information

Too Small
→ context may be lost
```

The exact deployed chunk size and overlap aren't verified in this repository, so I wouldn't invent numbers in an interview. :chatgpt-content-reference{index="5"}

---

### Question 9: What are embeddings?

**Answer:**

Embeddings convert text into numerical vector representations.

Conceptually:

```text
"Amazon EC2 virtual server"
          ↓
      Embedding
          ↓
[0.13, -0.27, 0.81, ...]
```

These representations allow semantically related pieces of text to be compared even when they don't contain exactly the same keywords.

---

### Question 10: What is vector search?

**Answer:**

Vector search retrieves information based on similarity between vector representations.

For example:

```text
Question:
"How do I create a virtual server?"

             ↓

Vector similarity

             ↓

Relevant chunk:
"Getting started with Amazon EC2..."
```

The wording can differ while the meaning remains related.

In this project's documented architecture, OpenSearch Serverless provides the vector-store role. :chatgpt-content-reference{index="6"}

---

### Question 11: What is the difference between keyword search and semantic search?

**Answer:**

Keyword search mainly looks for matching terms.

```text
Query:
"virtual machine"

Document:
"virtual machine"
       ↑
matching words
```

Semantic search focuses more on meaning.

```text
Query:
"How do I create a virtual server?"

Document:
"Launching an Amazon EC2 instance"
```

The exact words differ, but their meanings can be related.

Vector embeddings enable this type of semantic comparison.

I also wouldn't claim semantic search is always superior. Depending on the data and requirements, keyword or hybrid retrieval can be useful.

---

### Question 12: Is embedding the same as model training?

**Answer:**

No.

```text
Embedding
→ represents information numerically

Training
→ changes model parameters/weights
```

This project does **not** train or fine-tune Claude.

It uses retrieval to provide relevant information to a pre-existing model.

The analysis found no model-training or fine-tuning pipeline in this project. :chatgpt-content-reference{index="7"}

---

# Section 3 — Amazon Bedrock

### Question 13: What is the role of Amazon Bedrock Knowledge Bases?

**Answer:**

Bedrock Knowledge Bases provides the project's **managed RAG layer**.

Instead of Lambda manually implementing every step:

```text
Create query embedding
      ↓
Query vector store
      ↓
Retrieve documents
      ↓
Build context
      ↓
Invoke model
```

the application makes a managed Bedrock call:

```text
Lambda
   ↓
RetrieveAndGenerate
   ↓
Bedrock Knowledge Base
```

This simplifies the application code. :chatgpt-content-reference{index="8"}

---

### Question 14: What is `RetrieveAndGenerate`?

**Answer:**

`RetrieveAndGenerate` is the Bedrock operation used by this application to combine retrieval and generation.

The Lambda supplies information including:

```text
User question
Knowledge Base ID
Generation model configuration
```

Then Bedrock manages the retrieval-and-generation workflow.

Your Lambda calls:

```python
retrieve_and_generate(...)
```

rather than separately implementing retrieval and model invocation. :chatgpt-content-reference{index="9"}

---

### Question 15: Does Lambda directly call Claude?

**Answer:**

Not as a separate model API call in this implementation.

The flow is:

```text
Lambda
   ↓
RetrieveAndGenerate
   ↓
Bedrock Knowledge Base workflow
   ↓
Configured generation model
```

The configured generation target is a Claude Haiku 4.5 inference profile. :chatgpt-content-reference{index="10"}

---

### Question 16: Does Lambda directly call Titan or OpenSearch?

**Answer:**

No.

This is an important interview distinction.

Don't explain the runtime as:

```text
Lambda
 ↓
Titan
 ↓
OpenSearch
 ↓
Claude
```

The application code does not do that.

Instead:

```text
Lambda
      ↓
RetrieveAndGenerate
      ↓
Bedrock-managed RAG workflow
```

Titan and OpenSearch belong to the documented Knowledge Base architecture rather than being individually invoked by the Lambda source. :chatgpt-content-reference{index="11"}

---

### Question 17: Why use Bedrock Knowledge Bases instead of custom RAG?

**Answer:**

The main reason is **managed orchestration and simplicity**.

It lets me keep Lambda small while delegating much of the retrieval workflow to AWS.

The trade-off is:

```text
Managed RAG
    ↓
Less application code
Simpler integration
Managed AWS integration

BUT

Less low-level control
```

If future requirements required highly customized retrieval, ranking or orchestration, I would evaluate whether more custom RAG logic was justified.

The managed-versus-custom trade-off is one of the project's key design decisions. :chatgpt-content-reference{index="12"}

---

# Section 4 — Lambda and Boto3

### Question 18: What does your Lambda function do?

**Answer:**

The Lambda is deliberately thin.

```text
Receive event
   ↓
Read event["prompt"]
   ↓
Call retrieve_and_generate()
   ↓
Receive Bedrock response
   ↓
Extract output.text
   ↓
Return answer
```

It acts mainly as the integration layer between the request and Bedrock. :chatgpt-content-reference{index="13"}

---

### Question 19: Why is the Boto3 client created outside the Lambda handler?

**Answer:**

The Bedrock client is created at module scope.

Conceptually:

```python
client = boto3.client(...)

def lambda_handler(event, context):
    ...
```

This allows the initialized SDK client potentially to be reused when AWS reuses a warm Lambda execution environment instead of recreating it for every invocation.

However:

> Reusing the SDK client is **not conversation memory**.

The project still doesn't maintain conversation state. :chatgpt-content-reference{index="14"}

---

### Question 20: What happens if `prompt` is missing?

**Answer:**

Current code directly accesses:

```python
event["prompt"]
```

If the key isn't present, Python can raise a `KeyError`.

There is currently no proper validation layer handling this condition.

A better version would validate:

```text
Does prompt exist?
      ↓
Is it a string?
      ↓
Is it non-empty?
      ↓
Is its size acceptable?
      ↓
Process request
```

Codex reproduced the missing-prompt failure during its local diagnostics. :chatgpt-content-reference{index="15"}

---

# Section 5 — API Gateway

### Question 21: What is API Gateway's role?

**Answer:**

API Gateway is documented as the external HTTP entry point.

Conceptually:

```text
Client
   ↓
POST /query
   ↓
API Gateway
   ↓
Lambda
```

It exposes the Lambda functionality through an API rather than requiring a client to invoke Lambda directly.

The documented route is:

```text
POST /query
```

with a `prod` stage. :chatgpt-content-reference{index="16"}

---

### Question 22: What API problem did you identify?

**Answer:**

There is an inconsistency between the documented API request and the Lambda contract.

Lambda expects:

```json
{
  "prompt": "What is EC2?"
}
```

at the top level.

But the API Gateway documentation uses:

```text
$input.params('prompt')
```

while other examples send `prompt` through a JSON request body.

So the components don't clearly agree on one contract. :chatgpt-content-reference{index="17"}

For V2, I would define one explicit JSON request schema and test it end-to-end.

---

# Section 6 — State and Citations

### Question 23: Does your project support conversation memory?

**Answer:**

No.

The current application is essentially stateless:

```text
Question 1 → Answer 1

Question 2 → Answer 2
```

It doesn't store conversation history in a database or reuse session information for multi-turn continuity.

Also:

```text
Boto3 client reuse
      ≠
Conversation memory
```

:chatgpt-content-reference{index="18"}

---

### Question 24: Does the application return citations?

**Answer:**

Not currently.

The Lambda extracts only:

```python
response["output"]["text"]
```

Therefore citation information returned by the Bedrock workflow isn't exposed to the client.

For an educational application, citations would be a useful V2 feature because learners could verify which learning material supports the answer. :chatgpt-content-reference{index="19"}

---

# Section 7 — Security

### Question 25: How does Lambda authenticate to AWS services?

**Answer:**

The source doesn't contain hardcoded AWS access keys.

The intended AWS pattern is:

```text
Lambda
   ↓
IAM Execution Role
   ↓
Temporary AWS credentials
   ↓
Boto3
   ↓
Bedrock
```

So Lambda's IAM execution role should grant the permissions required for its AWS operations.

The project documentation currently recommends broad Bedrock access, so a production version should tighten this toward least privilege. :chatgpt-content-reference{index="20"}

---

### Question 26: What security problems would you fix before production?

**Answer:**

I would prioritize:

```text
Authentication / authorization
        ↓
Least-privilege IAM
        ↓
Input validation
        ↓
Safe logging
        ↓
API abuse controls
        ↓
Document/source trust
        ↓
Prompt-injection considerations
```

The current handler doesn't implement user authentication or input validation, and it prints the complete prompt, which could expose sensitive input through logs.

The repository also doesn't establish implemented guardrails or prompt-injection controls. :chatgpt-content-reference{index="21"}

---

# Section 8 — Scenario Questions

### Question 27: Users say the answers are poor. How would you investigate?

**Answer:**

I would **not immediately blame Claude**.

I'd troubleshoot the RAG pipeline layer by layer:

```text
1. Source Document
      ↓
Is the correct answer actually present?

2. Ingestion
      ↓
Was the document successfully processed?

3. Retrieval
      ↓
Was relevant information retrieved?

4. Context
      ↓
Was useful context supplied?

5. Generation
      ↓
Did the model answer consistently with that context?
```

This project has a particularly important first step because some of its PDFs contain incomplete FAQ content. :chatgpt-content-reference{index="22"}

A technically perfect vector search cannot retrieve an answer that isn't present in the source material.

---

### Question 28: A new PDF is uploaded to S3, but the chatbot doesn't know its information. What would you check?

**Answer:**

First, I wouldn't assume:

```text
Upload to S3
     =
Immediately searchable
```

I'd check the Knowledge Base ingestion/synchronization process.

Conceptually:

```text
PDF uploaded
    ↓
Correct S3 data source?
    ↓
Knowledge Base sync?
    ↓
Ingestion successful?
    ↓
Content processed?
    ↓
Indexed?
    ↓
Retrievable?
```

The current repository uses a manual ingestion/sync process and has no automated refresh workflow. :chatgpt-content-reference{index="23"}

---

### Question 29: Why wouldn't you move this application to Kubernetes for production?

**Answer:**

Because production readiness doesn't automatically mean Kubernetes.

My current backend is essentially:

```text
Request
   ↓
Small Lambda
   ↓
Managed Bedrock service
   ↓
Response
```

There isn't currently a requirement that clearly justifies the additional operational complexity of Kubernetes.

I would first improve:

```text
Data quality
API contract
Validation
Security
Testing
Deployment
Observability
```

If future requirements made Lambda unsuitable, then I would evaluate alternatives such as container-based compute.

Codex's V2 analysis similarly concludes that additional containers/business services aren't currently necessary. :chatgpt-content-reference{index="24"}

---

### Question 30: If you rebuilt this project for production, what would you change?

**Answer:**

I would **keep the basic serverless architecture** because it fits the current use case.

Then I'd improve it in stages:

```text
Current Project
      ↓
1. Repair/validate source corpus
      ↓
2. Standardize API contract
      ↓
3. Add validation + controlled errors
      ↓
4. Authentication + least-privilege IAM
      ↓
5. Return citations
      ↓
6. Externalize configuration
      ↓
7. Build RAG evaluation dataset
      ↓
8. Infrastructure as Code
      ↓
9. Controlled CI/CD
      ↓
10. Monitoring and observability
```

Only after measuring requirements would I consider:

```text
Conversation history
Caching
Reranking
Hybrid retrieval
Streaming
Additional services
```

The production roadmap from the repository analysis follows this same principle: fix the fundamental data, contract, security, evaluation and deployment issues before adding unnecessary complexity. :chatgpt-content-reference{index="25"}

---

# Rapid-Fire Questions

After understanding the 30 answers, you should also be able to answer these in **one or two sentences**:

```text
What is RAG?
What is chunking?
What is chunk overlap?
What is an embedding?
What is a vector?
What is semantic search?
What is vector similarity?
What is a vector store?
Why S3?
Why Lambda?
Why API Gateway?
Why Boto3?
Why Bedrock Knowledge Bases?
What is RetrieveAndGenerate?
What does Claude do?
What does Titan do?
What does OpenSearch do?
Does Lambda call OpenSearch directly?
Does Lambda call Titan directly?
Does your project use agents?
Does your project train an LLM?
Does your project fine-tune Claude?
Does it have conversation memory?
Does it return citations?
Where are AWS credentials stored?
What is an IAM execution role?
What is least privilege?
What happens if prompt is missing?
Why is corpus quality important?
Why doesn't RAG eliminate hallucinations?
```

---

# The Most Important 10 to Master First

Don't try to memorize all 30 at once.

Start with:

```text
Q1  — Explain your project.
Q4  — Explain the architecture.
Q6  — What is RAG?
Q13 — What does Bedrock Knowledge Bases do?
Q14 — What is RetrieveAndGenerate?
Q18 — What exactly does Lambda do?
Q22 — What API problem did you identify?
Q27 — How would you troubleshoot poor answers?
Q29 — Why not Kubernetes/ECS?
Q30 — How would you make it production-ready?
```

If you can answer those **from understanding**, most of the smaller questions become much easier.

---

# Interview Mental Map

When an interviewer asks something unexpected, don't panic and search your memory for a memorized sentence.

Locate the question in your architecture:

```text
                     PROJECT
                        │
       ┌────────────────┼────────────────┐
       │                │                │
   INGESTION          QUERY          PRODUCTION
       │                │                │
      S3           API Gateway        Security
       ↓                ↓             Testing
   Chunking           Lambda          Deployment
       ↓                ↓             Monitoring
  Embeddings          Boto3
       ↓                ↓
 Vector Store      Bedrock KB
                        ↓
                 RetrieveAndGenerate
                        ↓
                     Claude
```

Then explain that component in terms of:

> **What is it? → Why is it there? → What does it do in my project? → What limitation/trade-off does it have?**

That technique is much more useful than memorizing 30 perfect answers.

## After `20`

Your final project-learning file is:

### `21-Mock-Interview-Preparation.md`

That should **not be another notes file with 30 answers**. It should become your actual interview practice system:

```text
Round 1 → HR-style project explanation
Round 2 → Basic technical questions
Round 3 → Deep RAG/AWS questions
Round 4 → Architecture scenario questions
Round 5 → Production/troubleshooting questions
Round 6 → Full mock interview
        ↓
Your Answer
        ↓
My Feedback
        ↓
Corrected Answer
        ↓
Retry
```

That's where we test whether you can actually **speak and defend this project without looking at these files**.