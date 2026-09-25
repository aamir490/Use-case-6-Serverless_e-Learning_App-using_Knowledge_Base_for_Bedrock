Yes. I understand what you want.

Your current file already has **30 interview questions**, but many answers read like written documentation rather than something you would naturally say in an interview. For example, your current Q1 immediately describes the project and claims it “removes hallucination risk.” :chatgpt-content-reference{index="0"} We should make the answers **spoken, defensible, project-specific, and word-for-word ready**.

I would also correct a few technical claims while enhancing them—for example, the current file describes `AmazonBedrockFullAccess` as required, whereas for a production design we should explain that the Lambda needs the necessary Bedrock permissions and should follow least privilege. :chatgpt-content-reference{index="1"}

# Enhanced Interview Q&A — Word-for-Word Answers

## Q1. What is this project and what problem does it solve?

### Word-to-word interview answer

> “This project is a serverless eLearning question-answering application that I built using AWS and Retrieval-Augmented Generation, or RAG.
>
> The main problem I wanted to solve was manual searching through multiple AWS learning documents. For example, if a learner is preparing for an AWS certification and wants to understand something about EC2, EBS, S3, or Lambda, they may need to search through multiple PDFs and documentation pages.
>
> So instead of manually searching those documents, the application allows the learner to ask a natural-language question.
>
> Behind the scenes, the application uses Amazon Bedrock Knowledge Bases to retrieve relevant information from the AWS learning documents and then uses a Claude model to generate an answer based on that retrieved context.
>
> From an architecture perspective, API Gateway is the documented entry point, AWS Lambda contains the backend integration logic, and the Lambda uses Boto3 to call Bedrock's `RetrieveAndGenerate` API.
>
> The important thing is that this is not a full Learning Management System. It is specifically a serverless RAG-based document question-answering application.”

### Remember

**Problem → Solution → RAG → AWS architecture → Scope**

---

# Q2. What is RAG and why did you use it?

### Word-to-word interview answer

> “RAG stands for Retrieval-Augmented Generation.
>
> The basic idea is that instead of asking an LLM to answer only from the knowledge it learned during training, we first retrieve relevant information from an external knowledge source and provide that information as context to the LLM.
>
> RAG mainly has three parts: retrieval, augmentation, and generation.
>
> In retrieval, the system finds document chunks relevant to the user's question.
>
> In augmentation, those retrieved chunks are added as context for the model.
>
> In generation, the LLM uses the question and retrieved context to generate the final answer.
>
> In my project, the external knowledge source is a set of AWS learning PDFs. I use Amazon Bedrock Knowledge Bases as the managed RAG layer.
>
> I chose RAG because I wanted the answers to be grounded in the learning documents rather than depending only on Claude's general knowledge.
>
> One important point is that RAG can improve grounding and reduce unsupported answers, but I would not say that it completely eliminates hallucinations. The quality still depends on the documents, retrieval quality, and model response.”

Your original answer already correctly separates retrieval and generation, but the enhanced version connects those concepts directly to your implementation. :chatgpt-content-reference{index="2"}

---

# Q3. Why did you choose a serverless architecture?

### Word-to-word interview answer

> “I chose a serverless architecture because the backend requirement for this project is relatively small and request-driven.
>
> When a learner sends a question, the backend mainly receives the request, calls Amazon Bedrock, waits for the response, and returns the answer.
>
> Because of that workload, I didn't need to maintain a continuously running application server.
>
> AWS Lambda fits this requirement because it provides on-demand compute, while API Gateway provides the HTTP entry point.
>
> Another reason is that most of the AI infrastructure is already managed by AWS through Bedrock Knowledge Bases and the associated retrieval services.
>
> So the architecture allows me to focus more on the application and RAG workflow rather than managing servers.
>
> However, I wouldn't say serverless is always the best architecture. If the application later had long-running workloads, special runtime requirements, or other constraints that didn't fit Lambda, I would evaluate alternatives such as containers.”

