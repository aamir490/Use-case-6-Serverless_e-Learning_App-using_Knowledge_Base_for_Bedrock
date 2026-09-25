# `18-Production-V2-and-Design-Decisions.md`

This file answers a very important interview question:

> **“Your current project is a proof of concept. If you had to make it production-ready, what would you change, and why?”**

The goal is **not to add as many AWS services as possible**. Codex specifically recommended keeping the useful core—Lambda, Bedrock Knowledge Bases, S3, and the text Q&A use case—while improving the API contract, security, citations, configuration, testing, deployment, observability, and document lifecycle. :chatgpt-content-reference{index="0"}

---

## Question 1: What would Production V2 look like?

### Current V1

Your current architecture is approximately:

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

The documented ingestion side is:

```text
PDFs
 ↓
S3
 ↓
Bedrock Knowledge Base
 ↓
Embeddings
 ↓
OpenSearch Serverless
```

This core architecture is actually reasonable for the small application.

So V2 doesn't need:

```text
❌ Kubernetes just to look "production"
❌ ECS without a workload reason
❌ 10 microservices
❌ Kafka
❌ Agents
❌ A custom vector database simply for complexity
```

Codex explicitly concluded that additional containers/business services aren't currently necessary. :chatgpt-content-reference{index="1"}

Instead:

> **Keep the architecture simple and strengthen the weak parts.**

---

# Question 2: What would you KEEP from V1?

I'd keep four major design decisions from the existing project.

### 1. AWS Lambda

Your backend logic is small:

```text
Receive request
      ↓
Validate request
      ↓
Call Bedrock
      ↓
Process response
      ↓
Return result
```

There's no clear need for a continuously running container service based on the current requirements.

### 2. Bedrock Knowledge Bases

The application doesn't need to manually implement:

```text
query embeddings
vector querying
context assembly
generation orchestration
```

Bedrock Knowledge Bases can continue providing the managed RAG layer.

### 3. Amazon S3

S3 remains a natural source-document store for the PDF corpus.

### 4. Text Q&A scope

Don't turn V2 into a giant LMS immediately.

Keep:

> **Learner asks questions about approved learning material and receives grounded answers.**

Codex's production V2 recommendation specifically says to keep Lambda thin, Bedrock Knowledge Bases, S3 and the text-Q&A use case. :chatgpt-content-reference{index="2"}

---

# Question 3: What should change first?

A common mistake would be starting with:

```text
Add Redis
Add DynamoDB
Add containers
Add agents
Add another model
```

But those aren't the biggest current problems.

Codex's priority order starts with things such as:

```text
Corpus quality
      +
API contract
      +
Validation
      +
Security
      +
RAG evaluation
```

before adding unnecessary architecture. :chatgpt-content-reference{index="3"}

That's an important engineering principle:

> **Fix correctness and reliability before adding complexity.**

---

# Question 4: How would you improve the document corpus?

This should be one of the first V2 changes.

Codex inspected the seven PDFs and found that some FAQ captures contain questions with missing/incomplete answers. :chatgpt-content-reference{index="4"}

Current problem:

```text
Poor / incomplete PDF
        ↓
Poor knowledge
        ↓
Chunking
        ↓
Embedding
        ↓
Retrieval
        ↓
Weak context
        ↓
Potentially weak answer
```

No architecture change can magically recover information that isn't in the corpus.

### V2

Before ingestion:

```text
Document
   ↓
Validate source
   ↓
Is content complete?
   ↓
Is text extractable?
   ↓
Is information current?
   ↓
Is source approved?
   ↓
Ingest
```

I would also establish document metadata/versioning conceptually:

```text
Document
├── Source
├── Service/category
├── Version/date
├── Approval status
└── Last reviewed
```

The exact metadata implementation isn't present in V1; this is a V2 design proposal.

---

# Question 5: How would you fix the API contract?

Current problem:

The Lambda expects:

```python
event["prompt"]
```

but the documentation mixes a JSON-body request with an API Gateway mapping based on:

```text
$input.params('prompt')
```

That means the components don't have one clearly established request contract. :chatgpt-content-reference{index="5"}

### V2

Define one contract.

For example:

```text
POST /query
Content-Type: application/json
```

Request:

```json
{
  "prompt": "How can I get started with Amazon EC2?"
}
```

Then ensure:

```text
Client
   ↓
API Gateway
   ↓
Lambda
   ↓
Same understood structure
```

No ambiguity.

---

# Question 6: How would you add input validation?

Current code directly performs:

```python
event["prompt"]
```

There is no validation for missing, empty, wrong-type, or oversized input. :chatgpt-content-reference{index="6"}

V2 should conceptually do:

