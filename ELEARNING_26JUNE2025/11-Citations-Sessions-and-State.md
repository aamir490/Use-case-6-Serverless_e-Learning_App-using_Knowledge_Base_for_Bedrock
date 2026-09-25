# `11-Citations-Sessions-and-State.md`

![Citations-Sessions-and-State](images\citation-and-state-in-rag.png)

This file is important because your application can successfully generate an answer, but there are three separate questions:

**Where did the answer come from?** → **Citations**  
**Can Bedrock continue a related interaction?** → **Session**  
**Does your application remember users/conversations?** → **State**

Your current implementation extracts only:

```python
response["output"]["text"]
```

and does **not expose citations or preserve/reuse session information**. There is also no application database for conversation history. :chatgpt-content-reference{index="0"}

---

## Question 1: What are citations in a RAG application?

A citation tells us **which retrieved source information supports an answer**.

Imagine the learner asks:

```text
"What is Amazon EC2?"
```

RAG retrieves information from an EC2 document and generates:

```text
"Amazon EC2 provides scalable compute capacity..."
```

A richer response could conceptually contain:

```text
Answer
  │
  ├── "Amazon EC2 provides scalable..."
  │
  └── Citation
       └── Source information from EC2 document
```

So instead of only saying:

> “Here is the answer.”

we can potentially also communicate:

> “Here is the source evidence associated with the answer.”

This is especially useful for RAG because the user may want to verify the generated answer against the retrieved source.

---

# Question 2: Why are citations important?

Imagine two answers:

### Without citations

```text
Q: What is Amazon EC2?

A: Amazon EC2 provides scalable
compute capacity in AWS.
```

The learner might ask:

> “Where did this information come from?”

### With source attribution

Conceptually:

```text
Answer:
Amazon EC2 provides scalable
compute capacity...

Source:
EC2 learning document
```

This can improve:

**traceability**, **verification**, **debugging**, and **user trust**.

For developers, citations can also help answer:

```text
Did retrieval find the correct document?

Which source supported this answer?

Did the model answer using relevant evidence?
```

So citations are useful not only for users but also when evaluating a RAG system.

---

# Question 3: Does your current project return citations?

**No.**

This is the most important project-specific fact.

Your Lambda gets a response from Bedrock and extracts:

```python
response["output"]["text"]
```

Conceptually:

```text
Bedrock Response
│
├── output.text ───────────────→ Lambda keeps this ✓
│
├── citations ────────────────→ discarded ✗
│
└── session information ──────→ not preserved/reused ✗
```

Codex explicitly identified this behavior. :chatgpt-content-reference{index="1"}

Therefore, don't say in an interview:

> ❌ “My application displays citations for every generated answer.”

It currently doesn't.

A correct statement is:

> “Bedrock can return citation-related information from `RetrieveAndGenerate`, but my current Lambda only extracts `output.text`, so citations aren't exposed to the client.”

---

# Question 4: How would citations improve your eLearning application?

Think about your actual use case.

A learner asks:

```text
"What is the difference between
EC2 instance types?"
```

Your application returns an answer.

For an educational system, it could be useful to also provide:

```text
ANSWER

"EC2 provides multiple instance families..."


SOURCES

EC2 learning document
Relevant retrieved section
```

Then the learner could:

```text
Read answer
    ↓
Check supporting source
    ↓
Study original material
```

This is particularly useful because RAG does **not guarantee correctness**.

So citations could become an important **V2 improvement**.

Codex also identified exposing citations as a medium-priority improvement. :chatgpt-content-reference{index="2"}

---

# Question 5: What is a session?

Now forget citations temporarily.

Suppose you ask:

```text
Question 1:
"What is Amazon EC2?"
```

Then:

```text
Question 2:
"What are its main benefits?"
```

What does:

```text
"its"
```

refer to?

**Amazon EC2.**

For a system to support this kind of follow-up interaction, some form of conversational continuity is needed.

Conceptually:

```text
Session

Question 1
"What is EC2?"
     ↓
Answer 1
     ↓
Question 2
"What are its benefits?"
     ↓
Answer 2
```

The related requests need appropriate conversational context.

---

# Question 6: Does your current application support multi-turn conversation?

At the application level, **no implemented multi-turn continuity was found**.

Your current application behaves more like:

```text
REQUEST 1

"What is EC2?"
     ↓
Lambda
     ↓
Bedrock
     ↓
Answer
```

Then:

```text
REQUEST 2

"What are its benefits?"
     ↓
Lambda
     ↓
Bedrock
```

Your application doesn't maintain a conversation-history database or reuse the Bedrock session information returned from the earlier request. :chatgpt-content-reference{index="3"}

So don't describe the current project as:

> ❌ “A conversational chatbot with persistent memory.”

A more accurate description is:

> **A stateless document-Q&A application for individual questions.**

---

# Question 7: What is the Bedrock session ID?

