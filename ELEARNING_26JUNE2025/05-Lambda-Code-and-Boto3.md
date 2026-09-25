# `05-Lambda-Code-and-Boto3.md`

## Question 5: How does the Lambda code work, and why is Boto3 used?

This is an important section because now we're moving from **architecture** into the **actual code** of your project.

Your project has only **one main application source file:**

```text
lambda_function.py
```

Codex found that this file contains the Lambda handler, creates the Bedrock client, reads the user's prompt, calls `retrieve_and_generate()`, extracts the answer, and returns it. :chatgpt-content-reference{index="0"}

---

## 1. First understand Lambda handler

Your function is:

```python
def lambda_handler(event, context):
```

AWS Lambda calls this function when the Lambda is invoked.

There are two parameters:

```text
event   → input/request data
context → information about the Lambda invocation
```

For example, your application expects something conceptually like:

```json
{
  "prompt": "What is Amazon EC2?"
}
```

So:

```text
API/request
     ↓
event
     ↓
lambda_handler(event, context)
```

In your current code, `context` isn't doing the important application work; the important input comes from `event`. :chatgpt-content-reference{index="1"}

---

# 2. What is Boto3?

This is something you should understand clearly for AWS interviews.

**Boto3 is the AWS SDK for Python.**

Suppose your Python program wants to communicate with an AWS service.

Python itself doesn't automatically know how to call Bedrock.

Boto3 provides that interface:

```text
Python application
       ↓
     Boto3
       ↓
    AWS API
       ↓
Amazon Bedrock
```

In your project, Boto3 creates a client for:

```text
bedrock-agent-runtime
```

Then your Python code uses that client to call Bedrock. :chatgpt-content-reference{index="2"}

---

# 3. What is a Boto3 client?

Think of a client as the Python object through which your code sends requests to a particular AWS service.

Conceptually:

```python
bedrock_client = boto3.client(
    "bedrock-agent-runtime",
    region_name="us-east-1"
)
```

Now:

```text
bedrock_client
```

gives your Python code access to operations exposed by that AWS service client.

Your code can then do something like:

```python
bedrock_client.retrieve_and_generate(...)
```

So:

```text
boto3.client(...)
      ↓
Create AWS service client
      ↓
bedrock_client
      ↓
retrieve_and_generate(...)
```

Your analysis also found that the client is created at **module scope**, rather than being recreated inside every handler call. This allows the SDK client to potentially be reused during Lambda warm invocations. :chatgpt-content-reference{index="3"}

---

# 4. Does `bedrock-agent-runtime` mean you're using an AI agent?

**No.**

This is a very important interview trap.

Your code creates a client named:

```text
bedrock-agent-runtime
```

But that does **not** mean:

```text
❌ Project uses autonomous agents
❌ Project uses Bedrock Agents
❌ Project uses tools
❌ Project uses action groups
❌ Project has agent planning
```

Your application calls:

```text
retrieve_and_generate()
```

for a **Bedrock Knowledge Base**.

So this is a RAG application, not an agentic application.

Codex explicitly identified this distinction. :chatgpt-content-reference{index="4"}

---

# 5. Lambda receives the user's prompt

Inside the handler, your code reads:

```python
event["prompt"]
```

Suppose:

```python
event = {
    "prompt": "What is Amazon EC2?"
}
```

Then:

```python
event["prompt"]
```

returns:

```text
What is Amazon EC2?
```

The flow becomes:

```text
Lambda invoked
      ↓
event received
      ↓
event["prompt"]
      ↓
user_prompt
```

Your code then sends that prompt to Bedrock. :chatgpt-content-reference{index="5"}

---

# 6. What happens if `prompt` doesn't exist?

Suppose Lambda receives:

```json
{
  "question": "What is EC2?"
}
```

Your code expects:

```text
prompt
```

but receives:

```text
question
```

So:

```python
event["prompt"]
```

fails with:

```text
KeyError: 'prompt'
```

This happens because your current code doesn't first validate whether `prompt` exists.

Codex reproduced this behavior during its diagnostic analysis. :chatgpt-content-reference{index="6"}

This gives you a real improvement you can discuss in interviews:

```text
Current
event["prompt"]
     ↓
Assumes prompt exists


Better production design
     ↓
Validate request
     ↓
Is prompt present?
Is it a string?
Is it empty?
Is it too large?
     ↓
Then call Bedrock
```

We will study this more deeply under error handling.

---

# 7. The most important call: `retrieve_and_generate()`

Now we reach the core of your application.

Your Lambda calls:

```python
retrieve_and_generate(...)
```

Conceptually, it provides:

```text
User's question
       +
Knowledge Base ID
       +
Generation model configuration
```

Your inspected code uses Knowledge Base ID:

```text
BM8XRUDITH
```

and a Claude Haiku 4.5 inference profile as the generation target. :chatgpt-content-reference{index="7"}

---

# 8. Why is it called `RetrieveAndGenerate`?

Break the name into two parts:

```text
Retrieve + Generate
```

### Retrieve

Find relevant information from the Knowledge Base.

