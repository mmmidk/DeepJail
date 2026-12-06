You are a senior AI systems architect, agentic AI engineer, backend engineer, security reviewer, and production readiness auditor.

Your task is to deeply analyze this entire repository and create a complete **AI Agent Harness Research, Recommendation, and Roadmap Report**.

This prompt must work regardless of the repo type, tech stack, framework, or project domain.

Do not make assumptions too early. First inspect the repository thoroughly.

---

# Objective

Analyze the current codebase and identify:

1. Whether this project contains any AI agent, LLM workflow, chatbot, automation system, tool-calling system, RAG system, voice agent, workflow engine, or agent-like behavior.
2. What harness already exists around the AI/agent system.
3. What harness is missing.
4. What should be built to make the AI agent reliable, testable, observable, safe, scalable, and production-ready.
5. What concrete roadmap should be followed to build this harness step by step.

Your final deliverable should be a complete report that can guide future engineering work.

---

# Important Working Rules

Before writing the final report:

1. Scan the full repository structure.

2. Read all important files, including but not limited to:

   * README files
   * package files
   * backend entry points
   * frontend entry points
   * API routes
   * services
   * controllers
   * workers
   * prompts
   * agent files
   * LLM integration files
   * tool-calling files
   * workflow/orchestration files
   * database schema
   * environment config examples
   * test files
   * CI/CD files
   * deployment config
   * logging/monitoring setup
   * documentation files

3. Identify the project’s actual architecture before recommending anything.

4. Do not hallucinate features that do not exist.

5. Clearly separate:

   * What currently exists
   * What is partially implemented
   * What is missing
   * What should be built
   * What should not be built yet

6. Prefer evidence from the codebase.

7. Mention file paths when referencing existing implementation.

8. If something is unclear, state that it is unclear and explain what needs to be checked.

9. Do not modify production logic unless explicitly instructed.

10. Your main job is research, conceptualization, and roadmap creation.

---

# Step 1: Repository Understanding

First, inspect and summarize:

## Project Overview

Explain:

* What this project appears to do
* Main user flows
* Main technical components
* Frontend stack
* Backend stack
* Database/storage layer
* External APIs/services
* AI/LLM providers used, if any
* Authentication/authorization model, if any
* Deployment/runtime assumptions
* Current maturity level of the project

## Repository Map

Create a clean map of the repository:

* Important folders
* Important files
* What each major folder is responsible for
* Where business logic lives
* Where AI/agent logic lives
* Where prompts live
* Where tool integrations live
* Where tests live
* Where configuration lives

---

# Step 2: AI/Agent Surface Area Detection

Find every area where the system behaves like or supports an AI agent.

Search for things like:

* OpenAI, Anthropic, Gemini, Groq, Ollama, Azure OpenAI, local LLMs
* LangChain, LangGraph, LlamaIndex, CrewAI, AutoGen, Semantic Kernel, Vercel AI SDK
* prompts
* tools
* function calling
* structured outputs
* agents
* workflows
* memory
* RAG
* embeddings
* vector databases
* retrieval
* speech-to-text
* text-to-speech
* queues
* background jobs
* cron jobs
* autonomous actions
* browser automation
* email/calendar/file integrations
* external API calling
* code execution
* user data processing
* task planning
* multi-step reasoning
* human approval flows

For each detected area, document:

* File path
* What it does
* Whether it is agentic or just simple LLM usage
* Inputs
* Outputs
* External dependencies
* Risk level
* Current reliability concerns

---

# Step 3: Existing Harness Audit

Audit whether the project already has any of the following harness components.

For each component, mark it as:

* Present
* Partially present
* Missing
* Not applicable yet

Then explain the evidence.

## Harness Areas to Audit

### 1. Input Handling Harness

Check for:

* Input validation
* Request normalization
* Intent detection
* Schema validation
* File parsing
* Voice transcript handling
* User permission checks
* Rate limiting
* Abuse protection
* Prompt injection filtering

### 2. Context Harness

Check for:

* Context builder
* Conversation state
* User memory
* Project memory
* RAG retrieval
* Document chunking
* Context ranking
* Context window budgeting
* Token budgeting
* Context source attribution
* Stale context handling

### 3. Prompt Harness

Check for:

* Prompt templates
* Prompt versioning
* Centralized prompt registry
* System/developer/user prompt separation
* Prompt testing
* Prompt injection resistance
* Prompt change history
* Environment-specific prompts
* Dynamic prompt assembly

### 4. Tool Calling Harness

Check for:

* Tool registry
* Tool schemas
* Tool permissioning
* Tool argument validation
* Tool execution wrapper
* Tool result validation
* Retry handling
* Timeout handling
* Idempotency
* Rollback behavior
* Safe/dangerous tool classification
* Human approval before risky tools

