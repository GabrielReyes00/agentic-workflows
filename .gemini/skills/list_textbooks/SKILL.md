---
name: list_textbooks
description: Retrieves a well-formatted table of all textbooks and their chunk counts currently stored in the vector database.
---

# List Textbooks Skill

This skill retrieves a list of all textbooks currently ingested in the local vector database (`neurosurgery_textbooks_v3_test`) and presents them to the user as a clean inventory table.

> **CRITICAL: Working Directory.** ALL shell commands in this skill MUST be prefixed with `cd /Users/gabrielreyes/neuro_rag &&`. The CLI may be running from `~`, not from `~/neuro_rag/`.

## Step 1: Fetch the Inventory

Run the following command to retrieve the textbook inventory directly from the local RAG database:

```bash
cd /Users/gabrielreyes/neuro_rag && python3 src/db_tools.py list_textbooks
```

## Step 2: Present the Output

The script outputs a Rich table summarizing the contents of the database (textbook title and total number of chunks). Present this information cleanly to the user. You can simply display the output of the script or re-format it into a Markdown table for an even cleaner look.
