# 🏛️ Redline Revealer Wiki Home

Welcome to the **Redline Revealer** team wiki! This space serves as a living knowledge base for project contributors.

## 📌 About the Project
Redline Revealer is an AI-powered civic tech platform that helps identify at-risk heirs’ properties, visualize historical redlining impacts, and support local housing equity initiatives.

GitHub Repo ➡️ [Main Repository](https://github.com/portiajefferson/redline-revealer)

---

## 📚 Wiki Sections

### ✅ Team Roles
Overview of contributor responsibilities, tasks, and tools used.
➡️ [Roles Overview](https://github.com/portiajefferson/redline-revealer/tree/main/docs/roles)

### 🚀 How to Run Locally
- Clone the repository
- Install dependencies: `pip install -r requirements.txt`
- Run with Streamlit: `streamlit run src/app.py`
- Ensure your `.env` contains API keys if using OpenAI

### 🤖 LLM Prompt Logic
Track current prompt engineering for the legal assistant:
- Base system message
- Output constraints
- Input formatting (e.g. history, documents)

### 🗺️ Map Layers & Data
- Redlining overlays from HOLC
- Census block data for demographic overlays
- Risk scoring algorithm logic

### 🧪 CI/CD Troubleshooting
- All pull requests trigger a GitHub Actions CI pipeline
- Failures may include Flake8 (line length, formatting), missing test cases
- See `.github/workflows/ci.yml` for pipeline config

### 🧾 Glossary / Definitions
- **Redlining**: Systematic denial of services based on neighborhood demographics
- **HOLC**: Home Owners' Loan Corporation maps
- **Heirs’ Property**: Inherited property with unclear legal title

---

## 👥 Contributors
- Portia Jefferson – [Project Manager](../blob/main/docs/roles/project-manager.md), [DevOps](../blob/main/docs/roles/devops.md)
- Henok Tariku – [Data Analyst](../blob/main/docs/roles/data-analyst.md) *(confirmed)*
- Esthefany Humpire – [AI Integration](../blob/main/docs/roles/ai-integration.md) *(confirmed)*
- Winnie Atieno – [TBD (tentative Data Analyst or Full-stack)](../blob/main/docs/roles/data-analyst.md)
- Megan Nepshinsky – [Full-Stack Developer](../blob/main/docs/roles/frontend.md) *(tentative)*

Let us know in Discussions if you need help or want to propose wiki edits!
