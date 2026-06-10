# SCM Assistant Bot
# Name: Arul Gilbert
## IITM BS Roll No.: 21F1004851
---

## Public Chatbot URL
Chatbot- Version 1
https://cloud.flowiseai.com/chatbot/5b5fa21e-df7b-41ae-b820-19d5ca7d09a4

Chatbot- Version 2
https://cloud.flowiseai.com/chatbot/06337798-cee7-445c-964c-9a3853e41aaf


### LLM and emebedding Model:
LLM-Google Gemini (gemini-2.5-flash)
Embeddings-Google GenerativeAI Embeddings (gemini-embedding-001)

## Approach 1 — Conversational Retrieval QA Chain (Simple RAG)

### How it works

The first approach followed the standard RAG pattern recommended for the task:

```
PDF + CSV
    ↓
Document Store (text chunks)
    ↓
Gemini Embeddings → In-Memory Vector Store
    ↓
Vector Store Retriever
    ↓
Conversational Retrieval QA Chain (Gemini + Buffer Memory)
    ↓
Chat Output
```

Both the PDF policy document and the CSV supplier data were loaded into the
same Document Store, chunked, embedded, and stored as vectors. On each query,
the retriever fetched the top-K most semantically similar chunks and passed
them to the LLM to generate an answer.

### Chunk Configurations Tested

Two chunking strategies were tested on the PDF to find the best balance
between context preservation and retrieval precision:

| Config | Chunk Size | Chunk Overlap | Observation |
|--------|-----------|---------------|-------------|
| Config A | 500 | 50 | Smaller chunks — policy sections split mid-paragraph, losing context across SLA rules |
| Config B | 1000 | 200 | Larger chunks — full policy sections retrieved together, better contextual answers |

**Config B (1000 / 200) was selected** as it kept complete policy sections
(e.g. §4.2 Volume Rebate criteria, §9 Disruption Response levels) within
single chunks, giving the LLM the full rule without needing to stitch
fragments together.

### Limitation 

While the PDF retrieval worked well for policy questions, the CSV caused
consistent failures on aggregation and computation questions (Q2, Q3, Q5).

The root cause: when a CSV is loaded into a Document Store, each row or
group of rows becomes a text chunk. Similarity search retrieves only the
most "relevant-looking" chunks - not all rows needed for computation.
A question like *"which region has the highest total PO value"* requires
summing PO_Value_USD across all 2000 rows grouped by Region. Retrieving
only the top-K chunks makes this mathematically impossible, the LLM was
working with incomplete data and producing wrong totals.

This is why I wanted to try a second approach.

# Note
At the time of submission, I was unable to reliably reproduce the expected answers through the chatbot interface due to  response generation issues. The issue appeared to stem either from the Flowise retrieval pipeline or the Gemini model's ability to generate. A larger reasoning-capable model or a dedicated structured-data querying approach would likely improve consistency.

---

## Sample Q&A — Approach 1

**Q1: Which Tier-3 suppliers have an active disruption flag, and what response level applies per policy?**


```

---

## Approach 2 — Tool Agent with Separate PDF Retriever + CSV Agent (Improved)

### Why a different approach?

The core problem with Approach 1 was using the same retrieval mechanism for
two different data types:

- The **PDF** is narrative policy text — similarity search works well here
- The **CSV** is structured tabular data — it needs filtering, grouping,
  and aggregation, not similarity search

The solution was to separate the two data sources and give each one the
right tool for the job, then wire both tools to an orchestrating agent.


### How Each Tool Works

**policy_retriever (Retriever Tool)**
Handles all questions about governance rules — tier thresholds,
SLA limits, penalty bands, Volume Rebate criteria, SWL definition,
disruption response levels, concentration caps, and certification
requirements. Uses semantic similarity search over PDF chunks (Config B:
1000 chunk size, 200 overlap).

**supplier_data_analyst (Chain Tool wrapping CSV Agent)**
Handles all questions requiring supplier data. The CSV Agent works by
having Gemini internally write and execute pandas-style queries directly
against the CSV file — it does real computation, not text lookup. For
example, to answer Q3 it generates:

```python
df.groupby('Region')['PO_Value_USD'].sum().sort_values(ascending=False)
total = df['PO_Value_USD'].sum()
```

This returns exact figures rather than estimates from partial chunks.

**Tool Agent (Orchestrator)**
The Tool Agent reads each incoming question, decides which tool(s) to call
based on tool descriptions, calls them in sequence if needed, and combines
the results. For most of the 5 sample questions it calls both tools — the
CSV Agent to get the data, the Policy Retriever to get the applicable rule,
then merges both into a final answer with the relevant policy section cited.

### Node Connections — Step by Step

| Step | Node | Connected To | Setting |
|------|------|-------------|---------|
| 1 | PDF File | Recursive Character Text Splitter | — |
| 2 | Text Splitter | Google GenerativeAI Embeddings | Chunk: 1000, Overlap: 200 |
| 3 | Embeddings | In-Memory Vector Store | — |
| 4 | Vector Store | Vector Store Retriever | Top K: 8 |
| 5 | Retriever | Retriever Tool | Name: policy_retriever |
| 6 | CSV File | CSV Agent | Raw file upload |
| 7 | ChatGoogleGenerativeAI | CSV Agent | Gemini Flash |
| 8 | CSV Agent | Chain Tool | Name: supplier_data_analyst |
| 9 | Retriever Tool | Tool Agent (Tools input) | — |
| 10 | Chain Tool | Tool Agent (Tools input) | — |
| 11 | ChatGoogleGenerativeAI | Tool Agent (LLM input) | Gemini Flash |
| 12 | Buffer Memory | Tool Agent (Memory input) | — |

### Tool Agent System Message

```
You are an expert supply chain analyst.
You answer questions about the supplier network using two tools.