---

# Q4. Walk me through the complete architecture and request flow.

### Word-to-word interview answer

> “I normally explain the architecture in two separate flows: the document-ingestion flow and the user-query flow.
>
> First, on the ingestion side, the project uses AWS learning PDFs as the knowledge source. These documents are stored in Amazon S3 and connected to an Amazon Bedrock Knowledge Base.
>
> The Knowledge Base manages the RAG ingestion process, where documents are processed into smaller chunks, converted into vector representations using an embedding model, and indexed in the configured vector store. In the documented architecture, Titan is used for embeddings and OpenSearch Serverless provides the vector-store layer.
>
> The second flow is the query flow.
>
> A learner sends a question through the API. API Gateway is the documented HTTP entry point and forwards the request to AWS Lambda.
>
> Lambda reads the user's prompt and uses the Boto3 `bedrock-agent-runtime` client to call the `RetrieveAndGenerate` operation.
>
> The important point is that Lambda does not manually call Titan, OpenSearch, and Claude separately.
>
> Instead, Bedrock Knowledge Bases manages the retrieval-and-generation workflow. Relevant information is retrieved from the Knowledge Base and provided as context to the configured Claude model.
>
> Bedrock returns the response to Lambda, and Lambda currently extracts `response['output']['text']` and returns that answer to the client.
>
> So overall, I kept Lambda as a thin integration layer and delegated most of the RAG orchestration to Bedrock Knowledge Bases.”

Your source file's architecture includes API Gateway, Lambda, RetrieveAndGenerate, OpenSearch, Titan, S3 and Claude. :chatgpt-content-reference{index="3"}

---

# Q5. Why did you use Amazon Bedrock instead of calling an LLM API directly?

### Word-to-word interview answer

> “The main reason was that I wanted to build the solution around AWS-native managed Generative AI services rather than only making a direct LLM API call.
>
> Amazon Bedrock gives me access to foundation models through AWS APIs and integrates with other AWS capabilities such as Knowledge Bases, IAM, Guardrails, and model evaluation.
>
> For this particular project, Bedrock Knowledge Bases was especially useful because I needed RAG.
>
> Instead of manually implementing every step such as document ingestion, embeddings, vector retrieval, context preparation, and then separately calling the generation model, I could use Bedrock's managed Knowledge Base workflow.
>
> Another advantage is IAM-based access from Lambda, so I don't need to hardcode external model-provider API credentials in my application.
>
> The trade-off is that using a managed service gives me less low-level control than building the entire RAG pipeline myself.
>
> For this project's requirements, I preferred the managed approach because it kept the backend simple.”

---

# Q6. What is Amazon Bedrock?

### Word-to-word interview answer

> “Amazon Bedrock is AWS's fully managed service for building Generative AI applications using foundation models.
>
> It provides access to foundation models from AWS and different model providers through managed AWS APIs, so I don't need to manage the underlying model infrastructure myself.
>
> Bedrock also provides higher-level capabilities such as Knowledge Bases, Agents, Guardrails, and model evaluation.
>
> In my project, the most important Bedrock capability is Knowledge Bases.
>
> I use Bedrock Knowledge Bases to implement the managed RAG workflow, and my Python Lambda interacts with it using Boto3.”

---

# Q7. What is Amazon Bedrock Knowledge Bases?

### Word-to-word interview answer

> “Amazon Bedrock Knowledge Bases is a managed AWS capability for implementing Retrieval-Augmented Generation.
>
> In my project, the source documents are AWS learning PDFs stored in S3.
>
> During ingestion, the documents are processed and divided into chunks. Those chunks are converted into embeddings and stored in the configured vector-store layer.
>
> Then, at query time, when the learner asks a question, the Knowledge Base retrieves relevant information from that indexed knowledge.
>
> That retrieved information can then be used as context for the generation model.
>
> The main advantage for my project is that I don't need to write all of the retrieval orchestration manually inside Lambda.
>
> My Lambda simply calls Bedrock's `RetrieveAndGenerate` operation and Bedrock manages the RAG workflow.”

