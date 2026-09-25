# `03-Application-Flow.md`

Now we move from **architecture** to **application flow**.

There is an important difference:

**Architecture** = what components exist and how they connect.  
**Application flow** = what actually happens, step by step, when the application receives a request.

For your project, the strongest code-backed application flow is:

```text
Input Event
   ↓
lambda_handler()
   ↓
Read event["prompt"]
   ↓
Call Bedrock RetrieveAndGenerate
   ↓
Bedrock Response
   ↓
Extract response["output"]["text"]
   ↓
Return Answer
```

That is the real application behavior Codex traced from your `lambda_function.py`. :chatgpt-content-reference{index="0"}

---

## Question 1: What happens when a user asks a question?

Let's understand this using a real example.

Suppose the learner asks:

> **“How can I get started with Amazon EC2?”**

### Step 1 — Lambda receives an event

Your Lambda handler is:

```text
lambda_handler(event, context)
```

The application expects the incoming event to contain a top-level `prompt`.

Conceptually:

```json
{
  "prompt": "How can I get started with Amazon EC2?"
}
```

The important point is:

> **Lambda does not receive “a question” magically. It receives an event containing the question.**

Your code expects specifically:

```text
event["prompt"]
```

Codex verified this behavior. :chatgpt-content-reference{index="1"}

---

## Step 2 — Lambda extracts the prompt

The handler reads the value of:

```text
event["prompt"]
```

So:

```text
event
  │
  └── prompt
        │
        ▼
"How can I get started with Amazon EC2?"
```

That becomes the `user_prompt`.

Very simply:

```text
Incoming event
      ↓
Extract "prompt"
      ↓
user_prompt
```

There is currently **no validation before this happens**.

For example, if the event were:

```json
{
  "name": "Aamir"
}
```

there is no `prompt`.

The analysis found that this produces:

```text
KeyError: 'prompt'
```

because the code directly accesses the dictionary key. :chatgpt-content-reference{index="2"}

We'll study that problem later in `13-Errors-and-Troubleshooting.md`.

---

## Step 3 — Lambda prepares the Bedrock request

Now Lambda has:

```text
user_prompt =
"How can I get started with Amazon EC2?"
```

It calls Bedrock's:

```text
retrieve_and_generate(...)
```

The request includes three especially important pieces conceptually:

```text
Question
+
Knowledge Base ID
+
Generation Model
```

Your inspected source uses Knowledge Base ID:

```text
BM8XRUDITH
```

and selects a Claude Haiku 4.5 inference profile as the generation target. :chatgpt-content-reference{index="3"}

So think:

```text
Lambda
   │
   │ Question
   │ Knowledge Base ID
   │ Model configuration
   ▼
Amazon Bedrock
```

---

## Step 4 — Bedrock handles retrieval and generation

This is where an important boundary exists.

Your Python application does **not** contain code like:

```text
create_embedding()
search_opensearch()
rank_documents()
build_context()
call_claude()
```

Instead, it makes one managed API call:

```text
retrieve_and_generate()
```

Conceptually Bedrock handles:

```text
User Question
      ↓
Retrieve relevant knowledge
      ↓
Use retrieved information as context
      ↓
Generate answer
      ↓
Return response
```

Codex specifically found that query embedding, similarity search, context assembly, prompt construction and document ranking are not implemented in your application code. :chatgpt-content-reference{index="4"}

This is one of the most important things to understand about your project.

---

## Step 5 — Bedrock returns a response

After retrieval and generation, Bedrock returns a response object.

That response can contain more than just the answer.

However, your current code only extracts:

```text
response["output"]["text"]
```

Conceptually:

```text
Bedrock response
│
├── output
│    └── text  ← your code keeps this
│
├── citations  ← not returned by your application
│
└── session information ← not returned by your application
```

The current handler discards structured citations and session information. :chatgpt-content-reference{index="5"}

---

## Step 6 — Lambda returns the answer

Finally, the Lambda constructs a response containing:

```text
statusCode: 200
body: generated answer
```

So the code-backed flow finishes as:

```text
Bedrock
   ↓
response["output"]["text"]
   ↓
Lambda
   ↓
{
  statusCode: 200,
  body: answer
}
```

Codex verified that the handler returns `200` after successfully extracting the generated answer. :chatgpt-content-reference{index="6"}

---

# Complete application flow

Now connect everything:

```text
User asks:

"How can I get started with Amazon EC2?"

                ↓

        [API Gateway]
          documented

                ↓

Event reaches Lambda

{
 "prompt": "How can I get started with Amazon EC2?"
}

                ↓

lambda_handler(event, context)

                ↓

user_prompt = event["prompt"]

                ↓

retrieve_and_generate(
   question,
   knowledgeBaseId,
   modelArn
)

                ↓

       Amazon Bedrock

                ↓

Retrieve relevant knowledge

                ↓

Generate answer using context

                ↓

Bedrock response

                ↓

response["output"]["text"]

                ↓

Lambda returns answer

                ↓

          [API Gateway]

                ↓

              User
```

The brackets around API Gateway are intentional in our learning notes: API Gateway is part of the **documented surrounding architecture**, whereas the Lambda → Bedrock behavior is directly backed by application code. :chatgpt-content-reference{index="7"}

---

## Interview Question

**Interviewer: “Can you explain the end-to-end application flow when a user asks a question?”**

A good answer is:

> “When a learner submits an AWS-related question, the documented API Gateway layer passes the request to my Python Lambda function. The Lambda expects the question in a top-level `prompt` field.
>
> The Lambda extracts that prompt and calls Amazon Bedrock's `RetrieveAndGenerate` API using a configured Knowledge Base ID and Claude inference profile.
>
> Bedrock handles the managed RAG process by retrieving relevant information from the Knowledge Base and using that context to generate an answer.
>
> Bedrock returns the response to Lambda. My Lambda currently extracts only `output.text` and returns that generated answer to the client.
>
> An important point is that my Lambda does not directly perform embedding generation or query OpenSearch. Those retrieval operations are delegated to the Bedrock Knowledge Base.”

That answer directly matches the application flow Codex traced. :chatgpt-content-reference{index="8"}

## Your turn

Don't memorize the interview answer yet.

Imagine I'm interviewing you:

**“Aamir, a learner asks ‘How can I get started with Amazon EC2?’ Walk me through exactly what happens from the moment the request enters your application until the learner receives the answer.”**

Explain it in your own words. I'll correct your answer, and then we'll continue with **Question 2 inside `03-Application-Flow.md`**.