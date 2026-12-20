# Awesome Open-Source AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![Link check](https://github.com/opensource-joe/awesome-open-source-AI/actions/workflows/link-check.yml/badge.svg)](https://github.com/opensource-joe/awesome-open-source-AI/actions/workflows/link-check.yml)

A curated list of open-source AI projects worth reading, running, and contributing to, with an emphasis on **agentic AI**, **LLM tooling**, and the **Model Context Protocol (MCP)**.

Maintained by [@opensource-joe](https://github.com/opensource-joe) as a learning-in-public map of the open-source AI ecosystem. Each entry is a project I am reading through, running, or contributing to. Suggestions and corrections are welcome.

## Contents

- [Agentic frameworks](#agentic-frameworks)
- [Agentic coding tools](#agentic-coding-tools)
- [Model Context Protocol (MCP)](#model-context-protocol-mcp)
- [LLM tooling and CLIs](#llm-tooling-and-clis)
- [Inference and serving](#inference-and-serving)
- [Learning resources](#learning-resources)

## Agentic frameworks

Libraries for building multi-step, tool-using AI agents. Good for learning agent design patterns.

- [LangChain](https://github.com/langchain-ai/langchain) - The most widely used framework for chaining LLM calls, tools, and memory (Python).
- [LlamaIndex](https://github.com/run-llama/llama_index) - Data framework for connecting LLMs to your own data, RAG (Python).
- [AutoGen](https://github.com/microsoft/autogen) - Microsoft's framework for multi-agent conversations and workflows (Python).
- [CrewAI](https://github.com/crewAIInc/crewAI) - Role-based orchestration of collaborating agents (Python).
- [DSPy](https://github.com/stanfordnlp/dspy) - Program, rather than prompt, language models; compiles prompts and weights (Python).
- [Letta](https://github.com/letta-ai/letta) - Stateful agents with long-term memory, formerly MemGPT (Python).

## Agentic coding tools

AI agents that read, write, and run code. The closest analog to tools like Claude Code.

- [OpenHands](https://github.com/OpenHands/OpenHands) - Open platform for AI software-development agents; active, beginner-friendly issue tracker (TypeScript/Python).
- [Aider](https://github.com/Aider-AI/aider) - AI pair programming in your terminal, tightly integrated with Git (Python).
- [SWE-agent](https://github.com/SWE-agent/SWE-agent) - Agent that resolves real GitHub issues, from the SWE-bench team (Python).
- [Goose](https://github.com/block/goose) - Extensible local AI agent for engineering tasks (Rust).

## Model Context Protocol (MCP)

The open standard for connecting AI models to tools and data. A high-leverage, fast-moving area to learn and contribute.

- [MCP Servers](https://github.com/modelcontextprotocol/servers) - Reference implementations of MCP servers (TypeScript).
- [Python SDK](https://github.com/modelcontextprotocol/python-sdk) - Build MCP clients and servers in Python (Python).
- [TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) - Build MCP clients and servers in TypeScript (TypeScript).

## LLM tooling and CLIs

Practical tools for working with LLMs day to day. A friendly on-ramp for first contributions.

- [llm](https://github.com/simonw/llm) - CLI and Python library for running prompts across models, with a rich plugin ecosystem (Python).
- [Datasette](https://github.com/simonw/datasette) - Explore and publish data; growing set of LLM/AI plugins (Python).
- [ai-panel](https://github.com/ai-dashboad/ai-panel) - MIT-licensed self-hosted AI API gateway and token relay with OpenAI and Anthropic compatibility, key-pool failover, rate limits, and prepaid usage billing (Go).

## Inference and serving

Run and serve open models locally or at scale.

- [Ollama](https://github.com/ollama/ollama) - Run open LLMs locally with a simple CLI and API (Go).
- [vLLM](https://github.com/vllm-project/vllm) - High-throughput, memory-efficient inference and serving engine (Python).
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - LLM inference in plain C/C++, the backbone of much local AI (C++).
- [Transformers](https://github.com/huggingface/transformers) - Hugging Face's library of model definitions and pipelines (Python).

## Learning resources

Docs, notebooks, and courses for learning by doing (and easy first PRs, typos and broken examples included).

- [Anthropic Cookbooks](https://github.com/anthropics/claude-cookbooks) - Runnable recipes for building with Claude (Jupyter).
- [Anthropic Courses](https://github.com/anthropics/courses) - Structured courses on prompting, tool use, and more (Jupyter).
- [Anthropic SDK for Python](https://github.com/anthropics/anthropic-sdk-python) - Official Python client for the Claude API (Python).

## Contributing

Found a great open-source AI project, a better description, or a broken link? Please [open a pull request](https://github.com/opensource-joe/awesome-open-source-AI/pulls) or an [issue](https://github.com/opensource-joe/awesome-open-source-AI/issues). See [CONTRIBUTING.md](CONTRIBUTING.md) for the entry format and guidelines.
