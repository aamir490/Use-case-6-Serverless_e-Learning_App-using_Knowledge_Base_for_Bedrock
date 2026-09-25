| # | File | Main topic/question | What you will learn | Why it matters in this project | Why interviewer may ask |
|---|---|---|---|---|---|
| 01 | `01-Project-Overview.md` | What exactly is this project? | Problem, users, scope, features, limitations and maturity | Prevents you from incorrectly presenting it as a complete LMS | Usually the first project question is “Tell me about your project” |
| 02 | `02-Current-Architecture.md` | How is the project architected? | Lambda, Bedrock Knowledge Base, API Gateway, S3, embeddings and vector store relationships | You need to distinguish implemented code from documented AWS architecture | Architecture walkthroughs are common in AWS/GenAI interviews |
| 03 | `03-Application-Flow.md` | What happens when a learner asks a question? | Complete question → Lambda → Bedrock → retrieval/generation → answer flow | This is the core execution path | Interviewers often ask you to trace one request end-to-end |
| 04 | `04-Technology-Stack.md` | Why is each technology here? | Python, Boto3, Lambda, API Gateway, Bedrock, S3, Titan and OpenSearch roles | Helps you explain technologies instead of simply naming them | “Why did you use X?” is a common follow-up |
| 05 | `05-Lambda-Code-and-Boto3.md` | How does the actual code work? | `lambda_handler`, event handling, Boto3 client creation, SDK request and response extraction | There is only one application source file, so you should understand it very well | An interviewer can easily drill into this small amount of code |
| 06 | `06-API-Gateway-Request-Contract.md` | How does API Gateway send the question to Lambda? | REST request, JSON body, query parameters, VTL, proxy vs custom integration | Codex found a real mismatch between the documented JSON request and VTL mapping | Excellent troubleshooting/design interview topic |
| 07 | `07-RAG-Fundamentals.md` | What is RAG and why is this actually RAG? | Retrieval, augmentation, generation, grounding and hallucination limitations | The project genuinely uses a retrieval-and-generation API | You must be able to explain RAG without memorizing a definition |
| 08 | `08-Bedrock-Knowledge-Bases-and-RetrieveAndGenerate.md` | What does Bedrock do for us? | Knowledge Bases, `RetrieveAndGenerate`, model configuration and what AWS manages | Your Python application delegates most RAG work to AWS | Core project-specific GenAI knowledge |
| 09 | `09-Document-Ingestion-and-Corpus-Quality.md` | How do PDFs become usable knowledge? | S3 documents, ingestion, synchronization, document quality and freshness | Several supplied PDFs contain incomplete FAQ content, which can directly hurt answers | Shows you understand that RAG quality starts with data quality |
| 10 | `10-Embeddings-Chunking-and-Vector-Search.md` | How does semantic retrieval work? | Chunking, embeddings, vectors, similarity search, Titan and OpenSearch concepts | These form the documented retrieval layer | Very common RAG interview area |
| 11 | `11-Citations-Sessions-and-State.md` | What happens to citations and conversation state? | Bedrock citations, session IDs, stateless Lambda requests and persistence | Current handler discards citations and session IDs | Tests whether you understand what your application does versus what Bedrock can provide |
| 12 | `12-Security-and-IAM.md` | How should this architecture be secured? | IAM roles, least privilege, API authentication, input validation, prompt logging and AI security | Current instructions use broad Bedrock access and no application authentication is implemented | AWS interviews frequently test IAM and security boundaries |
| 13 | `13-Deployment-and-Configuration.md` | How is this project deployed? | Manual AWS deployment, runtime, hardcoded configuration, environment separation and IaC concepts | Deployment is currently manual and cloud state is unverified | Interviewer may ask exactly how you deployed the project |
| 14 | `14-Errors-and-Troubleshooting.md` | What can fail and how would I debug it? | `KeyError`, API mapping errors, IAM errors, invalid KB/model, timeouts, ingestion and poor retrieval | Current handler has no explicit exception handling | Troubleshooting is particularly important for AWS roles |
| 15 | `15-Testing-and-RAG-Evaluation.md` | How do we know the application actually works well? | Unit/integration testing, retrieval evaluation, groundedness, citations, regression datasets and answer quality | No automated tests or RAG evaluation currently exist | Helps answer “How did you evaluate your RAG system?” correctly |
| 16 | `16-Cost-Scalability-and-Observability.md` | What happens in production? | Lambda concurrency, Bedrock quotas, OpenSearch cost, latency, logs, metrics, alarms and cost monitoring | “Serverless” does not mean every component has zero idle cost | Common production-system discussion |
| 17 | `17-Current-Limitations.md` | What is wrong or incomplete today? | Corpus problems, API mismatch, validation, security, citations, testing, deployment and documentation gaps | You need to know your project's weaknesses as well as its strengths | Strong interviewers deliberately ask about limitations |
| 18 | `18-Production-V2-and-Design-Decisions.md` | How would I improve this project? | What to keep/change/add, trade-offs, managed RAG vs custom RAG, Lambda choice and future architecture | Lets you explain a realistic evolution rather than pretending V2 already exists | “How would you make this production-ready?” is a likely follow-up |
| 19 | `19-Complete-Project-Storytelling.md` | How do I explain the whole project? | 30-second, 2-minute and deeper technical project walkthroughs | Converts your technical understanding into interview communication | Directly prepares your project introduction |
| 20 | `20-Interview-Questions-and-Answers.md` | What could an interviewer ask? | Project-specific AWS, Lambda, API Gateway, Bedrock, RAG, security and troubleshooting questions | Replaces the inaccurate claims already present in old interview notes | Prepares you for technical follow-ups |
| 21 | `21-Mock-Interview-Preparation.md` | Can I explain it without notes? | Architecture walkthrough, scenario questions, troubleshooting and follow-ups | Final test of whether you actually understand the project | Simulates the real interview |

---

E:\codex-projetc\eLearning_26June2025\
│
├── lambda_function.py
├── Architecture.png
├── Architecture_Overview.txt
├── steps.txt
├── interview.md
├── test.txt
├── S3Docs\
│
└── learning\
    ├── 01-Project-Overview.md
    ├── 02-Current-Architecture.md
    ├── 03-Application-Flow.md
    ├── 04-Technology-Stack.md
    ├── 05-Lambda-Code-and-Boto3.md
    ├── 06-API-Gateway-Request-Contract.md
    ├── 07-RAG-Fundamentals.md
    ├── 08-Bedrock-Knowledge-Bases-and-RetrieveAndGenerate.md
    ├── 09-Document-Ingestion-and-Corpus-Quality.md
    ├── 10-Embeddings-Chunking-and-Vector-Search.md
    ├── 11-Citations-Sessions-and-State.md
    ├── 12-Security-and-IAM.md
    ├── 13-Deployment-and-Configuration.md
    ├── 14-Errors-and-Troubleshooting.md
    ├── 15-Testing-and-RAG-Evaluation.md
    ├── 16-Cost-Scalability-and-Observability.md
    ├── 17-Current-Limitations.md
    ├── 18-Production-V2-and-Design-Decisions.md
    ├── 19-Complete-Project-Storytelling.md
    ├── 20-Interview-Questions-and-Answers.md
    └── 21-Mock-Interview-Preparation.md