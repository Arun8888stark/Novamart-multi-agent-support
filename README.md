# NovaMart Multi-Agent Customer Support

A production-style multi-agent customer support system built with the Strands Agents SDK and Amazon Bedrock AgentCore.

## Architecture

An Orchestrator (Claude Haiku 4.5) routes each request to specialist worker agents (Claude Sonnet 4.5):

- **InventoryAgent**: looks up orders and customer tiers in DynamoDB
- **PolicyAgent**: parallel multi-agent RAG over three Bedrock Knowledge Bases (returns, shipping, warranty) using ThreadPoolExecutor
- **RefundAgent**: decides return eligibility (Standard 30 days, Premium 60 days)
- **CommunicationAgent**: writes the final customer-facing reply

Agents share a DynamoDB WorkflowState record that uses optimistic locking.

## Platform features

- Deployed to AgentCore Runtime (PUBLIC, HTTP) with the AgentCore CLI
- Bedrock Guardrail covering content filters, PII, denied topics and profanity
- AgentCore Memory with a session-summary strategy and 7-day retention
- CloudWatch logging and X-Ray distributed tracing

## Repository contents

- `src/agent_orchestrator.py`: completed implementation
- `.env`: Knowledge Base IDs, runtime ARN and guardrail configuration
- `screenshots/`: test results (120/120) and the X-Ray Service Map

## Results

All automated tests pass (120/120). The X-Ray Service Map shows `NovaMart-Orchestrator` connected to each worker agent and the Knowledge Base nodes.
