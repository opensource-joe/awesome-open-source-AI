# Awesome Open-Source AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![Link check](https://github.com/opensource-joe/awesome-open-source-AI/actions/workflows/link-check.yml/badge.svg)](https://github.com/opensource-joe/awesome-open-source-AI/actions/workflows/link-check.yml)

A curated list of open-source AI projects worth reading, running, and contributing to, with an emphasis on **agentic AI**, **LLM tooling**, and the **Model Context Protocol (MCP)**.

Maintained by [@opensource-joe](https://github.com/opensource-joe) as a learning-in-public map of the open-source AI ecosystem. Each entry is a project I am reading through, running, or contributing to. Suggestions and corrections are welcome, see [Contributing](#contributing).

## Contents

- [Agentic frameworks](#agentic-frameworks)
- [Agentic coding tools](#agentic-coding-tools)
- [Model Context Protocol (MCP)](#model-context-protocol-mcp)
- [LLM tooling and CLIs](#llm-tooling-and-clis)
- [Inference and serving](#inference-and-serving)
- [Learning resources](#learning-resources)
- [Contributing](#contributing)

## Agentic frameworks

Libraries for building multi-step, tool-using AI agents. Good for learning agent design patterns.

- [LangChain](https://github.com/langchain-ai/langchain) (Python) - the most widely used framework for chaining LLM calls, tools, and memory.
- [LlamaIndex](https://github.com/run-llama/llama_index) (Python) - data framework for connecting LLMs to your own data (RAG).
- [AutoGen](https://github.com/microsoft/autogen) (Python) - Microsoft's framework for multi-agent conversations and workflows.
- [CrewAI](https://github.com/crewAIInc/crewAI) (Python) - role-based orchestration of collaborating agents.
- [DSPy](https://github.com/stanfordnlp/dspy) (Python) - program, rather than prompt, language models; compiles prompts and weights.
- [Letta](https://github.com/letta-ai/letta) (Python) - stateful agents with long-term memory (formerly MemGPT).

## Agentic coding tools

AI agents that read, write, and run code. The closest analog to tools like Claude Code.

- [OpenHands](https://github.com/OpenHands/OpenHands) (TypeScript/Python) - open platform for AI software-development agents; active, beginner-friendly issue tracker.
- [Aider](https://github.com/Aider-AI/aider) (Python) - AI pair programming in your terminal, tightly integrated with git.
- [SWE-agent](https://github.com/SWE-agent/SWE-agent) (Python) - agent that resolves real GitHub issues, from the SWE-bench team.
- [Goose](https://github.com/aaif-goose/goose) (Rust) - extensible local AI agent for engineering tasks.

## Model Context Protocol (MCP)

The open standard for connecting AI models to tools and data. A high-leverage, fast-moving area to learn and contribute.

- [MCP Servers](https://github.com/modelcontextprotocol/servers) (TypeScript) - reference implementations of MCP servers.
- [Python SDK](https://github.com/modelcontextprotocol/python-sdk) (Python) - build MCP clients and servers in Python.
- [TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) (TypeScript) - build MCP clients and servers in TypeScript.

## LLM tooling and CLIs

Practical tools for working with LLMs day to day. A friendly on-ramp for first contributions.

- [llm](https://github.com/simonw/llm) (Python) - CLI and Python library for running prompts across models, with a rich plugin ecosystem.
- [Datasette](https://github.com/simonw/datasette) (Python) - explore and publish data; growing set of LLM/AI plugins.

## Inference and serving

Run and serve open models locally or at scale.

- [Ollama](https://github.com/ollama/ollama) (Go) - run open LLMs locally with a simple CLI and API.
- [vLLM](https://github.com/vllm-project/vllm) (Python) - high-throughput, memory-efficient inference and serving engine.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) (C++) - LLM inference in plain C/C++, the backbone of much local AI.
- [Transformers](https://github.com/huggingface/transformers) (Python) - Hugging Face's library of model definitions and pipelines.

## Learning resources

Docs, notebooks, and courses for learning by doing (and easy first PRs, typos and broken examples included).

- [Anthropic Cookbooks](https://github.com/anthropics/claude-cookbooks) (Jupyter) - runnable recipes for building with Claude.
- [Anthropic Courses](https://github.com/anthropics/courses) (Jupyter) - structured courses on prompting, tool use, and more.
- [Anthropic SDK for Python](https://github.com/anthropics/anthropic-sdk-python) (Python) - official Python client for the Claude API.

## Contributing

Found a great open-source AI project, a better description, or a broken link? Please [open a pull request](https://github.com/opensource-joe/awesome-open-source-AI/pulls) or an [issue](https://github.com/opensource-joe/awesome-open-source-AI/issues).

Guidelines:

- One project per entry, in the format `[Name](url) (language) - short, factual description.`
- Prefer actively maintained, genuinely open-source projects.
- Keep descriptions neutral and concise; no marketing language.
- Place each entry in the most fitting section, alphabetized by impact or relevance within it.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

To the extent possible under law, the maintainer has waived all copyright and related or neighboring rights to this work. See [LICENSE](LICENSE).