For example:

```text
Question:
"How can I get started with EC2?"

            ↓

Retrieve relevant document information

            ↓

EC2-related chunks
```

### Generate

Use the retrieved information as context for generating an answer.

```text
Question
    +
Retrieved context
    ↓
Claude
    ↓
Generated answer
```

Together:

```text
User Question
      ↓
RETRIEVE
relevant knowledge
      ↓
GENERATE
answer using that context
      ↓
Final Answer
```

That's the central RAG operation in your project. :chatgpt-content-reference{index="8"}

---

# 9. What code did you NOT write?

This is actually one of the most useful things to understand.

Your code does **not** manually implement:

```text
❌ PDF parsing during the query
❌ Chunking during the query
❌ Query embedding generation
❌ Vector similarity algorithm
❌ Direct OpenSearch querying
❌ Document ranking
❌ Context assembly
❌ Direct separate Claude API call
```

Instead:

```text
Lambda
   ↓
Boto3
   ↓
retrieve_and_generate()
   ↓
Bedrock Knowledge Base
   ↓
Managed retrieval + generation
```

Codex specifically found these retrieval operations are not implemented in your Lambda code. :chatgpt-content-reference{index="9"}

This is **managed RAG**.

---

# 10. Bedrock returns the response

After Bedrock completes retrieval and generation, your Lambda receives a response.

Your code extracts:

```python
response["output"]["text"]
```

Think of it as:

```text
Bedrock Response
│
├── output
│     └── text
│           ↓
│       "Amazon EC2 is..."
│
├── citations
│
└── session information
```

But your current application keeps only:

```text
output.text
```

The citations and session information are not exposed by the current handler. :chatgpt-content-reference{index="10"}

---

# 11. Lambda returns the answer

Finally, Lambda returns something conceptually like:

```python
{
    "statusCode": 200,
    "body": answer
}
```

So the complete code flow is:

```text
Lambda invocation
       ↓
lambda_handler(event, context)
       ↓
event["prompt"]
       ↓
user_prompt
       ↓
Boto3 Bedrock client
       ↓
retrieve_and_generate()
       ↓
Amazon Bedrock Knowledge Base
       ↓
Retrieval + Generation
       ↓
Bedrock response
       ↓
response["output"]["text"]
       ↓
statusCode: 200
body: answer
```

That is essentially your entire current application's code path. :chatgpt-content-reference{index="11"}

---

# One important AWS concept: Where are credentials?

You might wonder:

> **“Where are the AWS access key and secret key in my Python code?”**

They are not embedded in the application code.

The intended AWS Lambda design is to use the Lambda's **IAM execution role**, and Boto3 uses AWS's credential provider mechanisms rather than requiring hardcoded credentials in your Python file.

Codex specifically found no embedded AWS access keys in the application. :chatgpt-content-reference{index="12"}

Conceptually:

```text
Lambda
   │
   │ has IAM execution role
   ↓
Boto3
   │
   │ attempts Bedrock API call
   ↓
AWS checks permission
   │
   ├── Allowed → Bedrock call
   │
   └── Denied → AccessDenied
```

This is something interviewers often ask.

---

# Interview Question

**Interviewer: “Can you explain your Lambda code and how you used Boto3 to integrate with Amazon Bedrock?”**

You could explain:

> “My backend is implemented as a Python Lambda function. I create a Boto3 `bedrock-agent-runtime` client in the `us-east-1` region.
>
> When Lambda is invoked, the handler reads the user's question from the `prompt` field of the incoming event. It then uses the Boto3 client to call Bedrock's `RetrieveAndGenerate` API with my Knowledge Base ID and configured Claude inference profile.
>
> Bedrock handles the managed RAG process, including retrieval and generation. Once the response comes back, my Lambda extracts `response['output']['text']` and returns it with a 200 status code.
>
> I keep the Lambda thin because I don't manually implement vector search or embedding generation in the function. Those responsibilities are delegated to Bedrock Knowledge Bases.”

That explanation closely follows the code Codex actually inspected. :chatgpt-content-reference{index="13"}

## Important follow-up interview questions

From this one piece of code, an interviewer can naturally ask:

**“Why did you create the Boto3 client outside the handler?”**  
**“What is `event` in Lambda?”**  
**“What happens if `prompt` is missing?”**  
**“Why use `bedrock-agent-runtime`?”**  
**“What is `RetrieveAndGenerate`?”**  
**“Where are AWS credentials coming from?”**  
**“How does IAM allow Lambda to access Bedrock?”**  
**“Why don't you directly query OpenSearch?”**  
**“What information does Bedrock return besides `output.text`?”**  
**“How would you improve this Lambda for production?”**

We don't need to memorize answers to all of those now. They connect naturally to the upcoming files on API contracts, RAG, Bedrock Knowledge Bases, security, errors, testing, and production improvements.

### Check your understanding

Now answer this in your own words:

**“Why do we need Boto3 between the Python Lambda code and Amazon Bedrock?”**

Once that is clear, the next file is **`06-API-Gateway-Request-Contract.md`**.