---

# Q8. What is the difference between `Retrieve` and `RetrieveAndGenerate`?

### Word-to-word interview answer

> “The main difference is the responsibility of the API.
>
> `Retrieve` focuses on retrieval. It retrieves relevant information from the Knowledge Base and returns the retrieval results. If I use that approach, my application has more responsibility for deciding what to do with those results and how to invoke the generation model.
>
> `RetrieveAndGenerate`, on the other hand, combines retrieval and generation into one managed workflow.
>
> It retrieves relevant information from the Knowledge Base and uses that information as context for the configured foundation model to generate the answer.
>
> In my project, I use `RetrieveAndGenerate` because I wanted to keep the Lambda implementation simple.
>
> So instead of writing custom retrieval orchestration inside Lambda, I make one managed RAG call to Bedrock.”

Your actual Lambda uses `retrieve_and_generate`, passing the prompt, Knowledge Base ID, and model configuration. :chatgpt-content-reference{index="4"}

---

# Q9. What are embeddings and why are they required?

### Word-to-word interview answer

> “An embedding is a numerical vector representation of information such as text.
>
> The purpose is to represent semantic meaning mathematically.
>
> For example, a user might ask, ‘How can I create a virtual server?’ while the AWS document might talk about ‘launching an EC2 instance.’
>
> The exact words are different, but semantically they are closely related.
>
> Embeddings help the retrieval system identify that relationship.
>
> During document ingestion, chunks of the documents are converted into vector representations and stored in a vector store.
>
> At query time, the question is represented in a compatible way and the retrieval system can find semantically similar document chunks.
>
> In my project's documented architecture, Amazon Titan is used as the embedding layer.
>
> One important distinction is that embeddings are not model training. I'm not training or fine-tuning Claude in this project.”

---

# Q10. Why is OpenSearch Serverless used?

### Word-to-word interview answer

> “In the documented architecture, OpenSearch Serverless provides the vector-store layer for the Bedrock Knowledge Base.
>
> After document chunks are converted into embeddings, those vector representations need to be indexed somewhere so that relevant chunks can later be retrieved.
>
> When a learner asks a question, the retrieval workflow searches for semantically relevant indexed content.
>
> OpenSearch supports vector-search capabilities, which makes it suitable for this type of RAG architecture.
>
> An important implementation point is that my Lambda does not directly query OpenSearch.
>
> Lambda calls Bedrock's `RetrieveAndGenerate` operation, and the Knowledge Base manages the retrieval workflow.
>
> So I treat OpenSearch as part of the managed Knowledge Base architecture rather than writing OpenSearch query logic inside my application.”

---

# Q11. What exactly does the Lambda function do?

### Word-to-word interview answer

> “The Lambda function acts as a thin backend integration layer.
>
> First, it receives the event and reads the user's prompt from `event['prompt']`.
>
> Then it uses the Boto3 `bedrock-agent-runtime` client to call Bedrock's `retrieve_and_generate` operation.
>
> In that request, I provide the user's prompt, the Knowledge Base configuration, and the configured generation model.
>
> Bedrock performs the managed retrieval-and-generation workflow.
>
> When Bedrock returns the response, Lambda extracts the generated answer from `response['output']['text']`.
>
> Finally, Lambda returns a response containing status code 200 and the generated answer in the body.
>
> So Lambda itself doesn't create embeddings, query OpenSearch directly, assemble retrieved context manually, or make a separate direct Claude call. Those responsibilities are delegated to Bedrock.”

This is directly reflected in your Lambda code. :chatgpt-content-reference{index="5"}

---

# Q12. Why did you configure a 30-second Lambda timeout?

### Word-to-word interview answer

