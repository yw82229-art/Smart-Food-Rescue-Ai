# Smart-Food-Rescue-AI

An AI-assisted system that helps a three-branch food business spot stock at risk of going to waste and rescue it through transfers, discounts or donations.

🔗 **Live site:https:https://yw82229-art.github.io/Smart-Food-Rescue-Ai/#project

## Features

- Inventory risk and demand checks across all three branches
- AI-suggested rescue actions: transfer, discount or donate
- Validation of AI output, with approval before execution
- AI assistant for managers, with a branch or central view
- Read-only customer assistant for product availability per branch
- Looker Studio dashboard, audit log and error handling

## Architecture

Every record carries a `branch_id` (Branch A, B or C).

```mermaid
flowchart TD
    B["Branches A, B, C"] --> W1["1. Inventory intelligence"]
    W1 --> W2["2. Rescue strategy"]
    W2 --> W3["3. Execution and follow-up"]
    W1 <--> DB[("Google Sheets")]
    W2 <--> DB
    W3 <--> DB
    DB --> W4["4. Manager assistant"]
    DB --> W5["5. Customer assistant"]
    KB["RAG knowledge base"] --> W4
    KB --> W5
    M["Managers"] --> W4
    C["Customers"] --> W5
    DB --> D["Looker Studio dashboard"]
    D --> M
```

## Workflows

| Workflow | What it does |
|---|---|
| 1. Inventory intelligence | Loops over the branches, checks risk and demand, and classifies high-risk items |
| 2. Rescue strategy | Proposes a transfer, discount or donation and validates the AI output |
| 3. Execution and follow-up | Executes approved actions, updates Sheets, sends notifications, and writes reports and the audit log |
| 4. AI manager assistant | Answers managers' questions with a branch or central view |
| 5. Customer assistant | Tells customers whether a product is available at a branch (read-only) |
| Error handling | Runs when workflows 1–5 fail: logs the error, alerts the admin and retries |

## Approval roles

| Action | Approved by |
|---|---|
| Discount, donate | Branch |
| Transfer | Central |

## Data

Google Sheets is the shared database.

| Tab | Purpose |
|---|---|
| `inventory` | Stock records per branch |
| `rescue_log` | Rescue actions |
| `audit_log` | History of what was done |
| `error_log` | Workflow failures |
| `reports` | Generated reports |

The RAG knowledge base holds the rules, documents and FAQ used by both assistants.
