# `13-Deployment-and-Configuration.md`

Now we need to understand **how this project is supposed to move from source files on your laptop to AWS services that can answer a learner's question**.

There is one important fact to keep in mind throughout this file:

> Your repository describes a **manual AWS Console deployment process**. It does not contain Terraform, CloudFormation, CDK, a CI/CD pipeline, Docker deployment, or another reproducible Infrastructure-as-Code deployment. The repository also does not prove that the described AWS environment is currently running. :chatgpt-content-reference{index="0"}

---

## Question 1: How is this project deployed on AWS?

### Answer

The documented deployment is primarily **manual**.

At a high level:

```text
1. Prepare AWS learning PDFs
        ↓
2. Create/configure S3
        ↓
3. Upload PDFs
        ↓
4. Create Bedrock Knowledge Base
        ↓
5. Configure embedding/vector-store components
        ↓
6. Sync the Knowledge Base
        ↓
7. Create Lambda
        ↓
8. Add Python code
        ↓
9. Configure IAM permissions
        ↓
10. Configure API Gateway
        ↓
11. Deploy API stage
        ↓
12. Test
```

The repository's setup instructions describe S3, Bedrock Knowledge Bases, Lambda and API Gateway configuration through AWS setup steps rather than an automated deployment definition. :chatgpt-content-reference{index="1"}

### Interview answer

> “The current project uses a manually documented AWS deployment process. The documents are uploaded to S3, a Bedrock Knowledge Base is configured and synchronized, the Python backend is deployed as Lambda, and API Gateway is documented as the HTTP entry point. The repository doesn't currently contain Infrastructure as Code or CI/CD, so deployment isn't fully reproducible from source.”

---

# Question 2: What gets deployed first—the Lambda or the Knowledge Base?

Technically you can create resources in different orders, but from the documented project workflow it makes sense to prepare the **knowledge layer first**.

Why?

Because Lambda eventually calls:

```python
retrieve_and_generate(...)
```

using a Knowledge Base ID.

Conceptually:

```text
PDFs
 ↓
S3
 ↓
Knowledge Base
 ↓
Sync/index documents
 ↓
Knowledge Base ready

THEN

Lambda
 ↓
RetrieveAndGenerate
 ↓
Knowledge Base
```

If Lambda exists but the configured Knowledge Base isn't usable, the RAG workflow cannot function correctly.

So think of deployment as two layers:

```text
KNOWLEDGE LAYER

S3
 ↓
Bedrock Knowledge Base
 ↓
Embeddings
 ↓
Vector Store
 ↓
Sync


APPLICATION LAYER

API Gateway
 ↓
Lambda
 ↓
Bedrock Knowledge Base
```

---

# Question 3: How are the documents deployed?

Your repository contains **seven source PDFs** used as the learning corpus. :chatgpt-content-reference{index="2"}

The documented process is:

```text
Local AWS PDFs
       ↓
Upload
       ↓
Amazon S3
       ↓
Configure S3 as Knowledge Base data source
       ↓
Sync Knowledge Base
```

This is important:

**Uploading to S3 alone does not mean the documents are immediately searchable by your application.**

The Knowledge Base needs to ingest/synchronize its data source.

Conceptually:

```text
PDF uploaded to S3
       ↓
Knowledge Base sync
       ↓
Document processing
       ↓
Chunking
       ↓
Embeddings
       ↓
Vector indexing
       ↓
Searchable knowledge
```

The repository does **not** contain an automated upload/sync pipeline, scheduled refresh, ingestion script, or ingestion-status API. :chatgpt-content-reference{index="3"}

---

# Question 4: How is the Lambda deployed?

The documented Lambda configuration includes:

```text
Runtime:       Python 3.12
Architecture:  x86_64
Region:        us-east-1
Timeout:       30 seconds
```

These values come from the deployment documentation; the repository does not independently verify the currently deployed Lambda configuration. :chatgpt-content-reference{index="4"}

The application file is:

```text
lambda_function.py
```

and the function is:

```python
lambda_handler(event, context)
```

Therefore the natural handler configuration would be:

```text
lambda_function.lambda_handler
```

but Codex couldn't verify an exported live Lambda configuration proving that exact deployed setting.

The important distinction is:

```text
Repository documentation
        ↓
says how Lambda should be configured

≠

Proof of currently deployed configuration
```

---

# Question 5: Does this Lambda require a complicated deployment package?

The application itself is extremely small.

Its main external AWS interaction is through:

```text
Boto3
```

and the repository does not contain a dependency manifest such as a pinned requirements file for application dependencies. :chatgpt-content-reference{index="5"}

There is also no:

```text
Dockerfile
build script
Lambda layer definition
deployment ZIP workflow
versioned artifact pipeline
```

in the repository.

So don't describe this project as having a sophisticated Lambda packaging pipeline.

