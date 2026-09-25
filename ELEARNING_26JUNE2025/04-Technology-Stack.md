# `04-Technology-Stack.md`

## Question 4: What technologies are used in this project, and why is each one used?

Now you already understand:

**01 → What the project is**  
**02 → Architecture**  
**03 → Application flow**

Now we need to understand the **technology stack**.

Don't learn this as just a list of AWS services. For every technology, you should understand:

> **What is it? → Where is it used? → What job does it perform in my project?**

Your Codex analysis identified Python, Boto3, Lambda, Bedrock Knowledge Bases, Claude, S3, documented Titan embeddings, documented OpenSearch Serverless, documented API Gateway/VTL, and IAM as the relevant stack. :chatgpt-content-reference{index="0"}

---

## 1. Python — application language

### What is Python?

Python is the programming language used to write your backend application logic.

Your main application file is:

```text
lambda_function.py
```

Inside it is:

```text
lambda_handler(event, context)
```

### What does Python do here?

Very simply:

```text
Python code
    ↓
Receive Lambda event
    ↓
Read prompt
    ↓
Call AWS through Boto3
    ↓
Process response
    ↓
Return answer
```

So Python is **not the AI model**.

Python is simply the language used to implement the application logic.

The repository's application behavior is concentrated in this one Python file. :chatgpt-content-reference{index="1"}

---

# 2. Boto3 — Python talks to AWS

This distinction is important.

Python by itself doesn't provide the Bedrock API.

Your application uses **Boto3**, the AWS SDK for Python.

Think:

```text
Python Application
       ↓
     Boto3
       ↓
 AWS Service API
       ↓
Amazon Bedrock
```

Your code creates a Boto3 client for:

```text
bedrock-agent-runtime
```

and then calls:

```text
retrieve_and_generate(...)
```

So in this project:

> **Boto3 is the bridge that allows your Python Lambda code to call Amazon Bedrock APIs.**

The fact that the SDK client is called `bedrock-agent-runtime` does **not** mean this project is Agentic AI. Your code doesn't invoke an agent or implement tools/action groups. :chatgpt-content-reference{index="2"}

---

# 3. AWS Lambda — backend compute

Lambda runs your Python function.

Think:

```text
Request
   ↓
Lambda starts/runs handler
   ↓
Python code executes
   ↓
Bedrock called
   ↓
Answer returned
```

Your Lambda is a **thin backend/application layer**.

Its responsibility is mainly:

```text
Receive request
      ↓
Extract prompt
      ↓
Call Bedrock
      ↓
Extract answer
      ↓
Return answer
```

It isn't implementing the complete RAG pipeline itself. :chatgpt-content-reference{index="3"}

---

# 4. Amazon API Gateway — HTTP entry point

API Gateway is the **documented entry point** for HTTP requests.

Suppose a client sends:

```text
POST /query
```

Conceptually:

```text
Client
   ↓
HTTP request
   ↓
API Gateway
   ↓
Lambda
```

API Gateway's purpose here is to expose the Lambda-backed application through an HTTP API.

But remember:

**API Gateway is documented in the setup instructions; its current deployed state was not verified.**

Also, your project has an API contract problem: the documented mapping uses request parameters while examples send the prompt in a JSON body. :chatgpt-content-reference{index="4"}

We'll study that properly in `06-API-Gateway-Request-Contract.md`.

---

# 5. Amazon Bedrock Knowledge Bases — managed RAG

This is the most important GenAI technology in this project.

Your Lambda calls:

```text
retrieve_and_generate(...)
```

with:

```text
Question
+
Knowledge Base ID
+
Model configuration
```

Bedrock then manages the retrieval-and-generation operation.

Conceptually:

```text
Question
   ↓
Bedrock Knowledge Base
   ↓
Retrieve relevant information
   ↓
Provide context
   ↓
Generate answer
```

This is why the project can correctly be described as a **RAG integration**.

Your application isn't simply sending a question directly to an LLM; it invokes a Knowledge Base retrieval-and-generation operation. :chatgpt-content-reference{index="5"}

---

# 6. Claude — generation model

After relevant information is retrieved, an LLM needs to produce the final natural-language answer.

Your source code selects a **Claude Haiku 4.5 inference profile**. :chatgpt-content-reference{index="6"}

Conceptually:

```text
Question
    +
Retrieved information
    ↓
  Claude
    ↓
Generated answer
```

For example:

```text
Question:
"What is Amazon EC2?"

Relevant document context:
"..."

        ↓

Claude

        ↓

Natural-language answer
```

So:

**Bedrock Knowledge Base = manages the RAG operation**

while:

**Claude = generation model used to create the answer**

Don't treat those as the same thing.

---

# 7. Amazon S3 — document storage

Your project contains AWS learning PDFs.

The documented design uploads those PDFs to S3.

```text
AWS PDFs
   ↓
Amazon S3
   ↓
Knowledge Base data source
```

S3 therefore acts as the **source-document storage layer**.

Your Lambda doesn't directly access S3 in the current application code. :chatgpt-content-reference{index="7"}

That's important.