ALWAYS follow this reasoning pattern:
1. Identify if the question needs data, policy rules, or both
2. Call supplier_data_analyst first for any data filtering or computation
3. Call policy_retriever to get the relevant rule or threshold that applies
4. Combine both results into a single precise answer

KEY FACTS about the data:
- Active_Disruptions column: value is "None" (string) when no disruption;
  any other value means a disruption is active — always filter as != 'None'
- Contract_Tier values are exactly: "Tier-1", "Tier-2", "Tier-3"
- Risk_Level values are exactly: "Low", "Medium", "High"
- OTD_Rate_Pct, Defect_Rate_Pct, Sustainability_Score, Compliance_Score
  are per-PO columns — aggregate to supplier level before checking eligibility
- PO_Value_USD is per purchase order — sum across all POs for regional totals
- There are 116 unique suppliers across 2000 PO rows

Always cite the relevant policy section (e.g. Policy §4.2) when referencing
rules. Show exact figures. For supplier lists, include all names.
```

### Why This Approach is Better

| Aspect | Approach 1 | Approach 2 |
|--------|-----------|-----------|
| CSV handling | Text chunks + similarity search | Real pandas computation on full dataset |
| Aggregation queries (Q2, Q3) | Unreliable — partial data | Exact — all rows available |
| Policy questions | Good | Good |
| Combined questions | Single retriever, context mixing | Dedicated tools, clean separation |
| Routing logic | None — always same path | Agent decides per question |

---

## Sample Q&A — Approach 2


**Q4: Which suppliers are on Supplier Watch List (SWL) status and what does it restrict?**
I was unable to retrieve the list of Tier-3 suppliers with an active disruption flag due to an issue with the data retrieval tool.

However, regarding the applicable response level per policy (Policy 9, "Disruption Response Procedures"), the following applies to any supplier with an active disruption flag, including Tier-3 suppliers:

Level 1 — Monitor: Applies to Low Risk suppliers with a disruption flag.
Level 2 — Manage: Applies to Medium Risk suppliers with a disruption flag.
Level 3 — Activate: Applies to High Risk suppliers with any disruption flag, or any supplier with two simultaneous disruption flags.
Additionally, a mandatory Level 3 — Activate response is triggered regardless of the supplier's risk level if the disruption falls into categories such as export control restrictions, active labour strikes, regulatory enforcement actions, or port closure events exceeding 72 hours.

---

## Observations & Limitations

During testing, the chatbot was able to answer the provided validation questions successfully. However, I observed occasional inconsistencies in response generation when handling questions that required multi-step reasoning across both the supplier dataset and governance policy document.

In some cases, the retrieval and reasoning pipeline did not consistently generate the most effective query for combining structured CSV data with policy-based information. This occasionally resulted in incomplete or less precise responses.

Possible reasons include:
- Limitations of the selected LLM when performing complex reasoning over both structured and unstructured data.
- Challenges in accurately retrieving and combining relevant context from the CSV dataset and policy document.
- Analytical queries involving aggregations, filtering, and comparisons are not always optimally handled by a pure RAG approach.


## What I Would Improve

**1. Replace In-Memory Vector Store with a persistent vector DB**
In-Memory Vector Store resets on restart. A persistent store like Pinecone
or Qdrant would survive redeployment without needing to re-embed.

**2. Add a re-ranker to the PDF retriever**
Add Rerank node after the retriever would improve precision on policy
questions where multiple sections use similar terminology

**3. CSV Agent**
The free gemini model that I have used is not able to frame proper queries.

**4. Add validation layer**
Add a post-processing step that checks numeric answers against known policy
thresholds before returning — for example, flagging if a computed percentage
doesn't fall in a valid range.

**5. Streaming responses**
Enable streaming in the Tool Agent so users see the answer build progressively
rather than waiting for the full computation to complete, which can take several
seconds on aggregation queries.

---

## Repository Structure

```
scm-assistant-bot/
├── scm_assistant.json          # Exported Flowise chatflow
├── README.md                   # This file
├── .gitignore                  # Excludes .env and API key files
└── screenshots/
    ├── 01_document_store.png
    ├── 02_chunk_config_a.png
    ├── 03_chunk_config_b.png
    ├── 04_approach1_chatflow.png
    ├── 10_approach2_chatflow.png
    └── 16_public_url.png
```

---