---

# Question 6: How does Lambda know which Knowledge Base and model to use?

This exposes one of the current design weaknesses.

Important configuration is **hardcoded in the Python source**.

Your code includes configuration such as:

```text
Region
Knowledge Base ID
Model / inference profile ARN
```

The inspected application uses:

```text
Region:
us-east-1

Knowledge Base ID:
BM8XRUDITH

Generation target:
Claude Haiku 4.5 inference profile
```

:chatgpt-content-reference{index="6"}

Conceptually:

```text
lambda_function.py

region = ...
knowledge_base_id = ...
model_arn = ...
```

This creates coupling between:

```text
CODE
  +
ENVIRONMENT CONFIGURATION
```

---

# Question 7: Why is hardcoding configuration a problem?

Imagine you have:

```text
Development
Testing
Production
```

Each environment may have a different:

```text
Knowledge Base ID
Region
Model
Configuration
```

If values are hardcoded:

```text
Change environment
       ↓
Edit Python code
       ↓
Redeploy code
```

That's not ideal.

A better production design would separate:

```text
APPLICATION CODE
        ↓
Configuration
```

For example, some non-secret deployment-specific values could be supplied through environment configuration.

Conceptually:

```text
Lambda Code
    ↓
Read configuration
    ↓
KB_ID
MODEL_ID / MODEL_ARN
REGION / other settings
```

Then:

```text
DEV
KB_ID = AAA

TEST
KB_ID = BBB

PROD
KB_ID = CCC
```

can use the same application code with environment-specific configuration.

Externalizing configuration is one of the improvements identified by the project analysis. :chatgpt-content-reference{index="7"}

---

# Question 8: Should AWS credentials be stored in environment variables?

This is where you must distinguish **configuration** from **credentials**.

You might reasonably externalize:

```text
KNOWLEDGE_BASE_ID
MODEL configuration
application settings
```

But don't design your Lambda like:

```text
AWS_ACCESS_KEY_ID = ...
AWS_SECRET_ACCESS_KEY = ...
```

Your current source correctly does **not** embed AWS access keys.

The intended AWS mechanism is:

```text
Lambda
   ↓
IAM Execution Role
   ↓
Temporary AWS credentials handled by AWS
   ↓
Boto3
   ↓
Bedrock
```

Codex found no embedded access keys in the application source. :chatgpt-content-reference{index="8"}

This is a good interview point.

---

# Question 9: How is the API deployed?

The documentation describes an API Gateway REST API with:

```text
POST /query
```

and a:

```text
prod
```

stage. :chatgpt-content-reference{index="9"}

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

But there are two things you should **not** claim.

First:

> “I verified the live production API.”

You haven't established that from the repository.

Second:

> “Because the stage is called `prod`, this is production-ready.”

A stage name is only a name.

```text
Stage = "prod"
       ≠
Production maturity
```

The project still lacks several production capabilities such as verified access controls, reproducible infrastructure, automated testing and configured observability. :chatgpt-content-reference{index="10"}

---

# Question 10: What deployment issue exists between API Gateway and Lambda?

We studied this in `06`.

Your Lambda expects:

```python
event["prompt"]
```

Conceptually:

```json
{
  "prompt": "What is EC2?"
}
```

But your setup documentation uses a mapping based on:

```text
$input.params('prompt')
```

while examples also show the prompt being sent through a JSON body.

That creates an inconsistent API contract. :chatgpt-content-reference{index="11"}

Therefore, simply deploying all resources doesn't guarantee that:

```text
Client → API Gateway → Lambda
```

will pass the request correctly.

Deployment verification needs to include an **end-to-end test**.

---

# Question 11: What is missing from the deployment process?

This is an important interview question.

Your repository doesn't contain:

```text
❌ Terraform
❌ CloudFormation application stack
❌ AWS CDK
❌ CI/CD pipeline
❌ Automated deployment
❌ Versioned deployment artifacts
❌ Lambda aliases/version rollout strategy
❌ Automated rollback
❌ Automated integration testing
```

Codex also found no Dockerfile because this application isn't currently containerized. :chatgpt-content-reference{index="12"}

Current approach:

```text
Developer
   ↓
AWS Console
   ↓
Create/configure resources manually
   ↓
Test manually
```

This is acceptable for understanding a proof of concept, but it creates production problems.

---

# Question 12: Why is Infrastructure as Code useful?

Suppose you manually build:

```text
S3
Bedrock KB
IAM
Lambda
API Gateway
```

Six months later you need the same environment.

You have to remember:

```text
Which region?
Which permissions?
Which API mappings?
Which timeout?
Which configuration?
Which resource relationships?
```

With Infrastructure as Code, the desired infrastructure can be represented in version-controlled definitions.

Conceptually:

```text
Infrastructure Code
       ↓
Version Control
       ↓
Deployment
       ↓
AWS Resources
```

