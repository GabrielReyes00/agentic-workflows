---
name: pdf_ingest
description: Convert and embed a PDF (or .json/.txt/.md) textbook into the local ChromaDB textbook vector store using Docling conversion and BAAI/bge-base-en-v1.5 embeddings.
---

# PDF Textbook Ingestion Skill

This skill ingests one or more textbook files into the local ChromaDB vector store (`neurosurgery_textbooks_v3_test`). You (the agent) will build a JSON manifest of the requested files and run a sequential background ingestion process using `db_tools.py ingest_manifest`. All conversion (Docling), chunking, embedding (BAAI/bge-base-en-v1.5), and deduplication logic is handled internally.

> **CRITICAL: Working Directory.** ALL shell commands in this skill MUST be prefixed with `cd /Users/gabrielreyes/neuro_rag &&`. The CLI may be running from `~`, not from `~/neuro_rag/`.

## Step 0: Gather Input from the User

The user will provide **one of the following**:

1. **A single file path** — e.g., `"/path/to/Greenberg.pdf"` or `"/path/to/Book_chunks.json"`
2. **Multiple file paths** — e.g., `"ingest these: /path/a.pdf, /path/b.json"`
3. **A folder path** — e.g., `"ingest everything in /path/to/textbooks/"`

Supported file formats: `.pdf`, `.json`, `.txt`, `.md`

For each file, you optionally need:
- **Source name**: A short, human-readable label (e.g., `"Greenberg"`). If not provided, infer it from the filename stem by stripping `_chunks` suffixes and cleaning up the name.

## Step 1: Resolve Paths and Create Manifest

### If the user provides a folder path:
1. List the folder contents using your file listing tool or shell:
   ```bash
   cd /Users/gabrielreyes/neuro_rag && ls -1 "/path/to/folder/"
   ```
2. Filter for supported file types (`.pdf`, `.json`, `.txt`, `.md`). Ignore hidden files and non-supported formats.
3. For each file, infer the source name from the filename:
   - Remove extensions and `_chunks` suffixes
   - Example: `"Greenberg Handbook of Neurosurgery_chunks.json"` → source: `"Greenberg Handbook of Neurosurgery"`

### If the user provides individual file paths:
1. Validate that each file exists.
2. Use the provided source name, or infer from the filename stem.

### Create the manifest:
Write a JSON manifest file at `/Users/gabrielreyes/neuro_rag/data/Sessions/current_ingest_manifest.json`:

```json
[
  {
    "path": "/absolute/path/to/Book_1.pdf",
    "source": "Book 1"
  },
  {
    "path": "/absolute/path/to/Book_2_chunks.json",
    "source": "Book 2"
  }
]
```

**Before running**, print the manifest summary to the user so they can confirm:
> "I found **N** files in the folder. Here's what I'll ingest:
> 1. Book Name A (PDF, 45 MB)
> 2. Book Name B (JSON, 12 MB)
> ...
> Shall I proceed?"

## Step 2: Run Sequential Ingestion (Background Task)

Execute the `ingest_manifest` command. **CRITICAL:** You MUST run this command in the background.

The command internally handles macOS notifications for each book it processes (e.g., "[1/5] INGESTED: Greenberg").

```bash
cd /Users/gabrielreyes/neuro_rag && python3 src/db_tools.py ingest_manifest --manifest data/Sessions/current_ingest_manifest.json > data/Sessions/ingest_reports/current_ingest.log 2>&1
```

## Step 3: Report Background Execution (ONCE ONLY)

Once sent to the background, immediately report to the user:
**"I have queued the textbooks for ingestion in the background. You will receive a macOS system notification as each individual book completes. I will stay focused on our conversation and won't provide further status updates unless you explicitly ask."**

**CRITICAL BEHAVIORAL RULE:** Do NOT provide "Ping updates," status summaries, or ingestion progress reports at the end of subsequent chat responses. The background task is autonomous. Only revisit the status if the user explicitly asks: *"What is the ingestion status?"* or *"Is book X done?"*

## Step 4: Checking Ingestion Status & Inventory (Manual Request Only)

If the user wants a manual update before the notification arrives, run:
```bash
cd /Users/gabrielreyes/neuro_rag && python3 src/db_tools.py check_ingest_status
```

To list all textbooks currently in the vector store and their chunk counts:
```bash
cd /Users/gabrielreyes/neuro_rag && python3 src/db_tools.py list_textbooks
```

## Step 5: Optional Verification Search

Offer to verify that the content is retrievable once the user suspects the whole batch is complete:

*"Once the ingestion finishes, would you like me to run a quick search against the newly ingested content to confirm it's working?"*

If the user agrees:
```bash
cd /Users/gabrielreyes/neuro_rag && python3 src/db_tools.py search "<topic from the textbook>" --n-textbook 3
```

## Step 6: Post-Ingestion Cleanup

Once the ingestion is verified and complete, offer to clean up the temporary files generated during the process (manifests and reports).

*"Now that the ingestion is complete, would you like me to delete the temporary manifest and report files to keep your workspace clean?"*

If the user agrees, execute:
```bash
cd /Users/gabrielreyes/neuro_rag && rm -rf data/Sessions/ingest_reports data/Sessions/*_manifest*.json
```
