# LedgerPilot | AI-Powered GST Compliance Assistant

An AI-powered GST compliance and penalty risk assessment system designed for Indian Micro, Small and Medium Enterprises (MSMEs).

LedgerPilot combines machine learning, optical character recognition (OCR), rule-based decision-making and generative AI to simplify transaction analysis and support informed compliance decisions.

## Business Problem

Managing GST compliance can be challenging for small businesses due to complex tax rules, manual transaction categorization, documentation requirements and potential penalties arising from compliance errors.

LedgerPilot explores how AI and automation can simplify these processes through an integrated decision-support system.

## Key Features

- **Transaction Categorization:** Classifies transaction descriptions into 14 predefined categories using machine learning.
- **Intelligent Document Processing:** Extracts text from receipts using OCR and image preprocessing.
- **GST Rule Engine:** Evaluates applicable GST rates and Input Tax Credit (ITC) eligibility using date-effective rules.
- **Penalty Risk Assessment:** Classifies potential compliance risks into Low, Medium and High categories.
- **AI Compliance Assistant:** Uses Gemini to answer questions grounded in available compliance rules and transaction records.
- **Transaction History:** Maintains a structured record of transaction analysis and compliance decisions.
- **Confidence-Based Review:** Flags low-confidence categorization results for further review.
- **Encryption Module:** Includes a separate module demonstrating encryption of sensitive documents.

## System Workflow

```mermaid
flowchart TD
    A[Manual Transaction or Receipt] --> B[Text Extraction and Preprocessing]
    B --> C[ML-Based Transaction Categorization]
    C --> D[GST and ITC Rule Engine]
    D --> E[Penalty Risk Classification]
    E --> F[Compliance Results and Audit Log]
    F --> G[Dashboard and AI Assistant]
```

## Technology Stack

| Component | Technologies |
|---|---|
| Programming | Python |
| Frontend | HTML, JavaScript, Tailwind CSS |
| Backend | Flask, REST API |
| Machine Learning | Scikit-learn, Logistic Regression, XGBoost |
| Natural Language Processing | TF-IDF |
| Document Processing | OpenCV, Tesseract OCR |
| Generative AI | Google Gemini API |
| Database | SQLite |
| Data Processing | Pandas, NumPy |
| Encryption Module | Fernet |

## Repository Structure

```text
LedgerPilot/
├── backend/                 # Flask application and integrated pipeline
├── frontend/                # User interface
├── categorization_model/    # Transaction classification
├── risk_classifier/         # Penalty risk prediction
├── rule_engine/             # GST and ITC rule evaluation
├── ocr_pipeline/            # Document processing
├── data_generation/         # Synthetic dataset generation
├── security/                # Encryption and audit logging modules
├── requirements.txt
└── README.md
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/riyakhulpe385-cloud/LedgerPilot.git
cd LedgerPilot
```

Create a Python virtual environment and install the dependencies:

```bash
python -m venv .venv
pip install -r requirements.txt
```

Tesseract OCR must also be installed on your system for receipt processing.

For the optional Gemini-powered chat functionality, configure your own `GEMINI_API_KEY` in a local `.env` file inside the backend directory. Do not commit API keys or encryption keys.

Start the backend application:

```bash
cd backend
python app.py
```

Open `frontend/index.html` in your browser while the Flask server is running.

## Business Applications

- GST compliance decision support
- Financial document automation
- Transaction classification
- Compliance risk identification
- AI-assisted business workflows
- Financial process digitalization

## Research and Project Status

LedgerPilot was developed as a final-year B.Tech group project at D. Y. Patil College of Engineering & Technology, Kolhapur.

- Academic project completed and presented.
- Research manuscript prepared and currently unpublished.
- Software copyright registration applied for.

The system was developed and evaluated using synthetic data. Its results have not been independently validated using real-world business transactions.

## Project Team

- Aahil Nadaf
- Purva Shinde
- Riya Khulpe
- Vishvajeet V. Sutar

## Disclaimer

LedgerPilot is an academic decision-support prototype. It is not a substitute for professional tax advice or independently verified GST compliance assessment.
