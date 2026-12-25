# MediQuery AI — Natural-Language Interface for Hospital Databases

> **NACOS-UI-DATICAN Coding Competition for AI in Medicine 2026** · Team DataMed (2 Members) · *Invited to the Presentation Round*

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://mediqueryai.netlify.app)
[![Database](https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](#database-schema)
[![Built With](https://img.shields.io/badge/Frontend-TypeScript%20%2B%20Vite-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](#tech-stack)

Ask clinical and operational questions in plain English and retrieve structured answers from a relational hospital database—no manual SQL required.

---

## Problem

Healthcare teams and administrators often rely on technical staff to write SQL queries across normalized electronic health records. Simple questions like *"Which patients had elevated lab results after their last prescription?"* require multi-table joins across several foreign keys.

**MediQuery AI** bridges that gap by translating natural-language questions into schema-grounded SQL queries against a structured MySQL hospital database.

---

## Database Schema

The query agent operates with explicit schema rules over **four linked relational tables**:

```text
patients ──┬── diagnoses
           ├── prescriptions
           └── lab_results
```

- **`patients`** — core synthetic patient demographics and identifiers
- **`diagnoses`** — recorded diagnoses linked by patient ID
- **`prescriptions`** — prescribed medications and metadata linked by patient ID
- **`lab_results`** — laboratory measurements and outcomes linked by patient ID

> **Privacy Note:** All testing uses **20 synthetic patient records** created solely for competition evaluation. No real patient or PHI data is included.

---

## Testing & Reliability Approach

1. **Schema-grounded prompting:** Constrains generated queries to the four verified table structures and join keys to reduce hallucinated columns.
2. **Seeded synthetic MySQL sandbox:** Built and seeded a test database with 20 synthetic patient records across all four tables.
3. **Edge-case query debugging:** Systematically tested multi-table natural-language questions, inspected generated SQL, and debugged edge-case join/filtering failures prior to the presentation round.

---

## Tech Stack

- **Frontend:** TypeScript, Vite
- **Database:** MySQL (relational 4-table healthcare schema)
- **AI Layer:** Schema-aware natural-language-to-SQL query agent
- **Hosting:** Netlify (`https://mediqueryai.netlify.app`)

---

## Local Setup

```bash
git clone https://github.com/adamnajimdeen/DataMedQuery.git
cd DataMedQuery
npm install
cp .env.example .env   # fill in your required environment variables
npm run dev
```

*(Replace `adamnajimdeen` with the repository owner username if needed.)*

---

## Team

Built by **Team DataMed** (2 members) for the **NACOS-UI-DATICAN Coding Competition for AI in Medicine 2026**.

- **Adam Najimdeen** — [Portfolio](https://najimdeen-adam-portfolio.netlify.app) · [LinkedIn](https://www.linkedin.com/in/adam-najimdeen-63b155458) · [Email](mailto:najimdeenadam2@gmail.com)

---

## Roadmap

- [ ] Add automated SQL evaluation benchmark (prompt → expected SQL → result-set match score)
- [ ] Add architecture diagram and annotated demo GIF/screenshots
- [ ] Expand read-only guardrails and query-explanation UI for clinicians
