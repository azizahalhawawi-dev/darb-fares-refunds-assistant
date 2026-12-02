# darb-fares-refunds-assistant
An AI-powered customer service assistant for Darb Transit using RAG, LLMs, and Function Calling. Developed as part of the SDAIA Academy AE-203 Capstone Project.

## 1. Project Overview
An AI-powered customer service assistant for Darb that answers passenger questions, provides information about fares and refund policies, checks trip status, and creates customer support tickets.

## 2. Features
- Answer questions using Retrieval-Augmented Generation (RAG).
- Retrieve relevant policies and provide source citations.
- Check trip status using function calling.
- Determine refund eligibility.
- Create customer support tickets.
- Handle missing information and unsupported questions.

## 3. System Workflow
User Question → Retrieve Relevant Policies → Call Tools (if needed) → Apply Refund Rules (if applicable) → Generate Response

## 4. Technologies Used
- Python
- Groq API
- LangChain
- ChromaDB
- Hugging Face Embeddings
- Pydantic
- Google Colab

## 5. Setup and Run
1. Open the project notebook in Google Colab.
2. Install the required libraries.
3. Add your Groq API key to Colab Secrets.
4. Make sure the required data and helper files are available.
5. Run all notebook cells.
6. Enter a question to interact with the assistant.

*Note:* API keys must not be included in the repository.

## 6. Limitations
- The assistant depends on the available policy documents.
- Incorrect retrieval may affect response quality.
- Tool availability depends on the backend service.

## 7. Future Improvements
- Improve document retrieval accuracy.
- Expand the evaluation dataset.
- Develop a user-friendly interface.
- Improve response time and error handling.

## 8. Acknowledgment
This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at [SDAIA Academy](https://sdaiaacademy.github.io/ae-203/).