Your Codex analysis found an especially important correction to your old project documentation.

Bedrock can return session information as part of the `RetrieveAndGenerate` interaction.

Conceptually:

```text
First request
     ↓
RetrieveAndGenerate
     ↓
Bedrock creates/returns session information
     ↓
Application preserves it
     ↓
Related request can reuse appropriate session information
```

However, your current application doesn't preserve/reuse it. :chatgpt-content-reference{index="4"}

Your old interview notes apparently suggested generating an arbitrary UUID yourself.

Codex identified that advice as incorrect for this workflow: the relevant Bedrock-generated session identifier should be reused rather than pretending an arbitrary application UUID is the Bedrock session. :chatgpt-content-reference{index="5"}

This is a very useful correction to remember.

---

# Question 8: What is state?

**State is information that persists across interactions.**

Suppose:

```text
User: Aamir

Question 1:
"What is EC2?"

Question 2:
"Explain it more simply."

Question 3:
"Now compare it with Lambda."
```

Potential state could include:

```text
User identity
Conversation ID
Previous questions
Previous answers
Session information
User preferences
Feedback
```

Without persistent state:

```text
Request
   ↓
Process
   ↓
Response
   ↓
Finished
```

The next request doesn't automatically inherit application-managed memory from the previous one.

---

# Question 9: Is Lambda stateless?

For your application design, think of the Lambda handler as **stateless application processing**.

Your Lambda:

```text
Receives event
      ↓
Processes question
      ↓
Calls Bedrock
      ↓
Returns response
```

There is no application database where it stores:

```text
User conversation
Question history
Answer history
User preferences
Session mapping
```

Codex found no application database or local persistence for these things. :chatgpt-content-reference{index="6"}

### Important nuance

Your Boto3 client is created outside the handler and may be reused across warm Lambda invocations.

But:

> **Boto3 client reuse is NOT conversation memory.**

These are completely different concepts.

```text
Reusable Boto3 client
        ≠
Conversation state
```

The module-level client exists for AWS SDK reuse; it doesn't mean the application remembers previous questions. :chatgpt-content-reference{index="7"}

---

# Question 10: Where would we store state if we wanted conversation history?

Your **current repository does not implement this**, so the following is a production-design example rather than a description of current behavior.

We could potentially introduce persistent storage:

```text
User
 ↓
API Gateway
 ↓
Lambda
 ↓
Conversation / Session Store
 ↓
Bedrock
```

For example, a design might persist:

```text
Conversation ID
      ↓
User ID
      ↓
Bedrock session reference
      ↓
Question/answer history
      ↓
Timestamps
```

An AWS database such as DynamoDB could be considered for a serverless design, depending on the requirements.

But don't say:

> ❌ “My current project uses DynamoDB.”

It doesn't.

Say:

> “The current version is stateless. Persistent conversation storage would be a V2 design decision.”

---

# Question 11: What is the difference between session and persistent memory?

This distinction matters.

A **session** helps maintain continuity across related interactions.

**Persistent application memory/state** means your application deliberately stores information somewhere durable.

Think:

```text
SESSION

Question 1
   ↓
Question 2
   ↓
Question 3

Related interaction continuity
```

versus:

```text
PERSISTENT STATE

Conversation
     ↓
Database
     ↓
Stored
     ↓
Can potentially be retrieved later
```

They can work together, but they're not automatically the same thing.

Your current application implements neither application-level conversation persistence nor reuse of returned Bedrock session information. :chatgpt-content-reference{index="8"}

---

# Question 12: Does OpenSearch store conversation memory?

**Not in your current project.**

This is another common confusion.

Your documented OpenSearch role is:

```text
Document Chunks
      ↓
Embeddings
      ↓
OpenSearch Serverless
      ↓
Vector retrieval
```

That's **knowledge retrieval storage**.

It is not currently:

```text
User questions
Previous answers
Conversation history
User profiles
```

So separate these concepts:

```text
OpenSearch Serverless
→ documented knowledge/vector retrieval


Conversation state
→ not implemented
```

Don't confuse **knowledge storage** with **conversation memory**.

---

# Question 13: What is the difference between knowledge and memory?

This is an excellent way to understand the architecture.

### Knowledge

Your AWS PDFs contain information such as:

```text
What is EC2?
What is S3?
How does Lambda work?
```

This belongs to the **Knowledge Base**.

```text
AWS PDFs
   ↓
Knowledge Base
   ↓
Vector retrieval
```

### Conversation memory

This would contain things like:

```text
User previously asked about EC2.

The previous answer discussed instance types.

Now the user asks:
"Which one is cheapest?"
```

That's **conversation context/state**.

So:

```text
KNOWLEDGE

"What does EC2 mean?"

          ≠

MEMORY

"What did this user ask previously?"
```

Your project implements/documentedly uses the first category, but doesn't implement persistent conversation memory.

---

