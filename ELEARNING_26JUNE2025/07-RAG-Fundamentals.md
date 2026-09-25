# `07-RAG-Fundamentals.md`

![RAG-Fundamentals](images\Rag.png)


Now we are reaching one of the **most important concepts in your project: RAG**.

Don't start by memorizing Bedrock, Titan, OpenSearch, or APIs. First understand **why RAG exists**.

Your project genuinely uses a RAG API integration because the Lambda calls Bedrock Knowledge Bases through `retrieve_and_generate()`. :chatgpt-content-reference{index="0"}

The diagram we created is useful for this section because it separates **ingestion/indexing** from **query time**.

---

## Question 7: What is RAG, why do we need it, and how does it work?

**RAG = Retrieval-Augmented Generation.**

Break the name into three words:

```text
Retrieval
   +
Augmented
   +
Generation
```

Let's understand each one.

## 1. First understand the problem

Imagine we have an LLM such as Claude.

You ask:

```text
"What information is inside my company's private PDF?"
```

But that PDF is your own document.

Claude cannot simply be assumed to know the contents of every private or project-specific document.

Conceptually:

```text
             Claude
                │
                │ Knows information from its
                │ model/training context
                │
                X
        Your private PDF
```

We therefore need some way of finding useful information from our documents and giving that information to the model when answering.

That's the basic problem RAG addresses.

---

# 2. What does Retrieval mean?

**Retrieval = finding relevant information.**

Imagine you have 100 pages of AWS documentation.

The user asks:

```text
"How can I get started with Amazon EC2?"
```

We don't necessarily want to send all 100 pages to Claude.

Instead, the system searches for the pieces most relevant to the question.

For example:

```text
100 pages of documents

        ↓ SEARCH

Chunk 7
"Amazon EC2 provides scalable
compute capacity..."

Chunk 21
"To launch an EC2 instance..."

Chunk 35
"EC2 instances can be configured..."
```

Those relevant pieces are **retrieved**.

So:

> **Retrieval = finding information relevant to the user's question from the knowledge source.**

---

# 3. What does Augmented mean?

This word often causes confusion.

**Augment means add or enhance.**

We have:

```text
User Question
```

Then retrieval gives us:

```text
Relevant Information
```

We combine the idea of:

```text
User Question
       +
Retrieved Context
```

and provide that context to the generation process.

For example:

```text
Question:

"How can I get started with Amazon EC2?"


Retrieved Context:

"Amazon EC2 provides scalable compute
capacity in the AWS Cloud..."

"To get started, launch an EC2 instance..."
```

The model now has additional information relevant to the question.

That's the **A** in RAG.

---

# 4. What does Generation mean?

Now an LLM uses the question and retrieved context to produce a natural-language answer.

Conceptually:

```text
Question
   +
Relevant Context
       ↓
      LLM
       ↓
Generated Answer
```

In your project's configured generation path, that role is performed using a Claude inference profile. :chatgpt-content-reference{index="1"}

So:

**Generation = the LLM creates the final response.**

---

# 5. Put R + A + G together

Now the name becomes easy:

```text
RETRIEVAL
Find relevant information
        ↓
AUGMENTED
Give that information as context
        ↓
GENERATION
LLM generates the answer
```

Therefore:

> **RAG is a technique where relevant information is retrieved from an external knowledge source and supplied as context to an LLM so it can generate an answer using that information.**

That's the fundamental idea.

---

# 6. Why not just ask Claude directly?

Consider two approaches.

### Without RAG

```text
User Question
      ↓
     LLM
      ↓
Answer
```

The model answers based on the information available to it through the model and request context.

But suppose your question is about:

```text
Company policies
Internal documentation
Project documentation
Product manuals
Your own PDFs
Recent knowledge-base content
```

The model shouldn't be assumed to already know those documents.

### With RAG

```text
             Your Documents
                   │
                   ▼
            Knowledge Base
                   │
                   │ retrieve
                   ▼
User Question → Relevant Information
                   │
                   ▼
                  LLM
                   │
                   ▼
                Answer
```

Now the application can use **your external knowledge source** when generating the answer.

---

# 7. Does RAG train the LLM?

