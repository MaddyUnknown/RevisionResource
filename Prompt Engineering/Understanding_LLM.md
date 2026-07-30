# Understanding LLMs (Transformers)

# 1. What is an LLM?

An **LLM (Large Language Model)** is a neural network trained to **predict the probability of the next token**.

It **does not search a database** or "know" the correct answer. Instead, it calculates the probability of every possible next token and selects one.

Think of it as **an extremely advanced autocomplete**.

---

## Example

Prompt:

```text
The capital of France is
```

The model internally estimates probabilities for the next token.

| Next Token | Probability |
|------------|------------:|
| Paris | **97.8%** ✅ |
| Lyon | 1.1% |
| Marseille | 0.5% |
| London | 0.2% |
| Berlin | 0.1% |
| Other | 0.3% |

The selected token becomes part of the input.

```text
The capital of France is Paris
```

The model now predicts the **next** token.

| Next Token | Probability |
|------------|------------:|
| "." | **89%** |
| "," | 5% |
| "and" | 2% |
| "which" | 1% |
| Other | 3% |

This process repeats until an **End-of-Sequence (EOS)** token is generated.

---

### Core Idea

```text
Prompt
      ↓
Predict probabilities for every possible next token
      ↓
Select one token
      ↓
Append token to the prompt
      ↓
Repeat until EOS
```

---

# 2. What are Tokens?

A **token** is the smallest unit an LLM processes.

A token can represent:

- A whole word
- Part of a word
- A number
- Punctuation
- Spaces

Example:

```text
I love ChatGPT!
```

May become

```text
["I", " love", " Chat", "GPT", "!"]
```

Approximate rule of thumb:

- **1 token ≈ 4 characters**
- **1 token ≈ ¾ of a word**
- **100 tokens ≈ 75 words**

Useful tool:

**OpenAI Tokenizer**

https://platform.openai.com/tokenizer

---

# 3. Start & End Tokens

LLMs use special tokens internally.

| Token | Meaning |
|--------|---------|
| **BOS / SOS** | Beginning of Sequence (start reading input) |
| **EOS** | End of Sequence (stop generating output) |

Generation looks like:

```text
<BOS>

User Prompt

↓

Generated Token

↓

Generated Token

↓

Generated Token

↓

<EOS>

Generation Stops
```

Without an **EOS token**, the model wouldn't know when to stop generating text.

---

# 4. Tokenization

Before an LLM can process text:

```text
Text
   │
Tokenizer
   │
Tokens
   │
Token IDs (Numbers)
```

The Transformer never sees raw text—it only processes **token IDs**.

---

# 5. Embeddings

Each token ID is converted into a vector called an **embedding**.

Embeddings capture the semantic meaning of tokens.

```text
Token

↓

Embedding Vector

↓

Transformer
```

Words with similar meanings tend to have similar embeddings.

Example:

```text
King
Queen
Prince
Princess
```

Their embeddings are located close together in vector space.

---

# 6. Positional Encoding

Attention alone does **not** understand word order.

Position information is added to each embedding.

Without positional encoding:

```text
Dog bites man
```

and

```text
Man bites dog
```

could appear identical.

Positional encoding preserves the order of words.

---

# 7. Transformer Architecture

The original Transformer architecture introduced in **Attention Is All You Need (2017)** consists of an **Encoder** and a **Decoder**. The encoder builds a contextual representation of the input, while the decoder generates the output one token at a time.

> **Source:** *Attention Is All You Need* (Vaswani et al., 2017)