Benefits can include:

```text
Repeatability
Consistency
Reviewability
Version history
Automation
Environment recreation
Reduced manual configuration drift
```

For this project, IaC is a **recommended V2 improvement**, not something already implemented. :chatgpt-content-reference{index="13"}

---

# Question 13: What about CI/CD?

Current:

```text
Change Python code
       ↓
Manual deployment/update
       ↓
Manual testing
```

A future workflow could look conceptually like:

```text
Developer
   ↓
Git repository
   ↓
CI
   ├── Static checks
   ├── Unit tests
   └── Security checks
   ↓
Build/package
   ↓
Deploy controlled environment
   ↓
Integration/RAG tests
   ↓
Promotion
```

Again:

> **Your current project does not have this pipeline.**

Don't describe your general DevOps knowledge as if it were implemented in this particular repository.

---

# Question 14: How would you manage dev, test and prod environments?

Current project:

```text
Hardcoded configuration
+
Manual AWS resources
```

doesn't establish a proper multi-environment strategy.

A more mature design could separate:

```text
DEV
├── Dev Knowledge Base
├── Dev Lambda
└── Dev API

TEST
├── Test Knowledge Base
├── Test Lambda
└── Test API

PROD
├── Production Knowledge Base
├── Production Lambda
└── Production API
```

with environment-specific configuration supplied during deployment.

The application code could remain substantially the same:

```text
Same Code
   ↓
Different Configuration
   ↓
Different Environment
```

This is a design improvement, not a current implementation claim.

---

# Question 15: How do you know deployment succeeded?

This is deeper than seeing:

```text
Lambda Status = Active
```

You need to test the **whole path**.

Conceptually:

```text
1. Are PDFs present?
        ↓
2. Did Knowledge Base ingestion succeed?
        ↓
3. Can retrieval find useful content?
        ↓
4. Can Lambda invoke Bedrock?
        ↓
5. Does RetrieveAndGenerate succeed?
        ↓
6. Does API Gateway correctly invoke Lambda?
        ↓
7. Does request mapping work?
        ↓
8. Does client receive correct response?
```

For example:

```text
POST /query

{
  "prompt": "How can I get started with Amazon EC2?"
}
```

Then verify:

```text
API Gateway
      ↓
Lambda
      ↓
Bedrock
      ↓
Relevant retrieval
      ↓
Generated answer
      ↓
Successful client response
```

Your repository currently relies primarily on manual examples and testing instructions rather than automated deployment verification. :chatgpt-content-reference{index="14"}

---

# Question 16: What happens when you update a PDF?

This is important because the application has **two different deployment/update lifecycles**.

### Application update

```text
Change lambda_function.py
        ↓
Deploy Lambda code
```

### Knowledge update

```text
Change/add PDF
      ↓
Upload to S3
      ↓
Synchronize Knowledge Base
      ↓
Process/index new knowledge
```

These aren't the same operation.

Updating Lambda doesn't automatically update the Knowledge Base.

And uploading a new PDF doesn't mean you changed your Lambda.

Remember:

```text
CODE LIFECYCLE
       ≠
KNOWLEDGE LIFECYCLE
```

Your current repository doesn't automate the knowledge-refresh lifecycle. :chatgpt-content-reference{index="15"}

This is an excellent GenAI engineering concept.

---

# Question 17: How would you roll back a bad application deployment?

The current repository doesn't define an automated rollback strategy.

A more mature Lambda deployment might use controlled versioning/deployment mechanisms so that a previous known-good application version can be restored.

But there's another GenAI-specific issue:

```text
Application rollback
        ≠
Knowledge rollback
```

Suppose the code is correct, but someone uploads a bad document:

```text
Bad PDF
   ↓
Knowledge Base sync
   ↓
Bad retrieval
   ↓
Poor answers
```

Rolling back Lambda code won't fix the corpus.

So production RAG systems need to think about:

```text
Application versions
        +
Infrastructure versions
        +
Knowledge/corpus versions
```

Your current repository doesn't implement this lifecycle management.

---

# Question 18: What about monitoring after deployment?

Deployment doesn't end when resources are created.

You need to know whether the application continues to work.

Your documentation mentions CloudWatch primarily for troubleshooting, but the repository does not define:

```text
CloudWatch alarms
Custom dashboards
Log retention configuration
Tracing
RAG quality monitoring
```

:chatgpt-content-reference{index="16"}

A production design would want visibility into things such as:

```text
Lambda errors
Lambda duration
API failures
Bedrock failures
Throttling
Latency
Retrieval quality
Cost
```

We'll go deeper into that in:

`16-Cost-Scalability-and-Observability.md`.

---

# Question 19: What is configuration drift?

Suppose you manually configure Lambda:

```text
Timeout = 30 seconds
```