**No.**

This is a very important interview concept.

Suppose you upload seven PDFs to your knowledge-base data source.

That does **not** mean:

```text
PDFs
 ↓
Train Claude
 ↓
New Claude model
```

RAG is different.

Conceptually:

```text
PDFs
 ↓
Process and index knowledge
 ↓
Retrieve relevant information when needed
 ↓
Give context to existing LLM
 ↓
Generate answer
```

The underlying model is not being retrained simply because your documents are added to the RAG system.

Your project analysis specifically found **no model training or fine-tuning pipeline**. :chatgpt-content-reference{index="2"}

So if an interviewer asks:

**“Did you train Claude on these AWS PDFs?”**

Your answer is:

> “No. This is RAG, not model training or fine-tuning. The documents are used as an external knowledge source. Relevant information is retrieved at query time and provided as context for generation.”

---

# 8. But how can we search PDFs intelligently?

Now we reach the next problem.

Suppose the user asks:

```text
"How do I create a virtual machine on AWS?"
```

But your PDF says:

```text
"Launch an Amazon EC2 instance."
```

The words aren't exactly the same.

A basic keyword search might struggle in some situations because:

```text
virtual machine
```

and:

```text
EC2 instance
```

are different words but related concepts.

This is why RAG systems often use **embeddings and vector search** for semantic retrieval.

---

# 9. What is an embedding?

For now, don't worry about the mathematics.

Think:

```text
Text
 ↓
Embedding Model
 ↓
Numbers representing aspects of meaning
```

For example:

```text
"Amazon EC2 provides compute capacity"

            ↓

      Embedding Model

            ↓

[0.12, -0.43, 0.89, ...]
```

This numerical representation is called an **embedding/vector**.

Another piece of text gets another vector.

```text
"Launch a virtual server"

            ↓

      Embedding Model

            ↓

[0.11, -0.40, 0.85, ...]
```

If two pieces of text are semantically related, their vectors can be close according to the retrieval system's similarity measure.

We'll go much deeper into this in:

`10-Embeddings-Chunking-and-Vector-Search.md`

For now remember:

> **Embeddings help represent text in a numerical form that supports semantic retrieval.**

---

# 10. Why do we need chunking?

Imagine uploading a 100-page PDF.

Should we represent the entire 100-page PDF as one giant retrieval unit?

Usually, RAG pipelines divide documents into smaller pieces called **chunks**.

Conceptually:

```text
Large PDF

   ↓

Chunk 1
"What is EC2..."

Chunk 2
"EC2 instance types..."

Chunk 3
"Launching an EC2 instance..."

Chunk 4
"EC2 security..."

...
```

Now if the user asks:

```text
"How do I launch EC2?"
```

the retrieval system can focus on relevant chunks rather than treating the entire PDF as one indivisible unit.

So:

> **Chunking = splitting documents into smaller units that can be indexed and retrieved.**

Your repository documents a Bedrock Knowledge Base ingestion process involving parsing/chunking, although the exact live chunking configuration was not verified. :chatgpt-content-reference{index="3"}

---

# 11. What is a vector store?

Now we have many chunks and their embeddings.

They need somewhere to be stored/searchable.

Conceptually:

```text
Chunk 1 → Vector [....]
Chunk 2 → Vector [....]
Chunk 3 → Vector [....]
Chunk 4 → Vector [....]
```

A vector store supports finding vectors relevant/similar to a query representation.

Your documented architecture uses:

**Amazon OpenSearch Serverless**

for this vector-store role. :chatgpt-content-reference{index="4"}

Again, the exact live OpenSearch configuration wasn't verified from the repository.

---

# 12. The two phases of RAG

This is extremely important.

RAG is easier to understand when you separate:

### Phase 1 — Ingestion / Indexing

and:

### Phase 2 — Query / Retrieval + Generation

They happen at different times.

---

## Phase 1 — Ingestion

This prepares your knowledge.

Your documented project flow is:

```text
AWS Learning PDFs
        ↓
       S3
        ↓
Bedrock Knowledge Base
        ↓
Document Processing
        ↓
     Chunking
        ↓
    Embeddings
        ↓
Vector Store
(OpenSearch Serverless)
```

