# Serverless eLearning App — Project Explanation, Aim & Interview Q&A

---

## 1. Project Overview

This project is a **Serverless eLearning Question-Answering Application** built on AWS using a **RAG (Retrieval-Augmented Generation)** architecture. It allows users to ask natural-language questions about AWS services and receive accurate, document-grounded answers powered by Generative AI.

The knowledge base is built from real AWS documentation PDFs (EC2, EBS, ECS, S3, Lambda FAQs, and Solutions Architect guides), making it a domain-specific AI assistant rather than a generic chatbot.

---

## 2. Aim of the Project

- Build a **fully serverless, scalable** AI-powered Q&A system with zero server management.
- Demonstrate a production-ready **RAG pipeline** using AWS-native managed services.
- Ground AI responses in **trusted, proprietary documents** to eliminate hallucinations.
- Show how to integrate **Amazon Bedrock**, **Knowledge Bases**, **Lambda**, and **API Gateway** end-to-end.
- Serve as a practical learning platform for AWS exam preparation by enabling conversational Q&A over study materials.

---

## 3. Architecture & Request Flow

```
User (HTTP POST)
     |
     v
API Gateway  (elearning-api — REST, Regional, /query POST)
     |
     v
AWS Lambda  (elearning-lambda — Python 3.12, 30s timeout)
     |
     v
Amazon Bedrock — RetrieveAndGenerate API
     |
     +---> Amazon OpenSearch Serverless  (Vector Store — semantic search)
     |            |
     |            v
     |     Amazon Titan Embeddings V2  (converts query to vector)
     |
     +---> Amazon S3  (elearning-knowledgebase-docs — source PDFs)
     |
     v
Anthropic Claude Haiku 4.5  (LLM inference — generates final answer)
     |
     v
Lambda returns { statusCode: 200, body: "answer..." }
     |
     v
API Gateway returns response to User
```

### Component Roles

| Component | Role |
|---|---|
| Amazon S3 | Stores the 7 source PDF documents |
| Amazon Titan Embeddings V2 | Converts PDF text chunks into vector embeddings |
| Amazon OpenSearch Serverless | Stores and searches vectors (semantic similarity search) |
| Amazon Bedrock Knowledge Base | Orchestrates retrieval — chunks, embeds, indexes, and retrieves docs |
| Amazon Bedrock RetrieveAndGenerate API | Combines retrieval context + user prompt → sends to LLM |
| Anthropic Claude Haiku 4.5 | Foundation Model that generates the final natural-language answer |
| AWS Lambda (Python 3.12) | Backend logic — calls Bedrock API, formats and returns response |
| Amazon API Gateway | HTTP entry point — routes POST /query to Lambda via mapping template |

---

## 4. Source Documents (Knowledge Base)

Seven AWS PDF documents were ingested into the knowledge base:

1. Amazon EBS FAQs
2. Amazon EC2 FAQs
3. Amazon Elastic Container Service FAQs
4. Amazon Simple Storage Service FAQs
5. AWS Certified Solutions Architect Associate Exam Guide
6. AWS Lambda FAQs
7. AWS Architect Ramp-Up Guide

---

## 5. Key Code — Lambda Function

```python
import json
import boto3

# Create Bedrock Agent Runtime client
client_bedrock_knowledgebase = boto3.client('bedrock-agent-runtime', region_name='us-east-1')

def lambda_handler(event, context):
    user_prompt = event['prompt']

    # Call RetrieveAndGenerate API
    client_knowledgebase = client_bedrock_knowledgebase.retrieve_and_generate(
        input={'text': user_prompt},
        retrieveAndGenerateConfiguration={
            'type': 'KNOWLEDGE_BASE',
            'knowledgeBaseConfiguration': {
                'knowledgeBaseId': 'BM8XRUDITH',
                'modelArn': 'arn:aws:bedrock:us-east-1:637423369471:inference-profile/us.anthropic.claude-haiku-4-5-20251001-v1:0'
            }
        }
    )

    response_kbase_final = client_knowledgebase['output']['text']
    return {
        'statusCode': 200,
        'body': response_kbase_final
    }
```

---

## 6. Interview Questions & Answers

---

### Section A — Project & Architecture

**Q1. What is this project and what problem does it solve?**

This project is a serverless eLearning Q&A assistant. It solves the problem of searching through large volumes of AWS documentation manually. A user can ask a plain-English question like "Which EBS volume should I use for high IOPS?" and get an accurate, sourced answer in seconds. It removes hallucination risk by grounding answers in real documents rather than relying solely on the LLM's training data.

---

**Q2. What is RAG (Retrieval-Augmented Generation) and why is it used here?**

