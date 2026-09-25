# `01-Project-Overview.md`

## Question 1: What problem does this project solve?

We will start from **zero**. Don't think about Lambda, Bedrock, RAG, embeddings, or OpenSearch yet.

First understand the **problem**.

Imagine you are learning AWS and you have many PDF documents about services such as:

- EC2
- S3
- Lambda
- ECS
- EBS

Suppose you want to know:

> **“How can I get started with Amazon EC2?”**

Without this project, you may need to open the EC2 PDF, search through many pages, find the relevant section, read it, and understand it yourself.

Your project tries to make that easier.

Instead of manually searching the documents, the learner can **ask a question in normal English**, and the system uses the AWS learning documents to generate an answer.

The Codex analysis describes the purpose specifically as reducing the effort of manually searching AWS study documents. :chatgpt-content-reference{index="0"}

### Very simple idea

Think of it like this:

```text
Without the project:

Learner
   ↓
Has a question
   ↓
Opens AWS PDFs
   ↓
Searches many pages
   ↓
Finds relevant information
   ↓
Reads it
   ↓
Gets the answer


With this project:

Learner
   ↓
Asks a question
   ↓
System searches the knowledge
   ↓
System generates an answer
   ↓
Learner receives the answer
```

For example:

```text
Question:
"How can I get started with Amazon EC2?"

        ↓

System uses the AWS learning documents

        ↓

Relevant information is retrieved

        ↓

An answer is generated
```

That is the **business/use-case problem** your project is trying to solve.

One important distinction: although the project is named an **eLearning App**, the current implementation is **not a complete eLearning platform or LMS**. There is no course catalog, enrollment, progress tracking, quiz system, grading, user registration, or web interface. :chatgpt-content-reference{index="1"}

So at this stage, remember only:

> **This project helps learners ask questions about AWS study material instead of manually searching through multiple documents.**

Don't memorize that sentence. Understand the idea.

### Your turn

Answer this in **your own simple English**:

**What problem does this project solve?**

Write only 2–4 sentences. Don't worry about grammar or interview language yet. I will check your understanding first, give you feedback, and we won't move to the next concept until this is clear.

---

---

---


# `01-Project-Overview.md`

## Your question: I want to understand more about this project before going to the second question.

Yes. We should stay inside **Project Overview** longer. There is no need to rush to Question 2.

Right now, forget interview answers. First build a clear picture in your mind of **what you actually built**.

### Think about the project like this

Suppose you are studying AWS.

You have several documents about EC2, S3, Lambda, ECS, EBS, AWS architecture, and certification topics. Your local project actually contains **seven AWS-related PDFs** that are intended to act as learning material. :chatgpt-content-reference{index="0"}

Now imagine you have a question:

> “How can I get started with Amazon EC2?”

The traditional approach is:

```text id="h47y62"
Question
   ↓
Open EC2 documentation/PDF
   ↓
Search the document
   ↓
Find relevant pages
   ↓
Read them
   ↓
Understand them
   ↓
Get your answer
```

Your project is trying to change that experience to:

```text id="q73du5"
Question
   ↓
Send question to the application
   ↓
Search the AWS learning knowledge
   ↓
Find relevant information
   ↓
Use an AI model with that information
   ↓
Generate an answer
   ↓
Return answer to learner
```

That is the **big idea behind the project**.

---

## But what have you actually implemented?

This distinction is extremely important.

Your project has a **very small application layer**.

According to the Codex analysis, there is only **one actual application source file**:

```text id="of1s76"
lambda_function.py
```

There aren't many backend services, controllers, React components, databases, agents, etc. Codex found no additional application services or helper modules to trace. :chatgpt-content-reference{index="1"}

At the simplest level, your Python code does approximately this:

```text id="1szk08"
Receive question
      ↓
Take the prompt
      ↓
Call Amazon Bedrock
      ↓
Bedrock performs retrieval + generation
      ↓
Get generated answer
      ↓
Return answer
```

So **your Lambda is mainly the bridge between the user/request and Amazon Bedrock**.

That's an important mental model.

---

## Where does the “AI” happen?

Not primarily inside your Python code.

Your Python code isn't implementing its own LLM.

It isn't training a model.

It isn't calculating embeddings itself.

It isn't implementing its own vector-search algorithm.

Instead, your code calls Amazon Bedrock's:

```text id="3eokb2"
retrieve_and_generate(...)
```

The project passes the learner's question to a configured **Bedrock Knowledge Base** and selects a Claude inference profile for generation. :chatgpt-content-reference{index="2"}

This means AWS is doing much of the heavy work for you.

Conceptually:

```text id="c5phkk"
Your Python/Lambda
        │
        │ "Here is the learner's question"
        ▼
Amazon Bedrock Knowledge Base
        │
        ├── retrieve relevant knowledge
        │
        └── generate an answer
        │
        ▼
Your Lambda
        │
        ▼
Return answer
```

We'll study exactly how this works later. For now, understand the boundary:

> **Your application integrates with a managed AWS AI/RAG service rather than implementing the whole RAG system itself.**

---

## Where do the PDFs fit?

This is another important piece.

Your project contains documents such as EC2, S3, Lambda, ECS and EBS material.

The documented architecture intends those PDFs to become the **knowledge source**.

Conceptually:

```text id="h04opj"
AWS PDFs
   ↓
Amazon S3
   ↓
Bedrock Knowledge Base ingestion
   ↓
Documents processed/chunked
   ↓
Embeddings
   ↓
Vector store
   ↓
Searchable knowledge
```

The project documentation describes **Amazon Titan embeddings** and **OpenSearch Serverless** for this part of the architecture. :chatgpt-content-reference{index="3"}

