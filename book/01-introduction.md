# Introduction

```{admonition} Learning Objectives
- Understand the basics of how an LLM works
- Learn the capabilities and limitations of LLMs
- Develop guidelines for the responsible usage of AI
```

Large Language Models (LLMs) are powerful AI tools that have the ability to
greatly enhance physics research. Built on deep neural networks, LLMs are
next-word prediction algorithms. Despite this rather limited design purpose,
LLMs have proven to be incredibly versatile in their application to other tasks.

In order to make effective use of these tools, we first need to understand how they work.

## How Does an LLM Work?

LLMs at their core are advanced deep neural network models. The main distinction that
leads to their powerful natural language processing (NLP) capabilities is the use of the
transformer architecture. A generic transformer consists of an encoder, which processes
input text into a series of vectors which embed the contextual information of the input, and
a decoder, which takes the embedding vectors and generates the output. Both the encoder and
decoder have a self-attention mechanism, which allow them to weigh the relationship between
different words in sequence. This is critical to a transformer's ability to generate
accurate and relevant text, as it allows it to capture contextual information about words
that are far from each other in the sequence. An example of a transformer being used in a translation task is shown here.

![A transformer translating the sentence "This is an example" into German. Gif from [hivenet](https://www.hivenet.com/post/simplifying-transformer-architecture-a-beginners-guide-to-understanding-ai-magic)](fig/transformer.gif)

Building an LLM happens in stages. First, it is trained on a massive, unlabeled dataset of
text. This dataset must be diverse enough to allow the model to pick up things like syntax,
semantics, and other grammatical structures of the language. In order for the LLM to be able
to process the text, it must first be tokenized, or broken into individual chunks called
tokens. There are many different methods of tokenization, but a common method
is to tokenize at the word or sub-word level.

![An example of tokenization. Image from [Medium](https://medium.com/@olga.pilawka/how-ai-understands-language-the-parts-we-know-and-the-parts-that-are-still-mysterious-4210435f1a89)](fig/tokenization.png)

The model extracts weights relating the tokens to each other from the dataset. At
this stage, the LLM has text completion capabilities, as well as the ability to perform new
tasks based on only a few examples. This pre-trained LLM is known as a foundation model.

Once you have a foundation model, it can be fine-tuned to perform more specific roles. This
is done with labeled data, and comes in many different forms, such as instruction
fine-tuning and classification fine-tuning.


# Limitations

## Limitations of LLMs

While LLMs can perform a wide range of tasks, it is important to understand
their limitations. An LLM generates responses based on patterns learned from
its training data and the context provided to it. It does not inherently know
whether the information it generates is correct. This can lead to responses
that sound reasonable and confident, but contain incorrect or even fabricated
information.

### Hallucinations

LLMs can sometimes generate information that is incorrect or unsupported,
often referred to as a *hallucination*. For example, an LLM may invent a
function that does not exist, use the wrong arguments for a real function,
or provide a reference to a paper or documentation page that does not exist.

This can be particularly difficult to notice because the incorrect information
may be presented just as confidently as correct information. The style of an
answer should therefore not be taken as an indication of its accuracy.

Important information should be checked against reliable sources, such as
official documentation, publications, or results that can be independently
verified.

### Incomplete or outdated information

The information available to an LLM may not include recent developments.
Software libraries, APIs, and scientific frameworks can change quickly, and
the model may provide an answer based on an older version.

It may also combine information from different versions of a software package.
This can result in code that looks reasonable but does not work in the
environment being used.

When asking software-related questions, providing the relevant software
versions and environment can help. For version-specific information, it is
still important to check the current documentation.

### Limited context

An LLM only knows the context that is available to it. It may not know the
details of your software environment, dataset, directory structure, previous
decisions, or the assumptions behind an analysis unless this information is
provided.

For example, asking

> Why does my analysis script fail?

without providing the error message, relevant code, software version, or input
leaves many possible explanations. The LLM may fill in missing information by
making assumptions, and those assumptions may be wrong.

Providing the relevant context can improve the quality of the response. It can
also be useful to ask the model what assumptions it is making when a problem is
ambiguous.

### Generated code can be wrong

Code generated by an LLM should not be assumed to be correct simply because it
runs. It may fail for some inputs, handle edge cases incorrectly, use an
inappropriate algorithm, or silently produce an incorrect result.

The last case is especially important in scientific computing. Code that
produces an error is relatively easy to identify as a problem. Code that runs
successfully but calculates the wrong quantity may be much harder to detect.

Generated code should therefore be read, understood, and tested before being
used in an analysis. When possible, test it first on simple cases where the
expected result is already known.

### Dependence on the prompt

The response produced by an LLM depends strongly on the information and
instructions it receives. If a task is ambiguous or important constraints are
missing, the model may solve a different problem from the one that was
intended.

For example,

> Make this code better.

does not specify whether "better" means faster, easier to read, more
memory-efficient, or easier to maintain. Providing a clear goal and relevant
constraints makes it more likely that the response will be useful.

### LLMs do not replace understanding

LLMs can make it much faster to write code, debug problems, or work with
unfamiliar tools. However, this also makes it easy to use code without fully
understanding what it does.

For code that becomes part of an analysis or project, you should be able to
understand and explain the important parts of what the code is doing. This is
necessary not only for finding problems, but also for maintaining the code and
interpreting the results.

A useful workflow when working with LLM-generated content is:

**Ask → inspect → test → verify → use**

The amount of verification needed will depend on the task. Reformatting some
text does not require the same level of checking as using generated code to
produce a scientific result.
