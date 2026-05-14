# DeFi Intelligence Agent

A senior-level multi-tool RAG agent built in Flowise that combines retrieval-augmented generation over DeFi protocol whitepapers with multi-source web search. Designed for DeFi researchers, crypto fund analysts, and treasury managers doing protocol due diligence.

## What it does

Answers complex DeFi research questions by intelligently routing between five capabilities:

- **Protocol whitepaper RAG**: Retrieves technical content from Aave V3, Compound III, Uniswap V4, MakerDAO, and Dai whitepapers
- **Real-time web search via Brave**: For current news, governance proposals, exploits, and breaking events
- **Authoritative web search via SerpAPI**: For official documentation, GitHub repos, and primary sources
- **Calculator**: For yield math, APR/APY conversions, percentage calculations
- **Conversation memory**: Multi-turn context across the session

The agent uses a system prompt with explicit routing rules to decide which tool to call for each query type.

## Architecture
[User Query]
                                   |
                                   v
                             [Tool Agent]
                                   |
        +----------+----------+----------+----------+
        |          |          |          |          |
        v          v          v          v          v
   [Retriever]  [Brave]   [SerpAPI]  [Calculator]  [Buffer Memory]
        |
        v
   [Jina AI Reranker]
        |
        v
   [Pinecone Vector Store]
        |
        v
   [OpenAI text-embedding-3-large]
        |
        v
   [DeFi Whitepapers: Aave, Compound, Uniswap, MakerDAO, Dai]
## Key design decisions

**Pinecone + Jina Reranker over plain vector search**: DeFi technical content is dense with specific terms ("scope 3 emissions", "liquidation threshold", "stable rate"). Single-vector cosine similarity often retrieves loosely related chunks. Adding Jina reranking on top of Pinecone's initial top-k retrieval dramatically improves precision on technical queries.

**Multiple web search tools (Brave + SerpAPI)**: Different search engines index different sources. Brave often catches crypto-specific community discussions and exploit alerts that Google misses. SerpAPI gives access to Google's structured results (knowledge panels, featured snippets) for finding authoritative sources. The agent uses both for cross-verification on important queries.

**Explicit routing rules in the system prompt**: Tool descriptions alone are unreliable for agent routing because LLMs can drift. Putting explicit routing rules in the system message ("for questions about X, use tool Y") significantly improves tool selection consistency.

**Snake_case retriever name with descriptive tool description**: Tool names like `defi_protocol_knowledge_base` are explicit and parseable. The description specifies exactly which protocols are in the knowledge base, preventing the agent from calling RAG for protocols not in the corpus.

**Return Source Documents enabled**: The retriever tool returns source citations alongside answers, providing an audit trail for compliance and trust.

**Temperature 0.3, not 0**: For DeFi research, the agent needs to make judgment calls about which tools to use and how to synthesize sources. Pure determinism (temp 0) makes the agent too rigid. 0.3 keeps it grounded while allowing reasoning flexibility.

**Buffer Memory over conversation chains**: For DeFi due diligence, users often follow up ("tell me more about that audit", "compare that to Aave"). Buffer Memory keeps the full conversation context simply and reliably.

## Stack

- **Orchestration**: Flowise Cloud (visual agent builder)
- **LLM**: OpenAI gpt-4o-mini (Tool Agent + RAG synthesis)
- **Embeddings**: OpenAI text-embedding-3-large (3072 dimensions)
- **Vector Store**: Pinecone Serverless (us-east-1, dense vectors, cosine metric)
- **Reranker**: Jina AI Rerank v2 (multilingual base)
- **Web Search**: Brave Search API + SerpAPI
- **Calculator**: Flowise built-in tool
- **Memory**: Flowise Buffer Memory

## Corpus

5 PDF documents ingested into Pinecone (142 chunks total):

1. Aave V3 Technical Paper
2. Compound III Whitepaper
3. Uniswap V4 Whitepaper
4. MakerDAO White Paper (The Maker Protocol)
5. MakerDAO's Multi-Collateral Dai (MCD) System

Chunking: Recursive Character Text Splitter, 1000 chars, 100 overlap.

## Verified test results

| Test | Tools used | Outcome |
|------|------------|---------|
| Aave V3 vs Compound III interest rate models | RAG (knowledge base) | Detailed technical comparison with LaTeX equations and citations to Aave V3 Technical Paper |
| Latest 2026 Uniswap governance proposals | Brave Search + SerpAPI | Multi-source synthesis citing The Block, CoinMarketCap, Yahoo Finance, AMBCrypto |

See `screenshots/` for the actual chat outputs.

## What I would improve for production

- **Add real-time price/TVL tools** via custom HTTP tools calling CoinGecko and DefiLlama APIs (skipped here due to time constraints, but the architecture supports them)
- **Add Tavily as a third search tool** for redundancy (UI quirks prevented integration in this build)
- **Move secret prompts to environment variables** rather than hardcoded in the Tool Agent node
- **Add LLM-as-judge eval harness** to measure answer quality across the corpus
- **Implement query decomposition** for multi-entity questions like "compare Aave and Compound risk frameworks"
- **Add agent observability** via LangSmith or similar to track tool calling patterns and failures
- **Implement caching** of expensive embedding calls and search results for repeat queries

## Files

- `chatflow/defi-intelligence-agent.json` — Exported Flowise chatflow, importable into any Flowise instance
- `prompts/system_prompt.md` — The production system prompt used in the Tool Agent
- `screenshots/` — Demo screenshots showing the agent in action

## Related projects

- [finsentiment-pipeline](https://github.com/vamkotss/finsentiment-pipeline) — Production LLM pipeline for financial news sentiment classification
- [financial-rag-sec-filings](https://github.com/vamkotss/financial-rag-sec-filings) — Self-hosted RAG over SEC 10-K filings with LangChain + FAISS
- [aws-bedrock-rag](https://github.com/vamkotss/aws-bedrock-rag) — Production AWS deployment of RAG using Bedrock Knowledge Bases + Lambda

## License

MIT