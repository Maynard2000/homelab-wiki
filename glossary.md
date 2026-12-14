# Homelab Glossary & Acronyms (`glossary`)

> **Auto-Compiled by Raphael** · 11 Terms · Updated: 2026-12-14 06:33 AM EST

| Term / Acronym | Plain-English Definition | Referenced In |
| :--- | :--- | :--- |
| <a id="ansible"></a>**Ansible** | An automation tool for configuring and deploying software across multiple machines using YAML-based playbooks. | [`01-architecture/tool-registry`](/01-architecture/tool-registry) |
| <a id="ast"></a>**AST** | Abstract Syntax Tree. A tree representation of the syntactic structure of source code, used by the Raphael AST Mapper to analyze and navigate codebases. | [`01-architecture/tool-registry`](/01-architecture/tool-registry) |
| <a id="chat-code-strategy"></a>**CHAT / CODE / STRATEGY** | The three routing tiers. CHAT handles casual conversation, CODE handles single-file or tool-based tasks, STRATEGY handles complex multi-file or architectural work. | [`01-architecture/tool-registry`](/01-architecture/tool-registry) |
| <a id="llm"></a>**LLM** | Large Language Model. A neural network trained on massive text corpora to generate and understand human language (e.g., `qwen2.5-3b-instruct`). | [`01-architecture/tool-registry`](/01-architecture/tool-registry) |
| <a id="mention"></a>**`@mention`** | An explicit override syntax (e.g., `@32b`, `@tactician`) that forces a prompt into a specific tier regardless of content analysis. | [`01-architecture/tool-registry`](/01-architecture/tool-registry) |
| <a id="piper"></a>**Piper** | A fast, local neural TTS engine optimized for edge devices, used here for | [`01-architecture/tool-registry`](/01-architecture/tool-registry) |
| <a id="rag"></a>**RAG** | Retrieval-Augmented Generation. A technique where relevant documents are fetched and injected into the prompt context before the LLM generates a response, improving factual accuracy. | [`01-architecture/tool-registry`](/01-architecture/tool-registry) |
| <a id="router-url"></a>**`ROUTER_URL`** | The base URL of the local inference endpoint used by the triage classifier to call the fallback LLM. | [`01-architecture/tool-registry`](/01-architecture/tool-registry) |
| <a id="systemd"></a>**systemd** | The init system and service manager on most modern Linux distributions. Manages starting, stopping, and monitoring of long-running services. | [`01-architecture/tool-registry`](/01-architecture/tool-registry) |
| <a id="tts"></a>**TTS** | Text-to-Speech. Converting written text into spoken audio. The Raphael TTS service uses the Piper engine with the `en_US-amy-medium` voice model. | [`01-architecture/tool-registry`](/01-architecture/tool-registry) |
| <a id="venv"></a>**venv** | Python Virtual Environment. An isolated Python installation that prevents dependency conflicts between projects. | [`01-architecture/tool-registry`](/01-architecture/tool-registry) |