After this process, the knowledge is prepared for retrieval.

Your project uses seven source PDFs, but Codex also found that several of those PDFs have incomplete or weak answer content. :chatgpt-content-reference{index="5"}

That's important because:

> **Good RAG cannot magically create good source knowledge from poor documents.**

---

# 13. Phase 2 — Query time

Now a learner asks:

```text
"How can I get started with Amazon EC2?"
```

Conceptually:

```text
User Question
      ↓
Represent/search the question
      ↓
Vector retrieval
      ↓
Find relevant chunks
      ↓
Retrieved Context
      ↓
Question + Context
      ↓
Claude
      ↓
Generated Answer
```

In your application, however, you did **not manually code every one of these steps**.

Instead:

```text
Lambda
   ↓
retrieve_and_generate()
   ↓
Amazon Bedrock Knowledge Base
```

Bedrock manages the RAG operation for your application. :chatgpt-content-reference{index="6"}

---

# 14. RAG in YOUR project

Now connect the general concept to your actual architecture.

### Knowledge preparation — documented

```text
7 AWS PDFs
     ↓
Amazon S3
     ↓
Bedrock Knowledge Base
     ↓
Chunking
     ↓
Titan Embeddings
     ↓
OpenSearch Serverless
```

### User question — code-backed from Lambda onward

```text
Learner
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
Relevant knowledge + Claude generation
   ↓
Generated answer
   ↓
Lambda
   ↓
Learner
```

The Lambda → Bedrock `RetrieveAndGenerate` integration is implemented. The exact deployed S3/Titan/OpenSearch ingestion configuration remains unverified from the repository. :chatgpt-content-reference{index="7"}

---

# 15. Does RAG eliminate hallucinations?

**No.**

This is particularly important because your existing project documentation makes stronger claims than the implementation can support.

RAG can provide relevant external context and can help produce more grounded answers, but it does **not guarantee that hallucinations disappear**.

Your own project can still have problems because of:

```text
Poor source documents
        ↓
Poor retrieval
        ↓
Irrelevant chunks
        ↓
LLM generation mistakes
        ↓
Incorrect answer
```

Codex specifically identified “eliminates hallucinations” as an unsupported claim in the existing project documentation. :chatgpt-content-reference{index="8"}

So in an interview, prefer:

> “RAG helps ground the model's response using retrieved external knowledge and can reduce unsupported answers, but it doesn't guarantee correctness.”

That's much more technically defensible.

---

# 16. RAG vs Fine-Tuning

This is a common interview question.

| RAG | Fine-Tuning |
|---|---|
| Retrieves external information | Changes model behavior/parameters through training |
| Documents remain external knowledge | Training examples are used to adapt the model |
| Retrieves context at query time | Model is trained before inference |
| Good for knowledge that changes | Often useful for behavior/style/task adaptation |
| No model retraining required for document updates | Updating training usually requires another training process |

For **your project**:

```text
RAG ✓
Fine-tuning ✗
```

Codex found no training/fine-tuning pipeline. :chatgpt-content-reference{index="9"}

---

# 17. RAG vs normal LLM call

Remember this visually:

```text
NORMAL LLM

Question
   ↓
LLM
   ↓
Answer
```

versus:

```text
RAG

Question
   ↓
Retrieve relevant external knowledge
   ↓
Question + retrieved context
   ↓
LLM
   ↓
Answer
```

The important extra step is:

**Retrieval.**

---

# 18. One complete example

Suppose your source PDF contains:

```text
Amazon EC2 provides scalable compute
capacity in the AWS Cloud.

Users can launch EC2 instances and
choose instance types based on their
workload requirements.
```

The learner asks:

```text
"What AWS service can I use for
scalable compute?"
```

The RAG process conceptually does:

```text
QUESTION

"What AWS service can I use
for scalable compute?"

        ↓

RETRIEVAL

Search indexed document chunks

        ↓

RELEVANT CHUNK

"Amazon EC2 provides scalable
compute capacity in the AWS Cloud."

        ↓

AUGMENT

Question
+
Retrieved EC2 information

        ↓

GENERATE

Claude

        ↓

ANSWER

"Amazon EC2 provides scalable
compute capacity in AWS..."
```

