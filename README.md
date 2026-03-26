# Neo4j Fundamentals — Fraud Detection Workshop

A hands-on workshop that demonstrates core Neo4j concepts through a **fraud detection** use case. Participants will load a realistic financial dataset into a Neo4j graph database, explore it visually with **Neo4j Bloom**, and analyze it with a pre-built **NeoDash** dashboard.

---

## Table of Contents

- [Use Case](#use-case)
- [Graph Data Model](#graph-data-model)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Tools](#tools)
  - [Neo4j Bloom](#neo4j-bloom)
  - [NeoDash Dashboard](#neodash-dashboard)

---

## Use Case

This workshop models a **financial fraud detection** scenario. The graph captures accounts, their transactions, contact details, device fingerprints, login behaviour, and product applications — exactly the kind of connected data where graph databases shine.

Key fraud patterns that can be investigated:

- **Account takeover** — logins from unusual devices or IP addresses far from the account's registered location.
- **Shared identity signals** — multiple accounts sharing the same phone number or address.
- **Suspicious transaction flows** — money moving rapidly across a chain of accounts.

---

## Graph Data Model

### Node Labels

| Label | Key Properties | Description |
|---|---|---|
| `Account` | `a_id`, `name`, `email` | A financial account holder |
| `Transaction` | `tx_id`, `date`, `amount` | A money transfer between accounts |
| `Phone` | `phone_id`, `number` | A phone number linked to an account |
| `Address` | `addr_id`, `street`, `city`, `country`, `location` | A physical address (with geo coordinates) |
| `Device` | `device_id`, `type`, `os`, `browser` | A device used to log in |
| `IP` | `ip_id`, `ip_address`, `city`, `country`, `location` | An IP address used during a login |
| `LoginEvent` | `event_id`, `timestamp`, `event_type` | A login attempt linked to a device and IP |
| `Application` | `app_id`, `date`, `amount`, `product`, `status`, `face_id` | A product application submitted by an account |

### Relationships

| Relationship | Pattern | Description |
|---|---|---|
| `FROM` | `(Transaction)-[:FROM]->(Account)` | The account that sent the transaction |
| `TO` | `(Transaction)-[:TO]->(Account)` | The account that received the transaction |
| `HAS_PHONE` | `(Account)-[:HAS_PHONE]->(Phone)` | Phone number registered to an account |
| `HAS_ADDRESS` | `(Account)-[:HAS_ADDRESS]->(Address)` | Address registered to an account |
| `HAD_LOGIN` | `(Account)-[:HAD_LOGIN]->(LoginEvent)` | A login event associated with an account |
| `FROM_DEVICE` | `(LoginEvent)-[:FROM_DEVICE]->(Device)` | Device used during a login |
| `FROM_IP` | `(LoginEvent)-[:FROM_IP]->(IP)` | IP address used during a login |
| `APPLIED` | `(Account)-[:APPLIED]->(Application)` | A product application submitted by an account |

---

## Project Structure

```
.
├── cypher/
│   └── load.cypher                        # Data load script (constraints + LOAD CSV)
├── data/
│   ├── accounts.csv
│   ├── transactions.csv
│   ├── phones.csv
│   ├── addresses.csv
│   ├── account_phone.csv
│   ├── account_address.csv
│   ├── devices.csv
│   ├── ips.csv
│   ├── login_events.csv
│   ├── applications.csv
│   └── account_face.csv
├── bloom/
│   └── fraud-detection-perspective.json   # Neo4j Bloom perspective
└── neodash/
    └── dashboard-configuration.json       # NeoDash dashboard
```

---

## Prerequisites

- A running **Neo4j** instance (AuraDB, Desktop, or self-hosted) — version 5.x recommended.
- Access to **Neo4j Browser** or **Neo4j Cypher Shell** to run the load script.
- **Neo4j Bloom** (included in Neo4j Desktop and AuraDB).
- **NeoDash** — available at [neodash.graphapp.io](https://neodash.graphapp.io) or as a Neo4j Desktop plugin.

---

## Getting Started

### 1. Load the data

Open `cypher/load.cypher` in Neo4j Browser and run it. The script will:

1. Set the `file_path_root` parameter pointing to the raw CSV files hosted on GitHub (no local setup required).
2. Create uniqueness constraints for all node labels.
3. Load all nodes and relationships using `LOAD CSV` with batched transactions.

```cypher
-- The script sets this automatically:
:param file_path_root => 'https://raw.githubusercontent.com/earacil/neo4j-fundamentals/main/data/';
```

> If you prefer to load from a local path, update `file_path_root` to `'file:///fraud-se-demo-data/'` and place the CSV files in your Neo4j `import` directory.

### 2. Verify the data

Run the following query in Neo4j Browser to confirm everything loaded correctly:

```cypher
CALL db.schema.visualization()
```

---

## Tools

### Neo4j Bloom

The `bloom/fraud-detection-perspective.json` file contains a pre-configured **Bloom perspective** with:

- **Color-coded node categories** for every label in the model.
- **Search templates** — type natural language phrases to explore the graph:
  - *"Show Schema"* — visualises the full graph schema.
  - *"Show all shared identities"* — finds accounts sharing the same phone number or address (a common fraud signal).
- **Scene action** — right-click any `Account` node and select *"Transactions Flow"* to expand its full transaction neighbourhood.

**To import the perspective:**

1. Open Neo4j Bloom and connect to your database.
2. Go to **Perspectives** → **Import perspective**.
3. Select `bloom/fraud-detection-perspective.json`.

---

### NeoDash Dashboard

The `neodash/dashboard-configuration.json` file contains a **Fraud Detection Analysis** dashboard with the following page:

#### Account Takeover

A focused investigation view for a selected account, containing:

| Panel | Type | Description |
|---|---|---|
| **Account** | Selector | Search and select an account by name |
| **Transactions** | Graph | Visual graph of transactions sent from the selected account |
| **Map** | Map | Geographic map of IP addresses used to log in to the account |
| **Event Flow** | Table | Chronological list of login events with device and IP details |

**To import the dashboard:**

1. Open NeoDash and connect to your database.
2. Click **Load Dashboard** (or the import icon).
3. Select `neodash/dashboard-configuration.json`.
4. Start exploring — search for an account name (e.g. *Elena Navarro*) in the selector to populate all panels.