RAG is a pattern that combines two steps before generating a response:
1. **Retrieve** — perform a semantic search over a document store to find the most relevant text chunks for the user's query.
2. **Generate** — pass those retrieved chunks as context to an LLM, which generates a grounded, accurate answer.

It is used here because the LLM (Claude) has general knowledge but not deep, up-to-date knowledge of specific AWS FAQ documents. RAG lets us inject that domain knowledge at query time, improving accuracy and reducing hallucinations.

---

**Q3. Why is a serverless architecture chosen for this project?**

- **No infrastructure management** — AWS manages scaling, patching, and availability automatically.
- **Cost efficiency** — Lambda charges only for execution time; there are no idle server costs.
- **Scalability** — API Gateway and Lambda scale automatically with demand.
- **Fast to build** — Managed services (Bedrock, OpenSearch Serverless) remove operational overhead.

---

**Q4. Walk me through the full request flow from user to response.**

1. User sends an HTTP POST to API Gateway with `{"prompt": "What is Amazon EBS?"}`.
2. API Gateway uses a mapping template to extract the `prompt` field and passes it as the Lambda event.
3. Lambda receives `event['prompt']` and calls the Bedrock `retrieve_and_generate` API.
4. Bedrock converts the user query into a vector using Titan Embeddings V2.
5. It searches Amazon OpenSearch Serverless for the most semantically similar chunks from the indexed PDFs.
6. The retrieved chunks are combined with the user prompt and sent to Claude Haiku 4.5.
7. Claude generates a natural-language answer grounded in those chunks.
8. Lambda returns `{"statusCode": 200, "body": "<answer>"}` back through API Gateway to the user.

---

**Q5. What are the advantages of using Amazon Bedrock over calling OpenAI directly?**

- **AWS-native integration** — no need to manage API keys for external services; uses IAM roles.
- **Data privacy** — your data does not leave the AWS environment; no data is used to train foundation models.
- **Multiple model choice** — Bedrock offers models from Anthropic, Amazon, Meta, Mistral, and others via a single API.
- **Knowledge Base integration** — Bedrock natively handles chunking, embedding, indexing, and retrieval, reducing code you need to write.
- **Compliance** — easier to meet enterprise security and compliance requirements within AWS.

---

### Section B — Amazon Bedrock & Knowledge Base

**Q6. What is Amazon Bedrock?**

Amazon Bedrock is a fully managed service that provides access to high-performing foundation models (FMs) from AWS and third-party providers (Anthropic, Meta, Mistral, etc.) via a single API. It also provides features like Knowledge Bases, Agents, Guardrails, and Model Evaluation — all without managing any ML infrastructure.

---

**Q7. What is a Bedrock Knowledge Base and what does it do internally?**

A Bedrock Knowledge Base automates the full RAG data pipeline:
1. **Ingestion** — reads documents from a data source (here, S3 PDFs).
2. **Chunking** — splits documents into smaller text segments.
3. **Embedding** — converts each chunk into a vector using the selected embeddings model (Titan Embeddings V2).
4. **Indexing** — stores vectors in a vector database (Amazon OpenSearch Serverless).
5. **Retrieval** — at query time, converts the user query to a vector and finds the nearest chunks via semantic similarity search.

---

**Q8. What is the RetrieveAndGenerate API and how does it differ from the Retrieve API?**

- **Retrieve API** — only performs the semantic search step and returns the raw text chunks. The developer is responsible for passing those chunks to an LLM separately.
- **RetrieveAndGenerate API** — combines both retrieval and generation in one API call. It retrieves relevant chunks and automatically passes them as context to the specified foundation model, returning the final generated answer. This is what the Lambda function uses to keep the code simple.

---

**Q9. What is Amazon Titan Embeddings V2 and why is it needed?**

Titan Embeddings V2 is Amazon's text embedding model. It converts text (document chunks or user queries) into high-dimensional numeric vectors (1024 dimensions by default). These vectors capture semantic meaning, so texts that are conceptually similar will have vectors that are mathematically close to each other. This enables semantic search — finding relevant documents even when the user's exact words differ from the document text.

---

**Q10. Why is Amazon OpenSearch Serverless used as the vector store?**

OpenSearch Serverless is used because:
- It supports **k-NN (k-Nearest Neighbor) vector search** natively, which is required for semantic similarity lookups.
- It is **serverless** — no cluster management or capacity planning needed.
- Bedrock Knowledge Base **auto-provisions and manages** it, so no manual setup is required.
- It scales automatically with the volume of vectors and queries.

---

### Section C — AWS Lambda

**Q11. What does the Lambda function do in this project?**

