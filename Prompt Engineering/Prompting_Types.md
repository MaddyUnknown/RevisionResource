# Prompt Engineering Revision — Core Prompting Types

# 1. Zero-Shot Prompting

### Definition
Ask the model to perform a task **without providing any examples**.

**Best for:**
- General questions
- Summarization
- Explanation
- Well-known tasks

### ❌ Bad Prompt

```text
Explain Docker.
```

Too vague.

### ✅ Good Prompt

```text
Explain Docker to a beginner in under 150 words using one real-world analogy.
```

**Key Idea:** No examples are given—only clear instructions.

---

# 2. One-Shot Prompting

### Definition
Provide **one example** to demonstrate the expected pattern before asking the model to perform the task.

**Best for:**
- Simple formatting
- Basic classification
- Style imitation

### ❌ Bad Prompt

```text
Convert the following into JSON:

Name: Alice
Age: 25
```

The expected JSON format isn't shown.

### ✅ Good Prompt

```text
Example:

Input:
Name: Bob
Age: 30

Output:
{
  "name": "Bob",
  "age": 30
}

Now convert:

Name: Alice
Age: 25
```

**Key Idea:** One example teaches the desired format.

---

# 3. Few-Shot Prompting

### Definition
Provide **multiple examples** so the model learns the desired pattern before solving the new task.

**Best for:**
- Classification
- Data extraction
- Consistent formatting
- Domain-specific tasks

### ❌ Bad Prompt

```text
Classify:

I love this movie.
```

No indication of expected output.

### ✅ Good Prompt

```text
Input: The food was amazing.
Output: Positive

Input: The service was terrible.
Output: Negative

Input: I love this movie.
Output:
```

**Key Idea:** More examples generally improve consistency.

---

# 4. Chain-of-Thought (CoT) Prompting

### Definition
Encourage the model to **reason through the problem step by step** before producing the final answer.

**Best for:**
- Logical reasoning
- Mathematics
- Multi-step problems
- Planning

### ❌ Bad Prompt

```text
A train travels 300 km in 5 hours. What is its speed?
```

### ✅ Good Prompt

```text
Calculate the answer step by step, then provide the final answer.
```

**Key Idea:** Break reasoning into intermediate steps before concluding.

> **Note:** Modern reasoning models often do this internally. Explicit CoT is mainly useful when intermediate reasoning is desired.

---

# 5. Iterative Prompting

### Definition
Improve the result through **multiple rounds of prompting**, refining the output after each response.

Instead of asking for everything at once, build the answer incrementally.

**Best for:**
- Writing
- System design
- Code generation
- Complex tasks

### ❌ Bad Prompt

```text
Design a complete e-commerce system with APIs, database, deployment, monitoring, testing, and security.
```

### ✅ Good Prompt

```text
Step 1: List the functional requirements.

↓

Step 2: Design the architecture.

↓

Step 3: Create the database schema.

↓

Step 4: Design the APIs.
```

**Key Idea:** Large problems become more manageable through refinement.

---

# 6. Negative Prompting

### Definition
Tell the model **what it should avoid** in addition to what it should do.

**Best for:**
- Preventing unwanted output
- Improving accuracy
- Controlling tone and style

### ❌ Bad Prompt

```text
Write a project summary.
```

### ✅ Good Prompt

```text
Write a professional project summary.

Do NOT:
- Use marketing language
- Invent facts
- Repeat information
- Exceed 200 words
```

**Key Idea:** Explicit "don'ts" reduce irrelevant or incorrect responses.

---

# 7. Role-Based Prompting

### Definition
Assign the model a **specific role or persona** before giving the task.

The role influences:
- Perspective
- Vocabulary
- Level of detail
- Tone

**Best for:**
- Technical explanations
- Code reviews
- Interview preparation
- Domain expertise

### ❌ Bad Prompt

```text
Explain SQL indexing.
```

### ✅ Good Prompt

```text
You are a senior database engineer.

Explain SQL indexing to a junior backend developer using simple examples.
```

**Key Idea:** A role guides how the model approaches the task.

---

# 8. Hybrid Prompting

### Definition
Combine **multiple prompting techniques** in a single prompt to improve response quality.

Common combinations:
- Role + Few-Shot
- Role + Chain-of-Thought
- Zero-Shot + Constraints
- Role + Negative Prompting
- Few-Shot + Output Formatting

### ❌ Bad Prompt

```text
Write an API design.
```

### ✅ Good Prompt

```text
You are a senior software architect.

Below is an example API design:

...

Design a REST API for a library management system.

Think through the design step by step.

Do NOT introduce unnecessary endpoints.

Return the result in Markdown.
```

This combines:
- ✅ Role-Based Prompting
- ✅ Few-Shot Prompting
- ✅ Chain-of-Thought
- ✅ Negative Prompting
- ✅ Output Formatting

**Key Idea:** Real-world prompts often mix techniques rather than relying on just one.

---

# Quick Comparison

| Technique | Purpose |
|-----------|---------|
| **Zero-Shot** | Perform a task with no examples |
| **One-Shot** | Learn from one example |
| **Few-Shot** | Learn from multiple examples |
| **Chain-of-Thought** | Improve reasoning through intermediate steps |
| **Iterative** | Refine results over multiple prompts |
| **Negative** | Specify what the model should avoid |
| **Role-Based** | Assign expertise or perspective |
| **Hybrid** | Combine multiple prompting techniques |

---

# Interview Tips

- **Zero-Shot** → Fast and simple tasks.
- **One/Few-Shot** → Improve consistency by providing examples.
- **Chain-of-Thought** → Useful for reasoning and planning.
- **Iterative** → Prefer for complex, evolving tasks.
- **Negative Prompting** → Reduce hallucinations and unwanted output.
- **Role-Based** → Tailor responses to a specific audience or expertise.
- **Hybrid Prompting** → The most practical approach in real-world applications.