# HR Recruitment Agent 🤖

## 🎓 Course Information

- **Academy:** [SDAIA Academy](https://github.com/SDAIAAcademy)
- **Course:** Building Applications on Large Language Models
- **Project:** Final Project – HR Recruitment Agent

This project was developed as part of the SDAIA Building Applications on Large Language Models course to demonstrate the use of Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), and custom tools to build an AI-powered recruitment assistant.

---

## 📌 Project Overview

The HR Recruitment Agent is an AI-powered assistant that helps HR employees and recruiters evaluate job candidates, search recruitment policies, and calculate candidate skills match scores.

It uses an LLM, RAG, and custom Python tools to provide structured candidate assessments and support recruitment decisions.

## 🎯 Objectives

- Answer questions about HR recruitment policies.
- Retrieve candidate information.
- Compare candidate skills with job requirements.
- Calculate candidate skills match percentages.
- Identify matched and missing skills.
- Refer final hiring decisions to human HR officers.

## 🛠️ Technologies Used

- Python
- Google Colab
- Large Language Model (LLM)
- Pydantic
- Retrieval-Augmented Generation (RAG)
- Embeddings and Vector Search

## ⚙️ Agent Tools

The agent uses three tools:

| Tool | Description |
|---|---|
| `search_documents` | Searches HR recruitment documents using RAG. |
| `find_candidate` | Retrieves candidate information by name. |
| `calculate_match_score` | Calculates the percentage of matched skills and identifies missing skills. |

## 🔄 How It Works

1. A recruiter sends a message to the agent.
2. The agent identifies the required information.
3. It selects the appropriate tool or tools.
4. It retrieves HR policies or candidate information.
5. It calculates the skills match score when needed.
6. It generates a structured response.

## 📊 Match Score Calculation

The agent calculates the match percentage using:

**Match Score = (Matched Skills / Required Skills) × 100**

For example:

- Required skills: Python, SQL, Git
- Candidate skills: Python, SQL
- Match score: 66.67%
- Missing skill: Git

## 🧪 Testing

The agent was tested using five scenarios:

1. **Needs the documents:** Retrieves recruitment requirements using RAG.
2. **Needs the other tool:** Searches for a candidate by name.
3. **Needs both:** Retrieves candidate information and calculates the match score.
4. **Has no answer:** Handles unavailable information and requests human assistance.
5. **Free conversation:** Answers general questions without calling tools.

## 📋 Output Format

The agent returns a structured JSON response containing:

\```json
{
  "answer": "The candidate matches 2 out of 3 required skills. Git is missing.",
  "match_score": 66.67,
  "sources": [],
  "needs_person": false
}
\```

### Output Fields

- `answer`: A short response to the recruiter.
- `match_score`: Candidate skills match percentage (0–100).
- `sources`: IDs of the HR document chunks used.
- `needs_person`: Indicates whether human HR assistance is required.

## 🚀 How to Run

1. Open the project notebook in Google Colab.
2. Run the notebook cells in order.
3. Configure the required LLM credentials.
4. Prepare the HR recruitment documents.
5. Initialize the agent and its tools.
6. Run the test prompts to evaluate the results.

## ⚠️ Limitations

- The match score only measures the overlap between required and candidate skills.
- It does not evaluate the overall quality of a candidate.
- The agent does not make final hiring decisions.
- Final recruitment decisions must always be made by a human HR officer.

## 📁 Project Structure

\```text
HR-Recruitment-Agent/
│
├── documents/
│   └── hr-recruitment-rules.txt
│
├── starter.ipynb
│
└── README.md
\```

## 👩‍💻 Project Information

- **Project Name:** HR Recruitment Agent
- **Course:** SDAIA – LLM Applications
- **Academy:** SDAIA Academy
- **Purpose:** Demonstrate the use of LLMs, RAG, and custom tools to build an AI-powered recruitment assistant.

---

*This project was developed for educational purposes as part of the SDAIA LLM Applications course.*