But here's something I want you to learn very early:

### Don't say all of that is implemented by your Python code.

It isn't.

Your Lambda doesn't read the PDFs itself.

It doesn't call S3 to download them.

It doesn't manually split them into chunks.

It doesn't manually create embeddings.

It doesn't directly query OpenSearch.

Instead, the application calls Bedrock's managed `RetrieveAndGenerate` operation. The Codex analysis specifically found that query embedding, similarity search, context assembly and document ranking are not implemented in your application code. :chatgpt-content-reference{index="4"}

That's actually an excellent concept for you to understand for interviews:

**Application responsibility vs managed AWS service responsibility.**

---

## So what is the architecture at a high level?

There are really **two flows** you eventually need to understand.

### Flow A — Preparing the knowledge

This happens before the learner asks questions.

```text id="yxu7gr"
AWS learning PDFs
        ↓
       S3
        ↓
Bedrock Knowledge Base
        ↓
Documents processed/chunked
        ↓
Embeddings
        ↓
OpenSearch Serverless
        ↓
Searchable knowledge
```

Your repository documents this as a **manual ingestion process**: upload PDFs to S3, configure the Knowledge Base/vector store, and run a sync. There is no automated ingestion script or upload trigger in the current project. :chatgpt-content-reference{index="5"}

We'll later call this the **ingestion flow**.

### Flow B — Asking a question

Once knowledge is available:

```text id="u7u4o4"
Learner
   ↓
Question
   ↓
API Gateway        ← documented
   ↓
AWS Lambda         ← application code
   ↓
Bedrock Knowledge Base
   ↓
Retrieve relevant knowledge
   ↓
Claude generates answer
   ↓
Lambda
   ↓
Answer
```

We'll later call this the **query/request flow**.

Understanding the difference between **ingestion** and **querying** is going to be very important when we study RAG.

---

## Why do we call this RAG?

You don't need to fully learn RAG yet, but I want the basic idea in your mind.

**RAG = Retrieval-Augmented Generation.**

Break the name apart:

```text id="6wt2um"
Retrieval
    ↓
Find relevant information

Augmented
    ↓
Give that information as context

Generation
    ↓
AI generates an answer using that context
```

So instead of simply asking an LLM:

> “Tell me about EC2.”

the idea is closer to:

```text id="4d7i9h"
User question
      ↓
Find relevant information
from the knowledge base
      ↓
Provide relevant information
to the model
      ↓
Model generates answer
based on that information
```

And importantly, your Codex analysis found that this project **really does invoke a retrieval-and-generation API**, so describing the integration as RAG is justified. :chatgpt-content-reference{index="6"}

We'll learn RAG properly in `07-RAG-Fundamentals.md`.

---

## Is this really an “eLearning App”?

This is where you need to be careful.

The **use case is eLearning**.

But the implemented application is not a full LMS like:

```text id="2mj5a1"
Login
Courses
Lessons
Videos
Quizzes
Student profile
Progress tracking
Certificates
Admin dashboard
        +
AI assistant
```

Your current project doesn't implement those things.

Codex found no web/mobile interface, registration/login, course catalog, enrollment, progress tracking, quizzes, grading, user-facing document uploads, or conversation-history management. :chatgpt-content-reference{index="7"}

So a more technically accurate description is:

> **A serverless AWS document-question-answering prototype for AWS learning material using Amazon Bedrock Knowledge Bases.**

That's much more defensible than saying:

> “I developed a complete AI eLearning platform.”

We want you to be confident **without exaggerating the project**.

---

## One more important thing: this project has weaknesses

That's okay—in fact, we're going to use them for learning.

Codex found several meaningful issues, including incomplete source PDFs, inconsistent API Gateway request mapping, no input validation, no explicit exception handling, discarded citations/session IDs, hardcoded/conflicting configuration, no automated tests or RAG evaluation, and no verified live AWS deployment. :chatgpt-content-reference{index="8"}

Those problems will eventually help you answer stronger interview questions such as:

> “What challenges did you face?”

> “What would you improve?”

> “How would you make this production-ready?”

> “How would you evaluate your RAG system?”

> “What happens if Bedrock fails?”

> “How would you secure the API?”

But we are **not learning those yet**.

---

## The picture I want in your mind right now

For now, think about your entire project as:

```text id="57j8ql"
             AWS LEARNING DOCUMENTS
                     │
                     ▼
                    S3
                     │
                     ▼
             BEDROCK KNOWLEDGE BASE
                     │
              searchable knowledge
                     │
                     │
Learner              │
   │                 │
   │ Question        │
   ▼                 │
API Gateway          │
   │                 │
   ▼                 │
Lambda ──────────────┘
   │
   │ RetrieveAndGenerate
   ▼
Bedrock
   │
   │ retrieve relevant knowledge
   │ +
   │ generate answer
   ▼
Lambda
   │
   ▼
Answer to learner
```

But remember our evidence rule:

**Lambda → Bedrock `RetrieveAndGenerate` is implemented in the code.**

The wider S3 → Knowledge Base → embeddings → OpenSearch setup is **documented/intended**, while its actual deployed configuration and current live state were **not verified**. :chatgpt-content-reference{index="9"}

That distinction will stay with us throughout the project.

### Don't move to Question 2 yet.

For `01-Project-Overview.md`, our next step should still be about the **same project overview**. I want you first to explain to me, in your own words:

> **“What is this project, and what happens when a learner asks an AWS question?”**

Don't try to sound like an interviewer. Explain it to me like you're explaining the project to a friend. I will check your understanding and correct it with you.