![Transformer Encoder-Decoder Architecture](https://substackcdn.com/image/fetch/$s_!AgR1!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F81c2aa73-dd8c-46bf-85b0-90e01145b0ed_1422x1460.png)

### Encoder
- Reads the **entire input sequence**.
- Uses **self-attention** to understand relationships between all input tokens.
- Produces contextual embeddings for the decoder.

### Decoder
- Uses **masked self-attention** so it cannot see future tokens.
- Uses **cross-attention** to attend to the encoder's output.
- Predicts the next token one at a time until an **EOS** token is produced.

### Remember

A Transformer layer contains:

- Multi-Head Self-Attention
- Residual (Skip) Connections
- Layer Normalization
- Feed Forward Network

This block is repeated many times (dozens or even hundreds of layers).

---

# 8. Self-Attention

Self-Attention allows every token to determine which previous tokens are most relevant.

Example:

```text
The animal didn't cross the road because it was tired.
```

"It" refers to **animal**, not **road**.

Think:

> **Attention = Which previous words should I focus on?**

---

# 9. Query, Key & Value (QKV)

Every token creates three vectors.

| Component | Purpose |
|-----------|---------|
| **Query (Q)** | What information am I looking for? |
| **Key (K)** | What information do I contain? |
| **Value (V)** | What information should I provide? |

The model compares **Queries** with **Keys** to determine how much of each **Value** should be used.

You don't need the math—just remember:

> **Q finds relevant K, then reads V.**

---

# 10. Decoder-Only Transformer

GPT models use a **Decoder-Only Transformer**.

When predicting the next token, the model can only attend to **previous tokens**, never future ones.

Example:

```text
The capital of France is ___
```

The model can only see:

```text
The
capital
of
France
is
```

It **cannot** see the answer in advance.

This is called **Causal (Masked) Self-Attention**, which enables text generation one token at a time.

---

# 11. Training

During training, the model repeatedly predicts missing next tokens.

Example:

```text
The sky is ___
```

Prediction:

```text
green ❌

blue ✅
```

The prediction error is used to update billions of model parameters.

This process repeats over **trillions of tokens**.

---

# 12. Inference (Chatting)

When you ask ChatGPT a question:

```text
User Prompt

↓

Tokenizer

↓

Transformer

↓

Probability Distribution

↓

Select Next Token

↓

Append Token

↓

Repeat

↓

EOS

↓

Final Response
```

The response is generated **one token at a time**.

---

# 13. Context Window

The **Context Window** is the maximum number of tokens the model can consider at once.

It includes:

- System Prompt
- User Messages
- Assistant Messages
- Current Response

If the limit is exceeded, older tokens are removed or summarized.

---

# Interview Cheat Sheet

| Concept | Remember |
|----------|----------|
| LLM | Predicts the probability of the next token |
| Token | Smallest unit processed by the model |
| BOS / SOS | Beginning of sequence |
| EOS | End of sequence |
| Tokenizer | Converts text ↔ tokens |
| Embedding | Numeric representation of meaning |
| Positional Encoding | Preserves word order |
| Transformer | Stack of attention-based layers |
| Self-Attention | Finds relevant previous words |
| Query | What am I looking for? |
| Key | What information do I have? |
| Value | What information do I provide? |
| Decoder-Only | Can only see previous tokens |
| Training | Learn by predicting the next token |
| Inference | Generate one token at a time |
| Context Window | Maximum tokens remembered |

---

# One-Line Summary

```text
Text
   ↓
Tokenizer
   ↓
Tokens
   ↓
Embeddings + Position
   ↓
Transformer Layers
(Self-Attention + FFN)
   ↓
Probability Distribution
   ↓
Select Next Token
   ↓
Append to Context
   ↓
Repeat Until EOS
```

---

# Key Takeaways

- LLMs are **probability models**, not databases.
- Everything is processed as **tokens**, not words.
- Tokens become **embeddings**, which represent meaning.
- **Self-attention** lets tokens focus on relevant context.
- GPT uses a **decoder-only Transformer** with causal attention.
- Responses are generated **one token at a time** until an **EOS** token is produced.
- The quality of the response depends on the **context window**, prompt, model, and sampling strategy (temperature, top-k, top-p).

> **Remember this sentence for interviews:**
>
> *"A Large Language Model is a decoder-only Transformer that tokenizes text, converts tokens into embeddings, processes them through stacked self-attention layers to predict a probability distribution over the next token, selects one token, and repeats until an end-of-sequence token is generated."*