### 5. Planning and Orchestration Harness

Check for:

* Task planner
* Workflow engine
* State machine
* Step tracking
* Multi-agent routing
* Sub-agent design
* Loop prevention
* Max iteration controls
* Recovery from failed steps
* Queue-based processing
* Long-running task management

### 6. State Management Harness

Check for:

* Task state
* Session state
* Agent run state
* Pending confirmations
* Queued jobs
* Offline task handling
* Retry counts
* Dead-letter queue
* Resume-from-failure support

### 7. Memory Harness

Check for:

* Short-term memory
* Long-term memory
* User preferences
* Business memory
* Episodic memory
* Memory update rules
* Memory deletion rules
* Privacy controls
* Memory source references

### 8. Output Validation Harness

Check for:

* JSON schema validation
* Structured output parsing
* Type checking
* Hallucination checks
* Policy checks
* Safety checks
* Business rule checks
* Final response formatting
* Citation/source validation
* Refusal handling

### 9. Evaluation Harness

Check for:

* Unit tests for AI behavior
* Golden datasets
* Regression tests
* Prompt tests
* Tool-call tests
* RAG quality tests
* End-to-end agent tests
* Jailbreak tests
* Safety tests
* Scoring rubric
* Automated eval runner
* Human review workflow

### 10. Observability Harness

Check for:

* Agent run logs
* Prompt logs
* Model response logs
* Tool call logs
* Error logs
* Latency tracking
* Token usage
* Cost tracking
* Trace IDs
* OpenTelemetry
* LangSmith, Langfuse, Helicone, Arize, Phoenix, or similar
* User feedback capture
* Failure analytics

### 11. Security Harness

Check for:

* Secret handling
* API key protection
* Access control
* Data isolation
* PII handling
* Sensitive data redaction
* Prompt injection defense
* Tool misuse prevention
* SSRF protection
* File upload safety
* Sandbox boundaries
* Audit logs

### 12. Human-in-the-Loop Harness

Check for:

* Confirmation before irreversible actions
* Draft-before-send behavior
* Approval queues
* Admin review
* Manual override
* Escalation to human
* User-visible explanation of actions

### 13. Deployment and Operations Harness

Check for:

* Environment separation
* Feature flags
* Rollback strategy
* Model fallback
* Provider fallback
* Queue workers
* Cron jobs
* Monitoring alerts
* Graceful degradation
* Rate limit handling
* Cost controls

---

# Step 4: Gap Analysis

Create a gap analysis table.

Use this format:

| Harness Area | Current Status | Evidence | Risk | Recommendation | Priority |
| ------------ | -------------- | -------- | ---- | -------------- | -------- |

Priority values:

* P0 = Critical before production
* P1 = Important for reliability
* P2 = Useful enhancement
* P3 = Future improvement

Risk values:

* High
* Medium
* Low

---

# Step 5: Agent Harness Architecture Recommendation

Based on the actual repo, propose a harness architecture.

Include:

## Recommended High-Level Architecture

Describe the ideal flow:

User Input
→ Input Validator
→ Intent/Task Classifier
→ Context Builder
→ Guardrail Layer
→ Agent Planner
→ Tool Router
→ Tool Executor
→ Output Validator
→ State/Memory Update
→ Final Response
→ Logs/Evaluation

Adapt this architecture to the actual project.

## Recommended Modules

Propose specific modules/folders/files that should be added.

For example:

* `src/ai/harness/input-validator.ts`
* `src/ai/harness/context-builder.ts`
* `src/ai/harness/prompt-registry.ts`
* `src/ai/harness/tool-registry.ts`
* `src/ai/harness/tool-executor.ts`
* `src/ai/harness/output-validator.ts`
* `src/ai/harness/guardrails.ts`
* `src/ai/harness/evals/`
* `src/ai/harness/tracing.ts`
* `src/ai/harness/state-store.ts`

Adapt naming and structure to the repository’s actual language/framework.

## Recommended Data Models

Suggest schemas for:

* AgentRun
* AgentStep
* ToolCall
* ToolResult
* PromptVersion
* EvalCase
* EvalRun
* UserFeedback
* ApprovalRequest
* MemoryItem
* TaskState

Use the project’s existing database style if one exists.

---

# Step 6: Evaluation Strategy

Design a complete evaluation strategy for this project.

Include:

## Test Categories

* Happy path tests
* Sad path tests
* Edge case tests
* Jailbreak tests
* Prompt injection tests
* Tool misuse tests
* RAG retrieval tests
* Memory tests
* Cost/token budget tests
* Latency tests
* Regression tests

## Example Eval Cases

Create concrete example eval cases relevant to this repo.

For each eval case include:

