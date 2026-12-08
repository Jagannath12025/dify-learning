# Dify AI & Agentic AI — Hands-on Learning

## Overview

This repository documents my hands-on exploration of Dify for building LLM-powered applications, conversational assistants, knowledge-based agents and AI workflows. It serves as a practical learning reference and a collection of original Dify application packages (`.ifpkg`) and their extracted YAML DSL source files.

## Applications explored

| Application | Type | Purpose |
| --- | --- | --- |
| LangChainTeacher | Agent | Answer LangChain questions based on provided documents. |
| ResearchAnalyticWorkFlow | Workflow | Accept a topic and generate research analysis. |
| TradeAnalyticAgent | Agent | Research potential intraday stock candidates in the Indian market. |
| Chatflow: HumanHistoryBoT | Chatflow | Provide detailed information about human history. |
| Slogan_Generator | Completion | Generate slogans for finance-based companies using a company name. |

## Quick start — Import and run in Dify Cloud

All five applications are available in two formats. Import **either** file for an application, not both (each import creates a new app).

| Application | YAML source / DSL | Original application package |
| --- | --- | --- |
| LangChainTeacher | [YAML](./LangChainTeacher.yaml) | [IFPKG](./LangChainTeacher.ifpkg) |
| ResearchAnalyticWorkFlow | [YAML](./ResearchAnalyticWorkFlow.yaml) | [IFPKG](./ResearchAnalyticWorkFlow.ifpkg) |
| TradeAnalyticAgent | [YAML](./TradeAnalyticAgent.yaml) | [IFPKG](./TradeAnalyticAgent.ifpkg) |
| HumanHistoryBoT | [YAML](./HumanHistoryBoT.yaml) | [IFPKG](./Chatflow_%20HumanHistoryBoT.ifpkg) |
| Slogan_Generator | [YAML](./Slogan_Generator.yaml) | [IFPKG](./Slogan_Generator.ifpkg) |

1. Download the preferred `.ifpkg` or `.yaml` file using the links above (use GitHub's download/raw option, not the HTML preview).
2. Sign in to [Dify Cloud](https://cloud.dify.ai/) and select your target workspace. You need Editor access or higher.
3. Navigate to **Studio → Create → Import App** (or **Import DSL File**, depending on the interface version).
4. Select the local file upload option and upload the downloaded `.ifpkg` or `.yaml` file. Review the import preview if displayed, then confirm the import.
5. Open the imported application. Install any missing plugins, configure the required model provider and tool credentials, and reconnect any linked knowledge bases.
6. Use **Test Run**, **Preview** or the application's debugging panel to test it with sample input.
7. Publish the application if you want to make it available as a web app or API.

**Recommended:** Use `.ifpkg` for application portability and `.yaml` for reviewing prompts, editing DSL and tracking Git changes. Both formats are supported by current Dify import functionality. If an older installation does not accept `.ifpkg`, try the YAML instead, subject to DSL and node compatibility.

See [Dify release notes — portable application packages](https://github.com/langgenius/dify/discussions/44607) and [Dify documentation](https://docs.dify.ai/) for more information.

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

## 7. Exporting and importing Dify applications

### File formats

| File | Purpose |
| --- | --- |
| `.ifpkg` | Original Dify application package. A ZIP-based archive containing the DSL and supported package metadata/resources. |
| `.yaml` | Human-readable Dify DSL (Domain-Specific Language) containing application settings, prompts, variables, model references and workflow nodes where applicable. |

The five `.yaml` files in this repository were extracted directly from `app.yaml` inside their corresponding `.ifpkg` packages, without changing the original DSL.

### Export from your workspace

1. Open the app in Dify Studio.
2. Choose **Export App** from the application menu (older interfaces may use **Export DSL**).
3. Save the `.ifpkg` package or YAML DSL if that export option is available.
4. If you have a package and want its YAML source, open a copy as a ZIP archive, extract `app.yaml` and rename it to match the application name.
5. Review both formats for secrets or confidential information before committing.

### Import into another workspace

Follow the [Quick start](#quick-start--import-and-run-in-dify-cloud) instructions above. Importing an application creates a new app in the selected workspace. For an existing Workflow or Chatflow, use its in-app import option only if you intend to replace its draft configuration.

Application exports are not complete workspace backups. Linked knowledge bases and their documents, model/tool credentials, service API keys and runtime logs are not included as reusable workspace resources. Reconfigure dependencies after import. In particular, reconnect the LangChainTeacher knowledge source and configure the required tools for TradeAnalyticAgent.

Do not export secret environment variable values for public sharing. Review the DSL and package before pushing them to GitHub.

## 8. Repository structure

The following root-level layout keeps each original application package next to its readable YAML source. The file links in the Quick start section assume this structure.

```text
dify-learning/
├── README.md
├── Chatflow_ HumanHistoryBoT.ifpkg
├── HumanHistoryBoT.yaml
├── LangChainTeacher.ifpkg
├── LangChainTeacher.yaml
├── ResearchAnalyticWorkFlow.ifpkg
├── ResearchAnalyticWorkFlow.yaml
├── Slogan_Generator.ifpkg
├── Slogan_Generator.yaml
├── TradeAnalyticAgent.ifpkg
└── TradeAnalyticAgent.yaml
```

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

Clone the existing repository if you have not already done so:

```bash
git clone https://github.com/Jagannath12025/dify-learning.git
cd dify-learning
```

Copy the updated README and extracted YAML files into the repository root. Keep the original `.ifpkg` packages. Review the files for sensitive information, then run:

```bash
git add README.md *.yaml *.ifpkg
git diff --cached
git commit -m "Document Dify Cloud import and add YAML source files"
git push
```

## 9. Learning roadmap

- [x] Explore Completion, Chatflow, Workflow and Agent application types.
- [x] Create five applications in Dify Studio.
- [x] Extract original YAML DSL from all five application packages.
- [ ] Verify reproducible imports and runtime execution in Dify Cloud.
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

The original packages and extracted YAML DSL files are the authoritative application configurations. Each extracted YAML was checked against its package’s `app.yaml`. The detailed setups, prompts, diagrams and test cases in this README remain illustrative learning examples. Import and runtime execution in Dify Cloud have not been tested as part of this documentation update. Verify dependencies and test each application after import.
