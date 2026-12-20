# Multi-Agent Customer Support System with Amazon Bedrock AgentCore

An enterprise-style customer support system for a fictional retailer (NovaMart), built with the Strands Agents SDK and deployed on Amazon Bedrock AgentCore Runtime. An orchestrator agent routes each request to specialist agents, a policy agent retrieves answers from three knowledge bases in parallel, a shared workflow state in DynamoDB keeps the agents consistent, and Bedrock Guardrails and X-Ray tracing cover safety and observability.

> This project was completed as part of the Agentic Engineer Nanodegree (Udacity, AWS AI & ML Scholarship). This repo contains only the code and design I wrote. Course starter files (configuration, infrastructure templates, seed data, the terminal trace UI, the observability layer, and the automated test suite) are not included.

## What it does

| Customer request | Route |
|---|---|
| "I want to return my order ORD-27176" | Orchestrator → Inventory → Refund → Communication |
| "What is the return policy for premium customers?" | Orchestrator → Policy (3 parallel knowledge-base retrievers) → Communication |
| "What is my tier?" / "Am I premium?" | Orchestrator → Inventory → Communication |
| "How much are 5 items at $29.99 with 10% off?" | Orchestrator → Communication (no data or policy lookup) |

## Architecture

Refer to achitecture.png

| Agent | Model | Responsibility |
|---|---|---|
| **Orchestrator** | Claude Haiku 4.5 | Routes requests and never writes the customer reply |
| **Inventory** | Claude Sonnet 4.5 | Retrieves order and customer facts only, with no decisions |
| **Policy** | Claude Sonnet 4.5 | Coordinates parallel retrieval and answers only from retrieved passages |
| **Refund** | Claude Sonnet 4.5 | Decides eligibility by tier and order age, and initiates approved returns |
| **Communication** | Claude Sonnet 4.5 | Writes the final reply from the accumulated workflow state |

## Implementation highlights

### Orchestration with strict routing rules

The orchestrator prompt encodes six routing rules and the key constraint that it **never writes the final answer itself**. Every request starts with `initialize_session`. Every request ends with the Communication agent, even for pure math questions. Account questions go to the Inventory agent rather than the Policy agent, because the Policy agent only knows policy text and has no customer data. The orchestrator runs at temperature 0.0 so routing is deterministic.

### Shared workflow state with optimistic locking

Each routing tool reads the session's state, calls its worker agent, and writes the result back to a DynamoDB `WorkflowState` record:

- Writes are conditional on a `version` counter, so concurrent updates can't silently overwrite each other.
- A version conflict triggers a fresh read, a short backoff, and up to three retries before failing loudly.
- Session creation uses `attribute_not_exists`, so re-initializing a session is safe.
- Records expire automatically after 24 hours (DynamoDB TTL).

### Parallel multi-agent RAG

The Policy agent owns three retriever sub-agents (returns, shipping, warranty), each tied to its own Knowledge Base. `search_all_policies` fans out to all three with a `ThreadPoolExecutor` and merges the results under labeled headings.

- Retrievers are told to return passages verbatim with sources, so they can't editorialize.
- A failure in one retriever is captured as a message for that domain instead of crashing the others.
- The coordinator answers only from the retrieved passages, cites which policy document each fact came from, and says so plainly when the passages don't answer the question.

### Clear separation of roles

- **The Inventory agent reports facts and never decides.** The Refund agent decides but never looks up data on its own.
- **Order age is computed in code, not by the model.** The Refund agent's context tool calculates `order_age_days` from the stored order date. The prompt forbids the model from doing date math, which removes a common source of eligibility errors (30-day window for Standard, 60-day for Premium).
- **The Refund agent can't ask the customer questions.** It decides and acts on the data it has, which keeps the flow predictable between agents.
- **The Communication agent never exposes internals.** It is instructed not to mention agents, tools, or sessions, and the context tool strips internal fields (version, TTL, timestamps) before the model sees the state.

### Guardrails

I created a Bedrock Guardrail in code (idempotently, then published as a numbered version) with:

- **Content filters:** high strength for sexual, violent, and hateful content; medium for insults and misconduct, on both input and output.
- **PII handling:** card and Social Security numbers are blocked; emails and phone numbers are anonymized.
- **Topic blocking:** competitor products, pricing negotiations, and legal threats.
- **Profanity filtering:** the managed word list.


### Deployment, memory, and observability

- **Runtime:** deployed with the AgentCore CLI as an HTTP runtime, with the knowledge base IDs, log group, and guardrail passed in as runtime environment variables.
- **Memory:** an AgentCore Memory resource with a session-summary strategy and 7-day retention.
- **Observability:** INFO-level logs to CloudWatch and X-Ray tracing at 100% sampling for development. Each request shows up as an orchestrator-to-worker-to-knowledge-base call chain on the X-Ray service map.

## Testing

I tested at three levels:

1. **Automated course test suite**, run per task and end to end. 
2. **Live scenarios** against the three routes in the table above (return, policy question, math).
3. **Observability check**, confirming each request produces a trace on the X-Ray service map.


## Repository contents

```
.
├── README.md
├── architecture.png            # Agent architecture diagram
├── agent_orchestrator.py       # My implementation: agents, routing, guardrail, deployment, memory, observability
└── tests_all_results.txt       # Test results
└── xray_service_map.png        # X-Ray service map
```

The orchestrator imports helper modules and configuration supplied by the course, which are not included, so this repo shows the design and implementation rather than being runnable as-is.

## What I learned

- Splitting responsibilities (facts vs. decisions vs. communication) makes agent prompts shorter and failures easier to trace.
- Anything deterministic, like date math, belongs in code rather than in a prompt.
- Shared state needs concurrency control as soon as more than one agent writes to it.
- Guardrail topic definitions need to be tested against legitimate requests, not only the content they should block.
- Tracing makes a multi-agent system debuggable: the service map shows exactly which agent handled which step.

## Tech

Amazon Bedrock AgentCore (Runtime, Memory) · Amazon Bedrock Knowledge Bases · Amazon Bedrock Guardrails · Strands Agents SDK · Anthropic Claude Haiku 4.5 and Sonnet 4.5 · Amazon DynamoDB · AWS X-Ray · Amazon CloudWatch · Python