The Lambda function is the backend orchestrator. It:
1. Receives the user's `prompt` from the API Gateway event.
2. Creates a `boto3` client for `bedrock-agent-runtime`.
3. Calls the `retrieve_and_generate` API with the prompt and Knowledge Base configuration.
4. Extracts the generated text from the API response.
5. Returns a JSON response with `statusCode: 200` and the answer in the `body`.

---

**Q12. Why was the Lambda timeout increased to 30 seconds?**

The default Lambda timeout is 3 seconds. The Bedrock `retrieve_and_generate` call involves multiple steps — embedding the query, performing vector search, and running LLM inference — which can take 5–15 seconds depending on document size and model load. Increasing the timeout to 30 seconds prevents premature timeout errors for these longer operations.

---

**Q13. Why does the Lambda execution role need the AmazonBedrockFullAccess policy?**

Lambda runs with an IAM execution role. By default, this role has no permissions to call Bedrock APIs. The `AmazonBedrockFullAccess` policy grants the role permission to call `bedrock-agent-runtime:RetrieveAndGenerate` and related Bedrock APIs. Without this, Lambda throws an `AccessDeniedException`.

---

**Q14. What is boto3 and which client is used here?**

`boto3` is the AWS SDK for Python. It allows Python code to interact with AWS services via API calls. In this project, the `bedrock-agent-runtime` client is used, which provides access to runtime APIs for Bedrock Agents and Knowledge Bases, specifically the `retrieve_and_generate` method.

---

### Section D — API Gateway

**Q15. What is the role of API Gateway in this project?**

API Gateway acts as the HTTP front door. It:
- Exposes a public REST endpoint (`POST /query`).
- Receives the JSON request body from the client.
- Uses a **mapping template** to extract the `prompt` field and forward it to Lambda as an event.
- Returns the Lambda response back to the client.

---

**Q16. What is a mapping template in API Gateway and why is it needed?**

A mapping template is a Velocity Template Language (VTL) script that transforms the incoming request before passing it to the integration backend (Lambda). In this project, the template:

```json
{
    "prompt": "$input.params('prompt')"
}
```

extracts the `prompt` field from the request and maps it into the Lambda event object. Without it, Lambda would receive the raw API Gateway proxy event structure rather than just `{"prompt": "..."}`, causing a `KeyError: 'prompt'` in the Lambda code.

---

**Q17. What does "deploying to a stage" mean in API Gateway?**

A stage is a named snapshot of an API deployment (e.g., `prod`, `dev`, `v1`). When you deploy to a stage, API Gateway generates a unique Invoke URL for that stage. Changes to resources or methods are not live until a new deployment is made to a stage. In this project, the stage is named `prod`.

---

### Section E — Data, Embeddings & Vector Search

**Q18. What is a vector embedding?**

A vector embedding is a numerical representation of text (or other data) as a fixed-length array of floating-point numbers. Semantically similar text produces vectors that are close together in vector space (measured by cosine similarity or Euclidean distance). For example, "EBS volume for storage" and "block storage on EC2" would produce similar vectors even though the words differ.

---

**Q19. What is chunking and why is it done before embedding?**

Chunking splits large documents into smaller, overlapping text segments. It is done because:
- LLMs and embedding models have a maximum input token limit.
- Smaller chunks allow more precise retrieval — instead of returning an entire 50-page document, the system returns only the 2–3 most relevant paragraphs.
- Better chunk granularity improves answer quality since the context passed to the LLM is tightly relevant.

---

**Q20. What is semantic search and how does it differ from keyword search?**

- **Keyword search** matches exact words or phrases. If the user types "block storage" but the document says "persistent disk volumes," it may not match.
- **Semantic search** compares vector representations of meaning. It finds conceptually relevant content even when the exact words differ. This is essential for a Q&A system where users phrase questions differently from how documentation is written.

---

### Section F — Security & Best Practices

**Q21. What IAM permissions are required for this project?**

- **Lambda Execution Role** — needs `AmazonBedrockFullAccess` to call `bedrock-agent-runtime` APIs.
- **Bedrock Knowledge Base Service Role** — auto-created by AWS; allows Bedrock to read from S3 and write to OpenSearch.
- **S3 Bucket** — kept private (block all public access); access is granted only to Bedrock's service role via IAM, not via public S3 URLs.

---

**Q22. How would you secure the API Gateway endpoint in a production environment?**

- Add an **API key** or use **AWS Cognito Authorizer** to authenticate requests.
- Enable **WAF (Web Application Firewall)** on the API Gateway to block malicious traffic.
- Enable **request throttling** (rate limits) to prevent abuse.
- Use **HTTPS only** (API Gateway enforces this by default).
- Restrict CORS to specific allowed origins rather than `*`.

---

**Q23. Why is S3 public access blocked in this project?**

