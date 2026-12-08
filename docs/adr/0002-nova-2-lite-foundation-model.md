# Use Amazon Nova 2 Lite as the Foundation Model

We configured `fact_checker/agent.py` to use **Amazon Nova 2 Lite** (`us.amazon.nova-2-lite-v1:0` cross-region inference profile) exclusively via LangChain's `ChatBedrockConverse` client. Keeping both LLM reasoning and the **Amazon Bedrock AgentCore Gateway Web Search** tool (`web-search-tool___WebSearch`) native to Amazon Bedrock enables unified AWS IAM authentication, least-privilege IAM scoping to the Nova 2 Lite inference profile and foundation model, and low-latency tool calling for skeptical fact verification.
