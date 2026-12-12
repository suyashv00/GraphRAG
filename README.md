# GraphRAG

Upload a PDF, turn it into a knowledge graph in Neo4j, and ask questions about it in
plain English — answered by an LLM-generated Cypher query instead of vector similarity
alone.

## What this is

Most RAG systems retrieve by embedding similarity. This one builds an actual graph: an
LLM reads the document, extracts entities (patients, diseases, medications, tests,
symptoms, doctors) and the relationships between them (`HAS_DISEASE`,
`TAKES_MEDICATION`, `UNDERWENT_TEST`, ...), and writes that structure into Neo4j. A
question is then answered by generating a Cypher query against the graph's schema and
executing it — so relational questions ("which patients on medication X underwent
test Y") can be answered directly, not just approximated by nearest-neighbor chunks.

## Architecture

```
PDF upload
   │
   ▼
split into chunks (RecursiveCharacterTextSplitter)
   │
   ▼
LLMGraphTransformer — extracts nodes/relationships into Neo4j
   (allowed node types: Patient, Disease, Medication, Test, Symptom, Doctor)
   │
   ▼
Neo4jVector index (hybrid: vector + keyword) built over the same graph
   │
   ▼
question ──► GraphCypherQAChain: LLM writes Cypher from the graph schema ──► Neo4j ──► answer
```

Built with LangChain's graph-transformer and Cypher-QA chains, Neo4j as the graph store,
Hugging Face sentence embeddings, and Groq-hosted models (DeepSeek-R1-Distill-Llama-70B
for extraction, Llama 3.3 70B for Cypher generation), in a Streamlit UI.

## Run it

```bash
pip install -r requirements.txt
streamlit run app.py
```

Needs a running Neo4j instance (Aura or local) and a Groq API key — both are entered in
the sidebar at runtime.

## Notes

The included `surgery-case.pdf` is a sample document for trying the pipeline end to end;
the allowed node/relationship types are tuned for clinical documents but the extraction
step is not domain-specific otherwise.
