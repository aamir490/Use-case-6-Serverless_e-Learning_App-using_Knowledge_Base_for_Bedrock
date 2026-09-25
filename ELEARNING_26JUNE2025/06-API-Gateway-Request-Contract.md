# `06-API-Gateway-Request-Contract.md`

## Question 6: How does API Gateway send the user's request to Lambda, and what problem exists in the current request contract?

This section is important because Codex found a **real mismatch** in your project between the API Gateway documentation and what the Lambda code expects.

Your Lambda expects:

```python
event["prompt"]
```

So Lambda needs an event shaped like:

```json
{
  "prompt": "What is Amazon EC2?"
}
```

But the documented API Gateway mapping and request examples don't consistently produce that structure. :chatgpt-content-reference{index="0"}

---

## 1. First: What is an API contract?

Before understanding the problem, understand this term.

An **API contract** is an agreement about:

> **What request format does the API accept, and what response format does it return?**

For example, we could define the contract as:

```text
POST /query

Request:
{
  "prompt": "What is Amazon EC2?"
}

Response:
{
  "answer": "Amazon EC2 is..."
}
```

Then everybody knows:

```text
Client knows what to send
          ↓
API Gateway knows what to accept
          ↓
Lambda knows what to read
```

All three must agree.

---

# 2. What does Lambda expect?

Your Lambda code expects:

```python
event["prompt"]
```

That means Lambda expects:

```json
{
  "prompt": "What is Amazon EC2?"
}
```

Think of it like:

```text
event
 │
 └── prompt
       │
       ▼
"What is Amazon EC2?"
```

If that structure exists:

```python
event["prompt"]
```

works.

If it doesn't exist, your current code can fail with:

```text
KeyError: 'prompt'
```

Codex reproduced this behavior during its diagnostic checks. :chatgpt-content-reference{index="1"}

---

# 3. Where does API Gateway come into this?

The documented architecture is:

```text
User / Client
      ↓
API Gateway
      ↓
Lambda
```

API Gateway receives an HTTP request.

For example:

```text
POST /query
```

Then API Gateway needs to pass the user's question to Lambda in the format Lambda understands.

Ideally:

```text
Client

POST /query

{
  "prompt": "What is EC2?"
}

        ↓

API Gateway

        ↓

Lambda Event

{
  "prompt": "What is EC2?"
}

        ↓

event["prompt"]

        ↓

Works ✓
```

---

# 4. What is the problem in your current project?

This is where Codex found something important.

Your documentation contains examples where the client sends:

```json
{
  "prompt": "What is Amazon EC2?"
}
```

That is a **JSON request body**.

But the documented API Gateway mapping uses:

```text
$input.params('prompt')
```

Codex identified that as reading a request **parameter**, rather than extracting the `prompt` field from that JSON body. :chatgpt-content-reference{index="2"}

So you potentially have:

```text
CLIENT

JSON Body:
{
 "prompt": "What is EC2?"
}

        ↓

API Gateway mapping

$input.params('prompt')

        ↓

Looking for a request parameter

        ↓

Mismatch
```

This is the core issue.

---

# 5. Body vs parameter

You should understand this distinction.

### Request body

Example:

```json
{
  "prompt": "What is EC2?"
}
```

The data is inside the HTTP request body.

Conceptually:

```text
POST /query

Body
 └── prompt = "What is EC2?"
```

### Request parameter

A parameter could instead be passed separately, for example conceptually:

```text
/query?prompt=What%20is%20EC2
```

Now:

```text
Query Parameter
       ↓
prompt = "What is EC2?"
```

These are **different locations in an HTTP request**.

Your documentation mixes these approaches. :chatgpt-content-reference{index="3"}

---

# 6. Why does this matter?

Because your Lambda expects:

```python
event["prompt"]
```

The complete chain has to agree:

```text
Client request format
        ↓
API Gateway transformation
        ↓
Lambda event structure
        ↓
Lambda code
```

Imagine:

```text
Client sends JSON body
        ↓
API Gateway looks for query parameter
        ↓
prompt isn't transformed correctly
        ↓
Lambda receives unexpected structure
        ↓
event["prompt"]
        ↓
ERROR
```

So even though:

- API Gateway exists in the design,
- Lambda code is valid Python,
- Bedrock integration is correct,

the application can still fail because the **interface between components doesn't agree**.

That's why API contracts matter.

---

# 7. Another common Lambda event shape

There is another important finding from your project analysis.

Your Lambda does **not** parse:

```python
event["body"]
```

Codex tested a proxy-style event and found the handler still looks directly for:

```python
event["prompt"]
```

and therefore fails if `prompt` exists only inside `body`. :chatgpt-content-reference{index="4"}