> “The Bedrock request is a synchronous AI operation, so it can take longer than a simple database lookup or lightweight API operation.
>
> `RetrieveAndGenerate` involves retrieval and model generation before Lambda receives the final response.
>
> The project documentation therefore configures the Lambda timeout to 30 seconds to provide enough execution time for that workflow.
>
> For production, however, I wouldn't assume that 30 seconds is automatically the correct value. I would measure actual latency through logs and metrics, understand normal and high-percentile response times, and configure the timeout based on observed behavior and the end-to-end API limits.”

The 30-second timeout is part of your documented configuration. :chatgpt-content-reference{index="6"}

---

# Q13. Why does Lambda need an IAM role?

### Word-to-word interview answer

> “Lambda needs an IAM execution role because the function needs authorization to call AWS services.
>
> In this project, Lambda needs permission to invoke the required Bedrock runtime operation.
>
> Boto3 can use the temporary credentials associated with the Lambda execution role, so I don't need to hardcode AWS access keys in the source code.
>
> During a proof of concept, broad managed permissions may sometimes be used for initial testing, but for production I would follow least privilege.
>
> That means I would identify the specific Bedrock actions and resources the Lambda actually needs and grant only those permissions.
>
> This reduces the impact if the function or its credentials are ever compromised.”

---

# Q14. What is Boto3 and why do you use `bedrock-agent-runtime`?

### Word-to-word interview answer

> “Boto3 is the AWS SDK for Python.
>
> It allows Python applications to call AWS service APIs programmatically.
>
> In my Lambda, I create a `bedrock-agent-runtime` client in the `us-east-1` region.
>
> I use that runtime client because it exposes the Knowledge Base runtime operation I need, which is `retrieve_and_generate`.
>
> One important clarification is that the SDK client name contains the word `agent`, but this project is not an agentic AI application.
>
> I am not using agent planning, tools, action groups, or autonomous workflows here. I'm using the client for the Bedrock Knowledge Base runtime API.”

---

# Q15. What is the role of API Gateway?

### Word-to-word interview answer

> “API Gateway acts as the documented HTTP entry point for the application.
>
> Instead of having a client invoke Lambda directly, API Gateway exposes an HTTP endpoint such as `POST /query`.
>
> A client sends the question to that endpoint, API Gateway forwards the request to Lambda, Lambda performs the Bedrock operation, and the response travels back through API Gateway to the client.
>
> API Gateway can also become the place where I implement API-level concerns such as authentication, request validation, throttling, CORS configuration, and other controls.
>
> One limitation I identified in the current repository is that the documented API Gateway request mapping and Lambda's expected event structure aren't completely consistent, so I would standardize that contract before treating the API as production-ready.”

---

# Q16. What is the API Gateway mapping-template issue in your project?

### Word-to-word interview answer

> “This was actually one of the useful issues I found while reviewing the project.
>
> My Lambda expects a top-level value called `event['prompt']`.
>
> However, the API Gateway documentation uses a VTL mapping expression based on `$input.params('prompt')`, while some of the request examples send `prompt` inside a JSON request body.
>
> Those are not automatically the same thing.
>
> If API Gateway passes the standard proxy request structure, the JSON body may be inside `event['body']`, and my current Lambda doesn't parse that structure.
>
> So for a production version, I would define one API contract, for example a JSON request body containing `prompt`, validate it, and make sure API Gateway and Lambda use exactly the same schema.
>
> I would then add an end-to-end integration test to prevent that contract from breaking.”

This is particularly important because your current notes describe the VTL template as extracting the JSON field, even though the shown expression is `$input.params('prompt')`. :chatgpt-content-reference{index="7"}

---

# Q17. What does deploying an API Gateway stage mean?

### Word-to-word interview answer

