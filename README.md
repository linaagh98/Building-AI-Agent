# Building-AI-Agent
Building AI Agent with RAG system and LLM APIs 

# Darb — Fares and Refunds AI Assistant 🚇

A bilingual (Arabic and English) AI-powered customer service assistant for Darb Transit, developed as the final project for the **Developing Generative AI Solutions (AE-203)** training program.

The assistant helps passengers understand fares, fare caps, discounts, refunds, trip delays, and cancellations. It uses Retrieval-Augmented Generation (RAG) to answer policy questions, LangChain tools to access official Darb services, and Python-based business logic to determine preliminary refund eligibility.

## Project Overview

The assistant supports:

- Answering questions about fares, fare caps, discounts and refunds.
- Retrieving relevant transport policies in Arabic and English.
- Checking trip status using the official Darb service.
- Handling delay and cancellation complaints.
- Evaluating refund eligibility using deterministic Python rules.
- Preparing and creating complaint tickets after explicit user confirmation.
- Protecting personal information and rejecting prompt-injection attempts.

## Architecture and Workflow

The application combines an LLM, RAG, structured outputs, tool calling, and an AI agent.

1. **User Input:** The passenger submits a question in Arabic or English.
2. **Safety Checks:** Personal information is masked, and suspicious instructions are rejected.
3. **Intent and Information Extraction:** Groq and Pydantic identify the request type and extract structured complaint details.
4. **Agent Orchestration:** The LangChain agent selects the appropriate tool based on the user's request.
5. **RAG:** Relevant policy sections are retrieved from ChromaDB using multilingual Hugging Face embeddings.
6. **Trip Status:** The official Darb `TripStatus().get()` service retrieves route information.
7. **Refund Evaluation:** A Python function applies P03 and P04 rules. The LLM never determines refund eligibility.
8. **Ticket Creation:** The official Darb ticket service is invoked only after explicit user confirmation.
9. **Response Generation:** The assistant returns a natural-language answer with policy citations where applicable.

## Technologies

| Technology | Purpose |
|---|---|
| Python | Application logic |
| Google Colab | Development environment |
| Groq API | LLM inference |
| LangChain | Chains, tools, and agent orchestration |
| ChromaDB | Vector database |
| Hugging Face | Multilingual embeddings |
| Pydantic | Structured output validation |
| Pandas | Evaluation and results analysis |
| Gradio | Conversational interface |

## Knowledge Base

The application indexes the following active policy documents:

- **P01** — Fares and Zones
- **P02** — Daily and Weekly Fare Caps
- **P03** — Refunds for Delays
- **P04** — Refunds for Cancelled Trips
- **P05** — Concession Fares
- **P12** — Fare Inspection and Penalties
- **P13** — Travel Card

Superseded policy P31 is excluded from retrieval.

Each policy section is retained as a separate document to support precise retrieval and section-level citations.

## Refund Eligibility

Refund eligibility is calculated using Python rather than the LLM.

The implementation follows the official Darb policies:

**Delay Refunds (P03):**

- Metro delays of at least 15 minutes.
- Bus delays of at least 25 minutes.
- No refund for delays announced at least 24 hours in advance.
- Claims must be submitted within 14 days of the journey.

**Cancellation Refunds (P04):**

- The trip must be cancelled.
- The next trip on the same route must depart more than 30 minutes later.

When required information is unavailable, the eligibility decision remains unresolved rather than being assumed.

## Function Calling and Agent Tools

The application uses the following tools:

- `search_policies`: Retrieves relevant active policy sections.
- `process_trip_request`: Checks trip information and applies Python refund rules.
- `get_trip_status`: Wraps the official Darb trip-status service.
- `create_ticket`: Wraps the official Darb ticket-creation service.

Ticket creation requires explicit user confirmation to prevent accidental submissions.

## Evaluation

The evaluation uses a manually labelled dataset containing:

- Refund eligibility cases.
- Additional cases covering policy questions, missing information, tool failures, and safety.

Evaluation includes:

- Python refund-rule accuracy.
- LLM-as-a-Judge answer correctness.
- Behavioral correctness.
- Required policy citation checks.
- Overall pass rate.

Two retrieval configurations (top-k=2 and top-k=4) are compared to assess system performance.

### Evaluation Results

#### 1. Examples of the Agent's answers through the UI 
![Agent answers 1](Agent_answers_1.png)
![Agent answers 2](Agent_answers_2.png)
![Agent answers 3](Agent_answers_3.png)
![Agent answers 4](Agent_answers_4.png)

#### 2. Evaluate the Python refund rules

![Evaluate the Python refund rules](Evaluate_the_Python_refund_rules.png)

#### 3. LLM-as-a-Judge
![LLM-as-a-Judge with top-k=2](LLM-as-a-Judge_with_top-k=2.png)
![LLM-as-a-Judge with top-k=4](LLM-as-a-Judge_with_top-k=4.png)


Comparing the results of both retrieval configurations (top-k=2 and top-k=4)

![Comparing_k2_and_k4_results](comparing_k2_and_k4_results.png)
## Setup and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/darb-fares-refunds-assistant.git
cd darb-fares-refunds-assistant
```

### 2. Open the Notebook

Open `notebooks/darb_assistant.ipynb` in Google Colab.

### 3. Configure the API Key

Create a Groq API key and add it to Google Colab Secrets using the following secret name:

```text
GROQ_API_KEY
```

Do not place API keys directly in the notebook or GitHub repository.

### 4. Configure the Official Darb Files

Preserve the Academy's directory structure:
Needed files (darb.py, policies, and network.json) to run the notebook are all provided. 

```text
ae-203/
└── labs/
    ├── darb.py
    └── data/
        ├── network.json
        └── policies/
```

Make sure the notebook can import the official `darb.py` module and access the required data.

### 5. Run the Notebook

Execute the notebook cells in order:

1. Environment setup.
2. Groq connection.
3. Policy indexing and embeddings.
4. Retrieval and RAG.
5. Structured complaint extraction.
6. Official Darb tools.
7. Refund eligibility.
8. Agent construction.
9. Evaluation.
10. Gradio interface.

## Limitations

- The official Darb services are educational simulations, not production transport services.
- Ticket records are stored in memory and are not persistent.
- The conversational agent does not maintain persistent conversation memory between independent requests.
- Model responses and LLM-based evaluation can vary between runs.
- The application is an educational prototype and should not be used to process real passenger information.

## Future Improvements

- Add persistent conversation memory.
- Improve retrieval using hybrid semantic and lexical search.
- Add more comprehensive evaluation datasets.
- Implement persistent ticket storage and monitoring.

## Acknowledgment

This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at [SDAIA Academy](https://github.com/SDAIAAcademy)
