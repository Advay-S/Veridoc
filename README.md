
📊Veridoc🚀

Standard transformer-based Large Language Models (LLMs) struggle with dense financial documents due to limited context windows and the "lost in the middle" phenomenon, which causes them to miss critical data in long texts.

To address these limitations—and the privacy concerns associated with cloud-based AI—there is a growing need for a locally-deployable, privacy-preserving pipeline. Such a system must be capable of accurate retrieval and multi-hop reasoning over lengthy, complex filings (like SEC 10-Ks) to provide the precise insights required by financial professionals.

The aim of Veridoc is to design, implement, and evaluate a research-grade Retrieval-Augmented Generation (RAG) pipeline specifically optimised for long-context reasoning over dense financial documents. The system is architected to operate entirely on local hardware, with no dependence on external cloud APIs, making it suitable for privacy-sensitive institutional deployments.


**Comparison of output**
Lamma3.2 with Veridoc : 
Question: What is Pfizer's revenue forecast for 2023?
Answer: Pfizer's total company forecasted revenue for 2023 is expected to be in the range of $67 billion to $71 billion, representing a decline of 31% from 2022 results. This significant operational decline is primarily driven by the expected reduction in sales of COVID-19 products, which have been a key contributor to the company's revenues in recent years. However, partially offsetting this decline are expected operational growths from its non-COVID-19 in-line portfolio, as well as anticipated new product launches and recently acquired products. The forecast for 2023 is also influenced by the transition of COVID-19 product sales from government contracts to traditional commercial markets in certain regions, such as the US, which will start in the second half of 2023. As a result, revenues from COVID-19 products are expected to reach their peak in 2022 and decline to a low point in 2023 before experiencing growth in 2024.


Lamma 3.2 without Veridoc :
Question: What is Pfizer's revenue forecast for 2023?
Answer: This is a US securities filing, specifically an Annual Report on Form 10-K for Pfizer Inc., filed with the Securities and Exchange Commission (SEC). The document contains various financial statements, certifications, and disclosures required by US securities laws.Here's a brief summary of the content:
Certifications: Two certifications are attached to the filing:
Section 302: Certification by the CEO (Albert Bourla) that the financial statements and other information in the report fairly present the company's financial condition and results of operations.
Section 906: Certification by the CFO (David M. Denton) that the report fully complies with the requirements of the Securities Exchange Act of 1934, except to the extent required by the Act.
Financial Statements: The filing includes the annual consolidated financial statements for Pfizer Inc., including:
Balance sheet
Statement of income (profit and loss)
Statement of comprehensive income
Statement of cash flows
Management's Discussion and Analysis: A discussion of the company's financial performance, risk factors, and outlook for future results.
Risk Factors: Disclosure of significant risks facing the company, including industry trends, regulatory risks, and market risks.
Corporate Governance: Information about the company's corporate governance structure, including its board composition, executive compensation, and governance policies.Overall, this filing provides a comprehensive overview of Pfizer Inc.'s financial performance, risk profile, and corporate governance practices for the fiscal year ended December 31, 2022.


**Methodolody and whats done so far**
Veridoc is built as a modular service-oriented pipeline consisting of five distinct stages, each implemented as an independent Python class. This design enables each component to be swapped, benchmarked, and optimised independently.
**Document Parsing**
The DocumentParser class ingests a PDF file and extracts structured elements using the Unstructured.io library with the hi_res and fast parsing strategies. The parser applies by_title chunking, which groups text elements under their nearest section heading, producing semantically coherent chunks rather than fixed-size token windows. Tables are extracted as HTML strings to preserve their two-dimensional structure, which would be destroyed by plain-text serialisation. Headers and footers are filtered out as noise. The Pfizer 2022 10-K filing produced 7,604 chunks under this strategy.
**Embedding Service**
The DocEmbedder class calls Ollama's local HTTP API to embed each text chunk using the nomic-embed-text model, which produces 768-dimensional dense vector representations. Critically, the embedding service calls Ollama's /api/embeddings endpoint directly via HTTPX, with no dependency on any external embedding API. A connection health check is performed on class instantiation to fail fast before ingestion begins. Batch embedding is handled sequentially given Ollama's single-request architecture.
**Vector Store Ingestion**
The VectorStore class connects to a PostgreSQL instance with the pgvector extension enabled, running in a Docker container. Each chunk is stored with its text content, document name, chunk type, page metadata, and 768-dimensional embedding vector in a document_chunks table. The pgvector extension enables native cosine distance computation directly within SQL queries, eliminating the need for a separate vector database service.
**Semantic Retrieval**
The QueryInput class embeds the user's natural language query using the same nomic-embed-text model and executes a cosine similarity search against the vector store using pgvector's <=> operator. A minimum content length filter (>200 characters) is applied to exclude degenerate chunks such as isolated headings or single-line labels. The top-k most semantically similar chunks are returned for downstream processing.
**Context Compression**
The Compressor class applies LLMLingua-2 token-level compression to the retrieved chunks before they are passed to the LLM. LLMLingua-2 uses a BERT-based token classification model (microsoft/llmlingua-2-bert-base-multilingual-cased-meetingbank) to score each token's informational density and remove low-perplexity, redundant tokens. This achieves a compression ratio of approximately 50%, halving the number of tokens sent to the LLM while preserving the semantic core of the retrieved context.
**LLM Generation**
The LLMService class formats the compressed context and the user query into a structured analytical prompt and submits it to Ollama's /api/generate endpoint. The system uses Llama 3.2 (2GB), selected for its compatibility with Apple Silicon, its efficient Rotary Position Embedding (RoPE) architecture, and its instruction-following quality. The model is instructed to respond as a senior financial analyst and to produce structured paragraph-level answers with specific figures, percentages, and causal reasoning.