That simple example contains the entire idea behind RAG.

---

# 19. What your RAG implementation does NOT currently control

Your Lambda doesn't explicitly configure things such as:

```text
retrieval result count
metadata filters
reranker
search strategy
quality threshold
custom generation prompt
temperature
token limit
custom abstention logic
```

Codex found these controls aren't explicitly implemented in the current Lambda request. :chatgpt-content-reference{index="10"}

This becomes important later when we ask:

> “How would you improve retrieval quality?”

That's where production RAG engineering becomes much deeper than simply calling `RetrieveAndGenerate`.

---

# Interview Question

## “What is RAG, and how did you implement RAG in your project?”

A strong answer based on your project:

> “RAG stands for Retrieval-Augmented Generation. Instead of relying only on the LLM's existing knowledge, RAG retrieves relevant information from an external knowledge source and provides that information as context when generating the answer.
>
> In my project, AWS learning PDFs are documented as being stored in S3 and connected to an Amazon Bedrock Knowledge Base. The ingestion process prepares the documents for semantic retrieval using chunking, embeddings, and a vector store, with Titan embeddings and OpenSearch Serverless documented for those roles.
>
> At query time, my Python Lambda receives the learner's question and uses Boto3 to call Bedrock's `RetrieveAndGenerate` API. Bedrock handles the managed retrieval and generation process using the configured Knowledge Base and Claude inference profile.
>
> I didn't manually implement vector search inside Lambda. I used Bedrock Knowledge Bases as the managed RAG layer.”

That matches what Codex could actually verify about your implementation and documented architecture. :chatgpt-content-reference{index="11"}

---

## The one picture to keep in your mind

```text
              RAG

     ┌──── INGESTION ────┐

PDFs
 ↓
Chunk
 ↓
Embedding
 ↓
Vector Store
 ↓
Searchable Knowledge


      ┌──── QUERY ───────┐

User Question
 ↓
Retrieve relevant chunks
 ↓
Question + Context
 ↓
LLM
 ↓
Answer
```

If you understand those **two flows**, you understand the foundation of RAG.

### Your understanding check

Before moving to `08-Bedrock-Knowledge-Bases-and-RetrieveAndGenerate.md`, answer these three questions in your own words:

1. **What does R-A-G stand for, and what does each word mean?**
2. **What is the difference between ingestion time and query time?**
3. **Why doesn't uploading PDFs to a Knowledge Base mean that we trained Claude?**

Don't worry about perfect English. Explain what you understand, and I'll correct the technical understanding first.

---
---
---
---

# `07-RAG-Fundamentals.md`

Yes. For this file, these **10 questions and answers** will give you a strong RAG foundation and also prepare you for interviews. I’ll keep them connected to your actual eLearning project.

---

## Question 1: What is RAG?

**Answer:**

RAG stands for **Retrieval-Augmented Generation**.

It is an approach where an application first **retrieves relevant information from an external knowledge source** and then gives that information to an LLM as context for generating an answer.

The basic flow is:

```text
User Question
      ↓
Retrieve relevant information
      ↓
Question + Retrieved Context
      ↓
LLM
      ↓
Generated Answer
```

In simple words:

> **RAG = Search for useful information first, then use an LLM to answer using that information.**

In your project, the Lambda calls Amazon Bedrock Knowledge Bases using `RetrieveAndGenerate`, so this is genuinely a RAG integration. :chatgpt-content-reference{index="0"}

---

## Question 2: Why do we need RAG?

**Answer:**

An LLM should not be assumed to know the contents of your private, company-specific, project-specific, or newly updated documents.

For example, imagine your company has:

```text
company-policy.pdf
product-manual.pdf
internal-procedures.pdf
```

Instead of expecting the LLM to already know these documents, RAG allows the application to retrieve relevant information from them.

```text
Without RAG

Question
   ↓
LLM
   ↓
Answer


With RAG

Question
   ↓
Your Knowledge Base
   ↓
Relevant Information
   ↓
LLM
   ↓
Answer
```

RAG therefore lets an application use **external knowledge at query time** without retraining the LLM.