Conceptually, suppose Lambda receives:

```json
{
  "body": "{\"prompt\":\"What is EC2?\"}"
}
```

The prompt is here:

```text
event
  │
  └── body
       │
       └── prompt
```

But your code looks here:

```text
event
  │
  └── prompt   ← looking here
```

So the shapes don't match.

---

# 8. Two possible designs

This is useful for understanding, not something the repository currently implements.

You could design the interface in different ways.

### Design A — API Gateway transforms the request

```text
Client

{
 "prompt": "What is EC2?"
}

       ↓

API Gateway
transforms request

       ↓

Lambda receives

{
 "prompt": "What is EC2?"
}

       ↓

event["prompt"]
```

In this design, your existing Lambda shape can remain simple.

### Design B — Lambda handles the HTTP body

```text
Client

{
 "prompt": "What is EC2?"
}

       ↓

API Gateway

       ↓

Lambda receives

{
 "body": "{...}"
}

       ↓

Lambda parses body

       ↓

prompt
```

That would require different Lambda code.

Your current repository doesn't consistently establish one of these contracts end-to-end, which is the problem Codex identified. :chatgpt-content-reference{index="5"}

---

# 9. What should a production API contract look like?

Codex's production-improvement analysis recommends defining an **explicit API contract** rather than leaving this ambiguous. :chatgpt-content-reference{index="6"}

For example, conceptually:

```text
POST /query
Content-Type: application/json
```

Request:

```json
{
  "prompt": "What is Amazon EC2?"
}
```

Then validate:

```text
Does prompt exist?
      ↓
Is prompt a string?
      ↓
Is prompt empty?
      ↓
Is prompt within allowed size?
      ↓
YES
      ↓
Call Bedrock
```

And return a predictable response structure.

For example:

```json
{
  "answer": "Amazon EC2 is..."
}
```

Potentially a later version could also expose citations:

```json
{
  "answer": "Amazon EC2 is...",
  "citations": []
}
```

That's a **future design example**, not what your current handler returns.

---

# 10. Don't confuse API Gateway with Lambda

Another interview concept:

```text
API Gateway
      ↓
HTTP/API layer
```

versus:

```text
Lambda
      ↓
Application/compute layer
```

API Gateway's role is conceptually:

```text
HTTP Request
     ↓
API endpoint
     ↓
Request handling/transformation
     ↓
Invoke backend
```

Lambda's role in your project is:

```text
Receive event
     ↓
Read prompt
     ↓
Call Bedrock
     ↓
Return answer
```

So if an interviewer asks:

> **“Why do you need API Gateway if you already have Lambda?”**

Don't say they're doing the same thing.

They have different responsibilities.

---

# Complete request flow

The intended flow is:

```text
Learner
   │
   │ HTTP POST /query
   │
   │ {"prompt":"What is EC2?"}
   ▼
API Gateway
   │
   │ Transform/pass request
   ▼
Lambda
   │
   │ event["prompt"]
   ▼
Boto3
   │
   ▼
Bedrock RetrieveAndGenerate
   │
   ▼
Generated Answer
   │
   ▼
Lambda Response
   │
   ▼
API Gateway
   │
   ▼
Learner
```

But the current documentation has a mismatch at this point:

```text
JSON Body
    ↓
API Gateway mapping
    ↓
$input.params('prompt')
```

That mismatch should be described as a **current project limitation**, not hidden. :chatgpt-content-reference{index="7"}

# Interview Question

**Interviewer: “How does API Gateway integrate with your Lambda, and what request format does your Lambda expect?”**

A strong answer based on your actual project is:

> “API Gateway is the documented HTTP entry point for the application, and Lambda is the backend compute layer. My Lambda expects the user's question as a top-level `prompt` field in the event.
>
> One issue I identified while reviewing the implementation is that the API Gateway documentation isn't completely consistent with that contract. Some examples send the prompt in a JSON request body, while the documented VTL mapping uses `$input.params('prompt')`, which refers to request parameters.
>
> So one improvement I would make is to standardize the API contract. I would define one request format, validate it explicitly, and ensure API Gateway and Lambda use exactly the same structure.”

That answer is actually stronger than pretending the project has no problems: you can explain **what was built, identify the integration issue, and describe the engineering improvement**.

### Check your understanding

Suppose the client sends:

```json
{
  "prompt": "What is S3?"
}
```

but Lambda receives:

```json
{
  "body": "{\"prompt\":\"What is S3?\"}"
}
```

Your current Lambda executes:

```python
event["prompt"]
```

**What will happen, and why?**

Answer that in your own words before we move to **`07-RAG-Fundamentals.md`**.