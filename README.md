# Dify AI & Agentic AI — Hands-on Learning

## Overview

This repository documents my hands-on exploration of Dify for building LLM-powered applications, conversational assistants, knowledge-based agents and AI workflows. It serves as a practical learning reference and a collection of exported Dify application DSL files.

## Applications explored

| Application | Type | Purpose |
| --- | --- | --- |
| LangChainTeacher | Agent | Answer LangChain questions based on provided documents. |
| ResearchAnalyticWorkFlow | Workflow | Accept a topic and generate research analysis. |
| TradeAnalyticAgent | Agent | Research potential intraday stock candidates in the Indian market. |
| Chatflow: HumanHistoryBoT | Chatflow | Provide detailed information about human history. |
| Slogan_Generator | Completion | Generate slogans for finance-based companies using a company name. |

## 1. Dify fundamentals

Dify is a platform for building LLM applications using visual orchestration, prompts, model providers, knowledge bases and tools.

| Application type | When to use |
| --- | --- |
| Completion | Single-request text generation with configurable inputs. |
| Chatflow | Multi-turn conversations with visual workflow orchestration. |
| Workflow | Structured task execution with explicit inputs, processing nodes and outputs. |
| Agent | Model-driven reasoning and tool selection when tools are configured. |

## 2. Slogan_Generator — Completion

**Objective:** Generate a slogan for a finance-based company.

**Concepts:** Prompt templates, custom input variables, model configuration and text generation.

Suggested setup:

1. Create a Completion application.
2. Define a required text variable named `company_name`.
3. Configure a model and a prompt using the variable selector.
4. Test with different company names.

Example prompt:

```text
Generate five short, professional slogans for a finance-based company named {{company_name}}.
Focus on trust, innovation and financial growth. Avoid misleading guarantees.
```

Example input: `FinTrust`.

## 3. HumanHistoryBoT — Chatflow

**Objective:** Build a conversational assistant that explains human history in detail.

**Concepts:** Chatflow orchestration, conversational input, system prompts, follow-up questions and answer nodes.

Suggested flow:

```mermaid
flowchart LR
    A[User Input] --> B[LLM: History Assistant] --> C[Answer]
```

Example system prompt:

```text
You are a human history assistant. Explain historical events in chronological order,
including causes, consequences and historical context. Distinguish established facts
from disputed interpretations. Do not invent references.
```

Map the current user query to the LLM prompt and map the LLM text to the Answer node. Enable conversation memory where appropriate.

Example questions: What caused the Industrial Revolution? How did early civilizations develop?

## 4. ResearchAnalyticWorkFlow — Workflow

**Objective:** Accept a user-provided topic and produce a structured research report without requiring a document upload.

```mermaid
flowchart LR
    A[Start: topic] --> B[LLM: Research Analyst] --> C[Output: research_report]
```

### Start / User Input node

| Setting | Example value |
| --- | --- |
| Field type | Short Text |
| Variable name | topic |
| Display label | Enter Research Topic |
| Required | Yes |
| Maximum length | 256 |

### Research Analyst node

Add an LLM node, select a configured model and define the following prompts.

System prompt:

```text
You are an expert Research Analyst. Analyze the topic provided by the user.
Cover background, key concepts, trends, benefits, risks, practical applications
and recommendations. The input is a topic, not a research document.
Do not request a document upload. Do not invent statistics or references.
Clearly identify information requiring external verification.
```

User prompt:

```text
Conduct detailed research and analysis on the following topic:
Research Topic: [Insert Start / topic using the variable selector]
```

The bracketed text is an instruction, not literal prompt syntax. Select the actual upstream variable in Dify using the variable picker (or `/` where supported). The application description visible in Studio uses `{{name}}`; `topic` is the recommended example variable here. Use whichever variable is actually defined in your exported workflow, consistently.

### Output / End node

Map `research_report` to the Research Analyst node's `text` output.

### Testing and troubleshooting

Example topic: `Agentic AI in Banking`.

If the LLM asks to upload a research document:

- Check whether the system prompt asks for document summarization instead of topic analysis.
- Verify the Start input is required and populated.
- Check the resolved LLM prompt in the execution trace.
- Ensure the actual upstream variable is selected rather than entered as literal text.
- Confirm the Output node references the correct LLM result.

An LLM-only workflow does not guarantee current internet research. A future enhancement is to add a search tool, evidence collection, source validation and report generation.

## 5. TradeAnalyticAgent — Agent

**Objective:** Explore an agent that identifies up to five potential intraday stock candidates in the Indian market.

