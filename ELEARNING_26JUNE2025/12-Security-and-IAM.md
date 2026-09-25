Next in our project learning roadmap is:

# `12-Security-and-IAM.md`

This is an important interview topic because your application connects several AWS services, and the interviewer can easily ask:

> **“How did you secure your application and how does Lambda get permission to access Bedrock?”**

We should study this file deeply around these areas:

```text
User / Client
      ↓
API Gateway
      ↓
Authentication / Authorization
      ↓
Lambda
      │
      │ IAM Execution Role
      ↓
Amazon Bedrock
      ↓
Knowledge Base
      │
      │ Knowledge Base Service Role
      ↓
S3 / Embeddings / Vector Store
```

The key concepts will be **authentication vs authorization, IAM users/roles/policies, Lambda execution role, Bedrock Knowledge Base service role, service-to-service permissions, least privilege, API security, input validation, prompt injection, sensitive logging, encryption, and what security is actually implemented vs only documented**.

This is especially useful for your project because Codex found some real security gaps: no user authentication in the Lambda, no verified API authorizer, no input validation, full prompts are printed to logs, the setup guide recommends broad `AmazonBedrockFullAccess`, and there is no implemented prompt-injection/guardrail handling. :chatgpt-content-reference{index="0"}

After that, we'll continue:

```text
12-Security-and-IAM.md
        ↓
13-Deployment-and-Configuration.md
        ↓
14-Errors-and-Troubleshooting.md
        ↓
15-Testing-and-RAG-Evaluation.md
        ↓
16-Cost-Scalability-and-Observability.md
        ↓
17-Current-Limitations.md
        ↓
18-Production-V2-and-Design-Decisions.md
        ↓
19-Complete-Project-Storytelling.md
        ↓
20-Interview-Questions-and-Answers.md
        ↓
21-Mock-Interview-Preparation.md
```

So the next step is **`12-Security-and-IAM.md`**. We can do it in the same detailed format with **10–15 project-specific questions and answers plus a security architecture diagram**, rather than just generic IAM theory.