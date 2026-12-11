# Local Finance PII Sanitizer (n8n + Ollama)

A local-first **n8n** workflow that monitors a drop folder for bank and credit card statements (`.csv` and `.pdf`), uses a local **Ollama** model (`qwen2.5:7b`) to strip personally identifiable information (PII) and categorize every transaction, and outputs clean, anonymized JSON ready for deeper financial analysis with frontier models like **Claude**, **Gemini**, or **DeepSeek** — without ever uploading your raw statements to the cloud.

---

## How It Works

```mermaid
flowchart LR
    A["Drop Folder<br/>(/data/drop/*.csv, *.pdf)"] --> B["n8n Weekly Schedule<br/>(or Manual Run)"]
    B --> C{"File Type?"}
    C -->|CSV| D["Parse CSV Headers<br/>& Normalize Rows"]
    C -->|PDF| E["Extract PDF Text"]
    D --> F["Local Ollama LLM<br/>(qwen2.5:7b)<br/>Strip PII + Categorize"]
    E --> F
    F --> G["Parse & Aggregate<br/>Transactions"]
    G --> H["Sanitized Vault JSON<br/>(/data/vault/transactions-YYYY-MM.json)"]
    H --> I["Archive Originals<br/>(/data/processed/)"]
    H -.->|Safe to upload| J["Cloud LLM Analysis<br/>(Claude / Gemini / DeepSeek)"]
```

1. **Drop** your raw `.csv` or `.pdf` bank/credit card statements into `/data/drop`.
2. **n8n** runs on a weekly schedule (or on demand), detects new files, and extracts transaction lines.
3. **Ollama (`qwen2.5:7b`)** runs 100% locally at `temperature: 0.1` to strip names, addresses, account/card numbers, and specific merchant identifiers, replacing them with generic merchant types, spending categories, and budget buckets.
4. **Clean JSON** is written to `/data/vault/transactions-YYYY-MM.json`, and the raw files are moved to `/data/processed/` with a timestamp prefix so they aren't reprocessed.

---

## Quick Start

### Option A: Import into an Existing n8n + Ollama Setup

If you already run n8n and Ollama locally:

1. **Enable Node built-ins in n8n** (required for reading/writing local folders in Code nodes):
   ```bash
   NODE_FUNCTION_ALLOW_BUILTIN=fs,path
   ```
2. **Pull the local model** in Ollama:
   ```bash
   ollama pull qwen2.5:7b
   ```
3. **Mount or create the data folders** accessible to n8n:
   - `/data/drop` (input statements)
   - `/data/vault` (sanitized JSON output)
   - `/data/processed` (archived raw statements)
4. **Import the workflow**:
   - Open n8n → **Workflows** → **Import from File** (or copy/paste the raw JSON) using [`workflow/financial-pii-sanitizer.json`](workflow/financial-pii-sanitizer.json).
5. **Connect your Ollama credential**:
   - Click the **Ollama Model** node and select (or create) your local Ollama API credential (e.g., `http://localhost:11434` or `http://host.docker.internal:11434` if n8n is in Docker and Ollama runs natively on your host).

---

### Option B: Run the Full Stack with Docker Compose

This repository includes a ready-to-run [`docker-compose.yml`](docker-compose.yml) with both `n8n` and `ollama` pre-configured.

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/local-finance-pii-sanitizer.git
cd local-finance-pii-sanitizer

# 2. Start n8n and Ollama
docker compose up -d

# 3. Pull the Qwen 2.5 7B model into the Ollama container
docker exec -it ollama-finance-sanitizer ollama pull qwen2.5:7b
```

4. Open n8n at [http://localhost:5678](http://localhost:5678).
5. Import [`workflow/financial-pii-sanitizer.json`](workflow/financial-pii-sanitizer.json).
6. In the **Ollama Model** node, create an Ollama credential with Base URL:
   ```
   http://ollama:11434
   ```
7. Test it by copying the sample statement into the drop folder and clicking **Test workflow**:
   ```bash
   cp examples/sample-statement.csv data/drop/
   ```
8. Check `data/vault/transactions-YYYY-MM.json` for your sanitized output!

---

## Before & After Example

### Raw Input ([`examples/sample-statement.csv`](examples/sample-statement.csv))

```csv
Transaction Date,Description 1,Description 2,CAD$
2026-03-02,"WHOLE FOODS MKT #10248","TORONTO ON - CARD 4532****8821",-112.45
2026-03-04,"PAYROLL DIRECT DEPOSIT","ACME CORP - JANE DOE",2850.00
2026-03-15,"E-TRANSFER SENT","LANDLORD JOHN SMITH - APT 402",-1950.00
```

### Sanitized Output ([`examples/sample-output.json`](examples/sample-output.json))

```json
{
  "month": "2026-03",
  "processedAt": "2026-03-16T20:00:12.418Z",
  "transactionCount": 3,
  "transactions": [
    {
      "date": "2026-03-02",
      "amount": -112.45,
      "category": "groceries",
      "bucket": "needs",
      "description": "grocery store"
    },
    {
      "date": "2026-03-04",
      "amount": 2850,
      "category": "income",
      "bucket": "income",
      "description": "payroll deposit"
    },
    {
      "date": "2026-03-15",
      "amount": -1950,
      "category": "rent",
      "bucket": "needs",
      "description": "rent payment"
    }
  ]
}
```

---

## Schema & Categories

Each sanitized transaction follows this structure:

| Field | Type | Description |
| :--- | :--- | :--- |
| `date` | `string` | ISO date (`YYYY-MM-DD`) |
| `amount` | `number` | Negative for debits/spending, positive for credits/income |
| `category` | `string` | One of: `groceries`, `dining`, `transit`, `subscriptions`, `fitness`, `entertainment`, `travel`, `healthcare`, `utilities`, `rent`, `income`, `transfer`, `fees`, `other` |
| `bucket` | `string` | One of: `needs`, `wants`, `savings`, `income` |
| `description` | `string` | Generic merchant type only (no merchant names, addresses, account numbers, or personal names) |

---

## Customization & Notes

- **Swap the Local Model**: Change `qwen2.5:7b` in the **Ollama Model** node to any local model you prefer (e.g., `qwen2.5:14b`, `llama3.1:8b`, or `mistral`). Larger models improve JSON adherence on messy PDF layouts.
- **CSV Header Matching**: The **Prep CSV Text** node auto-detects common bank CSV columns (`date`, `description`, `description 1`/`2`, `cad`, `amount`, `amt`, `value`). Adjust the column matchers in that Code node if your bank uses unusual headers.
- **Monthly File Naming**: **Write to Vault** saves to `/data/vault/transactions-YYYY-MM.json`. If you run the workflow multiple times in the same month, it overwrites that month's file — drop all statements for the month together, or tweak the filename to include a timestamp (`transactions-${month}-${Date.now()}.json`) if you process weekly batches.
- **Privacy Reminder**: Local LLMs are probabilistic. Always do a quick visual scan of the generated JSON in `/data/vault/` before pasting it into a cloud LLM to confirm no unexpected names or reference numbers slipped through.

---

## License

[MIT](LICENSE)