```text
Incoming Request
       ↓
Does prompt exist?
       ↓
Is it a string?
       ↓
Is it empty?
       ↓
Is it within allowed limits?
       ↓
Valid
       ↓
Call Bedrock
```

If invalid:

```text
Invalid Request
       ↓
Controlled error response
```

instead of an uncontrolled exception.

This gives you a broader principle:

> **Never assume external input is valid.**

---

# Question 7: How would you improve citations?

Current:

```text
Bedrock Response
│
├── output.text → ✓ Returned
├── citations   → ✗ Discarded
└── session     → ✗ Not reused
```

:chatgpt-content-reference{index="7"}

For an eLearning application, citations are especially useful.

### V2

Conceptually return:

```json
{
  "answer": "Amazon EC2 provides...",
  "citations": [
    {
      "source": "EC2 learning document"
    }
  ]
}
```

Then:

```text
Learner
   ↓
Reads answer
   ↓
Sees supporting source
   ↓
Can verify/study original material
```

Codex explicitly recommends exposing citations in V2. :chatgpt-content-reference{index="8"}

---

# Question 8: Would you add conversation memory?

This should be a **requirement-based decision**, not an automatic one.

Current application:

```text
Question
   ↓
Answer

Question
   ↓
Answer
```

No persistent conversation history is implemented. :chatgpt-content-reference{index="9"}

If V2 requirements say learners should ask:

```text
Q1: "What is EC2?"

Q2: "What are its advantages?"

Q3: "Compare it with Lambda."
```

then conversational continuity becomes valuable.

We could then preserve appropriate Bedrock session information and, if durable history is required, introduce a persistent conversation store.

Conceptually:

```text
User
 ↓
API
 ↓
Lambda
 ├────────────→ Conversation Store
 │
 ↓
Bedrock
```

But this is **optional V2**, not a core requirement for making the current single-question Q&A reliable.

Codex similarly categorizes sessions/history as optional rather than mandatory core architecture. :chatgpt-content-reference{index="10"}

---

# Question 9: How would you improve security?

Current security gaps include:

```text
No implemented user authentication
No verified API authorizer
No input validation
Broad Bedrock access recommended in setup
Full prompt printed to logs
No implemented guardrail/prompt-injection handling
```

:chatgpt-content-reference{index="11"}

### V2 security layers

Conceptually:

```text
User
 ↓
Authentication
 ↓
Authorization
 ↓
API Gateway
 ↓
Validation
 ↓
Lambda
 │
 │ Least-privilege IAM role
 ↓
Bedrock
```

I'd also review:

```text
Sensitive logging
Rate/throttling controls
Abuse protection
Data access
Document trust
Prompt-injection risks
Encryption requirements
Auditability
```

Most importantly, replace broad permissions where possible with **least-privilege permissions appropriate to the required operations**.

---

# Question 10: How would you improve configuration management?

Current source hardcodes important values such as the region, Knowledge Base ID, and generation target. :chatgpt-content-reference{index="12"}

V2 should separate:

```text
APPLICATION CODE

from

ENVIRONMENT CONFIGURATION
```

Conceptually:

```text
Lambda Code
   ↓
Configuration
   ├── KB ID
   ├── Model configuration
   └── Environment settings
```

This makes:

```text
DEV
TEST
PROD
```

easier to manage without changing application logic for every environment.

And remember:

> Configuration management does not mean putting permanent AWS access keys into Lambda environment variables.

Service access should continue using IAM roles.

---

# Question 11: How would you improve deployment?

Current:

```text
Manual AWS Console
       ↓
Manual configuration
       ↓
Manual testing
```

The repository has no IaC or CI/CD deployment pipeline. :chatgpt-content-reference{index="13"}

### Production V2

Conceptually:

```text
Git Repository
      ↓
CI
 ├── Code checks
 ├── Unit tests
 └── Security checks
      ↓
Build / Package
      ↓
Infrastructure as Code
      ↓
Controlled AWS Deployment
      ↓
Integration Tests
      ↓
RAG Evaluation
```

Possible IaC technologies could include CloudFormation, CDK or Terraform, but the important decision is not the brand.

The goal is:

> **Make infrastructure repeatable, reviewable and version-controlled.**

---

# Question 12: How would you handle Knowledge Base updates?

This is a GenAI-specific production decision.

Remember:

```text
Application deployment
        ≠
Knowledge deployment
```

V2 should manage both separately.

### Code lifecycle

```text
Code change
   ↓
Test
   ↓
Deploy Lambda
```

### Knowledge lifecycle

```text
New/updated document
       ↓
Validate document
       ↓
Upload approved version
       ↓
Knowledge Base sync
       ↓
RAG evaluation
       ↓
Approve
```

