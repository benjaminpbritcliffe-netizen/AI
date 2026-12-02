# What is Generative AI

Generative AI models create new content such as Images, Text, audio or Code.

Contrast with AI that does analysis, but does not create content, eg. Azure AI Vision.

Most modern models are based on Deep Learning, particularly neural networks trained on large data sets.

Models are pretrained on massive amounts of data. (Pretraining)

During training, models learn to predict the next element of a sequence.

Foundation models can be adapted to fit many different tasks.

* **Fine-tuning**: further training a pretrained foundation model on a smaller, task-specific data set to specialise it.

# Tokens and Embeddings

* A **token** is a unit of text the model works with: a word, part of a word, or punctuation.
* Text is split into tokens (tokenization) before the model processes it.
* Each token is converted into an **embedding**: a vector of numbers that represents its meaning.
* Tokens with similar meanings have embeddings that are close together (semantic similarity).

# The Transformer Architecture

The Transformer Architecture allows more and more data to be used with parallel processors.

* Transformers process a whole sequence at once, rather than one token at a time like older models (RNNs). This is what makes training on huge data sets practical.

A mechanism called **attention** was part of the breakthrough of the model.

* Attention lets the model weigh how relevant each token is to the other tokens around it, so it understands words in context (eg. "bank" of a river vs a "bank" account).

# How an LLM Produces Output

Once model trained,
The user must provide a prompt (user prompt)
The output is generated token by token
Each next token is chosen based on probabilities (weightings)
The output is not retrieved from a database, it is generated dynamically.

* **System prompt**: instructions that set the model's behaviour, role, tone and rules (eg. "You are a helpful support agent. Only answer questions about our products.").
* **User prompt**: the question or request from the user.
* **Context window**: the maximum number of tokens (prompt + response) the model can consider at once.
* Output is **non-deterministic**: the same prompt can give different answers, because each token is sampled from the probabilities. **Temperature** controls how random this is (low = focused and predictable, high = more creative).

Generative AI models can sometimes produce incorrect or fabricated information. This is called a **hallucination**.

* Reduce hallucinations by **grounding** the model: supplying trusted data along with the prompt so it answers from that data. Retrieval Augmented Generation (**RAG**) is a common way to do this.

The quality of the output depends heavily on the prompt quality.

Prompt Engineering becomes a skill.

# Types of Model

* **LLM** (Large Language Model): very large, broad general knowledge, more expensive to run.
* **SLM** (Small Language Model): smaller and cheaper, faster, suited to focused tasks or running on devices.
* **Multimodal model**: works with more than one type of input/output, eg. text and images, or speech.
