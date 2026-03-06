---
name: anki_sync
description: Transcript to Anki Card Synchronization – Extracts atomic, verified Anki flashcards from the current session transcript with novelty filtering and AnkiConnect dispatch.
---

# Anki Sync Skill

This skill converts the current Gemini CLI session transcript into high-yield Anki flashcards. You (the agent) handle all LLM reasoning natively. Python is only invoked for local database and AnkiConnect operations.

> **CRITICAL: Working Directory.** ALL shell commands (mkdir, python3, etc.) in this skill MUST use absolute paths or be run with `cd /Users/gabrielreyes/neuro_rag &&` prefixed to the command. The CLI may be running from `~`, not from `~/neuro_rag/`.

## Step 0: Write the Session Transcript

Before anything else, you MUST capture the full verbatim conversation from this session and write it to disk. This is YOUR responsibility as the agent — the user should not have to do this manually.

1. Compile the complete verbatim transcript of this session (all user messages and your responses, preserving the educational content).
2. Ensure the output directory exists:
   ```
   mkdir -p /Users/gabrielreyes/neuro_rag/data/Sessions/anki_sync_runs
   ```
3. Write the transcript to disk using a **Shell tool with a quiet redirect** — do NOT use WriteFile for this step, as it will dump the entire transcript into the terminal UI:
   ```
   cat > /Users/gabrielreyes/neuro_rag/data/Sessions/current_session_verbatim.txt << 'TRANSCRIPT_EOF'
   [paste full transcript here]
   TRANSCRIPT_EOF
   ```
4. **Do NOT echo** transcript content back to the terminal during this write.
5. **Post-process (Text Wrapping):** To prevent horizontal truncation during Step 1, run this Python one-liner to wrap the transcript to a maximum width of 150 characters:
   ```
   python3 -c "import textwrap; p = '/Users/gabrielreyes/neuro_rag/data/Sessions/current_session_verbatim.txt'; content = open(p).read(); wrapped = '\n'.join(['\n'.join(textwrap.wrap(line, width=150, break_long_words=False, replace_whitespace=False)) if len(line) > 150 else line for line in content.split('\n')]); open(p, 'w').write(wrapped)"
   ```

## Step 1: Read & Validate Transcript

Read `/Users/gabrielreyes/neuro_rag/data/Sessions/current_session_verbatim.txt`.
- If the file is missing or contains fewer than 200 characters, **stop** and inform the user: "The session transcript is too short to extract meaningful cards."

## Step 2: Extract Subdeck Title

Identify an appropriate Anki **subdeck title** based on the core content of the session. Cards will be filed under `Neuro RAG::<Subdeck Title>`.
- Must be **1–3 words**.
- Use of **acronyms is encouraged** (e.g., "SAH Management", "ETV Complications", "BCVI Screening").
- No punctuation except spaces/hyphens.

Write the result as strict JSON to `/Users/gabrielreyes/neuro_rag/data/Sessions/anki_sync_runs/current_topic.json`:
```json
{"topic": "SAH Management"}
```

## Step 3: Extract & Deduplicate Claims

Parse the transcript and extract atomic factual claims as Subject-Verb-Object (SVO) triples.

**Rules:**
- Merge any similar or overlapping facts so there are zero duplicates.
- **Aggressively filter fluff:** discard conversational filler, opinions, non-technical observations, and any claim that does not convey a concrete medical/technical fact.
- Maximize **context coverage** — aim to capture every distinct technical concept discussed in the session without redundancy.
- Each claim must be a standalone `claim_text` that is understandable without surrounding context.
- `claim_id` format: `C###` (e.g., C001, C002).

Write the result as strict JSON to `/Users/gabrielreyes/neuro_rag/data/Sessions/anki_sync_runs/current_claims.json`:
```json
{
  "claims": [
    {
      "claim_id": "C001",
      "subject": "...",
      "verb": "...",
      "object": "...",
      "claim_text": "..."
    }
  ]
}
```

## Step 4: Novelty Filtering (Python Handoff)