> “An API Gateway stage represents a deployed version or environment of an API.
>
> For example, I might have stages such as `dev`, `test`, and `prod`.
>
> After configuring API resources and methods, the API configuration needs to be deployed to a stage so clients can use that deployed endpoint.
>
> In this project's documentation, the stage is named `prod`.
>
> However, I wouldn't say that simply naming a stage `prod` makes the overall application production-ready. Production readiness also requires areas such as security, testing, observability, controlled deployment, reliability, and operational processes.”

---

# Q18. What is a vector embedding?

### Word-to-word interview answer

> “A vector embedding is a numerical representation of text in a multidimensional space.
>
> The important idea isn't memorizing the numbers themselves. The important idea is that semantically related pieces of text can have similar vector representations.
>
> For example, ‘EBS block storage for EC2’ and ‘persistent disk storage for a virtual server’ may use different words, but they describe related concepts.
>
> An embedding model converts those pieces of text into vectors, and the retrieval system can compare those vectors to find semantic similarity.
>
> That's what makes embeddings useful for RAG retrieval.”

---

# Q19. What is chunking and why is it important?

### Word-to-word interview answer

> “Chunking means splitting a large document into smaller pieces before indexing it for retrieval.
>
> Imagine I have a 50-page AWS PDF. If a user asks one specific question, I don't want to retrieve the entire 50-page document as context.
>
> Instead, I want to retrieve the smaller section that contains the relevant information.
>
> That's why the document is divided into chunks before embeddings are created.
>
> Chunk size is also an important RAG design decision. If chunks are too large, retrieval may bring unnecessary information. If they're too small, important context can be separated.
>
> So in a production RAG system, I would evaluate chunking using representative questions rather than choosing a chunk size simply because a particular number is popular.
>
> For this project, I wouldn't claim an exact deployed chunk size because that configuration hasn't been verified from the application repository.”

---

# Q20. What is semantic search versus keyword search?

### Word-to-word interview answer

> “Keyword search mainly depends on matching words or terms.
>
> Semantic search tries to retrieve information based on meaning.
>
> For example, suppose the user asks, ‘How do I launch a virtual server?’ but the document says, ‘Create an Amazon EC2 instance.’
>
> Keyword matching may have difficulty if the terms don't overlap enough, while semantic retrieval can recognize that those concepts are related.
>
> In a RAG application, semantic retrieval is useful because users often phrase questions differently from the wording in the source documents.
>
> I also wouldn't say semantic search always replaces keyword search. In some applications, hybrid retrieval combining semantic and keyword techniques can perform better, but that should be evaluated rather than assumed.”

---

# Q21. What IAM permissions are required?

### Word-to-word interview answer

> “There are different permission relationships in this architecture.
>
> First, API Gateway needs permission to invoke Lambda when that integration is configured.
>
> Second, the Lambda execution role needs permission to call the required Bedrock runtime operation.
>
> Third, the Bedrock Knowledge Base service role needs access to the resources required by the knowledge pipeline, such as the source documents and configured retrieval infrastructure.
>
> During development, broad managed policies may make initial setup easier, but for production I would replace unnecessary broad permissions with least-privilege policies.
>
> I would also keep the S3 source bucket private because the documents don't need public access.”

---

# Q22. How would you secure the API in production?

### Word-to-word interview answer

> “I would secure the application in layers.
>
> First, I would add real authentication, for example using an appropriate identity solution such as Amazon Cognito depending on the application's users.
>
> Then I would implement authorization so authenticated users only have access to what they're permitted to use.
>
> At the API layer, I would configure request validation, throttling, appropriate CORS restrictions, and potentially AWS WAF depending on the threat model.
>
> At the Lambda layer, I would validate the prompt instead of directly trusting `event['prompt']`.
>
> For AWS service access, I would use IAM roles and least-privilege policies.
>
> I would also avoid logging complete sensitive prompts, because the current function prints the user's input.
>
> Finally, because this is a RAG application, I would also consider document trust, prompt-injection risks, and whether additional Bedrock safety controls are required.
>
> So I wouldn't treat an API key alone as complete user authentication.”