**Concepts:** Agent instructions, tool calling, external data retrieval and structured analysis.

Suggested implementation: configure a reliable market-data or search tool, define the analysis criteria and return timestamped observations with supporting evidence and risks. If live data is unavailable, explicitly state that limitation instead of inventing prices or recommendations.

This is an educational prototype, not a validated trading strategy or financial advisory service. Do not execute trades automatically. Market-data integration and tool configuration must be verified in the exported application.

## 6. LangChainTeacher — Knowledge-based Agent

**Objective:** Answer questions about LangChain using supplied documents.

**Concepts to explore:** Knowledge ingestion, document chunking, embeddings, retrieval-augmented generation (RAG), grounding and agent tool usage.

Suggested architecture:

```mermaid
flowchart TD
    D[LangChain documents] --> K[Knowledge base and indexing]
    Q[User question] --> R[Knowledge retrieval]
    K --> R
    R --> A[LLM or Agent]
    A --> O[Grounded answer]
```

Suggested setup:

1. Create a knowledge base and upload documents you have permission to use.
2. Configure indexing, embeddings and retrieval settings.
3. Connect knowledge retrieval to the application using the supported configuration for its application type.
4. Instruct the model to answer from retrieved content and acknowledge missing information.
5. Test relevant and out-of-scope questions.

Example questions: What is a LangChain chain? What is a retriever? How does tool calling work?

The exact knowledge source, retrieval settings and agent tools are not confirmed by the Studio screenshot.

## 7. Exporting and importing Dify DSL

Dify application DSL exports are generally YAML files containing application configuration. Menu labels can vary by version.

### Export

1. Open an application in Dify Studio.
2. Open its application menu and select Export DSL.
3. Save the exported YAML file in the appropriate repository folder.
4. Inspect the file for credentials, private endpoints, sensitive prompts and personal information before committing.

### Import

1. Open Dify Studio and choose the option to import a DSL file.
2. Select the exported YAML file.
3. Install any required plugins and configure model providers, tools and credentials.
4. Reconnect knowledge bases or external services where necessary.
5. Test the application before publishing it.

DSL export is not necessarily a complete backup of knowledge documents, credentials, external services or runtime history. Record these dependencies separately without exposing secrets.

## 8. Recommended repository structure

```text
dify-ai-learning/
├── README.md
├── .gitignore
├── applications/
│   ├── completion/
│   │   └── Slogan_Generator.yml
│   ├── chatflow/
│   │   └── HumanHistoryBoT.yml
│   ├── workflow/
│   │   └── ResearchAnalyticWorkFlow.yml
│   └── agents/
│       ├── TradeAnalyticAgent.yml
│       └── LangChainTeacher.yml
└── screenshots/
```

This is a proposed layout. Use the actual exported filenames or rename them consistently. The YAML files are to be exported from Dify; they are not generated by this README.

Suggested `.gitignore`:

```gitignore
.env
.env.*
!.env.example
*.pem
*.key
__pycache__/
.DS_Store
```

### Commit to GitHub

Create an empty GitHub repository, place this README and the reviewed DSL exports in your local repository, then run:

```bash
git init
git add .
git diff --cached
git commit -m "Add Dify AI and agentic AI learning applications"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/dify-ai-learning.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username. If the repository already exists locally, skip initialization and remote creation as appropriate. Never commit API keys or access tokens.

## 9. Learning roadmap

- [x] Explore Completion, Chatflow, Workflow and Agent application types.
- [x] Create five applications in Dify Studio.
- [ ] Verify exported DSL files and reproducible imports.
- [ ] Validate knowledge retrieval and grounded answers.
- [ ] Integrate real-time research tools.
- [ ] Explore conditional branching, iteration and error handling.
- [ ] Explore structured JSON outputs and API integration.
- [ ] Explore MCP integration and multi-agent orchestration.
- [ ] Evaluate response quality, latency, token usage and cost.
- [ ] Explore production deployment, security and observability.

## 10. Resources

- Dify documentation: https://docs.dify.ai/
- Dify Cloud: https://cloud.dify.ai/
- Dify open-source repository: https://github.com/langgenius/dify
- LangChain documentation: https://docs.langchain.com/

## Documentation status

The five application names, types and objectives are based on the Dify Studio screenshot and the research workflow learning discussion. Detailed configurations, prompts, architecture diagrams and test cases are suggested learning examples, not verified reproductions of the exported DSL files. Update this README after checking the actual exports and successful test runs.