Why evaluate after updating knowledge?

Because:

```text
New document
      ↓
Changes retrieval
      ↓
Changes context
      ↓
Can change answers
```

So you can break a RAG application's behavior **without changing one line of Python**.

That's a very important Generative AI engineering concept.

---

# Question 13: How would you evaluate RAG before production?

You chose to skip the dedicated `15-Testing-and-RAG-Evaluation.md`, so we only need the production-level concept here.

Create representative questions such as:

```text
"What is EC2?"

"How can I get started with EC2?"

"What is S3?"

"When should I use Lambda?"

"What does the document say about EBS?"
```

For each question, evaluate at least conceptually:

```text
Question
   ↓
Did retrieval find useful evidence?
   ↓
Was the retrieved evidence relevant?
   ↓
Was the generated answer supported by it?
   ↓
Were useful citations returned?
   ↓
Did the system avoid unsupported claims?
```

Current repository has no automated RAG evaluation suite. :chatgpt-content-reference{index="14"}

So V2 should add one.

---

# Question 14: Would you change the RAG architecture itself?

Not immediately.

Your current Lambda doesn't explicitly control things such as:

```text
retrieval result count
metadata filters
search strategy
reranking
quality thresholds
custom generation prompt
```

:chatgpt-content-reference{index="15"}

But don't blindly add them.

The process should be:

```text
Create evaluation baseline
        ↓
Measure retrieval problems
        ↓
Identify actual weakness
        ↓
Tune appropriate parameter
        ↓
Re-evaluate
```

For example, **if** evaluation shows irrelevant documents are being retrieved, metadata filtering may be worth investigating.

If ranking is poor, reranking may be worth evaluating.

If retrieval is already good, adding complexity may accomplish little.

That's a better design philosophy than:

> “Production RAG must have a reranker.”

---

# Question 15: Would you add caching?

Potentially—but only if measurements justify it.

Caching could help with repeated requests, but it introduces questions:

```text
What exactly do we cache?
How long?
What if documents change?
What if users have different permissions?
Can sensitive responses be shared?
How do we invalidate stale answers?
```

Therefore:

```text
Measure
   ↓
Identify latency/cost problem
   ↓
Decide whether caching helps
```

not:

```text
RAG project
   ↓
Automatically add Redis
```

Codex treats caching as optional V2 functionality. :chatgpt-content-reference{index="16"}

---

# Question 16: Would you use ECS or Kubernetes in V2?

Not based on the current requirements alone.

Current business logic is:

```text
Request
 ↓
Lambda
 ↓
Bedrock
 ↓
Response
```

Adding:

```text
ECS
EKS
Kubernetes
```

would introduce operational complexity without a demonstrated need.

Containers might become justified if future requirements involve workloads poorly suited to the current Lambda model.

But:

> **Choose architecture based on requirements, not resume keywords.**

Codex specifically says additional containers/business services aren't currently necessary. :chatgpt-content-reference{index="17"}

---

# Question 17: Would you add AI agents?

Again, not automatically.

Current requirement:

```text
Question
      ↓
Retrieve learning information
      ↓
Generate answer
```

RAG handles that.

Agents become relevant when requirements involve things like deciding among tools/actions or executing multi-step workflows.

Your current application has no such implemented requirement.

Codex explicitly found:

```text
No agents
No action groups
No tools
No planning
No agent state
```

:chatgpt-content-reference{index="18"}

So don't turn a straightforward RAG application into Agentic AI merely because agents are popular.

---

# Question 18: What would the Production V2 architecture look like?

A reasonable conceptual design based on Codex's recommendations is:

```text
                    LEARNER
                       │
                       ▼
               Authentication
                       │
                       ▼
                 API Gateway
                       │
                 Validation /
                  Controls
                       │
                       ▼
                  AWS Lambda
                       │
           ┌───────────┴────────────┐
           │                        │
           ▼                        ▼
     Configuration             Optional State
                              (if required)
           │
           ▼
       Boto3 / IAM
           │
           ▼
 Amazon Bedrock Knowledge Base
           │
           │ RetrieveAndGenerate
           ▼
   Retrieval + Generation
           │
           ▼
 Answer + Citation Information
           │
           ▼
         Lambda
           │
           ▼
 Structured API Response
           │
           ▼
         LEARNER
```

And separately:

```text
              KNOWLEDGE PIPELINE

Approved Documents
        ↓
Content Validation
        ↓
Amazon S3
        ↓
Bedrock Knowledge Base
        ↓
Chunk / Embed / Index
        ↓
Knowledge Base Sync
        ↓
RAG Evaluation
        ↓
Approved for use
```

Deployment:

```text
                 ENGINEERING

Git
 ↓
Automated Checks / Tests
 ↓
Infrastructure as Code
 ↓
Controlled Deployment
 ↓
Integration Verification
 ↓
Monitoring
```

That's a much more mature system without unnecessarily replacing the working architectural core.

---

# Question 19: What are the most important design decisions?

Instead of memorizing services, understand the **trade-offs**.

### Decision 1 — Managed RAG vs custom RAG

Current choice:

```text
Bedrock Knowledge Bases
```

**Benefit:** less custom retrieval/orchestration code.

**Trade-off:** less direct control than implementing every retrieval component yourself.

Codex identified exactly this design trade-off. :chatgpt-content-reference{index="19"}

### Decision 2 — Lambda vs continuously running server

Current choice:

```text
Lambda
```

Fits the small request-response backend.

Trade-off: synchronous generation latency, Lambda limits and downstream service quotas still matter.

### Decision 3 — Stateless vs conversational

Current:

```text
Stateless
```

Simple for independent questions.

Trade-off:

```text
No follow-up continuity
```

### Decision 4 — Fixed generation target

Current:

```text
Claude Haiku 4.5 inference profile
```

Simple/predictable configuration.

Trade-off:

```text
No implemented model routing/fallback
```

### Decision 5 — Managed vector-store architecture

Documented choice:

```text
OpenSearch Serverless
```

But the repository doesn't contain evidence of comparative evaluation against alternatives. :chatgpt-content-reference{index="20"}

So don't claim:

> “We benchmarked every vector database and OpenSearch was best.”

There is no evidence for that.

---

# Question 20: How would you explain Production V2 in an interview?

If the interviewer asks:

> **“What would you change if you were taking this project to production?”**

You could answer:

> “I wouldn't redesign the entire architecture because the core serverless pattern fits the current workload. I would keep Lambda, S3 and Bedrock Knowledge Bases, but strengthen the surrounding engineering.
>
> My first priority would be source-document quality because poor corpus quality directly affects retrieval. Then I'd standardize the API contract, add input validation and controlled error handling, implement proper authentication and least-privilege IAM, and stop unnecessary sensitive prompt logging.
>
> On the RAG side, I'd expose Bedrock citations and create an evaluation dataset so I could measure retrieval and answer quality before tuning things like retrieval parameters or adding reranking.
>
> I'd externalize environment-specific configuration and define the AWS infrastructure using Infrastructure as Code. Then I'd add automated testing and controlled deployment instead of relying on manual console setup.
>
> Finally, I'd add observability and manage the document-ingestion lifecycle separately from application deployment. Features like persistent conversation history, caching, or more advanced retrieval would be added only if the product requirements and evaluation results justified them.”

That answer is much stronger than:

> “I'd add Kubernetes, Redis and agents.”

because every proposed change corresponds to an actual limitation or requirement identified in your project. :chatgpt-content-reference{index="21"}

---

# V1 → V2 Summary

```text
CURRENT V1                       PRODUCTION V2

Manual deployment          →     IaC + controlled deployment

Hardcoded config           →     Externalized configuration

Weak API contract          →     Explicit request/response contract

No validation              →     Request validation

Broad documented IAM       →     Least privilege

No verified authentication →     Proper access control

Prompt logging             →     Safe logging policy

Weak corpus content        →     Validated/versioned corpus

Manual KB updates          →     Controlled knowledge lifecycle

No RAG evaluation          →     Evaluation dataset + quality gates

Answer only                →     Answer + citations

No session reuse           →     Add only if conversation required

No conversation history    →     Persistent store only if required

No IaC                     →     Version-controlled infrastructure

No automated tests         →     Automated testing

No observability config    →     Monitoring / alarms / tracing as needed
```

This follows the project's recommended production direction rather than inventing a completely different system. :chatgpt-content-reference{index="22"}

# Five interview questions you must understand

Before moving to project storytelling, make sure you can answer:

1. **What would you keep from your current architecture when moving to production, and why?**
2. **What are the first three things you would improve?**
3. **Why would you not immediately replace Lambda with ECS/EKS or add agents?**
4. **How would you improve the RAG quality and document lifecycle?**
5. **How would you make deployment repeatable and production-oriented?**

---

## Most important lesson from `18`

Production architecture does **not** mean:

```text
More AWS services = Better architecture
```

A better way to think is:

```text
Understand requirement
        ↓
Identify current weakness
        ↓
Measure where possible
        ↓
Choose the simplest suitable improvement
        ↓
Validate it
```

Now the natural next step is **`19-Complete-Project-Storytelling.md`**.

That's where we stop learning isolated pieces and combine **01–18 into one interview story**: **problem → solution → architecture → flow → RAG → your implementation → AWS design decisions → limitations → Production V2**.