Later someone changes it in the console:

```text
Timeout = 60 seconds
```

Your documentation still says:

```text
30 seconds
```

Now:

```text
Documentation
      ≠
Actual AWS configuration
```

This is a form of **configuration drift**.

Manual infrastructure makes this easier to encounter because the repository isn't necessarily the authoritative representation of the deployed environment.

This is one reason IaC is valuable:

```text
Version-controlled desired configuration
                  ↓
          Easier comparison
                  ↓
         More repeatability
```

And it's exactly why we keep saying:

> **Documented configuration is not proof of live configuration.**

---

# Question 20: How would you improve deployment for production?

Don't answer simply:

> “I'll use Terraform.”

Explain the engineering progression.

### Current

```text
Manual Console Deployment
        ↓
Hardcoded Configuration
        ↓
Manual Testing
```

### Better V2

```text
Git Repository
      ↓
Application + IaC
      ↓
Automated Checks
      ↓
Build / Package
      ↓
Controlled Deployment
      ↓
Environment Configuration
      ↓
Integration Testing
      ↓
Monitoring
```

And separately:

```text
Document Update
      ↓
Controlled Corpus
      ↓
S3
      ↓
Knowledge Base Sync
      ↓
RAG Evaluation
      ↓
Approved Knowledge Version
```

Codex's recommended roadmap specifically prioritizes reproducible deployment, configuration management, testing/evaluation and observability after fixing the more fundamental data/API/security issues. :chatgpt-content-reference{index="17"}

---

# Complete Deployment Flow

Keep this picture in your head:

```text
                  KNOWLEDGE DEPLOYMENT

Local AWS PDFs
      ↓
Amazon S3
      ↓
Bedrock Knowledge Base
      ↓
Sync
      ↓
Chunk / Embed / Index
      ↓
Searchable Knowledge


                 APPLICATION DEPLOYMENT

lambda_function.py
      ↓
AWS Lambda
      ↓
IAM Execution Role
      ↓
Bedrock access


                    API LAYER

Client
   ↓
API Gateway
   ↓
POST /query
   ↓
Lambda


                  COMPLETE RUNTIME

Client
   ↓
API Gateway
   ↓
Lambda
   ↓
Boto3
   ↓
RetrieveAndGenerate
   ↓
Bedrock Knowledge Base
   ↓
Answer
```

---

# Interview Question: How did you deploy this project?

A technically accurate answer is:

> “The current project uses a manually documented serverless AWS deployment. The learning PDFs are uploaded to Amazon S3 and configured as the data source for an Amazon Bedrock Knowledge Base. After the Knowledge Base is synchronized, the Python backend is deployed as an AWS Lambda function, and API Gateway is documented as the HTTP entry point using a POST `/query` route.
>
> The Lambda uses its IAM execution role to call Bedrock through Boto3 and uses a configured Knowledge Base ID and Claude inference profile.
>
> One limitation is that the current repository doesn't contain Infrastructure as Code or CI/CD, and some environment-specific configuration is hardcoded. For a production version, I would externalize configuration, define the infrastructure as code, add automated tests and controlled deployments, and separately manage and evaluate the knowledge-base ingestion lifecycle.”

That answer separates what exists from what you'd improve. :chatgpt-content-reference{index="18"}

---

## Interview follow-up: Why didn't you use ECS or Kubernetes?

> “The current backend is only a small request-response function that receives a prompt, calls Bedrock, and returns the answer. There isn't currently a containerized service or complex microservice workload requiring ECS or Kubernetes. Lambda keeps the compute layer small and serverless for the current requirements.”

The analysis specifically characterizes the project as a single-function serverless application, not a microservices system. :chatgpt-content-reference{index="19"}

---

## Interview follow-up: Is this production-ready?

Avoid saying simply “yes.”

A better explanation:

> “I consider the current repository an educational proof of concept rather than a fully production-ready deployment. The core Lambda-to-Bedrock integration is present, but production work remains around reproducible infrastructure, configuration management, access control, validation, automated testing and RAG evaluation, observability, and knowledge lifecycle management.”

That matches the evidence Codex found. :chatgpt-content-reference{index="20"}

---

# Your 5-question checkpoint

Before moving on, make sure you can explain:

1. **How do the PDFs move from your laptop into searchable Bedrock knowledge?**
2. **How is your Python code deployed and connected to Bedrock?**
3. **Why is hardcoding the Knowledge Base ID/model configuration a weakness?**
4. **What is missing from your current deployment compared with a production CI/CD + IaC approach?**
5. **Why are application deployment and Knowledge Base ingestion two different lifecycles?**

The fifth question is especially important for a **Generative AI Engineer** interview.

Your next file is **`14-Errors-and-Troubleshooting.md`**, where we can use the **actual failure modes Codex found in your project** rather than studying generic troubleshooting.