Run the following command:
```
cd /Users/gabrielreyes/neuro_rag && python3 src/anki_sync_cli.py filter_novelty
```
This embeds the claims against the local Anki memory ChromaDB (`data/chromadb_store_anki_memory`) and writes `data/Sessions/anki_sync_runs/novel_claims.json` containing only claims that are NOT already in the Anki database.

After the command completes, read `novel_claims.json`.
- If the array is empty, **stop** and tell the user: "No novel facts found in this session; all concepts are already in the Anki database."

## Step 5: Draft Cards

For each novel claim, draft exactly ONE Anki study card.

### Cloze vs QA Decision Rules

Use the following heuristics to decide the card type for each claim:

**Use `cloze` when the claim is a single factual association:**
- Drug names, doses, or mechanisms (e.g., "The calcium channel blocker for vasospasm prophylaxis is {{c1::nimodipine}}")
- Anatomical landmarks or boundaries
- Numerical values, thresholds, or classifications
- Named syndromes, eponyms, or definitions
- Any fact where there is ONE specific answer embedded within a known sentence structure

**Use `qa` when the claim requires reasoning or multi-part answers:**
- Pathophysiology explanations ("Why does X cause Y?")
- Differential diagnosis reasoning
- Procedural steps or surgical decision-making
- Comparisons between two approaches or treatments
- Any fact where the answer requires synthesizing multiple pieces of information

### Card Formatting

- **Cloze cards:** `cloze_text` must contain exactly one `{{c1::...}}` deletion targeting the most critical discriminative information.
- **QA cards:** provide concise `front` (question) and `back` (answer).

> **CRITICAL JSON RULE:** All text fields in the JSON MUST be valid JSON strings. Any newlines within a field value (e.g., multi-line `back` answers) MUST be escaped as `\n`, NOT literal newlines. Failure to escape will cause a `Invalid control character` parse error.

Write the drafted cards to `/Users/gabrielreyes/neuro_rag/data/Sessions/anki_sync_runs/draft_cards.json`:
```json
{
  "cards": [
    {
      "claim_id": "C001",
      "card_type": "cloze",
      "cloze_text": "...",
      "answer_text": "...",
      "front": "",
      "back": ""
    }
  ]
}
```

## Step 6: Blind Validation & Refinement

> **DO NOT SKIP THIS STEP.** Do not simply copy `draft_cards.json` to `final_cards.json`. You must validate each card.

For each card in `draft_cards.json`, perform a **Blind Validation**:

1. Hide the answer (the cloze deletion target, or the QA `back`).
2. Read ONLY the visible prompt/front.
3. Ask: *"Is there enough specific, discriminative context for someone to guess the EXACT hidden answer and nothing else?"*

**If the card is too vague** (e.g., multiple valid answers exist), refine it by adding explicit clinical constraints until only one correct answer is possible.

Example fix:
- ❌ `"The treatment for SAH is {{c1::nimodipine}}"` → too vague, other treatments exist.
- ✅ `"The calcium channel blocker used for vasospasm prophylaxis after SAH is {{c1::nimodipine}}"` → uniquely guessable.

Once ALL cards pass blind validation, write the finalized set to `/Users/gabrielreyes/neuro_rag/data/Sessions/anki_sync_runs/final_cards.json` (same schema as `draft_cards.json`).

## Step 7: Dispatch to Anki (Python Handoff)

Run the following command:
```
cd /Users/gabrielreyes/neuro_rag && python3 src/anki_sync_cli.py dispatch
```
This pushes the cards to AnkiConnect (localhost:8765) and persists the successful claims into the Anki memory ChromaDB (`data/chromadb_store_anki_memory`) so future runs will filter them as duplicates.

**If the dispatch command fails** with a connection error, inform the user: "AnkiConnect is not running. Please open the Anki desktop app and ensure AnkiConnect is installed, then try again."

After successful dispatch, report the final counts to the user (e.g., "Created 12 cards, 0 duplicates, 0 failures in deck Neuro RAG::SAH Management").

**Note:** The intermediate JSON files (`current_topic.json`, `current_claims.json`, `novel_claims.json`, `draft_cards.json`, `final_cards.json`) are automatically overwritten on each run of this skill, so no manual cleanup is needed. They are retained between runs for debugging and inspection.
