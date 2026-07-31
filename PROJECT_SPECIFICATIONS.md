# Project Specifications

1. Notebook-based analytics chatbot for CSV data.
2. Uses a human-in-the-loop clarification step so ambiguous questions are answered only after a user response.
3. Uses Agno agents with an OpenAI chat model to manage clarification, pandas code generation, and insight generation.
4. Reads a local `data.csv` file and profiles the dataset before answering questions.
5. Generates pandas code that must operate only on the in-memory `df` object and can support chart or visualization requests.
6. Executes the generated code inside a restricted environment and returns a human-readable explanation of the result.