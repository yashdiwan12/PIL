# ⚖️ PIL Generator — Automated Public Interest Litigation Drafter

> An AI-powered legal document assistant that generates structured Public Interest Litigations (PILs) grounded in the Indian statutory framework.

---

## Overview

PIL Generator automates the drafting of Public Interest Litigations tailored to the Indian legal context. By combining user-provided case facts with a curated statutory database — spanning the IPC, Environment Protection Act, Protection of Human Rights Act, and more — the system produces comprehensive, legally grounded PIL drafts with minimal hallucination risk.

Whether you're a legal professional, activist, or researcher, PIL Generator cuts down drafting time while keeping the output anchored to real legislative provisions.

---

## Features

- **Domain-Specific Generation** — A dropdown UI lets users select a legal category (environment, human rights, criminal law, etc.), directing the model's attention to the most relevant statutory clauses and precedents.
- **Statutory Database Integration** — Backed by a curated local database of historical and active Indian legislation:
  - Indian Penal Code (IPC)
  - Environment Protection Act (EPA)
  - Protection of Human Rights Act
  - Various other constitutional and statutory provisions
- **Context-Aware Drafting** — Accepts user inputs such as prior court appeals, factual summaries, and existing proceedings to identify relevant legal touchpoints before drafting.
- **Hallucination Mitigation** — Inference runs at `temperature = 0.6`, balancing fluent legal prose with strict factual alignment and minimal confabulation.

---

## How It Works

```
User Input (facts, prior appeals, proceedings)
        ↓
Domain Selection via Dropdown (IPC / EPA / Human Rights / ...)
        ↓
Statutory Database Lookup (relevant clauses, articles, precedents)
        ↓
GPT-2 Inference (temperature = 0.6)
        ↓
Structured PIL Draft Output
```

1. **Context Ingestion** — Paste the core facts of the matter: existing summaries, historical appeals, or relevant court proceedings.
2. **Domain Isolation** — Select a legal category from the dropdown. The system isolates and references the matching clauses from the underlying database.
3. **Deterministic Generation** — The model processes context and statutory constraints under a tight temperature boundary, compiling a formal PIL document structure.

---

## Model Configuration

| Parameter | Value | Purpose |
|:---|:---|:---|
| **Base Model** | GPT-2 (Pretrained) | Core language modeling and text synthesis |
| **Temperature** | `0.6` | Balances fluency with factual grounding; minimizes hallucinated clauses |

---

## Roadmap

- [ ] **Hugging Face Integration** — Migrate model hosting and inference to Hugging Face Inference API for faster processing and easier deployment
- [ ] **RESTful API** — Expose generation endpoints so external legal tech applications can integrate PIL drafting programmatically
- [ ] **Extended Statutory Coverage** — Expand the database with additional central and state-level legislation
- [ ] **Multi-language Support** — Draft PILs in regional Indian languages

---

## Repository Structure

```
pil-generator/
├── database/               # Statutory texts, acts, and legal clauses (IPC, EPA, etc.)
├── src/
│   ├── model.py            # GPT-2 inference configuration and tokenization pipelines
│   └── app.py              # UI script — dropdown mechanics and input fields
├── requirements.txt        # Python dependencies
└── README.md
```

---

## Getting Started

### Prerequisites

- Python 3.8+
- PyTorch
- Transformers (Hugging Face)

### Installation

**1. Clone the repository:**
```bash
git clone https://github.com/yashdiwan12/PIL.git
cd pil-generator
```

**2. Install dependencies:**
```bash
pip install -r requirements.txt
```

**3. Run the application:**
```bash
python src/app.py
```

---

##  Example Usage

1. Launch the app with `python src/app.py`.
2. Select a legal domain from the dropdown — for example, **Environment Protection**.
3. Paste a brief factual summary in the input field, e.g.:

   > *"Illegal industrial discharge into the Yamuna River has continued for 8 months despite three prior municipal complaints. Residents report contaminated drinking water and fish deaths."*

4. Click **Generate** — the system retrieves relevant EPA provisions and produces a structured PIL draft.

---

## Contributing

Contributions are welcome. To get started:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

Please open an issue first for significant changes so we can discuss the approach.

---

## Disclaimer

PIL Generator is a drafting aid only. Output should be reviewed and verified by a qualified legal professional before use in any actual court proceeding. The authors assume no liability for the accuracy or legal validity of generated content.