# Question 14: What happens if Lambda is restarted?

This question tests whether you understand stateless serverless design.

You shouldn't rely on Lambda's local execution environment as durable conversation storage.

Conceptually:

```text
Invocation 1

Lambda Environment A
       ↓
Question
       ↓
Answer
```

Later AWS might reuse that environment—or might not.

```text
Invocation 2

Maybe Environment A
Maybe Environment B
```

Therefore, important persistent application state should not depend on:

```text
Python global variable
Lambda memory
/tmp alone
```

surviving forever.

For your project specifically, there is no persistent application conversation store anyway. :chatgpt-content-reference{index="9"}

---

# Question 15: What would a better V2 response look like?

Current application:

```text
Question
   ↓
Bedrock
   ↓
output.text
   ↓
User
```

A richer future design could conceptually return:

```json
{
  "answer": "Amazon EC2 provides scalable compute capacity...",
  "citations": [
    {
      "source": "EC2 learning document"
    }
  ],
  "conversationId": "..."
}
```

Again:

**This is not the current implementation.**

It's an example of how you might design V2.

Conceptually:

```text
                  V2

User Question
      ↓
Lambda
      ↓
RetrieveAndGenerate
      ↓
Bedrock Response
      │
      ├── Answer
      ├── Citation information
      └── Session information
      ↓
Application processes them
      ↓
Structured Response
```

And, if persistent conversation history is required:

```text
Lambda
   ↓
Persistent State Store
```

This aligns with Codex's recommendation to add citations and optionally add sessions/history rather than pretending they're already present. :chatgpt-content-reference{index="10"}

---

# Interview Question 1

## “Does your RAG application provide citations?”

A strong answer:

> “Bedrock's `RetrieveAndGenerate` response can include citation-related information, but my current Lambda only extracts `response['output']['text']`. So citations aren't currently exposed to the learner. One improvement I'd make is to process and return the citation information so users can trace generated answers back to supporting source material.”

---

# Interview Question 2

## “Does your application support conversational memory?”

> “The current implementation is stateless at the application level. It doesn't store conversation history in a database and doesn't preserve and reuse the Bedrock session information returned by `RetrieveAndGenerate`. So I wouldn't describe the current version as having multi-turn conversational memory.”

That answer is directly supported by the repository analysis. :chatgpt-content-reference{index="11"}

---

# Interview Question 3

## “What is the difference between a Knowledge Base and conversation memory?”

> “The Knowledge Base contains the external domain knowledge used for retrieval, such as the AWS learning PDFs in this project. Conversation memory is different—it represents information about previous user interactions, such as earlier questions and answers. My project has a documented Knowledge Base, but persistent conversation memory isn't implemented.”

---

# Interview Question 4

## “How would you add conversation history?”

Because this isn't currently implemented, phrase it as a design proposal:

> “I would first define whether I need short-lived conversational continuity, durable chat history, or both. I would preserve the appropriate Bedrock session information for related requests and, if persistent history were required, store conversation metadata and messages in a durable application data store. I would also define retention, access control and privacy requirements before storing user conversations.”

That's better than simply saying “I'll add DynamoDB,” because you're explaining the **requirement before the service**.

---

# Interview Question 5

## “Why are citations important in a RAG application?”

> “Citations help connect the generated answer back to retrieved source information. They're useful for user verification and also for debugging and evaluating whether the retrieval system selected appropriate evidence. They don't by themselves guarantee that the generated answer is correct, but they improve traceability.”

---

# The most important mental model

Remember these three separate concepts:

```text
             KNOWLEDGE

AWS PDFs
   ↓
Bedrock Knowledge Base
   ↓
Retrieved Information


             CITATIONS

Generated Answer
   ↓
Supporting source information
   ↓
Traceability


              STATE

User interaction
   ↓
Previous interaction information
   ↓
Conversation continuity
```

For your **current project**:

```text
Knowledge Base           ✓ Documented / integrated
RetrieveAndGenerate      ✓ Implemented call
Answer text              ✓ Returned

Citations to client      ✗ Not implemented
Session reuse            ✗ Not implemented
Conversation history     ✗ Not implemented
Persistent chat database ✗ Not implemented
```

The current state/session limitations are explicitly supported by the project analysis. :chatgpt-content-reference{index="12"}

## Five questions you should now be able to answer

1. **What is a citation and why is it useful in RAG?**
2. **Does your current Lambda return Bedrock citations?**
3. **What is a session, and does your application reuse the Bedrock session information?**
4. **What is the difference between a Knowledge Base and conversation memory?**
5. **If you wanted persistent conversation history, what would need to change in the architecture?**

Once these make sense, the next file is **`12-Security-and-IAM.md`**, where we should go deeper into **Lambda execution roles, Bedrock permissions, Knowledge Base service roles, least privilege, authentication, input security, prompt logging, and the security gaps actually present in your project**.