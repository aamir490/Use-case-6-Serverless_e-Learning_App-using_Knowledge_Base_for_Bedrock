<div align="center">

# 🎓 Serverless eLearning RAG App using Amazon Bedrock

### Serverless Document Q&A with Amazon Bedrock Knowledge Bases, AWS Lambda, API Gateway, S3, Titan Embeddings & OpenSearch Serverless

[![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![Amazon Bedrock](https://img.shields.io/badge/Amazon%20Bedrock-Generative%20AI-8A2BE2?style=for-the-badge)](https://aws.amazon.com/bedrock/)
[![AWS Lambda](https://img.shields.io/badge/AWS%20Lambda-Serverless-FF9900?style=for-the-badge&logo=awslambda&logoColor=white)](https://aws.amazon.com/lambda/)
[![Amazon S3](https://img.shields.io/badge/Amazon%20S3-Document%20Storage-569A31?style=for-the-badge&logo=amazons3&logoColor=white)](https://aws.amazon.com/s3/)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Boto3](https://img.shields.io/badge/Boto3-AWS%20SDK-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)
[![RAG](https://img.shields.io/badge/RAG-Retrieval%20Augmented%20Generation-6A5ACD?style=for-the-badge)](#architecture)
[![GitHub](https://img.shields.io/badge/GitHub-aamir490-181717?style=for-the-badge&logo=github)](https://github.com/aamir490)

**Built by Aamir Imran**

</div>

---

## 📌 Project Overview

This project is a **serverless eLearning Question-Answering application** built on AWS using a **Retrieval-Augmented Generation (RAG)** architecture.

The goal is to allow learners to ask natural-language questions about AWS learning documents instead of manually searching through multiple PDFs.

For example:

```text
User:
"Which EBS volume should I use for high IOPS?"

                    ↓

            RAG Retrieval

                    ↓

       Relevant AWS Documentation

                    ↓

             Claude Generation

                    ↓

          Document-Grounded Answer
```

The application uses a lightweight **Python AWS Lambda** backend that calls **Amazon Bedrock Knowledge Bases** through the Boto3 `RetrieveAndGenerate` API.

> **Project scope:** This repository demonstrates a serverless document-Q&A/RAG backend. It is not intended to represent a complete Learning Management System (LMS).

---

## 🎯 Problem Statement

AWS learners often work with multiple documentation PDFs, FAQs, certification guides, and learning resources.

Finding a specific answer manually can involve:

```text
Question
   ↓
Open multiple PDFs
   ↓
Search for keywords
   ↓
Read multiple sections
   ↓
Find relevant information
```

This project demonstrates a different approach:

```text
Question
   ↓
Retrieve relevant document content
   ↓
Provide retrieved context to an LLM
   ↓
Generate an answer
```

This is the core idea behind **Retrieval-Augmented Generation (RAG)**.

---

# 🏗️ Architecture

<p align="center">
  <img src="./ELEARNING_26JUNE2025/images/new_Architecture.png" alt="Serverless eLearning RAG Architecture" width="100%">
</p>

The architecture can be understood as **two separate flows**:

1. **Document Ingestion Flow**
2. **User Query Flow**

---

## 📥 1. Document Ingestion Flow

```text
AWS Learning PDFs
        │
        ▼
    Amazon S3
        │
        ▼
Amazon Bedrock Knowledge Base
        │
        ▼
 Document Chunking
        │
        ▼
 Amazon Titan Embeddings
        │
        ▼
Amazon OpenSearch Serverless
        │
        ▼
 Searchable Vector Knowledge Base
```

The AWS learning PDFs are uploaded to Amazon S3.

The documented Bedrock Knowledge Base architecture then handles the RAG ingestion workflow:

```text
Documents
    ↓
Chunking
    ↓
Embeddings
    ↓
Vector Indexing
```

This prepares the documents for semantic retrieval when a learner asks a question.

---

## 🔎 2. User Query Flow

```text
Learner
   │
   │ HTTP POST
   ▼
Amazon API Gateway
   │
   ▼
AWS Lambda
   │
   │ Boto3
   ▼
Amazon Bedrock
RetrieveAndGenerate
   │
   ▼
Bedrock Knowledge Base
   │
   ├──────────────► Semantic Retrieval
   │
   ▼
Relevant Context
   │
   ▼
Claude Haiku 4.5
   │
   ▼
Generated Answer
   │
   ▼
AWS Lambda
   │
   ▼
API Gateway
   │
   ▼
Learner
```

The important implementation detail is:

> **Lambda does not manually call S3 → Titan → OpenSearch → Claude one by one.**

The Lambda makes a `RetrieveAndGenerate` request to Amazon Bedrock, while the managed Knowledge Base workflow handles retrieval and generation.

---

# 🧠 What is RAG?

**RAG** stands for:

> **Retrieval-Augmented Generation**

It combines three ideas:

```text
RETRIEVAL
Find relevant information
        ↓
AUGMENTATION
Add that information as context
        ↓
GENERATION
Use an LLM to generate the answer
```

In this project:

```text
User Question
      ↓
Bedrock Knowledge Base
      ↓
Relevant AWS Document Chunks
      ↓
Question + Retrieved Context
      ↓
Claude
      ↓
Generated Answer
```

RAG helps ground generated responses in external documents.

It can reduce unsupported answers, but it does **not guarantee that hallucinations are completely eliminated**.

---

# 🧩 Technology Stack

| Technology / Service | Role |
|---|---|
| **Python** | Lambda application language |
| **Boto3** | AWS SDK for Python |
| **AWS Lambda** | Serverless backend |
| **Amazon API Gateway** | Documented REST API entry point |
| **Amazon Bedrock** | Managed Generative AI platform |
| **Bedrock Knowledge Bases** | Managed RAG workflow |
| **Amazon S3** | Source document storage |
| **Amazon Titan Embeddings** | Document/query embedding layer |
| **Amazon OpenSearch Serverless** | Vector-store layer |
| **Claude Haiku 4.5** | Configured generation model |
| **AWS IAM** | Service-to-service permissions |
| **Amazon CloudWatch** | Logging/troubleshooting |

---

# 📚 Knowledge Base

The repository contains AWS learning documents inside:

```text
S3Docs/
```

The source material includes AWS documentation covering areas such as:

- Amazon EC2
- Amazon EBS
- Amazon ECS
- Amazon S3
- AWS Lambda
- AWS Certified Solutions Architect material
- AWS Architect Ramp-Up material

These PDFs provide the knowledge source for the RAG workflow.

---

# ⚙️ Lambda Backend

The main application code is located in:

```text
lambda_function.py
```

The Lambda has a deliberately small responsibility:

```text
Receive Prompt
      ↓
Call Bedrock
      ↓
RetrieveAndGenerate
      ↓
Extract Generated Text
      ↓
Return Response
```

Core implementation:

```python
import boto3

client_bedrock_knowledgebase = boto3.client(
    "bedrock-agent-runtime",
    region_name="us-east-1"
)

def lambda_handler(event, context):

    user_prompt = event["prompt"]

    response = client_bedrock_knowledgebase.retrieve_and_generate(
        input={
            "text": user_prompt
        },
        retrieveAndGenerateConfiguration={
            "type": "KNOWLEDGE_BASE",
            "knowledgeBaseConfiguration": {
                "knowledgeBaseId": "BM8XRUDITH",
                "modelArn": "arn:aws:bedrock:us-east-1:637423369471:inference-profile/us.anthropic.claude-haiku-4-5-20251001-v1:0"
            }
        }
    )

    final_answer = response["output"]["text"]

    return {
        "statusCode": 200,
        "body": final_answer
    }
```

The Lambda acts as a **thin integration layer**.

It does not manually implement:

```text
Query Embedding
      ↓
Vector Search
      ↓
Document Ranking
      ↓
Context Assembly
      ↓
Direct LLM Invocation
```

Those responsibilities are delegated to the managed Bedrock Knowledge Base workflow.

---

# 🔁 Amazon Bedrock RetrieveAndGenerate

The core Bedrock operation used by the project is:

```python
retrieve_and_generate()
```

A custom RAG application might require code for:

```text
User Question
      ↓
Create Query Embedding
      ↓
Query Vector Database
      ↓
Retrieve Relevant Chunks
      ↓
Build Context
      ↓
Construct Prompt
      ↓
Invoke LLM
      ↓
Generate Answer
```

This project instead uses:

```text
Lambda
   ↓
Boto3
   ↓
RetrieveAndGenerate
   ↓
Bedrock-managed RAG workflow
```

This is one of the main design decisions of the project: **keep the application layer small and delegate RAG orchestration to a managed AWS service.**

---

# 🧮 Embeddings

Embeddings represent text as numerical vectors.

Conceptually:

```text
"Amazon EC2 provides virtual servers"

                 ↓

             Embedding

                 ↓

[0.13, -0.27, 0.81, 0.34, ...]
```

Semantically related text can have related representations in embedding space.

For example:

```text
Question:
"How do I create a virtual server?"

Document:
"Getting started with an Amazon EC2 instance"
```

The exact words are different, but the meaning is related.

The repository documentation describes Amazon Titan as the embedding model used by the Knowledge Base.

---

# 🔍 Vector Search

Amazon OpenSearch Serverless is documented as the vector-store layer.

During ingestion:

```text
Document
   ↓
Chunk
   ↓
Embedding
   ↓
Vector Store
```

During retrieval:

```text
User Question
      ↓
Semantic Representation
      ↓
Vector Similarity Search
      ↓
Relevant Document Chunks
```

This enables retrieval based on semantic similarity rather than relying only on exact keyword matching.

---

# 🤖 Generation Model

The current Lambda source configures a Bedrock inference profile for:

```text
Anthropic Claude Haiku 4.5
```

Configured inference profile:

```text
us.anthropic.claude-haiku-4-5-20251001-v1:0
```

The model generates the final natural-language response using the context retrieved through the Bedrock Knowledge Base workflow.

---

# 🌐 API Gateway

The documented architecture uses Amazon API Gateway as the HTTP entry point.

```text
Client
   ↓
POST /query
   ↓
API Gateway
   ↓
Lambda
```

Example request:

```json
{
  "prompt": "Which EBS volume should I use for high IOPS?"
}
```

The Lambda expects a top-level `prompt` field:

```python
user_prompt = event["prompt"]
```

> **Important:** The repository's API Gateway instructions contain different request-mapping examples. A production version should standardize one API contract and test it end-to-end.

---

# 🧪 Example Lambda Test

### Request

```json
{
  "prompt": "What is Amazon EBS?"
}
```

### Response Structure

```json
{
  "statusCode": 200,
  "body": "Amazon EBS is..."
}
```

---

# 🚀 Deployment Workflow

The repository currently documents a manual AWS deployment process.

```text
1. Create S3 Bucket
        ↓
2. Upload AWS PDFs
        ↓
3. Configure Bedrock Model Access
        ↓
4. Create Bedrock Knowledge Base
        ↓
5. Configure Embeddings
        ↓
6. Configure Vector Store
        ↓
7. Sync Knowledge Base
        ↓
8. Test Knowledge Base
        ↓
9. Create Lambda
        ↓
10. Deploy Python Code
        ↓
11. Configure IAM Permissions
        ↓
12. Create API Gateway
        ↓
13. Configure POST /query
        ↓
14. Connect API Gateway → Lambda
        ↓
15. Deploy API Stage
        ↓
16. Test End-to-End
```

See:

```text
steps.txt
```

for the detailed manual build instructions.

---

# 🔐 Security Architecture

AWS IAM provides service-to-service authorization.

```text
API Gateway
     ↓
Lambda
     │
     │ IAM Execution Role
     ▼
Amazon Bedrock


Bedrock Knowledge Base
     │
     │ Knowledge Base Service Role
     ▼
S3 / Vector Store
```

The source code does **not** contain embedded AWS access keys.

For a production deployment, permissions should follow the principle of:

> **Least Privilege**

rather than relying on broad AWS-managed permissions.

Additional production security could include:

- API authentication
- authorization
- request validation
- rate limiting
- safe prompt logging
- source-document trust controls
- prompt-injection considerations
- monitoring and alerting

---

# 📂 Repository Structure

```text
.
├── Architecture.png
├── Architecture_Overview.txt
│
├── lambda_function.py
│
├── steps.txt
├── test.txt
├── interview.md
│
├── S3Docs/
│   ├── Amazon EBS FAQs...
│   ├── Amazon EC2 FAQs...
│   ├── Amazon ECS FAQs...
│   ├── Amazon S3...
│   ├── AWS Lambda FAQs...
│   ├── AWS Certification Guide...
│   └── AWS Architect Ramp-Up Guide...
│
└── Generative AI on AWS - Amazon Bedrock, RAG & LangChain.pdf
```

---

# ⚠️ Current Limitations

The current repository is best treated as an **educational / portfolio RAG implementation** rather than a fully production-hardened platform.

Current limitations include:

- No implemented persistent conversation history
- No application database
- Citations are not returned to the client
- Bedrock session information is not reused
- Minimal input validation
- No explicit controlled error handling
- Configuration values are hardcoded
- Manual deployment
- No Infrastructure as Code
- No CI/CD pipeline
- No automated RAG evaluation suite
- Production authentication is not established in the repository
- Monitoring configuration is not defined as code

The current Lambda extracts only:

```python
response["output"]["text"]
```

Therefore, citation and session information from the Bedrock response are not exposed to the application client.

---

# 🚀 Production V2 Roadmap

The next version should improve reliability before adding unnecessary architectural complexity.

```text
Current Prototype
       ↓
Improve Source Document Quality
       ↓
Standardize API Contract
       ↓
Input Validation
       ↓
Controlled Error Handling
       ↓
Authentication & Authorization
       ↓
Least-Privilege IAM
       ↓
Expose Citations
       ↓
Externalize Configuration
       ↓
RAG Evaluation
       ↓
Infrastructure as Code
       ↓
CI/CD
       ↓
Observability
```

After the core system is reliable, optional capabilities could include:

```text
Conversation History
Session Management
Metadata Filtering
Hybrid Retrieval
Reranking
Streaming
Caching
```

These features should be introduced when application requirements justify them.

---

# 💡 Key Design Decisions

## Why AWS Lambda?

The backend workload is small and request-driven:

```text
Request
   ↓
Lambda
   ↓
Bedrock
   ↓
Response
```

Lambda provides a simple serverless compute layer without requiring a continuously running application server.

---

## Why Amazon Bedrock Knowledge Bases?

Using Bedrock Knowledge Bases allows the application to delegate much of the RAG workflow to AWS.

```text
Managed RAG
    ↓
Less Custom Backend Code
    ↓
Simpler Application Layer
```

The trade-off is less low-level control compared with building every retrieval component manually.

---

## Why not ECS or Kubernetes?

The current backend consists mainly of one lightweight Lambda integration.

There is no current requirement in the repository that requires container orchestration.

Production readiness should first focus on:

```text
Data Quality
API Contract
Security
Validation
Testing
RAG Evaluation
Deployment
Observability
```

rather than adding infrastructure complexity without a requirement.

---

# 🎤 Interview Explanation

> **"I built a serverless eLearning document Q&A application on AWS using Retrieval-Augmented Generation. The goal was to allow learners to ask questions about AWS learning PDFs instead of manually searching through multiple documents.**
>
> **I divide the architecture into two flows. On the ingestion side, the PDFs are stored in Amazon S3 and connected to an Amazon Bedrock Knowledge Base. The documented Knowledge Base architecture uses embeddings and OpenSearch Serverless as the vector-store layer for semantic retrieval.**
>
> **On the query side, API Gateway is the documented HTTP entry point. A Python Lambda receives the user's prompt and uses Boto3 to call Bedrock's RetrieveAndGenerate API. Bedrock manages retrieval and generation using the Knowledge Base and the configured Claude model. Lambda then extracts the generated answer and returns it.**
>
> **One of my main design decisions was keeping Lambda thin instead of manually implementing embeddings, vector search, context assembly and separate model invocation in Python. Those responsibilities are delegated to Bedrock Knowledge Bases.**
>
> **For a production V2, I would focus on source-document quality, API validation, security, citations, RAG evaluation, reproducible infrastructure and observability before adding additional architectural complexity."**

---

# 🛠️ Skills Demonstrated

`Generative AI` • `RAG` • `Amazon Bedrock` • `Bedrock Knowledge Bases` • `AWS Lambda` • `Amazon API Gateway` • `Amazon S3` • `Amazon OpenSearch Serverless` • `Embeddings` • `Vector Search` • `Python` • `Boto3` • `AWS IAM` • `Serverless Architecture`

---

# 📖 Key Learning Outcomes

Through this project:

- Learned the end-to-end RAG workflow
- Understood ingestion-time vs query-time processing
- Learned document chunking concepts
- Learned embeddings and vector representations
- Understood semantic retrieval
- Worked with Amazon Bedrock Knowledge Bases
- Used the `RetrieveAndGenerate` API
- Integrated Python Lambda with Bedrock using Boto3
- Learned API Gateway → Lambda integration
- Understood IAM execution and service roles
- Identified limitations of a proof-of-concept RAG application
- Designed a path toward a stronger production architecture

---

# 👨‍💻 Author

### Aamir Imran

**AWS Generative AI Engineer | Agentic AI | RAG | MLOps | DevOps**

[![GitHub](https://img.shields.io/badge/GitHub-aamir490-181717?style=flat-square&logo=github)](https://github.com/aamir490)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Aamir%20Imran-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/aamir-imran)

---

<div align="center">

## ⭐ Support the Project

If this project helped you understand **Amazon Bedrock, RAG, Knowledge Bases, Lambda, embeddings, or vector search**, consider giving the repository a ⭐.

### Built with AWS ☁️ + Generative AI 🤖

</div>