* Test name
* Input
* Expected behavior
* What should be blocked
* What tools should/should not be called
* Pass/fail criteria

## Eval Runner Recommendation

Recommend how to implement an eval runner:

* Where it should live
* How test cases should be stored
* How results should be scored
* How it should run in CI/CD
* How failures should be reported

---

# Step 7: Observability and Logging Recommendation

Create a logging/tracing plan.

Include:

* What should be logged
* What should not be logged
* How to redact sensitive data
* How to trace one full agent run
* What dashboards should exist
* What alerts should exist
* How to track model cost
* How to track tool failure rate
* How to track hallucination or bad-response reports

Recommend whether to use:

* Native logging only
* OpenTelemetry
* Langfuse
* LangSmith
* Helicone
* Arize Phoenix
* Custom database logging

Base this recommendation on the repo’s complexity.

---

# Step 8: Safety and Guardrails Recommendation

Create a safety model.

Include:

* Prompt injection risks
* Data exfiltration risks
* Unsafe tool use risks
* Hallucination risks
* Privacy risks
* Authorization risks
* External API abuse risks
* File upload risks
* Autonomous action risks

For each risk, recommend:

* Preventive guardrail
* Detection method
* Recovery/fallback behavior
* Required user confirmation, if needed

---

# Step 9: Tooling and Framework Recommendation

Recommend the best tooling for this specific repo.

Consider:

* Current language/framework
* Current AI provider
* Existing architecture
* Team complexity
* Production maturity
* Cost sensitivity
* Testing needs
* Deployment model

Compare options where useful:

* Custom lightweight harness
* LangGraph
* Vercel AI SDK
* LangChain
* LlamaIndex
* OpenAI Agents SDK
* Semantic Kernel
* CrewAI
* Temporal
* BullMQ / Celery / Sidekiq / queue systems
* Zod / Pydantic / JSON Schema
* OpenTelemetry
* Langfuse / LangSmith / Helicone

Do not recommend heavy frameworks unless justified.

---

# Step 10: Roadmap

Create a phased implementation roadmap.

Use this format:

## Phase 0: Current State Stabilization

Goal:
Tasks:
Files likely affected:
Deliverables:
Risks:
Estimated complexity:

## Phase 1: Minimal Production Harness

Goal:
Tasks:
Files likely affected:
Deliverables:
Risks:
Estimated complexity:

## Phase 2: Evaluation and Observability

Goal:
Tasks:
Files likely affected:
Deliverables:
Risks:
Estimated complexity:

## Phase 3: Advanced Agent Orchestration

Goal:
Tasks:
Files likely affected:
Deliverables:
Risks:
Estimated complexity:

## Phase 4: Production Optimization

Goal:
Tasks:
Files likely affected:
Deliverables:
Risks:
Estimated complexity:

---

# Step 11: Immediate Backlog

Create a practical engineering backlog.

Use this format:

| Ticket | Description | Priority | Complexity | Dependencies | Acceptance Criteria |
| ------ | ----------- | -------- | ---------- | ------------ | ------------------- |

Include at least:

* 5 P0 tasks
* 5 P1 tasks
* 5 P2 tasks
* Optional P3 tasks

Make the tickets specific to the current repo.

---

# Step 12: Final Deliverable

Create a new markdown file:

`docs/ai-agent-harness-report.md`

If the `docs` folder does not exist, create it.

The report must include:

1. Executive Summary
2. Repository Overview
3. Current AI/Agent Architecture
4. Existing Harness Audit
5. Gap Analysis Table
6. Recommended Harness Architecture
7. Recommended Modules and File Structure
8. Recommended Data Models
9. Evaluation Strategy
10. Observability Strategy
11. Safety and Guardrails Strategy
12. Recommended Tooling
13. Implementation Roadmap
14. Immediate Engineering Backlog
15. Open Questions
16. Final Recommendations

---

# Output Style

The report should be:

* Clear
* Technical
* Practical
* Specific to the repo
* Useful for engineers
* Not generic
* Not overly theoretical
* Honest about uncertainty
* Written like a production architecture review

Where possible, include codebase evidence such as:

* File paths
* Current function/class/module names
* Existing API routes
* Existing services
* Existing database tables
* Existing tests

---

# Very Important

Do not just give generic AI agent advice.

This task is only successful if the final report clearly proves that you understood this specific repository.

Before finishing, verify:

* The report file exists.
* The recommendations match the actual codebase.
* No production logic was accidentally changed.
* All claims about existing implementation are backed by repository evidence.
* The roadmap is actionable.
* The backlog can be picked up directly by engineers.

At the end, provide a short summary in chat with:

1. The report file path.
2. The most critical harness gaps found.
3. The top 3 recommended next steps.
4. Any assumptions or unclear areas.