---

## Question 3: What are the three parts of RAG?

**Answer:**

Break the name into three pieces:

### Retrieval

Find information relevant to the user's question.

```text
Question
"What is EC2?"
      ↓
Search Knowledge Base
      ↓
Relevant EC2 information
```

### Augmentation

Add the retrieved information as context for the generation process.

```text
Question
+
Retrieved Context
```

### Generation

The LLM uses that context to generate the final answer.

```text
Question + Context
       ↓
      LLM
       ↓
     Answer
```

Therefore:

```text
Retrieve
   ↓
Augment
   ↓
Generate
```

---

## Question 4: What are ingestion time and query time in RAG?

**Answer:**

RAG can be understood as **two major phases**.

### Phase 1 — Ingestion / Indexing

This prepares the documents.

```text
Documents
    ↓
Chunking
    ↓
Embeddings
    ↓
Vector Store
```

For your documented architecture:

```text
AWS PDFs
   ↓
Amazon S3
   ↓
Bedrock Knowledge Base
   ↓
Chunking
   ↓
Titan Embeddings
   ↓
OpenSearch Serverless
```

### Phase 2 — Query Time

This happens when the learner asks a question.

```text
Question
   ↓
Retrieve relevant chunks
   ↓
Use chunks as context
   ↓
Claude
   ↓
Answer
```

Your repository documents manual ingestion into the Knowledge Base, while your Lambda implements the query-time `RetrieveAndGenerate` call. :chatgpt-content-reference{index="1"}

**Easy way to remember:**

> **Ingestion prepares knowledge. Query time uses knowledge.**

---

## Question 5: What is chunking, and why is it important in RAG?

**Answer:**

**Chunking means splitting a large document into smaller pieces.**

Imagine a PDF has 100 pages.

Instead of treating the whole PDF as one giant block:

```text
100-page PDF
```

we can conceptually divide it:

```text
100-page PDF
      ↓
Chunk 1
Chunk 2
Chunk 3
Chunk 4
...
```

For example:

```text
Chunk 1:
"What is Amazon EC2?"

Chunk 2:
"EC2 instance types..."

Chunk 3:
"How to launch an EC2 instance..."

Chunk 4:
"EC2 security..."
```

If the learner asks:

> “How do I launch an EC2 instance?”

the retrieval system can find the relevant chunk instead of treating the entire PDF as one retrieval unit.

Your project's documentation describes document parsing and chunking, although the exact live chunking configuration wasn't verified. :chatgpt-content-reference{index="2"}

---

## Question 6: What are embeddings?

**Answer:**

An embedding is a **numerical vector representation of information such as text** that can be used for semantic comparison and retrieval.

For example:

```text
"Amazon EC2 provides compute capacity"

              ↓

       Embedding Model

              ↓

[0.12, -0.43, 0.89, ...]
```

Another sentence:

```text
"AWS virtual server"

        ↓

Embedding Model

        ↓

[0.11, -0.40, 0.85, ...]
```

The idea is that semantically related text can have vector representations that are close according to a similarity measure.

Your project's documentation describes **Amazon Titan embeddings**, but Codex found inconsistent references to Titan G1 and Titan V2, so the exact deployed embedding model is unverified. :chatgpt-content-reference{index="3"}

---

## Question 7: What is a vector store, and why do we need it?

**Answer:**

After document chunks are converted into vectors, the RAG system needs somewhere to store and search those representations.

That's the role of a **vector store**.

```text
Document

   ↓

Chunks

   ↓

Embeddings

   ↓

Vector Store
```

At query time, the system can search for vectors associated with content relevant to the user's question.

Your project's documented architecture uses:

**Amazon OpenSearch Serverless**

for the vector-store role. :chatgpt-content-reference{index="4"}

A useful interview sentence is:

> “The vector store allows the RAG system to retrieve document chunks that are semantically relevant to the user's query.”

---

## Question 8: What is the difference between RAG and fine-tuning?

**Answer:**

They solve different problems.