Don't explain the query flow as:

```text
Lambda → S3 → PDF → Bedrock
```

That isn't what your code does.

---

# 8. Amazon Titan embeddings — documented embedding layer

Before document information can be efficiently retrieved semantically, document text can be represented as vectors.

Conceptually:

```text
Text chunk

"Amazon EC2 provides scalable
compute capacity..."

        ↓

Embedding model

        ↓

[0.21, -0.43, 0.82, ...]
```

The project documentation describes **Amazon Titan embeddings** for this role.

So:

> **Titan's documented role is converting document/query meaning into numerical vector representations used for semantic retrieval.**

But your Codex analysis found that the documentation mixes Titan G1 and Titan V2 descriptions.

Therefore don't say:

> “My project definitely uses Titan V2 with configuration X.”

The exact deployed embedding configuration is **unverified**. :chatgpt-content-reference{index="8"}

---

# 9. Amazon OpenSearch Serverless — documented vector store

Once embeddings exist, they need a searchable vector storage layer.

The documented architecture uses:

**Amazon OpenSearch Serverless**

Conceptually:

```text
Document
   ↓
Chunks
   ↓
Embeddings
   ↓
OpenSearch Serverless
   ↓
Searchable vectors
```

During retrieval, the Knowledge Base can use its configured vector store to locate relevant document information.

But again:

> **Your Lambda does not directly query OpenSearch.**

And the repository does not contain the actual collection/index/policy definitions. :chatgpt-content-reference{index="9"}

---

# 10. AWS IAM — permissions

Now imagine:

```text
Lambda
   ↓
Bedrock
```

Can any Lambda function automatically call Bedrock?

No.

AWS needs to know:

> **Is this Lambda allowed to perform this action?**

That's where IAM comes in.

Conceptually:

```text
Lambda
   │
   │ IAM execution role
   ▼
Permission check
   │
   ├── Allowed → call Bedrock
   │
   └── Denied → AccessDenied
```

Your documentation describes IAM roles for Lambda and the Knowledge Base.

But Codex found that the guide recommends:

```text
AmazonBedrockFullAccess
```

which is broad tutorial-level permission rather than a carefully scoped production policy. :chatgpt-content-reference{index="10"}

We'll study least privilege later in `11-Security-and-IAM.md`.

---

# Put the technology stack together

Now your stack should make more sense:

```text
                CLIENT SIDE
                     │
                     ▼
              API Gateway
            HTTP entry point
                     │
                     ▼
                AWS Lambda
              backend compute
                     │
                 Python
           application language
                     │
                  Boto3
                AWS SDK
                     │
                     ▼
          Amazon Bedrock KB
              managed RAG
                     │
              ┌──────┴──────┐
              │             │
          Retrieval      Generation
              │             │
        Vector Store      Claude
              │
      OpenSearch Serverless


KNOWLEDGE PREPARATION

AWS PDFs
   ↓
Amazon S3
   ↓
Knowledge Base
   ↓
Chunking
   ↓
Titan Embeddings
   ↓
OpenSearch Serverless
```

## The simplest way to remember the stack

Don't memorize ten definitions.

Remember the responsibility chain:

**Python** → writes application logic  
**Boto3** → lets Python call AWS  
**Lambda** → runs backend code  
**API Gateway** → documented HTTP entry point  
**S3** → documented source-document storage  
**Bedrock Knowledge Base** → managed RAG  
**Titan** → documented embeddings  
**OpenSearch Serverless** → documented vector storage/search  
**Claude** → generates the answer  
**IAM** → controls AWS permissions

And always maintain the project evidence distinction:

**Directly code-backed:** Python + Boto3 + Bedrock `RetrieveAndGenerate` + configured Claude inference profile.

**Documented/intended surrounding AWS architecture:** Lambda deployment, API Gateway, S3 ingestion, Titan embeddings, OpenSearch Serverless and IAM configuration.

**Unverified:** whether the documented AWS resources are currently deployed and their exact live configuration. :chatgpt-content-reference{index="11"}

## Interview Question

**Interviewer: “What technologies did you use in this project, and what is the responsibility of each?”**

A good first-level answer is:

> “The application logic is written in Python and uses Boto3 to communicate with AWS. AWS Lambda is used as the serverless backend, while API Gateway is the documented HTTP entry point.
>
> For the GenAI layer, the Lambda calls Amazon Bedrock Knowledge Bases using the `RetrieveAndGenerate` API. The documented ingestion architecture stores AWS learning PDFs in S3, uses an embedding model to create vector representations, and uses OpenSearch Serverless as the vector store. Claude is configured as the generation model for producing the final answer.
>
> IAM controls service-to-service permissions. One important design point is that my Lambda remains thin—it doesn't manually implement embedding generation or vector search; those responsibilities are delegated to the managed Bedrock Knowledge Base.”

Don't memorize it yet. First make sure you understand **who does what**.

### Your turn

Without looking at the answer above, try to explain just these five:

**Lambda → Boto3 → Bedrock Knowledge Base → OpenSearch → Claude**

Tell me what responsibility each has in this project.