The S3 bucket stores internal knowledge base documents. They do not need to be publicly accessible — Bedrock accesses them via an IAM service role with the necessary S3 read permissions. Blocking public access follows the AWS security best practice of least-privilege access and prevents accidental data exposure.

---

### Section G — Troubleshooting & Debugging

**Q24. What would cause the response "Sorry, I am unable to assist you with this request"?**

This typically means the Knowledge Base returned no relevant context. Common causes:
- The data source sync has not been run or has failed — the PDFs are in S3 but not yet indexed in OpenSearch.
- The query is on a topic not covered by any of the indexed documents.
- Fix: Go to Bedrock → Knowledge Bases → Data Source → click Sync and wait for status "Ready", then re-test.

---

**Q25. How would you debug a Lambda timeout error?**

1. Check CloudWatch Logs for the Lambda function to see where execution is stopping.
2. Verify the Lambda timeout is set to 30 seconds (not the default 3 seconds).
3. Check if the Bedrock Knowledge Base ID is correct and the model ARN is valid.
4. Test the Knowledge Base directly in the Bedrock console to isolate whether the issue is in Bedrock or Lambda.

---

**Q26. What is the AccessDeniedException error and how do you fix it?**

`AccessDeniedException` means the Lambda execution role does not have permission to call the Bedrock API. Fix: Go to IAM → find the Lambda execution role → Add permissions → Attach `AmazonBedrockFullAccess` policy.

---

### Section H — Advanced & Conceptual

**Q27. What are the limitations of this current architecture?**

- **No conversation memory** — each API call is stateless; the system has no history of previous messages.
- **Single data source** — only S3 PDFs are indexed; real-time web data is not included.
- **No authentication** — the API endpoint is publicly accessible without credentials.
- **No streaming** — the response is returned only after full generation, which may feel slow.
- **Cost** — OpenSearch Serverless has a minimum OCU (OpenSearch Compute Unit) cost even when idle.

---

**Q28. How would you add conversation history (multi-turn chat) to this project?**

Use the `sessionId` parameter in the `retrieve_and_generate` API call. Bedrock supports multi-turn sessions — if you pass the same `sessionId` across calls, Bedrock maintains the conversation context. On the application side, generate a UUID for each user session and pass it with every request.

---

**Q29. How would you improve the accuracy of retrieval?**

- **Tune chunking strategy** — use smaller chunks (e.g., 256 tokens) with overlap for better precision.
- **Metadata filtering** — tag documents with metadata (e.g., service name) and filter retrieval by metadata.
- **Hybrid search** — combine vector search with keyword (BM25) search for better coverage.
- **Re-ranking** — use a cross-encoder model to re-rank retrieved chunks before passing to the LLM.
- **Query expansion** — rewrite or expand the user query before retrieval to improve recall.

---

**Q30. How would you scale this project to handle thousands of users?**

- **Lambda** scales automatically — AWS manages concurrent executions with no code changes.
- **API Gateway** scales automatically with traffic.
- **OpenSearch Serverless** scales its OCUs automatically based on indexing and query load.
- **Bedrock** has service quotas (requests per minute) — request quota increases via AWS Support if needed.
- Add **API Gateway caching** for frequently asked questions to reduce Bedrock calls and cost.
- Use **CloudFront** in front of API Gateway for global low-latency access and DDoS protection.

---

## 7. Key Configuration Reference

| Parameter | Value |
|---|---|
| AWS Region | us-east-1 |
| S3 Bucket | elearning-knowledgebase-docs |
| Knowledge Base ID | BM8XRUDITH |
| Lambda Function | elearning-lambda |
| Lambda Runtime | Python 3.12 |
| Lambda Timeout | 30 seconds |
| Embeddings Model | Amazon Titan Text Embeddings V2 |
| Inference Model | Anthropic Claude Haiku 4.5 |
| Vector Store | Amazon OpenSearch Serverless |
| API Gateway | elearning-api (REST, Regional) |
| API Stage | prod |

---

## 8. Technologies Used

- **AWS Lambda** — Serverless compute
- **Amazon API Gateway** — REST API endpoint
- **Amazon Bedrock** — Managed FM platform (RetrieveAndGenerate API)
- **Amazon Bedrock Knowledge Base** — RAG pipeline orchestration
- **Anthropic Claude Haiku 4.5** — LLM for answer generation
- **Amazon Titan Embeddings V2** — Text-to-vector embedding model
- **Amazon OpenSearch Serverless** — Vector database for semantic search
- **Amazon S3** — Document storage
- **Python 3.12 / boto3** — Lambda implementation language and AWS SDK
- **IAM** — Access control and permissions

---

*This document was generated based on the project's architecture, build steps, source code, and implementation notes.*