---

# Q23. Why should the S3 bucket remain private?

### Word-to-word interview answer

> “The S3 bucket contains the documents used by the Knowledge Base, and those files don't need to be publicly accessible.
>
> Bedrock should access the required S3 objects through an IAM service role.
>
> Keeping public access blocked reduces unnecessary exposure of the source documents.
>
> In production, I would grant only the required S3 permissions to the appropriate service role rather than exposing documents through public URLs.
>
> This follows the principle of least privilege.”

---

# Q24. The system gives a poor or irrelevant answer. How would you troubleshoot it?

### Word-to-word interview answer

> “I would troubleshoot the RAG pipeline layer by layer instead of immediately blaming the LLM.
>
> First, I would check the source document itself. Is the correct answer actually present in the document, and is the document content complete and extractable?
>
> Second, I would check ingestion. Was the correct document uploaded and successfully synchronized with the Knowledge Base?
>
> Third, I would inspect retrieval quality. Is the Knowledge Base retrieving chunks that are actually relevant to the question?
>
> Fourth, I would look at generation. If the correct context was retrieved, did the model generate an answer consistent with that context?
>
> Finally, I would use logs, test queries, and a RAG evaluation dataset to determine whether the problem is coming from the corpus, ingestion, retrieval, or generation.
>
> This project taught me an important lesson: a powerful LLM cannot retrieve information that isn't present or properly indexed in the source documents.”

---

# Q25. How would you troubleshoot a Lambda timeout?

### Word-to-word interview answer

> “First, I would check the Lambda logs and metrics in CloudWatch to understand where the request is spending time.
>
> Then I would isolate the Bedrock layer by testing the Knowledge Base directly. If Bedrock itself is responding slowly, increasing Lambda timeout alone doesn't solve the underlying performance problem.
>
> I would also verify the Knowledge Base ID, model configuration, permissions, service quotas, and whether the request is reaching Bedrock successfully.
>
> Then I would measure actual end-to-end latency across multiple requests rather than relying on one test.
>
> If the normal Bedrock operation requires more time than the Lambda timeout, I would adjust the timeout within the constraints of the overall API architecture.
>
> So my approach is measure first, identify the slow layer, and then fix the cause rather than blindly increasing the timeout.”

---

# Q26. How would you troubleshoot `AccessDeniedException`?

### Word-to-word interview answer

> “An `AccessDeniedException` means the AWS identity making the request isn't authorized to perform the requested operation on the required resource.
>
> I would first inspect the actual error message because it usually tells me which principal, action, or resource was denied.
>
> In this project, if Lambda cannot call Bedrock, I would check the Lambda execution role and verify that it has the required Bedrock permissions.
>
> I would also check whether there are resource-level restrictions, permission boundaries, or other applicable AWS policies.
>
> For quick proof-of-concept testing, a broad policy can help isolate a permissions issue, but my production fix would be a least-privilege policy rather than simply attaching full access permanently.”

---

# Q27. What are the current limitations of your architecture?

### Word-to-word interview answer

> “I consider the current implementation a proof of concept rather than a fully production-hardened application.
>
> One limitation is that the Lambda has minimal input validation and controlled error handling.
>
> Another is that the API Gateway request mapping and Lambda input contract need to be standardized.
>
> The current Lambda returns only the generated answer text, so citations aren't exposed to the client.
>
> The application also doesn't implement persistent conversation history.
>
> Some configuration, such as the Knowledge Base ID and model target, is hardcoded.
>
> Deployment is manual, and the repository doesn't currently define the infrastructure through Terraform, CloudFormation, or CDK.
>
> There is also no automated RAG evaluation suite or complete production observability configuration.
>
> So those are the areas I would prioritize before calling the application production-ready.”

---

# Q28. How would you add multi-turn conversation?

### Word-to-word interview answer

