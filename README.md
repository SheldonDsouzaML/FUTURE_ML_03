# Customer Support Chatbot

A conversational customer-support prototype developed during the Future Interns Machine Learning Internship. The application combines Dialogflow for intent recognition with Streamlit for a lightweight user interface.

## Features

- Greeting and common FAQ responses.
- Intent-based routing through Dialogflow.
- Fallback handling when an input is not recognised.
- Entity extraction for structured information such as order references.
- Streamlit interface for interacting with the chatbot.

## Architecture

1. A user submits a message through the Streamlit interface.
2. The application sends the message to the Dialogflow agent.
3. Dialogflow identifies the matching intent and any configured entities.
4. The application displays the response or a fallback message.

## Technology

- Dialogflow
- Streamlit
- Python
- Google Cloud service-account authentication

## Demo

![Chatbot interface](https://github.com/user-attachments/assets/693001a6-d7df-4a0d-8106-8b1d984988a4)

![Chatbot conversation](https://github.com/user-attachments/assets/b9b5710c-ee72-4955-8e5b-1c4450661b71)

![Chatbot interaction](https://github.com/user-attachments/assets/3b5b0994-c21b-46bd-a555-688792f3807e)

## Run locally

Clone the repository and install its dependencies:

```bash
git clone https://github.com/SheldonDsouzaML/FUTURE_ML_03.git
cd FUTURE_ML_03
pip install -r requirements.txt
```

Configure Dialogflow credentials using a Google Cloud service-account key. Keep the credential file outside version control and configure the application to read its path from a local environment variable or ignored configuration file.

Start the Streamlit application using the entry-point filename in the repository:

```bash
streamlit run chatbot_app.py
```

## Security

- Never commit service-account JSON files, API keys or other credentials.
- Use least-privilege permissions for the Dialogflow service account.
- Keep local secrets in environment variables or ignored local configuration.

## Project context

**Programme:** Future Interns — Machine Learning Internship  
**Project:** Task 3 — Customer Support Chatbot

---

Educational prototype; production deployment would require additional monitoring, privacy controls and reliability testing.