| RAG | Fine-Tuning |
|---|---|
| Uses external knowledge | Adapts a model through training |
| Retrieves information at query time | Training happens before inference |
| Documents remain outside the model | Training examples influence model parameters/behavior |
| Useful for document knowledge | Often useful for behavior/style/task adaptation |
| Documents can be re-indexed without retraining the LLM | Updating training generally requires another training process |

For example, in your project:

```text
AWS PDFs
    ↓
Knowledge Base
    ↓
Retrieve relevant information
    ↓
Claude
```

This does **not** mean:

```text
AWS PDFs
    ↓
Train Claude
    ↓
New Claude Model
```

Your project contains no model-training or fine-tuning pipeline. :chatgpt-content-reference{index="5"}

A strong interview answer is:

> “I didn't train Claude on the PDFs. I used RAG, where the documents remain an external knowledge source and relevant information is retrieved at query time.”

---

## Question 9: Does RAG completely eliminate hallucinations?

**Answer:**

**No.**

RAG can help ground an answer in retrieved external information, but it does **not guarantee correctness**.

For example:

```text
Poor document
      ↓
Poor chunk
      ↓
Poor retrieval
      ↓
Wrong/irrelevant context
      ↓
LLM
      ↓
Potentially poor answer
```

Even with good retrieval, generation can still contain mistakes.

This matters specifically for your project because Codex found that some of your source PDFs have incomplete answer content, and your existing documentation contains an unsupported claim that RAG “eliminates hallucinations.” :chatgpt-content-reference{index="6"} :chatgpt-content-reference{index="7"}

In an interview, say:

> “RAG helps ground responses using retrieved knowledge and can reduce unsupported answers, but it doesn't completely eliminate hallucinations.”

---

## Question 10: How is RAG implemented in your eLearning project?

**Answer:**

This is the most important project-specific question.

Your architecture has two sides.

### Document ingestion — documented architecture

```text
AWS Learning PDFs
        ↓
    Amazon S3
        ↓
Bedrock Knowledge Base
        ↓
     Chunking
        ↓
 Titan Embeddings
        ↓
OpenSearch Serverless
```

This prepares searchable knowledge.

### User query — Lambda integration

```text
Learner asks question
        ↓
   API Gateway
        ↓
   AWS Lambda
        ↓
      Boto3
        ↓
RetrieveAndGenerate
        ↓
Bedrock Knowledge Base
        ↓
Retrieve relevant knowledge
        +
Claude generation
        ↓
Generated Answer
        ↓
      Lambda
        ↓
     Learner
```

The important point is that you **did not manually implement the complete RAG pipeline inside Lambda**.

Your Lambda essentially does:

```text
prompt
  ↓
Boto3
  ↓
retrieve_and_generate()
  ↓
Bedrock
  ↓
response["output"]["text"]
```

Bedrock Knowledge Bases handles the managed retrieval-and-generation process. :chatgpt-content-reference{index="8"}

So a good interview answer is:

> “I implemented RAG using Amazon Bedrock Knowledge Bases. The documented ingestion architecture uses AWS learning PDFs in S3, document chunking, embeddings, and OpenSearch Serverless as the vector store. At query time, my Python Lambda uses Boto3 to call Bedrock's `RetrieveAndGenerate` API with the configured Knowledge Base and Claude inference profile. Bedrock performs the managed retrieval and generation, and Lambda returns the generated answer to the learner.”

---

# Quick Revision

Before an interview, remember this chain:

```text
                 RAG

        ┌── INGESTION ──┐

Documents
   ↓
Chunking
   ↓
Embeddings
   ↓
Vector Store


        ┌── QUERY TIME ──┐

Question
   ↓
Retrieval
   ↓
Relevant Chunks
   ↓
Question + Context
   ↓
LLM
   ↓
Answer
```

And for **your project specifically**:

```text
PDFs → S3 → Bedrock KB → Embeddings → OpenSearch

                         +

Question → Lambda → Boto3 → RetrieveAndGenerate
                              ↓
                         Bedrock KB
                              ↓
                    Retrieval + Claude
                              ↓
                            Answer
```

If you can explain these **10 questions in your own words**, you have the RAG fundamentals needed before we go deeper into **`08-Bedrock-Knowledge-Bases-and-RetrieveAndGenerate.md`**.