> “The current application treats requests independently, so it doesn't provide application-level conversation history.
>
> If multi-turn conversation became a requirement, I would first decide exactly what kind of memory the product needs.
>
> For Bedrock session continuity, I would preserve and reuse the session identifier returned by the Bedrock workflow according to the API's session behavior.
>
> If I also needed durable conversation history—for example, users returning later and seeing previous conversations—I would introduce persistent storage and associate messages with an authenticated user and conversation identifier.
>
> I would also define retention, privacy, encryption, and deletion requirements because conversation history may contain sensitive data.
>
> So I wouldn't simply generate a random UUID and assume that automatically creates Bedrock conversation memory. Session continuity and durable application memory are separate concerns.”

This is an important correction to the current file, which says to generate a UUID and pass it as the Bedrock `sessionId`. :chatgpt-content-reference{index="8"}

---

# Q29. How would you improve retrieval accuracy?

### Word-to-word interview answer

> “I would start with measurement rather than immediately changing retrieval settings.
>
> First, I would create a representative evaluation dataset containing real user questions and expected supporting documents or answers.
>
> Then I would establish a baseline for retrieval quality.
>
> If retrieval is poor, I would investigate the source-document quality and chunking strategy first.
>
> Depending on the requirements, I could then evaluate metadata filtering, different retrieval settings, hybrid search, query transformation, or reranking.
>
> But I wouldn't assume that smaller chunks or a specific retrieval technique automatically improves accuracy.
>
> I would change one part of the pipeline, run the evaluation again, compare the results, and keep the change only if it produces measurable improvement.
>
> So my process would be: baseline, measure, tune, and reevaluate.”

---

# Q30. How would you scale this application to thousands of users?

### Word-to-word interview answer

> “I wouldn't say that serverless automatically means the application can handle unlimited traffic.
>
> Lambda and API Gateway are managed services that can scale with request volume, but the complete architecture has multiple limits and dependencies.
>
> I would first define the expected request rate, concurrency, latency target, and usage pattern.
>
> Then I would evaluate Lambda concurrency, API Gateway quotas, Bedrock model and runtime quotas, vector-store capacity, and end-to-end latency.
>
> I would add CloudWatch metrics, logs, dashboards, and alarms so I could observe how the system behaves under load.
>
> Then I would run load tests and identify the first bottleneck instead of guessing.
>
> If Bedrock quotas became the limiting factor, I would investigate the applicable quota-management options. If retrieval became the bottleneck, I would evaluate the vector-store configuration.
>
> Caching might help for appropriate repeated queries, but I would only introduce it after considering answer freshness, user-specific data, privacy, and invalidation.
>
> So my scaling strategy is not simply ‘Lambda auto-scales.’ I would capacity-test the complete request path and scale each constrained layer based on evidence.”

---

# The speaking pattern I want you to learn

For almost every technical interview question, use this mental structure:

```text
WHAT IS IT?
     ↓
WHAT DOES IT DO?
     ↓
HOW IS IT USED IN MY PROJECT?
     ↓
WHY DID I USE IT?
     ↓
LIMITATION / TRADE-OFF
```

For example, if the interviewer asks:

**“What is Lambda?”**

Don't answer only:

> “Lambda is a serverless compute service.”

Instead:

> “Lambda is AWS's serverless compute service. **In my project**, it acts as the backend integration layer. It receives the learner's prompt, calls Bedrock `RetrieveAndGenerate` using Boto3, extracts the generated answer, and returns it. I chose it because my backend is small and request-driven. The trade-off is that synchronous AI calls can introduce latency and Lambda isn't automatically the right compute option for every workload.”

That **“in my project”** connection is what will make your answers sound like you actually built and understand the system.

For your preparation, don't memorize all 30 at once. Start with **Q1 → Q4 → Q7 → Q8 → Q11**. Those five form the backbone of the project. Once you can say those naturally, we can practice them one at a time and I can correct your answer exactly like an interviewer.